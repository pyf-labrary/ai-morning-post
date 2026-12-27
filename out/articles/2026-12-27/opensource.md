# 给 Agent 造沙箱、装技能、配遥控器

今天开源板块最值得看的一条是 Pydantic 的 monty——一个用 Rust 写的 Python 沙箱，专门用来执行 AI 生成的代码。它的分量不在工具本身，而在于它把一件被默认为"容器能解决"的事单独拿出来做了。同一天里加入的还有阿里的代码审查工具、Google 的 Agent Skills、腾讯云的多用户 Agent 助手：这些都不是新能力，而是让能力跑得起来的管道。开源侧正在补的，恰恰是 agent 从演示走向生产之间最不性感的那几层。

## Pydantic 用 Rust 写了个 Python 沙箱

Pydantic 开源了 monty，一个用 Rust 编写的 Python 沙箱，明确定位为安全地运行 AI 生成的代码。Pydantic 本是 Python 数据校验库的长期维护者，这次把战场搬到了代码执行层。关键点有二：一是用 Rust 而非 CPython 实现，二是产品定位直接写明服务"AI 生成代码"——要面对的是不可信、可能恶意、由模型随机产生的代码，而不是开发者自己写的脚本。为什么重要：agentic 编程的瓶颈正从"能不能生成"转向"敢不敢执行"。容器隔离彻底但启动慢、依赖重；进程内执行快但一旦逃逸代价极大。有人愿意在中间层造 Rust 沙箱，说明这个需求已经真实到能养活一个独立项目。沙箱的成色最终取决于逃逸测试，值得等社区给出攻防结果。

> 原文：[pydantic/monty](https://github.com/pydantic/monty)

## 阿里开源 open-code-review：流水线加 Agent

阿里开源代码审查工具 open-code-review，官方描述为经过大规模实战验证。架构是混合式：确定性流水线负责可规则判定的部分，涵盖 NPE、线程安全、SQL 注入、XSS 等多语言规则集；LLM Agent 负责需要语义理解的判断；输出支持行级精确评论。这个分工本身不难想到，难的是工程化——纯 LLM 审查的噪声率和不可复现性是老问题，纯静态分析又抓不到上下文相关的缺陷。行级评论的价值在于可执行、可关闭，而不是丢一份没人读完的长报告。为什么重要：代码审查是少数已经跑出正向投入产出比的 agent 落地场景，但开源侧此前一直缺少"大厂实战背书 + 多语言规则集"的组合。阿里把它放出来，等于把规则集这道护城河主动让掉一部分。

> 原文：[alibaba/open-code-review](https://github.com/alibaba/open-code-review)

## Google 开源 Agent Skills 合集

Google 在 GitHub 发布面向自家产品的 Agent Skills 仓库，统一收录各产品与技术的技能定义。消息本身很简单：一个仓库、一批技能定义。但方向值得注意——Skills 作为把提示词、工具调用和操作约束打包成可复用单元的形式，正在从个别厂商的私有格式变成各家都要占位的公共约定。Google 把自家产品的技能集中开源，一方面降低开发者让 agent 操作 Google 服务的门槛，另一方面也是在"一个技能的描述应该长什么样"这件事上先出牌。为什么重要：如果 Skills 真形成跨模型、跨平台的复用格式，它就是 agent 时代的设备驱动层——谁定义格式，谁决定生态的接口。当然，一个仓库不等于一个标准，收录多少技能、覆盖到什么深度，比发布本身更值得看。

> 原文：[google/skills](https://github.com/google/skills)

## FlashCUA：对标 OpenAI Skydive 的开源替代

FlashCUA 是一个开源项目，定位为 OpenAI 计算机使用（computer use）产品 Skydive 的快速替代方案，据 the-decoder 报道已在 GitHub 引发关注。目前已知的更多是定位而非细节：速度快、开源、对标。为什么值得放进今天的榜单：computer use 是 agent 从"会写"走向"会操作"的关键一层，而开源侧可用方案一直不充裕，速度更是普遍痛点——截屏、定位、点击这套循环里，每一步延迟都会被放大成体验差距。一个开源替代在此时获得关注，说明需求确实存在。但横向对比数据和稳定性验证还没出来，含金量得等社区实测再判断。

> 原文：[FlashCUA is a fast open-source alternative to OpenAI's Skydive for computer use](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/)

## 72.9M 参数的推理模型 Superintelligence 1

GitHub 项目 Superintelligence 1 放出一个 72.9M 参数的前沿推理语言模型，主打极小体量下的推理能力。参数规模是这条的全部看点：七千多万参数量级在今天的主流叙事里连"小模型"都算不上，而推理通常是吃参数量、吃思维链长度的能力。为什么重要：推理能不能被压进这么小的模型，决定了它能否跑在手机、浏览器或边缘设备上，也决定了本地 agent 的成本结构。但要说清楚，SOTA 是项目自己的表述，72.9M 是否真在推理基准上站得住需要第三方复现——在能力宣称这件事上，社区已经吃过太多次亏。

> 原文：[CyberTofue/Superintelligence-1](https://github.com/CyberTofue/Superintelligence-1)

## 腾讯云开源 Octop：多用户多 Agent 自托管助手

腾讯云开源自托管 AI 助手 Octop，明确支持多用户与多 Agent 协作。信息量集中在三个限定词上：多用户意味着要有权限、隔离与配额；多 Agent 意味着要有编排与状态传递；自托管意味着数据留在自己手里。三点叠加，说的不是"个人玩具"，而是企业内落地 agent 时真正会卡住的那部分——谁可以用、用哪个 agent、数据放在哪。为什么重要：开源 agent 框架很多，把多租户做进去的少，多数项目默认只有一个开发者。云厂商在这块出手，通常也带着"让企业先用起来，再谈云上迁移"的算盘。目前可核实的信息只有仓库本身，文档与案例的完备程度、维护活跃度需要采用前自行确认。

> 原文：[TencentCloud/Octop](https://github.com/TencentCloud/Octop)

## openui：生成式 UI 的开放标准

Thesys 开源 openui，目标是推动生成式用户界面（Generative UI）的开放标准。生成式 UI 指让模型直接输出界面结构、而不是由开发者写死页面，这两年在展示型场景里越来越常见，但一直缺统一的描述方式——各家一套组件 schema，模型换个平台就得重学一遍。openui 的野心在"标准"这个词上：开源实现是入口，占位的是格式话语权。为什么重要：如果 agent 要真正生成和操作应用界面，UI 描述格式会成为继 API、工具调用协议之后的又一层接口。而标准这件事的规律是，先跑出生态的未必是技术最好的那个，而是最容易被抄、最容易被集成的那个。该项目目前仍处早期，适合放进观察列表，而不是生产环境。

> 原文：[thesysdev/openui](https://github.com/thesysdev/openui)

## t3code：从手机遥控 Claude Code

pingdotgg 开源 t3code，可以从任意电脑或手机远程操控 Claude Code、Codex 等编程 Agent。它解决的是一个很具体的摩擦：编程 agent 的会话通常绑死在某一台机器的终端里，一旦离开工位，任务要么停在半路，要么只能盲等。t3code 把控制面抽出来，让长时运行的 agent 与随时随地的介入解耦。为什么重要：编程 agent 的使用方式正在从"坐在旁边看它写"变成"派个任务、稍后回来看结果、必要时插一句"，这个转变要求有远程接入与状态查看的一层。对大团队未必关键，但对独立开发者和多机工作流是真实刚需。安全性会是它长期的考题：远程控制等于多开了一条通往 agent 权限的路径，鉴权与传输加密做得如何需要自行评估。

> 原文：[pingdotgg/t3code](https://github.com/pingdotgg/t3code)

## 结语

今天这 8 条里没有一条是新的模型能力，全是让能力跑得起来的管道：沙箱、规则集、技能格式、遥控器。真正的问题或许不是哪个项目能活下来，而是当这些层都齐了，agent 的可靠性还会被什么卡住？