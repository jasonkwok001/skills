# 平台差异对照（Windows / macOS）

> 原视频全程 Windows（4060Ti 16G）。macOS 路径为交叉核实 + 推理，标注可信度。

## 底座安装

| 项 | Windows | macOS |
|---|---|---|
| 安装包 | x64 EXE（开发者预览版） | Apple Silicon DMG（Intel Mac 无桌面安装包 → 用 CLI / Web UI） |
| 系统要求 | Windows 10 / 11 64 位 | macOS 12+（deepseekdsh.com 标 12+，deepseekharness.online 标 13+） |
| 安装动作 | 运行 EXE，SmartScreen 可能拦截 →「更多信息」→「仍要运行」 | 拖进「应用程序」 |
| 签名问题 | 安装包未做代码签名（部分版本） | 报"无法验证开发者" → 系统设置 → 隐私与安全性 →「仍要打开」，或 `xattr -cr '/Applications/DeepSeek Harness.app'` |
| 需要 Node.js？ | 桌面端不需要 | 桌面端不需要（CLI / Web UI 方式需要） |
| CLI / Web UI | `npx @deepseek-ai/dsh web`（默认 http://127.0.0.1:3080） | 同左 |

**版本现状**（2026-11/12）：桌面端 0.2.2-rc.5（Windows x64 / macOS ARM64）。开发者预览版，**会有破坏性变更**。

## 算力探测

```bash
# Windows + NVIDIA
nvidia-smi --query-gpu=name,memory.total --format=csv

# macOS
system_profiler SPDisplaysDataType | grep -iE "chipset|vram|metal"

# 通用（ComfyUI 已装时）
comfy --version
```

**路线建议**：

| 机器 | 生图 | 生视频 |
|---|---|---|
| Windows + RTX 3060 12G / 4060Ti 16G / 5070Ti 16G+ | ComfyUI 本地 Z-Image | ComfyUI 本地 MiniMax H3 / LTX |
| Windows + 集显 / 无独显 | Agnes 云 | ⚠️ 不建议（Agnes 视频排队） |
| macOS Apple Silicon，统一内存 ≥ 24G | ComfyUI 本地生图可行（Z-Image / SDXL 级） | 本地吃力 → 先只接生图，或用 Agnes 云 |
| macOS Apple Silicon，统一内存 < 16G | Agnes 云 | ⚠️ 不建议 |

> Apple Silicon 上 ComfyUI 走 MPS 后端，生图可用；视频模型（MiniMax H3 / LTX）显存需求高，48G 统一内存的 M4 Max 有机会但未验证，**先跑 `comfy validate` 再实测一张，别一次下大模型**。

## 环境变量验证

| 用途 | Windows | macOS / Linux |
|---|---|---|
| 查命令路径 | `where ego-browser` | `which ego-browser` |
| 查命令路径（通用） | `where <cmd>` | `command -v <cmd>` |
| 打开终端 | Win+R → `cmd` | Terminal.app / iTerm |

## 前置依赖

| 依赖 | 要求 | 备注 |
|---|---|---|
| Node.js | 22.19 或 24+ | DSH CLI / 插件命令需要（桌面端本身不需要） |
| pnpm | 11.7 | **必须在 PATH**。DSH 插件命令用 pnpm 管 profile 依赖，缺了装插件会失败 |
| Python | 3.10+ | Comfy CLI（`pip install comfy-cli`）需要 |
| ADB | Android Platform Tools | 手机控制需要 |

检查：
```bash
node -v && pnpm -v && python3 -V
```

## 无线 ADB

| 项 | 说明 |
|---|---|
| Android 11+ | 开发者选项 → 无线调试 → 用配对码配对，一次即可 |
| Android 10 及以下 | 先插一次 USB 线开启无线调试，再拔线 |
| 网络 | **两端必须同一 WiFi** |
| 能力 | 无线只是连接方式变了，读屏、点击、截图是同一套 ADB |

## AgentsAnywhere 客户端

| 平台 | 状态 |
|---|---|
| macOS | Universal DMG（Apple Silicon + Intel），已签名公证，macOS 12+ |
| Windows | x64 桌面工作台，含本机 Connector；**当前安装包未做代码签名** |
| Android | APK，Android 8.0+ |
| iOS / iPadOS | App Store，或 TestFlight（以邀请页可用状态为准） |
| Linux / headless | Connector CLI 接入 |
| Web | web.agents-anywhere.com（服务器在中国大陆） |
| 自托管 | Docker |

## ego(lite)

| 平台 | 安装包 |
|---|---|
| macOS | Apple Silicon DMG / Intel DMG |
| Windows | EXE |

装完自动往本机所有 agent 的 skills 目录注入 `ego-browser` skill；也可只装 skill：`npx skills add citrolabs/ego-lite`（首次跑浏览器任务时 Agent 会引导装应用）。

## ComfyUI

| 方式 | 说明 |
|---|---|
| 桌面端 | 官方桌面端，首次启动创建默认实例；预制模板含 MiniMax H3、LTX、千问、Flux、Z-Image |
| 源码 | `git clone` + 依赖安装 |
| Comfy CLI | `pip install comfy-cli`（PyPI）或 Homebrew。驱动同一引擎 |

**路由**：Comfy CLI 自动检测——登录了 Comfy Cloud 就走云（扣积分），否则走本机。**本 skill 固定本地**：
```bash
comfy set-default --where local
# 或每次带 --where local
# 或环境变量 COMFY_WHERE=local
```

## 远程前提（两平台相同）

工作设备必须：开机 + 联网 + AgentsAnywhere 连接服务运行。合盖休眠 → 远端失联。macOS 建议 `caffeinate` 保活。
