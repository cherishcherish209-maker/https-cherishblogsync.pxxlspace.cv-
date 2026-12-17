# gpt-6.3-astra， 最实用的功能，开启全自动剪辑新时代

- 原链接：https://www.youtube.com/watch?v=RKFen-AXuQ0
- 时间：2026-12-14
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

三少科技实测让 GPT-6.3 Astra（ChatGPT 桌面版 Codex 模式、extra high 推理加电脑插件）全自动剪一条 1 分 53 秒、含 13 处口误/重复/长停顿的口播素材：只给一句指令，要求它看懂后进剪映（CapCut）用鼠标键盘剪辑、导出 1080p 并保留可编辑草稿，不许用 FFmpeg 后台硬切。结果 39 分钟导出 29 秒成片，13 处全清、11 个切点都落在呼吸间隙、没切掉一个音节，还靠看屏幕文字纠正了剪映把 OpenAI developers 误听成 David Robert 的错误；但真正看懂视频只花不到 3 分钟，其余时间耗在拖拽素材上时间线反复失败、远程连接卡顿上。结论是理解能力已像剪辑师、软件操作还很笨拙，现阶段适合把口播素材丢给它做初剪、自己回来微调，但成本不低，吃掉约半个 5 小时 Plus 额度、约 9% 周额度。

## 要点

- 测试素材 1 分 53 秒，同一句说四遍、含口误重启清嗓长停顿共 13 处需剪，最难的末句 OpenAI developers 被拆成三段、中间隔数秒静默，按停顿乱剪易误删。
- 理解极快：约 2 分 42 秒给出精确剪辑方案（保留 12 段、删 13 段、预估 29 秒），会看波形找呼吸点、不确定处回看高清画面；两次独立会话的切点最多差 2 帧。
- 操作拉胯：素材拖不上时间线耗了约 20 分钟，试了双击、复制粘贴、查快捷键、网上搜教程，连接还卡了 3 次等了近一刻钟；最后在剪映全局设置里打开默认关闭的导入功能，手写一个极短 FCPXML 工程文件才把素材放上主轨，事后还把设置关回去。
- 上轨后剪得专业：从最后一句往前倒着剪避免时间码位移，每刀留备注，删 13 段加检查只用 4 分钟，导出后还自己通听成片核对 29 秒无残留重复，并留下可随时改的剪映草稿。
- 使用建议：发指令前就开好完全访问模式、授权框一弹立刻点允许（第一次中途切换导致超时、授权失效整轮重跑）；现阶段最实用的用法是丢给它做口播初剪，影视解说/混剪/多机位粗剪只是展望、尚未实测，下期拟与剪映自带口播自动剪同素材对比。

## 全文转写稿

[YouTube 自动字幕（英文原轨）整理，专有名词可能有误听，如 Astra 被识别为 Extra、Astra/Aster 等]

What’s the most torturous part of being a YouTuber or a content creator? It’s definitely editing talking-head videos. When we record, stumbling over words, slip-ups, and long pauses are just part of the routine. Sometimes, you have to record the same sentence four or five times. Facing a pile of raw footage afterward, sitting at the computer listening segment by segment and cutting it piece by piece, can drive you crazy.

GPT-6.3 Extra was released recently, and I think it’s an absolute game-changer. It truly bridges native audio understanding with "computer use," which is the ability to operate a computer. Simply put, AI now doesn't just have eyes and ears to see videos and understand speech; it has hands to operate editing software for you. To test how powerful it is, I just recorded a messy 1-minute and 53-second clip, saying the same sentence four times, with slips, restarts, throat clearing, and long pauses—thirteen spots needed editing. This time, I didn’t make a single cut; I just threw the video at GPT-6.3 Extra and gave one instruction: watch it, listen to it, and once you understand, go into Jianying and edit it for me.

39 minutes later, a 29-second final cut was exported in Jianying. The official claim is that it’s better at understanding needs, following instructions, and interpreting workflows, with native support for audio and video input. It kept my script exactly as requested, cleaned up all 13 spots, placed all 11 edit points in the gaps for breathing, and didn't chop off a single syllable. What’s even better is that it correctly identified English words that Jianying’s own speech recognition got wrong, just by "watching" the screen. But don't go shouting that editors are out of a job just yet.

In those 39 minutes, it spent less than three minutes actually " watching" the video; the rest was spent stuck on tasks that a complete Jianying beginner could do with their eyes closed. Hello everyone, I’m San Shao Tech. Today, we’re breaking down these 39 minutes to see how AI actually edits videos. Can we, as video creators, actually use this right now? Without further ado, let’s get started.

First, listen to how messy the prompt I gave it was. Fol-fol- Fol- Following following instructions. This is the verbatim transcript of the original footage, not a single word changed. It's about the news of the GPT -6.3 Astra release. My recording was a complete disaster, with sentences starting three times and mistakes requiring four or five retakes throughout.

The trickiest part is the final sentence, "OpenAI developers." I stumbled in the middle, forcing myself to say it in three parts with several seconds of silence between each. If you just cut based on pauses, it’s easy to mistake them for filler and delete them. To cut it correctly, the AI must truly understand it. Only when these three words are connected do they form a complete sentence. I ran this in the Codex mode of the ChatGPT desktop version.

With GPT-6.3 Astra reasoning set to "extra high" and the computer plugin enabled. I set strict rules for it. First, use built-in capabilities to watch and listen to the video. Distinguish between what should be kept and what is a slip of the tongue. Second, it must use CapCut Pro for Mac, honestly using the mouse and keyboard to edit—no coding allowed.

No taking the easy way out by force-cutting in the background with FFmpeg. Because as content creators, we ultimately need to keep the CapCut draft for packaging and fine-tuning. Third, export in 1080p after editing; don’t stop to ask me anything in between. Once the prompt was sent, its speed of understanding really shocked me. It first initiated its proprietary video understanding tool, listening to the full audio while glancing at the screen every seven or eight seconds.

To pinpoint my breathing, it even mapped the audio into a waveform, clearly seeing where I started speaking and where I caught my breath. When it encountered uncertain spots, it would rewind to check the high-definition visuals again. Then came the highlight. How easy is it to mess up by relying solely on audio? I ran the original clip through CapCut’s built-in speech-to-text.

CapCut mistakenly transcribed "OpenAI developers" as "David Robert." It wrote "Astra" as "ostra." But GPT-6.3 Astra didn't miss a beat. Because while I was recording, the news article was open on my screen, showing the text "OpenAI developers." It listened to my voice while cross-referencing the text on screen, confirming that the words I sputtered out in three parts were actually the same sentence. From sending the prompt to producing a truly precise editing plan. Which 12 segments to keep, which 13 to delete, with an estimated runtime of 29 seconds. It only took two minutes and 42 seconds in total.

There’s one more detail that shows it wasn’t just guessing. I actually ran this test twice. They were two completely independent chat sessions. The cut points in the two editing plans differed by at most two frames. As for why the first run didn't finish, I'll explain later.

It’s lightning fast. But then, when it moved to take action in CapCut, the drama began. It smoothly imported the video into the CapCut media library. The next step was dragging the footage onto the timeline. We usually just drag and drop with a mouse, right?

It tried dragging it over, but it didn't stick; it tried another spot, but still nothing. For the next 20 minutes or so, I just watched from the screen as it tried every trick it could think of. Double-clicking the footage, copy-pasting, checking shortcuts, even searching online for how to add clips to the timeline in CapCut. In the middle, CapCut’s auto-captioning even misidentified "Aster" as "Oscar." It ignored those subtitles, sticking firmly to the timecodes it had determined itself. Plus, throughout the whole process, the remote control connection lagged three times.

Just sitting there waiting took up nearly a quarter of an hour. Just when I thought it was going to crash, it actually found a backdoor. In CapCut’s global settings, it dug up an import feature that was turned off by default. It turned this setting on, then hand-wrote a very short FCPXML project file. It only contained the raw footage, uncut, but by using this project file, it successfully placed the entire clip perfectly onto the main timeline.

After finishing the edit, it even turned the setting back off for me. Strictly speaking, it did write a bit of code for this part. But the code only did one thing: putting the video onto the timeline. The actual editing wasn't done by code at all. Does this count as cheating?

Let me know what you think in the comments. Once the footage was on the timeline, the actual editing was surprisingly fast. It used a very seasoned technique, starting from the last sentence and working backward. Anyone who edits video will immediately understand why. If you edit from start to finish, deleting each segment shifts all subsequent timestamps, ruining the carefully calculated timecodes.

It’s like tearing pages out of a book from the back; the page numbers in the front never change. For every cut, it left notes for itself, like keeping the full gospel, maintaining a buffer at the end, cutting nearly four seconds of silence between " OpenAI" and "developers"—deleting 13 segments and checking them took only four minutes in total. Exporting the 1080P final product took just a few seconds. It didn't stop there; it used its own tools to listen to the final product from start to finish, confirming it was exactly 29 seconds with no remaining repeats or throat-clearing, before officially calling it done. It even left me a draft in CapCut that I can edit at any time.

It said the edit was clean, and I verified it myself. This is the original script before editing, with every part it actually cut crossed out segment by segment. What remains is the post-edit script. I fed the final product back into CapCut for recognition, and not a single word was added or missing. I checked the volume on those 11 cuts, and they all landed perfectly in the silent pauses.

The tightest cut was between "OpenAI" and "developers." It waited until the final syllable of "AI" completely faded out before making the cut. Listen to this edited sentence; in the original footage, it was stumbled through in three separate takes. Shortly after, OpenAI developers released their development guides for audio and video understanding. I mentioned running it twice, but the first attempt was actually a disaster. It finished watching and listening in two minutes, but as soon as it tried to operate CapCut, the computer control froze.

I waited for 12 minutes. I switched to full-access mode halfway through, and only then did the approval prompt pop up. I clicked to allow the session, but the connection on the other end had already timed out. After that, every time it touched CapCut, it reported a lack of authorization, so I had to start a new chat and run it all over again. Alright, back to the question everyone cares about: for those of us making videos or YouTube content, can we actually use this now?

First, the cost: running it isn't cheap, nor is it fast. It took 39 minutes to edit a two-minute talking head video, and it used up half of my five-hour Plus member quota. That's 9%of the weekly quota. An experienced editor could do it in just a few minutes. If you want to try it, remember two things.

Set your full-access mode before sending instructions; don't switch halfway through. As soon as the approval box pops up, click allow immediately; don't make it wait. But never underestimate the significance of this. The slowness is mainly due to software operation; drag-and-drop actions fail, and the connection hangs occasionally. I believe these issues can be resolved in future updates.

But the core capability— understanding the visuals, grasping the meaning, and finding the right breath— like an editor would...It managed that in under three minutes. The most convenient way to use it right now is to just dump all your raw talking head footage to it. You can then turn around and focus on other tasks, like writing your next script. By the time you come back, a clean first draft is already sitting there in CapCut. You just need to listen through it once and make a few minor adjustments, and it's good to go.

The most tedious grunt work of initial editing can finally be offloaded. Looking further ahead, this is exactly why I find this upgrade so impressive. When AI has both the brain to understand audio and video and the hands to operate professional software, it can help us edit talking heads today. As it gets more proficient, it might eventually handle film commentary, montage edits, or multi-cam rough cuts—watching hours of footage, picking out highlights and lines, and assembling them for you in your editing software. Of course, I haven't tested those yet.

Today I’m only testing this one-minute and 53-second talking head clip. By the way, some might ask, doesn't CapCut already have an auto-cut feature for talking heads? So, what exactly is the difference? Let me know in the comments if you want to see that. Next time, we’ll take the same raw footage and compare the two side-by-side.

What part of your video editing process takes the most time? Would you dare to let it edit your footage? Feel free to discuss it in the comments. I'm Sanshao Tech, see you in the next one.
