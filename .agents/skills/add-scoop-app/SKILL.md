---
name: add-scoop-app
description: >-
  Use this skill when the user wants to add a new Windows application or update
  an existing manifest in this Scoop bucket from a GitHub release URL,
  repository link, or official download page.
---

# Add or Update a Scoop App Manifest

Follow this runbook whenever adding a new software package to `bucket/` or updating an existing one. Always obey the repository rules in [AGENTS.md](../../../AGENTS.md).

## Workflow

### 1. Gather Verified Metadata
- For GitHub projects, query the GitHub REST API (prefer `api.github.com` over `raw.githubusercontent.com`):
  - Repo info: `curl.exe -sSL https://api.github.com/repos/<owner>/<repo>`
  - Latest or tagged release: `curl.exe -sSL https://api.github.com/repos/<owner>/<repo>/releases/latest` (or `/tags/<tag>`)
- Extract:
  - `version` (strip leading `v` from `tag_name`)
  - `description` (concise, no trailing period)
  - `homepage` (prefer repo `homepage`; fallback to `html_url`)
  - `license` (`license.spdx_id`; if `NOASSERTION` or null, check `LICENSE` file)
  - Windows release assets (`name`, `browser_download_url`, `digest`)
- For non-GitHub downloads, inspect the download page, verify the final download URL, and compute the real SHA-256 hash (`Get-FileHash -Algorithm SHA256` or `sha256sum`). Never fabricate hashes.

### 2. Inspect Package Layout & Runtime Behavior
- Choose the cleanest Windows asset in priority order:
  1. Portable archive (`.zip`, `.7z`, `.tar.gz`)
  2. Standalone portable `.exe`
  3. Installer (Inno Setup `.exe`, `.msi`, NSIS `.exe`)
- Verify the archive's internal directory tree before writing `extract_dir`, `bin`, or `shortcuts`:
  - Check the upstream build/release script or workflow (e.g., `.github/workflows/release.yml`, `tools/release.go`), **or** list archive entries directly (`tar -tf` / `7z l` / Python `zipfile`).
  - If all files sit under a single top-level folder (e.g., `OpenBar/OpenBar.exe`), set `"extract_dir": "OpenBar"`.
- Check where the app stores user settings:
  - Stored next to the executable -> configure `"persist"` so Scoop upgrades do not wipe user data.
  - Stored under `%APPDATA%` or `%LOCALAPPDATA%` -> usually no `"persist"` needed.

### 3. Write the Manifest
- Choose the matching template from [manifest-templates.md](./references/manifest-templates.md).
- Save to `bucket/<app-name>.json` (lowercase, hyphen-separated).
- Enforce:
  - 4-space indentation, UTF-8 without BOM, LF line endings, trailing newline.
  - Standard Scoop field order defined in `AGENTS.md`.
  - Both `checkver` and `autoupdate` configured (if the release provides a `SHA256SUMS` / `.sha256` file, configure `autoupdate.hash` to extract it automatically).

### 4. Validate
- Parse the manifest as JSON to confirm zero syntax errors (e.g., `python -m json.tool bucket/<app-name>.json`).
- Verify `version`, `url`, `hash`, `extract_dir`, `bin`, `shortcuts`, `checkver`, and `autoupdate` match the real upstream release.
- When running on a machine with Scoop + network access, run:
  - `.\bin\checkver.ps1 <app-name>`
  - `.\bin\checkhashes.ps1 <app-name>`
  - `.\bin\formatjson.ps1 <app-name>`

### 5. Commit and Push Automatically
After validation passes, commit and push automatically without waiting for another prompt:
- Update the app table in `README.md` when adding a new app.
- Stage only the files modified for this app (`git add bucket/<app-name>.json README.md`).
- Commit using `feat(bucket): add <app-name> <version>` (or `chore(bucket): update <app-name> to <version>`).
- Sync before pushing because Excavator may have committed upstream updates:
  - `git pull --rebase origin main`
  - `git push origin main`
- If push fails, report the exact error and local commit hash.

### 6. Report in the Fixed Format
Reply to the user strictly following **Section 4 (固定回复输出格式)** of `AGENTS.md`.
