# Research-Actions

Execution host for the authorized research software CI, scoped coordination and VNPT benchmark. Private source, requests, evidence and credentials stay in their authorized repositories.

## Automatic entrypoints

| Purpose | Unique marker on main | Commit message |
|---|---|---|
| Pinned offline regression | `requests/offline/*.json` | `regression: FULL_REIMPLE_SHA` or `vnpt-regression: FULL_VNPT_SHA` |
| Peer request after immutable private commit | `requests/coordinator/peer-run-*.json` | `peer: PROCESS_ID` |
| Existing remote peer compute | `requests/coordinator/compute-run-*.json` | `compute: peer PROCESS_ID` |

Routine execution requires no manual Run workflow. The offline job checks the pinned source and runs the existing fixed regression suite, with sanitized counts; no redundant hosted-runner arithmetic test or secret-readiness scan. Default source selection uses the existing PRIVATE_SOURCE_REPO/SHA variables when no explicit reviewed source SHA is supplied. Missing configuration is an explicit offline failure, not a green smoke-only substitute. No arbitrary commands, model calls or public private artifacts.

The coordinator has one writer group and scoped triggers; general compute ticks remain staged. The temporary collection-only schedule for `public-cpu-t4-20261228` was retired after both CPU/T4 jobs reached verified COMPLETE and the campaign FINISHED (registry revision 2392). This is separate from GPT continuation; scoped peer/compute push triggers are unchanged. VNPT uses its existing separate benchmark workflow. See [ReImple RESOURCE_MODEL](https://github.com/lhaochen118-ship-it/ReImple/blob/main/docs/RESOURCE_MODEL.md) and [HANDOFF](https://github.com/lhaochen118-ship-it/ReImple/blob/main/HANDOFF.md) for actual deployment, retry and acceptance evidence.

The sole research-cycle contract (three substantive cycles per normal GPT Chat/Work invocation, a checkpoint after each, two independent permitted hourly agents (A :00, B :30), one task each, separate chat/controller and checkpoint, one shared ranked portfolio with disjoint direction claims, start alongside other processes, within actual runtime and quota limits, without catch-up) is [ReImple AGENTS](https://github.com/lhaochen118-ship-it/ReImple/blob/main/AGENTS.md). Actions does not impersonate GPT or add a competing model scheduler. Preserve provider-authorized scope and single-writer ownership; paused private writers remain inactive.

The coordinator keeps shared resources and peer receipts in its [canonical state layout](https://github.com/lhaochen118-ship-it/ReImple/blob/main/docs/RESOURCE_MODEL.md). GPT refreshes the [branch Claude task record](https://github.com/lhaochen118-ship-it/ReImple/blob/main/docs/PEERS.md#branch-claude-task-record) with the project's existing GitHub permissions.
