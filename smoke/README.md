# Public smoke-test preparation — Repo Assist

**Cost policy: $0 additional spending.** This is a non-blind, compile-only public smoke consumer. It contains only the already-public Capacity Ledger example from [farm-example at `c51e6ca`](https://github.com/grove/farm-example/tree/c51e6ca31cc4852500414f95aed75320e64592a3), not either of the new blind evaluation snapshots or the offline answer key. The known exact-fit discrepancy is deliberately unchanged; successful reproduction would not constitute independent discovery.

## Current state

The candidate lives in `smoke/workflows/`, outside the active Actions workflow directory. The only installed Actions workflow is **Qualify smoke candidate (no AI)**. It runs only on manual dispatch on the free standard public runner, with read-only repository permissions, disabled package caching, no model token, no provider request, no artifact upload and no remote Git writes. It runs the ordinary tests and compiles the candidate with gh-aw v1.2.2 in a disposable checkout. The generated lock is logged for review, not committed or activated. Passing compilation is not permission to run the agent.

## Candidate provenance and differences

- Agentics source: [139fa09ef17cde4135e696ff8e7af09bc5ddfa6e](https://github.com/githubnext/agentics/tree/139fa09ef17cde4135e696ff8e7af09bc5ddfa6e), MIT license preserved in `smoke/LICENSE-agentics`. Agent prompt and upstream deterministic weighting/preparation steps retained.
- Local settings: removed schedule, slash command, reaction and schedule-only capacity job; native Copilot SDK; original individual-entitlement billing path, 30-minute timeout, provisional 30/10 AIC agent/detector ceilings; narrow shell and GitHub toolsets, local edit, default network configuration; global safe-output staging and disabled diagnostic publication/activation messages.
- **Unresolved live-run blocker:** the upstream repo-memory tool and push instructions remain in this compile candidate to preserve task-selection and memory semantics. Global safe-output staging does not prove memory branch writes are suppressed. Inspect generated jobs and find a qualified isolated or nonpersisting memory option before enabling the agent; if unavailable, report the limitation. The restricted commands and tools may also affect Repo Assist's ordinary maintenance tasks. Do not treat such differences as evidence of Hunter superiority.

These credit caps are provisional runtime guards for a later smoke run, **not** a verified zero-dollar billing limit. Daily workflow admission limits may be bypassed by manual dispatch. No additional provider credits may be purchased or used; no agent run until the account owner verifies eligible included Copilot access, sufficient remaining credits, and an enforced zero additional-usage budget. Do not enter a paid API key or enable organization billing. If the free plan does not authorize the agent engine, stop. No automatic schedules, PR/fork triggers, live issue/PR outputs, broad tool grants, or unreviewed credentials.

## Next action

1. Open Actions → Qualify smoke candidate (no AI) → Run workflow on main. No AI credits are used.
2. Review actual baseline test results, compiler result and the generated lock in the step log. A green run does not qualify the live runtime.
3. Resolve compilation or security findings; review all generated job permissions, memory/diagnostic/write routes, provider authentication and credit limits before separately approving any live candidate. Keep the real blind fixture offline.

The two public smoke consumers are for non-blind calibration, not independent blind discovery. See [the comparative pilot protocol](https://github.com/grove/farm-example/blob/main/docs/comparative-pilot.md) and [Farm #4](https://github.com/grove/farm/issues/4).
