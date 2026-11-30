<p align="center">
  <img src="docs/logo.png" alt="Fg小助手" width="96"/>
</p>

<h1 align="center">Fg小助手</h1>

<p align="center">
  <strong>开源 AI 桌面 Coding Agent + 安全工具台 — Wails 独立窗口</strong><br/>
  Diff 审批 · 经验库 · MCP/Skills · 沙盒预览 · 三档模式 · 内置工作台 · 远程定时 · 长会话优化 · C2 框架 · WebShell · PoC 库 · 资产测绘 · 内网渗透 · 舆情监控 · IM 机器人
</p>

<!-- 荣誉勋章 · shields.io -->
<p align="center">
  <a href="https://github.com/XiexiuAI/FgX/releases">
    <img src="https://img.shields.io/github/v/release/XiexiuAI/FgX?include_prereleases&style=flat-square&label=release&labelColor=161b22&logo=github&logoColor=white&color=0153e5" alt="release"/>
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/github/license/XiexiuAI/FgX?style=flat-square&color=8b949e&labelColor=161b22" alt="license"/>
  </a>
  <a href="https://github.com/XiexiuAI/FgX/stargazers">
    <img src="https://img.shields.io/github/stars/XiexiuAI/FgX?style=flat-square&color=dbab09&labelColor=161b22&logo=github&logoColor=white" alt="stars"/>
  </a>
  <a href="https://github.com/XiexiuAI/FgX/issues">
    <img src="https://img.shields.io/github/issues/XiexiuAI/FgX?style=flat-square&color=58a6ff&labelColor=161b22&logo=github&logoColor=white" alt="issues"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/XiexiuAI/FgX/releases"><strong>⬇ 下载桌面版</strong></a>
  &nbsp;·&nbsp;
  <a href="#核心特色">特色</a>
  &nbsp;·&nbsp;
  <a href="#预览">预览</a>
  &nbsp;·&nbsp;
  <a href="#描述">描述</a>
  &nbsp;·&nbsp;
  <a href="#技术栈">技术栈</a>
  &nbsp;·&nbsp;
  <a href="#使用前须知">须知</a>
  &nbsp;·&nbsp;
  <a href="#安装">安装</a>
  &nbsp;·&nbsp;
  <a href="#快速开始">快速开始</a>
  &nbsp;·&nbsp;
  <a href="#参与贡献">贡献</a>
  &nbsp;·&nbsp;
  <a href="README.en.md">English</a>
</p>

<br/>

## 核心特色

### AI Coding Agent

| 特色 | 说明 |
|------|------|
| **Diff + 审批** | 写文件 / bash / MCP 逐步确认；编辑类变更在侧栏 Diff 审阅（对话流点文件名查看）。 |
| **Knowledge Studio** | 项目踩坑经验库（Failure Memory）：捕获、检索、确认入库，不靠裸扫仓库。 |
| **MCP + Skills** | MCP 市场与安装向导；skills.sh 装技能；内置 explore / research / review / security-review；`.mcp.json` 按项目信任。 |
| **沙盒 + Web 预览** | `project-sandbox.json` 界定 bash / 预览 host·端口白名单；dev server iframe 沙箱预览。 |
| **三档运行模式** | Auto / Plan（只读→计划批准）/ YOLO（会话内自动审批）。 |
| **内置工作台** | 集成终端、浏览器预览、Git / 变更面板、多 Tab 工作区。 |
| **定时 + 手机远程** | 到期自动开聊；扫码 / 局域网 / Cloudflare 连桌面 Agent（含远程审批）。 |
| **DeepSeek 长会话** | 前缀缓存与费用估算可见；三级压缩 + `/compact`；`FG小助手.md` 记忆层 + Failure Memory。 |
| **桌面原生** | Wails 独立窗口，非 IDE 分支、非浏览器 Tab；CLI 与桌面同源 Agent 内核。 |
| **多 Provider 支持** | DeepSeek / OpenAI / Anthropic / 自定义中转站；多通道管理与 API Key 加密存储。 |
| **子 Agent** | 独立上下文的子任务委派（explore / research / review），结果回流主对话。 |
| **代码审查** | 内置安全代码审查（code-review），输出 Diff + 修复建议 + 漏洞分类。 |
| **文档编辑** | 内置 .docx / .doc 读写与格式转换，写作工作区独立管理。 |

### 安全工具台

| 特色 | 说明 |
|------|------|
| **C2 框架** | HTTP/HTTPS/WebSocket/TCP 监听器；Implant 上线、心跳、任务分发；AES-GCM 加密通信；自签证书 TLS；Payload 生成（oneliner / beacon 源码 / 编译）；文件上传下载；命令黑名单（OPSEC）；看门狗自动标死。 |
| **WebShell 管理** | 连接 CRUD（PHP / ASP / ASPX / JSP / Custom）；命令执行代理；文件操作（list / read / write / delete / mkdir / rename / upload / upload_chunk）；工作区状态持久化；多编码支持（auto / utf-8 / gbk / gb18030）。 |
| **PoC 库** | POC 增删改查；POC 生成器；批量 POC 扫描（全局互斥、结果流式回传）；内置漏洞文档库。 |
| **资产测绘** | Fofa / Hunter / Quake / ZoomKey 等多平台资产查询；企业信息查询；GitHub 代码搜索；网盘搜索。 |
| **数据库泄露** | IntelX / BreachForum / Dehashed / Snusbase 多源数据库泄露检索。 |
| **内网渗透** | fscan 集成（端口扫描、服务识别、漏洞扫描、爆破）；目录扫描；未授权检测。 |
| **Web 安全** | HTTP 重放器；漏洞扫描；地图 Key 利用；隐私合规检测。 |
| **漏洞情报** | 漏洞库（CVE / CNNVD）；威胁情报；暗网情报；微信情报。 |
| **小程序安全** | wxapkg 解包反编译；小程序资产扫描与监控。 |
| **舆情监控** | YouTube 频道 / RSS / Telegram 频道 / 微博博主 / B站 UP 主多平台并行内容采集。 |
| **渗透教程** | 渗透测试全流程教程；漏洞修复建议；渗透报告生成。 |
| **IM 机器人** | Telegram / 企业微信 / 飞书网关；远程对话、审批、会话切换、定时触发。 |

<br/>

## 预览

<p align="center">
  <img src="docs/screenshots/demo-agent-loop.gif" alt="Fg小助手：一条 Prompt，读改跑工具链全开 + 安全工具台" width="920"/>
</p>

<p align="center"><sub>导入工作区 → Agent 工具链执行 → 侧栏 Diff 审阅 · 逐步审批 → 切换安全面板做资产测绘 / PoC 扫描 / C2 上线</sub></p>

<p align="center">
  <a href="https://github.com/XiexiuAI/FgX/releases/latest/download/fg-xiaozhushou-desktop-windows-amd64-installer.exe"><strong>⬇ Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/XiexiuAI/FgX/releases">全部发布</a>
</p>

<br/>

## 描述

**Fg小助手** 是面向 DeepSeek 及多模型的**开源桌面 AI Coding Agent + 安全工具台**：在 Wails 独立窗口里完成「对话 → 工具 → 侧栏 Diff → 审批」，长会话侧有前缀缓存、分级压缩与费用可见。

除 Agent 内核外，Fg小助手 自带完整**桌面工作台** — 经验库、MCP/Skills 市场、项目沙盒与 Web 预览、Auto / Plan / YOLO 三档模式、终端与 Git 面板、手机远程与定时任务；并内置覆盖完整渗透测试链路的**安全工具集** — C2 框架、WebShell 管理、PoC 库与扫描、资产测绘、数据库泄露检索、内网渗透、漏洞情报、小程序安全、舆情监控、IM 机器人；CLI `fg小助手 chat` / `run` / `serve` 与桌面共用同一套 Go 内核。

<br/>

## 技术栈

| 分层 | 技术 |
|------|------|
| **桌面 UI** | React 18 · TypeScript · Vite · xterm.js · highlight.js · react-markdown · 30+ 懒加载安全面板 |
| **桌面框架** | [Wails v2](https://wails.io/) · WebView2 / WebKitGTK |
| **Agent 内核** | Go 1.25+ · `control.Controller`（桌面 / CLI / HTTP 共用） |
| **CLI** | Bubble Tea TUI · 静态二进制（`CGO_ENABLED=0`） |
| **配置** | TOML（`fg小助手.toml` · `~/.config/fg小助手/config.toml` · `.mcp.json`） |
| **协议与集成** | MCP（stdio + HTTP）· Skills · Hooks · ACP · HTTP/SSE `serve` |
| **安全工具** | fscan · go-sql-driver · modernc.org/sqlite · excelize · goldmark · gorilla/websocket |
| **构建与发布** | make · pnpm · goreleaser（CLI 多平台）· Wails build · NSIS（Windows 桌面安装包） |

<br/>

## 使用前须知

> 上手前建议先读，避免首次安装与配置上的常见问题。

### 首次安装（Windows）

| 须知 | 说明 |
|------|------|
| **非 DeepSeek 官方产品** | Fg小助手 为独立 MIT 开源项目；模型推理按 API 用量计费 |
| **首次启动** | 安装包尚未 Authenticode 签名，可能出现 SmartScreen 提示 → 更多信息 → 仍要运行；缺失时会自动下载 WebView2，若窗口空白请手动安装 [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) |

### 使用与配置

| 须知 | 说明 |
|------|------|
| **API 与密钥** | 密钥保存在本地凭证存储或环境变量，勿写入 `fg小助手.toml` 并提交 Git；自定义 Base URL 须以 `/v1` 结尾，中转站填控制台「令牌」且勿带 `Bearer` 前缀 |
| **MCP 默认隔离** | 项目 `.mcp.json` 中的服务器需在桌面 UI **按项目显式信任**后才加载 |
| **YOLO 模式** | 全自动模式会跳过逐步审批；使用前请了解项目沙盒配置（`project-sandbox.json`） |
| **远程连接** | 手机远程、局域网与 Cloudflare 穿透会扩大网络暴露面；仅在可信环境启用 |
| **安全工具合规** | C2 框架、WebShell 管理、PoC 扫描、内网渗透等安全工具仅供授权测试与教学使用；请确保遵守当地法律法规 |

**故障排查：**

| 现象 | 处理 |
|------|------|
| MCP 未加载 | 桌面 UI 信任项目 MCP；检查 `.mcp.json` 与 `fg小助手.toml` |
| API 401 / 密钥无效 | 核对 Base URL（`/v1`）、密钥来源与 Bearer 前缀；中转站检查余额与令牌状态 |
| C2 监听器启动失败 | 检查端口占用、防火墙放行、TLS 证书路径 |
| WebShell 连接失败 | 检查 URL / 密码 / 协议类型（GET/POST）/ 编码设置 |

<br/>

## 安装

### 桌面版（推荐）

当前 [Releases](https://github.com/XiexiuAI/FgX/releases) **仅提供 Windows (amd64) NSIS 安装包**（非 Source code zip）。macOS / Linux 预编译包暂未发布，需从源码构建（见「源码构建桌面」）。

| 平台 | 安装包 |
|------|--------|
| **Windows** | [`fg-xiaozhushou-desktop-windows-amd64-installer.exe`](https://github.com/XiexiuAI/FgX/releases/latest/download/fg-xiaozhushou-desktop-windows-amd64-installer.exe) |

### CLI（源码构建）

**依赖：** Go 1.25+、Git

```bash
git clone https://github.com/XiexiuAI/FgX.git
cd fg-xiaozhushou
make build          # 输出 bin/FG小助手（Windows: FG小助手.exe）
```

### 源码构建桌面

**依赖：** Go · Node.js · pnpm · Wails CLI · 平台 WebView 库

```bash
cd desktop
wails dev            # 开发热重载
wails build          # → build/bin/fg-xiaozhushou-desktop
```

Windows 本地快速构建（跳过 NSIS 安装包，在**仓库根目录**执行）：

```powershell
powershell -File desktop/build-dev.ps1
```

> `build-dev.ps1` 内前端步骤当前使用 `npm run build`；日常前端开发亦可 `cd desktop/frontend && pnpm install && pnpm dev`。

Windows NSIS 安装包：`desktop/scripts/build-windows-installer.ps1`（详见 [`desktop/README.md`](desktop/README.md)）。

<br/>

## 快速开始

### 桌面版

1. 安装 **Windows** 安装包并启动 **Fg小助手**（macOS / Linux 见上方「源码构建桌面」）
2. 在设置中粘贴 [DeepSeek API Key](https://platform.deepseek.com/)（保存在本地凭证存储）
3. **导入工作区** — 选择项目文件夹
4. 在输入框描述任务，例如：`阅读 README 并列出主要模块`
5. 对工具调用（写文件、bash 等）在审批 UI 中确认
6. 默认 **Auto** 模式逐步审批；**Plan** / **YOLO** 可在输入区 **Shift+Tab** 切换
7. 切换「安全」面板使用 C2 / WebShell / PoC / 资产测绘等安全工具

### CLI

```bash
export DEEPSEEK_API_KEY=sk-...        # Linux / macOS；或 ./bin/FG小助手 setup 交互写入
./bin/FG小助手 setup                   # 生成 ~/.config/fg小助手/config.toml

cd your-project
./bin/FG小助手 chat                    # 交互 TUI
./bin/FG小助手 run "解释这个仓库的目录结构"
./bin/FG小助手 serve                   # 启动 HTTP/SSE API（默认 127.0.0.1:8787）
```

Windows PowerShell：

```powershell
$env:DEEPSEEK_API_KEY = "sk-..."
.\bin\FG小助手.exe setup
.\bin\FG小助手.exe chat
.\bin\FG小助手.exe serve
```

### 最小配置示例

```toml
# fg小助手.toml
default_model = "deepseek"

[[providers]]
name        = "deepseek"
kind        = "openai"
base_url    = "https://api.deepseek.com"
models      = ["deepseek-v4-flash", "deepseek-v4-pro"]
default     = "deepseek-v4-flash"
api_key_env = "DEEPSEEK_API_KEY"
context_window = 1000000

[agent]
max_steps = 25
compact_ratio = 0.8

[permissions]
mode  = "ask"
deny  = ["bash(rm -rf*)"]
```

完整 schema → [`docs/SPEC.md`](docs/SPEC.md) · 完整示例 → [`docs/examples/fg-xiaozhushou.example.toml`](docs/examples/fg-xiaozhushou.example.toml)

<br/>

## 项目结构

```
fg-xiaozhushou/
├── cmd/fg-xiaozhushou/         # CLI 入口（chat / run / setup / serve / acp …）
├── internal/
│   ├── boot/                    # 组装 control.Controller
│   ├── agent/                   # Agent 循环与会话
│   ├── cli/                     # TUI 与子命令
│   ├── control/                 # 传输无关控制器（桌面 / CLI / HTTP 共用）
│   ├── config/                  # TOML 配置加载与迁移
│   ├── provider/                # 模型后端（多 Provider）
│   ├── tool/builtin/            # 内置工具
│   ├── plugin/                  # MCP 客户端
│   ├── skill/                   # Skills 与子 Agent
│   ├── serve/                   # HTTP/SSE 服务
│   ├── hook/                    # Hooks
│   ├── knowledge/               # Knowledge Studio / Failure Memory
│   ├── security/                # 安全工具内核
│   │   ├── c2/                  # C2 框架（监听器 / 会话 / 任务 / Payload）
│   │   ├── webshell/            # WebShell 连接管理
│   │   ├── poc/                 # PoC 库与扫描
│   │   ├── fscan/               # fscan 集成（端口 / 服务 / 漏洞 / 爆破）
│   │   ├── dbscan/              # 数据库扫描
│   │   ├── contentmon.go        # 舆情多平台内容监控
│   │   ├── database.go          # 数据库泄露检索
│   │   ├── mpscan.go            # 小程序解包扫描
│   │   ├── wxapkg.go            # wxapkg 反编译
│   │   └── ...                  # 资产测绘 / 漏洞情报 / 威胁情报
│   ├── repomap/                 # 代码地图
│   ├── dependency/              # 依赖分析
│   └── constraint/              # 约束求解
├── desktop/                     # Wails 桌面应用（独立 Go 模块）
│   ├── app.go                   # Go ↔ React 绑定（80+ 导出方法）
│   ├── c2_app.go                # C2 桌面绑定
│   ├── webshell_app.go          # WebShell 桌面绑定
│   ├── poc_app.go               # PoC 桌面绑定
│   ├── asset_recon_app.go       # 资产测绘桌面绑定
│   ├── robot_app.go             # IM 机器人桌面绑定
│   ├── scheduler.go             # 定时任务调度器
│   ├── mobile_connect.go        # 手机连接与配对
│   ├── settings_app.go          # 设置面板
│   ├── sessions.go              # 会话管理与回收站
│   ├── tabs.go                  # 多标签页管理
│   ├── terminal.go              # PTY 终端管理
│   ├── updater.go               # 自动更新
│   ├── write_docx.go            # 文档读写与转换
│   └── frontend/                # React UI（80+ 组件）
│       └── src/components/
│           ├── SecurityPanel.tsx # 安全面板（30+ 懒加载子面板）
│           ├── C2Panel / WebshellMgr / PocLibrary / IPQuery …
│           ├── MessageTimeline / Composer / ApprovalModal …
│           └── SettingsPanel / TerminalView / ScheduleTasksView …
├── docs/                        # SPEC、示例配置、截图、变更记录
├── Makefile
└── README.md
```

完整目录说明见 [`CONTRIBUTING.md`](CONTRIBUTING.md#project-structure)。

<br/>

## 架构概览

桌面、CLI、HTTP 与 ACP 共用同一 Agent 内核；桌面通过 Wails 直接绑定 `control.Controller` 并订阅事件流，不经 HTTP。安全工具模块位于 `internal/security/`，桌面端通过 `*_app.go` 绑定层暴露给前端。

```mermaid
flowchart TB
  subgraph clients [客户端]
    D[Fg小助手 桌面]
    C[fg小助手 CLI]
    H[fg小助手 serve]
    A[fg小助手 acp]
  end
  subgraph bind [绑定层]
    W[Wails 方法 + 事件流]
  end
  subgraph kernel [Go Agent 内核]
    BOOT[boot.Build]
    CTRL[control.Controller]
    AGENT[agent.Session]
    PROV[provider]
    TOOL[tool 注册表]
  end
  subgraph security [安全工具内核]
    C2[C2 框架]
    WS[WebShell]
    POC[PoC 库]
    RECON[资产测绘]
    FSCAN[fscan 集成]
  end
  D --> W --> BOOT
  C --> BOOT
  H --> BOOT
  A --> BOOT
  BOOT --> CTRL
  CTRL --> AGENT
  AGENT --> PROV
  AGENT --> TOOL
  CTRL -.-> C2
  CTRL -.-> WS
  CTRL -.-> POC
  CTRL -.-> RECON
  CTRL -.-> FSCAN
```

<br/>

## 安全工具台功能矩阵

| 分类 | 功能 | 说明 |
|------|------|------|
| **C2 框架** | 监听器管理 | HTTP/HTTPS/WS/TCP 监听器创建、启停、删除（级联清理） |
| | Implant 管理 | 上线注册、心跳看门狗、会话列表、Sleep/Jitter 调整、备注 |
| | 任务系统 | 命令分发（exec/shell/sleep/文件操作）、OPSEC 黑名单、并发上限 |
| | Payload | OneLiner 生成、Beacon 源码/编译、文件上传下载 |
| **WebShell** | 连接管理 | CRUD（PHP/ASP/ASPX/JSP/Custom）、密码/编码/OS 配置 |
| | 命令执行 | POST/GET 协议、%OS% 探活、ls/dir 双格式 |
| | 文件操作 | list/read/write/delete/mkdir/rename/upload/upload_chunk |
| **PoC 库** | POC 管理 | 增删改查、分类标签 |
| | POC 生成 | 模板化生成 |
| | 扫描执行 | 批量扫描、全局互斥、流式结果 |
| **资产测绘** | 多平台查询 | Fofa / Hunter / Quake / ZoomKey 等 |
| | 企业查询 | 企业工商信息 |
| | GitHub 搜索 | 代码与仓库搜索 |
| | 网盘搜索 | 网盘资源检索 |
| **数据库泄露** | 多源检索 | IntelX / BreachForum / Dehashed / Snusbase |
| **内网渗透** | fscan 集成 | 端口扫描 / 服务识别 / 漏洞扫描 / 弱口令爆破 |
| | 目录扫描 | DirScan |
| | 未授权检测 | Unauth Verify |
| **Web 安全** | HTTP 重放 | 请求构造与重放 |
| | 漏洞扫描 | Vuln Scan |
| | 地图 Key | 地图 API Key 利用检测 |
| | 隐私合规 | Privacy Check |
| **漏洞情报** | 漏洞库 | CVE / CNNVD 查询 |
| | 威胁情报 | Threat Intel |
| | 暗网情报 | Darkweb Intel |
| | 微信情报 | WeChat Intel |
| **小程序安全** | wxapkg 解包 | 反编译与代码恢复 |
| | 小程序扫描 | 资产扫描与监控 |
| **舆情监控** | 多平台采集 | YouTube / RSS / Telegram / 微博 / B站 |
| **渗透教程** | 教程库 | 渗透全流程教程 |
| | 漏洞修复 | 修复建议 |
| | 渗透报告 | 报告生成 |
| **IM 机器人** | Telegram | 对话 / 审批 / 会话切换 |
| | 企业微信 | 同上 |
| | 飞书 | 同上 |

<br/>

## 参与贡献

欢迎贡献！细则见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

```bash
git clone https://github.com/XiexiuAI/FgX.git
cd fg-xiaozhushou
make check-toolchain
make build && make test && make vet
```

**Commit 规范：** [Conventional Commits](https://www.conventionalcommits.org/)（如 `feat(desktop): …` · `fix: …` · `docs: …` · `feat(security): …`）

**PR 流程：**

1. Fork `XiexiuAI/FgX`，从 `main` 切分支
2. 行为变更需附测试；`make test` 与 `make vet` 通过
3. 桌面 UI 变更：`desktop/frontend` 通过 `pnpm exec tsc --noEmit`；建议 `cd desktop && go test ./...`
4. 提交前可运行 `make fmt`；可选 `make hooks` 安装 pre-push vet
5. 安全工具变更：补充对应安全模块的单元测试；勿引入未授权的攻击性逻辑

**安全漏洞：** 请勿公开 Issue，见 [`SECURITY.md`](SECURITY.md)。

<br/>

## 相关文档

| 文档 | 说明 |
|------|------|
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | 贡献指南、完整目录、开发流程 |
| [`docs/README.md`](docs/README.md) | 文档索引 |
| [`docs/SPEC.md`](docs/SPEC.md) | 配置 schema、工具、MCP、权限 |
| [`docs/CHANGELOG.md`](docs/CHANGELOG.md) | 版本变更 |
| [`docs/MIGRATING.md`](docs/MIGRATING.md) | 从 Reasonix / 旧版迁移 |
| [`docs/maturity/`](docs/maturity/) | P0–P2 能力清单 |
| [`docs/examples/fg-xiaozhushou.example.toml`](docs/examples/fg-xiaozhushou.example.toml) | 完整配置示例 |
| [`docs/examples/env.example`](docs/examples/env.example) | 环境变量示例 |
| [`desktop/README.md`](desktop/README.md) | 桌面构建与开发 |
| [`SECURITY.md`](SECURITY.md) | 安全模型与漏洞报告 |

<br/>

**功能视频展示**

<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/5f227f55-0515-46c3-8113-1a74f0863cda" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/5da3f268-a343-4903-86a8-1bfc82940d8a" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/f85ca0c0-1460-48a7-8f3f-37d681ae9718" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/b313b348-553d-49ac-9f24-10384ce9ee21" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/08bbdc9f-613a-4717-b419-b3a61c87cd93" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/39eab19a-10bb-4f1b-8542-749b6c784ff0" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/46e99f79-cd1c-4fbe-80d8-ccdceed12d79" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/36db94e5-284c-428b-9114-775dde411850" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/c57ec0a3-de78-4d9a-b586-a45a3f055d26" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/9f2b144c-8092-4cf1-8344-f8b742478e9e" />
<img width="2559" height="1368" alt="image" src="https://github.com/user-attachments/assets/2162fed3-9e37-4dea-a9cb-fe1df09b8ca8" />

