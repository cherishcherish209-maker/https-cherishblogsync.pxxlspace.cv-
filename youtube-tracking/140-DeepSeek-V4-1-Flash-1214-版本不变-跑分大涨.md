# DeepSeek V4.1 Flash 1214，版本不变，跑分大涨

- 原链接：https://www.youtube.com/watch?v=DqBO2jBaNf8
- 时间：2026-12-14
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

DeepSeek V4.1 Flash 1214 当晚发布：版本号不变、只把日期从 1017 换成 1214，价格不涨，网页/App/API 全更新且权重继续开源，官方称更自主、更高效，终端操作分从 39 涨到 61。三少科技发布一小时后用五个问题拆解：涨了多少、是否追上旗舰、是否真变快、电脑操控怎么用、首批用户做出了什么，结论是同价做得明显更多、追上上一代闭源旗舰但仍落后最新 Astra/Opus，真正的创新是学会操控电脑和并行调用多个工具。

## 要点

- 五项官方跑分全涨：终端任务 39→61、终端研究 11→46（四倍）、代码修复 4.9→13.1、独立操控电脑 75→83、清华 65 道研究级数学 43→66；均为 DeepSeek 自测，编码任务用 CloudCoder 跑
- 不是新模型：三版配置文件相同，总参 5500 亿+、每次只激活 80–160 亿故称 Flash，靠持续训练提升；训练用了英伟达与华为昇腾 950DT，写芯片算子通过率 50%→65%、速度快 3 倍以上
- 与旗舰差距：通用分 61.1 约等于上一代闭源旗舰，代码修复全表最高，电脑操控接近 Opus，研究与数学明显落后；网传对比图有数字张冠李戴，看跑分要看谁测的；价格每百万输出 token 0.60 美元 vs Astra 40 美元
- 变快靠并行工具调用：以前逐个等结果、现在一次发多个，官方编程任务 40 多分钟压到 20 分钟内；但最高档思考久仍显慢，有人等 53 分钟茶壶还散架，token 速度不等于任务速度
- 电脑操控三种接法：DeepSeek 自家插件开启、Codex 选 DeepSeek 模型输 addcomputer、Claude Code/Cursor 装官方 MCP；需 macOS 14+ 或 Windows 11，付款输密码等步骤建议自己来；首批作品有 8 元跑 1.5 小时的秦始皇统一六国教学视频、2.35 美元的 3D 陀飞轮表

## 全文转写稿

[00:00] It opened JD.com on its own, picked out a keyboard, mouse, and monitor, checked
[00:03] buyer reviews, asked customer service, and stopped right before checkout,
[00:07] waiting for you to pay. It opened Blender to build a room, switched to
[00:10] Photoshop to create a poster, and after being shown a few reference videos, it
[00:13] used 3D to replicate a robotic hand solving a Rubik's cube. These are all
[00:17] from the new model DeepSeek just released tonight: DeepSeek V 4.1 Flash
[00:21] 1214. At 8:30 PM Beijing time, the official account posted that it is more
[00:24] autonomous and more efficient. Terminal operation scores rose from 39 to 61,
[00:28] with no price increase at all. The website, app, and API have all been
[00:32] updated to the new model, and the weights remain open-source. The internet
[00:36] is buzzing; some are asking if Liang Wenfeng forgot that he released a "
[00:39] Flash" version. Others are saying it might have been the Pro version released
[00:42] under the Flash label. Yet the version number hasn't changed at all; only the
[00:46] date shifted from 1017 to 1214. The official statement admits it still lags
[00:50] behind the top closed-source models, so for the same price, how much did it
[00:53] really improve? Hello everyone, I am San Shao Tech. In this episode, we’ll
[00:57] understand it through five questions. Just over an hour after the launch, I’ve
[01:01] reviewed the official documentation, benchmark tables, and the first wave of
[01:03] user tests. First question: how much has it actually improved? Compared to the
[01:07] 1017 version from two months ago, the official figures show increases across
[01:10] all five benchmarks. Terminal tasks went from 39 to 61 points; terminal-based
[01:14] research tasks went from 11 to 46, a fourfold increase; code fixing went from
[01:19] 4.9 to 13.1. Operating a computer independently went from 75 to 83 points
[01:23] ; on 65 research-level math problems from Tsinghua University, it went from
[01:27] 43 to 66 points. Note that these were all tested by DeepSeek itself. The
[01:30] coding tasks were run using CloudCoder. So, is it a brand new model? No. The
[01:35] configuration files for all three versions are identical. The official
[01:38] specs for this generation state a backbone of over 550 billion parameters
[01:41] , using only 8 to 16 billion at a time, so it's called "Flash," but it's
[01:45] certainly not small. This improvement comes from continued training of the
[01:48] same model. One detail: this version was trained using both NVIDIA and Huawei
[01:52] Ascend 950DT chips. The team also conducted a special internal test,
[01:55] having it write operators for generated chips. The previous version had a 50%
[01:58] pass rate; this version is at 65%. The resulting operators also run more than
[02:01] three times faster than those of the previous version. The official
[02:04] explanation is that this is preparation for the model to train itself in the
[02:06] future. The second question: has it really caught up to the flagships? Let’s
[02:09] open the columns for its rivals in the official chart. General-purpose scores
[02:13] are 61.1, similar to OpenAI’s previous-gen GPT-4o, five points lower
[02:17] than Claude 3 Opus, and seven points behind Kimi k 1.5. In the coding repair
[02:21] category, it’s the highest on the entire chart. Computer use is slightly higher
[02:25] than GPT-4o and lower than Opus, but it’s still significantly behind in
[02:28] research and math. Math is 20 points lower than GPT-4o, and remember, the
[02:32] chart is comparing it to OpenAI’s previous generation. The GPT-4o Astra
[02:35] released the day before yesterday isn't even in the chart. On third-party
[02:38] leaderboards, Astra’s general-purpose score is 66.7. There’s a comparison
[02:42] chart circulating quickly online. It claims GPT-4o Astra scores 68.2. But on
[02:47] third-party leaderboards, 68.2 is actually Kimi’s score. I couldn't find
[02:51] the source for several other numbers in that chart, so always check who
[02:54] conducted the testing when looking at benchmarks. My conclusion: it has caught
[02:57] up to the previous-gen closed-source flagships in coding and general tasks,
[03:01] is close to Opus in computer use, and trails in research and math, but the
[03:04] price is just a fraction of theirs. For the same 1 million output tokens, it’s $
[03:09] 0.60, while GPT-4o Astra is $ 40. The third question: is it actually faster?
[03:14] The company says the biggest change this time is parallel tool calling.
[03:17] Previously, it would call one tool, wait for the result, then call the next; now
[03:21] it can send several out at once and wait for them together. On this official
[03:24] chart, at the highest setting, a programming task took over 40 minutes on
[03:27] the last version, but under 20 minutes on this one, with a higher score.
[03:31] same goes for general tasks: time reduced by a third, score increased by
[03:34] over 20 points. Users also tested it: with the same prompt in DeepSeek’s own
[03:38] harness, the last version took 40 minutes, while this one took 27, costing
[03:42] about the same, roughly 50 cents. The new version has many more visual details
[03:46] , but some users still say it's slow. For a one-sentence short animation, it
[03:49] thought for 18 and a half minutes, and someone else waited 53 minutes, only for
[03:52] the resulting teapot to fall apart. Some ask: if it can output over 200 tokens
[03:56] per second, why is it still so slow? The reason is that token speed doesn't equal
[03:59] task speed; at the highest setting, it thinks for a long time, and
[04:02] parallelization only saves time spent waiting for tools. Some on foreign
[04:06] forums ask: shouldn't calling multiple tools at once be the job of the external
[04:09] framework? Actually, you need both: the model must learn to plan multiple steps
[04:13] at once, and the framework must support concurrent execution. So if you want it
[04:16] to be fast, external tools must also support concurrent execution, like the
[04:20] new version. Question four, how does it operate your computer? Back to the demo
[04:24] at the beginning, it was actually just helping me put together a keyboard,
[04:27] mouse, and monitor set, with a total price under 3000. The monitor needs to
[04:30] be 27-inch 2K, and the mouse and keyboard should preferably be wireless.
[04:33] Compare several sellers for a better price. Ask customer service if you have
[04:35] questions, and don't pay when placing the final order. Its principle is to
[04:38] watch your screen, decide where to click , what to type, where to scroll, and
[04:41] then have the tools on your computer execute it. After execution, it checks
[04:44] the screen again to decide the next step . The official statement is that this is
[04:47] the first version specifically trained to operate a computer. The previous 1017
[04:50] version and WisePro were not recommended for such use. There are three ways to
[04:54] use it if you want to. First, DeepSeek's own, just enable it in the plugins.
[04:58] Second, Codex; select the DeepSeek model and type "addcomputer". Third,
[05:02] ClaudeCode and Cursor require installing an official MCP. System requirements are
[05:07] macOS 14 or higher, or Windows 11. It will get stuck if Windows locks the
[05:10] screen or pops up an administrator confirmation. A final reminder: in the
[05:13] official version, it will ask for your permission before using any app. Before
[05:17] clicking "Agree," see clearly which app it is; steps like paying or entering
[05:21] passwords are best done yourself. Question five, what did the first batch
[05:24] of users create with it? The most interesting one is this: an educational
[05:28] video about Qin Shi Huang unifying the six states. Dynamic maps, advance arrows
[05:31] , subtitles, voiceover, and background music. The creator said he did it all
[05:35] himself, it ran for an hour and a half, and cost about 8 yuan.
[05:39] >> In 230 BC, King Zheng of Qin led his troops east, starting the war of
[05:42] unification, with Han being the first to bear the brunt.
[05:45] >> The creator's critique was that the script still carried a hint of
[05:48] artificiality. This foreign netizen did a comparison with the same prompt and
[05:51] settings, only changing the model. The left is the new version, the right is
[05:54] the previous version. He said the token usage was similar, but the results were
[05:58] underwhelming; it hadn't improved. Another person connected it to
[06:01] ClaudeCode with just one sentence: "Use Three.js to create a 3D mechanical
[06:05] tourbillon watch." It requested back and forth 169 times, using over 38 million
[06:09] tokens. The user said the bill totaled two dollars and thirty-five cents. A
[06:12] person riding a bicycle while holding a teapot is everyone's favorite test
[06:15] prompt. This netizen compared it with Gemini and the local Qwen; the new
[06:18] version finished it in five and a half minutes on the first try. Running it
[06:22] again with a more detailed prompt added depth, headlights, and a night scene.
[06:26] The user's verdict is that it beat the local Qwen but is still a bit behind
[06:29] Gemini. Someone even just gave a single sentence, asking for a video of a teapot
[06:33] riding a bicycle. The creator said it cost about ten cents and took thirteen
[06:36] minutes. Interestingly, this creator's bio mentions they are a research intern
[06:40] at Alibaba Qwen. Of course, some are skeptical; a user tried it in their own
[06:44] product and said it's barely different from the boss without "thinking mode"
[06:47] enabled, just more fun at first. To sum up, first, for the same price, it
[06:51] certainly does a lot more. Second, it’s a stretch to say it caught up with the
[06:55] flagships; it caught up to the previous generation, but still trails the latest
[06:58] Astra and Opus. Third, the real innovation is its ability to operate a
[07:02] computer, and it’s learned to use multiple tools at once to get work done
[07:05] . If you want to try it, the web and app versions are already updated; you don't
[07:09] need to change the API model name, the pricing is the same, and the weights are
[07:12] available on ModelScope and Hugging Face . Which software do you most want it to
[07:16] operate for you? Let me know in the comments. If you're interested, in the
[07:19] next episode, we'll test for ourselves just how reliable it is at using a
[07:22] computer.
