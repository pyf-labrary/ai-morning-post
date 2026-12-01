# 小模型扎堆，开源开始比谁更轻

今天开源板块最值得看的是百度开源的文心 Unlimited SVG：约 0.5B 激活参数，像画师一样逐笔复刻图像并输出可编辑 SVG，本地一键可跑。把它和同批出现的 mini-swe-agent、Claude-BugHunter、minimind 放在一起看，会发现一个共同点——开源项目的竞争点正从「参数规模」转向「单位算力能完成什么」。对技术选型的含义很直接：很多环节不必上大模型，小模型加上约束和技能包，反而更容易落地。以下 8 条，按重要性排列。

## 百度开源文心 Unlimited SVG：0.5B 逐笔画出可编辑矢量图

百度开源文心 Unlimited SVG，模型以逐笔方式复刻图像，输出的是可编辑的 SVG，而不是位图。

关键点在两个数字：约 0.5B 激活参数，以及可实时生成上万 Token 的复杂矢量图，且支持本地一键运行。这意味着结构化图形生成不必绑定大模型。

为什么重要：SVG 是可编辑的中间产物，输出能直接进入设计工具和前端代码，而不是停在预览图。更值得关注的是「逐笔」这种生成顺序——它把图像生成变成了可中断、可修正的序列任务，对交互式设计工作流更友好。当然，复刻保真度和复杂图形上的稳定性，还得实际跑过才知道。

> 原文：[雷峰网](https://www.leiphone.com/category/industrynews/gu8oO7GkK7kxTTHG.html)

## Hugging Face 秋季报告：给开源与闭源画一条对照线

Hugging Face 发布 2026 秋季开源生态报告，梳理开源模型、数据集与下游应用的规模变化，并给出开源与闭源在能力、许可、采用度上的最新对照。

关键点不在单点数字，而在三个维度被放进了同一张表：能力差距、许可证限制、实际采用度。多数团队做选型时只盯第一项。

为什么重要：许可是最容易被低估的变量。能力接近时，许可证决定能不能进生产环境；采用度则决定出问题时有没有人接盘、有没有社区补丁。这份报告更适合当作季度复盘的坐标系，而不是拿来给「开源是否追平闭源」下结论——那取决于你具体看的是哪一档模型、哪一种许可。

> 原文：[Hugging Face Blog](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)

## 英伟达开源 Aerial Sense：把 5G/6G 信号当传感器

英伟达开源 Aerial Sense，从 5G/6G 信号中提取物理世界信息，面向物理 AI（physical AI）。同期还发布 Model Risk Bench 和 GeoNeMo 工具包。

关键点：Aerial Sense 的思路是把通信网络本身变成感知层，不再额外堆传感器；Model Risk Bench 补的是模型风险评估，GeoNeMo 补的是地理空间智能体能力。感知、评估、智能体，三件套一起给。

为什么重要：对做机器人、智慧城市的团队，网络侧信息可能成为新的输入源，尤其在视觉被遮挡或成本受限的场景。判断是，英伟达在把「网络即传感器」从研究概念变成可调用组件，但这类能力高度依赖运营商侧的数据与部署条件，短期内更适合本身就有基础设施资源的团队。

> 原文：[NVIDIA Blog](https://blogs.nvidia.com/blog/wireless-networks-physical-ai/)

## minimind：两小时、单机，从零训一个 64M 小模型

开源项目 minimind 登上热榜，主打两小时、单机从零训练一个 64M 参数的小语言模型。

关键点是把数据、训练、推理的完整流程压到极低门槛：不需要集群，不需要复杂配置，适合教学与实验。

为什么重要：大多数人对 LLM 的理解停在调用 API，亲手跑一遍预训练或微调，对 loss 曲线、数据质量、超参的直觉会完全不同。这类项目的价值是「教育基础设施」，不是生产模型——它降低的是理解成本，不是推理成本。对团队来说，拿它做新人培训或快速验证训练管线，比直接上大模型划算得多。

> 原文：[GitHub - jingyaogong/minimind](https://github.com/jingyaogong/minimind)

## Claude-BugHunter：给 Claude Code 装上 85 项挖洞技能

Claude-BugHunter 是一个开源技能包，为 Claude Code 提供 85 项漏洞挖掘与外部红队技能，以及 16 条斜杠命令。

关键点不只是技能数量，而是两个约束设计：作用域约束引擎限定模型可操作的范围；基于公开 HackerOne 报告的七问校验门，用来过滤低质量发现、压低误报。

为什么重要：安全场景的 agent 落地，难点从来不是模型会不会挖洞，而是授权边界、误报控制和证据链。这个项目把红队流程拆成可调用技能，再用工程手段约束模型行为，思路比单纯堆 prompt 更接近生产可用。需要提醒的是，外部红队涉及法律授权，使用前必须确认目标范围。

> 原文：[GitHub - elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

## 100 行代码的 Agent，在 SWE-bench 拿到 74%

SWE-agent 团队开源 mini-swe-agent，用约 100 行代码实现 GitHub issue 自动修复，没有复杂配置。

关键点：在 SWE-bench verified 上超过 74%，与常见的大型 agent 框架形成鲜明对照。

为什么重要：这说明 agent 的效果很大程度上取决于任务接口设计——怎么读 issue、怎么改文件、怎么验证结果——而不是框架有多少层编排。对工程团队是个提醒：先把手上的 agent 砍到最小可用，再决定要不要加记忆、多智能体这些组件。同时也别把单一 benchmark 当结论，评测口径和 harness 细节仍值得看一眼。

> 原文：[GitHub - SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent)

## IBM 开源 Granite Docling V2：小模型接管文档转换

IBM 开源新一代 Granite Docling V2，一个紧凑的视觉语言模型，面向端到端文档转换。

关键点：把版面理解与结构化输出一起压进更小的体量，目标是文档进、结构化数据出，而不是分段调用多个模型。

为什么重要：文档解析是 RAG 和 agent 里最脏最累的前置环节，直接决定检索质量的上限。大模型做这件事成本高、延迟大，小模型更适合私有化部署和批量处理。这类「脏活模型」的商业价值常被低估——它不产生 demo 效果，但决定系统上限。选型时重点看复杂版面，比如表格、公式、多栏排版的还原度。

> 原文：[Hugging Face - IBM Granite](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)

## AI2 开源 Olmicro：小模型，主打可复现

Allen AI 在开放流程下构建了 Olmicro 系列混合架构小模型，主打效率与可复现。

关键点：不只是放权重，也强调构建过程可追踪。这一点在当下的开源模型里反而稀缺——权重易得，数据配比、过滤规则和评测方法才是复现的真正门槛。

为什么重要：对研究和受监管行业，「能不能复现」往往比「榜单高几分」更重要；混合架构则是小模型在效果与推理成本之间找平衡的常见路径。判断是，可复现正在成为开源模型的新卖点，但这类项目的实际价值要等社区真正跑通复现之后才能确认。

> 原文：[Hugging Face - Allen AI](https://huggingface.co/blog/allenai/olmicro)

这一批项目比的不是谁更大，而是谁能在更小的算力上把一件事做完。你的技术栈里，有哪些环节其实一个 0.5B 就够了？