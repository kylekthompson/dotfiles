# Domain models and APIs

## Read the call site

- Name the operation in domain terms: `schedule_retry(task)` tells the caller more than `RetryService.call(task)`. Give distinct actions distinct names, such as `cancel_now` and `cancel_at_renewal`. A boolean is fine for a fact.
- Name easily swapped arguments where the language supports it: `transfer(from:, to:, amount:)`. Return a named result like `page.items` and `page.next_cursor` when a positional pair would force readers to remember the order.
- Let queries be queries. If looking up an account can create one, expose that choice in the operation's name or separate provisioning from lookup.

## Make the type carry the rule

Parse untrusted input into domain values at the boundary. Collect independent validation failures together so the caller can fix them in one pass. Once a value is a `PositiveDuration`, downstream calculations can trust its range.

Distinguish `AccountID` from `UserID` even when preventing accidental substitution is the only benefit. Keep arithmetic in domain units: adding durations returns a duration. Convert at the boundary and name bare numbers with units, like `timeout_ms`.

When the legal operations or data change with state, express that in the types. `publish(Draft) → Published` shows which transition is possible. `Succeeded(output)` and `Failed(reason)` each carry only the data that belongs to that outcome. Let billing and scheduling use different views of a plan when they enforce different rules.

## Decide what absence means

Use ordinary optional values when absence has one clear meaning. A subscription can have no `expires_at`. A successful `find_account(email:)` lookup can return `nil` for no match. A failed database connection is a different outcome.

When `next_retry_at` returns `nil`, can the caller explain why? If the reason matters, return a decision with distinct variants, for example:

```text
RetryAt(time) | AttemptsExhausted(attempts, limit) | NonRetryableFailure(reason)
```

Treat expected refusals as values. Derive conveniences like `retryable?` from the decision. Use stable variants or reason codes and supporting facts so the UI and tracing can each choose how to explain it. When every case needs a response, match exhaustively so a new variant exposes missing handling.
