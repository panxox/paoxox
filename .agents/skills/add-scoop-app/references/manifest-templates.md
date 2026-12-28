# Scoop Manifest Templates

Use the template matching the upstream Windows asset type. Keep 4-space indentation and exact Scoop field order.

---

## 1. Portable ZIP / 7z (GUI + CLI, with top-level folder)

Example: `OpenBar` (`OpenBar-v0.20.11-windows-x64.zip` contains `OpenBar/OpenBar.exe`).

```json
{
    "version": "0.20.11",
    "description": "Open-source native desktop TradingView alternative built with Go + MyGo",
    "homepage": "https://margbug01.github.io/OpenBar/",
    "license": "MIT",
    "architecture": {
        "64bit": {
            "url": "https://github.com/margbug01/OpenBar/releases/download/v0.20.11/OpenBar-v0.20.11-windows-x64.zip",
            "hash": "841795e1ac909cd484dd64c357468a02eafe8f6bff8897639ab5df7cf14090bb"
        }
    },
    "extract_dir": "OpenBar",
    "bin": "OpenBar.exe",
    "shortcuts": [
        [
            "OpenBar.exe",
            "OpenBar"
        ]
    ],
    "checkver": {
        "github": "https://github.com/margbug01/OpenBar"
    },
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://github.com/margbug01/OpenBar/releases/download/v$version/OpenBar-v$version-windows-x64.zip"
            }
        }
    }
}
```

> If the ZIP puts `App.exe` directly at the archive root, omit `"extract_dir"`.
> If the archive is `.7z`, Scoop automatically uses `7zip` if installed; no extra config needed.

---

## 2. Standalone Single `.exe` (CLI or GUI)

Use `#/target.exe` URL fragment when the upstream asset filename includes a version or arch suffix so Scoop renames it cleanly on download.

```json
{
    "version": "1.2.3",
    "description": "Single-binary Windows utility",
    "homepage": "https://github.com/owner/repo",
    "license": "MIT",
    "architecture": {
        "64bit": {
            "url": "https://github.com/owner/repo/releases/download/v1.2.3/tool-windows-amd64.exe#/tool.exe",
            "hash": "<64-char-sha256>"
        }
    },
    "bin": "tool.exe",
    "checkver": "github",
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://github.com/owner/repo/releases/download/v$version/tool-windows-amd64.exe#/tool.exe"
            }
        }
    }
}
```

> Note: `"checkver": "github"` works directly when `"homepage"` is the GitHub repo URL `https://github.com/owner/repo`. When `"homepage"` is a custom website, use `"checkver": { "github": "https://github.com/owner/repo" }`.

---

## 3. Inno Setup Installer (`.exe`)

Scoop extracts Inno Setup installers natively using `innounp` when `"innosetup": true` is set (no UAC prompt, fully portable).

```json
{
    "version": "1.2.3",
    "description": "Desktop app distributed via Inno Setup",
    "homepage": "https://example.com",
    "license": "MIT",
    "architecture": {
        "64bit": {
            "url": "https://github.com/owner/repo/releases/download/v1.2.3/App-Setup-1.2.3.exe",
            "hash": "<64-char-sha256>"
        }
    },
    "innosetup": true,
    "bin": "App.exe",
    "shortcuts": [
        [
            "App.exe",
            "App"
        ]
    ],
    "checkver": {
        "github": "https://github.com/owner/repo"
    },
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://github.com/owner/repo/releases/download/v$version/App-Setup-$version.exe"
            }
        }
    }
}
```

---

## 4. NSIS / Electron Installer (Unpack via 7zip)

Append `#/dl.7z` so Scoop extracts the NSIS wrapper, then expand the nested `$PLUGINSDIR/app-64.7z` inside `pre_install`.

```json
{
    "version": "1.2.3",
    "description": "Electron desktop app distributed as NSIS installer",
    "homepage": "https://example.com",
    "license": "MIT",
    "architecture": {
        "64bit": {
            "url": "https://github.com/owner/repo/releases/download/v1.2.3/App-Setup-1.2.3.exe#/dl.7z",
            "hash": "<64-char-sha256>",
            "pre_install": [
                "Expand-7zipArchive \"$dir\\`$PLUGINSDIR\\app-64.7z\" \"$dir\"",
                "Remove-Item \"$dir\\`$PLUGINSDIR\", \"$dir\\Uninst*\" -Force -Recurse"
            ]
        }
    },
    "shortcuts": [
        [
            "App.exe",
            "App"
        ]
    ],
    "checkver": {
        "github": "https://github.com/owner/repo"
    },
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://github.com/owner/repo/releases/download/v$version/App-Setup-$version.exe#/dl.7z"
            }
        }
    }
}
```

---

## 5. Multi-Architecture + Upstream Checksum File + Portable `persist`

Use this when the upstream release ships both `amd64` and `arm64` along with a `checksums.txt` file, and stores data in a local `data` folder.

```json
{
    "version": "1.2.3",
    "description": "Multi-arch portable app with local data directory",
    "homepage": "https://github.com/owner/repo",
    "license": "Apache-2.0",
    "architecture": {
        "64bit": {
            "url": "https://github.com/owner/repo/releases/download/v1.2.3/app_1.2.3_windows_amd64.zip",
            "hash": "<64-char-sha256-amd64>"
        },
        "arm64": {
            "url": "https://github.com/owner/repo/releases/download/v1.2.3/app_1.2.3_windows_arm64.zip",
            "hash": "<64-char-sha256-arm64>"
        }
    },
    "bin": "app.exe",
    "persist": "data",
    "checkver": "github",
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://github.com/owner/repo/releases/download/v$version/app_$version_windows_amd64.zip"
            },
            "arm64": {
                "url": "https://github.com/owner/repo/releases/download/v$version/app_$version_windows_arm64.zip"
            }
        },
        "hash": {
            "url": "$baseurl/checksums.txt"
        }
    }
}
```
