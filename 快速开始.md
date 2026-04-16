# 快速开始

**本文引用的文件**
- [README.md](file://README.md)
- [scripts/install.sh](file://scripts/install.sh)
- [scripts/install.ps1](file://scripts/install.ps1)
- [package.json](file://package.json)
- [homebrew/archon.rb](file://homebrew/archon.rb)
- [scripts/validate-setup.sh](file://scripts/validate-setup.sh)
- [docker-compose.yml](file://docker-compose.yml)
- [Dockerfile](file://Dockerfile)
- [.archon/config.yaml](file://.archon/config.yaml)
- [packages/cli/src/commands/serve.ts](file://packages/cli/src/commands/serve.ts)


## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
Archon 是面向 AI 编码的工作流引擎，可将开发流程（规划、实现、验证、代码评审、PR 创建等）以 YAML 工作流形式定义并可靠执行。它支持从 CLI、Web UI、Slack、Telegram、GitHub 等多平台触发与监控。本“快速开始”指南聚焦于两类安装路径：Full Setup（5 分钟向导）与 Quick Install（30 秒安装），覆盖 macOS、Linux、Windows 的具体步骤，并提供首次使用示例与常见问题排查。

## 项目结构
- 根目录包含安装脚本、Docker 配置、包管理与工作区脚本，以及文档入口。
- 安装与运行相关的关键位置：
  - 脚本安装器：scripts/install.sh（macOS/Linux）、scripts/install.ps1（Windows）
  - 包管理与脚本：package.json（Bun 工作区、脚本、引擎版本）
  - Homebrew 公式：homebrew/archon.rb
  - 验证脚本：scripts/validate-setup.sh
  - 容器化：Dockerfile、docker-compose.yml
  - 默认配置：.archon/config.yaml
  - Web UI 启动：packages/cli/src/commands/serve.ts

```mermaid
graph TB
A["README.md<br/>安装与使用说明"] --> B["scripts/install.sh<br/>macOS/Linux 安装器"]
A --> C["scripts/install.ps1<br/>Windows 安装器"]
A --> D["homebrew/archon.rb<br/>Homebrew 公式"]
A --> E["scripts/validate-setup.sh<br/>环境校验"]
A --> F["docker-compose.yml<br/>容器编排"]
F --> G["Dockerfile<br/>镜像构建"]
A --> H[".archon/config.yaml<br/>默认配置"]
A --> I["packages/cli/src/commands/serve.ts<br/>Web UI 下载与启动"]
```

**图示来源**
- [README.md:102-188](file://README.md#L102-L188)
- [scripts/install.sh:1-255](file://scripts/install.sh#L1-L255)
- [scripts/install.ps1:1-310](file://scripts/install.ps1#L1-L310)
- [homebrew/archon.rb:1-55](file://homebrew/archon.rb#L1-L55)
- [scripts/validate-setup.sh:1-182](file://scripts/validate-setup.sh#L1-L182)
- [docker-compose.yml:1-132](file://docker-compose.yml#L1-L132)
- [Dockerfile:1-191](file://Dockerfile#L1-L191)
- [.archon/config.yaml:1-6](file://.archon/config.yaml#L1-L6)
- [packages/cli/src/commands/serve.ts:1-79](file://packages/cli/src/commands/serve.ts#L1-L79)

**章节来源**
- [README.md:96-226](file://README.md#L96-L226)

## 核心组件
- 安装器（macOS/Linux/Windows）：自动检测平台、下载二进制、校验哈希、写入 PATH 并进行基础可用性检查。
- Homebrew 公式：为 macOS/Linux 提供一键安装与校验。
- 验证脚本：检查配置文件、数据库连接、AI 助手凭据、平台适配器、Docker 及 Archon 目录结构。
- 容器化：Dockerfile 多阶段构建，预装必要系统工具；docker-compose.yml 提供 SQLite/PostgreSQL/Cloud（Caddy）等组合。
- Web UI 启动：compiled binary 模式下通过 archon serve 下载并启动内置前端；开发模式使用 bun run dev。
- 默认配置：.archon/config.yaml 提供工作树基分支与文档路径等默认项。

**章节来源**
- [scripts/install.sh:43-81](file://scripts/install.sh#L43-L81)
- [scripts/install.ps1:57-80](file://scripts/install.ps1#L57-L80)
- [homebrew/archon.rb:35-48](file://homebrew/archon.rb#L35-L48)
- [scripts/validate-setup.sh:35-159](file://scripts/validate-setup.sh#L35-L159)
- [Dockerfile:67-117](file://Dockerfile#L67-L117)
- [docker-compose.yml:28-132](file://docker-compose.yml#L28-L132)
- [packages/cli/src/commands/serve.ts:20-79](file://packages/cli/src/commands/serve.ts#L20-L79)
- [.archon/config.yaml:1-6](file://.archon/config.yaml#L1-L6)

## 架构总览
下图展示从安装到首次使用的端到端流程，涵盖安装器、环境准备、首次运行与 Web UI 启动。

```mermaid
flowchart TD
Start(["开始"]) --> Prereq["准备前置条件<br/>Bun / Claude Code / GitHub CLI"]
Prereq --> Full["Full Setup5 分钟<br/>克隆仓库 → 安装依赖 → 运行 claude → 设置向导"]
Prereq --> Quick["Quick Install30 秒<br/>curl 安装二进制 → 配置 CLAUDE_BIN_PATH"]
Full --> Project["在目标项目中运行 claude"]
Quick --> Project
Project --> FirstUse["首次使用示例：列出工作流、运行助手工作流"]
FirstUse --> WebUI["Web UI：archon serve 或 开发模式 bun run dev"]
WebUI --> Done(["完成"])
```

**图示来源**
- [README.md:102-226](file://README.md#L102-L226)
- [scripts/install.sh:163-254](file://scripts/install.sh#L163-L254)
- [scripts/install.ps1:206-309](file://scripts/install.ps1#L206-L309)
- [packages/cli/src/commands/serve.ts:20-79](file://packages/cli/src/commands/serve.ts#L20-L79)

## 详细组件分析

### Full Setup（5 分钟向导）
- 前置条件
  - Bun：用于源码开发与安装依赖
  - GitHub CLI：用于仓库交互
  - Claude Code：AI 助手客户端
- 步骤
  - 克隆仓库并安装依赖
  - 在 Archon 仓库根目录运行 claude，按向导完成：安装 CLI、认证、选择平台、将 Archon 技能复制到目标项目
- 注意事项
  - 首次在目标项目运行 claude，确保技能已复制到项目内
  - 重要：始终在目标仓库而非 Archon 仓库运行 Claude Code

**章节来源**
- [README.md:102-154](file://README.md#L102-L154)

### Quick Install（30 秒安装）
- macOS / Linux
  - 使用 curl 一键安装二进制
  - 如使用编译版二进制，需单独安装 Claude Code 并设置 CLAUDE_BIN_PATH
- Windows
  - 使用 PowerShell 一键安装二进制
  - 当前不支持 ARM64 架构（无对应二进制）
- Homebrew
  - macOS/Linux 可直接 brew 安装

```mermaid
flowchart TD
A["选择平台"] --> B{"macOS / Linux ?"}
B --> |是| C["curl 安装二进制"]
B --> |否| D{"Windows ?"}
D --> |是| E["PowerShell 安装二进制"]
D --> |否| F["其他平台？"]
C --> G["设置 CLAUDE_BIN_PATH如使用编译版二进制"]
E --> H["添加安装目录到 PATH如未自动更新"]
G --> I["验证安装：archon version"]
H --> I
```

**图示来源**
- [README.md:155-188](file://README.md#L155-L188)
- [scripts/install.sh:163-254](file://scripts/install.sh#L163-L254)
- [scripts/install.ps1:206-309](file://scripts/install.ps1#L206-L309)
- [homebrew/archon.rb:35-48](file://homebrew/archon.rb#L35-L48)

**章节来源**
- [README.md:155-188](file://README.md#L155-L188)
- [scripts/install.sh:163-254](file://scripts/install.sh#L163-L254)
- [scripts/install.ps1:206-309](file://scripts/install.ps1#L206-L309)
- [homebrew/archon.rb:35-48](file://homebrew/archon.rb#L35-L48)

### 首次使用与基本命令
- 在目标项目中运行 claude，输入自然语言任务（例如修复某个 Issue）
- 常用命令
  - 列出可用工作流
  - 运行助手工作流进行问答或探索
- Web UI
  - 编译版二进制：archon serve（自动下载并启动内置前端）
  - 源码开发：bun run dev（热更新）

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Repo as "目标项目"
participant CLI as "Claude Code"
participant Archon as "Archon 引擎"
participant Web as "Web UI"
Dev->>Repo : cd /path/to/your/project
Dev->>CLI : claude
CLI->>Archon : 解析任务并路由
Archon-->>CLI : 返回工作流建议/执行进度
Dev->>Web : archon serve 或 bun run dev
Web-->>Dev : 展示聊天、仪表盘、工作流可视化
```

**图示来源**
- [README.md:190-226](file://README.md#L190-L226)
- [packages/cli/src/commands/serve.ts:20-79](file://packages/cli/src/commands/serve.ts#L20-L79)

**章节来源**
- [README.md:190-226](file://README.md#L190-L226)
- [packages/cli/src/commands/serve.ts:20-79](file://packages/cli/src/commands/serve.ts#L20-L79)

### 安装后环境校验
- 配置文件与环境变量
  - .env 存在与否、DATABASE_URL 是否设置
  - Claude 或 Codex 凭据是否配置（至少其一）
- 平台适配器
  - 至少配置一个（Telegram、Discord、Slack、GitHub Webhooks）
- Docker
  - Docker 与 Docker Compose 是否可用（容器化部署时）
- Archon 目录
  - ~/.archon 及其子目录是否存在（首次运行会创建）

**章节来源**
- [scripts/validate-setup.sh:35-159](file://scripts/validate-setup.sh#L35-L159)

### 容器化部署（可选）
- 多配置档
  - 默认：SQLite（零配置）
  - with-db：本地 PostgreSQL 容器
  - cloud：Caddy 反代 + 自动 HTTPS（Let’s Encrypt）
- 数据卷
  - 通过 ARCHON_DATA 控制宿主机数据目录
- 健康检查
  - 应用服务健康检查与重启策略

**章节来源**
- [docker-compose.yml:11-26](file://docker-compose.yml#L11-L26)
- [docker-compose.yml:28-132](file://docker-compose.yml#L28-L132)
- [Dockerfile:67-117](file://Dockerfile#L67-L117)

## 依赖分析
- 运行时与工具链
  - Bun：工作区脚本、开发与构建
  - GitHub CLI：仓库交互
  - Claude Code：AI 助手客户端（可通过 CLAUDE_BIN_PATH 指定）
- 容器镜像
  - 预装 curl、git、bash、ca-certificates、gnupg、gosu、postgresql-client、Chromium、agent-browser
  - 为 Claude Code 与浏览器自动化提供运行环境

```mermaid
graph LR
Bun["Bun引擎"] --> Scripts["工作区脚本package.json"]
GHCLI["GitHub CLI"] --> RepoOps["仓库操作"]
Claude["Claude Code"] --> AI["AI 助手调用"]
Docker["Dockerfile"] --> SysDeps["系统依赖curl/git/bash/..."]
Docker --> Env["运行时环境Chromium/agent-browser"]
```

**图示来源**
- [package.json:9-31](file://package.json#L9-L31)
- [Dockerfile:67-117](file://Dockerfile#L67-L117)

**章节来源**
- [package.json:9-31](file://package.json#L9-L31)
- [Dockerfile:67-117](file://Dockerfile#L67-L117)

## 性能考虑
- 二进制安装优先：编译版二进制自带 Web UI，减少前端构建开销
- 容器化部署：使用生产镜像与只读静态资源，避免不必要的依赖层
- 端口与网络：容器暴露 3000 端口，反代（Caddy）可启用 HTTPS 与缓存优化
- 数据持久化：通过 ARCHON_DATA 将数据卷映射到宿主机，便于备份与迁移

[本节为通用建议，无需特定文件引用]

## 故障排查指南
- 安装器提示不支持的架构
  - Windows ARM64：当前无对应二进制，建议使用 x64 二进制或从源码构建
- 安装器提示无法校验哈希
  - 缺少 sha256sum/shasum：请安装 coreutils 或使用 SKIP_CHECKSUM=true（不推荐）
- PATH 未包含安装目录
  - macOS/Linux：手动追加到 PATH 或重新打开终端
  - Windows：重启终端或手动将安装目录加入用户 PATH
- 编译版二进制无法启动 Web UI
  - 确保已设置 CLAUDE_BIN_PATH 指向 Claude Code 可执行文件
  - 使用 archon serve 仅适用于编译版二进制；开发模式使用 bun run dev
- 容器启动失败
  - 检查 .env 中 DATABASE_URL 与端口映射
  - 确认防火墙放行端口，域名解析至服务器（HTTPS 场景）
- 首次运行无响应
  - 确认已在目标项目运行 claude，且 Archon 技能已复制到该项目
  - 使用 scripts/validate-setup.sh 校验环境

**章节来源**
- [scripts/install.sh:57-80](file://scripts/install.sh#L57-L80)
- [scripts/install.sh:107-160](file://scripts/install.sh#L107-L160)
- [scripts/install.ps1:70-80](file://scripts/install.ps1#L70-L80)
- [scripts/install.ps1:123-183](file://scripts/install.ps1#L123-L183)
- [README.md:174-188](file://README.md#L174-L188)
- [packages/cli/src/commands/serve.ts:29-33](file://packages/cli/src/commands/serve.ts#L29-L33)
- [docker-compose.yml:28-132](file://docker-compose.yml#L28-L132)
- [scripts/validate-setup.sh:35-159](file://scripts/validate-setup.sh#L35-L159)

## 结论
通过本指南，你可以在 5 分钟内完成 Full Setup，或在 30 秒内完成 Quick Install。安装完成后，即可在目标项目中使用 claude 触发 Archon 工作流，并通过 archon serve 或 bun run dev 启动 Web UI。若遇到问题，请参考故障排查章节或使用 scripts/validate-setup.sh 快速定位。

[本节为总结，无需特定文件引用]

## 附录

### 平台安装命令速查
- macOS / Linux（Full Setup）
  - 克隆与安装：参见 [README.md:144-149](file://README.md#L144-L149)
  - 运行 claude 并按向导设置：参见 [README.md:151-153](file://README.md#L151-L153)
- macOS / Linux（Quick Install）
  - curl 安装二进制：参见 [README.md:159-162](file://README.md#L159-L162)
  - 设置 CLAUDE_BIN_PATH：参见 [README.md:177-184](file://README.md#L177-L184)
- Windows（Quick Install）
  - PowerShell 安装二进制：参见 [README.md:164-167](file://README.md#L164-L167)
  - ARM64 不支持：参见 [scripts/install.ps1:70-79](file://scripts/install.ps1#L70-L79)
- Homebrew（macOS/Linux）
  - brew 安装：参见 [README.md:169-172](file://README.md#L169-L172)

### 首次使用示例
- 在目标项目运行 claude，输入任务描述
- 查看可用工作流与运行示例：参见 [README.md:194-205](file://README.md#L194-L205)
- Web UI 启动：参见 [README.md:211-215](file://README.md#L211-L215)

### 默认配置参考
- 工作树基分支与文档路径：参见 [.archon/config.yaml:1-6](file://.archon/config.yaml#L1-L6)