# Agent 开始替你动手了

#### 今日导语

Perplexity 把 Agent 从云端搬进了用户的本地 PC，跑在 NVIDIA 加速计算与 Nemotron 开放模型上——这条新闻的分量不在模型，而在「权限位置」的转移。把今天 8 条放在一起看，一条主线很清楚：Agent 的竞争焦点已经从「能不能聊」转向「能碰到多少真实系统」——微信、DoorDash 的订单、Roblox 的编辑器、AWS 的业务图谱。谁拿到入口和授权，谁就定义下一代产品的形状。反过来说，能力越界越快，责任边界的问题也被推到了台前。

## Perplexity Computer 把 Agent 搬上本机

Perplexity 将其云端 Agent 能力延伸到用户本机 PC，运行在 NVIDIA 加速计算与 Nemotron 开放模型之上，英伟达内部已用它来提速日常办公。

关键点在于「本地」二字：Agent 要真正干活，就得读取本地文件、调用本地应用，而这在纯云端架构下始终隔着一层授权与上传。本地推理把数据留在机器上，同时绕开了大部分隐私与权限摩擦。

为什么重要：过去一年 Agent 产品的瓶颈很少是模型能力，更多是「够不着」。本地化是一条现实路径，也让 NVIDIA 的角色从卖算力延伸到提供 Agent 运行时。需要观察的是取舍——本地算力有限，能力与响应速度必然打折，Perplexity 需要证明这个折中值得。

> 原文：[NVIDIA Blog](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/)

## Canva 推出 Cora，裁员之后押注 AI 增长

在经历裁员与增速放缓之后，Canva 上线 AI 助手 Cora，希望用更主动的创作协助把用户增长拉回来。

Cora 的定位不是「你问它答」，而是主动提议——在设计过程中给方向、给素材、给修改建议。这是设计类工具近两年的共同方向：把 AI 从功能菜单里的一个按钮，变成贯穿流程的一层。

为什么重要：设计工具的功能够同质化了，AI 助手正在成为新的留存与付费杠杆。但「主动」和「打扰」只隔一线，助手越主动，误判的成本越高。Canva 真正的考验不是把 Cora 做出来，而是让它成为用户愿意付费的理由，而不是功能清单上多出的一行。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/)

## 剪映插件接入豆包一周，使用破 1000 万次

剪映官方插件独家接入豆包，用户一句话即可完成剪辑与多轨编辑，上线一周使用次数超过 1000 万，位列插件前列。

关键点有两个：一是自然语言直接操作时间线，这是 Agent 与传统按钮式交互的分水岭；二是「官方 + 独家」，意味着分发靠宿主生态而非独立 App。

为什么重要：这是国内 Agent 产品少见的真实规模数据。视频剪辑属于重操作、多步骤场景，一句话能跑通，说明工具调用链路已经相对成熟。更值得记下的是路径选择——做插件比做独立应用更快拿到用户，代价是把分发权交给了平台。对创业者来说，这是一个明确的信号。

> 原文：[雷锋网](https://www.leiphone.com/category/industrynews/TlsYHTgEVF5Ag1Cw.html)

## 阶跃 STEPX Neo 支持微信 A2A，一句话发消息

阶跃的 STEPX Neo 支持微信 A2A（agent to agent）能力：经用户授权后，个人智能体 Amoo 可以一句话向微信联系人发消息或发起音视频通话，腾讯多款产品已接入。

关键点在于它触及的是最高频、也最敏感的入口——社交关系链。授权是前提，但授权之后 Agent 实际上拿到了「通信能力」这把钥匙。

为什么重要：微信生态对第三方一向谨慎，此次接入说明 Agent 正在被纳入主流通信基础设施。技术门槛其实不高，难的是信任与合规：代发消息一旦出错，是用户的责任还是 Agent 的责任？这个问题在没有答案之前，大多数用户只会把它当玩具。

> 原文：[雷锋网](https://www.leiphone.com/category/industrynews/KbgPqacP88IniAfN.html)

## Roblox 的 AI 建游戏工具 Build 登陆美国

Roblox 的 AI 建游戏工具 Build 正式向美国市场开放。此前该工具已在全球被 130 多万玩家用来生成 30 多万款游戏。

关键点是创作门槛的下降幅度：从学引擎、搭积木，变成描述需求。UGC 的计量单位从「作品」变成了「生成速率」。

为什么重要：平台的核心资产正在从内容存量转向内容产能。但供给爆炸之后，稀缺的会变成发现与分发——30 万款游戏里怎么让玩家找到值得玩的那一款，是 Roblox 接下来真正的难题。AI 解决了创作，没有解决注意力。这个问题不解决，生成量只是账面数字。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/08/roblox-brings-its-ai-game-creation-tool-build-to-the-us/)

## AWS 上线 Context，给业务 Agent 一张免费共享图谱

AWS 推出 Context 服务，用一张免费的共享知识图谱为企业智能体补齐业务上下文。

关键点是「免费」和「共享」：免费是标准的圈地打法，共享则直指企业内部的现实问题——各部门的 Agent 各自为政，对「客户」「订单」的理解互不相通。

为什么重要：企业 Agent 落地最常见的失败原因往往出在上下文，不在模型——Agent 不知道这家公司的业务语义怎么定义，再强的推理也用不上。云厂商把语义层做成基础设施，实质是在抢 Agent 时代的入口位置。一旦企业的业务上下文长在 AWS 上，迁移成本会非常高。

> 原文：[InfoQ](https://www.infoq.cn/article/zcQEV2AMxuQefvR7BEdX?utm_source=rss&utm_medium=article)

## Instinct 联手 DoorDash，让 Agent 替你点外卖

Instinct 与 DoorDash 达成合作，把下单流程交给 AI Agent，外卖从「人点」进一步走向「代理点」。

关键点在流程链路：Agent 需要处理偏好记忆、支付授权、地址确认，以及缺货、延迟这类异常。每一步都不是技术演示，而是真实交易的边界条件。

为什么重要：外卖是高频、低决策、强时效的场景，最适合验证 Agent 的可靠性——做好了用户几乎无感，做砸了立刻有体感。真正难的不是下单，而是出错时的责任划分：点错了单、送晚了，客服面对的是人还是 Agent？这个问题会先于技术成熟到来。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/)

## Nori 的 SuperNori，把家务交给 Agent

Nori 推出 SuperNori，能规划三餐、下单买菜、打电话、整理家庭文件，主打家庭日常事务的端到端代办。

关键点是跨度：它要求 Agent 跨越多个 App、多种媒介，其中还包括「打电话」这种非结构化、不可撤回的动作，复杂度远高于单场景助手。

为什么重要：家庭是 Agent 最理想的场景，也是最苛刻的场景——用户对家务出错的容忍度极低。这类产品的成败往往不在能力上限，而在是否敢把不可逆动作托管出去。SuperNori 选择从打电话切进去，态度很激进；市场会告诉我们，用户愿意让渡的边界究竟在哪里。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/08/nori-launches-an-ai-agent-to-help-families-manage-their-everyday-lives/)

#### 结语

今天这批产品说明，Agent 的价值不再由参数决定，而由它能触达多少真实系统与真实权限决定。留一个问题：你愿意把哪件事的「第一个按钮」交给 Agent？