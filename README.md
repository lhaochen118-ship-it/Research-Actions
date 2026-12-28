# Research-Actions

Public execution host for permitted software development/testing CI. Private code, job requests, research results, credentials and competition submissions remain in their authorized private repositories.

## Current workflow

- Hosted CPU smoke test: automatic on changes to the offline workflow or an added marker under `requests/offline/`; no external credentials or private code.
- Pinned private regression: configure `PRIVATE_SOURCE_REPO` and `PRIVATE_SOURCE_SHA` as repository variables and `PRIVATE_SOURCE_READ_TOKEN` as a repository secret (fine-grained Contents read access to the single authorized source repository). Use a reviewed full commit SHA. Run manually on main or add a unique marker under `requests/offline/` containing no private payload. The fixed commands run the existing Python harness suite or the existing Node coordinator syntax and regression suites. No arbitrary command is accepted. For a new reviewed source commit, a main-branch push that triggers this workflow may use the exact commit message `regression: <full 40-character source SHA>`; otherwise the configured `PRIVATE_SOURCE_SHA` is used. No extra token or variable changes are required. Raw test/checkout logs stay temporary; only PASS/FAIL is printed. No upload of public artifacts.

If the source variables are not configured, an offline push runs only the public smoke. Manual dispatch requires complete source configuration. The offline regression workflow never calls model APIs.

- Scoped peer coordination: an authorized GPT controller commits its immutable request to private ReImple, then pushes a unique `requests/coordinator/peer-run-*.json` marker here with commit message `peer: <process_id>`. The existing coordinator starts automatically; no manual Run workflow is required. The peer route has live CPU/Claude evidence. For an accepted remote peer, a unique `requests/coordinator/compute-run-*.json` marker with message `compute: peer <process_id>` triggers the existing driver for that process only. General compute ticks remain staged. See ReImple RESOURCE_MODEL and HANDOFF for acceptance evidence.
- VNPT benchmark: the existing workflow runs approved configurations and stores original outputs and metrics privately. Do not expose keys, raw research data or competition submissions here.
- Idea/review cycles: the assigned GPT Chat or GPT Work uses its supported runtime continuation as required by the single [ReImple operating contract](https://github.com/lhaochen118-ship-it/ReImple/blob/main/AGENTS.md#mandatory-research-cycle-operator-directive-28-dec-2026). GitHub Actions handles authorized delegated execution; it does not impersonate the idea model or provide a competing periodic idea scheduler.

Do not copy private histories here. Private peer/research triggers are paused for the current cutover; preserve single-writer ownership.

Use GitHub-hosted runners for development/testing in accordance with GitHub and provider limits. Do not replay existing experiments or enable a second coordinator.
