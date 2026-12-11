# 开源工具开始拆内存墙

今天开源板块最值得看的不是又一个模型，而是 MiniMax 把 KV Cache 从 HBM 挪到了 SSD：MFlashKV 在自身 agent 轨迹上追平全 HBM 吞吐，并扩展到 53.8K tokens/s。同一批更新里，magnitude 把权重拆到 GPU、RAM、SSD 三层，两条路指向同一个判断——推理的成本瓶颈正从算力转向内存层级。另一件需要今天就动手的是 orjson 的未修复严重漏洞：开源底层的风险，往往出在最不显眼的那一层。

## MiniMax 开源 MFlashKV，把 KV Cache 放到 SSD

MiniMax 开源了一个 GPU 驱动的 NVMe 引擎 MFlashKV，把推理时最占显存的 KV Cache 下沉到 SSD。关键点在于它没有牺牲吞吐：在 MiniMax-M4 的 agent 轨迹上，MFlashKV 追平了全 HBM 方案，并扩展到 53.8K tokens/s。agentic 负载的特征是上下文长、会话多、命中模式不可预测，KV Cache 往往比权重更早占满显存；把它放到 SSD，等于用便宜的容量换昂贵的显存。这条路线成立与否，取决于 NVMe 的带宽与延迟能否被调度掩盖，MFlashKV 给出的答案是“在真实轨迹上可以”。如果后续被复现，长上下文推理的成本曲线会被重写。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/)

## Sakana AI 开源 AutoSim：让智能体从数据写出仿真器

Sakana AI 开源 AutoSim，让编码智能体直接从物理观测数据生成可读的仿真代码，而不是训练一个黑箱替代模型。评测覆盖 20 个数据集，AutoSim 在其中 9 个取得最低末步误差，优于 ShinkaEvolve 与 DISCO。这个结果的意义不在赢了几个点，而在输出形态：得到的是人能读、能改、能接进既有流程的仿真器代码，而非又一层不可解释的权重。对做科学计算与工程仿真的团队，这意味着“用数据校准模型”这一步可能被自动化；但 9/20 也说明它离通用还远，属于能用但要挑场景的阶段。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/10/sakana-ai-autosim-agents-write-simulators-from-data/)

## Meta 把 C++ 执行引擎 Velox 捐给 Linux 基金会

Meta 把 C++ 执行引擎 Velox 捐给 Linux 基金会，转入中立治理，并计划成立 Velox 基金会，Google、IBM、微软、英伟达、Uber 均已表态支持。Velox 是查询执行层的底层库，Presto C++ 与 Apache Gluten 都依赖它——也就是说，它已经处在数据栈的关键路径上。这类项目由单一厂商掌控时，下游采用者总要为治理风险折价；交给基金会，是把“能不能长期押注”从公司信用转成社区信用的标准做法。对做查询引擎、湖仓加速的团队，这是降低依赖风险的信号，也意味着贡献与路线话语权的窗口正在打开。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/10/meta-velox-linux-foundation-velox-foundation/)

## 国产触觉灵巧操作模型全栈开源，四榜登顶

国内团队开源了一个触觉灵巧操作模型，在四个榜单登顶，按原文表述，成绩超过 GPT-6.2 Astra 与 Fable 5.2；同时把触觉训练数据量提升近 10 倍，模型与数据全栈开放。具身智能（embodied AI）的公开数据一直稀缺，触觉尤其如此，因为采集依赖真实硬件与标定流程，“数据量 ×10 且开源”比名次更值得记录。如果这套数据能被复用，会降低后来者做灵巧操作的门槛，把竞争从“有没有数据”推向数据质量与标注体系。需要留意的是，榜单成绩与真机成功率之间通常仍有距离。

> 原文：[量子位](https://www.qbitai.com/2026/12/516393.html)

## Trail of Bits 披露 orjson 未修复严重漏洞

安全团队 Trail of Bits 披露了 Python JSON 库 orjson 中的严重漏洞，且当前尚无补丁。orjson 被广泛使用，这类底层序列化库通常作为间接依赖被引入，很多团队不会主动追踪它的版本与暴露面。当下的动作很明确：先盘点依赖树里有没有 orjson、出现在哪条调用链上、能否临时换成标准库 json 或其它实现，再决定是否加一层隔离。开源基础设施的脆弱性常常不在于最显眼的那一层——一个 JSON 库出问题，影响面可能覆盖整个 API 入口。

> 原文：[Simon Willison's Weblog](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/)

## LangBot：生产级多平台智能机器人开发平台

LangBot 是一个面向生产环境的多平台智能机器人开发平台，支持 Discord、Slack、LINE、Telegram、企业微信、飞书、钉钉、QQ 等渠道，内置工作流、Agent、知识库编排与插件系统。它的价值不在技术新颖度，而在覆盖度：国内团队要同时接飞书、企业微信、钉钉，海外要接 Slack、Discord，通常得自己写一层适配，LangBot 把这块重复劳动收敛掉了。适合内部工具、客服与社群运营类机器人；若需求是深度定制的 agent 行为，仍需评估它的抽象是否够用。渠道多本身也是维护负担，采用前值得看一眼各平台适配的更新活跃度。

> 原文：[GitHub](https://github.com/langbot-app/LangBot)

## magnitude：让模型在 GPU、内存、SSD 间自动分层

magnitude 是一个开源推理引擎，把模型按需拆分到 GPU、RAM 与 SSD 三层，目标是在普通 Mac 和 PC 上跑起大模型，兼容 Apple Silicon、NVIDIA、AMD、Intel 以及纯 CPU。它与 MFlashKV 是同一思路的不同切面：一个管权重，一个管 KV Cache，都在用存储层级换显存。对个人开发者和边缘设备场景，这意味着“本地跑得动”的门槛继续下移；对企业，则提供了在既有硬件上放大模型规模的低成本选项。分层调度的难点向来在命中率与延迟抖动，实际体验高度依赖工作负载的形状。

> 原文：[GitHub](https://github.com/magnitudedev/magnitude)

## LangChain 开源 deepagents：开箱即用的 Agent 骨架

LangChain 开源了 deepagents，定位是一个“电池齐全”的 agent harness（智能体运行骨架），提供现成的规划、工具调用与执行框架。它解决的是起步阶段的重复劳动：任务分解、循环控制、工具调度这些结构，每个团队都要写一遍，而写得对不对往往要到线上才暴露。把它当脚手架，可以把精力放在工具设计与领域逻辑上。需要提醒的是，harness 越齐全，对运行时行为的控制就越间接；对延迟、成本、可观测性有硬要求的场景，仍要确认它留了多少可插入的钩子。

> 原文：[GitHub](https://github.com/langchain-ai/deepagents)

---

今天这几条连起来看，开源社区在同时干三件事：把内存墙往外推、把治理权交出去、把脚手架搭好。留一个问题：当 KV Cache 都能放到 SSD，你还会为显存付溢价吗？