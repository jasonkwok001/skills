---
name: dsh-fullstack-assembler
description: 把 DeepSeek Harness（DSH）官方桌面端装配成满配 Agent——生图、生视频、控制浏览器、控制手机、高质量联网搜索，且手机远程可看成果。当用户说「装配/搭建/满配 DSH」「给 deepseek harness 装生图生视频」「让 DSH 能控浏览器/控手机」「DSH 接入 ComfyUI / ego(lite) / AnySearch / AgentsAnywhere」「dsh 桌面端能力补齐」时触发。也用于诊断「DSH 远程看不到图片」「DSH 生成的图打不开」「AnySearch 装了不生效」。不适用于：非 DSH 的 Agent 框架（Claude Code / Codex / OpenClaw 各自有独立路径），或只需要对话能力的用户。
---

# DSH 满配装配器

把 DSH 桌面端从"只能对话"装配成"能生图、生视频、动手干活、远程可看"的满配 Agent。**全程零手写代码——每个能力都是一段结构化提示词交给 DSH 自己造插件，或一条 `dsh plugin add` 命令。**

## 📖 R — 原文

> 「将你的 deepseek harness 桌面端打造成一个完全满配的状态，包括生图和生视频的能力，高质量的联网搜索能力，以及接管浏览器和操作手机的全面控制能力。」——[0:00]

> 「虽然我们已经给 deepseek harness 接入了生图和视频的能力，但是这里还有一个问题，如果我们是在远程去访问的话，我们是看不到图片的，因为它显示的图片默认是使用了本地路径。」——[8:01]

## 💡 I — 方法论骨架

**装配 = 6 步流水线，顺序不可换。**

```
①底座+远程 → ②生图生视频+资源中心 → ③文件发布 → ④控制能力 → ⑤AnySearch → ⑥验收
```

三条底层规律：

1. **一切皆插件**。DSH 基于 Cordis，装能力 = 装插件 = 写一段提示词让它造，或跑一条 `dsh plugin add`。
2. **本地路径是远程的断点**。DSH 产物默认本地路径，远端一律打不开。③不是加分项，是①②④在远端生效的前提。
3. **能力分两层**：感知生成层（生图/生视频/搜索）+ 动手层（浏览器/手机）。动手层扩展边界最大，但必须配监控（工作台）才能安全用。

**零代码提示词三段式**（每个自建插件都用这个模式）：

```
说明现状痛点（我用什么工具、遇到什么问题、为什么打不开）
    ↓
所以我想做一个插件，具体设想如下：
1、触发机制：什么时候调用它，它做什么
2、网络配置：涉及网络时怎么配
3、给插件的配置增加单独的一个配置页
    ↓
交给 DSH 自己实现
```

## 🎯 A2 — 触发场景

| 用户说 | 走哪步 |
|---|---|
| 「给我的 DSH 装生图」「接 ComfyUI」 | ② |
| 「DSH 远程看不到图」「生成的视频手机打不开」 | ③（大概率是没装文件发布插件） |
| 「让 DSH 能操作浏览器」「抓某网站数据」 | ④ 浏览器分支 |
| 「让 DSH 操作手机」「无线 ADB」 | ④ 手机分支 |
| 「DSH 搜索质量差」「装 AnySearch」 | ⑤ |
| 「AnySearch 装了但没生效」 | ⑤ 触发词问题（见 B 段） |
| 「手机远程控制 DSH」 | ① 远程分支 |
| 「满配 DSH」「一次性全装」 | 全流程 |

## 👣 E — 执行步骤

### 第 0 步：采集 5 项输入（必做，不可跳过）

**开工前必须问用户要到这 5 项。缺项就停下来问，不要替用户假设。**

| # | 输入项 | 问什么 | 缺省处理 |
|---|---|---|---|
| 1 | **生图模型** | 用哪个模型？走云（Agnes）还是本地（ComfyUI）？本地是哪个模型（Z-Image / Flux / 千问 / 其他）？ | 不假设，必问 |
| 2 | **生视频模型** | 同上。MiniMax H3 / LTX / Agnes Video / 其他？ | 不假设，必问 |
| 3 | **ego(lite)** / egolite | 装了吗？`where ego-browser`（Win）/ `which ego-browser`（mac）能返回路径吗？首次启动迁移 Chrome 数据了吗？ | 未装 → ④里现装 |
| 4 | **AnySearch** | 有 API key 吗（anysearch.com → API Keys）？没有也能用匿名额度，但每天只有免费额度限制不同 | 无 key → 先用匿名额度 |
| 5 | **ComfyUI** | 装了吗？桌面端还是源码？实例路径？本机算力（独显型号+显存 / Apple Silicon 统一内存）？ | 未装 → ②里现装 |

同时要确认的**环境事实**（自己探测，别问）：

```bash
# 平台
uname -a                                  # macOS/Linux
systeminfo | head -5                      # Windows

# 算力
nvidia-smi --query-gpu=name,memory.total --format=csv   # N 卡
system_profiler SPDisplaysDataType | grep -i "chipset\|VRAM"  # Mac

# DSH 是否已装、版本、profile
npx -y @deepseek-ai/dsh --help
npx -y @deepseek-ai/dsh plugin --help

# 前置依赖（DSH 插件命令用 pnpm 管 profile）
node -v && pnpm -v
```

**采集完先向用户复述一遍装配方案再动手**：平台、算力、生图路线、生视频路线、装哪些模块。远程模块默认标记为可选。

### 路线判定表

| 算力 | 生图 | 生视频 |
|---|---|---|
| 独显 ≥ 12G 显存（RTX 3060 12G / 4060Ti 16G / 5070Ti 16G+） | ComfyUI 本地（Z-Image） | ComfyUI 本地（MiniMax H3 / LTX） |
| Apple Silicon（统一内存 ≥ 24G） | ComfyUI 本地可跑生图；生视频吃力 | Agnes 云（排队）/ 先只接生图 |
| 无独显 / 集显 / 需求低频 | Agnes 云（`agnes-image-2.5-flash`） | ⚠️ Agnes Video 排队严重，2026-12 时点基本不可用 → 只接生图 |

> ⚠️ **Agnes 视频不要当主方案**。原视频明确说"它的视频基本上属于一个用不了的状态，一直处于一个排队的状态"。

### 第 1 步：底座 + 远程（远程为可选模块）

**底座**：官网下载桌面端（Windows x64 / macOS Apple Silicon）→ 登录 DeepSeek 账号 → 选一个工作区文件夹。用 DeepSeek 模型无需配 API；用其他模型走「添加模型提供商」。

> 🔴 **升级前必备份 DSH_HOME**。社区已报告 0.2.1-rc.5 → 0.2.2-rc.1 升级后 workspace 记录、sessions、plugin state 丢失（项目文件保留）。恢复流程还会把 `cordis.patch.yml` 移走并重置语言/主题/模型覆盖。先退出 DSH，整目录拷走（含凭据，妥善保管）。

**远程（可选）**：装 AgentsAnywhere 桌面端 → 注册登录 → 在 DSH 里跑：

```
执行dsh plugin --profile desktop add @agents-anywhere/dsh-bridge-next@np，
并参考https://github.com/anywhere-labs/Agents-Anywhere完成插件安装
```

成功信号：DSH 左侧出现「远程控制」菜单，点开显示「Agents Anywhere 桌面端正在运行」。
配对：AgentsAnywhere 客户端点加号 →「使用桌面端程序来链接」→ 左侧设备出现本机 → 显示「运行中」。
手机：AgentsAnywhere 点「手机链接」→「连接手机」→ 装 App →「我已安装，显示配对二维码」→ 扫码。

> ⚠️ 远程不是远程桌面。任务在**工作设备上执行**，手机/远端只查看和追加指令。工作设备必须开机 + 联网 + 连接服务运行，合盖休眠即失联。

### 第 2 步：生图 + 生视频 + 资源中心

**路线 A：Agnes 云（免算力）**

```
参考文档帮我接入agnes的生图能力，https://www.agnes-ai.cn/zh-Hans/docs/agnes-image-25-flash，我的apikey是sk-xxx。
```

```
然后帮我用同样的方式，接入Agnes的生成视频的能力，这是文档：https://www.agnes-ai.cn/zh-Hans/docs/agnes-video
```

首次 403 → **不要手动改**，跟 DSH 说"再仔细检查一下"，第二次基本必成功。
验证：`请使用 agnes 帮我做一张小猫的图片`

**路线 B：ComfyUI 本地（有算力）**

装 ComfyUI 桌面端 → 首次启动创建默认实例 → 然后：

```
我电脑上已经装好了ComfyUI了，请根据我电脑的配置选择合适的模型，调用ComfyUI来生图和生视频
```

DSH 会调 ComfyUI 的 CLI 模式、探测硬件、问你几个问题、给出模型选择让你确认。**如果你已经知道要用哪个模型，直接写在提示词里**（用户输入项 1、2 就是干这个的）。

> 🔴 **Comfy CLI 会自动路由云/本地**：登录了 Comfy Cloud 就走云（扣积分）。本 skill 一律固定本地，命令带 `--where local`，或 `comfy set-default --where local`。
> 接线验证优先用 `comfy validate --workflow x.json`（不花算力）再真跑一张。

验证：`请调用我电脑的 comfyui 帮我生成一个小猫的图片，然后再帮我生成视频`

**资源中心插件**（产物散乱时做）：

```
将Agnes和ComfyUI生成的所有图片和视频，给我做一个类似于图片与视频资源中心的插件，也可以加在左侧的菜单上。
在这个插件里，可以看到所有的图片以及生成的提示词，所有的视频及其提示词，这些也可以进行预览
```

字段要求：文件、提示词、模型、分辨率、参数、类型（图/视频/音频/动图）。

### 第 3 步：文件发布插件（远程多模态的前提）

**远程能看到图/视频/HTML，全靠这一步。** 原文 6 行提示词逐字：

```
我现在在用 AgentAnywhere 这样的远程连接 DeepSeekHarness 的工具，但是这个工具有个问题：如果我做了一些生图、生视频或者生成文件，因为它是远程链接，默认是按照本地路径来生成的，所以是打不开的。

所以我现在想做一个插件，具体设想如下：

1、触发机制：在我生成图或者视频的时候，它会去调用这个插件，把插件部署成一个 HTTP 服务。
2、网络配置：可以给它配置一个公网 IP，或者让它能自动读取我电脑所在的公网 IP，因为我的电脑是有公网 IP 的，但是它是家庭宽带的动态公网 IP。
3、给插件的配置增加单独的一个配置页
```

- 动态公网 IP → 插件每次启动重新读，不写死。
- **使用**：第一次在生图/生视频提示词里全名指明「使用文件发布插件，将生成的图片和视频发布到公网上」；之后只需补一句「**并发布到公网上**」。
- 覆盖范围：图片、视频、**HTML 报告**（任何文件类产物）。
- **无公网 IP 怎么办**：视频未给方案。需另配内网穿透（Cloudflare Tunnel / frp / ngrok），把穿透后的公网域名填进插件配置页。这一步要提前跟用户确认。

### 第 4 步：控制能力

**4a. 浏览器 — ego(lite)**

1. 装 ego(lite) 应用（[lite.ego.app](https://lite.ego.app)）。首次启动问是否迁移 Chrome 数据 → **选是**，Agent 继承你的登录态、Cookie、书签、扩展，不必反复登录。
2. 验证环境变量（不返回路径就是没生效）：
   ```bash
   where ego-browser      # Windows
   which ego-browser      # macOS / Linux
   ```
3. 装 skill：
   ```bash
   npx skills add citrolabs/ego-lite
   ```
4. 验证：`/ego-browser` + 任务，或直接说"用 ego-browser 去获取某视频网站的视频数据"。

> 特性：每个 Agent 有独立 Space，后台跑不抢你的前台标签页；能力以 JS 函数暴露（代码式，非 CLI 式），复杂任务更快更省 token；数据存本机。
> 🔴 **不是所有联网任务都用它**。公开事实/新闻/少量文献 → 用 AnySearch（更快更省 token）。ego(lite) 用在：需登录的页面、JS 动态站、连续滚动、跨页提取、核验真实页面状态。
> 🔴 继承登录态 = Agent 以你的身份访问已登录站点。官方自述有"本地优先、任务范围限制、操作可见、人工接管"，但不能替代权限控制与操作审计。敏感动作（支付、删除、发布）必须人工确认。

**4b. 手机 — 无线 ADB**

```
先让我的 DeepSeek harness 具备接入操作真实手机的能力，使用安卓的 ADB 就可以，而且要支持无线 ADB。
```

> 🔴 **必须显式写"支持无线 ADB"**，否则 Agent 默认给有线，手机被线绑在电脑旁。
> Android 11+ 可用配对码直接无线连；老版本先插一次线开启无线；**两端必须同一 WiFi**。
> 无线只是连接方式变了，读屏、点击、截图是同一套 ADB 能力。

**4c. 设备工作台（浏览器 + 手机都接好之后再建）**

```
围绕刚才接入的这两个能力，再给它做一个工作台页面，可以看到设备的执行过程以及监控执行任务的过程，并且将这一套能力和这个工作台做成一个 DeepSeek Harness 的插件
```

三职责：**看**（设备列表 + 执行过程 + 任务监控）、**介入**（随时接管，做完交还 Agent）、**留痕**（过程报告 + 结果报告）。

### 第 5 步：AnySearch

```bash
npx -y @deepseek-ai/dsh plugin --profile web add @anysearch/anysearch-dsh
# 或源码方式
npx -y @deepseek-ai/dsh plugin --profile web add github:anysearch-team/anysearch-dsh
```

前置：Node.js 22.19 或 24+，**pnpm 11.7 必须在 PATH**（DSH 插件命令用 pnpm 管 profile 依赖）。
API key：anysearch.com → API Keys，写入凭据 `ANYSEARCH_API_KEY: "as_sk_xxx"`。免 key 可用匿名额度；配 key 每天 1000 次免费。
提供：`web_search`、`web_fetch`（Extract 清洗正文）、`anysearch_capabilities`（探测可搜域/垂类/参数）、`anysearch_search`（定向）、`anysearch_batch_search`（1–5 并发，单个失败不影响其他）。

> 🔴 **不点名不触发**。使用时必须写「请使用 anysearch 帮我检索…」，否则仍走默认搜索，等于白装。

验证：
```
请使用anysearch帮我检索一下全网关于deepseek harness最值得安装的插件，并再生成一份精美的html
```

### 第 6 步：验收

| 能力 | 验收指令 | 通过标准 |
|---|---|---|
| 生图 | `请调用我电脑的 comfyui 帮我生成一个小猫的图片` | 出图，路径可打开 |
| 生视频 | 同上追加 `然后再帮我生成视频` | 出视频，可播放 |
| 文件发布 | 生图时加「并发布到公网上」 | 返回公网 URL，本机/远端/手机都能打开 |
| 浏览器 | `/ego-browser 去获取某视频网站的视频数据` | 讲述执行过程 + 样本总量 + 产出报告 |
| 手机 | 让它用手机打开某 App 首页 | 读屏/点击/截图成功，无线连接 |
| 工作台 | 打开左侧菜单的设备工作台 | 设备列表可见，可接管可交还 |
| 搜索 | `请使用anysearch帮我检索…` | 返回带来源的结构化结果 |
| 远程（可选） | AgentsAnywhere PC 端 + 手机端各开一次 | 图/视频/HTML 都能正常打开 |

**每装完一项立刻用一句具体指令实测，不要攒到最后。**

## ⚠️ B — 边界

**不适用**：
- 非 DSH 的 Agent 框架（Claude Code / Codex / OpenClaw / WorkBuddy 各有独立插件路径，本 skill 只管 DSH）
- 只需要对话能力的用户 → 网页版够了，别装
- 无独显且生图需求低频 → 别碰 ComfyUI，直接走 Agnes 云

**已知风险**：
| 风险 | 处置 |
|---|---|
| DSH 是 developer preview，API 会破坏性变更 | 命令以本机 `dsh plugin --help` 为准，不照抄旧文档 |
| DSH 升级丢 workspace/session/plugin state | 升级或用恢复功能前，退出 DSH 并整目录备份 DSH_HOME |
| Agnes 视频排队严重 | 只当生图备选，视频别指望 |
| Agnes "免费"可能调整 | 官方保留按容量/稳定性/策略调整的权利，以平台最新说明为准 |
| 无公网 IP | 视频无方案，需另配内网穿透（Cloudflare Tunnel / frp / ngrok） |
| ego(lite) 继承登录态 | 敏感动作人工确认；不设为所有联网任务的默认入口 |
| AnySearch 不点名不触发 | 提示词里必须写"请使用 anysearch" |
| Comfy CLI 自动路由云端 | 固定 `--where local`，避免误扣 Comfy 积分 |
| 工作设备休眠 | 远程即失联，需保持开机 + 联网 + 连接服务运行 |
| ego(lite) 无线 ADB 首次配对 | Android 11+ 配对码直连；老版本先插一次线；两端同一 WiFi |

## 📋 A1 — 作品中的案例

原视频作者（李君陌，4060Ti 16G / Windows）最终配置：

| 层 | 装了什么 |
|---|---|
| 底座 | DSH 官方桌面端 + AgentsAnywhere（PC + 手机） |
| 生图 | Agnes 云（备选）+ ComfyUI 本地 **Z-Image**（主） |
| 生视频 | ComfyUI 本地 **MiniMax H3**（图生视频，唯一视频模型） |
| 产物管理 | 资源中心插件（图/视频/音频/动图 + 提示词 + 模型 + 分辨率 + 参数） |
| 远程多模态 | 文件发布插件（HTTP 服务 + 自动读动态公网 IP + 独立配置页） |
| 浏览器 | ego(lite) + `npx skills add citrolabs/ego-lite` |
| 手机 | 无线 ADB |
| 监控 | 设备工作台插件（可接管/交还 + 双报告） |
| 搜索 | AnySearch（`--profile web`，每天 1000 次免费） |

演示成果：远端手机发指令 → 家里 DSH 用 ego 采集视频网站数据 + AnySearch 检索 → 生成 HTML 分析报告 → 文件发布插件给出公网链接 → 手机直接打开。全部在同一会话里实时同步。

## 🔗 相关

- `references/prompts.md` — 11 段提示词模板逐字原文（含原文时间码）
- `references/platform-notes.md` — Windows / macOS 双平台差异与命令对照
- `references/troubleshooting.md` — 失败模式与排查路径
