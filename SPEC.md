# Agent Wallet — Спецификация сервиса

**Статус:** Draft v0.1
**Дата:** 2026-05-10
**Целевая аудитория:** разработчики MCP-серверов, авторы агентов, owner'ы (физ./юр. лица), интеграторы платёжных рельсов.

---

## 1. Цель и не-цели

### 1.1 Цель

Дать AI-агенту возможность **самостоятельно оплачивать ресурсы** (API-вызовы, подписки, compute, контент, физические товары), оставляя за человеком (`Owner`) полный контроль:

- лимиты и бюджеты,
- ручное подтверждение крупных трат,
- мгновенный отзыв доступа,
- прозрачный аудит каждой копейки.

Интерфейс агента — **MCP-сервер `agent-wallet`**, набор инструментов которого описан в §6.

### 1.2 Не-цели (v0.1)

- Эмиссия собственной валюты или стейблкоина.
- KYC физических получателей платежей (полагаемся на провайдеров рельсов).
- Маркетплейс / каталог товаров — кошелёк только платит, не выбирает.
- Inter-agent переговоры о цене (отдельный протокол поверх).

---

## 2. Глоссарий

| Термин | Значение |
| --- | --- |
| **Owner** | Человек или организация, владелец денег и конечный одобряющий. |
| **Agent** | LLM-агент с собственным `agent_id`, действующий от имени Owner'а в рамках выданных scope'ов. |
| **Wallet** | Логический счёт Owner'а; содержит балансы в одной или нескольких валютах. |
| **Sub-wallet / Budget** | Изолированный «карман» с собственным лимитом и политикой; обычно выдаётся под одного агента или задачу. |
| **Policy** | Декларативный набор правил (лимиты, белые/чёрные списки, требования approve). |
| **ApprovalRequest** | Запрос на одобрение операции, отправленный Owner'у вне канала агента. |
| **Receipt** | Подписанная квитанция об оплате, пригодная для предъявления продавцу (см. x402). |
| **Rail** | Платёжный канал: карта, ACH/SEPA, crypto, prepaid-кредиты. |

---

## 3. Архитектура

```
              ┌──────────────────┐
              │      Owner       │  ← мобильное / web app, push, email
              └────────┬─────────┘
                       │ approve / revoke
                       ▼
┌────────────┐   MCP   ┌──────────────────┐   REST/gRPC   ┌─────────────┐
│   Agent    │ ──────▶ │  Wallet MCP      │ ─────────────▶│ Wallet Core │
│  (LLM)     │ ◀────── │  Server          │ ◀─────────────│  Service    │
└────────────┘  tools  └──────────────────┘               └──────┬──────┘
                                                                 │
                                       ┌─────────────────────────┼─────────────────────┐
                                       ▼                         ▼                     ▼
                                  ┌─────────┐              ┌──────────┐         ┌────────────┐
                                  │ Stripe  │              │  x402 /  │         │  Ledger /  │
                                  │ Issuing │              │  USDC    │         │  Audit DB  │
                                  └─────────┘              └──────────┘         └────────────┘
```

Компоненты:

1. **Wallet MCP Server** — единственная точка контакта агента. Не хранит деньги, только маршрутизирует и подписывает запросы.
2. **Wallet Core Service** — хранит балансы, политики, очередь approvals; единственный, кто говорит с рельсами.
3. **Approval Channel** — отдельная off-band доставка Owner'у (push-уведомление, Telegram-бот, web-app). **Никогда** не идёт через агента.
4. **Ledger** — append-only журнал всех событий (double-entry); источник истины для аудита.

---

## 4. Модель данных

```text
Owner            (id, kyc_level, contact_channels[])
Wallet           (id, owner_id, default_currency, balances{ccy → minor_units})
Agent            (id, owner_id, public_key, status, created_at)
SubWallet        (id, wallet_id, agent_id?, label, policy_id, balance)
Policy           (id, rules: PolicyRule[], version)
PolicyRule       (kind, params)            -- см. §5
Transaction      (id, sub_wallet_id, agent_id, amount, ccy, rail, merchant,
                  status, idempotency_key, parent_quote_id?, receipt?)
ApprovalRequest  (id, tx_id, requested_at, expires_at, channel, status,
                  decided_by, decided_at, reason?)
AuditEvent       (id, ts, actor, kind, payload_hash, prev_hash)   -- hash chain
```

Все суммы — **в minor units** (центы, сатоши, wei), валюта — ISO-4217 или `ccip:USDC`/`btc:sats`.

---

## 5. Spending Policy (policy-as-code)

Политика — упорядоченный список правил. Первое сработавшее `deny` блокирует, иначе ищется `require_approval`, иначе — `allow`.

### 5.1 Виды правил

| Kind | Параметры | Семантика |
| --- | --- | --- |
| `cap_per_tx` | `amount`, `ccy` | Запрет одиночной транзакции выше суммы. |
| `cap_per_period` | `amount`, `ccy`, `window` (1h/1d/30d) | Скользящее окно расходов. |
| `velocity` | `count`, `window` | Не более N транзакций за окно. |
| `merchant_allowlist` | `patterns[]` | Платить можно только перечисленным (домен / merchant_id). |
| `merchant_denylist` | `patterns[]` | Запрещённые получатели. |
| `category_allow` | `mcc[]` или `category[]` | Только указанные категории (compute, api, books, ...). |
| `require_approval_above` | `amount`, `ccy` | Step-up: нужен Owner approve. |
| `require_approval_for` | `merchant`/`category`/`rail` | Approve для конкретных кейсов. |
| `cool_down` | `seconds` | Минимальный интервал между транзакциями. |
| `time_window` | `cron` | Платить только в разрешённые часы. |
| `geo_restrict` | `country[]` | Только в этих юрисдикциях. |

### 5.2 Дефолтная политика для нового агента

```yaml
version: 1
rules:
  - cap_per_tx:        { amount:  500, ccy: USD }       # $5
  - cap_per_period:    { amount: 5000, ccy: USD, window: 1d }   # $50/день
  - cap_per_period:    { amount: 50000, ccy: USD, window: 30d } # $500/мес
  - velocity:          { count: 30, window: 1h }
  - require_approval_above: { amount: 2000, ccy: USD } # >$20 → human
  - merchant_denylist: [ "*.gambling.*", "*.adult.*" ]
  - category_allow:    [ api, compute, saas, content, shipping ]
```

---

## 6. MCP Tool Surface

Все инструменты server-side идемпотентны по `idempotency_key`. Возвращаемые ошибки — структурированные (`code`, `message`, `retriable`).

### 6.1 `wallet.balance`

```json
{ "sub_wallet_id?": "sw_..." }
→
{ "balances": [{ "ccy": "USD", "available": 4732, "pending": 100 }],
  "policy_summary": { "remaining_today": 1268, "ccy": "USD" } }
```

### 6.2 `wallet.quote`

Получить котировку у продавца (для x402 — это первый ответ `402` с `payment_requirements`).

```json
{ "url": "https://api.example.com/transcribe",
  "method": "POST",
  "request_hash": "sha256:..." }
→
{ "quote_id": "q_...",
  "amount": 250, "ccy": "USD",
  "merchant": "example.com",
  "expires_at": "2026-05-10T12:30:00Z",
  "rail": "x402-usdc-base",
  "policy_check": { "decision": "allow" | "require_approval" | "deny",
                    "reasons": [...] } }
```

### 6.3 `wallet.pay`

```json
{ "quote_id": "q_...",
  "idempotency_key": "task_42_step_3",
  "memo?": "Транскрипция аудио для тикета #42" }
→ статус один из:
  { "status": "succeeded", "tx_id": "tx_...", "receipt": "..." }
  { "status": "pending_approval", "tx_id": "tx_...",
    "approval_id": "ap_...", "expires_at": "..." }
  { "status": "failed", "code": "policy_denied" | "insufficient_funds" | ... }
```

### 6.4 `wallet.await_approval`

Long-poll/SSE (или MCP `elicitation`) до решения Owner'а. Таймаут — параметр.

### 6.5 `wallet.history`

Фильтрация по периоду, статусу, merchant'у. Постранично.

### 6.6 `wallet.refund_request`

Инициирует возврат через рельс (если поддерживается) или открывает диспут.

### 6.7 `wallet.policy.read`

Агент **может прочитать** свою политику, чтобы заранее планировать траты, но **не может** её изменить.

### 6.8 `wallet.budget.request_increase` *(опционально)*

Агент вежливо просит расширить лимит — это создаёт `ApprovalRequest` особого типа.

---

## 7. Поток одобрения (Approval Flow)

### 7.1 Решающее правило

- `decision = allow` → платим без вопросов, но логируем.
- `decision = require_approval` → создаём `ApprovalRequest`, **замораживаем** сумму на sub-wallet'е, отправляем Owner'у.
- `decision = deny` → возвращаем ошибку агенту с понятной причиной (он может попробовать дешевле/у другого продавца).

### 7.2 Канал подтверждения

Off-band, **никогда через агента**:

1. Push в мобильное приложение.
2. Telegram/Signal-бот (с подписанной кнопкой).
3. Email + magic link (с TOTP step-up).
4. Аппаратный ключ (FIDO2) для крупных сумм.

Сообщение содержит:

- сумму, валюту, рельс,
- merchant'а и категорию,
- человеческое описание (`memo` от агента),
- **дельту бюджета** («после этого осталось $42.30 из $50 на сегодня»),
- ссылки `Approve` / `Reject` / `Reject + revoke agent`.

### 7.3 Тайминги

- TTL approval — `min(quote.expires_at, 10 минут)` по умолчанию.
- Если Owner молчит — `expired`, средства размораживаются, агенту возвращается `expired`.

### 7.4 Стоячее одобрение (Standing Approval)

Owner может однократно нажать «Разрешать **подобные** платежи на N дней / до $X», что эквивалентно временному правилу `merchant_allowlist + cap`.

### 7.5 Two-person rule

Для сумм выше второго порога — требуется подтверждение двумя из M доверенных лиц (для организаций/семейных кошельков).

---

## 8. Управление валютой и FX

- **Учётная валюта** (`accounting_ccy`) задаётся на уровне Wallet'а; все политики пересчитываются в неё по rate-провайдеру.
- **Multi-balance** — кошелёк может держать USD, EUR, USDC, sats одновременно.
- **Auto-conversion** — при `wallet.pay` если в нужной валюте не хватает, выполняется конвертация при выполнении условий:
  - размер не превышает `auto_fx_cap`,
  - спред в пределах `max_fx_slippage_bps` (по умолчанию 50 bps),
  - иначе → требуется approval.
- **FX-провайдеры** — pluggable; ставки кэшируются с TTL ≤ 60 с.
- **Курсовые риски Owner'а** видны в истории (показывается реализованный P&L по каждому конверту).

---

## 9. Платёжные рельсы (Rails)

Pluggable-адаптеры. Базовые:

| Rail | Назначение | Особенности |
| --- | --- | --- |
| `card-virtual` (Stripe Issuing / Lithic) | SaaS-подписки, веб-чекауты | one-time card numbers, 3DS step-up на approval'е |
| `x402-usdc-base` | Микроплатежи API/agent-to-agent | sub-cent, < 2 с, on-chain receipt |
| `lightning-btc` | Глобальные микро/мини-платежи | offline invoices, zero-confirmation |
| `sepa-instant` / `ach` | Крупные B2B-платежи | требует ручного approval |
| `prepaid-credits` | Внутренние SaaS-кредиты (OpenAI, AWS, ...) | top-up через card-virtual |

Каждый адаптер реализует:

```python
class Rail:
    def quote(req) -> Quote
    def authorize(quote, idem_key) -> AuthHandle
    def capture(auth) -> Receipt
    def refund(tx_id, amount) -> RefundReceipt
    def reconcile(window) -> list[LedgerDelta]
```

---

## 10. Безопасность

- **Identity агента** — Ed25519-ключ; каждый MCP-вызов подписан, плюс короткоживущий bearer-токен (≤ 5 мин).
- **Scopes** — токен агента ограничен конкретным sub-wallet'ом и набором инструментов.
- **Idempotency** — обязательный ключ на любых мутирующих вызовах; повтор возвращает прошлый результат.
- **Replay protection** — nonce + timestamp в подписи запроса.
- **Прятки от prompt injection** — Wallet MCP игнорирует любые «мета-инструкции» из tool results: решения принимает Wallet Core, а не LLM.
- **Изоляция секретов** — реальные PAN/private keys никогда не возвращаются агенту; только handle.
- **Anomaly detection** — отдельный сервис на потоке транзакций, может автоматически переводить агента в `require_approval=*` режим.
- **Kill switch** — Owner одной кнопкой блокирует агента; in-flight транзакции откатываются если рельс позволяет.

---

## 11. Аудит и комплаенс

- **Hash-chained ledger** (как §4): `prev_hash` каждого события включает хеш предыдущего → tamper-evident.
- **Receipts** — для x402 сохраняем on-chain TX-хеш, для карт — Stripe charge id; всё доступно через `wallet.history`.
- **Экспорт** — CSV/QBO/1C для бухгалтерии, разбивка по категориям и агентам.
- **PII-минимизация** — агенту merchant возвращается обезличенным до момента, когда это критично.
- **Регуляторика** — KYC и AML лежат на провайдерах рельсов; сервис хранит только то, что они требуют.

---

## 12. Примеры

### 12.1 Happy path: дешёвая транзакция

```
agent → wallet.quote(url=...)            → quote_id=q1, $0.25, decision=allow
agent → wallet.pay(quote_id=q1, idem=k1) → status=succeeded, receipt=R
agent → возобновляет HTTP-запрос с заголовком "X-Payment: R"
```

### 12.2 Step-up

```
agent → wallet.quote(...)                       → $42, decision=require_approval
agent → wallet.pay(...)                         → status=pending_approval, ap_77
                                          ⤷ push Owner'у
Owner    [Approve]                              → core: capture, ledger++
agent → wallet.await_approval(ap_77)            → status=succeeded
```

### 12.3 Отказ по политике

```
agent → wallet.quote(merchant="casino-x.com")   → decision=deny,
                                                  reason=merchant_denylist
agent учитывает и не совершает попытку pay
```

---

## 13. Edge cases и режимы отказа

| Сценарий | Поведение |
| --- | --- |
| Сеть упала между `authorize` и `capture` | Reconcile-loop: на следующем тике сверяет с рельсом, докатывает или откатывает; idempotency защищает от двойных списаний. |
| Owner approved, но quote истёк | Получаем новый quote того же merchant'а; если цена выросла — снова approval. |
| Двойной вызов `wallet.pay` с тем же idem-key | Возвращается результат первого. |
| Агент компрометирован | Owner revoke → токен отозван, sub-wallet заморожен, открытые approvals отклоняются автоматически. |
| FX-провайдер недоступен | Возвращаем `rate_unavailable`, агент должен либо подождать, либо платить в исходной валюте если возможно. |
| Возврат частичный | Ledger пишет два события (capture + partial_refund), `wallet.history` показывает net. |

---

## 14. Метрики и SLO

- p99 `wallet.quote` < 300 мс.
- p99 `wallet.pay` (allow-путь) < 1.5 с.
- approval delivery latency p95 < 5 с.
- доля ошибок 5xx < 0.1%.
- расхождение ledger ↔ rail после reconcile = 0.

---

## 15. Roadmap

| Версия | Фичи |
| --- | --- |
| **v0.1** (этот документ) | MVP: один rail (x402), virtual cards, политики, push-approval. |
| v0.2 | Standing approvals, multi-rail, FX. |
| v0.3 | Two-person rule, hardware-key step-up, anomaly ML. |
| v0.4 | Inter-agent escrow, refund-диспуты автоматизированы. |
| v1.0 | Сертификация (PCI SAQ-A через issuer, SOC 2 Type II). |

---

## 16. Открытые вопросы

1. Совместимость с emerging-стандартом MCP `elicitation` для inline-approval — нужен ли fallback на out-of-band, если клиент его не поддерживает?
2. Нужен ли встроенный «agent reputation» или это слой выше?
3. Как обрабатывать subscription-billing, где списания инициирует merchant, а не агент? (вероятно — отдельный `mandate`-объект.)
4. Стандартизировать ли формат `memo`, чтобы Owner видел консистентные описания от любого агента?
