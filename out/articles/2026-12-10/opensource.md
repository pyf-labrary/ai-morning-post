# 显存不够，开源开始向 SSD 要空间

今天开源板块最值得看的是 MiniMax 的 MFlashKV：它把稀疏注意力的 KV 缓存从 HBM 挪到 NVMe SSD 上，在 M4 的 Agent 轨迹上跑出与全 HBM 持平的吞吐，并扩展到 53.8K tokens/s。这不是孤立的单点优化——magnitude 把权重拆到 SSD、context-mode 把工具输出挪出窗口，三条线指向同一件事：把昂贵的内存层级让出来，用便宜存储换容量。当「上下文能开多长」成为产品卖点，工程竞争的重心正在从算力转向存储层级的设计。

## MFlashKV：KV 缓存搬到 SSD，吞吐不塌

MiniMax 开源了 MFlashKV，一个 GPU 驱动的 NVMe 引擎，把稀疏注意力（sparse attention）的 KV 缓存放到 SSD 上。官方给出的数据是，在 M4 的 Agent 轨迹上追平全 HBM 方案的吞吐，并扩展到 53.8K tokens/s。

关键点在「GPU 驱动」和「稀疏」这两个限定词：前者决定数据搬运不经过过多 CPU 中转，后者决定真正需要驻留的 KV 条目远少于全量，SSD 的带宽和延迟才有机会被掩盖。两条缺一，SSD 就会被 HBM 按在地上。

为什么重要：显存一直是长上下文与 agentic 负载的硬约束，扩容 HBM 等于换卡。把冷 KV 下沉到本地 NVMe，是在既有硬件上换上下文容量的一条现实路径，也意味着「上下文能开多长」开始由存储子系统而非显卡型号决定。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/)

## Chrome DevTools MCP：让编码 Agent 自己看控制台

ChromeDevTools 团队开源了 chrome-devtools-mcp，让编码 Agent 直接驱动浏览器开发者工具做调试。

关键点在 MCP 补上的那块视野：过去 Agent 改前端代码靠读源码和猜，console 报错、网络请求、DOM 运行时状态都在它视野之外。有了这层 MCP，Agent 可以自己打开页面、复现问题、读报错，形成「改—验—再改」的闭环。

为什么重要：浏览器官方团队亲自下场写 MCP server，说明 Agent 的工具接口正从社区自发走向平台方供给。这类运行时观测能力，比再多几个代码补全插件更能决定 Agent 在前端场景里到底能不能用。

> 原文：[GitHub - ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

## magnitude：把模型拆到 GPU、RAM 和 SSD

magnitude 是一个开源推理引擎，把模型分布到 GPU、内存与 SSD 上，目标是让普通 Mac 和 PC（含纯 CPU 机器）也能跑大模型。

关键点在分层策略：显存装不下的部分下沉到 RAM，RAM 也装不下再落到 SSD，用带宽换容量。思路不算新——llama.cpp 的 offload 已经做过前半段——但把 SSD 显式纳入层级、并面向消费级设备做工程化，是它值得看的地方。

为什么重要：它和 MFlashKV 是同一条线的两端，一个省 KV 缓存，一个省权重。两者叠加指向同一个判断：端侧跑大模型的门槛，正从「你的显卡够不够」变成「你的存储够不够快」。

> 原文：[GitHub - magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

## OpenViking：Agent 记忆与 RAG 合成一个库

火山引擎开源 OpenViking，定位是面向 AI Agent 的「自进化上下文数据库」，把 Agent 记忆、知识 RAG 与技能统一管理。

关键点在「统一」二字。现在做一个像样的 Agent，记忆一套方案、知识库一套方案、技能描述又是另一套，上下文拼装逻辑散落在应用层。OpenViking 试图把三者收进同一个存储与检索层，让上下文组织变成数据库的职责，而不是 prompt 里的手艺。

为什么重要：上下文工程（context engineering）正在从技巧问题变成基础设施问题，谁掌握上下文的存储与检索层，谁就掌握 Agent 的行为上限。云厂商愿意开源这类组件，抢的是默认选项。

> 原文：[GitHub - volcengine/OpenViking](https://github.com/volcengine/OpenViking)

## Unsloth 加本地 UI：从脚本到图形界面

Unsloth 新增本地图形界面，支持 GGUF、MLX 两种格式，覆盖 Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX 等模型的运行与训练。

变化本身不复杂：Unsloth 此前以微调加速库的形象存在，用户得写脚本；加了 UI 之后，「下载模型—跑推理—微调」变成点选操作，同时保留 GGUF（跨平台）与 MLX（Apple 芯片）两条路径。

为什么重要：微调工具的竞争已经从「快多少倍」转向「谁先被非专业用户用起来」。图形界面会吸来一批不做工程、只要结果的用户，而这些人往往才是模型落地的真实需求方。

> 原文：[GitHub - unslothai/unsloth](https://github.com/unslothai/unsloth)

## context-mode：把工具输出挡在上下文窗口外

context-mode 是一个免费本地插件，用沙箱加 SQLite FTS5 检索，把工具调用产生的输出移出上下文窗口，官方口径是减少 99% 上下文字节，兼容 Claude Code、Codex、Gemini CLI 等十余种 Agent。

它盯的痛点很具体：Agent 跑长任务时，撑爆窗口的往往不是对话，而是 grep、日志、网页抓取这类工具返回的大段文本。把这些内容落到本地库、按需检索，等于给 Agent 加了一层外部工作记忆。

为什么重要：99% 是厂商口径，实际取决于任务形态，不必全信；但方向是对的——窗口是稀缺资源。这类「窗口外部化」的插件，大概率会被 Agent 框架本身吸收掉。

> 原文：[GitHub - mksglu/context-mode](https://github.com/mksglu/context-mode)

## LangBot：多平台 IM 机器人的脚手架

LangBot 是一个面向生产的多平台 Agent IM 机器人开发平台，覆盖微信、飞书、钉钉、Discord、Slack 等渠道，集成知识库与插件系统。

关键在渠道适配这四个字。国内 IM 生态接口碎片化、审核机制各异，把同一套 Agent 逻辑接进多个平台，工程量往往超过模型本身。LangBot 把这块做成了公共层，开发者只需关心业务逻辑。

为什么重要：Agent 的最后一公里是「用户在哪儿」。对企业来说，模型能力是采购项，渠道接入是苦力活——苦力活被开源填平，小团队也能低成本验证「Agent 进 IM」的产品假设。

> 原文：[GitHub - langbot-app/LangBot](https://github.com/langbot-app/LangBot)

## Datasette 插件：本地 Qwen 做数据分析

Simon Willison 发布 datasette-llama-server 系列插件，把 llama.cpp 服务与本地 Qwen 模型接进 Datasette，用于数据分析和自定义应用。

关键在组合方式：Datasette 管结构化数据与查询，llama.cpp 管本地推理，两者通过插件咬合，数据不出本机就能做自然语言分析。相比调用云端 API，这条路在隐私和成本上都更可控。

为什么重要：这是一个典型的个人工具链样本——不做平台，只做插件，把本地模型塞进已有工作流。比起通用聊天界面，这种嵌入式用法更接近大多数人真正会用 AI 的方式。

> 原文：[Simon Willison](https://simonwillison.net/2026/Dec/9/running-local-llms/)

今天这八条里有近一半在解同一道题：上下文和权重都太占昂贵内存，于是往 SSD 和外部库里挪。值得追问的是——当存储层级被重新设计之后，你手上那套默认「窗口够大」的 Agent 架构，还有多少前提站得住？