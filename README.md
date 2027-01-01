# Research-Actions

Execution host for the authorized research software CI, scoped coordination and VNPT benchmark. Private source, requests, evidence and credentials stay in their authorized repositories.

The default Scheduled Claude destination for new peer dispatches is configured in `coordinator.yml`: repository secrets `REIMPLE_CLAUDE_FIRE_URL_2` and `REIMPLE_CLAUDE_FIRE_TOKEN_2` are mapped to the existing runtime environment names `REIMPLE_CLAUDE_FIRE_URL` and `REIMPLE_CLAUDE_FIRE_TOKEN`. The original secret pair remains untouched and is not a fallback; use it only on explicit operator instruction. Existing sessions, immutable dispatches and receipts are not migrated or replayed. Never print either secret. Verify the new destination on the next legitimate dispatch, not by duplicating a task.

## Automatic entrypoints

| Purpose | Unique marker on main | Commit message |
|---|---|---|
| Pinned offline regression | `requests/offline/*.json` | `regression: FULL_REIMPLE_SHA` or `vnpt-regression: FULL_VNPT_SHA` |
| Peer request after immutable private commit | `requests/coordinator/peer-run-*.json` | `peer: PROCESS_ID` |
| Existing remote peer compute | `requests/coordinator/compute-run-*.json` | `compute: peer PROCESS_ID` |
| Explicit recovery of existing authorized peers (same path as cron) | `requests/coordinator/peer-run-*.json` | `peer: --reconcile` |

Routine execution requires no manual Run workflow. The offline job checks the pinned source and runs the existing fixed regression suite, with sanitized counts; no redundant hosted-runner arithmetic test or secret-readiness scan. Default source selection uses the existing PRIVATE_SOURCE_REPO/SHA variables when no explicit reviewed source SHA is supplied. Missing configuration is an explicit offline failure, not a green smoke-only substitute. No arbitrary commands, model calls or public private artifacts.

The coordinator uses the same writer group for scoped triggers and scheduled recovery at minutes 07, 22, 37 and 52 each hour (UTC; also GMT+7 minute offsets). Scheduled runs and explicit `--reconcile` invocations (push marker or manual workflow input `process_id`) collect/advance only already-authorized remote peer compute, then reconcile existing peer requests, dispatches and verified CODE returns. Relayed CODE bytes receive the normal canonical receipt on the next sweep; no automatic scientific REVIEW, new OPEN, ownership change, or GPT invocation is introduced. General compute ticks remain staged. The temporary collection-only schedule for `public-cpu-t4-20261228` was retired after both CPU/T4 jobs reached verified COMPLETE and the campaign FINISHED (registry revision 2392). This is separate from GPT continuation; scoped peer/compute push triggers are unchanged. VNPT uses its existing separate benchmark workflow. See [ReImple RESOURCE_MODEL](https://github.com/lhaochen118-ship-it/ReImple/blob/main/docs/RESOURCE_MODEL.md) and [HANDOFF](https://github.com/lhaochen118-ship-it/ReImple/blob/main/HANDOFF.md) for actual deployment, retry and acceptance evidence.

GPT scheduling and execution policy are owned solely by the [ReImple operating contract](https://github.com/lhaochen118-ship-it/ReImple/blob/main/AGENTS.md). Start initial/manual research immediately, finish the configured N cycles whenever feasible, and preserve the hourly task and original chat. Actions runs only authorized peer/compute work and tests; it neither schedules nor impersonates GPT. Independent Claude overflow follows ReImple PEERS; preserve single-writer ownership.

The coordinator keeps shared resources and peer receipts in its [canonical state layout](https://github.com/lhaochen118-ship-it/ReImple/blob/main/docs/RESOURCE_MODEL.md). GPT refreshes the [branch Claude task record](https://github.com/lhaochen118-ship-it/ReImple/blob/main/docs/PEERS.md#branch-claude-task-record) with the project's existing GitHub permissions.
