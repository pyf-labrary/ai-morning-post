# Agent 不再是功能，是入口

## 导语

OpenAI 把 Dots 代理推给 ChatGPT Plus 用户，并顺手在移动端给它开了一个独立标签页，这是今天最值得看的一条。标签页这个细节比代理本身更能说明问题：当一家公司愿意把一个能力从对话流里拎出来、给它一级导航，等于承认它会成为用户每天的起点。今天其余六条里有四条也在讲同一件事：agentic 的能力正在寻找自己的宿主：浏览器、安全运营台、CI 流水线、云基础设施。入口之争，比模型能力之争更早开始。

## ChatGPT Plus 拿到 Dots，移动端多了一个标签页

OpenAI 开始向 ChatGPT Plus 用户推送 Dots 代理，官方描述是能在聊天中执行更复杂的任务；同期移动端做了改版，新增 Dots 标签页。

关键点在产品结构而非能力清单。代理如果只存在于对话框里，用户对它的心智就是"一段更聪明的回答"；给它独立入口，等于把它当作并行的工作区。对做 AI 产品的团队，这是一个可复用的信号：什么能力值得从主流程里拆出来单开一页，取决于它是否需要持续状态、是否需要用户中途介入。

为什么重要：ChatGPT 的入口形态一旦稳定，第三方 agent 产品的交互范式会被迫跟随。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/)

## Motional 在拉斯维加斯去掉安全员

现代汽车多数持股的 Motional 通过 Uber 在拉斯维加斯上线完全无人驾驶出租车服务，Uber 的 Robotaxi 版图继续扩张。

"完全无人"是这条的全部重量。安全员的存在会把单车成本压在高位，也让运力调度受制于人；拿掉安全员，才真正进入可讨论单位经济模型的阶段。另一层看点是渠道结构：Motional 提供车与技术，Uber 提供需求与调度，双方各让一步。

为什么重要：Robotaxi 的竞争正在从技术演示转向运力组织，谁的平台能同时容纳多家车队，谁就掌握了定价权。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/02/uber-speeds-up-robotaxi-push-as-motional-goes-driverless-in-las-vegas/)

## Intuit 的 NightFalcon：安全 Agent 要有业务上下文

Intuit 与 OpenAI 合作构建安全代理 NightFalcon，把业务上下文与 OpenAI 的网络安全能力结合，自动开展调查并指导修复。OpenAI 将其作为企业客户案例发布。

安全领域的 agent 从来不缺告警，缺的是判断。同样的异常行为，对财务系统和对测试环境意味着完全不同的处置优先级，而这层判断只能来自业务上下文。NightFalcon 的产品定位也值得注意：它强调的是"调查 + 指导修复"，而不是把告警自动闭环，把最终决定权留给人。

为什么重要：这是企业 agent 落地比较务实的一种切法：先吃掉调查这类耗时但低风险的环节，用可解释的中间产物换取信任。

> 原文：[OpenAI](https://openai.com/business/customer-stories/intuit)

## Dew 做了个只支持 Mac 的 agent 浏览器

Dew 发布新浏览器，定位是 Arc 的替代品，内置 AI Agent 帮用户操作网页；目前仅支持 Mac，Linux 与 Windows 版本在规划中。

浏览器是 agent 最自然的宿主：有登录态、有 DOM、有用户完整的操作上下文。这也解释了为什么这一类产品在 Arc 之后仍不断有人下注。但这条新闻里更值得注意的是取舍：仅 Mac、仅单一平台首发，通常意味着团队规模与维护成本的压力，把有限资源压在体验最容易被验证的人群上。

为什么重要：Arc 替代品们的历史战绩并不好看，Dew 真正的差异化不在浏览器外壳，而在于 agent 操作网页的可靠性，这才是留存的分水岭。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/03/dews-new-web-browser-is-an-arc-alternative-featuring-ai-agents/)

## AWS 的本地模拟器，整套产品由 Agent 构建

亚马逊云科技推出免费的 AWS 本地模拟器，并说明整套产品由 AI 代理构建，用以展示 Agent 参与基础设施软件开发的可行性。

这条的价值在方法论而非工具本身。基础设施类软件的边界清晰、测试用例密集、反馈信号明确，正是 agent 能在其中形成闭环的土壤；换成需求模糊的业务系统，效果会打很大折扣。厂商自己下场用 agent 造产品，也是一种最直接的 dogfooding。

为什么重要：判断 agent 能否胜任某类开发工作，可以先看这件事的验证成本高不高，而不是看模型的 benchmark。

> 原文：[InfoQ](https://www.infoq.cn/article/ymQ2WvvpstFWS5h0aaWg)

## Instagram 要求逼真 AI 内容打标

Instagram 开始治理未披露的逼真 AI 生成内容，可能被误认为真实照片的帖子需要添加 AI 标识。

规则的核心是"逼真"：只有具备误导能力的内容才被纳入强制披露范围，而不是一刀切标注所有 AI 生成物。这个界定务实，但把最难的环节留在了执行侧：由谁判定一张图"足够逼真"，平台审核、发布者自评还是举报驱动，决定了这条规则是护栏还是摆设。

为什么重要：平台正在把举证责任转移到发布者一侧，这与欧盟的 AI 内容标识方向一致；对做内容生成与分发的产品，标注能力需要提前进产品设计，而不是事后补丁。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/)

## Ramp 为什么自建编码 Agent

Ramp 的 CTO 与应用 AI 负责人详述公司如何构建内部编码 Agent、自动代码审查，并把内部 AI 工具最终产品化。

自建还是采购，这条给出了一个可操作的判据：凡是强依赖公司私有上下文与内部流程的环节，外部工具很难做得比内部好。Ramp 的路径也有顺序感：先在编码和 review 这类高频、可度量的场景把 agent 跑通，再把沉淀下来的能力做成对外产品。

为什么重要：对多数工程组织，编码 agent 是 ROI 最容易被验证的起点；难点不在模型接入，而在把 review 标准、代码规范、历史决策变成 agent 可用的上下文。

> 原文：[The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai)

## 结语

今天七条里五条指向同一件事：agent 正在从对话框里走出来，进入标签页、浏览器、安全运营台和 CI 流水线。留给读者一个问题：你们团队第一个真正每天在用、而不是在 demo 里的 agent，是什么？