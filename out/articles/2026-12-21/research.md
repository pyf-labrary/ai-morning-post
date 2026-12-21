# AI 宣称证明 BSD 猜想，数学界如何验收

OpenAI 在 GitHub 挂出一份预印本，称其内部模型证明了 Q 上椭圆曲线的 BSD（Birch and Swinnerton-Dyer）秩猜想，这是该模型继多个未解数学问题之后又一次“出题—结题”。如果结论成立，这会是 AI 直接产出数学新知识的分水岭；但更现实的看点在于验证环节——一份自发布于 GitHub、未经同行评议的证明，如何被数学界逐行审读。同批研究里还有一条呼应：斯坦福指出多家 AI 公司正用服务条款限制第三方基准测试。一边是能力声称不断升级，一边是外部核验空间收窄，这构成了本期研究板块的底色。

## OpenAI 内部模型宣称解决 BSD 秩猜想

OpenAI 于 12 月 19 日在其 GitHub 仓库发布预印本，声称内部 AI 模型证明了有理数域 Q 上椭圆曲线的 BSD 秩猜想。这是该模型被曝解决多个未解数学问题后的最新一例，已在数学界与 AI 社区引发讨论。

关键点有三个。其一，BSD 猜想是数论中的核心问题，秩猜想部分涉及椭圆曲线有理点群的秩与 L-函数零点阶数的对应，属于极难逼近的对象。其二，发布渠道是 GitHub 仓库而非期刊或 arXiv 常规流程，意味着格式与论证的规范性尚待外部检查。其三，也是当下最值得追踪的部分：证明的验收。

为什么重要：AI 参与数学研究已从“辅助猜想”走向“提交证明”，瓶颈随之从生成转移到验证。数学界需要的不是又一个宣称，而是一套能处理机器产出的审读流程——分解引理、形式化验证（如 Lean）、公开可复现的推理链条。在这套流程建立之前，此类声明只能算待验证的候选。

> 原文：[OpenAI math preprints（GitHub）](https://github.com/openai/math/tree/82134501e62799757b9ca899d24403885c3dd1bf/preprints/The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026)

## 斯坦福：服务条款正被用来阻断独立 AI 评测

斯坦福一项研究指出，多家 AI 公司在其服务条款中加入限制条款，禁止第三方对模型进行基准测试，或对测试行为施加约束。

这会带来两个后果。对外，独立研究者难以复现厂商公布的能力与安全数据；对内，模型的“能力声明”与“安全声明”逐渐变成只能由厂商自己举证的单方面陈述。当评测成为一种需要授权的行为，第三方评测机构的独立性就失去了结构基础。

值得注意的不是某一条具体条款，而是这种做法的普遍化倾向：它把透明的技术争议转化成合同问题。此前关于评测数据污染、榜单刷分的讨论都假设测试可以自由进行，这个前提正在被侵蚀。对采购方来说，这意味着尽调中不能只看官方跑分，需要自建留出集或要求可验证的评测授权。

> 原文：[Tech companies are using terms of service to block independent AI tests](https://the-decoder.com/tech-companies-are-using-terms-of-service-to-block-independent-ai-tests/)

## 简单 AI agent 在找逻辑漏洞上胜过复杂分析工具

Anthropic 相关研究显示，在检测软件逻辑漏洞的任务上，轻量级 AI agent 的表现优于传统的复杂静态分析工具，且部署门槛更低。

差异的来源大致在范式：传统静态分析依赖人工编写规则与抽象解释，覆盖面取决于规则的完备性，误报率与维护成本都不低；agent 则可以围绕代码语义自行发起查询、假设与验证，按需组织检查路径。“简单”在这里指的是系统结构而非能力，不追求庞大的工具链。

对工程团队的直接启示是，代码审计工具的选型逻辑可能要改：过去堆规则、堆工具，现在可以考虑用一个强模型加一组清晰的工具调用作为基线，再决定是否需要重型方案。当然，漏洞检测的评测口径差异很大，真实项目中的误报代价也需要单独评估。

> 原文：[Even simple AI agents outperform complex analysis tools at detecting software logic bugs](https://the-decoder.com/even-simple-ai-agents-outperform-complex-analysis-tools-at-detecting-software-logic-bugs/)

## 研究：多 agent 团队未必胜过单 agent

一项新研究认为，在许多场景下，单个强 agent 配合清晰的工具调用，比复杂的多 agent 协作系统更稳定、成本更低。

多 agent 的隐性开销主要在三处：agent 之间的通信与上下文传递带来额外 token 消耗；职责拆分引入协调失败与重复劳动；调试时错误归因更难，因为你面对的是一个分布式系统而非一条链路。当任务本身可以被一个模型在单次或少数几次上下文中完成时，这些开销换不到相应的收益。

这不否定多 agent 的价值——当任务需要并行探索、长时程状态管理或明确的角色隔离（如生成与审查分离）时，团队结构仍有意义。更实用的判断是：先建立单 agent 基线，只有在基线的失败模式明确指向“需要分工”时，再引入多 agent，而不是一开始就按组织架构去设计系统。

> 原文：[Maybe your AI setup doesn't need a whole team of agents after all](https://the-decoder.com/maybe-your-ai-setup-doesnt-need-a-whole-team-of-agents-after-all/)

## Google Model Specializer：在 SFT 与提示优化之间自动选路

Google Research 推出实验性 agent 系统 Model Specializer，针对给定任务自动决定采用监督微调（SFT）还是提示优化，并对每项指标做审计记录；在 76% 的模拟运行中，留出集表现得到提升。

其价值在于把“该微调还是该改 prompt”这个经验问题流程化。实际项目中，两者常被顺序试错，缺少对照记录，最终难以判断收益来自哪里。该系统对每项指标进行审计，等于强制保留决策轨迹，便于回溯与复现。

需要克制看待的是“76%”这个数字：它来自模拟运行（simulated runs），并非线上生产环境的实测结果；同时，基线的选取、任务的分布都会显著影响这一比例。即便如此，作为方法论它指出了一个方向——模型适配应当是可审计的实验，而非一次性调参。

> 原文：[Google Research's Model Specializer: an agentic approach to LLM fine-tuning](https://www.marktechpost.com/2026/12/19/oogle-research-model-specializer-agentic-llm-fine-tuning/)

## 紫东太初谈 AI4S：科学大模型如何重排科研流程

在 MEET2027 大会上，紫东太初介绍了科学大模型在 AI4S（AI for Science）方向的实践，主张用多模态科学大模型重塑科研流程，拓展人类感知极限并支撑多模态科学发现。

其论述重心不在单个模型指标，而在流程：传统科研依赖仪器与人类的感知链路，多模态大模型可以处理跨模态的科学数据，把原本难以直接观测的关系摆上台面，再由研究者判断。这是一种把模型定位为“科研基础设施”而非“工具”的思路。

AI4S 目前最大的争议仍是可验证性——模型给出的科学发现能否被实验复现、被同行接受。因此这类实践的关键观察点不是演示效果，而是是否有配套的实验闭环与成果记录。国内机构在这一方向上投入密集，值得持续跟踪其实际产出，而非仅看发布会的表述。

> 原文：[紫东太初多模态大模型 AI4S 新实践](https://www.qbitai.com/2026/12/518027.html)

## 拆解 MoE：1.1 万亿参数模型每 token 只激活 55B

Marktechpost 发布长文解析混合专家架构（MoE, Mixture of Experts），以 Amazon Ergo 为例，说明 1.1 万亿参数模型在每个 token 上仅使用约 55B 参数。

文章覆盖了 MoE 的三个核心机制：路由（routing）决定 token 被分配给哪些专家；共享专家（shared experts）承担跨任务的通用知识；负载均衡（load balancing）避免少数专家过载、其余闲置。重点澄清了一个常见误解——激活参数与显存占用是两件事：激活参数量决定单次前向的计算开销，而全部专家权重仍需驻留在显存中（或通过卸载策略换取容量）。

对做推理部署的团队，这意味着 MoE 的成本模型与稠密模型不同：单 token 算力便宜，但显存与跨卡通信压力更大，专家并行（expert parallelism）的工程设计往往决定实际吞吐。看到“1.1 万亿参数”时，应同时问一句：总参数多少、激活多少、显存怎么放。

> 原文：[Mixture of Experts explained](https://www.marktechpost.com/2026/12/19/mixture-of-experts-explained/)

七条研究串起来看，线索很清楚：AI 的产出越来越难被外部验收——从数学证明，到基准评测，再到漏洞报告。如果评测权被条款关在门外，一个无法被验证的 SOTA 声明，还值多少钱？