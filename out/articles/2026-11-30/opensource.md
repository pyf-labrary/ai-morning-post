# Agent 不缺框架，缺方法论

今天开源板块最值得看的一条，是 SWE-agent 团队放出的 mini-swe-agent：约 100 行代码，SWE-bench verified 得分超过 74%。这个数字的意义不在"小"，而在它把问题指了出来——决定 agent 表现的是任务拆解、上下文管理和验证回路这套 harness，而不是框架的代码体量。同一批项目里，superpowers 在做可组合的 skills 方法论，CLI-Anything 在重做软件与 agent 的接口层，Cursor 在推插件规范，方向惊人地一致：大家在给 agent 补"流程"和"接口"，而不是再造一个 runtime。下面 8 条，按这个线索读会更清楚。

## superpowers：把方法论打包成可组合的 skills

obra/superpowers 是一个 agent skills 框架，同时附带一套软件开发方法论：让编码 agent 按固定流程完成任务拆解、执行与验证，而不是拿到需求就直接生成代码。

关键点在"可组合"。skills 作为独立单元被组合调用，意味着方法论本身变成了可分发、可替换的资产——流程不再是写在某个 prompt 里的隐性经验，而是能被版本管理和复用的模块。

这解决了 agent 工程里一个长期被忽视的问题：能力提升往往来自流程约束而非模型升级。如果 skills 生态成立，团队之间的差异会从"用哪个模型"转向"用哪套流程"。

> 原文：[obra/superpowers](https://github.com/obra/superpowers)

## CLI-Anything：让命令行工具成为 agent 原生接口

港大数据智能实验室开源 CLI-Anything，把命令行工具包装成 agent 原生接口，目标表述得很直接：让所有软件都能被 agent 直接操作。

CLI 是当下最廉价、覆盖面最广的"通用 API"，但它对 agent 并不友好——参数语义要靠文档猜、输出是非结构化文本、错误码缺乏统一约定。这类封装层要处理的，正是可发现性、参数 schema 和错误可读性这几件事。

值得关注的是它的野心边界：不改造软件本身，只在外部加一层适配。这条路成本低、可批量推进，但也意味着能力上限受制于原工具的接口设计。

> 原文：[CLI-Anything](https://github.com/HKUDS/CLI-Anything)

## 2 小时从零训出 64M 大模型

minimind 提供完整代码与教程，可以在约 2 小时内从零训练一个 64M 参数的小型语言模型。

它的价值不在模型本身——64M 放在今天算不上"大模型"——而在于把训练全流程压缩成了一次可动手的实验：数据准备、tokenizer、预训练、评估，每一环都有对应代码。

对技术从业者，这是理解 scaling 与数据配比最便宜的方式；对团队，它是一个可复现的基线，用来验证自己的训练管线是否跑通。教学项目的意义往往被低估：能跑通的代码比能读懂的论文更能建立直觉。

> 原文：[jingyaogong/minimind](https://github.com/jingyaogong/minimind)

## 100 行代码的 agent，SWE-bench 超 74%

SWE-agent 团队开源 mini-swe-agent，约 100 行代码即可自动解决 GitHub issue，在 SWE-bench verified 上得分超过 74%。

真正的信息量在"约 100 行"。它说明在成熟的 harness 下，解决真实仓库级问题的核心逻辑可以极简——工具调用循环、上下文裁剪、失败后重试，这些机制不需要庞大框架来承载。

对做 agent 产品的团队，这是一个干净的对照基线：如果你的系统复杂度是它的百倍而效果没有显著提升，多出来的部分大概率在偿还抽象债。SWE-agent 团队自己下场做减法，这个信号本身值得读。

> 原文：[SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent)

## Firecrawl：agent 的知识基础设施

Firecrawl 提供统一 API，让 agent 搜索、抓取并接入 550+ 数据源，把自己定位为 agent 的知识基础设施。

抓网页这件事看起来简单，实际充满脏活：反爬、动态渲染、正文抽取、格式归一。统一 API 的意义是把这些不确定性强的工作收敛成一个稳定接口，让上层 agent 不用为每个数据源写适配。

agent 的瓶颈正在从推理能力转向取数质量。上下文里放什么，几乎决定了输出质量的上限——这类基础设施的竞争，最终会落在覆盖广度与抽取准确率的组合上。

> 原文：[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

## Cursor 开源插件规范与首批插件

Cursor 开源了插件规范及官方插件集，用于把主流开发工具、框架与 SaaS 接入编辑器内的编码 agent。

编辑器是 agent 最自然的分发渠道：开发者已经在那儿，上下文也在那儿。插件规范一旦被接受，第三方工具的接入成本会快速下降，而 Cursor 则成为这些能力的默认入口。

这是典型的生态卡位动作。开放规范换生态扩张，代价是把一部分控制权让给社区；但对正在被 IDE 与模型厂商两头挤压的编辑器公司，这可能是当下最有效的护城河。

> 原文：[cursor/plugins](https://github.com/cursor/plugins)

## PaperOrchestra：多 agent 自动写论文

Google Research 开源 PaperOrchestra，一个多 agent 框架，可自动完成 AI 研究论文的写作流程。

把研究工作拆成多个 agent 分工协作，是过去一年常见的架构思路，但落到"写论文"这个具体场景上，指向性更强：文献梳理、实验叙述、章节组织，都是可以流水线化的环节。

争议也随之而来。写作流程自动化会放大产出数量，而评审体系本身没有同步扩容；同时，贡献归属如何界定，现有的学术规范给不出答案。工具已经先跑到了规则前面。

> 原文：[google-research/paper-orchestra](https://github.com/google-research/paper-orchestra)

## Heretic：免训练移除模型审查

heretic 提供免训练的语言模型修改方法，可以移除模型的审查行为、抑制"slop"式输出，并降低谄媚倾向。

技术上的关键点是"免训练"：不需要重新微调或 RLHF，直接在权重或推理层面做修改。这把模型行为调整的门槛降到了个人开发者级别。

安全讨论随之而来——移除审查与抑制谄媚用的是同一类手段，边界由使用者决定。开源社区正在以极低成本把"模型行为的后处理"民主化，而治理框架基本没有跟上。

> 原文：[p-e-w/heretic](https://github.com/p-e-w/heretic)

---

今天这 8 条里，有 6 条在解决同一个问题：如何把 agent 的能力固化成可复用、可分发的流程与接口。留一个问题给你——你的 agent 现在缺的，是一次模型升级，还是一套说得清楚的方法论？