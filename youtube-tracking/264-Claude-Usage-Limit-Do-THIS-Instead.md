# Claude Usage Limit? Do THIS Instead!

- 原链接：https://www.youtube.com/watch?v=7r3zA6gVkho
- 时间：2026-12-23
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

即使只发短消息也常触及 Claude 用量上限？视频指出，真正的 token 消耗来自你没有输入的内容，并给出 10 个减少 token 使用的修复方法。内容还包括对流行省 token 工具的实测，以及如何检查用量，适合想延长 Claude 可用额度的用户快速参考。

## 要点

- 先拆解 token 到底耗在哪里，解释为何短消息也会撞到用量上限
- 优化输入与上下文：上传数据而非粘贴、避免巨大的命令结果、精简工具和规则文件、不同任务之间及时清理
- 调整模型与执行方式：选对模型、调低 effort 设置、把嘈杂工作移交子代理，并给 Claude 明确目标
- 测试附加组件及流行的省 token 工具，最后检查实际用量

## 全文转写稿

【字幕来源：YouTube 自动字幕（en-orig）】
Claude usage limit? Do this instead. Rationing Claude like it's your last bottle of water? Short messages, fewer questions, and you still hit the limit?You're cutting in the wrong place. The real drain is stuff you never typed. I'm using Claude code inside Agent OS today. That's our one dashboard where your AI models and your memory live together. Stick around because one popular token saver showed huge numbers on its own screen, and a real test told a very different story. A token is a small chunk of text, about four letters, and your usage is counted in them. Each time you send a message,Claude gets the whole conversation again. Your first message, every reply,every file it opened. In Claude code, every tool step sends it all once more.

I tested this and typed one word, hi. That word was two tokens, more than 60,000 tokens loaded before it. That's Claude's instructions, tool descriptions, your rules, and your skills. So you have three jobs. Shrink what loads at the start, keep junk out the chat, and match the brainpower to the task. Fix one, upload your data, don't paste it. Anthropic, the company behind Claude, tested this with a big table and 25 questions.Paste it into the prompt, it was about 91,000 tokens on every request, and Claude got seven right. Uploaded as a file, Claude could write a bit of code and look things up. It got all 25 right, and the run was about 12 times lighter. So attach your spreadsheet or sales export as a file

with code execution switched on. Claude can then pull what it needs without reading every row. This works in the Claude app, too. Fix two, stop giant command results from flooding your chat. Say Claude runs a test. It can get back thousands of lines when it only needed the one that failed. Anthropic's own guide suggests a hook, which is a little rule that runs at a set moment. It can pull out just the error lines from a huge log. That takes tens of thousands of tokens to hundreds. So, we built a mod called Token Saver. A mod is a small add-on that changes how Claude code behaves. You can use it inside Agent OS,and I'm using it in this video. I tested it on a noisy test run with 3,000 results and one failure. The raw result was about 71,000 tokens. With Token

Saver, it was about 1,400, and the failure and its reason were still there.That's one command, though. Your whole session won't shrink by that much.Still, lines you keep out never get sent again with later messages, and that helps in a long session. Here's how it works. When a result comes back huge,Token Saver keeps the top, the bottom, and the lines that mention a problem,plus a few lines after each one. It trims the rest before Claude reads it.

The full result is saved to a file, and Claude is told where to find it. It also handles giant files. The first time Claude tries to read one all at once,Token Saver stops it and tells it to search instead. If Claude truly needs the whole thing, it can ask again. You get a live meter, too, and a warning when your context passes 60% full. Context just means everything Claude is holding in the chat right now. Quick pause before I show you the next part. Inside the AI Profit boardroom, we've built a 30-day roadmap for setting this up step by step. It covers uploads, tool cleanup, your rules file, and model settings. You get the Token Saver mod with install steps. You also get the full Agent OS zip file ready to install. There are four coaching calls every

week. Bring your own setup, show us where you're stuck, and find out what's eating your tokens. Then fix it one habit at a time. Link in the description or go to aiprofitboardroom.com. Fix three, cut your pile of tools. Every app you connect, like email or a calendar, adds tools that need describing. A feature called tool search helps by loading the details only when Claude needs them. Anthropic reported up to 85%fewer tool tokens this way, and Claude code now does it by default. Still, type slash context to see what's up room. Then type /mcp and switch off the connections you aren't using. MCP is the plug that connects Claude to your apps.

Fix four. Trim your rules file. It's called claude.md and it loads every session. Anthropic says to aim for under 200 lines. Keep your everyday rules there. Move one-off jobs like a weekly report into a skill which only loads when it's needed. Fix five. Clear between jobs. When you switch to something new, type /clear. Clearing uses nothing. Halfway through a job,first ask for a three-line note on what you're doing, what you tried, and what's next. Clear, then paste it back. Token saver has a slash handoff command that helps. Want to keep going instead? Type /compact to sum up your chat. It has to read everything to do that, so don't wait until you're full. I like doing it around 60% at a natural break. After a long pause, Claude may need to process

the whole chat fresh. So clear first if you're starting something new. Fix six.Pick the right model. Anthropic's current advice is to use Opus, the heavier model, for most coding and multi-step work. Drop to Sonnet for lighter, clearly defined jobs. Use Haiku for simple helper tasks. Type /model to switch or pick Opus plan where Opus plans and Sonnet builds. Fix seven. Turn down the effort dial. Effort is how hard Claude thinks before it answers. Type /effort to change it. In one of Anthropic's coding tests with Opus, extra high solved about 97 tasks in 100 and low solved 87.

But extra high was close to seven times heavier to run. So use low or medium for simple stuff and save the top settings for hard problems. Fix eight.Move noisy work somewhere else. Hand jobs like reading docs or digging through logs to a sub agent. That's a helper with its own conversation and it sends back a short summary. It still uses tokens, so give it a smaller model for simple work. Be careful with agent teams. Anthropic says they use about seven times more tokens than a normal session when teammates run in plan mode.

Keep them small and shut them down when they're done. Fix nine. Give Claude a clear target. Improve this project sends Claude reading everywhere. Add a check to the login form in this file, sends it straight to the spot. Tell it what done looks like, such as a test that should pass. If it heads the wrong way, press escape, then type slash rewind to go back. Fix 10. Test your add-ons. This is the story I promised. Headroom shrinks what Claude reads. The project reports 15 to 20% fewer tokens for coding and much more on structured data. Ponytail pushes Claude to write less code and advertises about 54% less. When JetBrains tested it, they saw about 15% less code and tasks came out about 10%lighter. Caveman makes Claude talk in short bursts. It advertises 65% less

output and JetBrains measured about 8.5%.Then there's RTK, which trims command results and can report big reductions.But when JetBrains tested it on real agent work at low effort, the typical task got about 7.6% heavier. At high effort, there was no real change. Less text in one spot doesn't always mean less used overall. That goes for token saver too. Add one thing, do a normal job and compare. To check your number,type slash usage. On a Claude plan, it shows what's using your allowance, like skills, helpers, plugins, and connections, and it suggests changes.

And stop scheduled loops you don't need because they keep sending your context while you're away. You may see the number 80% thrown around for stacking these fixes. Treat that as the very top end, not a promise. If you're already careful, you'll see a smaller change. There's a window right now where most business owners haven't figured this out yet, and that window won't stay open forever. Inside the AI Profit boardroom, you get daily tutorials so you can learn one habit at a time as Claude changes. You get four weekly coaching calls where you can ask your own setup. You get a prompt library with ready starting points so your requests are clear, and you get the member map to find people near you who are learning this too, plus the full Agent OS zip file ready to

install with a complete 30-day roadmap. Link in the description or go to aiprofitboardroom.com.
