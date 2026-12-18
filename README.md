# LeafCloud build action

Builds a LeafCloud app image into an OCI archive with `leaf ci build`, with no LeafCloud token in the build job.

## How it is used

LeafCloud writes the workflow for you during setup. For an app named `web` at the repository root, the generated workflow has three jobs:

```yaml
jobs:
  start:
    runs-on: ubuntu-latest
    permissions: { id-token: write }
    steps:
      - name: Install leaf (checked installer)
        shell: bash
        run: |
          set -euo pipefail
          curl -fsSL -o leaf-install.sh https://leafcloud.in/install-v1.sh
          echo '3dd535041d7d5cd8cc6ad70d303d34173609ac7a2574e8fa55a317f3788e9650  leaf-install.sh' | sha256sum -c -
          sh leaf-install.sh
      - name: Start deploy
        run: leaf ci start --app web --out "$RUNNER_TEMP/leafcloud"
      - uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4.6.2
        with:
          name: leafcloud-run-web
          path: ${{ runner.temp }}/leafcloud
          retention-days: 1
          if-no-files-found: error
  build:
    needs: start
    runs-on: ubuntu-latest
    permissions: { contents: read }
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
        with:
          persist-credentials: false
      - uses: actions/download-artifact@d3f86a106a0bac45b974a628896c90dbdf5c8093 # v4.3.0
        with:
          name: leafcloud-run-web
          path: ${{ runner.temp }}/leafcloud
      - uses: leafcloud-in/deploy-action@v1
        with:
          app: web
          in: ${{ runner.temp }}/leafcloud
          archive: ${{ runner.temp }}/leafcloud/image.oci
          artifact: leafcloud-image-web
  deploy:
    needs: build
    runs-on: ubuntu-latest
    permissions: { id-token: write }
    steps:
      - name: Install leaf (checked installer)
        shell: bash
        run: |
          set -euo pipefail
          curl -fsSL -o leaf-install.sh https://leafcloud.in/install-v1.sh
          echo '3dd535041d7d5cd8cc6ad70d303d34173609ac7a2574e8fa55a317f3788e9650  leaf-install.sh' | sha256sum -c -
          sh leaf-install.sh
      - uses: actions/download-artifact@d3f86a106a0bac45b974a628896c90dbdf5c8093 # v4.3.0
        with:
          name: leafcloud-run-web
          path: ${{ runner.temp }}/leafcloud
      - uses: actions/download-artifact@d3f86a106a0bac45b974a628896c90dbdf5c8093 # v4.3.0
        with:
          name: leafcloud-image-web
          path: ${{ runner.temp }}/leafcloud
      - name: Deploy
        run: leaf ci deploy --app web --archive "$RUNNER_TEMP/leafcloud/image.oci" --in "$RUNNER_TEMP/leafcloud"
```

The `start` job opens the deploy run and uploads the run folder. The `build` job downloads it, runs this action to build the image, and uploads the OCI archive. The `deploy` job downloads the archive and runs `leaf ci deploy`.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `app` | yes | — | The LeafCloud app this workflow deploys. |
| `folder` | no | — | The app's folder in the repository. Defaults to the current folder. |
| `dockerfile` | no | — | The Dockerfile to build. Defaults to `Dockerfile` in the app folder. |
| `context` | no | — | The build context. Defaults to the app folder. |
| `in` | no | `${{ runner.temp }}/leafcloud` | Folder holding run.json, progress-token and build.env from `leaf ci start`. |
| `archive` | no | `${{ runner.temp }}/leafcloud/image.oci` | Where the OCI archive is written. |
| `artifact` | no | `leafcloud-image` | Name of the artifact the image archive is uploaded under. |

## Security

- The build job has no `id-token` permission and no LeafCloud token. It never exchanges a GitHub OIDC token; `leaf ci build` uses only the progress-only token in the run folder. The `start` and `deploy` jobs hold `id-token: write`.
- Your code runs only in the build job. The `start` and `deploy` jobs do not check out the repository and run only fixed `leaf` steps.
- The run folder lives in `$RUNNER_TEMP`, outside the workspace (default `${{ runner.temp }}/leafcloud`). It holds `run.json`, `progress-token` and `build.env` from `leaf ci start`.
- The installer is pinned by SHA-256. `action.yml` fixes the installer URL (`https://leafcloud.in/install-v1.sh`) and its SHA-256, and checks the downloaded script against that digest before running it.
- `leaf` binaries are signed and verified by the installer. The installer verifies the minisign signature (Ed25519) over `SHA256SUMS`, then checks the archive against it before installing `leaf`.
- Third-party actions are pinned to full commit SHAs, in this action and in the generated workflow.

## Versioning

`v1` is moved to the newest `v1.x.y` only after its end-to-end test passes. Pin a full tag or a commit SHA if you prefer.

## Support

See [Deploy from CI](https://leafcloud.in/docs/automation/ci/). Contact: [admin@leafcloud.in](mailto:admin@leafcloud.in).

## License

License: MIT.
