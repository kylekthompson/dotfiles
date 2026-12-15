---
name: designing-software
description: Guides software design when implementing or reviewing business rules, domain types, API contracts, workflows, and refactorings. Use when deciding how to represent state, separate decisions from effects, or reshape existing abstractions.
---

# Designing software

Start with a concrete caller. What decision does it need, what facts determine the answer, and what should it be able to do without knowing how the answer was computed?

Read the references that match the choices in this change, relative to this skill:

- [Domain models and APIs](reference/contracts.md) when choosing names, inputs, states, return values, or how to express absence and failure.
- [Behavior and boundaries](reference/boundaries.md) when organizing a calculation, sharing behavior, choosing dependencies, or moving logic out of a persistence model.
- [Writes and effects](reference/writes.md) when an operation changes stored state, triggers work, or can run concurrently or more than once.

## Reshape the code that makes the change hard

Trace the rule through its callers. Before restructuring unfamiliar code, capture current behavior through the public interface, including surprising cases. If the retry button and the worker disagree at the attempt limit, making them agree changes behavior. Preserve the distinction during extraction and address the discrepancy in the behavioral change.

Share knowledge within a deployable unit when the implementations must change together. Three similar implementations are a reason to ask, not a threshold. A trial and a refund window can both last 14 days for independent reasons. Across deployments, client validation for immediate feedback can coexist with authoritative server validation.

When the next case would add another exception flag to a shared helper, try inlining it. Name what differs before extracting what remains common. A better local design can be the first of its kind in the codebase. Leave unrelated migrations for separate work.
