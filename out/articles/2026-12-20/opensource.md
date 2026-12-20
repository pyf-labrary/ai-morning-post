# Anthropic 开源 Rattle，Skills 目录三家抢滩

## 导语

今天最值得看的是 Rattle：Anthropic 把形式化验证一路做到机器码，Anthropic 想要的显然不是一门“新语言”，而是让 AI 写出的代码能被证明。但社区当天就在它的验证解析器里找出三个 bug，这提醒我们：验证工具链自己也是需要被验证的那一层。另一条暗线是 context（上下文）的供给侧竞争，Databricks 的 Unity Ontology、三家官方 Skills 目录、Google 的代码图谱，指向同一个位置。

## Anthropic 开源 Rattle：验证下沉到机器码

Anthropic 发布了一门受 Rust 启发的语言 Rattle，官方定位里最关键的一点是它可以把代码形式化验证到机器级，而不是只停留在源码语义层。发布之后，社区很快在它的验证解析器中找出了三个 bug。

「验证到机器码」的意义在于：编译器和运行时通常是最难证明的部分，如果把验证范围覆盖到这一层，AI 生成的代码才有可能谈所谓端到端可信。但三个解析器 bug 也把问题拉回地面——验证器的可信基（TCB）有多大，验证的强度就有多可信；一个会把合法程序判错的解析器，等于给安全性加了一层不确定的假设。

值得关注的是生态反应速度：第一天就有人读它的解析器并提交反例，这比任何 benchmark 都更能说明这类工具会被怎么用。

> 原文：[Anthropic Rattle（GitHub）](https://github.com/anthropics/rattle)

## Databricks 开源 Unity Ontology：抢 context 层的位置

Databricks 开源 Unity Ontology，定位是 Genie 企业 agent 的上下文层，是其 Data + AI 平台继续向外扩展的一步。

「上下文层」这个词现在被各家当作战略位置来讲，原因很直接：企业里的 agent 失败，大多不是模型不会推理，而是它不知道该调哪张表、哪条口径、哪个指标。把数据资产的组织方式以本体（ontology）的形式暴露给 agent，本质是把平台里已有的元数据变成 agent 可消费的产品接口。

判断是：这一层一旦成为 agent 的默认入口，平台的议价能力就从「卖存储和计算」转向「卖 agent 能不能跑对」。它与 Skills 目录之争属于同一主题的不同层次——一个在数据语义，一个在工具调用。

> 原文：[Databricks Unity Ontology（Latent Space）](https://latent.space/p/databricks-unity-ontology/)

## Skills 目录三家同时上热榜

OpenAI 的 plugins、Google 的 gemini-skills、Anthropic 的 claude-plugins-official，加上社区项目 superpowers，几乎同时登上 GitHub 热榜。技能（Skills）生态成了竞争焦点。

三个官方目录同日出现，说明各家都已经把「技能」当作 agent 能力的主要扩展单位，而不是让模型自己拼 prompt。谁拥有目录，谁就掌握了开发者的分发位——这是 app store 和 npm 的老剧本，只不过这次被安装的是「做事的方法」而不是「应用」。

短期看，格式分裂是必然的，跨目录的转换与聚合层会是确定的机会；长期看，胜负取决于哪个目录能提供「装上就能用」的确定性，而不是条目数量。

> 原文：[OpenAI plugins（GitHub）](https://github.com/openai/plugins)

## MITNC-1.0：许可证开始写进「禁止训练」条款

社区项目 MITNC-1.0 在 MIT 许可证上附加了一条限制：禁止用于 AI 训练（点名 Claude），在 Hacker News 上拿到约 1600 分。

这本质上不是技术问题，而是作者用许可证表达立场并试图谈判。需要说清的是：对使用领域加以歧视的条款，通常不被视为 OSI 定义下的开源，更准确的叫法是 source-available；法律上的可执行性在各地也尚无定论。

值得关注的是它的传播效率——一个许可证的变体，比多数技术项目更快获得注意力。当「禁止喂给模型」成为一种流行的授权方式，依赖宽松许可证的代码供应链会被动多出一层合规审查成本。

> 原文：[MITNC-1.0（GitHub）](https://github.com/the-shop/mitnc)

## 单张 3090 跑 95B 模型，107 tok/s

Show HN 项目 chonk.cpp 报告：在单张 RTX 3090 上，以 107.9 tok/s 运行 Mistral 5 Nano（95B 参数）。

这个数字与 3090 的 24GB 显存形成明显张力，具体靠什么量化、offload 或稀疏化的取舍实现，需要回到仓库看说明，但发布者给出的是可直接复现的端到端吞吐，而非纸面推理。

如果这个吞吐在真实上下文下能维持，它压缩的是一条大家已经习惯的假设：大模型的能力必须以云端 API 的形式购买。本地推理的成本曲线每往下走一步，都会在「隐私敏感 + 高频调用」的场景里撬走一批需求。

> 原文：[chonk.cpp（GitHub）](https://github.com/V3sr/chonk.cpp)

## Google 开源省 token 工具：代码图谱当上下文压缩器

Google Cloud 开源了一个基于 Spanner 的代码图谱工具，目标是降低编程智能体（coding agent）的 token 消耗。

思路不复杂：把代码的结构化关系（调用、依赖、定义）预先建成图谱，让 agent 按需检索局部切片，而不是把整个仓库塞进上下文窗口。在 token 成本仍然是 agent 规模化使用的主要摩擦力的阶段，这类「上下文工程」的基础设施比换模型更能直接省出费用。

值得注意的是，这和 Databricks 的 Unity Ontology 是一回事的两种形态：一个为代码建图谱，一个为数据建本体，卖的都是「让 agent 少猜、少读、少花钱」。

> 原文：[Google Cloud 博客](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)

## 结语

今天这六条可以合成一句话：模型能力在涨，但决定 agent 能不能落地的，正在变成「上下文从哪来」和「代码能被验证到什么程度」。你所在团队，现在是在用别人目录里的技能，还是已经开始维护自己那一层上下文？