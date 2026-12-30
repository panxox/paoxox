---
description: Scoop Bucket 维护规则与新增/更新软件 manifest 的 Agent 固定执行格式
---

# Scoop Bucket Agent 维护规范（固定格式）

本仓库为个人 Scoop Bucket。每当用户提供一个软件链接（例如 GitHub Release、GitHub 仓库、官网下载页）或要求新增/更新软件时，Agent **必须**严格按照本规范执行，不得随意变更结构或遗漏校验项。

---

## 一、固定执行流程（SOP）

### Step 1：采集真实元数据（禁止凭空编造）
- 若来源是 GitHub 仓库/Release，优先调用 GitHub API 获取准确信息：
  - 仓库信息：`https://api.github.com/repos/<owner>/<repo>`（获取 `description`、`homepage`、`license.spdx_id`）
  - Release 信息：`https://api.github.com/repos/<owner>/<repo>/releases/latest` 或 `/releases/tags/<tag>`（获取 `tag_name`、所有 `assets` 的 `name`、`browser_download_url`、`digest`）
- 记录资产的真实 **SHA-256**（优先使用 GitHub API 返回的 `digest` 字段去掉 `sha256:` 前缀，其次从官方 `SHA256SUMS` / checksum 文件提取，否则下载后用 `Get-FileHash -Algorithm SHA256` 计算）。

### Step 2：挑选 Windows 资产并核实包内结构
- **资产选择优先级**：
  1. 便携压缩包（`.zip` / `.7z` / `.tar.gz`）
  2. 单文件可执行程序（`.exe` 绿色版）
  3. 标准安装程序（Inno Setup `.exe`、`msi`、NSIS `.exe`）
- **架构匹配**：优先支持 `64bit`（`x64` / `amd64` / `x86_64`）；若官方同时提供 `arm64` 或 `32bit`（`x86` / `386`），一并写入 `architecture`。
- **必须核实包内路径与配置位置**：
  - 确认压缩包内是否多套了一层顶层目录（例如 `OpenBar/OpenBar.exe` → 必须配置 `"extract_dir": "OpenBar"`）。
  - 确认主程序精确文件名（区分大小写习惯），用于 `bin`（命令行启动）和/或 `shortcuts`（GUI 开始菜单快捷方式）。
  - 确认配置/数据目录：若软件把配置存在安装目录内（便携模式），必须配置 `persist`；若存在 `%APPDATA%` / `%LOCALAPPDATA%`，一般无需 `persist`。

### Step 3：按固定规范生成 Manifest
- **文件路径**：`bucket/<app-name>.json`
  - 文件名全小写，仅使用字母、数字和连字符 `-`（不含版本号）。
- **文本格式**：UTF-8（无 BOM）、4 空格缩进、结尾保留一个换行符、无多余逗号。
- **字段规则**：
  - `version`：去掉前导 `v`（如 `v0.20.11` → `"0.20.11"`）。
  - `description`：简明一句话描述，**末尾不加句号**。
  - `homepage`：优先官方主页，无官网则填 GitHub 仓库地址。
  - `license`：使用 SPDX 标识符（如 `"MIT"`、`"Apache-2.0"`、`"GPL-3.0-only"`）；非开源免费软件填 `"Freeware"` 或对象 `{ "identifier": "Proprietary", "url": "..." }`。
  - `hash`：64 位小写十六进制 SHA-256（Scoop 默认算法为 sha256，无需写 `sha256:` 前缀）。
  - `checkver` 与 `autoupdate`：**必填**。GitHub 项目优先使用 `"checkver": { "github": "https://github.com/<owner>/<repo>" }`，配合 `autoupdate` 中的 `$version` 变量，确保 GitHub Actions Excavator 自动追更。

### Step 4：本地校验
完成写入后，按条件执行校验：
1. 校验 JSON 语法有效且符合 Scoop Schema 字段规范。
2. 若本机网络与 Scoop 环境可用，运行：
   - `.\bin\checkver.ps1 <app-name>`（验证版本抓取规则生效）
   - `.\bin\checkhashes.ps1 <app-name>`（验证下载链接与 hash 匹配）
   - `scoop install .\bucket\<app-name>.json`（可选，实机测试安装与卸载）

### Step 5：自动提交并推送到 GitHub 仓库
本地校验通过后，**必须**自动完成提交并推送到远端仓库（无需再询问用户）：
1. 同步更新 `README.md` 中的软件清单表格（如适用）。
2. 仅暂存本次任务变更的文件（如 `bucket/<app-name>.json`、`README.md`），严禁暂存或改动无关文件。
3. 使用规范提交信息：
   - 新增：`feat(bucket): add <app-name> <version>`
   - 更新：`chore(bucket): update <app-name> to <version>`
4. 因仓库启用了 GitHub Actions Excavator 自动追更，推送前先执行 `git pull --rebase origin main`，再执行 `git push origin main`。
5. 若网络或鉴权原因导致推送失败，必须如实汇报报错与本地 commit hash，不得谎称已推送。

### Step 6：按固定模板回复用户
每次新增或更新软件并完成推送后，必须使用下方「四、固定回复输出格式」向用户汇报。

---

## 二、Manifest 固定字段顺序与标准模板

编写 `bucket/<app-name>.json` 时，字段严格按以下顺序排列（按需省略不适用字段）：

```json
{
    "version": "1.0.0",
    "description": "Concise one-line description without trailing period",
    "homepage": "https://example.com",
    "license": "MIT",
    "notes": [],
    "depends": [],
    "suggest": {},
    "architecture": {
        "64bit": {
            "url": "https://github.com/<owner>/<repo>/releases/download/v1.0.0/<asset-x64>.zip",
            "hash": "<64-char-lowercase-sha256>"
        }
    },
    "extract_dir": "",
    "innosetup": false,
    "pre_install": [],
    "installer": {},
    "post_install": [],
    "bin": "App.exe",
    "shortcuts": [
        [
            "App.exe",
            "App Display Name"
        ]
    ],
    "persist": [],
    "checkver": {
        "github": "https://github.com/<owner>/<repo>"
    },
    "autoupdate": {
        "architecture": {
            "64bit": {
                "url": "https://github.com/<owner>/<repo>/releases/download/v$version/<asset-x64>.zip"
            }
        }
    }
}
```

> 更多打包类型（单文件 `.exe`、Inno Setup、NSIS/7z 解包、多架构 + checksum 文件）的模板见 `.agents/skills/add-scoop-app/references/manifest-templates.md`。

---

## 三、红线约束（严禁违反）

1. **严禁伪造或猜测 `hash`**：拿不到真实 SHA-256 时必须明确告知用户并停止，不得编造占位哈希。
2. **严禁盲写 `extract_dir` / `bin` / `shortcuts`**：必须通过检查发版脚本、README 或压缩包目录列表确认真实内部路径。
3. **严禁遗漏 `checkver` 与 `autoupdate`**：除非上游完全无版本页（此时须在回复中说明原因）。
4. **严禁在 `description` 末尾加句号**，严禁在 `version` 中保留前导 `v`。
5. **严禁改动与本次任务无关的其他软件 manifest**。

---

## 四、固定回复输出格式

每次完成新增或更新后，Agent 回复必须包含以下 4 个部分：

```markdown
### 已添加/更新：<App Name> (`<app-name>`)

| 字段 | 内容 |
| --- | --- |
| Manifest | `[bucket/<app-name>.json](file:///...)` |
| 版本 | `<version>` |
| 许可证 | `<license>` |
| 资产类型 | `<zip / exe / innosetup / msi>`（架构：`<64bit / arm64>`） |
| SHA-256 | `<hash>`（来源：`<GitHub API digest / 官方 checksum / 本地计算>`） |
| 自动更新 | `checkver` + `autoupdate` 已配置 |
| Git 推送 | 已推送至 `origin/main`（commit: `<short-hash>`） |

#### 安装与验证命令
```powershell
# 从远程 bucket 更新并安装
scoop update
scoop install paoxox/<app-name>

# 本地直接测试安装与校验
scoop install .\bucket\<app-name>.json
.\bin\checkver.ps1 <app-name>
.\bin\checkhashes.ps1 <app-name>
```

#### 校验结果
- JSON 语法：通过 / 未通过
- 压缩包结构与入口路径：已核实（说明 `extract_dir`、`bin`、`shortcuts`）
- 持久化配置（`persist`）：需要 / 无需（说明配置目录位置）

#### 注意事项（如有）
- 列出依赖（如 `7zip`）、杀软误报提示、自更新冲突提示等；无则写“无”。
```
