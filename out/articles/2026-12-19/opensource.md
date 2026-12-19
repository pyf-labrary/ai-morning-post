# 开源的主战场，移到了 Agent 中间层

## 导语

今天该板块分量最重的一条，是 Databricks 把企业 Agent 产品 Genie 的「上下文层」Unity Ontology 开源——被开源的是本该当作护城河的东西。与此同时，OpenAI、Anthropic、Google 三家在同一天各自挂出插件或 skills 仓库。这八条放在一起看，指向同一个判断：模型能力的差距在收窄，而本体、插件格式、skills、沙箱这些中间层，正在被开源定义成新的接口。

## Databricks 开源 Unity Ontology，上下文层独立成层

Databricks 将企业 Agent 产品 Genie 背后的「上下文层」Unity Ontology 开源，继续加码 Data + AI 的平台叙事。

关键点在于它开源了什么：企业 Agent 回答不准，问题多半不在模型，而在于它不知道「这个指标怎么定义、这张表和那张表怎么对应」。这类语义与本体信息过去散落在 BI 工具、数据字典和 DBA 的经验里。Databricks 把它提取为独立一层，并选择开源分发，延续的是数据平台常用的做法：先让标准形成，再谈商业化。

为什么重要：上下文层一旦变成事实接口，客户迁移成本极高，平台方在这些位置赚取算力与治理相关收入。对做 semantic layer（语义层）、指标平台的团队来说，竞争对象突然变成「免费 + 绑定数据平台」的组合。

> 原文：[Latent Space](https://latent.space/p/databricks-unity-ontology/)

## OpenAI 开源 Codex 插件示例，固定下来的是格式

`openai/plugins` 收录了一批 Codex 插件示例，每个插件遵循统一的 `.codex-plugin/plugin.json` 结构。

这份仓库本身信息量不大，真正值得注意的是格式：目录结构、清单文件名、能力声明方式，全由官方示例固定。这与 MCP、function calling 当年的路径一致：先给参考实现，再让生态照着它生长。

为什么重要：插件格式即分发入口。谁规定清单长什么样，谁就把第三方能力的适配成本先拿到手里。对开发者而言，这是成本很低的押注：照着这个结构写一个插件，等于在 Codex 里占一个入口位。

> 原文：[GitHub · openai/plugins](https://github.com/openai/plugins)

## Anthropic 开源知识工作者插件库，换了个切入口

`anthropics/knowledge-work-plugins` 是面向知识工作者的开箱即用插件集合，服务对象是 Claude Cowork。

它和 Codex 的差别在场景：这批插件对准的是非工程岗位的日常文档与办公流程，选的是「不会写提示词的人也得能用」这条线。开箱即用在这里不是形容词，而是产品定位——降低使用门槛比堆叠能力更重要。

为什么重要：同一天两家都发布插件仓库，说明竞争已从「谁的模型强」转向「谁的生态里可用的插件多」。模型差距在缩小，插件库的复利却在累积。对产品经理来说，这也是观察两家定位差异最省事的窗口。

> 原文：[GitHub · anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)

## obra/superpowers：把方法论写成 skills

`obra/superpowers` 提供一套可组合的 skills 与开发方法论，目标很直白：让编码 Agent 真正稳定干活。

它提供的是一套流程，而非某个提示词技巧，包括怎么拆任务、怎么验收、什么时候该停下来问人。这些本是资深工程师的工作习惯，现在被固化成可复用、可组合的模块。

为什么重要：编码 Agent 的上限常常受限于流程，模型本身并非主要瓶颈。把经验写成 skills，等于把「老带新」变成可分发资产。这也是 skills 这种形态真正有价值的地方：它比插件更个人化，也更难被官方仓库覆盖。

> 原文：[GitHub · obra/superpowers](https://github.com/obra/superpowers)

## CopilotKit 开源 OpenBot：每个 Bot 一台独立机器

OpenBot 是 CopilotKit 开源的 Agent 工作台，每个 Bot 拥有独立的沙箱计算机，支持在 Kubernetes 上自托管，并可接入 LangChain、ADK、Mastra 等 Agent 框架。

有两个设计选择很清楚：隔离与自托管。独立沙箱回答的是「Agent 跑起来之后能干什么、出错了算谁的」；自托管回答的是数据不出内网；框架无关则降低了绑定风险。

为什么重要：企业部署 Agent 的阻力，正从「能不能做」转向「敢不敢放」。运行时、权限边界、可审计性才是采购决策里的关键指标，模型本身反而退到次要位置。这类工作台是在为 Agent 补齐企业 IT 所需的运行基础设施。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/17/copilotkit-openbot-open-source-grok-bot-alternative/)

## 谷歌也开源了 Gemini Skills 仓库

`google-gemini/gemini-skills` 提供针对 Gemini API、SDK 以及模型、Agent 交互的 skills 集合。

内容偏向「怎么把 Gemini 用对」：API 调用方式、SDK 用法、Agent 交互范式。本质上是官方在替开发者补最佳实践，把分散在文档与示例里的经验整理成可调用条目。

为什么重要：三家都已发布之后，skills 与插件仓库基本成了大模型公司的标配动作。短期看，它是升级版文档；长期看，它关乎谁能把开发者的使用习惯培养成自己的默认选项。目前三家仓库都还很薄，真正的差异会出现在谁先把社区贡献机制运转起来。

> 原文：[GitHub · google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

## vLLM 的昇腾后端插件上了热榜

`vllm-project/vllm-ascend` 为 vLLM 提供华为昇腾硬件后端，由社区维护。

它采用的方式是把后端做成插件并接入 vLLM 生态，而没有 fork 一套独立的推理引擎。这条路避开了「另起一套技术栈」带来的迁移阻力，代价是性能优化要跟着上游节奏走，硬件特性的表达空间也受限于插件的抽象层。

为什么重要：国产算力进入主流推理栈，最现实的路径就是插件化后端——vLLM 的硬件抽象层本身已经是一种事实标准。值得注意的是，它还由社区维护，这既说明需求真实，也说明厂商尚未把这条路当作主要方向投入。

> 原文：[GitHub · vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)

## mattpocock/skills：把 .agents 目录当 dotfiles 公开

知名开发者 Matt Pocock 公开了自己 `.agents` 目录中的 Agent skills，主打「给真正工程师用的技能」。

这是个人向分享，并非大型仓库，价值恰恰在这里：它展示了一个工程师日常如何把重复劳动整理成 skill。和小节前的官方仓库对照看，官方给的是格式，个人给的是实际内容。

为什么重要：skills 的真正扩散路径可能不在官方仓库，而在这种「公开自己的目录」的行为——当年 dotfiles 就是这么传开的。如果 skills 变成开发者可以互相抄来抄去的资产，它的迭代速度会远快于官方维护的插件库。

> 原文：[GitHub · mattpocock/skills](https://github.com/mattpocock/skills)

## 结语

今天这八条其实讲的是同一件事：模型之外的那一层——本体、插件清单、skills、沙箱——正被开源写成接口。如果中间层都开源了，模型公司的护城河还剩多宽？