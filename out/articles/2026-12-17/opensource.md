# 插件格式未定，适配层已经开始抢跑

今天开源板块最值得看的是 agent 插件层的抢位：OpenAI 放出 Codex 插件示例库（`.codex-plugin` 结构），Anthropic 放出面向 Claude Cowork 的知识工作插件，两家的“插件”定义谁也没说服谁。真正的信号藏在最后一条——wshobson/agents 用一份 Markdown 写插件，靠生成器分发给 Claude Code、Codex CLI、Cursor、Copilot。这说明插件格式还处在没有事实标准的阶段，而标准战早期最先出现的产物通常不是标准，而是兼容层。另一条线索是权限与攻击面：OpenGuardrail 给 agent 装闸门，Decepticon 在红队侧放自主渗透 agent，攻防两侧同时开源。

## Hugging Face tokenizers 升到 1.0

Hugging Face 发布 tokenizers v1.0.0，官方口径是在速度、正确性与跨平台一致性上全面升级。分词器是 LLM 栈里最容易被当成“已经做完”的组件——不进 demo、不涨 benchmark，但训练数据吞吐和推理延迟都在它的路径上。v1.0 这个版本号真正的含义不是某个具体优化，而是 API 稳定性的承诺：下游框架、推理引擎和多语言绑定可以按稳定契约来依赖。对需要跨平台一致分词（同一段文本在服务端与端侧切出同一批 token）的团队，这是一次值得排期验证的升级。

> 原文：[Hugging Face Blog](https://huggingface.co/blog/tokenizers-v1-release)

## 阿里开源 OpenGuardrail，把权限判定做成证据闸门

阿里开源 OpenGuardrail，定位是给 AI agent 装一道“证据闸门”：把 agent 提交的证据转成 ALLOW / DENY 的二值决断，用于拦截 MCP 工具调用、删除文件和生产发布这类高风险动作。项目目前仍是 alpha 预览。它的思路区别在于不做提示词层面的柔性劝阻，而是要求动作执行前给出可判定的证据——这一步把 agent 权限从“模型自觉”挪到了一层可审计的中间件。alpha 意味着现在别往生产塞，但它对准的问题（agent 拿到 shell 和部署权限之后，谁来按下暂停键）是今年企业落地绕不过去的一关。

> 原文：[MarkTechPost](https://www.marktechpost.com/2026/12/15/alibaba-openguardrail-ai-agent-guardrails/)

## OpenAI 开源 Codex 插件示例集合

openai/plugins 整理了一批 Codex 插件示例，每个插件遵循统一的 .codex-plugin 配置结构。示例库往往比规范文档更能说明生态意图：官方愿意放出来的示例，等于标出了它希望第三方插件长成什么样、扩展点在哪、哪些能力被默许。对想给 Codex 做集成（内部工具、CI、数据源）的团队，这是最短路径的参考实现；对在观望哪家规范会赢的人来说，这是一手材料。需要留意的是示例不等于承诺，配置结构在生态早期仍可能变形。

> 原文：[openai/plugins](https://github.com/openai/plugins)

## Anthropic 开源知识工作插件，瞄准 Claude Cowork

anthropics/knowledge-work-plugins 面向非编程的知识工作场景，提供一批可在 Claude Cowork 中直接使用的插件集合。和 OpenAI 的 Codex 插件放在一起看更清楚：两家的战场并不重合，一方先吃工程链路，一方先吃文档、表格、会议这类知识工作流。这条线的意义在于插件化的边界正从 IDE 往 office 文件推——一旦插件能稳定操作文件与业务系统，agent 的付费方就从“研发效率工具预算”换成了“全员生产力预算”，量级完全不同。

> 原文：[anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)

## Decepticon：把红队工作交给自主 agent

开源项目 Decepticon 提供面向红队的自主渗透测试 agent，瞄准自动化攻击场景，登上 GitHub 日榜。它的能力栈与通用 agent 并无二致——读信息、选工具、执行命令、依据结果规划下一步——只是目标函数换成了“找到入口”。这恰好与今天的 OpenGuardrail 形成对读：同一套技术底座在攻防两侧同时被开源，防守方要对齐的已经不是“agent 会不会被滥用”这种远期问题，而是“对手的 agent 已经在扫了”。红队能力的开源化会加速攻防节奏，企业侧的检测与权限收敛需要同步提速。

> 原文：[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

## vLLM 昇腾插件冲上 GitHub 热榜

vllm-project/vllm-ascend 是华为昇腾平台上的 vLLM 社区硬件插件，今日进入 GitHub 趋势榜。vLLM 把硬件适配放在插件层而非主干分支，这个架构选择在昇腾上得到验证：国产加速卡能以社区项目的方式跟进上游版本，不必等主干合并，也不必长期维护一个独立 fork。热榜更多是需求侧信号——国内推理部署在持续寻找英伟达之外的选项，而软件栈的可用性与跟进速度，通常比纸面算力更决定能不能上量。

> 原文：[vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)

## HeyGen 开源 AI 视频编辑器 Hyperframes

HeyGen 开源 AI 视频编辑器 Hyperframes，可用 Claude Code、Codex 或免费的 Studio 应用改片，底层是“写 HTML 即可渲染 MP4”。这是把视频编辑降到前端与文本层的做法：时间线、图层、动效变成 agent 可读写的声明式结构，coding agent 因此能直接参与改片，而不只是做素材生成。对做内容的团队，值得看的不是它今天能替代多少剪辑软件，而是这个接口姿势——当编辑操作的输入从 GUI 变成文件，agent 就能接管批量、可重复、可回滚的改动。

> 原文：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

## wshobson/agents：一份 Markdown 适配多款编码 Agent

该仓库用 Markdown 编写插件、agent、技能与命令，再经生成器适配 Claude Code、Codex CLI、Cursor、Copilot 等工具。它的价值不在内容本身，而在“适配层”这个位置：插件规范由各家分别定义（今天就有 .codex-plugin 与 Cowork 插件两套），工程团队不想为每个工具维护一份配置，于是出现了“写一遍、生成多份”的中间表示。这是标准战里的经典策略，也说明当前收敛度还不够——等到某一家格式被事实采纳，这类生成器的存在感才会下降。

> 原文：[wshobson/agents](https://github.com/wshobson/agents)

今天的开源供给，一半在给 agent 装闸门、造红队工具，一半在给 agent 编写可移植的配置与插件。留一个问题：如果插件格式注定收敛不到一套，你会把团队押在某家厂商的格式上，还是押在一层中立的生成器上？