# 提示词模板库（逐字原文）

> 全部来自视频画面 OCR 逐字转录 + 官方文档交叉核实。时间码对应原视频。
> 占位符：`sk-xxx`（API key）、`as_sk_xxx`（AnySearch key）。

---

## ① AgentsAnywhere 插件安装 `[2:07]`

```
执行dsh plugin --profile desktop add @agents-anywhere/dsh-bridge-next@np，
并参考https://github.com/anywhere-labs/Agents-Anywhere完成插件安装
```

- profile = `desktop`
- 成功信号：DSH 左侧出现「远程控制」菜单 → 点开显示「Agents Anywhere 桌面端正在运行」
- 配对：AgentsAnywhere 客户端 → 加号 →「使用桌面端程序来链接」→ 左侧设备出现本机 →「运行中」
- 手机：AgentsAnywhere →「手机链接」→「连接手机」→ 装 App →「我已安装，显示配对二维码」→ 扫码

---

## ②-A Agnes 生图接入 `[4:23]`

```
参考文档帮我接入agnes的生图能力，https://www.agnes-ai.cn/zh-Hans/docs/agnes-image-25-flash，我的apikey是sk-xxx。
```

- 前置：agnes-ai.cn 注册 → 创建密钥
- 首次 403 → 跟 DSH 说"再仔细检查一下"，第二次成功
- 验证：`请使用 agnes 帮我做一张小猫的图片`

**Agnes Image 2.5 Flash API 事实**（wiki.agnes-ai.com）：
- `POST https://apihub.agnes-ai.com/v1/images/generations`（国内站 `https://apihub.agnes-ai.cn/v1`）
- Header：`Authorization: Bearer YOUR_API_KEY`、`Content-Type: application/json`
- `model`: `agnes-image-2.5-flash`
- `size`: `1K` / `2K` / `3K` / `4K`（推荐档位）；`ratio`: `1:1` `3:4` `4:3` `16:9` `9:16` `2:3` `3:2` `21:9`
- `image[]`：图生图/多图合成时必填，支持公网 URL 或 Data URI Base64
- `return_base64` / `extra_body.response_format`（`url` | `b64_json`）
- ⚠️ 1920x1080 / 2560x1440 不是原生输出尺寸，会被归一化（如 16:9 1K → 1312x736）。要精确画布需下游裁剪。

---

## ②-B Agnes 生视频接入 `[4:57]`

```
然后帮我用同样的方式，接入Agnes的生成视频的能力，这是文档：https://www.agnes-ai.cn/zh-Hans/docs/agnes-video
```

- ⚠️ 2026-12 时点排队严重，"基本上属于一个用不了的状态"。装上备用，别当主方案。

---

## ②-C ComfyUI 本地接入 `[6:03]`

```
我电脑上已经装好了ComfyUI了，请根据我电脑的配置选择合适的模型，调用ComfyUI来生图和生视频
```

**指定模型变体**（用户已知道要用哪个模型时）：

```
我电脑上已经装好了ComfyUI了，请调用ComfyUI来生图和生视频，生图用 Z-Image，图生视频用 MiniMax H3。
```

- DSH 会调 ComfyUI CLI 模式、探测硬件、问你几个问题、给出模型选择让你确认
- 验证：`请调用我电脑的 comfyui 帮我生成一个小猫的图片，然后再帮我生成视频`

**Comfy CLI 参考**（docs.comfy.org）：
```bash
pip install comfy-cli
comfy set-default --where local          # 固定本地，避免误走云端扣积分
comfy validate --workflow zimage.json    # 先验证，不花算力
comfy templates fetch image_z_image_turbo --out zimage.json
comfy workflow set-slot zimage.json 57.text="a lighthouse at dusk"
comfy run --workflow zimage.json --where local --wait | comfy download
comfy skills list                        # comfy / comfy-fragments / comfy-debug / comfy-relay / comfy-director
comfy skills install                     # 装 5 个内置 agent skill
```

---

## ②-D 资源中心插件 `[7:05]`

```
将Agnes和ComfyUI生成的所有图片和视频，给我做一个类似于图片与视频资源中心的插件，也可以加在左侧的菜单上。
在这个插件里，可以看到所有的图片以及生成的提示词，所有的视频及其提示词，这些也可以进行预览
```

字段：文件 / 提示词 / 模型 / 分辨率 / 参数 / 类型（图、视频、音频、动图）。

---

## ③ 文件发布插件 `[8:25]` ★ 远程多模态前提

```
我现在在用 AgentAnywhere 这样的远程连接 DeepSeekHarness 的工具，但是这个工具有个问题：如果我做了一些生图、生视频或者生成文件，因为它是远程链接，默认是按照本地路径来生成的，所以是打不开的。

所以我现在想做一个插件，具体设想如下：

1、触发机制：在我生成图或者视频的时候，它会去调用这个插件，把插件部署成一个 HTTP 服务。
2、网络配置：可以给它配置一个公网 IP，或者让它能自动读取我电脑所在的公网 IP，因为我的电脑是有公网 IP 的，但是它是家庭宽带的动态公网 IP。
3、给插件的配置增加单独的一个配置页
```

**使用**：
- 首次：在生图/生视频提示词里全名指明「使用文件发布插件，将生成的图片和视频发布到公网上」
- 后续：补一句「**并发布到公网上**」

**覆盖**：图片、视频、HTML 报告（任何文件类产物）。

**无公网 IP 变体**（视频未覆盖，本 skill 补充）：
把第 2 条改为——
```
2、网络配置：我的电脑没有公网 IP，请把 HTTP 服务绑定到 <内网穿透工具> 分配的公网域名（如 Cloudflare Tunnel 的 https://xxx.trycloudflare.com），并在配置页里允许我填写这个域名。
```

---

## ④-A ego(lite) 浏览器 `[10:31]–[10:51]`

环境变量验证：
```bash
where ego-browser      # Windows
which ego-browser      # macOS / Linux
```

装 skill：
```bash
npx skills add citrolabs/ego-lite
```

- 前置：装 ego(lite) 应用（lite.ego.app）→ 首次启动问是否迁移 Chrome 数据 → **选是**
- 验证：`/ego-browser 去获取某视频网站的视频数据`
- 官方一键 setup 提示词（README）：
  ```
  Set up ego lite for me: https://github.com/citrolabs/ego-lite
  Read `skills/ego-browser/references/install.md` and follow the steps to install ego lite.
  ```

---

## ④-B 无线 ADB 手机控制 `[12:08]`

```
先让我的 DeepSeek harness 具备接入操作真实手机的能力，使用安卓的 ADB 就可以，而且要支持无线 ADB。
```

- ⚠️ 必须显式写"支持无线 ADB"，否则默认给有线
- Android 11+ 配对码直接无线连；老版本先插一次线开启；两端必须同一 WiFi
- 无线只是连接方式变了，读屏/点击/截图是同一套 ADB
- 验证：让它用手机打开某 App 首页，搜索某关键词，产出 HTML 报告

---

## ④-C 设备工作台插件 `[12:25]`

```
围绕刚才接入的这两个能力，再给它做一个工作台页面，可以看到设备的执行过程以及监控执行任务的过程，并且将这一套能力和这个工作台做成一个 DeepSeek Harness 的插件
```

- ⚠️ 必须在浏览器 + 手机都接好之后建（"围绕刚才接入的这两个能力"）
- 三职责：看（设备列表/执行过程/任务监控）、介入（随时接管，做完交还 Agent）、留痕（过程报告 + 结果报告）

---

## ⑤ AnySearch 接入 `[13:44]`

```bash
npx -y @deepseek-ai/dsh plugin --profile web add @anysearch/anysearch-dsh
```

```bash
# 或 GitHub 源码方式
npx -y @deepseek-ai/dsh plugin --profile web add github:anysearch-team/anysearch-dsh
```

- profile = `web`（与 AgentsAnywhere 的 `desktop` 不同）
- 前置：Node.js 22.19 或 24+，**pnpm 11.7 必须在 PATH**
- API key：anysearch.com → API Keys → 写入凭据 `ANYSEARCH_API_KEY: "as_sk_xxx"`
- 免 key 可用匿名额度；配 key 每天 1000 次免费
- 验证（必须点名）：
  ```
  请使用anysearch帮我检索一下全网关于deepseek harness最值得安装的插件，并再生成一份精美的html
  ```

**自定义配置块**（一般不需要，插件自带 profile layer 已自动挂载）：
```yaml
- id: web-search-anysearch
  config:
    apiKeyEnv: ANYSEARCH_API_KEY
    baseURL: https://api.anysearch.com
    maxRenderedContentChars: 12000
```
保持 id `web-search-anysearch` 不变；不要在别的 ID 下加第二个 AnySearch provider。

**工具集**：`web_search`（原生，带标题/摘要/URL）、`web_fetch`（Extract 清洗正文）、`anysearch_capabilities`（探测可搜域/垂类/参数）、`anysearch_search`（标签/地区/语言/结构化参数定向）、`anysearch_batch_search`（1–5 并发，单个失败不影响其他）。

**Agent 自装引导**（anysearch-dsh README）：
```bash
curl -fsSL https://raw.githubusercontent.com/anysearch-team/anysearch-dsh/refs/heads/main/docs/agent-installation.md
```

---

## 组合验收示例 `[14:25]–[15:00]`

```
请使用anysearch帮我检索一下全网关于deepseek harness最值得安装的插件，并再生成一份精美的html，并发布到公网上
```

链路：AnySearch 检索 → 生成 HTML → 文件发布插件给公网 URL → AgentsAnywhere PC/手机打开 → 在同一会话追加指令（"帮我再去找更多的""找一些最新的案例"）→ 家里 DSH 继续执行，会话完全同步。
