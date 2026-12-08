# 单卡跑实时证明，agent 工具扎堆开源

今天开源板块最值得看的一件事，是蚂蚁链把自研的零知识证明虚拟机 zkDTVM 开源，官方口吻是单张显卡就能实时出证明——如果这个“实时”在真实负载下站得住，零知识证明（ZKP）的成本模型要重算一遍。另一条主线是 agent：8 条里有 6 条在给 agent 补工具链，从模型适配、浏览器调试到工程作业。两件事看似无关，其实指向同一个方向——这轮开源社区不卷模型参数，卷的是“让能力真正跑起来”的那层基础设施。

## 蚂蚁链开源 zkDTVM：把证明生成压到一张显卡

是什么：蚂蚁链开源自研零知识证明虚拟机 zkDTVM，官方给出的卖点是单张显卡即可实现实时证明。

关键点：ZKP 的工程瓶颈长期不在电路设计，而在证明生成（proving）这一步——计算密集、耗时长，业内惯常做法是堆算力换时间，代价是证明很难嵌进实时业务流程。单卡实时意味着证明可以从“离线排队”变成“等结果的同步调用”。项目方给的动机也值得记一笔：AI 冲击下的密码学安全需求。

为什么重要：ZKP 从“能证明”走向“随手证明”，直接改写 Rollup、隐私计算、可验证推理这类场景的成本结构。开源则意味着这套能力会被大量团队拿去试错，接下来真正的分水岭不是跑分，而是生态接入速度。

> 原文：[量子位](https://www.qbitai.com/2026/12/515845.html)

## Karpathy 的新项目：让 agent 自己跑单卡训练实验

是什么：karpathy/autoresearch 让 AI agent 在单张 GPU 上围绕 nanochat 的训练自动跑研究实验，登上 GitHub 热榜。

关键点：三个限定词值得拆开看——单卡、nanochat（Karpathy 的小型 ChatGPT 复现项目）、自动。它让 agent 承担的不是“写代码”，而是“提假设—改配置—训练—看结果”的完整研究循环。

为什么重要：模型研究里最耗人的部分往往不是写 kernel，而是反复试错。把这一层交给 agent，等于把“实验吞吐量”变成可扩展资源。但也别急：单卡小模型上的自动实验，与大规模训练之间仍有距离。这套模式一旦跑通，最先被改变的是研究流程，而不是研究结论。

> 原文：[GitHub](https://github.com/karpathy/autoresearch)

## Hugging Face 出 Harness 适配器，把开源模型调成 agent 原生

是什么：Hugging Face 发布 Harness 适配器，用于将开源模型优化为适配 agent 运行时的专用模型。

关键点：落点在“适配器”而不是新基座——同一个模型可以为不同 agent harness 调出不同版本。这暗示了一层正在形成的分工：agent 运行时（工具调用、循环控制、上下文管理）与模型本身开始解耦。

为什么重要：如果 agent 的能力差异越来越多来自 harness 而非基座，那么“为某个运行时调过的模型”会成为新的分发单位，模型卡上大概要多写一行——适配哪个 harness。对做开源模型分发的团队来说，这是从“能跑”到“跑得好”之间的一门生意。

> 原文：[Hugging Face Blog](https://huggingface.co/blog/harness-adapters-for-all)

## 亚马逊 Strands 团队开源 Factory，让 agent 做多步骤工程

是什么：AWS Strands 团队开源 Factory 工程智能体，用于自主化工程作业，可自动执行多步骤开发任务。

关键点：关键词是“多步骤”和“工程作业”。难点从来不在单点代码生成，而在任务分解、状态保持、失败重试，以及出错之后怎么不把仓库搞乱。

为什么重要：云厂商在 agent 上的路径越来越清晰——底层用 SDK 打底（Strands），上层再给参考实现。对企业用户来说，参考实现省掉的是“怎么把 agent 塞进流水线”的摸索成本；风险也在同一处：开箱即用的工程 agent 能承担多少责任，只能回到真实仓库里验证。

> 原文：[InfoQ](https://www.infoq.cn/article/eMNgzOP0sk3s9ko8JONB)

## Simon Willison 更新 LLM CLI：推理、OpenAI 兼容端点、Datasette

是什么：LLM CLI 新增推理支持、OpenAI 兼容端点与 Datasette 集成，同期发布 datasette-llm 0.3a0。

关键点：一个终端工具同时对接多家模型，并把结果直接落到数据工具里。为 OpenAI 兼容端点单独做支持，本身就说明这套接口已经是事实标准。

为什么重要：这类小工具常先于大平台反映真实用法。开发者要的不是统一抽象层的宏大叙事，而是能在命令行里换模型、在数据库里存结果。推理（reasoning）档位进入 CLI 配置，意味着它正从“模型特性”变成“调用方的常规参数”。

> 原文：[Simon Willison's Weblog](https://simonwillison.net/2026/Dec/7/llm/)

## unsloth 加本地 UI：运行与训练都挪进图形界面

是什么：unsloth 新增本地图形界面，支持 GGUF、MLX，以及 Qwen4、DeepSeek-V4.1、Gemma 4、FLUX 等模型的运行与训练。

关键点：一份界面同时覆盖“跑”和“训”；格式上既照顾 GGUF（llama.cpp 生态），也照顾 MLX（苹果芯片）。

为什么重要：微调的门槛一直卡在工具链而不是算力——环境、依赖、参数。图形化会把一批“想试但懒得配环境”的人拉进来，也让小团队能在自有机器上迭代私有模型。代价是灵活性：真要做批量实验，最后还是要回到脚本。

> 原文：[GitHub](https://github.com/unslothai/unsloth)

## Chrome DevTools 官方 MCP：让 coding agent 自己看控制台

是什么：ChromeDevTools/chrome-devtools-mcp 让编码 agent 直接调用 Chrome DevTools 能力，登上 GitHub 热榜。

关键点：仓库挂在 Chrome DevTools 组织下，由工具原班团队维护，而不是社区二次封装。

为什么重要：前端是 agent 最难受的场景之一，因为它看不见“跑起来之后”发生了什么。把 DevTools 能力做成 MCP 工具，补上的是闭环最后一环：改代码—跑起来—看 console 和网络—再改。官方下场维护这个 server，说明 MCP 正从社区约定变成浏览器侧的产品接口。

> 原文：[GitHub](https://github.com/ChromeDevTools/chrome-devtools-mcp)

## openvela：被 1.8 亿台设备验证过的 AI 硬件底座

是什么：2026 通明湖论坛发布 openvela AI 硬件全球开发者大赛成果，openvela 作为开源底座，已在 1.8 亿台设备上验证。

关键点：1.8 亿台是这条里最硬的数字。硬件与嵌入式侧的装机量，比 star 数更能说明一个底座是否真的可用。

为什么重要：agent 和 LLM 的讨论几乎都在云端，但出货量最大的其实是端侧设备。一个经过大规模量产检验的开源底座，是端侧 AI 落地时绕不开的选项；不过开源项目的长期健康度，最终看的是发起方之外有多少贡献者。

> 原文：[雷峰网](https://www.leiphone.com/category/industrynews/3vPXydP6NDtirHaR.html)

---

今天这 8 条里，有 6 条在给 agent 修路：调模型、接工具、跑实验、写工程。当工具链不再是瓶颈，真正的问题换成了一句：你手上那件值得交给 agent 的事，是什么？