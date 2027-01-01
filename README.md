# Personal Scoop Bucket

个人自建的 [Scoop](https://scoop.sh) 软件仓库，用于管理和自动更新日常使用的 Windows 软件。内置 `AGENTS.md` 与 `.agents/skills/add-scoop-app/`，以后只需把软件的 GitHub Release 链接发给 AI Agent，即可按固定格式自动生成标准 Manifest。

## 目录结构

```text
.
├── AGENTS.md                                  # Agent 固定工作流、字段顺序与回复格式规范
├── .agents/skills/add-scoop-app/              # Antigravity / Agent 专用添加软件 Skill 与模板库
│   ├── SKILL.md
│   └── references/manifest-templates.md
├── .github/workflows/
│   ├── ci.yml                                 # Push/PR 自动运行 Scoop 规范测试
│   └── excavator.yml                          # 每 4 小时自动检测 checkver 并更新版本
├── bin/                                       # Scoop 官方维护辅助脚本（checkver / checkhashes 等）
├── bucket/                                    # 软件 Manifest 清单目录
│   └── openbar.json
└── Scoop-Bucket.Tests.ps1                     # Pester 测试入口
```

## 当前收录软件

| 软件 | Manifest | 说明 |
| --- | --- | --- |
| OpenBar | `bucket/openbar.json` | 开源原生桌面 TradingView 替代看图软件（Go + MyGo） |
| RustGIS | `bucket/rustgis.json` | 纯 Rust 编写的高性能开源跨平台 GIS 软件（含 CLI） |
| ClearBar | `bucket/clearbar.json` | Windows 11 x64 任务栏美化工具（全透明、液态玻璃、高斯模糊等） |
| frame-rust | `bucket/frame-rust.json` | Rust 编写的轻量级 Windows 动态壁纸与桌面小组件引擎（支持 Wallpaper Engine / Live2D） |
| LiteMonitor | `bucket/litemonitor.json` | 轻量级可定制 Windows 桌面与任务栏硬件性能监控工具（CPU/GPU/内存/网速/FPS/插件） |

## 如何使用

### 1. 本地直接测试安装（无需先推送 GitHub）

```powershell
# 直接通过本地 JSON 清单安装
scoop install ".\bucket\openbar.json"

# 或先把本地目录临时注册为 bucket（需先 git init 并提交一次）
scoop bucket add mybucket "D:\Study\scoop bucket"
scoop install mybucket/openbar
```

### 2. 添加到 Scoop 并使用

```powershell
# 添加本 bucket
scoop bucket add paoxox https://github.com/panxox/paoxox

# 安装软件
scoop install paoxox/openbar
```

### 3. 开启 GitHub Actions 自动更新

在仓库 **Settings → Actions → General → Workflow permissions** 中开启 **Read and write permissions**，`.github/workflows/excavator.yml` 会每 4 小时自动检查上游新版本并提交更新。

## 如何用 Agent 添加新软件

在本仓库中打开 AI Agent，直接发送软件链接即可，例如：

> 帮我把这个软件加入 bucket：https://github.com/xxx/yyy/releases/latest

Agent 会自动读取 [AGENTS.md](AGENTS.md) 与 `.agents/skills/add-scoop-app/SKILL.md`，完成：
1. 获取真实版本、描述、主页、协议、下载地址与 SHA-256；
2. 核实压缩包内部目录与可执行文件路径；
3. 按固定字段顺序生成 `bucket/<app-name>.json`（含 `checkver` 与 `autoupdate`）；
4. 校验 JSON 合法性，并按固定格式汇报安装/验证命令。
