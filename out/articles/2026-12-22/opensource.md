# Rattle 开源，性能之外看意图

今天开源板块最值得看的是 Anthropic 的 Rattle：一门宣称比 Rust 快至多 10 倍、要终结“写给人看的代码”的新语言。性能数字当然抓眼，但更值得琢磨的是社区对设计意图的质疑：它是否在让机器学习研究更难被外部复现。若这一判断成立，开源释放的是代码，而不是可审计、可复制的研究能力。其余几条则指向同一趋势：agent 的运行时、交互协议与端侧推理，正在被一层层补齐。

## Anthropic 的 Rattle：性能之外，意图更值得看

Anthropic 开源了新语言 Rattle，宣称要终结“写给人看的代码”，性能比 Rust 快至多 10 倍。关键点不在“快 10 倍”这个数字本身，而在社区同时提出的质疑：Rattle 的设计意图可能是让机器学习研究更难被外部复制。这一质疑尚无定论，但它把问题从语言性能拉到了研究可复现性：如果语言优先服务机器生成与优化，人类可读性、审计成本和复现门槛都会重新定价。对团队而言，采用前需要看基准测试、工具链成熟度，以及它究竟为谁而写。

> 原文：[InfoQ](https://www.infoq.cn/article/JEybc1fjWUhsmVKiNw7Z)

## Earendil 开源 agentic OS，顺手融了 2500 万美元

做编码 harness Pi 的 Earendil 完成 2500 万美元种子轮，并发布开源 agentic 操作系统 Pi Roam。所谓 agentic OS，可以理解为把 agent 的运行、工具调用与任务编排做成系统层能力，而不只是一个聊天入口或 IDE 插件。融资与开源绑定出现，说明资本市场和开发者生态正在争夺同一层：谁定义 agent 的“操作系统”，谁就可能掌握任务分发与工具接入的入口。接下来要看 Pi Roam 的兼容性、权限模型和真实工作负载表现。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/)

## antirez 的 ds4：给 DeepSeek 4 做本地推理

Redis 作者 antirez 发布 ds4，为 DeepSeek 4 Flash / Pro 提供本地推理引擎，覆盖 Metal、CUDA、ROCm 三种后端，并在 GitHub 趋势榜走红。关键点是“本地 + 多后端”：它把模型推理从云端 API 拉回到开发者的笔记本和本地 GPU，降低延迟与数据外流风险。对个人开发者和边缘部署来说，这类工程的实用价值往往高于又一个榜单模型；但本地推理的瓶颈仍在显存、量化质量和维护节奏，ds4 能否从趋势项目变成稳定工具，要看后续版本。

> 原文：[GitHub](https://github.com/antirez/ds4)

## 紫东太初开源 4B 具身模型：参数减半，能力反升

紫东太初开源一款 4B 具身新模型，主打“一脑多形”，聚焦物理世界感知与本体控制，并宣称参数减半后能力反升。具身模型的关键不在参数量，而在能否把感知、决策和不同机器人本体的控制统一起来；“一脑多形”如果成立，意味着同一套模型可以迁移到多种硬件形态，降低机器人厂商的适配成本。需要保留的判断是：4B 级模型在真实场景中的鲁棒性、控制频率和泛化能力，仍要看论文与评测，不能只看参数故事。

> 原文：[量子位](https://www.qbitai.com/2026/12/518393.html)

## 谷歌开源 GNM：人体模型与感知栈

Google 开源 GNM，一套参数化人体模型与感知栈生态，首个发布的是 GNM Head，并登上 GitHub 趋势榜。参数化人体模型的价值在于用可调参数表达体型、姿态和面部结构，便于驱动、重建与感知任务复用；谷歌先放出头部模块，也像是在为后续身体与感知生态铺路。对 AR/VR、数字人和机器人仿真团队来说，这类基础模型比单点应用更值得跟踪，因为标准一旦形成，上层工具的迁移成本会显著上升。

> 原文：[GitHub](https://github.com/google/GNM)

## google-research 的 Harness²：递归式 agent 框架

Google Research 开源 Harness²，主打面向开放世界的递归式 agent harnessing，与近期 agent harness 热潮呼应。Harness 是包裹在模型外面的运行框架，负责约束、工具接入和任务循环；递归化的想象空间在于，让 agent 不仅能完成任务，还能参与构建或改进自己的 harness。但这也带来调试与安全难题：层级越深，行为越难审计，错误越容易被放大。它更适合被看作研究信号，而不是马上上生产的框架。

> 原文：[GitHub](https://github.com/google-research/harness2)

## AG-UI：把 agent 接进前端应用的协议

AG-UI 提出 Agent-User Interaction Protocol，试图定义前端应用与 agent 交互的标准协议，并在 GitHub 趋势榜获得关注。AG-UI 补的是用户交互层：事件如何流式呈现、状态如何同步、用户操作如何回传给 agent。若协议被主流前端框架和 agent 运行时接受，开发者就不必为每个模型或后端重写交互层；但协议层竞争最终看生态采用度，而不是仓库 star 数。

> 原文：[GitHub](https://github.com/ag-ui-protocol/ag-ui)

## LiquidAI 的 DFlash2：端侧推理提速 4.5 倍

LiquidAI 公布 DFlash2 drafter 方案，让 LFM3 在笔记本和手机上推理最多提速 4.5 倍。草稿模型的核心作用，是在主模型之外提供更轻的推理路径，把部分计算从端侧瓶颈中挪开；DFlash2 的看点是把这套思路做到笔记本和手机这类受限设备。对本地 AI 来说，4.5 倍很有吸引力，但实际体验仍取决于输出质量、内存占用和持续推理的发热控制，速度提升不等于能力提升。

> 原文：[Hugging Face Blog](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)

今天这批开源项目透露出一个清晰信号：竞争正在从模型权重转向 agent 时代的基础设施——语言、操作系统、交互协议、推理引擎和人体感知栈。留给读者的问题是：当这些层都被开源，真正的护城河会落在生态标准，还是工程细节？