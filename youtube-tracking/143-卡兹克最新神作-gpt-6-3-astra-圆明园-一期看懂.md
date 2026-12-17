# 卡兹克最新神作，gpt-6.3-astra + 圆明园， 一期看懂

- 原链接：https://www.youtube.com/watch?v=4WYPYPrvwgc
- 时间：2026-12-14
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

卡兹克用 GPT-6.3 Astra 烧 30 亿 token、跑 24 小时、参考 300 多份史料，在 Blender 里逐砖写代码建出 160 年前的圆明园，92 秒 4K 短片一帧没拍、也没用 AI 视频生成模型，一天内 X 上 72 万播放并登微博热搜第一。三少科技逐帧拆解并追问：同一模型为何自己测古罗马街道惨不忍睹、他却能建成圆明园——秘密在提示词最后一段的「毒舌评审团」子 agent 验收机制；同时指出视频与史实的一处矛盾，评审只管像不像实拍、不管历史对不对。

## 要点

- 细节考据：大水法「猎狗逐鹿」10 只铜狗、鹿角 8 道水柱，海晏堂十二生肖是水力钟、出入贤良/正大光明两块匾顺序都对，万方安和卍字楼 33 间房、福海 31 万平方米占全园水面四成；书房近看文字糊成一团是典型 AI 瑕疵
- 硬件极端：M5 Max 128GB+4TB SSD+家里 5080+云租两张 5090+Colab Pro 6000 与 L4 的六卡矩阵，因渲染节点太碎用不了渲染农场；同时还跑清明上河图汴京（15 亿 token）与流浪地球2太空电梯（14 亿）
- 关键机制：Astra 持续模式（Codex 里无穷符号，目前只有 24 小时一档）+提示词要求派多个独立子 agent 评审渲染片段、判断是实拍还是 CG 并说明理由，不合格就改了重渲、不过审不许结束；代码错软件会报错、画面丑没人报错，评审团补上审美反馈
- 30 亿 token 多数是反复读对话/代码/截图而非生成，按 API 价全输入 2.4 万美元、全缓存 1200 美元，实际账单未披露且作者用的是 500 美元订阅；交付的是完整 Blender 工程，可换机位、昼夜雪景、导入虚幻引擎，价值远超一条视频
- 争议：作者长文说 1860 年喷泉已因失修停喷、视频里却喷得正欢，因验收标准只问像不像实拍；此前至少 12 条圆明园复原视频、有人花 40 多小时 40 亿 token 仍像游戏，差距在评审眼光与叙事取舍；清华团队自 1999 年数字圆明园到 2017 年才精确复原约六成

## 全文转写稿

[00:00] Burn through 3 billion tokens and let AI run for 24 hours straight—what kind of
[00:04] Old Summer Palace from 160 years ago can it recreate?
[00:18] Not a single frame of this 92-second 4K short was filmed; according to the
[00:22] creator, no AI video generation models were used either. Instead, GPT-4 o-Astra
[00:26] wrote the code itself to build a 3D world brick by brick in Blender. The
[00:30] creator, Digital Life Kazek, gave Astra 24 hours to process 3 billion tokens,
[00:35] referencing over 300 historical documents in the process. Within a day
[00:39] of its release, the video hit 720,000 views on X. According to the creator, it
[00:43] even reached number one on the Weibo trending list. But after watching it, my
[00:47] first reaction wasn't awe—it was confusion. Just two days ago, I tested
[00:51] the same model in Blender, asking it to build an old Roman street, and this is
[00:55] what it delivered on the right. The sky was dim, and the walls looked
[00:58] like they were smeared with clay. Out of five models, it had the worst visuals
[01:02] for the exact same prompt. This puzzled me: same model, same software, so why
[01:06] did it fail for me but manage to build the Old Summer Palace for him? I combed
[01:10] through his long-form production notes and prompts from start to finish and
[01:13] found the secret to the gap hidden in the final paragraph of his prompt. And
[01:17] this trick isn't complicated; you can use it yourself when working with AI.
[01:21] But don't be too quick to deify it just yet.
[01:24] There’s an inconsistency hidden in this viral video that even the author missed
[01:28] , only to be caught by sharp-eyed netizens. Hello everyone, I’m Sanshao
[01:32] Technology. Today, we’ll go through these 92 seconds
[01:36] frame by frame to understand the details , and then break down exactly where
[01:40] those 24 hours and 3 billion tokens went . Finally, we’ll see why, out of at
[01:44] least 12 Old Summer Palace videos released before his, he was the one who
[01:47] managed to achieve that "real-life" look . The first scene as time rewinds is the
[01:51] Great Fountain of the Western-style buildings, featuring a bronze deer
[01:54] standing in the pool surrounded by bronze hounds spraying water at it. This
[01:58] motif is called "Hounds Chasing a Deer. " Historical records state there were 10
[02:01] bronze hounds, and eight jets of water would spray from the deer's antlers. The
[02:04] entire Western-style section was designed with input from European
[02:07] missionaries during the Qianlong era, with the main structure built from stone
[02:10] . The fire later primarily destroyed the wood, which is why almost none of the
[02:14] large wooden palaces remain, yet these stone structures in the Western-style
[02:17] section have survived to this day. The shot then cuts to the Haiyantang, home
[02:21] to the famous twelve zodiac animal heads . In their original form, they were
[02:25] bronze animal heads atop stone human bodies, all dressed in robes. The entire
[02:30] set of statues was essentially a hydraulic clock; each zodiac sign would
[02:33] spray water in turn as its hour arrived . At noon, all 12 would spray at the
[02:37] time. The rabbit and ox heads in this video have already returned to
[02:41] China. So far, seven of the 12 heads have been recovered, though the
[02:44] authenticity of the dragon head remains debated. The remaining four—the snake,
[02:48] goat, rooster, and dog—remain missing to this day. For the next two shots, I
[02:52] suggest pausing to take a look at the plaques on the doors. The camera first
[02:55] arrives at the Second Palace Gate of the Old Summer Palace, with the plaque
[02:58] reading "Chu Ru Xian Liang." Entering inside, the main hall displays the
[03:01] plaque "Zheng Da Guang Ming." This hall is equivalent to the Hall of Supreme
[03:04] Harmony in the Forbidden City, where the emperor once held court and received
[03:08] foreign envoys. It is impressive that the AI got both plaques correct, and the
[03:11] sequence of the two buildings is also accurate.
[03:14] The camera then cuts to a study. From a distance, the couch by the window, the
[03:18] huanghuali chairs, the blue-and-white porcelain, brushes, and stamped
[03:21] documents look almost like real footage in their lighting and texture, but get
[03:25] close to those pages, and you can’t make out most of the writing. This is a
[03:29] classic AI flaw. As for other issues in this study, we'll save that for later.
[03:34] Regarding this aerial shot, a commenter asked why the building is shaped like
[03:38] this. Is that just the AI improvising? Actually, it is not. This landscape is
[03:43] called Wanfang Anhe, commonly known as the "Swastika Building"; it is one of
[03:46] the 40 scenes of the Old Summer Palace, featuring 33 rooms connected in a zigzag
[03:50] over the water. In the final shot, the camera flies over the vast Fuhai Lake,
[03:54] where the islands in the center are Pengdao Yaotai. According to the Old
[03:58] Summer Palace’s official data, Fuhai Lake alone covers 310,000 square meters
[04:02] , and water accounts for 40%of the entire site. Construction began in 1707
[04:06] ; the garden was cultivated for over 150 years across six imperial reigns before
[04:10] being looted and burned by Anglo-French forces in 1860. Kazik wrote a sentence
[04:15] in his long post that really hits home. Our deepest visual memory of the Old
[04:19] impression is precisely of what it looked like after it was destroyed. How
[04:22] was he able to restore a garden that only exists as ruins to this state?
[04:27] Let's look at the hardware he used, which is truly extreme. He bought an M5
[04:31] Max with 128GB of RAM, an external 4TB SSD, combined with his home 5080
[04:36] graphics card, and rented two 5090s in the cloud, plus a Pro 6000 and an L4 on
[04:42] Colab. He calls this setup his " six-card rendering matrix." Some might
[04:46] ask, with such a massive rendering load , why not just use a render farm? He
[04:50] already explained that it's unusable because the rendering nodes GPT
[04:53] generates are just too fragmented. In another reply, he used a vivid analogy:
[04:57] an agent working is like a programmer submitting PRs; it hands over countless
[05:00] rendering previews during the iteration process, which are extremely scattered.
[05:04] Moreover, starting from 1 a.m. on Sunday , he actually had three projects running
[05:08] simultaneously. Besides the Old Summer Palace, which burned through 3 billion
[05:11] tokens and was the most expensive, there was Bianjing from the "Along the River
[05:14] During the Qingming Festival," costing 1.5 billion tokens, and the space
[05:16] elevator from "The Wandering Earth 2," costing 1.4 billion tokens. What allows
[05:19] the AI to stay focused on a task for several hours straight is Astral's new
[05:23] continuous mode. In the Codex interface , there is an infinity symbol next to
[05:27] the reasoning gear; you can enable it with a single click. So, why 24 hours? I
[05:31] checked the official API documentation, and this mode currently has only one
[05:35] optional value: 24 hours. Kazike said he ran it for nearly 24 hours, and feeling
[05:39] it was good enough, he decided to share it with everyone. However, simply
[05:43] extending the hardware runtime doesn't fully explain why the visuals look so
[05:46] realistic. The real secret lies hidden in his prompts. The first half of the
[05:50] prompt is actually quite standard, requesting a full Blender reconstruction
[05:54] of the Old Summer Palace before its destruction in 1860, achieving
[05:57] photorealism while gathering as many documents, blueprints, maps, and
[06:00] paintings as possible to ensure historical accuracy without any errors.
[06:04] Finally, it asks for a one-and-a-half-minute Sora slow-panning
[06:07] video, starting with a sense of time travel moving backward from the present
[06:11] ; the truly decisive part is what follows. It requires Astra to launch
[06:14] multiple independent sub-agents and distribute the rendered video clips for
[06:17] them to review. They must judge whether it is real photography or computer
[06:21] rendering and state their reasons; then , it modifies, re-renders, and resubmits
[06:25] based on this feedback until even the sub-agents can hardly tell the
[06:28] difference, with no permission to end the task until it passes. Seeing this, I
[06:32] immediately understood why that ancient Roman street project of mine failed the
[06:36] other day. Back then, I was using X-Pirate, not continuous mode, and it
[06:39] turned in its work after just one hour and seven minutes. My conclusion at the
[06:43] time was that it could spot when things were wrong, but it couldn't tell when
[06:46] things looked ugly. The reason is simple : if the code is wrong, the software
[06:49] throws an error, and it can fix itself following that error, but if the sky is
[06:52] too dark or the walls look like mud, the software won't report an error; as long
[06:56] as no one tells it the image is ugly, it assumes the task is complete. Kazick’s
[07:00] prompt acts as a bridge, acting like a panel of sharp-tongued critics who
[07:03] scrutinize every frame for errors. If the AI produces something that looks
[07:08] obviously digital, it’s forced to tear it down and start over.
[07:12] So, I believe the biggest takeaway isn't burning 3 billion tokens or using six
[07:16] high-end GPUs, but the collaborative workflow itself. Separate the AI that
[07:20] does the work from the AI that audits it , and make sure the audit criteria are
[07:24] specific enough to judge quality instantly. If you ask if it looks "good
[07:28] ," the AI struggles, but if you ask if it looks like a real photo, it will
[07:31] pinpoint the flaws. Moreover, this code-based modeling approach is
[07:34] fundamentally different from generating video directly with AI. According to
[07:38] Kazick, this 92-second video is just a byproduct.
[07:43] Astra delivered a complete Blender project, meaning camera angles can
[07:47] change, the Old Summer Palace can transition from day to night or snowfall
[07:50] , or be imported into Unreal Engine as an interactive environment.
[07:56] In his own words, generating a single video clip versus an entire world that
[08:00] can produce infinite footage—the value difference is orders of magnitude.
[08:05] Recently, users tried feeding the whole video into the Runway Gen-1 model to
[08:09] stylize it, and the lighting does look more cinematic.
[08:14] But as they admitted, video models suffer from inconsistency.
[08:18] With a 3D world built from code, the architecture remains fixed regardless of
[08:22] the camera angle. Now, let’s address the most debated
[08:26] topic in the comments: the 3 billion tokens. Some argue the model only writes
[08:31] dozens of tokens per second, so burning 3 billion in 24 hours seems impossible,
[08:36] even at 33 tokens per second. That confuses reading with writing.
[08:41] The bulk of token consumption isn't what the model generates, but what it
[08:45] repeatedly reads.
[08:49] Every time the agent takes a step, it re-reads the conversation, code, and
[08:53] screenshots, with multiple sub-agents also processing the data, totaling over
[08:57] 30,000 tokens read per second.
[09:01] So, what does this 3 billion token usage cost in real terms? Based on public API
[09:06] pricing, input costs $ 8 per million tokens, cached hits are $ 0.40, and
[09:10] output is $ 40 per million. If the 3 billion tokens were all standard inputs
[09:15] , it would cost $ 24,000, or $ 1,200 if all were cached. The actual bill depends
[09:20] on the cache hit rate and output volume , but the author hasn't disclosed the
[09:24] figures. Besides, he usually uses the subscription plan, not the pay-as-you-go
[09:29] API. On the day Astra launched, he mentioned he bought the $ 500
[09:32] subscription and only used 15%of the quota for his initial tests. Of course,
[09:37] this calculation doesn't include the cost of that six-GPU rendering rig.
[09:40] Actually, using AI to restore Yuanmingyuan isn't unique to Kazk. On
[09:45] the day the new model launched, people were already posting about it on X. We
[09:49] counted at least 12 similar restoration videos released earlier; the most
[09:53] popular one came out on launch day, running 7 minutes with over 70,000 views
[09:58] . The next day, that creator released a
[10:01] second version, adding commentary and subtitles, even fixing the plaques after
[10:05] consulting with experts. Yet, when Kazk’s version dropped, that
[10:09] creator remarked that even after working on it all weekend, his version still
[10:13] fell short. In terms of time and computing power,
[10:17] others went even further. After his video, another creator spent
[10:22] 40+ hours, burned 4 billion tokens, used 22 aerial angles, and planted 40,000
[10:27] trees. Three months earlier, someone else tried
[10:31] this with the previous GPT-6 Extra, using just one prompt to run a 20-hour
[10:35] render of the Garden of Perfect Brightness. The output back then looked
[10:39] more like an architectural model. Putting these versions side by side, the
[10:43] differences are obvious. The others were more comprehensive, but
[10:47] looked like a video game, whereas Kazk picked a few select spots that look like
[10:51] they were filmed by a real camera operator.
[10:54] Since others spent more tokens, it proves the gap isn't just about
[10:58] computing power. I see two main differences: those picky
[11:01] , critical eyes mentioned earlier, and the choices made in the content. It’s
[11:06] only 92 seconds long, focusing on a few select spots, bookended by a
[11:10] reverse-motion intro from the ruins. As one commenter said, no matter how strong
[11:14] the technology is, without this narrative, it’s just a demo. Now, let’s
[11:18] talk about that contradiction mentioned at the beginning. Kazick specifically
[11:21] cited an example in his long-form article, noting that during his research
[11:25] , he found the fountains had actually stopped flowing by 1860 due to disrepair
[11:29] , meaning they shouldn't have been spraying water that year. However,
[11:32] netizens in the comments pointed out a discrepancy: while his article claimed
[11:36] they weren't spraying, his video clearly showed the Grand Waterworks and the
[11:39] fountain in full flow. Since the prompt explicitly emphasized avoiding
[11:42] any historical inaccuracies, why didn't the article and the final video match up
[11:45] ? Another netizen hit the nail on the head: the agent’s acceptance criteria
[11:49] focused on whether it looked like real footage, not whether the Old Summer
[11:52] Palace actually looked like that back then. Following that logic, the judges
[11:55] were only responsible for determining if the visuals looked authentic, and a
[11:58] fountain spraying water is, naturally, more visually convincing. In other words
[12:02] , those sharp-tongued judges helped him spot the flaws in aesthetics but not the
[12:06] historical errors; furthermore, the more realistic the footage, the harder it is
[12:09] to spot the hidden issues. Additionally , some netizens questioned the scope of
[12:13] the restoration, feeling that only the Western-style buildings were truly
[12:16] reconstructed effectively. Take the study room we saw earlier, for example;
[12:20] the interior furnishings were essentially left to the imagination. A
[12:23] netizen working in game art suggested that such restoration shorts should
[12:26] include a source list, clearly marking which historical materials were
[12:29] referenced for each building and which parts were merely speculative. Actually
[12:32] , someone has already done exactly that . On the day Extra was released, a
[12:36] netizen spent only 43 minutes recreating the Haiyantang 12 Zodiac fountain.
[12:40] Looking at the visuals, you can tell it’s computer-generated, and the texture
[12:44] is far inferior to Kazick's. But this video displays the original copperplate
[12:47] engravings side-by-side for comparison, even labeling on screen how the 12
[12:51] Zodiac figures were arranged and which parts were based on documentation versus
[12:55] estimation. So you see, making footage look realistic and grounding historical
[12:58] research in facts are two entirely different skill sets. Faced with these
[13:02] discussions, Kazick’s own attitude is quite candid. In his article, he admits
[13:06] his professional expertise is far from sufficient and that he lacks the ability
[13:09] to debate what is right or wrong. He noted this was merely an attempt to
[13:11] offer a starting point for the experts to chime in. After reflecting on this
[13:14] debate surrounding the Old Summer Palace , I suddenly recalled a different set of
[13:17] figures. A team from Tsinghua University began working on a digital Old Summer
[13:20] Palace in 1999, and by 2017, they had precisely restored about 60%of the
[13:23] entire park's scenery. That was the result of scholars spending over a
[13:26] decade carefully reconstructing it brick by brick, based on historical records.
[13:29] The 24 hours of work AI produced certainly can’t replace those dozen
[13:32] years, but what if we change our approach—giving the research accumulated
[13:35] over those years to the AI, while assigning a judge to cross-reference
[13:38] historical records and correct its errors? At the end of his lengthy post,
[13:41] Kazik muses that perhaps in the future, we can use this method to see Chang’an
[13:45] during the peak Tang Dynasty, Xianyang in the Qin Dynasty, or even the lost
[13:48] scrolls of the Library of Alexandria. In the past, our generation’s memory of the
[13:52] collective is limited to those few remaining stones, but now, we at
[13:56] least have a version that we can walk into and explore. Even if the details
[13:59] aren't perfectly accurate, it still allows us to see, for the first time,
[14:03] exactly what was consumed by that fire over 160 years ago in such a vivid way.
[14:06] So, what about you, watching behind the screen? If you could have AI reconstruct
[14:10] a place that has vanished, where would you most want to see with your own eyes
[14:13] ? Feel free to share your thoughts in the comments section. I’m Shanshao Tech
[14:16] , and I’ll see you in the next video.
