# The Week in AI — November 27, 2026

- 原链接：https://www.youtube.com/watch?v=5iC7EgIYzIQ
- 时间：2026-12-01
- 分类：科技前沿
- 板块：每日 YouTube 推送

## 概括

本周 AI 五件大事：一、Anthropic 数学家用 Claude 花约 6 周做出黎曼猜想证明，11 月 21 日 Lean 团队与 Mathlib 维护者联合声明认证陈述与证明的形式化验证通过（不等于数学界已消化）；二、亚马逊签约收购以色列 AI 公司 Decart 的算力优化技术，据报约 75 亿美元，买的是优化软件和团队而非视频模型，交易尚未完成；三、GitHub Copilot 11 月 16 日下架 Claude Opus 4.8、Opus 5 和 GPT-5.6 Terra，提醒别把身家押在别人工具里的某个模型上；四、LangChain 以 30 亿美元估值融资 3 亿美元，做 AI 智能体的治理基建；五、四家非营利组织起诉五家 AI 公司，要求法院叫停超出当前最前沿的开发。结论：AI 能力确实比一年前强得多，进步速度本身也正在引发正当的担忧。

推送日期：2026-12-01 第 2 条

## 要点

- 黎曼猜想证明：Claude 辅助、约 6 周完成，Lean 形式化验证已通过，数学界消化还需时间
- 亚马逊约 75 亿美元收购 Decart 算力优化技术，买的是降成本的能力，不是视频模型
- GitHub Copilot 下架三款模型：Opus 4.8、Opus 5、GPT-5.6 Terra，替代品为 Opus 5.5、GPT-6.1 Soul / GPT-6 Luna
- LangChain 融资 3 亿美元（估值 30 亿），做智能体治理工具层
- 四家非营利组织起诉五家 AI 公司，要求冻结在当前最前沿水平；暂停与否的争论是未来几年的核心议题

## 全文转写稿

0:00 Five stories. A mathematician's proof of the Riemann
0:03 hypothesis built with Claude has now been certified in Lean.
0:10 Amazon signed an agreement to buy Descartes' AI optimization technology,
0:14 reportedly around $7.5 [music] billion.
0:18 GitHub Copilot deprecated three major models with a couple of exceptions.
0:25 LangChain [music] raised $300 million, and four nonprofits are asking a
0:31 California court to halt development past today's frontier models. [music]
0:37 Let's go. Story one. Claude and the Riemann hypothesis.
0:43 Levent Alpug, a mathematician at Anthropic and formerly a junior fellow
0:48 at Harvard, released a proof of the Riemann hypothesis on November 20th.
0:54 He describes about six weeks [music] of work with Claude.
0:58 The hypothesis had been an unsolved problem for 167
1:02 years. What he published [music] was a
1:05 four-page announcement. The proof itself is a Lean library
1:09 [music] of roughly 17 million lines. Lean is a formal verification language.
1:15 On November 21st, [music] the Lean FRO and the mathlib maintainers published a
1:21 joint statement certifying that both the statement and the proof are correct.
1:26 That is a formal verification result from the people who maintain the
1:31 tooling. Their statement says the
1:34 machine-checkable proof [music] and its formulation of the hypothesis are
1:38 correct. It does not settle how the mathematical
1:42 community reads, [music] absorbs, and builds on the argument,
1:46 and that part takes time. But what Alpug described, six weeks of
1:51 iterative reasoning with an AI as a research partner, [music]
1:54 is itself significant. Monday's video has the full breakdown,
1:59 including what formal certification does and does not settle. Story two.
2:05 Amazon signed an agreement to buy Descartes' optimization technology.
2:10 Descartes is an Israeli AI startup. The agreement covers the Descartes
2:15 optimization stack, proprietary software for getting more performance out of AI
2:20 hardware. Descartes' researchers and engineers are
2:24 joining Amazon to work on foundation models and custom silicon.
2:29 Bloomberg reported the price [music] at roughly $7.5 billion.
2:34 Amazon did [music] not disclose a figure, and Descartes' models are not
2:38 part of the transaction. This matters for two reasons. First, the target is
2:43 compute efficiency, not a video model catalog.
2:47 The whole value of an optimization stack is getting more out of the hardware you
2:51 already run on, which is a cost story rather than
2:54 [music] a capability land grab. Second,
2:58 Amazon is not starting from nothing [music] here.
3:01 It already has its own Nova models and its own training silicon, [music]
3:05 InTrainium. What this adds is people and software
3:09 pointed at the cost side, [music] which is a different kind of bet than
3:13 buying a frontier model. The deal has not closed. It is a signed agreement
3:17 [music] subject to customary closing conditions
3:20 including regulatory clearance. Read it as a bet on cheaper compute, not
3:27 on who owns the next video model. If you're finding this useful,
3:31 hit subscribe. Real AI breakdowns every [music] Monday,
3:35 Wednesday, and Friday. Free, and you can unsubscribe anytime.
3:41 Story three. GitHub Copilot deprecated three major [music] models.
3:47 On November 16th, GitHub Copilot deprecated Claude Opus [music] 4.8,
3:52 Claude Opus 5, and GPT 5.6 [music] Terra across most Copilot experiences.
3:59 There are two exceptions worth knowing. Opus 4.8 is still available to
4:04 individual co-pilot subscribers on annual plans.
4:07 And Opus 5 is gone from the model picker, but remains authorized at
4:12 runtime as a refusal fallback. The recommended [music] alternatives are
4:16 Claude Opus 5.5 for both Claude models [music] and either GPT 6.1 Soul or GPT 6
4:24 Luna for Terra. Separately, Claude Fable 5.2 [music]
4:28 became available in co-pilot on November 9th and Gemini 4 Carbon on November
4:33 [music] 10th. Those are co-pilot availability dates,
4:36 not model launches. A few things to notice here. Two models from the same
4:41 lab came out of most co-pilot experiences in the same update and a
4:46 third from another lab went with them. GitHub posted advance notice on October
4:51 15th and the deprecation took effect on November 16th. So there was a month of
4:56 runway. The practical [music] point stands
4:58 anyway. If you are building on a specific model inside somebody else's
5:03 tool, [music] your access depends on that tool's provider as well as the
5:07 model lab. Read the change log and have a fallback
5:11 ready. Also from GitHub in the November 16th roundup covering the week of
5:15 November 9th. VS Code 1.146 added an agent's inbox, a session view
5:22 that works across workspaces, and an experimental compare models tool that
5:27 lets an agent run model comparisons on your own code. Story four.
5:31 LangChain raised $300 million at a $3 [music] billion valuation,
5:37 announced on November 13th. The Series C was led by Capital G,
5:42 Google's [music] Growth Equity Fund. LangChain says more than 7,000
5:46 organizations rely on LangSmith, its observability and [music] evaluation
5:51 platform, and names Workday among them. Those figures are [music] company
5:55 reported and haven't been independently verified. The LangSmith tool gateway
6:00 went into public beta on November 19th. It centralizes credentials, identity,
6:05 and access policies for routed tool calls. Let's approval policies ask the
6:10 user to confirm a sensitive tool call in their MCP client before it runs, [music]
6:15 and give security teams traces they can audit.
6:18 That's governance infrastructure for agent systems,
6:21 the same category [music] that Microsoft Foundry and Replit Missions are
6:25 addressing from their own angles. [music]
6:28 $300 million is a large Series C. It reflects [music] how much enterprise
6:33 demand there is for the tooling layer of AI,
6:36 the infrastructure [music] that sits between foundation models and production
6:40 applications. LangChain isn't building a model. It's building the scaffolding
6:45 that makes models useful in real systems. Story five.
6:49 A coalition of nonprofits is trying to stop Frontier AI development in court.
6:55 On November 12th, four nonprofits [music] filed suit in San Francisco
6:59 Superior Court, a California state court, against Anthropic, Google, Meta,
7:05 OpenAI, [music] and SpaceX's AI unit, SpaceX SI. They
7:10 are asking the court to [music] bar those companies from developing or
7:13 deploying AI systems more capable than their current leading models.
7:18 Not a ban on AI in general, a line drawn at today's frontier.
7:24 The complaint raises bioweapons risk, cyber attack risk, and systems that
7:28 improve themselves. Those are the plaintiff's allegations
7:32 and the plaintiff's request. A complaint is a claim to be tested, not
7:37 a conclusion. How a court handles a request that broad is an open question.
7:42 But the case is worth watching for two [music] reasons.
7:45 First, it's a signal of where organized opposition [music] to Frontier AI is
7:50 heading, from regulatory lobbying toward direct legal action.
7:55 Second, the plaintiffs are [music] nonprofits rather than competitors or
7:59 governments, which gives the case a different character than typical tech
8:03 litigation. At the New York Times Deal Book Summit on November 18th, reported
8:07 on November 24th. Dan Hendricks called for an indefinite
8:12 pause on the largest frontier training runs.
8:15 Max Hodak, [music] on the same panel, argued that actually enforcing a ban
8:19 like that would require [music] an exhaustive surveillance state over the
8:22 internet. That exchange, pause versus the cost of
8:26 enforcing a pause, is, [music] in my read, the argument the policy debate
8:31 keeps circling back to. Here's the week's thesis.
8:34 Levant Alpege released [music] a Riemann proof built over what he describes as
8:39 about six weeks of work with Claude, and the Lean community certified the
8:43 statement and the proof the next day. Amazon signed an agreement for
8:48 Descartes' optimization technology, with Descartes' team joining Amazon at a
8:53 price reported around $7.5 billion. GitHub Copilot deprecated three models
8:59 across most of its surfaces, with narrow exceptions, [music]
9:02 after a month of notice. LangChain raised $300 million
9:08 and put [music] a tool governance layer into public beta.
9:11 And four nonprofits [music] are asking a California court to stop five named
9:16 companies from going past their current leading models. The pattern,
9:20 a formally verified proof of a 167-year-old
9:24 problem done with an AI in the loop. A multibillion-dollar bet on making the
9:30 compute underneath it cheaper. A developer tool clearing models out of
9:34 its picker [music] a month after posting notice. Governance tooling raising at a
9:39 $3 billion valuation. [music] And a lawsuit asking a court to stop five
9:44 named companies from building anything [music] more advanced than their current
9:48 leading models. Both things can be true. AI is genuinely capable of things it
9:53 couldn't do a year ago, and the speed [music] of that progress
9:57 is producing legitimate concern. The debate over what to do about that is
10:02 the defining story of the next few years. Happy Thanksgiving. See you
10:06 Monday.
