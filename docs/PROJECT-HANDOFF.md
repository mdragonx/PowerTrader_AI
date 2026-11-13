# Project recovery and AI handoff

Reviewed: 2026-11-13 UTC. This public document uses repository/public-PR evidence only. It is not trading advice, permission to trade, or confirmation of a running deployment.

## Identity and baseline

This is the `mdragonx/PowerTrader_AI` Python repository, including Bitso migration and MXN-primary accounting changes. Do not confuse it with PowerTrader_AI_Bitso_Offline, PowerTrader-AI-Bitso-Edition or other Bitso repositories. No mapping to an external project alias is established here.

Inspected main: [a85d3138263d0e7f236faa9b995fe01cd5998680](https://github.com/mdragonx/PowerTrader_AI/commit/a85d3138263d0e7f236faa9b995fe01cd5998680).
[PR #13](https://github.com/mdragonx/PowerTrader_AI/pull/13) is **merged**, not pending implementation. It follows the Bitso balance/API changes in [PR #12](https://github.com/mdragonx/PowerTrader_AI/pull/12). [RELEASE_CANDIDATE.md](../RELEASE_CANDIDATE.md) labels the Bitso migration a release candidate; that short marker is not acceptance evidence.

## Purpose and architecture

The inherited [README](../README.md) describes a multi-timeframe pattern-memory predictor and tiered dollar-cost averaging with trailing profit behavior. Those descriptions and strategy opinions are not evidence of profitability or suitability.

| Component | Role described by the source documentation |
|---|---|
| [pt_hub.py](../pt_hub.py) | Desktop hub, settings, process coordination and displayed balances/charts |
| [pt_trainer.py](../pt_trainer.py) | Builds historical pattern memory |
| [pt_thinker.py](../pt_thinker.py) | Produces multi-timeframe signals from trained memory |
| [pt_trader.py](../pt_trader.py) | Trading/accounting workflow |
| [requirements.txt](../requirements.txt) | Dependency manifest |
| Per-coin directories and memory/weight files | Model/runtime-related artifacts; distinguish source assets from fresh generated evidence |

The README says the hub starts thinker and trader processes. **Do not use that startup path for a harmless smoke test:** the README explicitly warns that the software places real trades automatically. A verified paper-mode harness was not established in this review.

## Decisions to retain

PR #13 makes **MXN the primary accounting/display currency**, with USD as secondary converted information. Its public description covers currency metadata in ledger/trade-history payloads, FX conversion and chart/hub labels. Preserve the distinction between the accounting currency and a converted display value.

The README still presents an optional quote-currency override. Reconcile that text with the merged MXN-primary implementation before following it; do not undo the merged behavior based only on older prose.

The source README discusses a strategy without a stop loss. Preserve the historical description without treating it as a recommendation or extending it to other projects. Any change in risk/execution behavior is a separate scoped engineering decision.

## Evidence boundary and pending acceptance

PR #13 explicitly says automated tests were **not executed** for that change. The source tree reviewed here contains no test suite or CI workflow paths. This documentation review also ran no program, dependency installation, GUI session, exchange call or trading action.

Therefore the merged implementation is established, but current balance correctness, FX behavior, end-to-end execution, recovery and operational acceptance remain unverified. A successful merge and a release-candidate marker do not close those gates.

## Safe continuation plan

1. Record the exact branch/SHA and inspect local changes before editing. Read the README, release marker and PR #13; preserve upstream attribution and license.
2. Work in a clean isolated copy with no real exchange credentials or account data. Inventory the source/runtime boundary before copying per-coin files or generated state. Never publish account records or key values.
3. Review the Python/dependency requirements and supported interpreter versions. The current dependency file is unpinned and still lists kucoin-python alongside requests, psutil, matplotlib and colorama; determine what the Bitso path actually requires rather than assuming a clean reproducible install.
4. Begin with syntax/static checks and dependency review. Do not start the hub, trainer or trader merely to see if it opens. Inspect import-time effects before importing modules in a test harness.
5. Build deterministic offline fixtures and mock exchange interfaces before runtime tests. Verify no network order endpoint can be reached during tests; do not invent a paper-mode flag that has not been implemented and verified.
6. Validate MXN primary/USD secondary displays against fixed FX inputs, absent/stale FX quotes, balances, fee handling, realized P&L, ledger persistence and restart/replay. Separate native amounts from converted values and prevent double conversion.
7. Test hub/thinker/trader coordination, partial process startup, repeated start/stop and recovery in a non-trading harness. Treat an ambiguous external operation as requiring reconciliation, not automatic resubmission.
8. For any later authorized runtime deployment, preserve a protected backup of configuration and state, establish a tested restore path, and verify the selected revision. Do not overwrite newer runtime state with repository copies or automatically upgrade a running instance.

## Next bounded deliverable

A reproducible **offline MXN/USD regression suite** for the merged PR #13 behavior, accompanied by a dependency/interpreter matrix and corrected setup documentation. Required evidence: tested SHA, exact commands, expected/actual fixture outcomes, failed or not-run checks, and remaining limitations. No live account or real order is needed for this deliverable.

## Resume prompt

“Read docs/PROJECT-HANDOFF.md, README.md, RELEASE_CANDIDATE.md and PR #13. Confirm the current SHA and preserve existing changes. Work only on the agreed bounded task. Use synthetic data and offline mocks; do not start live trading or import real credentials. Report changed files, commands actually run, results, limitations and the next dependency. Do not declare release readiness from a merge alone.”

Update this handoff when new evidence supersedes it, retaining historical source links. Store private operational information separately, never in this public repository.
