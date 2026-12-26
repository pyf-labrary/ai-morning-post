# 技能包与沙箱，Agent 生态开始统一形态

今天开源板块最值得看的一件事，是 Google 上线 google/skills 与 Gemini DemoLab、Anthropic 也公开了自家 Agent Skills 实现——技能包开始从各家私有约定变成公共接口。同一批更新里，微软研究院用一组受控数据回答了一个老问题：在相同 96 agent-hours 预算下，16 个 Agent 协作比单 Agent 更强，也更便宜。把这些放在一起看，这一轮开源社区补充的是 Agent 落地真正缺少的接口层、执行沙箱与成本控制，并非单纯的模型能力。

## FlashCUA：开源 Computer Use 开始开始比拼速度

FlashCUA 以开源 Computer Use（让模型直接操作图形界面）方案登场，主打速度，定位是 OpenAI Skydive 的替代品。

**关键点**：Computer Use 此前基本是闭源产品的战场，开源方案多数在延迟与稳定性上做出妥协。FlashCUA 把「快」放在第一卖点，说明这条赛道的比较维度正从「能不能做到」转向「够不够快」。原文披露信息有限，具体的延迟与成功率数据还有待 benchmark 验证。

**为什么重要**：速度一旦接近可用阈值，computer-use 就会像当年的浏览器自动化一样，从演示演变为基础组件，届时护城河会落在模型之外的工作流设计上。

> 原文：[the-decoder](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/)

## 技能包成为标准接口：Google 与 Anthropic 同期开源

Google 上线 google/skills 与 Gemini DemoLab，Anthropic 也公开了其 Agent Skills 实现，各家在相近时间把技能包这一层开放出来。

**关键点**：技能包（Agent Skills）把提示词、工具调用流程与资源打包成可复用的单元，Agent 按需加载对应的 skill。厂商各自开源实现，相当于主动把这一层交给社区共建，而非牢牢掌握在自己私有的约定里。

**为什么重要**：谁定义了技能的格式与分发方式，谁就掌握了 Agent 生态的入口。更直接的变化是，技能第一次成为可复用的资产——同一个技能包可以跨项目、跨厂商迁移，而不需要每个团队重写一遍 prompt。

> 原文：[google/skills](https://github.com/google/skills)

## 微软 Agensh 1.5：16 个 Agent 胜过 1 个

微软研究院开源无主控多 Agent harness（执行框架）Agensh 1.5，其架构中没有中心调度节点。

**关键点**：在相同的 96 agent-hours 预算下，16 个 Claude Agent 在 5 项 ProgramBench 难题上达到 75.7%，超过单 Agent 方案，成本也更低。这是一组受控预算下的对比，并非直接比较各家最好的成绩。

**为什么重要**：多 Agent 长期被诟病「贵且难调试」，这组结果说明并行探索带来的收益能够覆盖额外的开销。评测集只有 5 道题，样本偏小，不宜过度外推；但「预算相同、多 Agent 更优」这个命题值得团队在内部复现一次。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/)

## 英伟达 nano-code2video：把代码变成可编辑的 3D 场景

英伟达开源 Agent nano-code2video，可以把代码转成可编辑的 3D 场景与视频，面向交互式世界生成。

**关键点**：产出的重点是「可编辑」的 3D 场景，而不是一段渲染好的成品视频。这一选择意味着系统保留了可以修改的中间表示，下游的工作流能够接着它继续调整。

**为什么重要**：交互式内容与世界模型目前多为闭源演示，带编辑能力的开源工具可以让游戏、仿真、教育内容团队先自行搭建起来。相比又多一个生成 demo，更值得关注的是其产物能否直接进入现有生产管线。

> 原文：[the-decoder](https://the-decoder.com/nvidias-open-source-nano-code2video-agent-turns-code-into-editable-3d-scenes/)

## 沙箱两项更新：Pydantic Monty 与 Anthropic srt

Pydantic 开源用 Rust 编写的安全 Python 沙箱 Monty，Anthropic 则放出轻量 OS 级沙箱 sandbox-runtime（srt）。

**关键点**：两者都针对「AI 生成的代码需要被执行」这一具体场景，但路线不同：Monty 走语言运行时路线，用 Rust 实现隔离；srt 走操作系统级隔离，追求轻量。

**为什么重要**：Agent 写代码的速度已经超过人类逐行审核的速度，执行环节的隔离是唯一能规模化兜底的一层。多个实现同期出现，说明工程共识正在形成：默认不信任模型输出，先隔离再执行，而不是靠代码评审来把关。

> 原文：[pydantic/monty](https://github.com/pydantic/monty)

## 英伟达 NOCA：桌面上的 computer-use Agent

NVIDIA Open Computer Agent（NOCA）开源，提供覆盖桌面、浏览器与终端工作流的 CLI computer-use 能力。

**关键点**：它运行在隔离的目标机上，以命令行驱动，而不是绑定某个图形界面客户端。隔离目标机也延续了沙箱的思路，把不可信操作限制在可控环境内。

**为什么重要**：英伟达当天的两个开源动作分别落在 computer-use（NOCA）与世界生成（nano-code2video），指向的是把模型能力接到真实工作流的最后一公里。对工具使用者来说，这类项目提供了可自行托管的执行环境选项，不必依赖闭源云端代理。

> 原文：[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)

## 阿里开源代码评审工具：确定性流水线 + LLM

阿里巴巴开源其经过大规模实战检验的代码评审工具，采用确定性流水线与 LLM Agent 结合的混合架构。

**关键点**：工具内置 NPE、线程安全、XSS、SQL 注入等多语言规则集，先由确定性规则检查可判定的问题，再由 LLM 补充语义层面的判断。

**为什么重要**：纯 LLM 代码评审的核心问题是噪声高、结论不可重复，很难在 CI 里作为必须通过的检查项。把能够判定的缺陷交给确定性检查、把判断力留给模型，是一条更容易实际实施的工程路径；而且这套规则集来自大规模实战，比模型本身更稀缺。

> 原文：[alibaba/open-code-review](https://github.com/alibaba/open-code-review)

## LiteLLM 用 Rust 重写核心

LiteLLM 以 Rust 重写核心并保留 Python SDK，宣称成为最快、最轻的 AI 网关。

**关键点**：统一调用 100 多个 LLM API，同时提供成本追踪、护栏（guardrails）与负载均衡。核心换成 Rust，意味着原先 Python 侧的性能与并发瓶颈被整体迁移到系统语言层面。

**为什么重要**：网关是 Agent 应用里最容易被忽视、却最直接影响成本与稳定性的环节。推理调用层也开始做性能工程，说明这一层已经从「省事的封装」变成需要被认真选型的基础设施。

> 原文：[BerriAI/litellm](https://github.com/BerriAI/litellm)

当技能包、沙箱与网关都有了成熟的开源实现，Agent 的门槛就不再是模型，而是把它们组合起来的工程判断。你的团队今年重点投入的那一层，是模型、接口，还是执行环境？