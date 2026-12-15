# Writes and effects

Make the business operation show which writes must succeed together. Keep consequential effects discoverable through explicit orchestration or event publication. A persistence callback that enqueues a retry can fire when an unrelated caller saves the record.

Choose the mechanism for the guarantee at stake:

- Claim work by updating the row only if it is still queued. Check whether the update claimed it before doing the work. A prior read alone can't establish ownership.
- Use a unique constraint to arbitrate concurrent inserts even when the application checks first for better feedback. Keep domain rules like `0 < value < 150` in the domain model by default, without duplicating them in database checks.
- Distinguish a repeated delivery from a new request. For a retryable command, use a stable operation identity and ensure a replay can't apply its effects twice.
- If a committed change must produce an event, persist the intent to publish in the same transaction. A process can exit between commit and publication. Allow for duplicate delivery when retrying publication.

Enforce critical guarantees such as authorization by default, with explicit exceptions. That can justify a shared entry point even when individual workflows differ. Similar-looking steps alone don't justify a framework.
