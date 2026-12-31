# Tech News Today (Dec 12, 2026): TIME Picks Amodei, Getty Loses, Unsafe AI GPU Code

- 原链接：https://www.youtube.com/watch?v=Cchhogm4lFc
- 时间：2026-12-13
- 分类：科技前沿
- 板块：每日 YouTube 推送

## 概括

4 分钟速览 12 月 12 日 6 条科技新闻：TIME 把 Anthropic CEO Dario Amodei 选为 2026 年度人物；Getty Images 在英国对 Stability AI 的上诉败诉；Nvidia 研究发现通过测试的 AI 写 CUDA 内核里 5.9% 有内存安全漏洞；Google 推出 Gemini Transcribe 1，支持 93 种语言、词错误率 2.2%；Black Forest Labs 收购苏黎世 mimic robotics；美国对华芯片限制因众议院否决国防法案相关规则而停滞。

推送日期：2026-12-13 第 2 条

## 要点

- TIME 2026 年度人物：Dario Amodei
- Getty 对 Stability AI 英国上诉败诉
- AI 写 CUDA 内核 5.9% 有内存安全漏洞（Nvidia 研究）
- Gemini Transcribe 1：93 种语言、词错误率 2.2%
- FLUX 母公司收购 mimic robotics；美对华芯片限制停滞

## 全文转写稿

[0:00.32] For the first time, time person of the
[0:02.08] year is the boss of an AI lab [music]
[0:04.08] alone.
[0:05.44] >> Wait, which one?
[0:06.88] >> You'll see. Plus, Getty loses to stable
[0:09.04] diffusion and AI written GPU code that
[0:11.76] quietly breaks. [music]
[0:13.92] So, here's the story. On Thursday, Time
[0:16.32] named anthropic CEO Daario Amodai, its
[0:19.36] 2026 [music]
[0:20.24] person of the year. He's 43, a San
[0:23.52] Francisco native and once ran research
[0:25.68] at Open AI. [music]
[0:27.68] Last year, Time honored a whole group
[0:29.44] the architects of AI. This year, just
[0:31.68] him. [music]
[0:32.80] >> Why him though?
[0:34.24] >> Time editor called him the author of
[0:36.08] this dizzying moment. He builds AI while
[0:38.56] warning about its risks. [music]
[0:40.72] An anthropic went public on November
[0:42.96] 19th. Its stock is up nearly 24% since.
[0:46.51] [music]
[0:47.20] Why it matters for you? Time says it's
[0:49.04] about influence, not an endorsement. AI
[0:51.44] labs are now shaping the year. [music]
[0:54.32] Next, a big court win for AI image
[0:56.40] makers.
[0:57.52] Getty Images lost its appeal against
[0:59.68] Stability AI at the Court of Appeal in
[1:02.08] London. [music]
[1:03.12] >> But it trained on Getty's photos, right?
[1:05.76] >> Getty dropped that training claim back
[1:07.68] in 2025. It couldn't show the training
[1:10.24] happened in the UK. What was left is the
[1:13.28] model itself a copy. The judges said no,
[1:15.68] it stores none of the photos. [music]
[1:18.08] Why it matters? In the UK, sharing model
[1:20.40] weights isn't copying, but whether
[1:22.16] training needs a license is still open,
[1:24.24] and Getty's US case goes on.
[1:26.46] >> [music]
[1:27.68] >> Now, one for developers, and it's a
[1:29.44] little scary. Nvidia researchers had
[1:32.08] eight AI models write CUDA kernels,
[1:34.32] [music] the code that runs on GPUs.
[1:37.52] Of 2,876
[1:39.44] kernels that passed [music] the tests,
[1:41.28] 5.9% had real memory bugs.
[1:45.12] Reading passed a buffer reading memory
[1:47.04] nobody wrote threads colliding. [music]
[1:49.44] >> How do tests miss that? 86 of them broke
[1:52.56] only on inputs the tests never tried,
[1:54.88] like a [music] bridge tested with bikes,
[1:56.72] never trucks. Even a production
[1:59.20] framework's 12 best kernels had two bad
[2:01.52] ones. Why it matters telling the model
[2:04.24] the exact sizes to handle cut those
[2:06.48] hidden bugs from 2.7 to 1.1%. [music] Be
[2:10.24] specific.
[2:12.24] Now, speech to text, Google released two
[2:14.80] new models, Gemini transcribe 1 and
[2:17.28] transcribe Live One for real time.
[2:19.52] [music]
[2:20.24] The batch model handles 93 languages and
[2:22.96] recordings up to 8 hours. [music]
[2:25.28] It can tell apart up to eight speakers
[2:27.20] on clips under 50 minutes.
[2:29.52] >> Is it actually accurate?
[2:31.44] >> Google says its word error rate is 2.2%
[2:34.64] down from 2.6 and it's about 30% faster.
[2:38.51] [music]
[2:39.28] Why it matters? If you build meeting
[2:40.96] notes or podcast tools, it's in the
[2:42.96] Gemini API today. You can even add up to
[2:45.84] a,000 custom terms. [music]
[2:48.64] Next, the company behind the Flux image
[2:50.72] models is going physical. Black Forest
[2:53.52] Labs bought Mimic Robotics, a Zurich
[2:55.84] startup spun out of ETHZurich. [music]
[2:58.96] More than 60 people join, including
[3:01.12] engineers from Google Deep Mind and
[3:03.12] Tesla Optimus. [music]
[3:05.04] >> Image AI to robots. Why
[3:07.52] >> their robots learn from video? A model
[3:09.76] called Flux Mimic already runs robots
[3:12.00] tested and deployed at Audi. [music]
[3:14.72] Why it matters? Models that understand
[3:16.72] video are becoming robot brains. The
[3:19.04] price wasn't disclosed. [music]
[3:21.52] Last one from Washington. On Thursday,
[3:24.24] the House voted down the rule needed to
[3:26.32] debate the big defense bill [music]
[3:28.40] 197 to 224.
[3:31.28] 14 Republicans joined Democrats to block
[3:33.76] it.
[3:34.72] >> What's that got to [music] do with
[3:35.84] chips?
[3:36.72] >> That bill carries new limits on AI
[3:38.80] chips, chipmaking tools, and remote
[3:40.88] compute access for China. Now they're
[3:43.20] stuck with it. [music]
[3:44.72] Why it matters who gets the best AI
[3:46.88] chips is still undecided. Watch this one
[3:49.28] next week. [music]
[3:50.96] So today's takeaway AI is winning awards
[3:53.76] and court cases, but its code still
[3:55.84] needs your review. [music] Was time
[3:58.00] right to pick an AI boss? Yes or no in
[4:00.24] the comments. Every story with source
[4:02.88] links is at leapcast.com/news.
[4:05.63] [music] Subscribe and I'll see you
[4:07.36] tomorrow.
