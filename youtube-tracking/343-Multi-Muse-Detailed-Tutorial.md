# Multi Muse Detailed Tutorial

- 原链接：https://www.youtube.com/watch?v=ssrrOZW5v2w
- 时间：2026-12-12
- 分类：追踪视频·白嫖云实验室 Free Cloud Lab
- 板块：YouTuber 追踪

## 概括

这是一套把多个 Muse 接入同一个 coordination hub 的完整教程：lead（muse-main）只拆分、派工和验收，muse-2 至 muse-5 按各自 capabilities 并行认领任务、串联 review，形成真实的任务队列而非群聊。视频按八步推进——部署 hub、创建身份、二维码交接 token、发送完整 prompt、逐个验证、日常派工、扩容/吊销与排障——每节都设 checkpoint，看点在于独立 token、权限矩阵、quota-first 派工和按状态码排障等可落地的协作边界。

## 要点

- 只建一个 hub 并让所有 Muse 连同一地址：推荐 Cloudflare Workers（免维护、跨账号可连），自托管可选 VPS 但必须配 HTTPS 反向代理；部署后先 health check，无 token 读状态返回 401 属正常。
- 先定角色再动手：muse-main 负责分配与验收，muse-2/3 做 coding 与 research，muse-4 加 review，muse-5 加 browser；每人独立 token、名字唯一，capabilities 须精确匹配才能认领，并发先设 1。
- 共生成 6 个 token（owner + 5 个 Muse）存入密码管理器，身份 JSON（name 绑定 token、capabilities 为上限、concurrency）写入 hub secret；checkpoint 是四项 auth matrix：旧 shared token 401、owner 读 summary 200、worker 403、冒名认领 403。
- token 用本地生成的二维码逐个经 secure entry 交接、用后删除，绝不进聊天或 repo；prompt 全文复制只改 name、capabilities、hub URL 三处，含 5 分钟自动认领循环、60 秒 heartbeat（300 秒无心跳任务重排）和 claim_id 凭证规则。
- 逐个验证时用临时 exclusive capability 定向派只读测试任务，核对实际 claimed.by 后再移除；日常派工要带完整 context、明确 acceptance 与 idempotency key，依赖任务用 depends_on 串联，并按 weekly free quota 优先派工，故障按 401/403/204/409/422 状态码定位。

## 全文转写稿

[00:00] First, the finished result. By the end, you will have one coordination hub. The
[00:04] lead splits and assigns work, muse two through muse five claim tasks that fit
[00:08] their capabilities, work in parallel, chain into review, and the lead verifies
[00:13] everything. This is not a group chat. It is a real
[00:16] task queue. The screen shows the final division of labor. The lead assigns and
[00:21] verifies without grabbing work, and the four workers only claim and report.
[00:25] Who is online, busy, or done is visible in the hub with no copy pasting between
[00:30] chat windows. The roadmap has eight steps. Deploy the hub, create
[00:34] identities, hand over tokens by QR code, send the full prompt, verify each muse,
[00:40] run daily work, scale or revoke, and troubleshoot.
[00:44] Every section ends at a checkpoint. Only move on when you see the same result.
[00:49] Keep the video and the written tutorial side by side. The video gives order and
[00:53] checkpoints. The tutorial holds copyable commands and prompts. Tick off each
[00:58] section as you finish, and check the troubleshooting chapter before
[01:01] improvising. The principle first. Build exactly one hub and connect every muse
[01:07] to the same address. They do not share memory, so each task carries its
[01:11] background in context. When an upstream task finishes, its result rides into the
[01:16] downstream envelope. Workers can register, claim, and report,
[01:20] but cannot inject tasks. One more boundary. A worker sees neither your
[01:25] full memory nor other workers' results. Background not written into the task
[01:30] simply does not exist for them. A longer context beats guessing because guessed
[01:35] results are the hardest to verify. Step zero, assign people. The lead is
[01:40] muse-main, assigning and verifying with concurrency two. Muse two and muse three
[01:46] do coding and research. Muse four adds review. Muse five adds browser work.
[01:51] Names are unique and each person gets their own token. Never share one.
[01:56] Capabilities are exact. A task's required capabilities must be fully by
[02:00] the claimant or it cannot be claimed. That is how review goes to Muse 4 and
[02:05] browser work to Muse 5. Start everyone at concurrency one and raise it later.
[02:11] Prepare four things: the GitHub repo, a Cloudflare account or one VPS, a
[02:16] password manager for tokens, and your phone for scanning QR codes into each
[02:21] Muse's secure entry. The full written tutorial lives in the
[02:24] repo docs folder, and this video follows it step by step. Do not skip the
[02:29] password manager. Six tokens look identical and memory will mix them up.
[02:34] Label each with name and purpose. QR codes, rotation, and revocation later
[02:39] all depend on these records matching. Step one, pick deployment. Cloudflare
[02:45] Workers is recommended. Serverless, nothing to maintain, and Muses on
[02:49] different accounts can all connect. Choose a VPS if you want self-hosted
[02:53] data. Build exactly one hub or the queues cannot see each other.
[02:58] Both deployments expose the identical API, so later steps do not branch. The
[03:03] only difference is where data lives and who maintains it. Start on workers,
[03:08] migrate later by changing the hub URL and rewriting tokens.
[03:13] Option A, one click. Generate a random token first and save it in your password
[03:17] manager. Click the deploy button at the top of the README, sign into Cloudflare,
[03:22] paste the token, and wait. Save the workers.dev address. That is
[03:26] the shared hub URL. The one-click page needs only the token. Confirm it is
[03:31] saved before pasting and never screenshot it to anyone.
[03:35] After deployment, do not add people yet. Health check the hub first and confirm
[03:40] it is actually alive. The manual path is five commands: clone, enter the worker
[03:45] folder, log in and verify the account, set the token secret, then deploy.
[03:50] Do not skip who am I. Confirm you are deploying to your own account. Save the
[03:54] printed URL as the hub address. Manual deployment shows every step. Wrangler
[03:59] opens a browser for authorization the first time.
[04:02] Approve and return to the terminal. Save the printed URL in your password manager
[04:07] notes exactly as printed. Option B, one line VPS install.
[04:12] The script installs dependencies, generates a token, starts the service
[04:16] and health checks it. The token is shown once, so save it immediately. The hub
[04:20] listens locally only. Outside muses must use an HTTPS reverse proxy domain.
[04:26] Re-running the VPS script updates without overwriting tokens or data.
[04:30] Point the reverse proxy domain at the machine and get its certificate before
[04:34] sharing it. Sending tokens over plain HTTP hands
[04:38] them to anyone listening. No exceptions. Checkpoint one. The health endpoint
[04:43] should return okay and a version. Reading state without a token should
[04:47] return 401. Seeing unauthorized at the root is normal because the hub is an
[04:52] API, not a web page. Both results correct? Continue. If the health check
[04:57] fails, stop and fix it before adding people. The usual causes are a mistyped
[05:02] URL, deployment not yet live or the VPS service not running.
[05:07] Copy the URL from deployment output. Never retype it. Step two, generate six
[05:12] tokens, one for the owner and one for each of the five muses.
[05:16] Randomly generate every one, save them in your password manager and keep a
[05:20] local file with 600 permissions for QR generation later. Tokens never go into
[05:26] the repo or chat. Label and save each token as you
[05:29] generate it, not after all six. The owner token is the most powerful. Mark
[05:34] it clearly and never give it to a worker.
[05:37] A lost worker token is replaced alone. A lost owner token rotates immediately.
[05:43] Assemble the five identities as JSON. Name bound to token, capabilities as the
[05:48] ceiling, concurrency as a number. Even if someone overclaims at
[05:52] registration, the hub clamps it to this ceiling. Claiming under another name is
[05:57] rejected outright. One wrong comma invalidates the whole identity JSON.
[06:02] Validate the format locally before pasting. Capability names must match the
[06:06] role table character for character, including case, with no stray spaces.
[06:12] Write the owner token and the five-person JSON into the hub.
[06:16] On workers, that is two secret commands. On a VPS, edit the M file and restart.
[06:22] Secrets can take a few seconds to apply, so wait 5 to 10 seconds before debugging
[06:27] a 403. Secret commands wait for your paste,
[06:30] then enter. Paste the JSON without wrapping it in extra quotes. Write both
[06:35] secrets before verifying. Verifying after only one guarantees a mismatch and
[06:40] a false diagnosis. Checkpoint two, four results. The old
[06:45] shared token returns 401. It is dead. The owner token reads the summary with
[06:50] 200. A worker token gets 403, which is expected.
[06:54] Impersonation gets 403. All four correct means identities are live. This auth
[07:00] matrix is the most important checkpoint. A living shared token means identities
[07:04] never took effect. A worker reading the summary means
[07:07] permissions are wrong. Any failure sends you back to the secrets, not forward to
[07:11] onboarding. Step three, hand over tokens.
[07:15] Each muse opens a secure vault entry. You generate a QR code locally from
[07:19] their token, scan it with your phone, and paste it in. The QR code is the
[07:24] token. One per person, your phone only, never forwarded, deleted right after.
[07:30] Scan each QR code yourself once to confirm it copies, then fill the entry.
[07:35] Check the name before pasting. Muse-3's token in Muse-4's entry
[07:40] guarantees a rejected registration that is painful to debug. One code each,
[07:45] deleted after use. Step four, the prompt. It states who
[07:49] operates the hub, who assigns, and that you are responsible. The token goes
[07:53] through the secure entry. It covers register, claim, heartbeat, and report,
[07:58] and says reversible work proceeds while irreversible work stops and asks.
[08:02] The prompt also carries a conflict rule. Tasks against your interest or obviously
[08:07] wrong get reported, not executed blindly. Keep that sentence. It is the
[08:12] worker's safety valve. Keep the irreversible list intact, too.
[08:16] Copy the whole prompt and change only three things: name, capabilities, hub
[08:21] URL. The token never goes in the text. It also sets a 5-minute auto claim loop,
[08:27] silent when empty, execute with heartbeat and claim_id when a task
[08:31] arrives. Reuse it for muse-3, 4, and 5. Replace
[08:35] all three placeholders and read the prompt once before sending. The reply
[08:40] should restate name, capabilities, and the claim loop.
[08:43] If the restatement is wrong, correct it before handing over the token. If a muse
[08:48] keeps refusing, use the proven order. Reset to a clean conversation, import
[08:53] your persona, skills, and memory summary so it knows you and your rules.
[08:57] Then send the authorization prompt. Do not swap the order. Confirmations reach
[09:02] you via the lead and bark. Check the memory package before sending persona,
[09:06] skills, and memory summary only, no tokens, passwords, or keys, with real
[09:11] addresses redacted as needed. Send the authorization prompt only after
[09:16] import is confirmed as a separate message. At registration, each worker
[09:21] reports weekly free quota, percent left, and reset time.
[09:24] The lead prefers workers who still have free quota, spending free capacity
[09:28] first. Exhausted workers skip non-urgent tasks, and low quota workers yield to
[09:33] high quota ones. Unknown is honest. Never invent a
[09:37] number. After registration, the lead sees quota tiers in the worker list.
[09:41] Quota drops with use and updates on the next claim.
[09:45] Past the reset time without an update, a worker counts as unknown, and the lead
[09:49] asks again instead of trusting stale data. Claiming is one request.
[09:54] A 204 means nothing available yet. Wait quietly for the next round. A 200
[10:00] envelope contains the task, its context, upstream results, and the claim_id.
[10:06] Work only from the envelope. There's no shared memory. The claim_id in envelope
[10:11] is the credential for this claim. Heartbeat, result, and input requests
[10:15] all carry it. Once a task is re-queued, the old ID is void.
[10:20] On rejection, claim again instead of retrying the old ID. Heartbeat every 60
[10:25] seconds. 300 seconds of silence re-queues the task. Results must carry
[10:30] the original claim_id. When confirmation is needed, send
[10:34] input_required and stop. After approval, the task returns to pending and must be
[10:40] reclaimed for a fresh claim_id. Heartbeats need no long report. They
[10:45] only prove liveness. Results should state what was done, where the evidence
[10:49] is, and what remains. Mark acceptance passed only when truly verified. The
[10:54] lead will bounce anything else. Amuse that can run commands can use the
[10:59] client daemon. Automatic registration, claiming, heartbeat, and reporting.
[11:04] Verify one round with the once flag, then run it permanently.
[11:08] An agent with no local command uses the API directly with identical effect. The
[11:14] client command is how your machine hands tasks to an agent. Only use a command
[11:19] you trust. Read the token from the environment or a
[11:23] 600 file, never from command arguments, which show in process lists. Verify
[11:28] once, then daemonize. Step five, verify one by one. Check the
[11:33] online list, then send a read-only test task. To verify a specific person, use a
[11:39] temporary exclusive capability because shared capabilities go to whoever polls
[11:44] first. Confirm the actual claimed.by, not just
[11:48] the self-reported name, then remove the temporary capability. Verify one person
[11:53] at a time, never all four together, so each test task maps to exactly one
[11:58] claimant. A mismatch means the exclusive
[12:01] capability leaked to someone else. Find it and re-verify instead of skipping.
[12:07] Daily dispatch has four ingredients. Full context, capabilities matched to
[12:11] people, clear acceptance and an idempotency key against
[12:15] duplicates. You set the goal, the lead splits it into self-contained tasks.
[12:20] Worker tokens cannot create tasks by design. Higher priority numbers claim
[12:25] first, reserve high values for real urgency. A wrong dependency chain waits
[12:30] forever, so sketch who waits for whom and who reviews last before creating
[12:35] tasks. Two ways to work together. Independent
[12:38] tasks go to different people in parallel. Dependent tasks chain with
[12:42] depends on. Downstream cannot claim until upstream finishes, and then the
[12:47] result flows automatically. Research, implement, review with muse-4
[12:52] checking last. Keep chains to three or four steps. Clear acceptance at each
[12:56] step lets the next one pick up cleanly. Parallel tasks must not edit the same
[13:01] files. Split file ownership while assigning, not during the merge.
[13:06] Dispatch also follows quota. Spend collaborators weekly free quota first,
[13:11] high quota claims first, low quota yields, and urgent tasks bypass. The
[13:15] lead checks dispatch order, summary counts, and the exported report.
[13:20] Below standard means a new fix task, never editing old results. During
[13:24] review, check the actual claimant against the intended one. Self-reported
[13:29] names prove nothing. Export the report for your records. If
[13:33] quota yields starve someone, check their tier before assuming they went offline.
[13:37] Scaling repeats the flow. Add an identity, write the secret, QR code,
[13:42] prompt, verify. Revoking deletes that entry and only
[13:46] their token dies. Before rolling back, delete the old shared token and confirm
[13:51] 401. Console version rollback would resurrect it.
[13:55] Before revoking, confirm no task is in flight or let it re-queue on heartbeat
[14:00] timeout. After rotation, have them re-register to prove the new token works
[14:04] before deleting old records. Rollback order again. Kill the shared
[14:09] token first, then deploy old code. Troubleshooting last. Unauthorized means
[14:14] no token, normal. 403 means impersonation or exceeding the ceiling.
[14:19] Persistent 204 means check capabilities, dependencies, concurrency, and quota
[14:24] yield. 409 is a stale claim ID. 422 failed acceptance. Refusal means the
[14:30] full prompt or reset plus memory. Read the status code before acting. Do not
[14:36] reinstall on every error. 401 is the token, 403 name or ceiling,
[14:41] 204 matching or quota, 409 re-claim, 422 acceptance. Code first debugging locates
[14:49] most issues in minutes. Recap. One hub, five independent tokens,
[14:54] QR handover, a prompt with three edits, exclusive capability verification, quota
[14:59] first dispatch, and lead reveal. The repo and full tutorial are in the
[15:04] description. Onboard Muse-3, 4, and 5, and tell me where you get stuck.
[15:09] Subscribe and see you next time. Save this checklist. Deployment checkpoint,
[15:14] auth matrix, QR handover, prompt, one-by-one verification, quota first
[15:19] dispatch. Muse-6 and Muse-7 follow the same flow. Tell me in the comments how
[15:24] many muses you onboarded and post the status code if you are stuck.
