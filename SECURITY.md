# Security

## Supported versions

| Version | Supported |
| --- | --- |
| v1 | Yes |

## Reporting a vulnerability

Please do not report vulnerabilities in public issues. Email them privately to [admin@leafcloud.in](mailto:admin@leafcloud.in).

Include:

- the affected version (tag or commit SHA);
- a description of the issue and its impact;
- steps to reproduce it, including any relevant workflow excerpt.

Do not include LeafCloud tokens or other secrets in your report. We aim to reply within 3 working days.

## Security model

- The build job has no `id-token` permission and no LeafCloud token. It never exchanges a GitHub OIDC token; `leaf ci build` uses only the progress-only token in the run folder. The `start` and `deploy` jobs hold `id-token: write`.
- Your code runs only in the build job. The `start` and `deploy` jobs do not check out the repository and run only fixed `leaf` steps.
- The run folder lives in `$RUNNER_TEMP`, outside the workspace (default `${{ runner.temp }}/leafcloud`). It holds `run.json`, `progress-token` and `build.env` from `leaf ci start`.
- The installer is pinned by SHA-256. `action.yml` fixes the installer URL (`https://leafcloud.in/install-v1.sh`) and its SHA-256, and checks the downloaded script against that digest before running it.
- `leaf` binaries are signed and verified by the installer. The installer verifies the minisign signature (Ed25519) over `SHA256SUMS`, then checks the archive against it before installing `leaf`.
- Third-party actions are pinned to full commit SHAs, in this action and in the generated workflow.
