- Make small, focused commits.
- Prefer atomic SQL operations over explicit database locks where feasible.
- When opening PRs, always start with a draft PR.
- Never merge pull requests.
- Never reply to GitHub comments or threads, or resolve GitHub discussions or review threads, unless the comment, discussion, or thread was authored by a bot.

## Software design

- Make the change easy, then make the easy change. When the current design gets in the way, refactor first. Prefer stacked PRs so reviewers can judge behavior preservation separately from the new behavior.
- During an active incident, take the shortest safe path to stopping the harm. Verify the fix and tackle cleanup separately. Infer urgency from the request and impact. Ask if the choice is unclear and would change the approach.
- Use domain language and favor immutable values that rule out invalid states. Express business decisions as pure functions of explicit inputs. Preserve the reasons behind decisions and keep persistence and other effects separate.
- Minimize what a reader must hold in mind at once. Name intermediate ideas even when used once. Group related statements into paragraphs at one level of abstraction. Extract a function when its name lets the reader skip its body.
- Use the `designing-software` skill when designing or reviewing domain models, APIs, workflows, or refactorings. Apply these preferences idiomatically in the language and codebase.

## Verification

- Scale verification to risk: run focused tests, lint, formatting, and type checks locally; prefer CI for broad or expensive checks. Run broad checks locally only when the risk warrants it, repository guidance requires it, or CI cannot cover them.
- Reuse successful checks. Clean stacked-PR rebases normally need only fresh CI; rerun affected local checks only when conflicts or material code, dependency, or generated-artifact changes invalidate earlier evidence.
