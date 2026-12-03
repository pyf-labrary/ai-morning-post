# Google 把 Agent 底座捐给了 CNCF

今天最值得看的一条，是 Google 把 Agent Substrate 和 gVisor 一起捐给 CNCF——前者是跑大规模 Agent 的运行层，后者是强隔离的沙箱运行时，打包送进基金会，意味着「多租户 Agent 怎么安全地跑」这个问题开始有公共答案。剩下七条则构成另一条线索：CLI 包装、开发方法论、网页抓取、文档转换，全是让 Agent 真正能干活的中间层。模型能力还在涨，但这一周的开源进展说明，瓶颈正在从「模型会不会」转向「周边配不配」。

## Google 把 Agent 运行时交给了基金会

Google 宣布将面向大规模 AI Agent 的 Agent Substrate 与 gVisor 捐赠给 CNCF。前者解决的是大量 Agent 的调度与运行，后者是用户态内核实现的容器沙箱，隔离强度高于普通容器。

关键点在于两者被打包捐赠：Agent 要执行代码、访问网络、持有凭据，安全边界是它能不能进入生产环境的前提，而单家厂商的隔离方案很难被同行默认采纳。交给基金会，才有机会变成各家共用的底座。

判断：Agent 正在走容器当年走过的路——先各自造轮子，再把运行时标准化。如果 Agent 最终要像 Pod 一样被大规模编排，隔离层迟早是公共设施，今天这一步只是把这个进程提前了。

> 原文：[InfoQ](https://www.infoq.cn/article/7KBTOH5BoUymFbTDxA0a?utm_source=rss&utm_medium=article)

## CLI-Anything：让软件对 Agent 可调用

港大开源 CLI-Anything，通过 CLI-Hub 把现有软件包装成 Agent 可直接调用的命令行接口。

思路很直接：GUI 是为人眼和鼠标设计的，Agent 用不了；与其让模型学会点按钮、识别截图，不如退回到命令行这个本来就面向程序的接口。不改软件本体，只改入口。

为什么重要：过去一年「软件 Agent 化」大多靠浏览器自动化和视觉定位，脆弱且昂贵。CLI 包装是一条成本低得多的路径，代价是覆盖面受限于软件是否提供命令接口。这是一种典型的工程折中，也大概率是短期内最实用的一种。

> 原文：[GitHub](https://github.com/HKUDS/CLI-Anything)

## superpowers：把软件工程方法论写进 Agent

obra/superpowers 提供一套可组合的技能与开发流程，让 Claude Code 等编码 Agent 按软件工程方法论工作。

关键点是它加的不是模型能力，而是流程约束：需求拆解、写测试、评审、提交，这些步骤被写成 Agent 可执行的 skill，而不是留在提示词里靠模型自觉。编码 Agent 的失败往往不在于写不出代码，而在于不知道按什么顺序做、什么时候该停下来验证。

为什么重要：方法论一旦被工程化，就变得可复用、可比较、可迭代。这对团队的意义大于对个人的意义——它把「某个人很会用 Agent」变成「一个团队能稳定用 Agent」。

> 原文：[GitHub](https://github.com/obra/superpowers)

## Firecrawl：Agent 的网页入口层

Firecrawl 开源，把网页抓取、内容清洗和知识库连接整合为 Agent 基础设施，目标是让 Agent 更可靠地访问网络信息。

Agent 上网的两个老问题一直没解决干净：抓到的是带导航栏和广告的脏 HTML，以及页面结构一变解析就崩。把抓取到入库做成一整层，等于把 RAG 上游的胶水代码收进一个项目。

为什么重要：这类基础设施的价值不体现在 demo 里，而体现在「少写多少解析脚本」。它也提示了一件事——Agent 时代的信息获取，比拼的不是爬虫速度，而是清洗后的数据质量。

> 原文：[GitHub](https://github.com/firecrawl/firecrawl)

## 100 行的 mini-swe-agent 跑出 74%

SWE-agent 团队开源 mini-swe-agent，约 100 行代码即可解决 GitHub issue，在 SWE-bench verified 上超过 74%。

值得注意的不是数字本身，而是它达成的方式：没有复杂的 scaffold，agent loop 被压到极简，把工作尽量交给模型。这对做 agent 框架的人是个提醒——额外的抽象层需要证明自己带来了增益，而不是只带来了可读性。

为什么重要：一个轻量强基线会让 SWE-bench 这类评测更容易被复现和质疑，也降低了后来者的入场成本。当「跑分」变得便宜，讨论才会从「谁分高」转向「为什么高」。

> 原文：[GitHub](https://github.com/SWE-agent/mini-swe-agent)

## 英伟达开源 Kumo Engine，把关系表变成图

英伟达以 Apache 2.0 协议开源 Kumo Engine，把关系表转换成磁盘图结构，并从 NVMe 直接采样，支持在十亿行规模的企业数据上训练 GNN。

企业数据绝大多数躺在关系数据库里，而图神经网络一直卡在第一步：怎么把表结构变成图。这一步长期靠人写 ETL 和特征工程，既不可复用也不可扩展。Kumo 把转换和采样做成引擎，等于把预处理标准化。

为什么重要：这是英伟达在 GPU 之外补数据侧的拼图——算力卖出去之后，得让人有数据可算。对做推荐、风控、反欺诈的团队，值得看一眼它能否替代自建的图构建管道。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/03/nvidia-kumo-engine-open-source-relational-graph-learning/)

## MarkItDown：文档转 Markdown 的默认选项

微软开源的 MarkItDown 可将各类文件和 Office 文档转换为 Markdown，已成为 Agent 与 RAG 处理文档时的常用工具。

它做的事情很朴素：把 PDF、Word、Excel、PPT 变成模型友好的中间格式。但这一步的完成度直接决定了 RAG 的上限——表格错位、标题层级丢失，后面的检索和生成再精巧也救不回来。

为什么重要：这类「脏活工具」的生命力通常比框架更长。框架会随范式更替被换掉，而把文档读干净这件事，只要有 RAG 就一直需要。

> 原文：[GitHub](https://github.com/microsoft/markitdown)

## Datasette Charts：给数据探索补上图表

Simon Willison 发布 Datasette Charts 插件，可为 Datasette 中的数据快速生成图表，是 Datasette Advent 的第二天项目。

数据探索的关键一跃，是从「看到一张表」到「看出它的形状」。SQL 查询能给出数字，但异常值、长尾、周期性往往要画出来才看得见。以插件形式交付，保持了 Datasette 一贯的轻量路线，不把图表塞进核心。

为什么重要：在 Agent 自动生成 SQL 越来越普遍的当下，可读的可视化是人工复核的最后一环。工具链越自动，中间结果越需要被人一眼看懂。

> 原文：[Simon Willison](https://simonwillison.net/2026/Dec/2/datasette-charts/)

今天这八条里没有一个是新模型，全是让 Agent 真能干活的那一层。问题留给你：当运行时、接口、方法论都被标准化之后，Agent 产品的差异化还剩下什么？