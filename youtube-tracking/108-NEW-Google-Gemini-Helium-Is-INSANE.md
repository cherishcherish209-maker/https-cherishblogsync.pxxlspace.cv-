# NEW Google Gemini Helium Is INSANE! 🤯

- 原链接：https://www.youtube.com/watch?v=LLpIrq6X11E
- 时间：2026-12-22
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

Julian Goldie SEO 介绍 Google 新发布的 Gemini Helium，一款为同时运行多个助手而设计的 Gemini 模型，并用它完成四个实际构建。视频看点包括并行子代理制作 Ad Wall、把 60 页客户文档转成带页码引用的演示稿、与 Gemini Hydrogen 的 Token Race 对比，以及批量生成五条 hook 脚本，同时还讲解 brief 写法、thinking levels 和防止编造的检查方法。

## 要点

- Gemini Helium 的核心定位是同时运行多个 helpers，视频对比了子代理的旧做法与新做法。
- Build 1「Ad Wall」由四个并行 subagents 加一个 checker 完成；Build 2「Brief to Deck」把一份杂乱的 60 页客户文档转成演示稿，且每条要点都标注来源页码。
- Build 3「Token Race」将 Helium 与 Gemini Hydrogen 对比并展示真实数字；Build 4「Script Batch」批量生成五条 hook 脚本。
- 视频还提供四部分 brief 的写法、thinking levels，以及一个防止模型编造内容的检查方法，并讨论安全、工具选择和三个疑问。
- 需注意数据口径：Helium 的相关数字来自 Google 自身测试，作者的 Token Race 每项任务只跑了一次，属于小规模测试。

## 全文转写稿

【字幕来源：YouTube 自动字幕（en-orig）】
This is Google Gemini Helium, the new
Gemini model that does four jobs at the
same time, and I'm going to show you
what it builds for your business. Google
just released [music] it, and it's
already inside the Gemini app, Google AI
Studio, and Google [music] Anti-Gravity.
In this video, you'll see Gemini Helium
make a wall of ads, turn a messy 60-page
client document into a finished slide
deck, race against its older brother so
you can see the real numbers, and write
a whole batch of faceless channel
scripts in one go.
You'll learn what Gemini Helium does,
how to use it today, and how it saves
you time and tokens while you get more
done for your customers. Stick with me,
because near the end, I'll also show you
the one check that stops it from making
things up. Let's get into it. Let me
start with what actually happened.
Google announced Gemini Helium on the
18th of December. It's a new model in
the Gemini family.
A model is the AI brain that does the
thinking, so every time you chat with
Gemini, a model is answering you. Google
says Helium is built for high volume
work, for running many helpers at once,
and for everyday tasks that have lots of
steps.
It builds on Gemini Hydrogen, which was
the model before it. Google says Helium
matches Hydrogen's top intelligence
score while using over 40% fewer output
tokens. A token is roughly four
characters of text, and the AI reads and
writes in tokens, so fewer tokens means
less to wait for and less of your plan
used up.
Google also says it finishes coding
turns up to two times faster at its
highest thinking setting. Those numbers
come from Google's own tests, so treat
them as Google's claims. And later in
this video, I'll run my own race so you
can see real numbers on your screen.
Here's how Google scored it. On Zapier's
automation bench, which tests multi-step
business workflows, Helium scores 52%,
and Google says ahead of some larger
models. On the artificial analysis
intelligence index, it scores 55, up
from 50 for hydrogen. It has a 1 million
token context window, which means you
can hand it a very long document and it
can hold all of it in mind at once. And
Google brought back a minimal thinking
level for the API, so quick routine jobs
run fast and light.
Now, here's where you can use it today.
In the Gemini app for all users. In AI
mode in Google Search for Google AI Pro
and Ultra subscribers. In the Gemini
API, Google AI Studio, and Google
Anti-Gravity if you build things. And
it's now the default model for the new
Gemini agent that launched earlier this
week.
So, that's the news and it's built for
the pile of repeating jobs you already
have. If you want the exact systems
behind everything you're about to see,
they're inside the AI Profit boardroom.
You get the Gemini Helium systems from
this video, the agents, every prompt,
the skills, the automation template, the
step-by-step training, and a 30-day
roadmap.
That means a week of ads in one pass,
client decks in minutes and fewer wasted
tokens. Over 3,900 members are in there
with live coaching calls and daily
updates.
Search the code g o o g a i 1219 in the
classroom. And if you want to learn how
to make videos like this one, that's
inside too.
The link is in the comments and
description or go to
aiprofitboardroom.com.
Now, let's understand the big idea first
because it makes everything else click.
The big idea is the sub agent. A sub
agent is a helper that an AI assistant
can send off to do one small job on its
own. Think of a manager with four
assistants.
The manager reads your brief, splits it
into four parts and sends one assistant
to each part. All four work at the same
time. Then the manager checks the
results and puts them together.
That's parallel work, and it's how a
small team beats one very busy person.
Google says Helium is especially good as
the parallel helper, running research,
file lookups, and building tasks while a
larger model plans the harder work.
So, you can think of Helium as the fast,
careful assistant that you can run four,
five, even more of at once. Here's the
old way and the new way. The old way
looks like this.
You write one prompt for one ad. You
wait, you copy the result somewhere, you
write the next prompt for the next ad.
You repeat that 10 times and an
afternoon is gone.
Plus, every long chat rereads
everything, so you burn through your
plan quickly. The new way looks like
this. You write one brief, the helpers
split the job and run side by side.
A checker looks at each result against
your source facts. You come back to a
finished batch. The same afternoon
becomes a few minutes of waiting, and
the whole thing uses fewer tokens
because Helium does the same work with
less output.
Now, let's build. The first build is the
ad wall. Imagine you run an online store
that sells candles and home goods. You
need fresh ads every week, and making
them one at a time takes forever.
So, I open Google Anti-Gravity and I
pick Gemini Helium as the model.
Anti-Gravity is Google's app where an AI
builds things for you, and it can run
helpers in parallel. I give it one
brief. The brief points at a product
sheet with the real facts about each
candle and asks for four ads, one per
candle, each in its own scene.
A cedar forest at dusk, a sea cliff, an
amber fireplace, and a citrus grove.
Now, watch the screen. Four helpers
start at the same moment.
One makes the cedar dusk ad. One makes
the salt fig ad. One makes the amber
hearth ad. One makes the citrus grove
ad. Each helper makes a finished
animated ad page with the product name,
one benefit, and a shop now button. On
the wall, the four ads sit next to each
other, and they all finished in the same
pass. Then comes the part I care about
most. A fifth helper, the checker, reads
every ad and compares each claim to the
product sheet. An ad that matches the
sheet gets a green stamp, and anything
that doesn't gets an amber flag.
That's how you stop an AI from inventing
facts about your product. Here's the
exact brief to use. Tell it the product,
the audience, the real facts only, and
say, never add a claim that isn't in the
facts.
Then tell it to run four helpers, one
per ad, and one checker at the end.
That's it. You'll see the model in the
picker at the top of Antigravity. If
Helium isn't listed for you yet, it's
rolling out, so try again later or use
the model that's there. What you get is
a set of ads in one pass, a record of
what the checker verified, and the same
method for any product by changing the
sheet. If you sell online, that's more
ads tested, more customers finding you,
and your evenings back.
The reference code for this build is g o
o g a i 1219-01.
Build number two is the brief to deck.
This one is for agencies and
consultants. Imagine a marketing agency
that gets a long, messy client document.
It has meeting notes, old results,
pasted emails, and half-finished plans.
60 pages of it. Normally, someone reads
it all, makes notes, and builds a deck
by hand. Gemini Helium has that 1
million token context, so it can hold
the whole document at once.
I send the document to Gemini Helium
through Google's API, the same model you
can pick in Google AI Studio. Then I ask
for one thing, an eight-slide client
deck where every bullet has to name the
page it came from.
I hid 10 facts on 10 different pages so
I can check whether it finds them.
Here's what came back. On screen, the
pages fan out. The key facts light up,
and fact shows its page number so you
can check it in a second. Then the deck
builds. It took about 14 seconds and all
10 hidden facts were cited at the right
page with nothing invented.
Google shows this same kind of job in
its own announcement where Helium turns
a PDF portfolio into an editable Google
Slides deck and keeps the original
artwork. So you're not guessing whether
this kind of work is possible. You can
see Google do it and then you run it on
your own documents. Here's the prompt.
Read the whole document.
Give me a one-page summary, the five
most important facts with page numbers
and a slide outline for a client call.
Flag anything that is unclear or missing
and don't guess.
That last line matters. Google says
Helium flags unverified details and
risky assumptions instead of making them
up. And in their tests, it cut made-up
claims nearly in half compared with
Hydrogen.
For you, that means a client deck in
minutes and you can trust it because
every fact points to a page. The
reference code is GOOGAI1219-02.
Build number three is the token race.
This is the one for anyone who keeps
hitting their plan limit. If you've ever
run out of usage in two days, you know
the feeling. So let's test Google's
claim with a real race. I built a race
page called Token Race, which is our own
animated view of the real runs I did
through Google's API. So every number on
it comes from those runs. It has two
lanes. On the left, Gemini Hydrogen. On
the right, Gemini Helium. I give both
lanes the same three business jobs.
Write ad lines for five candles. Check
ad claims against a product sheet. Turn
a brief into page by page copy. Each
lane has a timer and a token counter.
Watch the two counters. Whichever lane
finishes first, the counters tell you
the real story because speed is only
half of it. The other half is how many
tokens each one used to the job done.
I'll show you the real numbers from my
run on screen exactly as they came out.
In my run, Helium won one of the three
jobs on both time and tokens, and on the
other two, it came out a little slower
and used a few more tokens. That's one
run each, so it's a small test and your
jobs may differ. Google's claim is over
40% fewer output tokens at the default
setting. So, here's what to watch for.
If the Helium lane finishes with a
clearly smaller output counter and a
faster timer, you have a reason to
switch your high volume jobs over to it.
If the numbers are close for your kind
of work, you've learned that too, and
that's worth knowing. Either way, you
get an answer based on your own jobs and
not on anybody's marketing page. Here's
how you set up your own race. Pick three
jobs you do every week. Run each one on
the older model, then on Helium. Write
down the time and the tokens. That tiny
test shows you where to save. Build
number four is the script batch.
This is for anyone who makes faceless
videos, which is what a lot of our
members are doing. Imagine you run a
faceless channel for online store owners
and you need hooks for the next five
videos.
Normally, you write them one at a time.
With Helium, you ask for five at once.
Each helper takes one angle, a mistake,
a secret, a before and after, a
challenge or a question, and writes a
30-second hook with a line on why it
works.
Then the checker reads all five, flags
repeated opening words, and marks any
claim that isn't in your channel brief.
The five scripts finish together. You
pick the best ones and move on.
That's a content batch in minutes
instead of a whole morning. And it works
for any niche, from software tools to
coaching to online shops. Here's why
this matters for your results.
More videos means more chances to be
found. Faster scripts means you use your
time on the parts only you can do, like
choosing the angle and talking to your
audience.
Let me show you how to a brief that gets
good results, because this is where most
people lose time. A good [clears throat]
brief has four parts. First, the job in
one sentence.
Second, the real facts and only the real
facts. Third, what the finished piece
should look like, such as a headline, a
caption, and a picture scene.
Fourth, the rule that stops invention,
which is never add a claim that isn't in
the facts. Put those four parts in every
brief and your results get sharper and
you use fewer tokens on rewrites.
Now the thinking levels. Gemini Helium
lets you choose how hard it thinks. At
the minimal level, it answers quickly
and lightly, which is perfect for
routine work like sorting messages,
tagging documents, or writing short
captions.
At higher levels, it thinks longer,
which is better for planning, hard
problems, and anything with many steps.
A simple habit works well. Use minimal
for the boring, high volume jobs. Use
the default for most work. Save the
highest level for the few jobs where
being right matters most. That habit
alone keeps your usage down. Here are
more ways members can use this based on
the pile of work they already have. If
you run a software product, point
helpers at a list of support questions
and have them draft answers with a
checker comparing each answer to your
help pages. If you're a coach or
consultant, give it a long call
transcript and ask for the three
decisions, the open questions, and a
follow up outline. If you sell online,
ask for product descriptions in a
consistent voice across 100 items with a
checker for facts like size and
material. If you run a marketing agency,
use it for monthly client reports,
turning rows of results into a short
explanation the client will actually
read. If you make faceless videos, use
it for hooks, outlines, and title
options, then keep your own judgment for
which one goes out. Every one of those
is the same pattern. Pile of similar
work, one clear brief, helpers side by
side, a checker at the end, and your own
before it goes live. I should mention
what Google says about speed and safety,
because that matters when helpers work
on their own. Google reports that Helium
resisted prompt injection attacks better
than its older model.
A prompt injection is when hidden text
on a web page tries to trick an AI into
doing something you didn't ask. On Gray
Swan's benchmark, only 1.3% of attacks
worked, compared with 3.7% for Hydrogen.
That's Google's number from a
third-party test, and it's a good reason
to keep a checker step and keep your own
approval before anything goes live. Now,
let's talk about where each tool fits.
Use the Gemini app when you want a quick
answer, a summary, or a rewrite. Use
Google AI Studio when you want to try a
model with your own documents and
settings.
Use Google Anti-Gravity when you want
helpers to build things like the ad
wall. You don't need all three on day
one. Start with the one that matches
your biggest pile of work.
Let's cover a few doubts you might have.
Doubt one is that this sounds technical.
It isn't. Every build you saw starts
with a plain sentence, the same way you
brief a person.
If you can write an email, you can write
the brief. Doubt two is whether this
will work for your business. The pattern
is simple. If you do the same kind of
job many times, helpers can do them side
by side.
Ads, documents, scripts, reports,
product pages, outreach drafts, pick the
pile you have. Doubt three is whether
you can trust what it makes. That's why
the checker step exists. Make every
claim point to a source. Keep your own
yes before anything goes out to a
customer. So here's what you can do this
week.
Step one, open the Gemini app or Google
AI Studio and pick Gemini Helium if you
can see it. Step two, choose one pile of
repeating work, like 10 ad angles, a
stack of client documents, or a week of
scripts.
Step
write one clear brief with real facts
only and ask for a checker at the end.
Step four, run the same job on your
older model and on Helium and write down
the time and the tokens, one task at a
time.
If you want help running this in your
own business, join the AI Profit
Boardroom. You get the ad wall, brief to
deck, token race and script batch
systems, the agents, the exact prompts,
the skills, the automation template, the
training and a 30-day roadmap.
You get faster ads, faster client work
and more leads from the same hours. Over
3,900 members, live coaching calls and
daily updates are waiting.
Search g o o g a i 1219 to find it all.
And if you want to learn how to make
videos like this one, the faceless video
system is inside the AI Profit Boardroom
too.
The link is in the comments and
description or go to
aiprofitboardroom.com.
So that's Gemini Helium. It's the new
Gemini model that runs helpers side by
side.
Google says it uses over 40% fewer
output tokens than Hydrogen at its
default setting. It reads very long
documents and it flags what it isn't
sure about. It's in the Gemini app,
Google AI Studio and Google Anti-Gravity
today. And you saw four builds, the ad
wall, the brief to deck, the token race
and the script batch, so you can copy
the pattern for your own business.
Drop a comment and tell me which Gemini
Helium build you're running first, the
ad wall for your store or the brief to
deck for your clients. I'll see you in
the next one.
