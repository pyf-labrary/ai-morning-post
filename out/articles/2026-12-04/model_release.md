# 实时语音战开打，开源模型齐补位

## 导语

今天最值得看的是 Google 的 Gemini 4 Live：语音交互延迟大幅下降，同时把 Live Translate 作为独立产品发布。语音体验的瓶颈长期不在"听懂"，而在"等得起等不起"——延迟一旦压到接近人类对话节奏，语音就从输入方式变成 agent 的主界面。同一天 Qwen 也发了全双工语音模型，这条赛道一天内从"能不能听清"推进到"能不能边听边说"。开源侧则是另一条主线：从 9B 到 300B，一批模型在同一天抢生态位。

## Gemini 4 Live：延迟成为语音的主指标

Google 推出 Gemini 4 Live 与 Gemini 4 Live Translate 两个实时音频模型，官方说法是语音交互与翻译延迟显著降低，语音产品线整体进入 Gemini 4 世代。关键点在产品结构：Live 与 Live Translate 并列发布，翻译被从"功能"提升为"产品"，说明 Google 把实时翻译当作语音交互的一等公民，而不是附属能力。为什么重要：语音 agent 的可用性由往返延迟决定，而不是由理解准确率决定。当响应接近人类对话节奏，"说话"就会取代"打字"成为调用模型的主要方式；这也解释了为什么同一天 Qwen 要跟进全双工。

> 原文：[Ars Technica](https://arstechnica.com/ai/2026/12/google-reveals-gemini-4-live-and-gemini-4-live-translate-with-a-major-speed-boost/)

## MiniMax-M4：原生多模态 MoE 开源

MiniMax 发布开源权重模型 M4，采用原生多模态 MoE（Mixture of Experts）架构，在 Hacker News 上引发讨论，被视为国产开源模型的新竞争者。关键点有两个：一是"原生多模态"，即多模态能力在预训练阶段就并入，而不是事后拼接视觉编码器；二是 MoE，用稀疏激活换取推理成本可控。为什么重要：开源模型的竞争维度已经从"参数追平"转向"架构选择与模态覆盖"。原生多模态加 MoE 这套组合，正成为这一代开源基模的默认答案，MiniMax 把它开源，等于把架构层面的竞争也摆上了台面。

> 原文：[GitHub - MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)

## GLM-5.4：Loop Transformer 与 1M 上下文

智谱 GLM-5.4 上架百度词元所模型市场，采用 Loop Transformer 架构，支持 1M 上下文，新增视觉理解能力，并把编程能力扩展到视频、游戏、3D 建模场景。关键点不在参数，而在"编程"的边界被重新定义：代码生成从文本编辑器走向可交互内容与三维资产的生产流程。为什么重要：1M 上下文配合 Loop Transformer，指向的是长任务、长工程上下文的持续处理能力，而不是单轮问答的分数。另一层信号是渠道——模型厂选择在第三方模型市场上架，说明分发正在平台化，模型能力和可获得性开始分开评估。

> 原文：[雷锋网](https://www.leiphone.com/category/industrynews/5CS8sYHGwUr85fgi.html)

## Qwen Audio-3.1-Live：全双工才是语音 agent 的结构

阿里 Qwen 发布 Audio-3.1-Live，核心能力是全双工（full-duplex）：模型可以边听边说，并在通话进行的同时把任务交给后端模型处理，面向实时语音与 Agent 场景。关键点在"并行"：传统语音链路是串行的——说完、识别、理解、生成、播报，每一步都在增加延迟；全双工允许在对话未结束时就开始派发任务。为什么重要：这是语音 agent 从"语音助手"升级为"语音前台"的结构性前提。用户不需要等模型思考完再开口，模型也不需要等用户闭嘴才开始工作——这种交互形态更接近真人接线员，也更接近真实业务场景。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/02/alibaba-qwen-audio-3-1-live-full-duplex-speech-model/)

## MedGemma 2：医疗模型走离线路线

Google 开源医疗 AI 模型 MedGemma 2，可在手机和本地电脑上离线运行。关键点是部署位置：医疗数据高度敏感，离线运行意味着数据不出设备，隐私合规成本与部署门槛同时下降。为什么重要：在垂直领域，能本地跑的中小模型往往比通用大模型更容易真正上线——医院和诊所的采购逻辑是"能不能装在自己的机房里"，而不是榜单排名。开源加离线这套组合，可能比一味追求规模更接近医疗 AI 的实际落地路径。

> 原文：[The Decoder](https://the-decoder.com/google-releases-medgemma-2-as-an-open-healthcare-ai-that-runs-offline-on-phones-and-local-computers/)

## 上海创智学院：高校从零训出 300B 级基模

上海创智学院团队宣布从零训练出 300B 量级的开源基础模型，并声称跻身同规模第一梯队，官方表述强调这展示了中国高校的算力与训练能力。关键点在"从零训练"：不是微调、不是续训，而是完整走完数据、架构、训练、对齐的全流程，工程门槛远高于在开源权重上做二次开发。为什么重要：如果高校团队能稳定复现这一量级的训练，意味着基模训练能力正在从少数公司向机构扩散。"第一梯队"是需要第三方评测验证的说法，但能力扩散这个趋势本身已经成立。

> 原文：[量子位](https://www.qbitai.com/2026/12/514531.html)

## Molmo 3：开源 VLM 补上 3D 理解

Allen AI 发布 Molmo 3，这是其新的开源视觉语言模型（VLM），重点加入 3D 理解与 grounding 能力，扩展多模态模型的空间感知。关键点是任务类型的变化：从"这张图里有什么"转向"这个物体在哪里、占据多大空间、和别的物体是什么位置关系"。为什么重要：grounding 与 3D 理解是具身智能、机器人操作、AR 交互的前置能力。开源社区此前在这块积累薄弱，Molmo 3 补的是一个结构性缺口——多模态模型正从描述世界，走向在世界中定位。

> 原文：[Hugging Face Blog](https://huggingface.co/blog/allenai/molmo3)

## Prelude 9B：欧洲主权 AI 的一次试水

Open Euro LLM 发布开源欧洲模型 Prelude 9B，在 Hacker News 获得约 500 分热度，官方叙事强调欧洲本地语言覆盖与主权 AI。关键点在尺寸选择：9B 是可部署、可微调、可在本地运行的量级，而不是用来刷榜的旗舰规模。为什么重要：欧洲做大模型的差异化不在算力，而在语言多样性与监管合规叙事——这两点恰好是 9B 这类模型能讲清楚的故事。"主权 AI"能否从口号变成采购理由，取决于这类模型在本地语言任务上的实际表现。

> 原文：[Open Euro LLM](https://openeurollm.eu/blog/prelude-announcement)

## 结语

今天两条线其实是一件事：模型在争夺入口——语音争夺人的入口，开源争夺部署的入口。值得问一句的是，当"能同时听和说"成为标配，语音产品的差异化还剩什么？