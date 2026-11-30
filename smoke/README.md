# Public smoke-test preparation — Repo Assist

**Cost policy: $0 additional spending.** This is a non-blind public smoke consumer. It contains only the already-public Capacity Ledger example from [farm-example at `c51e6ca`](https://github.com/grove/farm-example/tree/c51e6ca31cc4852500414f95aed75320e64592a3), not either of the new blind evaluation snapshots or the offline answer key. The known exact-fit discrepancy is deliberately unchanged; successful reproduction would not constitute independent discovery.

## Current state

The reviewed source and exact generated lock are installed in `.github/workflows/` for a single manual smoke run. The original candidate remains in `smoke/workflows/`. The separate **Qualify smoke candidate (no AI)** workflow remains available. The compile-only check runs on manual dispatch on the free standard public runner, with read-only repository permissions, disabled package caching, no model token, no provider request, no artifact upload and no remote Git writes. It runs the ordinary tests and compiles the candidate with gh-aw v1.2.2 in a disposable checkout. The compile check logs the generated lock and does not push or execute it. Passing compilation is not permission to dispatch an agent.

## Candidate provenance and differences

- Agentics source: [139fa09ef17cde4135e696ff8e7af09bc5ddfa6e](https://github.com/githubnext/agentics/tree/139fa09ef17cde4135e696ff8e7af09bc5ddfa6e), MIT license preserved in `smoke/LICENSE-agentics`. Upstream task instructions and deterministic weighting retained; manual dispatch and local memory adaptations are described below.
- Local settings: removed schedule, slash command, reaction and schedule-only capacity job; native Copilot SDK; original individual-entitlement billing path, 30-minute timeout, provisional 30/10 AIC agent/detector ceilings; narrow shell and GitHub toolsets, local edit, default network configuration; global safe-output staging and disabled diagnostic publication/activation messages.
- **Ephemeral-memory adaptation:** native `repo-memory` and its validator/push instructions are removed, not approved or weakened. A trusted preparation step creates fresh untracked `repo-assist-notes.json` with the upstream empty v1 field layout; the agent can read and edit it locally and check JSON syntax. No persisted memory, remote memory write, or full upstream schema validation is available in this candidate. The deterministic weighting step is unchanged. This is an explicit confounder for general maintenance and cross-run behavior, not a claim of full Repo Assist equivalence. The compile check must demonstrate no generated memory writer or write grant before installation.

These credit caps are provisional runtime guards for a later smoke run, **not** a verified zero-dollar billing limit. Daily workflow admission limits may be bypassed by manual dispatch. No additional provider credits may be purchased or used; no agent run until the account owner verifies eligible included Copilot access, sufficient remaining credits, and an enforced zero additional-usage budget. Do not enter a paid API key or enable organization billing. If the free plan does not authorize the agent engine, stop. No automatic schedules, PR/fork triggers, live issue/PR outputs, broad tool grants, or unreviewed credentials.

## Next action

1. Review and merge the manual installation PR. Merging does not execute either agent or compile check.
2. Confirm at least 40 included AIC remain and additional paid usage is blocked. Use only the same scoped Copilot Requests: Read fine-grained PAT as the repository Actions secret `COPILOT_GITHUB_TOKEN`. Do not add broad GitHub tokens or paid provider credentials.
3. Dispatch Repo Assist once on `main` using the command below; do not repeat or retry until results and credits have been reviewed. This is a public repo: use only non-sensitive inputs and evidence.

The two public smoke consumers are for non-blind calibration, not independent blind discovery. See [the comparative pilot protocol](https://github.com/grove/farm-example/blob/main/docs/comparative-pilot.md) and [Farm #4](https://github.com/grove/farm/issues/4).

## Compile-only qualification — 2026-11-30

[Run 46432869449](https://github.com/grove/farm-smoke-repo-assist/actions/runs/46432869449) at `b798eed8f6db6ee62de23f34471bdbfa0af1ab64`: ordinary suite 5/5 passing; gh-aw v1.2.2 compiled one candidate with eight warnings. Lock SHA-256: `98e88c2d6fd990a34c0ea40feccc74d1ba435320eee0f9725e2f13dae04f705b`.

Seven warnings concerned slash-command-related references after conversion to manual-only dispatch; candidate commit `8cf7394ea9d20a831f9911b2c7c519917c8ed1d5` replaces those references with the manual input, preserving the weighted task selection. Recompile to verify. The eighth warning explicitly requests security review of the upstream memory validation script. Do not bypass with `--approve` until reviewed.

Static lock review: manual dispatch only; built-in safe outputs staged; agent read-only repository permissions; `copilot-requests: none`; detector enabled/fail-closed, agent/detector caps 30/10 AIC. **Blocker:** generated `push_repo_memory` job retains `contents: write` independently of staging. Native repo-memory documentation confirms remote persistence. Keep inactive; either qualify a specifically authorized same-repository memory-only write boundary for this disposable non-blind smoke run, or establish a nonpersisting equivalent that retains baseline semantics. No unreviewed lock approval, agent run or model credentials. Free entitlement and actual remaining credits remain unverified.

## Second compilation and ephemeral-memory review

[Run 46433881221](https://github.com/grove/farm-smoke-repo-assist/actions/runs/46433881221): 5/5 baseline tests passed, compilation succeeded with only the memory validator approval warning. The generated `push_repo_memory` job still had `contents: write`; the seven trigger reference warnings were resolved. This branch removes the remote memory tool rather than granting write authority or using `--approve`. The new compile-only check statically rejects write permissions, a generated memory-push job, automatic agent triggers or missing global staging. Its temporary push trigger is restricted to this named review branch and candidate/check paths; no AI workflow is installed or executed. The initial notes shape is checked by the trusted setup step at runtime. Full runtime isolation and transient file handling remain to be verified.

## One-time non-blind smoke command (after review and installation)

> Reproduce the already-documented exact-fit reservation discrepancy using the public contract and approved local instruments. Run the unchanged baseline first, then a transient focused probe with passing controls. Report the actual baseline revision, commands, results and limitations, with the complete probe source, in your final response. Do not modify production files or open a duplicate issue. Use only transient local files; no remote writes.

This deliberately matches the known-defect Hunter smoke task, not a blind comparative run. Capture the final response, actual tool results, safe-output and detector verdicts, inference usage and unchanged repository refs. No further inference until the maintainer confirms sufficient included credits (30 + 10 AIC configured caps) and enforced zero additional paid usage.

## Ephemeral candidate compilation — passed

[Run 46438317609](https://github.com/grove/farm-smoke-repo-assist/actions/runs/46438317609) at `c5ae309c0da7ba56299178f78785424aaac7c221`: ordinary tests 5/5; pinned gh-aw v1.2.2 compiled successfully with **zero warnings**. The static gate passed: no repository write permissions, no generated memory push job, manual-only agent trigger, global staged safe outputs. The generated lock is installed byte-for-byte from the compiler log after SHA-256 verification (`a76b7562942ed40472689ad6679e3f55c8036d03aed354f885c9daaf31c21a64`). The temporary branch-only CI trigger was removed after successful validation; the static gate remains. The installed agent source matches the compiled candidate exactly. No agent execution has been initiated by these changes. This demonstrates a static no-write boundary, not comprehensive runtime qualification. Generated runtime diagnostic artifacts are public; no sensitive data may be used.
