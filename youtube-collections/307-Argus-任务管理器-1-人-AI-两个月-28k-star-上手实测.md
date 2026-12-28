# Argus 任务管理器，1 人+AI ，两个月，28k star，上手实测

- 原链接：https://www.youtube.com/watch?v=Vzkwwnhb2ZY
- 时间：收集于 2026-12-21 · 发布于 2026-12-20
- 分类：AI模型/工具
- 板块：YouTube 收集

## 概括

三少科技实测开源 Windows 任务管理器 Argus：1 人与 AI 协作两个多月、开源不久已超 2.6 万 star，核心用 Rust 直读 Windows 原生 API、UI 由 GPU 硬件加速，60MB 便携版免安装。脚本实测显示它切页与排序比系统任务管理器快 2–7 倍、约 0.6 秒启动，但选中单行略慢；真正值得留下的理由是 30 天历史回溯、文件占用诊断和只读 AI 接口排查卡顿。作者提醒它尚无数字签名、自动更新可能走第三方代理、装驱动或替换系统任务管理器等深操作先别开，建议先当应急工具，等 1.0 正式版再决定是否永久替换。

频道：三少科技（@san-shao）

## 要点

- 背景：开源两个多月超 26,000 star，1900+ 提交几乎出自同一作者，其中 1200+ 记在 Claude 名下，是 1 人 + AI 做出的爆款；免费开源，兼容 Windows 10/11，便携单文件版约 60MB。
- 速度实测：空载时 Argus 切到性能页约 50ms（系统约 110ms+），切回进程页仍约 50ms（系统 380ms+，约 7 倍慢），按 PID 排序快约 2 倍；渲染高负载（CPU 40%–近 80%）时 Argus 稳在 60–70ms，系统切回进程页达 500ms。启动约 0.6 秒。
- 短板与口径：选中单行系统任务管理器约 30ms 反而更快，Argus 慢约 20ms（一两帧），日常基本无感；所谓“几十倍”差距取决于机器有多忙，作者在 20 线程桌面低优先级渲染下没复现笔记本上选行近 5 秒的情况。
- 三大王牌功能：①文件占用检查——把 OBS 正在录制的视频拖入即查出 OBS64 占用，并诚实提示有 11 个进程无法访问、结果不完整；②30 天历史回溯——框选曲线尖峰时段即列出最忙进程（如 38 个无头 Chrome、7 个 FFmpeg、Remotion）；③AI 只读接口——默认关闭，开启后 AI 只能读进程/性能/历史/服务/启动项，不能结束任务、改设置或看命令行、用户名、网络地址，作者接 Codex 成功诊断出当晚两轮 Remotion 渲染。
- 使用建议与风险：无数字签名，Edge 可能拦截需手动保留，作者已核对下载哈希一致；自动更新连不上 GitHub 会切第三方镜像/加速代理（对方可见本地 IP），建议关自动更新、手动更新；管理员运行、特权服务、内核传感器、替换系统任务管理器需驱动或改系统，先跳过。任务栏监控可看 CPU/内存占用，Ctrl+Alt+Esc 呼出不与系统 Ctrl+Shift+Esc 冲突。

## 全文转写稿

Hello everyone, welcome to San Shao Tech
. Most Windows users have likely
experienced this: your PC suddenly
freezes, so you quickly pull up Task
Manager to see who’s to blame, only to
find the Task Manager itself is lagging
, taking half a second just to switch
tabs. Logically, the tool meant to fix
lag shouldn't lag itself, which is why a
third-party Windows Task Manager called
Argus has recently gone viral on GitHub
. It’s been open-source for just over
two months and already has over 26,000
stars. I looked through its commit
history and was impressed: over 1,900
commits, almost all by the same author,
with over 1,200 of them credited to
Claude, meaning it was built alongside
AI. In other words, this is a hit
software created in just two months by a
developer working with AI. To be honest
, I was skeptical before testing it;
it’s just a task manager, so why is it
this popular? Is this AI-assisted system
tool all hype, or can it actually
outperform the built-in version? Today,
we’re going to put it on my rendering
machine and put it to a real, rigorous
test. If you’re interested in software
development, the approach behind this
project is well worth studying. In this
video, I’ll walk you through the
download, settings, and interface,
followed by three performance tests.
First, speed testing. I’ll use scripts
to compare its performance against the
system Task Manager while the PC is idle
and during video rendering. Second,
feature testing. I’ll check if features
like history tracking and file-locking
diagnostics, which the system tool lacks
, are actually useful or just gimmicks.
Third, AI integration, letting the AI
read its data to help me troubleshoot
why my PC is lagging. If you want to
jump straight to the testing, feel free
to use the timestamps on screen or skip
via the progress bar chapters.
Let’s take a minute to look at its
foundation. Argus can tout "speed" as a
selling point because of its
straightforward technology stack. The
core is written in Rust, it reads
Windows native APIs directly, and even
the UI is hardware-accelerated by the
GPU. It’s free and open-source,
compatible with Windows 10 and 11, and
includes a portable single-file version
that’s only 60MB.
With tools this new, I prefer to test
them on a small scale first, so I
downloaded the portable version directly
from the official site to use
immediately. Since it lacks a digital
signature, Edge may warn you that it
could harm your device, so you'll need
to manually click "Keep." To be safe, I
verified the downloaded file against the
hash provided by the developer, and they
were a perfect match. The first time you
open it, there’s a setup guide you can
skip, but I only modified two settings
here. First, turn on taskbar monitoring
; second, turn off automatic updates.
Why turn it off? Because when it can't
connect to GitHub, it automatically
switches to mirrors and third-party
acceleration proxies. The software
states that proxies are third-party
provided and can see your local IP,
though it does have a "GitHub only"
option. Personally, I think manual
updates are enough for utility software
.
As for running as admin, privileged
services, kernel sensors, and replacing
the system Task Manager—these require
drivers or system changes, so I suggest
skipping them at first.
Entering the main interface, the layout
is clean and intuitive with zero
learning curve. At the top are five
readings: CPU, Memory, Disk, Network,
and GPU. Below is the process list,
which can be grouped by app or expanded
to show all processes.
The top search bar is versatile; you can
search by name, PID, path, or even
services. Click on a process, and its
detailed information appears on the
right. It includes all the features of
the system Task Manager—processes,
performance, services, and startup items
—plus network connections.
It also includes some extra thoughtful
details. For example, the CPU details
include an additional power consumption
curve. If a startup item's file is
missing, it flags it as non-existent,
making it easy for you to clean up.
There is also a main settings page,
used to manage the small monitors on the
desktop and taskbar.
Now that we've seen the interface, let's
get to the real test. The author
provided their own data in the docs:
switching tabs or sorting takes tens of
milliseconds, while the system Task
Manager takes hundreds. When the
computer is under load, the gap can
widen to dozens of times. Is the
official data accurate? Let's write a
small script to test it ourselves. The
logic is simple: start the timer the
moment the mouse clicks. The script
watches that area on the screen and
stops the timer as soon as the frame
changes. It checks every 27 milliseconds
, so there's a margin of error of about
plus or minus 27 milliseconds. To avoid
outliers, we test each action three to
six times and take the median value. We
test four common actions: switching from
the process page to the performance page
, then back. Sorting by PID, and
selecting another row in the list. When
the PC is idle, switching from process
to performance takes Argus 50ms, while
the system Task Manager takes over 110ms
. Switching back to the process page,
the gap widens significantly. Argus
stays at 50ms, while the system Task
Manager takes over 380 ms—seven times
slower. Argus is also twice as fast at
sorting by PID, but there's a twist: the
system Task Manager wins when selecting
a row. It only takes about 30
milliseconds to change color almost
instantly upon clicking, while Argus
takes an extra frame or two, about 20
milliseconds slower to show the
selection. At this point, you might ask
, can a human really tell the difference
between a few tens of milliseconds and a
few hundred? There is a common rule in
interaction design: anything under 100
milliseconds is perceived by the brain
as instantaneous. At 300 to 400
milliseconds, you can definitely feel a
slight stutter. So, that lag when
switching back to the process page is
genuinely noticeable. The 20-
millisecond delay in selecting a row is
basically imperceptible in daily use.
Next, let's turn up the heat and really
make the computer work. I had this
rendering machine process one of our
past videos, with CPU usage between 40%
and nearly 80%. This is how it behaves
during heavy lifting. Under high load,
Argus is very stable, slowing down by at
most a dozen milliseconds, staying in
the 60 to 70-millisecond range. The
system Task Manager is even slower at
switching pages, jumping to 500
milliseconds just to get back to the
process tab. A half-second stutter is
already quite obvious. However, it still
takes just over 30 milliseconds to
select a row; it wins again. So why did
the author find that selecting a row in
Task Manager takes nearly five seconds
on a laptop? There's a difference of
dozens of times, yet we didn't measure
that. I suspect it’s because we’re using
a 20-thread desktop and the render is
running at a low priority, so the system
can still keep up. So, being dozens of
times faster depends on the context—it
all depends on how busy your computer is
. Finally, I went ahead and tested the
launch speed. From the moment of
double-clicking to the process list
fully populating. Tested three times,
each was around 0.6 seconds; it’s
basically an instant launch, similar to
the 0.7-second result the author got.
After testing the speed, to be honest,
if a tool only switched pages a fraction
of a second faster, that wouldn't be
enough for me to keep it. What actually
makes it worth keeping is that it
addresses several pain points the system
Task Manager has always ignored. The
first pain point is identifying what is
using a file. Usually, when you want to
delete a file or eject a drive, Windows
often claims the file is in use without
telling you which program is holding it
. While rendering was running, I dragged
the video file OBS was currently
recording directly into Argus. It
immediately caught that OBS64 was using
it. There is another detail I really
like: it honestly warns you at the
bottom that the results are incomplete,
as 11 processes could not be accessed.
This kind of design, which doesn't
pretend to know everything and clearly
states what it couldn't find, makes it
feel much more reliable to use. The
second, even more impressive feature is
history recall, storing up to 30 days of
data—like a dashcam for your computer.
While the system Task Manager also has
app history, it only tracks cumulative
CPU time and network usage. When your PC
suddenly goes crazy, you can never tell
what caused it. But in Argus, you can
look back after rendering, see two clear
spikes on the CPU curve, and drag to
select those 15 minutes.
It immediately lists the busiest
processes: 38 headless Chromes, seven
FFmpegs, plus Remotion. Anyone can tell
at a glance that this machine was just
rendering video.
If the previous points were just
upgrades to traditional tools, this
third feature is truly characteristic of
our era. Not only was it built alongside
AI, but it includes an API specifically
for AI to query your computer directly.
There’s an AI access toggle in the
settings, which is disabled by default.
The boundaries are strict: once enabled
, AI can only read. It can see processes
, performance, history, services, and
startup items, but cannot terminate
tasks, change settings, or access
command lines, usernames, or network
addresses. Turning it on gives you a
command line.
I connected it to Codex in my terminal.
Then I simply asked it in plain English
: "Why was this computer so busy between
9:25 and 9:40 tonight?" It automatically
called six Argus tools. It provided a
diagnosis in about a minute. There were
two high-load bursts during that time,
with CPU hitting 77%and memory over 43GB
, matching the timing of the FFmpeg and
headless Chrome processes. However, it
initially ranked them by individual
process, so it claimed the virtual
machine running in the background was
the biggest CPU consumer. I followed up
by asking it to aggregate processes with
the same name. It looked like it was
running some kind of program. This time
, it scanned for another 40 seconds.
After merging identical processes, the
busiest were the headless Chrome
instances, suggesting Remotion ran two
rounds of video rendering. Exactly right
. I was indeed using Remotion to render
video at that time. Even more
interesting, it added that based solely
on this Argus log, it couldn't determine
which specific project was rendered. It
doesn't hallucinate; it sticks to facts
. Plus, Argus records who accessed the
data and when. After checking the issue
, one command deletes the configuration
. Flip the switch off, and it's
completely clean. Back when PCs would
inexplicably freeze, most people could
only stare blankly at a screen full of
English processes. Now, by safely
providing read-only data to AI, the
barrier to troubleshooting has been
significantly lowered.
If you keep the taskbar monitor enabled
, it shows CPU and memory usage in the
bottom right corner, and you can hover
over it to see exactly what's hogging
resources. No matter which window you're
in, press Ctrl + Alt + Esc to pull up
the main interface, and press it again
to hide it. The system task manager uses
Ctrl + Shift + Esc by default, so they
don't overlap, meaning no conflict with
veteran users 'muscle memory. Finally,
let me give you an objective summary.
Argus is undeniably fast—switching pages
and sorting is two to seven times faster
than the built-in tool, opening in just
0.6 seconds—but for details like
selecting a single row, the system task
manager is still faster. The so-called
dozens-of-times speed gap really depends
on how busy your computer is. Beyond
just speed, what really keeps me using
it are these three trump cards: history
tracking, file occupancy checks, and
AI-assisted diagnostics. Of course,
before trying it out, be aware that it
currently lacks a digital signature, so
your browser might flag the download.
Updates route through third-party
proxies if GitHub is unreachable, and it
performs deep operations like installing
drivers or replacing the system task
manager. There's no need to rush into
enabling those features right now; wait
until you actually need them. My
recommendation is clear: download the
60MB portable version and keep it as an
emergency stethoscope for your PC. When
you encounter undeletable files or your
PC suddenly lags, it's incredibly handy
to just open it and take a look. As for
whether to permanently replace the
system task manager, you might want to
wait until the 1.0 official version is
out before deciding. When your PC
suddenly lags and the fans spin out of
control, what methods do you usually use
to catch the culprit? Feel free to share
your thoughts in the comments section.
I’m Mountain Tech, see you in the next
one.
