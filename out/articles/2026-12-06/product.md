# 编码 Agent 的下一站：编排与调度

今天应用产品板块里最值得看的一条，是 Claude Code 把工具调用写成 JavaScript。乍看是个不起眼的实验特性，方向却很清楚：coding agent 的竞争正在从「模型会不会写代码」转向「agent 能不能被编排、被调度、被复用」。Mistral 的 Vibe 挑了超大代码库这个硬场景，Vercel 把人（人类开发者）和 agent 排进同一块看板，三条新闻指向同一件事。另外两条也值得留意：百度要做模型交易平台，Artificial Analysis 把排行榜整体重构成了 v5，连「选型」这件事都在被重新做一遍。

## Mistral 推出编码 Agent Vibe，主打超大代码库

Mistral 上线编码 Agent 产品 Vibe，官方定位是为「巨型代码库」场景做优化，产品页发布后在 Hacker News 上引发讨论。

关键点在切口的选择。编码 agent 的差异化正在从「补全质量」移到「上下文规模与检索」：当仓库大到一定程度，难点不是模型能不能写出一段函数，而是它能否在庞大的代码库里找对位置、读懂调用链、不破坏既有约定。这恰恰是通用聊天式 coding assistant 最容易失效的地方。

为什么重要：这是真实工程的门槛，也是模型厂商绕开与头部正面比拼、去做具体落地问题的一条路径。不过目前公开信息基本只有产品页，实际在大仓库里的表现，还得看 Hacker News 上那批真实用户怎么评价。

> 原文：[Mistral](https://mistral.ai/products/vibe/)

## Claude Code 试验代码模式：用 JavaScript 编排工具

Claude Code 新增实验性代码模式，允许用 JavaScript 编写脚本编排工具调用，把原本需要多轮对话完成的多步操作，变成一段可复用的程序。

关键点是「降级」与「升级」同时发生：自然语言驱动的 agent loop 不可版本化、不可测试、不可 review，一旦写成脚本，它就能进 repo、进 code review、进 CI。提示词变成实现细节，程序本身成为交付物。

为什么重要：这是 agent 工程化绕不开的一步。过去一年大量 agent 项目卡在「demo 很惊艳、生产没法维护」，核心原因就是控制流藏在对话里。把编排外化成代码，等于承认 agent 也需要软件工程的那套约束。实验性标签说明它还早，但方向比功能本身更值得记一笔。

> 原文：[InfoQ](https://www.infoq.cn/article/HUdVL13figaTiIIyb0Nh?utm_source=rss&utm_medium=article)

## Datasette Agent：用自然语言分析 SQLite 数据

Simon Willison 发布 Datasette Agent，为 SQLite 数据库加上 AI 助手，同时把依赖 datasette-llm 更新到 0.2a0。

关键点在于这是生态内的一环，不是独立玩具。datasette-llm 的同步发版说明它在补齐插件层的地基，而不是临时拼一个 demo。Willison 一贯的路线也很清楚：小、具体、本地优先，数据留在自己的机器上。

为什么重要：SQLite 是大量应用和个人数据的事实存储层，给它加自然语言入口，「取数」的门槛会继续下降——不会写 SQL 的人也能问出问题。但真正决定它能不能用在真数据上的，不是生成 SQL 的能力，而是权限边界：是否只读、能否限制可触达的表、出错时如何回滚。这类约束做扎实了，才谈得上生产可用。

> 原文：[Simon Willison](https://simonwillison.net/2026/Dec/5/datasette-agent/)

## 百度要做 AI 模型交易平台，对标 OpenRouter

百度推出 AI 模型交易与调用平台，直接对标 OpenRouter，除了价格竞争，还为模型供应商建立信用评价体系。

关键点在那个评价体系。模型调用层已经相当同质化，纯拼单价很难有人赢；OpenRouter 占住的位置是「路由 + 结算」，百度加的变量是「信任」——在企业和开发者采购场景里，知道某个供应商稳定不稳定、限流凶不凶，可能比便宜几分钱更管用。

为什么重要：如果模型调用真的要变成一门基础设施生意，计费、SLA、评级这些「不性感」的部分才是护城河。但也要提一个必须回答的问题：评价体系由一家既做平台、又自己提供模型的公司来定，中立性怎么保证。这决定了它是真做市场，还是做自家模型的入口。

> 原文：[InfoQ](https://www.infoq.cn/article/W0QrZuHl44D7W774UWLw?utm_source=rss&utm_medium=article)

## Artificial Analysis v5 重做 AI 排行榜

Latent Space 与 Artificial Analysis 团队对话，复盘这个被工程师当作选型风向标的排行榜，如何被整体重构成了 v5。

关键点是「整体重构」这件事本身。榜单要重做，通常意味着旧有的维度已经跟不上模型形态：长上下文、agentic 能力、工具调用，这些很难被单一分数表达，而工程团队却天天在用它们做决策。

为什么重要：排行榜是选型的公共基础设施，它的口径会反向影响厂商优化什么。对实际做选型的人，更实用的做法是别只盯总分，先看评测口径覆不覆盖你的真实场景——一个在通用榜单上领先的模型，未必在你的长上下文或工具链任务上领先。这次对话值得当方法论读，而不是当排名读。

> 原文：[Latent Space](https://latent.space/p/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/)

## Vercel 试验人机协同看板：人类与编码 Agent 一起排任务

Vercel 推出实验性看板，把人类与代码智能体的任务调度放进同一视图，支持协同分配与追踪。

关键点是把 agent 当成需要「派活」和「追踪」的实体，而不是一个输入框。你不能给 agent 发 Slack，但可以给它建任务卡、看状态、验收产出——这套界面语言本来就是为人类协作者设计的，现在被复用到 agent 身上。

为什么重要：当 agent 真的进入团队流程，瓶颈会从模型能力转移到项目管理与责任归属。任务卡上挂着一个 agent 产出的 PR，谁来 review、出错谁背、回滚怎么做，这些流程问题不解决，agent 就只能停在个人玩具阶段。这块看板是产品层面的探路，也是在试探团队愿意把多少权限交出去。

> 原文：[InfoQ](https://www.infoq.cn/article/XmvfSmNkTp214EKmZA4g?utm_source=rss&utm_medium=article)

---

今天这几条串起来看，agent 正在从「工具」变成「编制内成员」：能编排、能排班、能被评级。剩下的问题是，你的团队准备好给它开一个账号了吗？