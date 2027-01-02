# 字节开源 Agent 框架，训练流水线也搬上台面

## 导语

今天开源工具板块最值得看的不是某个单点模型，而是三件事同时指向同一个方向：字节开源了长程 SuperAgent 框架 deer-flow，Tiiny 把 4B 编程 Agent 的训练流水线连同权重一起公开，Soup 则把 8B 微调的显存门槛压到 4GB。开源竞争的焦点正在从「放出权重」转向「放出整套工程链路」——框架、数据、训练配方。对使用者来说，这意味着可复现性和可改造性同时提升；对闭源厂商来说，护城河正从模型文件移向工程细节与算力规模。

## deer-flow：字节把长程任务的工程组件打包开源

字节跳动开源 deer-flow，定位是长程 SuperAgent（能自主完成多步骤任务的 agent）框架。它把沙箱、记忆、工具调用、子 Agent 与消息网关这几块一次性提供出来，目标场景是运行数分钟到数小时的长程任务。

关键点在于「长程」二字。短任务对沙箱隔离和记忆管理的要求并不高，而几个小时连续运行的 agent 会先被上下文丢失、状态污染和权限失控拖垮。deer-flow 把这些环节作为框架级组件而非示例代码给出，等于承认了当前的瓶颈不在推理能力，而在工程可靠性。

值得关注的原因是：通用 agent 框架的竞争已经进入「默认能力完整度」阶段，谁先把沙箱和记忆做成开箱即用，谁就掌握了开发者启动新项目时的默认选项。

> 原文：[github.com/bytedance/deer-flow](https://github.com/bytedance/deer-flow)

## MiniCPM-o 5.5：端侧全模态、原生全双工

OpenBMB 发布 MiniCPM-o 5.5，主打原生全双工与全模态——看、听、说可以并行进行，官方描述为「边想边做」，定位是端侧全模态 Agent 模型。

全双工是这次的重点。过去的语音交互模型多是「听完再答」的轮次制，而全双工意味着模型可以在用户说话的同时接收、思考并作出反应，更接近真人对话的时延结构。把它放在端侧，则直接关系到隐私和离线可用性这两类硬需求。

对国内开发者而言，这条的观察价值在于端侧多模态模型的能力水位又被抬高了一档：当「看听说」能在本地完成，很多依赖云端往返的场景（车载、机器人、随身设备）的成本与延迟模型会被重算。

> 原文：[github.com/OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o)

## Tiiny 公开 4B 编程 Agent 全套训练流水线

Tiiny 公开了一个 4B 编程 Agent 的整套训练流水线。报道强调的背景是：微软此前只开源了权重，而 Tiiny 连训练流程一并放出，并称 4B 规模上的编程 Agent 能力再现突破。

「只开权重」和「开全链路」是两种不同的开源。前者给的是成品，能推理不能迭代；后者给的是配方，可以换数据、换基座、调整奖励设计。对研究团队和小公司来说，后者的价值通常高出数倍——因为它省掉的不只是算力，更是试错周期。

这条值得单独留意的地方在于，4B 这个尺寸意味着训练可复现的成本落在了一部分团队的真实预算内。编程 Agent 是否真能在小模型上跑出可用的能力，接下来会有更多人能验证。

> 原文：[infoq.cn 报道](https://www.infoq.cn/article/LWhIeowfm2E22L6jO2wg?utm_source=rss&utm_medium=article)

## Firecrawl：把 Agent 接到网页和 Alexandria

Firecrawl 更新其定位为「Agent 的知识基础设施」，连接网页抓取与 Alexandria 资料库。

Agent 的失效往往不是推理错误，而是输入不对：网页抓下来是脏 DOM、PDF 解析成乱码、知识库检索不到。Firecrawl 选择卡在数据入口这一层，把「给 agent 准备可读知识」做成服务。Alexandria 的接入则补上了结构化资料库这一侧，让网页与既有知识体系能接在同一套管道里。

为什么重要：agent 栈正在分层——模型、框架、工具、数据管道各司其职，而数据管道层目前最缺标准。谁定义了 agent 读什么、怎么读，谁就在往上影响框架的选择。

> 原文：[github.com/firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

## MinerU：把复杂文档转成 LLM 可读的 Markdown

开源工具 MinerU 可以把 PDF、Office 等复杂文档转成 Markdown 或 JSON，服务于 Agentic 工作流。

文档转换听起来像旧问题，实际仍是当前最消耗人力的环节之一。扫描版、双栏排版、跨页表格、公式和图表混排，这些在 PDF 中都不是语义结构，直接喂给模型会丢失上下文。MinerU 输出 Markdown/JSON，本质是把文档还原成带层级的语义数据。

对做知识库、RAG 和文档 agent 的团队，这类工具的取舍标准很实际：保留表格与公式的能力、对坏版式的容忍度，以及批量处理时的成本。开源意味着可以自己修，这在长期数据治理里是决定性因素。

> 原文：[github.com/opendatalab/MinerU](https://github.com/opendatalab/MinerU)

## unkernel：把真 Linux 内核编译成 WebAssembly

Pooya Parsa 的新项目 unkernel 将真实的 Linux 内核编译为 WebAssembly，使其可在浏览器环境中运行。

这不是模拟器也不是精简库，而是让内核本身跑在 Wasm 上。浏览器端过去只能通过 WASI 或用户态沙箱间接获得「类 Unix」体验，内核一旦能在 Wasm 执行，隔离性、系统调用语义和可移植性就都有了新的讨论空间。

对做工具链和前端基础设施的人来说，这条的意义在于扩展了 WASI 的想象边界；对普通开发者，现在更适合当成一个观察样本而非生产方案——能否在实用性上跨过性能与兼容两道坎，还需要时间验证。

> 原文：[github.com/pithings/unkernel](https://github.com/pithings/unkernel)

## Unsloth：本地训练与推理支持扩到 Qwen4、DeepSeek-V4.1

Unsloth 更新了本地训练与推理支持，覆盖 GGUF、MLX，以及 Qwen4、DeepSeek-V4.1、Gemma 4、FLUX 等模型。

单看是常规更新，但覆盖广度本身就是信息：同时支持 GGUF 与 MLX，说明它在兼顾消费级 NVIDIA 与 Apple Silicon 两条路线；同时跟进多个新模型，则反映出社区对「新模型发布即能本地微调」的期待已成默认。

为什么重要：本地微调工具正在成为模型发布后的第一个配套。能不能在发布当天就微调，直接影响研究者是否愿意用这个模型做实验。Unsloth 这类项目的价值不在算法，而在把显存和适配成本压到足够低。

> 原文：[github.com/unslothai/unsloth](https://github.com/unslothai/unsloth)

## Soup：一条 YAML，在 4GB 笔记本 GPU 上微调 8B

Soup 通过「层流式训练」让 8B 参数模型能在 4GB 显存的笔记本 GPU 上完成微调，配置只需一条 YAML。

思路是在训练过程中按层流动地加载与释放参数和优化器状态，避免一次性把整个模型塞进显存。代价显然是速度，换来的是设备门槛：4GB 显存意味着大量集成显卡和入门独显的笔记本被纳入可行范围。

判断谨慎一些：这类方案适合小规模实验和个人学习，不适合大批量训练。但它提示了一个趋势——微调正在从云端算力问题，部分退回成工程实现问题，而工程问题往往能被开源社区更快解决。

> 原文：[github.com/MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup)

## 结语

今天这 8 条里，真正在变的不是模型大小，而是开源放出的东西从「权重」变成了「框架、数据管线、训练配方」。留给读者的问题：当训练全流程都能被复现，闭源模型还剩多少溢价可以依靠？