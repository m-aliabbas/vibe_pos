# Building and Publishing VibePOS for Windows

The Windows installer is built on a temporary GitHub-hosted Windows machine. Version tags publish customer downloads to the public `m-aliabbas/vibepos-releases` repository; customers never receive this source repository.

## One-time GitHub setup

1. Confirm the GitHub repository is **Private** under **Settings → General → Change repository visibility**.
2. Encode `backend/.env` without printing it to the terminal:

   ```bash
   base64 < backend/.env | tr -d '\n' | pbcopy
   ```

3. In GitHub, open **Settings → Secrets and variables → Actions → New repository secret**.
4. Name the secret `TAURI_ENV_FILE_BASE64` and paste the clipboard value.
5. Add a fine-grained GitHub token as `RELEASE_REPO_TOKEN`. Give it access only to `m-aliabbas/vibepos-releases` with **Contents: Read and write** permission. This secret lets the private source workflow publish assets to the public release-only repository.

The workflow recreates `frontend/src-tauri/bin/.env` only inside the temporary Windows runner. The value is not committed or uploaded as a separate artifact.

The packaged backend stores runtime state under `%LOCALAPPDATA%\VibePOS\data`, outside the installation directory, so installing a newer version cannot replace customer data. On the first upgraded launch, an existing legacy bundled database is copied forward automatically. The `bin/data/` directory is retained only as an optional seed/migration source. If a specific initial data payload is required, zip the **contents** of that directory, Base64-encode the ZIP, and save it as the optional `TAURI_DATA_ARCHIVE_BASE64` Actions secret. Do not put a real customer's database or WhatsApp session in this payload.

## Make a test build

1. Push these files to the private repository.
2. Open the repository's **Actions** tab.
3. Select **Windows Release**.
4. Choose **Run workflow**.
5. When it finishes, download `VibePOS-Windows-...` from the workflow's **Artifacts** section.

A manual run never publishes a release. It creates an installer artifact retained for 90 days, including a preview of `latest.json`.

## Make a versioned release

Set the next version with one command; it updates the frontend, both Tauri configurations, and both Rust lock files:

```bash
cd frontend
npm run set:version -- 1.0.20
cd ..
git add frontend/package.json frontend/package-lock.json frontend/src-tauri
git commit -m "release: v1.0.20"
```

After updating and committing the version, create and push a matching tag:

```bash
git tag v1.0.20
git push origin v1.0.20
```

The workflow builds the installer and automatically publishes the release to `m-aliabbas/vibepos-releases`. The in-app **Application Updates** page discovers it through the permanent URL:

```text
https://github.com/m-aliabbas/vibepos-releases/releases/latest/download/latest.json
```

The bundled Next.js server fetches this URL for the desktop UI so GitHub's release-asset redirects do not depend on browser CORS behavior. To use a different manifest source for a custom build, set the server-side `UPDATE_MANIFEST_SOURCE_URL` environment variable.

Only push a version tag after the corresponding commit has passed release testing. Re-running the tagged workflow replaces the assets for that same release.

## Public release files

- Windows NSIS setup executable
- `latest.json` consumed by the in-app update checker
- `SHA256SUMS.txt`

GitHub automatically adds **Source code (zip)** and **Source code (tar.gz)** links to every release. They contain the tagged contents of the public `vibepos-releases` repository, not this private application repository. The release workflow refuses to publish if that public repository contains anything except its harmless `README.md`.

## Private workflow artifact files

Manual and tagged builds retain a private GitHub Actions artifact for diagnosis. It contains the three public release files plus:

- `build-manifest.json` with the commit, tool versions, lock-file hashes, and installer hash
- `python-packages.txt` with the installed Python package versions

The workflow currently produces an unsigned installer and publishes its SHA-256 checksum. Windows Authenticode signing should be added after obtaining a certificate; the certificate and password must be stored only as GitHub Actions secrets.

## Updating Python packages deliberately

Normal releases install `backend/requirements-windows.lock`, so package versions cannot change during a build. When intentionally upgrading a direct dependency, update `backend/win_requirements.txt`, regenerate the lock, test it, and commit both files together:

When upgrading `neonize`, also check its bundled protobuf gencode version: neonize 0.13.0 declares `protobuf>=6.32.1` but its generated code needs protobuf 7.36.0 or newer, so `protobuf` is pinned to 7.x. neonize 0.14.0 and newer need `httpx>=0.29.0`, which conflicts with firebase-admin 7.x (`httpx==0.28.1`), so stay on 0.13.0 until firebase-admin relaxes that pin. WhatsApp rejects old clients with "Client outdated (405)" (seen with 0.9.0 on 2026-12-27); the fix is a newer neonize. `PyDrive2` is pinned to 1.21.1 because 1.21.3 caps `cryptography<44`, which conflicts with neonize. `build_windows.ps1` verifies the neonize DLL and imports before building and stops if they do not match.

```bash
python -m pip install uv==0.8.22
uv pip compile backend/win_requirements.txt \
  --python-version 3.12 \
  --python-platform x86_64-pc-windows-msvc \
  --output-file backend/requirements-windows.lock
```
