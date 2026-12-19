# 实时多模态开闸，开源模型密集上新

今天该板块最值得看的是 OpenAI 的 GPT-Live-1.2：全双工视频能力进入 ChatGPT 与 OpenAI API，实时交互开始从演示走向产品入口。谷歌、Mistral、Perplexity 同日出手，主线是轻量模型、开放权重与 Agent 成本。判断：实时多模态会成为下一代模型的默认能力，而轻量模型决定 Agent 能否真正规模化。

## OpenAI 把“边看边说”做进 GPT-Live-1.2

OpenAI 上线 GPT-Live-1.2，把 full-duplex（全双工）视频能力带入 ChatGPT 和 OpenAI API。模型可持续聆听、回应，同时理解用户实时分享的画面；TechCrunch 报道称，ChatGPT 已支持通过手机摄像头进行实时视频对话。关键点在“同时”：视频不再先上传、再识别，而是与语音、生成并行的连续流。对产品来说，这会把语音助手从问答框推向“边看边办”的交互层；门槛也随之从多模态理解，转向时延、打断处理和端侧成本。

> 原文：[OpenAI](https://openai.com/index/introducing-gpt-live-1-2)

## 谷歌 Gemini Helium：轻量模型开始算 token 账

谷歌发布轻量模型 Gemini Helium，面向日常办公与 Agent 场景，取代上线仅一个多月的 Gemini 4 Hydrogen。官方说法是性能更强、token 消耗更少，Ars Technica 也以“轻快省 token”概括其定位。这里有两个信号：模型迭代周期继续压缩，版本号已难承载产品节奏；面向 Agent 的竞争开始直接算经济账——单次调用能力之外，长任务的累计 token 成本更关键。Helium 能否成为默认底座，还要看真实工作流中的稳定性和工具调用表现。

> 原文：[Ars Technica](https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/)

## Mistral 开源两款 MoE 模型，补位西方开源阵营

Mistral 开放两款 MoE(混合专家)模型权重预览：Mistral 5 Flash 为 422B 总参数、24B 激活，Nano 为 95B/6.7B，均支持 100 万 token 上下文，并与 NVIDIA 联合预训练。TechCrunch 报道，Flash 以 40 分成为非中国开源模型中的最高分。其指向很明确：用稀疏激活控制推理成本，用超长上下文承接 Agent 工作负载，同时补上西方开源阵营在规模上的短板。开放权重（open-weight）预览而非直接正式版，也说明 Mistral 想在生态占位和工程成熟度之间找平衡。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)

## Thinking Machines 交付实时模型，先限量再谈规模

Murati 的 Thinking Machines 在经历动荡一年后，如期交付早前预告的实时 AI 模型，目前以限量预览（limited preview）向部分用户开放。时间点值得注意：距离首次展示约七个月，交付承诺兑现，但仍是小范围可用。对一家以实时交互为叙事核心的公司，这次发布的信号意义大于规模意义：技术路线开始从演示进入真实使用，下一步要看稳定性、延迟与开放节奏。限量预览也保留了调整空间，避免在能力尚未打磨完时被大规模使用倒逼。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)

## Meta 开放 Muse 语音模型，想做 App 的语音层

Meta 把 Muse 语音交互背后的同款模型开放给开发者调用。其架构是分离式的：语音模型持续发声，文本模型在后台负责推理，整体可作为各类 App 的语音层。这个设计的关键不在“能说话”，而在于把交互输出与认知推理拆开，让语音层保持连续、推理层保持可替换，工程上更容易控制延迟和成本。Meta 若能把 Muse 做成默认语音层，争的就不是单个聊天入口，而是开发者应用里的交互管道；但语音层竞争最终仍取决于接入成本、音色与打断体验。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/17/metas-muse-wants-to-be-the-voice-of-your-app/)

## Perplexity 开源 Hydra 1 Flash，研究 Agent 可组队

Perplexity 发布开放权重模型 Hydra 1 Flash，参数规模 321B，面向网页研究任务。它既可单模型工作，也能组成共享权重的 Agent 团队；Vals AI 测得单个法律研究任务成本约 0.09 美元。开放权重加研究场景，让 Perplexity 把自身最熟悉的工作负载交给社区复现和微调；共享权重的多 Agent 设计，则是在不复制模型的前提下扩展并行研究能力。需要观察的是，低成本样例能否代表复杂任务，以及开放权重会否削弱其订阅产品的差异化。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model/)

## Meta Muse Video 2 三榜登顶，榜单之外看落地

Meta 的视频生成模型 Muse Video 2 在三个主流视频生成榜单上均排名第一，并在中文社区引发“杀疯了”式的讨论。榜单三连冠说明其在当前评测体系下的竞争力，但视频生成榜单本身对审美、镜头控制和物理一致性仍可能存在覆盖盲区，排名只能作为参考。更值得看的是 Meta 是否会把这套能力接入社交产品的创作链路：如果模型领先只停留在榜单，商业化速度未必匹配技术声量；能变成默认创作工具，才算完成闭环。

> 原文：[InfoQ](https://www.infoq.cn/article/ETLLqQ71SbDg9tDUNoF5)

## DeepMind 开源生物医学嵌入模型，统一多模态空间

谷歌 DeepMind 开源 EmbeddingGemma for Biomedicine，这是一个 740M 参数、440M 激活的嵌入模型，把医学影像、临床文本与单细胞数据映射到同一向量空间。官方称其在 26/27 项任务上超越 MedSigLIP。生物医学数据长期分散在影像、病历和组学等不同模态，统一嵌入空间的价值在于跨模态检索、标注迁移和下游模型复用；小激活参数也便于在机构侧部署。开源之后，关键看社区能否补齐数据治理和临床验证，而不是只看基准分数。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model/)

今天的发布共同指向一个趋势：模型竞争正从“参数更大”转向“交互更实时、Agent 更省 token、权重更开放”。当视频成为默认输入、轻量模型成为 Agent 底座，下一道护城河会落在延迟、场景数据，还是分发渠道？