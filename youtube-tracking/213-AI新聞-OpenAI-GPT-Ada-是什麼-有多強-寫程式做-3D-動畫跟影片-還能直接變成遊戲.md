# 【AI新聞】OpenAI GPT-Ada 是什麼？有多強？寫程式做 3D 動畫跟影片，還能直接變成遊戲！

- 原链接：https://www.youtube.com/watch?v=tT6PXt0xa_M
- 时间：2026-12-25
- 分类：追踪视频·科技兔
- 板块：YouTuber 追踪

## 概括

本期介绍 OpenAI 新模型 GPT-Ada 是什么、谁能用，以及它如何通过写代码指挥 3D 软件制作动画和影片。视频结合官方示范，拆解其物理动作计算、局部修改、声画对齐、把同一世界变成游戏、从设计图到会动角色等能力。最后还将其与一般 AI 影片工具对比，并指出官方尚未讲清之处，适合想快速了解这类生成方式差异的读者。

## 要点

- 定位与使用方式：视频介绍 GPT-Ada 与 Voyager 计划、官方列出的七个领域，以及其邀请制预览和 Codex、API、合作伙伴平台等使用管道。
- 制作方式：GPT-Ada 通过写代码指挥 3D 软件做动画；视频会结合官方提示词，并介绍官网可对照成品与线框的拉杆。
- 官方示范看点：五段物理示范呈现动作如何算出；恐龙案例用 11 句指令逐处修改；The Manta Express 则展示声音逐条对齐动作。
- 游戏与角色案例：同一世界可变成游戏，包括动画电影 CRITTERZ 的岛屿和从零制作的原创游戏 Bite Size Town；视频还提到木头鸭子案例的“一整周变四小时”、从一张设计图到会动角色，以及 3 分 44 秒到 12 小时的思考时间。
- 与一般 AI 影片工具的差异：视频以“照片和片场”作比，认为两类工具不太算是对手，同时梳理官方还没讲清楚的地方。

## 全文转写稿

【来源：官方自动字幕（tT6PXt0xa_M.en-orig.json3），第1次尝试成功】
[00:00] Hello everyone, welcome to the Tech
[00:01] Innovation Channel, I'm Doctor. Look at
[00:03] this clip: a dinosaur looking over a
[00:05] valley. It starts at sunset, then just
[00:07] by saying one sentence to fill the
[00:08] valley with trees, the ground becomes
[00:10] covered in them. Another sentence brings
[00:12] a heavy rainstorm, and it starts pouring
[00:14] down. But notice, this is the same scene
[00:16] continuing throughout; the dinosaur in
[00:18] the distance keeps walking forward,
[00:20] without the clip restarting just because
[00:22] the weather changed. This is an
[00:24] animation demo released by OpenAI on
[00:26] December 23rd, using a new model called
[00:29] Sora.
[00:30] And these visuals aren't drawn directly
[00:33] by AI; it writes code to build them
[00:35] piece by piece inside professional 3D
[00:37] software. So in today’s video, I’ll
[00:40] cover what Sora is, who can use it, how
[00:42] it creates animations, where its
[00:44] official demos truly excel, how it
[00:46] differs from standard AI video tools,
[00:48] and finally, what the company hasn't
[00:50] made clear yet.
[00:51] Alright, let’s first look at what Sora
[00:54] is. On December 21st, OpenAI launched a
[00:56] program called Voyager, allowing select
[00:58] enterprises and research institutions to
[01:00] access OpenAI’s latest AI capabilities.
[01:03] And the first model in this program is
[01:05] Sora.
[01:06] The name is derived from the 19
[01:08] th-century mathematician Ada Lovelace.
[01:10] Sora isn't just for animation; officials
[01:12] listed seven fields, such as chip design
[01:14] , robotics, and software engineering,
[01:16] with animation and game development
[01:18] being just one of them. And for today’s
[01:20] video, I will only focus on the
[01:22] animation and gaming aspect. Alright, so
[01:24] who can use it? The official safety
[01:26] document states that Sora is currently
[01:28] an invite-only preview, available only
[01:30] to a small group of vetted enterprises
[01:32] that also meet regional criteria, though
[01:33] those regions weren't disclosed. The
[01:36] official channels for access are Codex,
[01:38] OpenAI's API, and partner platforms,
[01:40] which do not include ChatGPT. So, the
[01:43] general public cannot use it right now.
[01:45] As for the cost and when it will be
[01:46] released, officials haven't mentioned
[01:47] those details either. They only said
[01:49] they plan to bring many of these
[01:50] capabilities into the models everyone
[01:52] uses daily, but haven't specified when.
[01:54] So today, I’ll use the demo videos
[01:56] released by OpenAI to show you exactly
[01:57] where its strengths lie. Alright, so how
[02:00] does GPT-4o actually create these
[02:02] animations? The official safety document
[02:04] states clearly that GPT-4o can process
[02:06] text, images, and audio, but what it
[02:09] outputs is code. In other words, it
[02:11] doesn't directly draw each frame, but
[02:13] rather writes code to command
[02:15] professional 3D software. The official
[02:17] software mentioned includes three:
[02:19] Blender, a free 3D animation suite, as
[02:21] well as Unreal Engine and Unity. These
[02:23] two are commonly used software for game
[02:25] development. Judging from the prompts
[02:27] provided by the official source, this is
[02:29] roughly how it works. First, it looks at
[02:31] your reference image, creates a 3D model
[02:33] —the character's shell—and then applies
[02:35] textures to decide if the surface looks
[02:37] like wood, metal, or fur. Next, it adds
[02:39] an armature and animations, like placing
[02:42] bones and joints inside the shell,
[02:44] followed by physics, effects, and sound
[02:46] . Finally, it must check from different
[02:48] angles itself, fix the most obvious
[02:50] issues, and then deliver the 3D files
[02:52] and a preview video. On the official
[02:54] webpage, there is a slider you can use
[02:56] to switch the same animation into a
[02:58] white wireframe; these wireframes are
[03:00] the 3D models it created. So, what it
[03:02] hands you isn't just a video, but the
[03:04] entire 3D scene used to create that
[03:06] video. Alright, so where exactly is its
[03:08] strength? I’ve summarized the official
[03:10] demonstration into five key points.
[03:11] Animations are calculated, with one
[03:13] sentence modifying one area; sounds are
[03:15] synced to actions; the same world can
[03:17] become a game; and a moving character is
[03:19] made from a single design sketch. First
[03:21] , the motion is calculated, not drawn.
[03:24] The official site included five physics
[03:26] demonstrations, most of which explicitly
[03:28] credit GPT-4o in the descriptions. In
[03:29] the first, a red scarf is blown from a
[03:32] market, drifts across a valley, and
[03:33] finally hooks onto a goat's horn. The
[03:36] official account states GPT-4o arranged
[03:38] the forces acting on the scarf, then
[03:39] used physics simulation to calculate the
[03:41] fabric's reaction, even the snag on the
[03:43] horn occurred within one continuous
[03:45] simulation.
[03:46] In the second, underwater, it divided
[03:49] the current into 9 million grid cells to
[03:51] calculate how bubbles flow with the lift
[03:53] , also calculating light refraction and
[03:55] reflection through glass.
[03:58] In the third, to capture a water droplet
[04:00] falling from a leaf, it calculated
[04:03] gravity and surface tension with 0.14-
[04:05] micrometer precision, even accounting
[04:07] for the wind bending the leaf. The
[04:09] bird's nest in the fourth segment used
[04:11] four simulated fibers, each with
[04:12] different stiffness and air resistance.
[04:14] For the lightning in the fifth, it
[04:16] calculated the paths of over 12 million
[04:18] light rays to determine how the
[04:20] lightning illuminates the clouds. These
[04:21] figures were all provided by OpenAI
[04:23] themselves. On the webpage, each segment
[04:26] first displays a white wireframe with
[04:28] code running alongside; for example, one
[04:30] city segment is labeled "droplets."
[04:32] There is another segment labeled "cells
[04:34] ," representing space debris. Typical AI
[04:36] videos just make the visuals look the
[04:37] part, but these five segments are
[04:39] actually rendered via code. Second, one
[04:41] sentence changes only one specific area
[04:43] . For this dinosaur demonstration, the
[04:45] official team provided a total of 11
[04:46] prompts. Bathe the valley in sunset,
[04:48] fill it with trees, bring a rainstorm,
[04:51] have red dust sweep across the dunes,
[04:53] add snow and a feathered crown, then add
[04:55] copper spikes to that crown. Give the
[04:57] dinosaur three legs, change one to a
[04:59] bent leg with a shield, paint the
[05:01] patterns blue, zoom in to the eye, and
[05:03] finally turn the dinosaur into a machine
[05:06] . You can notice here that this entire
[05:08] segment is a single continuous scene.
[05:10] The dinosaur in the distance keeps
[05:11] walking forward; every prompt updates
[05:13] the scene accordingly. If it says rain,
[05:15] it rains; if it says paint it blue, it
[05:17] turns blue, without needing to redo the
[05:19] whole clip. In the tenth sentence, it
[05:21] zooms in to the eye; even the camera
[05:22] movement changes with just one prompt.
[05:24] The creators say every element can be
[05:26] modified individually. Artists can
[05:28] iterate back and forth with GPT-Ada to
[05:30] adjust details one by one, or take over
[05:32] and make manual edits themselves
[05:34] whenever they want. Third, audio can be
[05:36] synced track by track to the action.
[05:38] This sequence is called "Lementa Express
[05:40] ." A massive steel fish carries an
[05:42] old-fashioned streetcar beneath its
[05:44] belly, moving underwater, with a girl
[05:46] inside drawing a heart on the fogged-up
[05:48] window.
[05:49] For this segment, the official webpage
[05:51] breaks the audio down into 14 groups and
[05:53] 57 tracks. Each track can be muted or
[05:55] listened to individually. The girl's
[05:57] fingertip touching the glass is one
[05:59] track, the sound of the glass itself is
[06:01] another, the sliding motion is a third,
[06:03] and even the sound of her sweater sleeve
[06:05] has its own track. The background music
[06:07] can also be swapped out entirely, with
[06:08] nine different moods to choose from. The
[06:10] station announcements have five
[06:11] different voices, one of which is in
[06:13] Chinese. I should clarify here that the
[06:15] official page notes this segment was
[06:17] created using an OpenAI model called
[06:18] Voyager. It does not specifically state
[06:21] it is GPT-4. The creators say artists
[06:23] can use prompts to experiment with
[06:24] different voices and then manually
[06:26] fine-tune them. Fourth, the same world
[06:28] can be turned into a playable game.
[06:30] Because it generates a true 3D world
[06:32] rather than just a video, the same
[06:34] environment can be used to build a game
[06:36] where players can walk around and look
[06:38] from any angle. OpenAI says they used
[06:40] GPT-4 to make two games in just two
[06:43] weeks. The first is "Creatures," where
[06:46] OpenAI collaborated with a film crew to
[06:48] recreate an island from an upcoming
[06:50] animated movie as a game in Unreal
[06:52] Engine. GPT-4 watched movie clips and
[06:54] concept art to capture the rhythm of the
[06:56] protagonist Skye's movements, creating a
[06:58] 3D character players can control, and
[07:00] even added motions not in the film, like
[07:03] Skye shaking off water after climbing
[07:05] out of a pond. Grass blades bend as he
[07:07] walks by, and the reflection on the lake
[07:09] ripples with the water. They mapped out
[07:11] the mission on the map and handed it to
[07:13] the AI; an hour later, they were already
[07:15] playtesting it. The second one is an
[07:16] original game built from scratch called
[07:19] Bite-sized Town. You're a tiny stapler
[07:21] that starts by biting off a small piece
[07:23] of a wooden apple, growing larger and
[07:25] larger until you can swallow an entire
[07:27] house, so the game needed hundreds of
[07:29] breakable objects. For this wooden duck
[07:31] , GPT-4 created 16 large chunks and 37
[07:34] small shards, with the wood grain on
[07:36] each piece matching up to the next,
[07:38] making it look like the same piece of
[07:40] wood shattering.
[07:42] OpenAI says that for an artist, this
[07:44] would normally take a week, but working
[07:47] with GPT-4, they finished it in four
[07:49] hours. Afterward, they created about 600
[07:51] more items with the same level of detail
[07:53] . In the past, when coming up with two
[07:55] ideas, just creating one of the rounds
[07:56] would take several weeks. OpenAI says
[07:58] that with GPT-4, you can get both
[08:00] concepts to a playable state in a single
[08:02] afternoon. The fifth item: going from a
[08:04] single design sketch to an animated
[08:06] character. Give it a 2D character design
[08:08] sketch, like this ferret astronaut. It
[08:10] generates a 3D character, then you ask
[08:12] it to create idle, walking, jumping, and
[08:14] landing animations, finally adding light
[08:17] effects and sound effects.
[08:19] And you can decide how long it should
[08:20] take to think. The team used the same
[08:22] design sketch and prompt; the fastest
[08:24] light mode took 3 minutes and 44 seconds
[08:26] , while the longest continuous mode took
[08:28] up to 12 hours.
[08:30] The prompt requires it to output a
[08:32] rigged 3D file and a small, playable web
[08:34] page where you can control its speed,
[08:36] direction, and jumping. The prompts for
[08:38] special effects can be very detailed,
[08:40] too; for this ferret's magnetic boots,
[08:42] the team wrote it like this. With every
[08:44] step taken, the floor panel beneath its
[08:46] feet lights up with the sole's pattern.
[08:47] Upon landing, the first boot emits a
[08:49] ring of light, the second one a bit
[08:51] smaller, and every time it hits the
[08:53] floor, it plays a soft magnetic clicking
[08:55] sound. Additionally, I'll add two more
[08:57] here: a rally racing game and a
[08:59] leaderboard. For the rally racing
[09:00] section, I should clarify that the
[09:02] official documentation refers to a
[09:04] candidate model from the Voyager project
[09:05] , not necessarily GPT-Ada. It uses
[09:08] Blender to create a rally car driving on
[09:10] a slick, forested trail. To simulate the
[09:12] shaky in-car camera, it wrote a physics
[09:14] engine that checks the road surface
[09:16] under each tire 480 times per second.
[09:19] All 12 audio tracks were created using
[09:21] code. The sound of rain hitting the
[09:23] windshield comes directly from the water
[09:25] droplets being wiped away in the visuals
[09:27] . As for the rankings, there's a website
[09:30] called Hixfield that has AIs write code
[09:32] to generate videos, then lets people
[09:34] vote blindly.
[09:36] When I checked, GPT-Ada was in first
[09:38] place, over 100 points ahead of second
[09:40] place. However, this leaderboard only
[09:42] includes language models that can code,
[09:43] not tools that directly generate video.
[09:45] Besides, Hixfield itself is a partner of
[09:47] the Voyager project. Right, so what
[09:49] exactly is the difference between
[09:51] GPT-Ada and regular AI video tools? The
[09:53] AI video tools we normally use, like
[09:56] Meta's MuseVideo2, Kuaishou's Kling, and
[09:58] Google's Veo, all generate footage
[10:00] directly. OpenAI previously had Sora,
[10:02] which also generated video directly, but
[10:04] it was discontinued this year. These
[10:06] tools can actually edit videos, but they
[10:09] do so by having the AI re-render that
[10:11] segment while trying to keep the rest
[10:13] consistent. Meta's own documentation
[10:15] notes that the states and timestamps in
[10:17] prompts are only for reference; for high
[10:19] precision, they suggest using
[10:21] controllable animation or editing.
[10:23] Sora takes a different approach. To put
[10:25] it simply, regular AI video tools are
[10:27] like a finished photo; if you want to
[10:29] change sunshine to rain, the
[10:31] photographer has to reshoot the whole
[10:33] thing. During a reshoot, the actors '
[10:35] positions and expressions might change.
[10:37] Sora is more like building you a film
[10:39] set where the houses, actors, lighting,
[10:41] and cameras remain in place; to make it
[10:43] rain, you just turn on the sprinklers
[10:45] and film again. Plus, this film set
[10:47] could be opened up for audiences to walk
[10:49] through, which turns it into a game. So
[10:51] , these two aren't really competitors.
[10:53] General tools are fast and accessible to
[10:55] everyone; type a few words, and you have
[10:57] a video in minutes. Sora is more precise
[11:00] and allows for ongoing edits, but it's
[11:02] currently enterprise-only, and many of
[11:04] its official demos involved artists.
[11:06] Finally, there are a few things to keep
[11:08] in mind: these are all demos hand-picked
[11:10] by OpenAI, and many state that artists
[11:12] were involved.
[11:14] For instance, the video at the top of
[11:15] the Sora page was officially described
[11:17] as being generated from a single prompt
[11:19] , yet it also noted that the prompt had
[11:21] been iteratively adjusted. Official
[11:23] sources haven't disclosed how long it
[11:25] took to make short animations like the
[11:27] dinosaur or the fish, the cost, the
[11:28] failure rate, or how much manual
[11:30] revision was involved. They only
[11:31] mentioned that animators were advising
[11:33] them from the start on where the model
[11:34] worked and where it fell short, but they
[11:36] didn't specify what was lacking. Besides
[11:38] , people outside the company don't have
[11:39] a way to test it for themselves yet.
[11:41] Alright, let’s wrap things up and
[11:42] summarize. Sora is a new model from
[11:44] OpenAI that hasn't been released to the
[11:46] public; it's currently limited to
[11:47] invited enterprises. It doesn't create
[11:49] animation by just drawing frames; it
[11:51] writes code to command 3D software to
[11:53] assemble models, textures, lighting,
[11:55] physics, and sound piece by piece. So,
[11:57] the most impressive part of the official
[11:59] demo isn't how beautiful a specific
[12:01] frame is, but that the finished product
[12:03] remains editable. You can change one
[12:05] line of text to affect only one part,
[12:06] keep audio tracks separate, and even
[12:08] turn that same world into a game. I
[12:10] think this is what sets it apart from
[12:12] typical AI video tools; while others
[12:14] just give you a video, GPT-Ada gives you
[12:17] the entire 3D world used to create it.
[12:19] It’s just that the company hasn't
[12:20] revealed how long these animations take
[12:22] to make or how much they cost. We'll
[12:23] have to wait for more people to actually
[12:25] use it before we know what the
[12:26] experience is really like. Alright, that
[12:27] wraps up today's video. If you found it
[12:29] helpful, please like, subscribe, and
[12:31] turn on notifications. See you in the
[12:33] next one, bye!
