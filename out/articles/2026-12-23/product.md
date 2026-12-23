# 智能体被放出门，缰绳还在平台手里

今天最值得看的一条不在模型本身，而是 Amazon 对 Instinct 的开放方式：商品目录全开，结账必须回到 Alexa。同一天，Devin 被装进了手机，Meta 想让不同用户的 Muse 智能体互相约日程，Friend 的挂坠开始替人跑腿。智能体「能做的事」在快速扩容，但真正决定交易和入口的那一环，各家攥得很紧——这一轮的竞争焦点，正在从模型能力转向渠道控制权。

## ChatGPT 金融服务版换上 GPT-6.3 Astra

OpenAI 更新了 ChatGPT for Financial Services，底层由 GPT-6.3 Astra 驱动，重点强化金融推理与金融搜索，新增公司筛选工具，并扩充了金融数据源。这是把通用对话产品往垂直工作台再推一步的做法。

金融是模型能力最容易直接换算成付费的场景，也是容错率最低的场景。推理和搜索一起加强、再补上筛选这类「工具化」组件，说明 OpenAI 想抢的是分析师的工作流，而不是聊天入口。值得留意的是数据源名单——金融信息是有牌照和授权门槛的，谁接得更多、更全，往往比模型分数更能决定谁能留下来。

> 原文：[OpenAI](https://openai.com/index/chatgpt-financial-services-updates)

## DeepMind 给智能体配了实时安全监督员

Google DeepMind 公布了一项内置安全监督智能体的早期评估，思路是让一个监督者在主智能体执行任务时实时盯着，拦截危险动作。目前仍处于早期阶段。

难点在于监督者本身也是模型：它要判断得够快，还不能误伤正常操作。实时拦截与事后审计是两件不同的事，前者对延迟和准确率的要求可以称得上苛刻。如果这套机制能跑通，它比任何事后红队测试都更接近企业真正采购时要问的那个问题——出了问题，谁在过程中拦住它。

> 原文：[Google DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

## Cognition 把 Devin 装进 iPhone 和 iPad

Cognition 为编码智能体 Devin 推出 iPhone 与 iPad 应用，开发者可以在手机上派发编码任务、审阅 PR、直接合并代码。

这不是「移动端复刻桌面端」那么简单。编码智能体的使用形态本来是「提交任务—等待—验收」，其中大部分时间其实不需要你坐在电脑前，真正需要人的是审阅那一环。把它搬到手机上，本质是把开发者的等待时间变成可处理的时间，同时也把「随时被打扰」变成了默认状态。对 Cognition 来说，这是提高日活频次最省力的路径。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/)

## Meta 的构想：让 Muse 跟朋友的 Muse 谈

Meta 展示了智能体社交的一个构想：不同用户的 Muse 智能体互相协商，替你和朋友、家人敲定聚会日程。

会议排期是典型的「琐碎但摩擦大」的任务，多智能体协商在这里的好处，是替人完成反复确认的过程。它同时也有代价——你把自己的偏好、空闲时间、社交关系交给了代理，让它去和另一家的代理讨价还价。这个场景的分发能力 Meta 有，社交图谱它也有，真正的问题在于用户是否愿意让渡协商权。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/)

## Amazon 开放目录，但结账必须回 Alexa

初创公司 Instinct 的 AI 助手现在可以浏览 Amazon 全站商品，但代理式（agentic）下单环节被强制经由 Alexa 完成。

这条新闻的重点不是「开放」，而是开放的边界划在哪里。目录和比价可以给别人，成交必须回到自己的入口——亚马逊把最值钱的一段留在了自己手里。对其他做购物智能体的团队来说，这大概会成为接下来反复出现的模板：平台愿意让你做前端的用户教育，不愿意让你碰交易。想绕开它，只能去建自己的供给体系。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/)

## Friend 挂坠开始跑腿，月费 999 美元

AI 伴侣硬件 Friend 新增网页浏览与购物能力，并转向高价订阅，每月 999 美元。

硬件加订阅是这个赛道的常规变现路径，但 999 美元/月已经不在消费电子的定价区间，更像是给极小众用户提供的「替你办完事」的服务。这里有一个值得怀疑的地方：浏览器操作和代购这两类能力，今天的通用 agent 产品能以低得多的价格提供，硬件与情感陪伴能不能撑住这个溢价，短期内看不出必然。它更像一次定价实验，而不是一次产品发布。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/)

## Proton 上线隐私翻译，支持 75 种语言

Proton 推出 AI 翻译服务，支持 75 种语言的文本、图片和文档翻译，承诺不留存内容、不用于模型训练。

翻译是目前最成熟、也最商品化的 AI 能力，Proton 的差异化只能放在「隐私」这一侧——它原本就有邮箱、日历、网盘的信任积累，把翻译接进去，是把既有用户忠诚度导流到新功能上。这个路径能走，但它能换来的增长上限，取决于有多少人真的把「文档不留存」看作翻译工具的选择标准。

> 原文：[TechCrunch](https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/)

## 支付宝开「AI 福利社」，联合厂商发试用

支付宝上线「AI 福利社」，联合千问、Kimi、智谱、Tripo 等首批厂商，提供 AI 视频、编程、办公类产品的免费体验与首购优惠。

这是典型的渠道换获客：厂商拿到支付入口的曝光，支付宝拿到用户使用 AI 的第一个动作。对国内做 AI 应用的团队来说，这类「超级 App 里的 AI 专区」很可能会变成主要的用户来源，而它不仅意味着价格战，也意味着议价权在向渠道端移动。

> 原文：[雷锋网](https://www.leiphone.com/category/industrynews/okbKGz1j6Cj1iO3J.html)

智能体今天已经可以替你约人、写代码、买东西，但每一次成交与入口都在提醒：谁给的能力，谁定规矩。如果你做产品，你是准备成为那条被开放的目录，还是那个必须被经过的结账口？