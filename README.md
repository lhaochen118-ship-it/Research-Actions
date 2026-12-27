# Research-Actions

Public execution host for permitted software development/testing CI. Private code, job requests, research results, credentials and competition submissions remain in their authorized private repositories.

## Current workflow

- Hosted CPU smoke test: automatic on changes to the offline workflow or an added marker under `requests/offline/`; no external credentials or private code.
- Pinned private regression: configure `PRIVATE_SOURCE_REPO` and `PRIVATE_SOURCE_SHA` as repository variables and `PRIVATE_SOURCE_READ_TOKEN` as a repository secret (fine-grained Contents read access to the single authorized source repository). Use a reviewed full commit SHA. Run manually on main or add a unique marker under `requests/offline/` containing no private payload. The fixed commands run the existing Python harness suite or the existing Node coordinator syntax and regression suites. No arbitrary command is accepted. Raw test/checkout logs stay temporary; only PASS/FAIL is printed. No upload of public artifacts.

If the source variables are not configured, a push runs only the public smoke. Manual dispatch requires complete source configuration. The public workflow does not run live experiments, use model API keys or coordinate external compute. Do not copy private histories here. No private workflow has been disabled by this bootstrap.

Use GitHub-hosted runners for development/testing in accordance with GitHub and provider limits. Do not replay existing experiments or enable a second coordinator.
