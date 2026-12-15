# 给智能体省上下文，成了今天开源的主线

## 导语

今天开源板块最重要的动作来自 HeyGen：它把视频编辑器 hyperframes 开源出来，标题直指「写 HTML 就出 MP4」——这让 agent 多了一种可直接调用的产出格式。但把 8 条放在一起看，主线其实是另一件事：context-mode、微软 TokenEconomizer、OpenAI 的 Skills 目录，三个项目在同一个方向上发力，即给编码智能体的上下文窗口和账单做减法。当模型能力趋同，工程侧的成本与上下文管理正在成为新的差异化战场。

## HeyGen 开源 hyperframes：用代码剪视频

HeyGen 把 AI 视频编辑器 hyperframes 开源。按其仓库描述，它既可以直接剪辑素材，也支持通过 Claude Code、Codex 这类编码智能体来创作和改编视频，另外提供一个免费的 Studio 应用。

关键点在于「写 HTML 就出 MP4」这一路径：它把视频生产抽象成生成标记语言，让模型擅长的文本生成直接对接渲染管线，而不是让 agent 去操作一个图形界面。相比让智能体点击时间线，这条路天然可复现、可版本化，也更容易接入自动化流程。对做内容流水线的团队，这是一个值得先跑一遍 demo 的仓库；至于实际成片质量和渲染效率，仓库里没有给出对比基准，需要自己验证。

> 原文：[github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

## 谷歌 A2UI 1.0：智能体和界面可以互相调用

谷歌发布 A2UI 1.0，为智能体界面新增双向函数调用（bidirectional function calling）能力，让 Agent 与 UI 之间可以互相发起调用。

单向的「agent 调 UI」已经很常见，双向的意义在于 UI 端的事件与用户操作也能把请求主动交给 agent 处理，交互链路的起点不再固定。对于做 agentic 应用的产品团队，这意味着界面不再只是一层渲染，而更接近于 agent 的一个持久连接的外部状态源。1.0 版本本身说明接口形态已相对稳定，值得关注的是它能否被社区当作事实标准接入，而不是谷歌内部的又一套私有协议。

> 原文：[InfoQ 中文](https://www.infoq.cn/article/ZJuOTw3W2pRUNUqK7XYK)

## context-mode：把工具输出挡在上下文窗口之外

一个本地插件 context-mode 的做法是：用沙箱加 SQLite FTS5 检索来管理工具输出，而不是把大段原始结果直接塞进上下文窗口。项目宣称可将上下文字节数减少 99%，兼容 Claude Code、Codex、Gemini CLI 等十余种 agent。

思路并不复杂——工具返回的脏数据先落盘入索引，agent 需要时按关键词查回来。但它切中的是当下编码智能体最真实的痛点：长任务中，读取文件和输出的日志很快会把上下文窗口占满。99% 这个数字缺乏对照组，建议自行压测；如果方向成立，这类「上下文外置」的做法会取代单纯压缩 prompt 的常见做法。

> 原文：[github.com/mksglu/context-mode](https://github.com/mksglu/context-mode)

## 微软开源 TokenEconomizer，不碰模型也能省钱

微软发布 TokenEconomizer，用经验驱动的黑盒方式为编码智能体做成本控制，明确不需要改动模型本身。

「经验驱动」和「黑盒」这两个限定词值得注意：它意味着方案作用于调用层，通过积累运行经验来调整策略，而不是依赖模型内部的注意力或结构化输出。好处是可直接套用在现有 agent 上，不绑定具体模型；代价则是这类收益往往是统计意义上的，遇到分布外的任务能否保持效果需要观察。对于已经在给编码 agent 算账的团队，这是比自研限流策略更省力的起点。

> 原文：[github.com/microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)

## 小米参与开源 OmniVoice：600+ 语言语音克隆

k2-fsa/OmniVoice 提供了一个覆盖 600 多种语言的高质量语音克隆 TTS 项目，仓库标注小米参与。

600+ 语言的覆盖面是最值得看的部分。语音克隆此前的公开成果大多集中在头部语种，低资源语言往往只有勉强可用的合成质量。如果这一覆盖范围属实，它对做出海产品和多语言内容分发的团队价值会比较直接。需要注意的是，语言数量多不等于每种语言的音色克隆质量一致，评测数据仍要自己按目标语种抽取。

> 原文：[github.com/k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice)

## OpenAI 开源 Codex Skills 技能目录

openai/skills 仓库发布了 Codex 的技能目录（Skills Catalog），为编码智能体提供一套可复用的技能集合。

「技能」这个抽象正在从各家自建的私有配置变成可分发、可复用的资产。OpenAI 把它开源，实际上是在给 Codex 生态划定一种扩展格式——如果社区跟进，技能目录就有机会变成类似包管理器的角色，而不只是官方示例收集。对团队来说，现在趁早看一眼它的组织方式和粒度，比之后被动适配更划算。

> 原文：[github.com/openai/skills](https://github.com/openai/skills)

## 百度开源 Unlimited-OCR，主打一次长程解析

百度开源 Unlimited-OCR，定位是 one-shot 长程解析，并宣称开启「无限 OCR」时代。

长文档 OCR 的瓶颈通常不在识别精度，而在超长页面序列带来的上下文预算和一致性问题——一次读完而不是分块拼接，是它要解决的场景。宣传语可以打折看，真正需要验证的是分页边界、跨页表格和长程结构还原这些容易被 demo 掩盖的环节。「无限」的命名方式提示它可能更强调长度容忍度，而非全场景质量。

> 原文：[github.com/baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR)

## 谷歌开源 Harness²：探索递归智能体编排

google-research 发布 harness2，探索面向开放世界的递归式智能体编排（Recursive Agent Harnessing）。

递归意味着智能体可以自行生成并调度子智能体，把任务分层拆解，而不是在一条固定的工作流里串行执行。这条路线在开放世界场景下有想象空间，也伴随众所周知的失控与成本扩散问题：每一层递归都是新的 token 账单和新的失败点。目前它属于 research 项目，适合当作思想参考，而不是生产依赖。

> 原文：[github.com/google-research/harness2](https://github.com/google-research/harness2)

## 结语

把今天的 8 个仓库串起来，一句话：开源社区正在为智能体补工程层，而不是补模型层。留个问题给做 agent 的读者——上下文外置、成本控制、技能目录，这三件事你会先做哪一件？