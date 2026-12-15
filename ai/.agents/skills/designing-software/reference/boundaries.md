# Behavior and boundaries

## Decide what the reader can skip

Keep a coherent calculation together. For example, these names expose which part of the delay the cap applies to:

```ruby
multiplier = 2 ** (attempt - 1)
backoff = policy.initial_delay * multiplier
capped_backoff = [backoff, policy.max_delay].min

failed_at + capped_backoff + jitter
```

If the caller only needs to understand scheduling, `failed_at + policy.backoff_delay(attempt) + jitter` hides the calculation behind a useful name. Extracting each arithmetic step would make the reader reconstruct the formula across methods.

Use guards to clear exceptional cases out of a main flow. Keep peer alternatives together. A plain loop can be easier to trace than a chain carrying several accumulators or mixing transformations with effects. Reserve comments for constraints and reasoning the code can't express.

## Give a decision a home

A time range knows its duration. A billing rule combines that range with a pricing policy. Keep the latter independent of the database record, without creating a parallel type for every table.

Start with related values and private functions together. Split out a module when it can hide an independently changing decision. If a cache calculation needs a whole task fixture, identify the few facts it reads. Pass them directly or group them as `CacheInputs` if the group has meaning, for example when comparing two cache keys.

## Pass facts when facts suffice

- Pass `as_of` to evaluate eligibility at a particular instant. Give a long-running operation a clock when it needs fresh readings. Keep the reads in the orchestration so each calculation gets a value.
- Pass collaborators explicitly when application behavior varies. If the project uses a registry, consider resolving them at setup. An idiomatic, easily stubbed dependency can stay in place when testing is the only reason to inject it.
- Call stable pure functions directly. When an interface earns its place, describe only the operations the consumer needs. Favor composition over a base class with hooks.
- Use ordinary language constructs for application workflows. A library DSL can earn its vocabulary when it hides repeated mechanics behind a small set of declarations.
