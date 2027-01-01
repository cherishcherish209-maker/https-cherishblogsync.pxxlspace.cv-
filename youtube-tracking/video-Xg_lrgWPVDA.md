# Hermes Agent + JARVIS is INSANE! 🤯

- 原链接：https://www.youtube.com/watch?v=Xg_lrgWPVDA
- 时间：2026-12-30
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

用免费开源、在本机运行的Hermes Agent从空文件夹搭自己的Jarvis，共六件：大脑、光球、语音、仪表盘、记忆、真实任务，其中四件由Hermes写代码生成，记忆与日程本就在Hermes内。大脑用独立profile隔离记忆人格日程，soul文件以纯英文定义冷静干练、短句、只用给定事实的性格；光球以白热核心、千点光壳和细环显示休息、聆听、思考、说话状态，agents文件定版式家规。语音靠首句先合成、本地Whisper识别缩短等待；仪表盘每面板须显示真实数据，每3秒刷新；记忆是两份可编辑短笔记。三项任务演示：看客户照片起草回复、把8行表格做成带算式可核对的客户报告、语音 brief 生成15秒竖屏发布视频并语音改版且保留旧版，全部只待审批不发送。还设定时晨报、重启后仍记得周五不发帖。提醒任务需数分钟、模型强弱影响设计、本机开机才醒、只知文件夹内内容；改desk、soul、job rules三文件即可个性化。

## 要点

- Hermes免费开源本机运行，六件：大脑、光球、语音、仪表盘、记忆、任务
- 独立profile隔离记忆人格日程，soul文件定义性格与说话方式
- 光球状态表示休息聆听思考说话，agents文件定版式家规
- 语音首句先合成、本地Whisper识别，缩短等待
- 仪表盘面板须真实、每3秒刷新；记忆为两份可编辑短笔记
- 三任务：照片回复、表格报告、语音改版发布视频，均待审批不发送
- 定时晨报需电脑开机；重启后仍记得周五不发帖
- 改desk、soul、job rules三文件个性化；任务数分钟、模型影响质量

## 全文转写稿

【来源：官方自动字幕（Xg_lrgWPVDA.en-orig.json3），第1次尝试成功】
[00:00] Jarvis, are you awake?
[00:03] >> I'm [music] awake. The desk is ready
[00:04] when you are.
[00:06] >> You can build your own Jarvis with
[00:08] Hermes agent, and today we're putting
[00:11] one together from an empty folder.
[00:13] Hermes is free and open source. It runs
[00:16] on your own computer, [music] and it
[00:17] does the thinking behind everything
[00:19] you're about to see. By the end, you'll
[00:22] have an orb that listens and talks back,
[00:25] a dashboard that fills itself in, and a
[00:27] butler who remembers what you told him
[00:29] last week.
[00:30] You'll see him look at a customer's
[00:31] photo and work out what went wrong.
[00:34] You'll see him turn a plain spreadsheet
[00:36] into a client report and make a launch
[00:38] video from one spoken sentence.
[00:40] And stay for the part where we close
[00:42] everything, open it again, and ask him
[00:44] what he remembers.
[00:46] >> I shall try not to embarrass us both.
[00:49] >> Here's the plan.
[00:50] A Jarvis has six pieces, and we'll add
[00:53] them one at a time so you can always see
[00:55] what changed. First comes the brain,
[00:57] which is Hermes agent. Then the orb, so
[01:00] there's something to talk to. Then the
[01:02] voice, then the dashboard, then the
[01:04] memory, and last of all, the real jobs.
[01:08] Four of those pieces are made by Hermes
[01:10] itself.
[01:11] You paste in a prompt, it writes the
[01:13] code, and you open a page in your
[01:15] browser to see what you've got. The
[01:17] other two, memory and the schedule, are
[01:19] already inside Hermes, so all we do is
[01:22] put them on screen where you can see
[01:24] them.
[01:25] One thing before we start. Everything on
[01:27] this dashboard is a demo desk for two
[01:30] made up businesses. Mossbox is an online
[01:32] store that sells little desk gardens
[01:35] that water themselves, and Paper Crane
[01:37] Studio is a content agency.
[01:39] Your own desk is one small file, and you
[01:42] can swap it whenever you like.
[01:44] >> Six pieces. I counted twice.
[01:47] >> So, piece one is the brain.
[01:50] Hermes agent comes from a lab called
[01:52] Nous Research, and you install it with
[01:54] one line that you copy from their
[01:56] website. There's a line for Mac and
[01:58] Linux and a separate one for Windows.
[02:00] When it's finished, you type Hermes
[02:02] [gasps] model and choose which AI does
[02:04] the thinking. If you already have a
[02:07] ChatGPT or a Grok plan, you can sign in
[02:09] with that.
[02:10] In this build, a ChatGPT model wrote the
[02:13] app and Grok is answering when you hear
[02:15] him talk.
[02:17] >> I'm told it's a very good brain.
[02:20] >> Next, we give Jarvis a home of his own.
[02:23] In Hermes, that's called a profile,
[02:25] which means a separate assistant with
[02:27] its own memory, its own personality, and
[02:30] its own schedule. So whatever Jarvis
[02:32] learns stays with Jarvis and it won't
[02:35] get mixed up with anything else you use
[02:37] Hermes for.
[02:38] Then comes the part that makes him feel
[02:40] like a person. Every profile has a file
[02:43] called soul and it's a page of plain
[02:45] English that says who he is.
[02:48] Ours says he's calm and dry. He speaks
[02:50] in one or two short sentences. He only
[02:53] uses facts he's been given and he never
[02:55] claims to have said something when he
[02:57] hasn't.
[02:58] You can write whatever you like in
[03:00] there. If you'd rather have a cheerful
[03:01] Jarvis, you change three words.
[03:04] >> I would ask you not to.
[03:07] >> At this point, he can already think, but
[03:10] all you have is text in a window. So
[03:12] let's give him a body. If you'd like
[03:14] this one ready to go, I've put the whole
[03:16] build inside the AI Profit boardroom.
[03:19] You get the finished Jarvis, his
[03:20] personality file, every prompt, the job
[03:23] skills, the automation template, the
[03:25] training, and a 30-day roadmap.
[03:28] About 3,900 members are in there with
[03:31] coaching calls when you get stuck.
[03:32] You'll also learn how to make videos
[03:34] like this one. Search code AIPB212.
[03:38] The link is in the comments and
[03:39] description or go to
[03:40] aiprofitboardroom.com.
[03:43] Piece two is the orb. We start with an
[03:46] empty folder and one prompt. And the
[03:48] prompt describes the thing the way you'd
[03:50] describe it to a designer. There's a
[03:52] white hot core with something moving
[03:55] inside it, a shell of thousands of tiny
[03:58] lights flowing around that, and a set of
[04:00] thin rings turning like a precise old
[04:03] instrument.
[04:05] >> I asked for a hat, I was given rings.
[04:08] >> The most useful part of the prompt is
[04:10] the moods, because an orb that only
[04:13] spins is a screensaver.
[04:15] This one has a job, which is to tell you
[04:17] what Jarvis is doing without a single
[04:20] word. When he's resting, it breathes
[04:22] slowly. When you talk, the shell opens
[04:25] and leans towards you.
[04:27] When he's thinking, the lights spiral
[04:29] inwards and the rings line up. When he
[04:32] speaks, the whole thing moves with his
[04:34] voice. And I mean with the actual sound,
[04:37] because the page measures how loud each
[04:40] moment is and how deep or bright it is.
[04:42] That's what the bars around the outside
[04:44] are showing.
[04:46] >> This is me being quiet, and this, with
[04:48] slightly more conviction, is me making a
[04:51] point.
[04:53] >> There's one more file in that folder
[04:54] worth knowing about, and it's called
[04:56] agents. It's a page of house rules that
[04:59] Hermes reads before every step. The
[05:02] colors, the smallest text size, what
[05:04] goes where, and what never to do.
[05:06] Without it, every new prompt gives you a
[05:09] slightly different app, and with it,
[05:11] step four still looks like it belongs
[05:13] with step one. If you only borrow one
[05:15] idea from this video for your own
[05:17] projects, that's a good one to take.
[05:19] Piece three is the voice, and the thing
[05:22] to get right here is the weight. A
[05:24] member of the AI Profit boardroom asked
[05:26] about exactly this. They had a Jarvis
[05:29] running on Hermes, and it worked, but
[05:31] the voice replies were really slow.
[05:35] >> I would have apologized, but it would
[05:37] have taken a while.
[05:39] >> Here's why that happens. Normally, the
[05:41] AI writes the whole answer. Then the
[05:44] whole answer gets turned into sound, and
[05:47] only then do you hear anything.
[05:49] So you sit in silence while two slow
[05:51] things happen one after the other. In
[05:54] this build, the first sentence goes to
[05:56] the voice the moment it's finished,
[05:58] while Hermes is still writing the second
[06:00] one. The answer takes just as long to
[06:02] complete, but he starts talking much
[06:04] sooner, and that's the part you notice.
[06:08] Jarvis, what's the most common question
[06:10] at Mossbox today?
[06:12] >> On it.
[06:13] 19 of the 31 messages ask the same
[06:16] thing. Does it work in a room with no
[06:19] window?
[06:20] >> You can see the time to his first word
[06:22] on the dashboard because the page
[06:24] measures every real turn.
[06:26] Hermes still needs a few seconds to wake
[06:29] up and think. So, he says something
[06:31] short straight away, like, one moment,
[06:34] and the proper answer follows, which
[06:36] means you're never sitting there
[06:37] wondering if he heard you.
[06:39] The listening happens on your own
[06:41] computer using a free speech program
[06:43] called Whisper, so your voice isn't sent
[06:46] away to be turned into text. For the
[06:48] speaking, you've got a choice. There's a
[06:50] free British voice that needs no account
[06:52] at all, and if you already use a voice
[06:55] service, you can plug that in for
[06:56] something smoother. This one is a
[06:59] ready-made library voice.
[07:01] >> Ready-made? I prefer to say
[07:04] well-prepared.
[07:05] >> Piece four is the dashboard, and the
[07:07] prompt for it has one rule that matters
[07:10] more than the rest.
[07:11] Every panel has to show something real.
[07:14] It's very easy to ask an AI for a
[07:16] futuristic screen and get a wall of
[07:18] numbers that mean nothing, and you'd
[07:20] stop looking at it by Tuesday.
[07:23] So, let's switch the panels on one at a
[07:25] time. On the left is today, which reads
[07:28] your desk file and lists what's waiting.
[07:30] Under that is memory, which shows the
[07:33] the actual notes Hermes has kept, and the
[07:35] ring tells you how full they are.
[07:37] On the right is work, where every job
[07:40] turns up as a card with a small preview.
[07:42] Below it is the schedule, which lists
[07:44] the jobs he does on his own. And along
[07:46] the bottom are three readings. How
[07:49] quickly he answered, how many skills he
[07:51] has ready, and how much memory he's
[07:53] used. What's waiting for me today?
[07:57] >> Very good.
[07:58] Five things are waiting. Mossbox has 31
[08:01] messages, 19 asking if it works with no
[08:05] window, Priya's drooping mint, and a
[08:07] Thursday herb launch with no video.
[08:10] Paper Crane owes Lanternly a report, and
[08:13] you have calls at 11 and 3.
[08:16] >> That's the moment it stops being a
[08:18] pretty light show.
[08:20] He read the same list you can see on the
[08:21] left, picked out the thing that 19
[08:24] people are asking about, and told you
[08:26] which job is actually due. You could
[08:28] have read it yourself, but you could
[08:30] also have been making a coffee.
[08:32] And the panels stay in step with him.
[08:34] The page checks every 3 seconds, so if
[08:37] something changes while he's talking,
[08:39] you'll see it land. Piece five is
[08:42] memory, and with Hermes, you don't have
[08:44] to build it.
[08:45] It keeps two small notes for each
[08:47] profile, one about the work and one
[08:49] about you. They're plain text, so you
[08:52] can open them, read them, and delete a
[08:54] line you don't like.
[08:55] They're also short on purpose, a couple
[08:58] of pages at most, which means he keeps
[09:00] what matters and doesn't drag every old
[09:02] conversation around with him. You add to
[09:05] it by talking, the way you'd tell a new
[09:08] assistant on their first day.
[09:10] Remember this for me. We never post on a
[09:13] Friday, and Mossbox customers can't
[09:15] stand jargon.
[09:18] >> One moment. I'll keep both of those.
[09:21] >> Watch the panel on the left. That new
[09:24] line is the note Hermes just wrote, and
[09:26] the little spark is the orb handing it
[09:28] over. From now on, that rule goes along
[09:31] with every question you ask, and you'll
[09:33] never have to say it again.
[09:35] So, it's worth spending 10 minutes on
[09:37] this once you've built yours. Tell him
[09:40] how your customers like to be spoken to,
[09:42] which days you're off, what your
[09:44] business never does, and who your three
[09:46] most important clients are.
[09:48] All the small things you'd normally have
[09:50] to repeat.
[09:52] >> I also remember what you said about the
[09:54] font. We needn't go into it.
[09:57] >> Now for piece six, which is the work.
[10:00] Because a Jarvis who can only chat gets
[10:02] boring quite quickly. When you ask for
[10:05] something to be made, he answers you
[10:07] straight away and then starts a second
[10:09] Hermes in the background do the job.
[10:11] That one gets its own folder and it's
[10:14] only allowed to read and write files. It
[10:16] can't send anything and it can't run
[10:18] programs on your machine.
[10:20] Let's give him a proper one. A customer
[10:23] called Priya bought a desk garden from
[10:25] Mossbox. Her mint is drooping and all
[10:28] she sent was a photo.
[10:30] Priya sent us a photo of her mint. Have
[10:33] a look at it, work out what's wrong and
[10:35] write her a reply.
[10:37] >> Looking now. I'll look at Priya's mint
[10:40] and draft her a reply.
[10:43] >> While he's working, this window shows
[10:45] you each step as it happens. Here, he's
[10:48] opening the photo and it's worth knowing
[10:50] that he really does look at it. Hermes
[10:53] can read a picture, so he isn't guessing
[10:55] from her message.
[10:57] >> The reply is ready for you to read and
[11:00] it has not been sent.
[11:02] >> And here's what he made. The photo is on
[11:05] one side with the problem pointed out,
[11:07] and on the other side, there's a reply
[11:09] for Priya ready to read. If you run a
[11:12] store, you'll know how many messages
[11:14] arrive as nothing but a picture. Now, he
[11:16] could be wrong because it's one photo
[11:19] and a plant can have more than one thing
[11:21] going on.
[11:22] So, you read it before it goes anywhere
[11:25] and that's what the approve button is
[11:26] for. The second job is for the agency.
[11:30] Paper Crane has a client called
[11:31] Lanternly and at the end of the month,
[11:34] somebody has to turn a spreadsheet into
[11:36] a report.
[11:37] The spreadsheet has eight rows with the
[11:39] number of posts, visits and signups for
[11:42] each week, and that's all he's going to
[11:44] get. Write Lanternly's December report
[11:47] from the numbers. Make it something
[11:49] they'd be proud to show their boss.
[11:52] >> Very good. I'll write Lanternly's
[11:55] December report from the numbers, ready
[11:57] for their boss.
[11:59] >> This one takes longer, so you can leave
[12:02] him to it. You can ask him something
[12:04] else while he works or walk away because
[12:06] the job carries on in the background and
[12:09] you'll speak up when it's ready.
[12:11] >> Lanternly's December report is ready for
[12:13] your review with the source numbers and
[12:16] calculations included and nothing sent.
[12:20] >> So, let's look at it properly.
[12:22] He's compared December with November,
[12:24] drawn the weeks so you can see where
[12:26] things picked up, and named the post
[12:28] that did the most work. Every number on
[12:30] this page comes from those eight rows,
[12:33] and the job rules make him show the sum
[12:35] he used so you can check it with a
[12:37] calculator. I'd always do that before a
[12:39] report goes to a client because a wrong
[12:42] number in a beautiful report is still a
[12:44] wrong number. If you run an agency,
[12:47] think about how many of these you make.
[12:49] The report is different for each client,
[12:52] but the steps are the same, and the
[12:54] steps are what he's good at. Job three
[12:56] is a launch video. Mossbox has a herb
[12:59] kit coming out on Thursday. The page is
[13:01] live and nobody has made anything to
[13:04] post. So, here's the whole brief set out
[13:07] loud. Make the launch video for the herb
[13:10] kit.
[13:11] 15 seconds, upright, made for phones.
[13:14] The big idea is that it grows in a room
[13:16] with no window.
[13:19] >> One moment. I'll make the 15-second
[13:21] phone video for the herb kit built
[13:24] around growing with no window.
[13:27] >> He's got three product pictures, three
[13:29] facts about the product, and the look of
[13:31] the brand, and he has to build the film
[13:34] out of those. It's written in code,
[13:36] which means every word and every
[13:38] movement can be changed later without
[13:40] starting again.
[13:42] >> Your 15-second Mossbox herb kit launch
[13:45] preview is ready for review with nothing
[13:48] posted.
[13:50] >> It's upright, it's 15 seconds, and it's
[13:53] made for a phone.
[13:54] And that brings us to the bit you'll use
[13:56] most because the first version is hardly
[13:59] ever the final one. You don't open an
[14:01] editor and you don't write a new prompt.
[14:04] You just say what's bothering you.
[14:07] I like it, but open in the dark and let
[14:10] the light come on by itself.
[14:12] >> Right away. I'll reopen it in the dark
[14:16] and let the light come on by itself.
[14:19] Your 15 second Moss box video now opens
[14:22] in darkness and lets the warm light come
[14:25] on by itself, ready for your review.
[14:30] >> The old version is still there too,
[14:32] because he copies it before he touches
[14:34] anything. So you can try an idea,
[14:36] dislike it, and go back. That makes it a
[14:39] lot easier to ask for something bold.
[14:42] There's one more thing on the dashboard
[14:43] that we haven't used, and it's the
[14:45] schedule. So far, he only works when you
[14:48] talk to him. Hermes has a built-in
[14:51] scheduler though, which means you can
[14:53] give him a time and he'll do the job
[14:55] whether you're at the desk or not.
[14:58] Every weekday at half past seven, read
[15:00] the desk and have my morning brief
[15:02] ready.
[15:04] >> Very good. Every weekday at half past
[15:06] seven, your morning brief will be ready.
[15:10] >> And there it is on the right. That's a
[15:12] real scheduled job inside Hermes, and
[15:15] you could have made the same one by
[15:16] typing a command, but it's nicer to just
[15:19] say it. Your computer does have to be on
[15:22] and the Hermes background service has to
[15:24] be running, or he'll miss his moment.
[15:27] For a store, that could be a Monday look
[15:29] at which questions keep coming up. For
[15:31] an agency, it could be a first draft of
[15:34] every client report on the last day of
[15:36] the month.
[15:37] Start with one, live with it for a week,
[15:39] and then add the next. Now for the test
[15:42] I promised at the start. We told him
[15:44] something earlier, and I want to know
[15:46] whether it's stuck. So I've closed the
[15:49] page, stopped the program completely,
[15:51] and started the whole thing again from
[15:53] nothing.
[15:55] Jarvis, the herb kit launches on
[15:57] Thursday.
[15:58] Which day should we post about it that
[16:00] week?
[16:01] >> Let me look. Post on Thursday for the
[16:04] launch, then every other day that week
[16:07] except Friday.
[16:08] We never post on a Friday.
[16:11] >> Nobody reminded him. That rule was in
[16:13] his notes. He picked it up on his own,
[16:16] and he used it to answer a question
[16:18] about something else. That's the
[16:20] difference between a chat window and an
[16:22] assistant. A chat window starts every
[16:24] day as a stranger. It isn't magic, so
[16:28] let's be clear about where the edges
[16:30] are.
[16:31] He remembers what he's saved, which
[16:33] isn't the same as everything you've ever
[16:35] said. If something really matters, say
[16:38] the word remember and then glance at the
[16:40] panel to check it's there.
[16:42] >> Say remember and I shall.
[16:45] >> Let's talk about making it yours because
[16:48] you probably don't sell desk gardens.
[16:50] There are three files to change and
[16:52] they're all plain text.
[16:55] The first is the desk. It holds the
[16:57] names of your businesses, a few true
[16:59] facts about each, how they look, and
[17:02] what's waiting today. You can type that
[17:04] by hand or ask Hermes to fill it in from
[17:06] a spreadsheet you already keep.
[17:09] One member told us they just wanted a
[17:11] plain Jarvis with no store and no agency
[17:14] in it. And that's fair. Empty the list
[17:16] and that's exactly what you've got.
[17:19] >> No business at all.
[17:20] How restful.
[17:22] >> The second file is the soul, which we've
[17:24] already met, and that's where his
[17:26] manners live. The third is the job rules
[17:29] and it's the one I'd spend the most time
[17:31] on.
[17:32] It says what good work looks like. Ours
[17:35] asks for one big idea on each page, text
[17:38] you can read from across the room, and
[17:40] no made up facts.
[17:42] Every time he gives you something that
[17:43] isn't right, add one line to that file
[17:46] and he won't make the same mistake on
[17:47] the next job.
[17:49] >> Within reason, sir.
[17:52] >> You can also change how he looks. Ask
[17:54] for a green orb or a slower one or a
[17:57] smaller dashboard for your laptop and
[17:59] Hermes will edit the same files it wrote
[18:01] in the first place.
[18:03] >> I suspect I would look rather well in
[18:05] green.
[18:06] >> There are a few things you should know
[18:08] before you build this. The jobs aren't
[18:11] quick. A short answer comes back in
[18:13] seconds, but the report and the video
[18:15] took minutes and you can see the real
[18:18] times on the cards.
[18:19] The AI model you pick matters as well,
[18:22] because a small free model can chat
[18:24] perfectly well and still struggle to
[18:26] design a page. So here, a quick model
[18:29] does the talking, and a stronger one
[18:31] takes the bigger jobs.
[18:33] It also runs on your computer, so it's
[18:36] only awake when your computer is. If you
[18:38] want him around the clock, people do put
[18:40] Hermes on a small machine that stays on,
[18:43] and that's a good second project, but I
[18:45] wouldn't start there.
[18:47] And he only knows what's in the folder.
[18:50] He isn't reading your real inbox or your
[18:52] real shop in this build. Hermes can
[18:55] connect to other apps, and you can add
[18:57] that later, one at a time.
[18:59] I'd start with files though, because you
[19:01] you can see everything he can see, and
[19:03] there's nothing for him to break.
[19:05] >> I have never broken anything. I have
[19:08] occasionally improved it past the point
[19:10] of use.
[19:11] >> So here's how to do this over a weekend.
[19:13] On the first evening, install Hermes,
[19:16] choose your model, make the profile, and
[19:18] write the sole file. Then talk to him in
[19:21] text until he sounds right to you,
[19:23] because everything else sits on top of
[19:25] that.
[19:26] The next morning, run the orb prompt and
[19:29] the voice prompt in that order, and get
[19:31] him to say good morning. In the
[19:33] afternoon, add the dashboard and put
[19:35] your own desk file in. Then tell him 10
[19:38] things worth remembering.
[19:41] >> I'd like to be finished by Sunday lunch.
[19:44] >> And on the last day, add the jobs and
[19:46] give him just one.
[19:48] Pick something you do every week,
[19:50] something with a clear finish, like a
[19:52] report, a set of replies, or a short
[19:54] video. Run it, correct it, run it again.
[19:58] When you'd be happy to put your name on
[20:00] it, move on to the next.
[20:02] >> One job at a time. Very sensible.
[20:05] >> And if you'd rather start from a
[20:07] finished Jarvis than an empty folder,
[20:09] join us in the AI Profit boardroom. The
[20:12] orb, the voice, the dashboard, the
[20:14] prompts, the job skills, the automation
[20:17] template, the training, and the 30-day
[20:19] roadmap are all there, plus live
[20:21] coaching.
[20:22] It's also where we teach how to make
[20:24] videos like this. Search code AIPB212
[20:28] and you'll land on this build. The link
[20:30] is in the comments and description or go
[20:32] to aiprofitboardroom.com.
[20:35] So that's your own Jarvis with Hermes
[20:37] agent. He has a brain, an orb, a voice,
[20:40] a dashboard, a memory, and a few jobs
[20:43] he's already done today.
[20:45] Tell me in the comments what you'd have
[20:47] him remember first, because that says a
[20:49] lot about how you work. Thanks for
[20:51] watching, and I'll let him finish.
[20:54] That's everything for today, Jarvis.
[20:56] Any last words?
[20:58] >> Very good. Thursday is the launch and
[21:02] Friday stays quiet. The window question,
[21:05] Priya's mint, and Lantern Lee's report
[21:08] are the ones still waiting on you.

## 中文翻译稿

[00:00] Jarvis，你醒了吗？我醒了，桌子准备好了。用Hermes Agent可以搭自己的Jarvis，今天从空文件夹拼一个。Hermes免费开源，在自己电脑上运行，负责思考。到最后你会有会听会说的光球、自动填的仪表盘、记得上周交代的管家。你会看到他看客户照片找问题、把表格变客户报告、一句话做发布视频，还会关掉重开问他记得什么。我尽量不让我们丢脸。
[00:49] 计划是Jarvis六件，一件件加。大脑是Hermes，然后光球、语音、仪表盘、记忆、真实任务。四件由Hermes自己做：贴提示词，它写代码，浏览器打开看。记忆和日程已在Hermes内，只需显示。仪表盘是两个虚构业务的演示桌：Mossbox卖自浇水桌面花园，Paper Crane Studio是内容机构。你的桌子是一个小文件，可随时换。六件，我数了两遍。
[01:47] 第一件大脑。Hermes来自Nous Research，官网一行安装，Mac/Linux与Windows各一行。装完输入hermes model选思考模型，有ChatGPT或Grok套餐可登录。本构建ChatGPT模型写应用，Grok负责说话。听说脑子很好。给Jarvis独立profile，即独立助手，有自己的记忆、人格、日程，学到的不混。soul文件是纯英文页，写他是谁：冷静干练，一两短句，只用给定事实，绝不谎称说过没说的话。改三词就能变开朗。我请求你别改。此时能思考但只有文本窗，要给他身体。现成构建在AI Profit Boardroom，含成品、人格文件、全部提示词、任务技能、自动化模板、培训、30天路线图，约3900成员与教练答疑，也教做这类视频，搜AIPB212。
[03:43] 第二件光球。空文件夹加一条提示词，像对设计师描述：白热核心内有东西动、数千小光点壳流动、细环如精密仪器转动。我要帽子，给了环。提示词最有用的是情绪：只转的光球是屏保，这个要用无言告诉状态。休息时慢呼吸，你说话壳打开倾身，思考光向内螺旋环对齐，说话随实际声音动，页面测每刻音量与深浅明亮，外圈条即显示。这是我安静，这是我带点信念说话。文件夹还有agents文件，Hermes每步前读的家规：颜色、最小字号、布局、禁忌。没有它每条提示词做出略不同应用，有它第四步仍像第一步。若只借一个想法，借这个。
[05:19] 第三件语音，关键是等待。Boardroom成员的Jarvis语音回复很慢。我本想道歉，但要等太久。原因是AI写完整答案才转声音，你在沉默中经历两个慢过程。本构建首句一完成就送语音，同时写第二句，总时长不变但开口早得多。Jarvis，今天Mossbox最常见问题？马上。31条中19条问无窗房间能用吗。仪表盘测每轮首词时间。Hermes需几秒醒来思考，所以先说短句如稍等，正式答案随后，你不会怀疑没听见。聆听在本机用免费Whisper，语音不外送转文字。说话可选免费英音无需账号，或接已有语音服务更顺滑。这位是现成库语音。现成？我更愿称准备充分。
[07:05] 第四件仪表盘，提示词一条规则最重要：每面板须显示真实东西。很容易让AI做未来屏却满是无意义数字，周二就不看了。逐个开：左上今日读desk文件列待办，下方记忆显示Hermes真笔记与满度环；右上工作每任务一张卡带预览，下方日程列他自做任务；底部三读数：回复速度、就绪技能数、记忆用量。今天什么等我？很好，五件：Mossbox31条消息19问无窗、Priya垂头薄荷、周四香草发布无视频；Paper Crane欠Lanternly报告；你11点3点有电话。这刻不再是漂亮灯光秀，他读了你能看的清单，挑出19人问的和真到期任务。你本可自己读，也可去冲咖啡。面板与他同步，页面每3秒检查。
[08:41] 第五件记忆，Hermes不用你建。每profile两小笔记，一关于工作一关于你，纯文本可打开删行。故意短，最多几页，只记要紧不拖旧对话。靠说话添加，如告诉新助手：记住，我们从不周五发帖，Mossbox客户受不了术语。稍等，两条都记。看左面板，新行是刚写笔记，小火花是光球交接。此后每问都带这规则，不必再说。建成后值得花10分钟告诉他客户偏好、休息日、业务禁忌、三大客户等小事。我也记得你说的字体，不必展开。
[09:57] 第六件工作，只会聊天的Jarvis很快无聊。你让做东西，他先答应，再后台启动第二个Hermes干活，自有文件夹，只准读写文件，不能发送、不能运行程序。给真任务：客户Priya买桌面花园，薄荷垂头，只发照片。Priya发了薄荷照片，看看怎么回事，写回复。正在看，我看Priya薄荷并起草回复。工作时窗口逐步显示，他打开照片，真看图，Hermes能读图不是猜消息。回复已备好供你读，未发送。成品一侧照片标问题，另一侧回复。开店者知多少消息只有图片。他可能错，一张照片植物可多病，所以发出前你读，批准按钮为此。
[11:27] 第二任务给机构。Paper Crane客户Lanternly，月底要把表格变报告。表格8行，每周帖子、访问、注册数，只给这些。按数字写Lanternly十二月报告，做得能给老板看。很好，我按数字写，备好给老板。这项久，可离开，问别的或走开，后台继续，好了他开口。Lanternly十二月报告已备审，含源数字与计算，未发送。细看：比较十二月与十一月，画周趋势，指出最出力帖子。每数字来自8行，任务规则要求展示算式可用计算器核。报告发客户前我总核，漂亮报告里错数字仍是错。机构每月做许多，报告各异步骤相同，步骤是他擅长。
[12:56] 第三任务发布视频。Mossbox香草套装周四上市，页面上线无人做帖。口头brief：做香草套装发布视频，15秒竖屏手机用，大意是无窗房间也能长。稍等，我做15秒手机视频，围绕无窗生长。他有三张产品图、三条事实、品牌外观，须据此建片。代码写成，每词每动可后改不重来。15秒Mossbox香草发布预览已备审，未发布。竖屏15秒手机用。最常用的是改版，首版几乎非终版。不开编辑器不写新提示词，只说困扰：喜欢，但开场黑暗让光自己亮。马上，我改黑暗开场光自亮。15秒视频现黑暗开场暖光自亮，备审。旧版还在，他改前复制，可试想法不喜欢退回，更敢大胆。
[14:42] 仪表盘还有日程未用。目前只在你说话时工作，Hermes内置调度器，给时间不在桌前也做。每个工作日7点半读桌子备晨报。很好，工作日7点半晨报备好。右侧是Hermes内真定时任务，也可打命令，说出来 nicer。电脑须开机、后台服务运行，否则错过。商店可周一查常见问题，机构可月末起草每客户报告。先一个，用一周，再加下一个。现在 promised 测试：早先告诉他一事，看是否记住。我关页面、停程序、从零重启。Jarvis，香草套装周四发布，那周哪天发帖？让我看。周四发布发，周内隔天发，除周五。我们从不周五发。没人提醒，规则在笔记里，他自己取用答另一问题。这就是聊天窗与助手区别，聊天窗每天是陌生人。不是魔法，讲清边界：他记得保存的，不等于你说过的一切。真重要说记住，再瞥面板确认。说记住我就记。
[16:45] 让他成为你的，你大概不卖桌面花园。三文件可改，皆纯文本。第一desk：业务名、几条真事实、外观、今日待办，可手打或让Hermes从已有表格填。一成员只想要无店无机构的纯Jarvis，公平，清空列表即得。无业务，真安宁。第二soul，礼貌所在。第三job rules，我会花最多时间，写好工作样子：我们要求每页一个大意、隔房间可读字、无编造事实。每次给错，加一行，下任务不再犯。合理范围内，先生。也可改外观，要绿光球、慢点、笔记本小仪表盘，Hermes编辑他写的文件。我想绿色很适合我。
[18:06] 构建前须知：任务不快，短答几秒，报告视频数分钟，卡上见真时间。模型重要，小免费模型聊天好却难设计页面；这里快模型说话，强模型大任务。在你电脑运行，开机才醒。想全天候有人放常开小机器，那是好第二项目，别从那开始。只知文件夹内，不读真收件箱真商店。Hermes可连其他应用，后逐个加。先文件，你能看见他看见的，无可弄坏。我从没弄坏，只偶尔改进到不能用。
[19:11] 周末计划：第一晚装Hermes、选模型、建profile、写soul文件，文本聊到声音对，因一切在其上。次晨依次跑光球与语音提示词，让他说早安。下午加仪表盘放自己desk文件，告诉他10件值得记。我想周日午饭前完成。最后一天加任务只给一个，选每周做、完成明确的，如报告、回复集、短视频。跑、纠正、再跑，愿意署名再下一个。一次一任务，很明智。若想从成品而非空文件夹开始，加入AI Profit Boardroom，光球、语音、仪表盘、提示词、任务技能、自动化模板、培训、30天路线图、直播教练都在，也教做这类视频，搜AIPB212。
[20:35] 这就是你自己的Jarvis配Hermes：大脑、光球、语音、仪表盘、记忆、今天已做几项任务。评论告诉我你先让他记什么，那很说明你工作方式。谢谢观看，让他收尾。今天就这些，Jarvis，最后的话？很好。周四发布，周五安静。窗户问题、Priya薄荷、Lanternly报告仍等你。
