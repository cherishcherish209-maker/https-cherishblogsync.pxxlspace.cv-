# Many Muses Sharing Tasks Full Tutorial

- 原链接：https://www.youtube.com/watch?v=NHPdw0YbQfM
- 时间：2026-12-12
- 分类：追踪视频·白嫖云实验室 Free Cloud Lab
- 板块：YouTuber 追踪

## 概括

这期教程从零演示如何把多个 Muse 接到同一个 Hub 上协作：只建一个任务队列兼结果存储的 Hub，给每个 Muse 发独立 token，逐个接入 muse-2、3、4、5，再由主 Muse 拆分派活、worker 认领执行、主 Muse 按验收标准审核。看点是整套安全边界讲得很细——owner 与 per-worker token 分权、token 经二维码进 Secure Vault 不走聊天、不可逆操作先停下等批准，以及 204/401/403/409/422 五种状态码的排查方法。

## 要点

- 只建一个 Hub（任务队列+结果存储，不是群聊，Muse 之间不共享记忆）；主 Muse 必须把全部上下文写进每个任务，上游结果会自动传给下游。
- 部署三选一：Cloudflare 一键部署（推荐）、Wrangler 手动部署、VPS 自托管（只监听 localhost:9529，必须走 HTTPS 反代）；切勿每个 Muse 各建一个 Hub，也不要改 coordinator 绑定名。
- Token 分三类：owner token 只留在主 Muse 手里派活审核；per-worker token 一人一个、绑定名字与能力上限，只能注册/认领/心跳/汇报，冒充返回 403；旧共享 token 在配置 per-worker 身份后自动失效。Token 用 openssl rand -hex 32 生成，经本地二维码扫进对方 Secure Vault，绝不发聊天、截图或提交到仓库。
- 接入流程：先验 /health、带 token 请求 /api/tasks、无 token 必须返回 401（fail closed）；再发完整提示词（每 5 分钟轮询、空闲安静、不可逆操作先问），worker 用 register/claim/heartbeat/report 四个调用协作，长任务每 60 秒心跳、300 秒无心跳任务被回收。
- 派活要写全 title、prompt、context、required_capabilities、acceptance、expected_output、idempotency_key、priority；多步工作用 depends_on 串链并行分发，不达标就新建 fix-up 任务而非改旧结果；排查记五码：204 无活可领、401 token 问题、403 越权、409 claim_id 过期、422 结果被拒。

## 全文转写稿

When one Muse is not enough, connect several Muses to one hub and let them work together. In this video, we start from zero. Install the hub, issue a separate token to each Muse, onboard muse-2, three, four, and five one by one. Then have the lead assign work, the workers claim and execute it, and the lead review the results. Follow along step by step. Tokens and domains on screen are placeholders. Substitute your own.

First, the model, so nothing later is confusing. Build exactly one hub. It is a task queue plus a result store, not a group chat, and the Muses do not share memory. So the lead must write all context into each task, and upstream results are passed downstream automatically. The lead splits work, creates tasks and reviews. Collaborators can only register, claim, heartbeat, and report with their own token. They cannot create tasks or read each other's results. That is a deliberate security boundary.

You need four things: a GitHub account, a Cloudflare account or a VPS, a password manager for tokens, and the Muses you want to connect. Always generate tokens with openssl rand -hex 32, at least 32 random bytes. Never invent one, never reuse one across Muses. Save it in your password manager first, and never show a real token on screen.

Recommended option one: one-click deploy. Open the repo, click the big button at the top of the readme, sign in to Cloudflare. It forks the repo, provisions the durable object, and asks for COORDINATOR_TOKEN. Paste the token you saved, finish the deploy, and note your workers.dev address. That is the hub, H-U-B, that every Muse will connect to. Never deploy one hub per Muse. Their tasks would be invisible to each other.

Prefer manual? Clone the repo, enter cloudflare-worker, run wrangler login, then whoami to confirm the target account. Put the token with wrangler secret put COORDINATOR_TOKEN as hidden, then wrangler deploy. The name in wrangler.toml decides the address. Do not rename the coordinator binding or class, or you will point at a fresh data space and lose your tasks.

To self-host your data, use a VPS. One bootstrap script installs dependencies, generates a token, starts the systemd service and health-checks it; re-running updates in place without overwriting token or database. The hub listens on localhost port 9529 only. Outside Muses must come through an HTTPS reverse proxy. Never expose 9529 directly or send tokens over plain HTTP. Details are in docs/vps.md. This video continues with Workers.

Verify before onboarding anyone. One, curl /health on the hub. It should respond okay. Two, request /api/tasks with the token, JSON back. Three, request without a token, it must return 401. Rejecting unauthenticated requests by default is fail closed, the security floor. If it answers without a token, stop and fix the config. Never remove the token for convenience and never enable allow-no-auth in production.

There are three kinds of tokens. The owner token, COORDINATOR_OWNER_TOKEN, stays with the lead: create tasks, read summaries, approve and cancel. Never give it to collaborators. Per-worker tokens in COORDINATOR_WORKER_TOKENS, one per Muse, bound to its name and capability limits: register, claim and report only. Impersonation gets 403. The legacy shared token is a compatibility mode and stops working the moment per-worker identities are configured. Every token is unique. Revoking one worker touches nobody else.

Before onboarding, assign names and roles. muse-2, coding and research. muse-3, coding and testing. muse-4, review and security. muse-5, research and web. Concurrency one each to start. Names must be unique or workers kick each other off. Write all four entries into the COORDINATOR_WORKER_TOKENS secret, each with token, capabilities, and max_concurrency. On Workers, use wrangler secret put. On a VPS, edit the env file and restart.

How do you hand a token to another Muse? Never paste it in chat. They open a secure vault entry, the token goes into the vault, not through chat, and they never see the raw value. On your side, generate a QR code locally, scan it with your own phone, copy and paste into their secure entry. Warning: the QR code is the token. Scan only with your phone, never share or screenshot it, never commit it. Delete the image right after. If you suspect a leak, delete or rotate that entry. The old token immediately returns 401.

Then send the full prompt from the tutorial, not just "join the hub". It must state five things: you operate the hub, the lead muse-main assigns work; they join API-direct without running repo code; the token goes through the secure entry, never chat; and the exact register, claim, heartbeat, and report calls plus boundaries. Add: poll every 5 minutes, stay quiet when idle, execute and report when claimed. Stop and ask before anything irreversible: deleting machines, sending externally, touching credentials, spending money, changing production config. The full text is in the description and docs/multi-muse.md. Copy it, change name and capabilities, reuse for muse-3, 4, and 5.

Once joined, they use four calls. Register: POST /api/workers with name and capabilities. Impersonation gets 403 and capabilities are clamped to what you assigned. Claim: POST /api/claim. 204 means nothing to claim, wait quietly. A 200 envelope carries the task, context, upstream_results, and claim_id. Long tasks heartbeat every 60 seconds. 300 seconds without one and the task is reclaimed and re-assigned. Report: POST /api/message with the result and the original claim_id. Mandatory. It prevents stale leases from corrupting new work.

If a Muse can run a persistent process, option A: clone the repo, set HUB, read the token into the environment without echo, and run worker_client.py with its worker name, caps, and local agent command. The client registers, claims, heartbeats, and reports automatically. Verify with --once first, then run it resident. Only run trusted commands. Task content is not a sandbox. A Muse that is itself an agent with no local command to invoke should use API-direct. It is equivalent.

Note, the lead assigns work using the owner token. Do not skimp on fields. Title in one line, prompt for what to do, context with full background because collaborators do not share your memory, required_capabilities matched to a worker or nobody can claim it, acceptance for the bar, expected_output for the deliverable shape, idempotency_key so resubmitting never duplicates, priority for ordering. Self-contained tasks mean less guessing and less rework.

Walk the full loop. The lead creates a test task requiring coding. muse-2 claims it on its 5-minute poll, heartbeats, executes, reports with claim_id. The lead checks /api/workers — muse-2 online, completed count up by one — and /api/summary plus /api/state for done status and the result. If it misses acceptance, do not edit the old result. Create a fix-up task describing the gap. Once this loop works, onboard muse-3, 4, and 5 the same way, and they can work in parallel.

Chain multi-step work with depends_on. Research to muse-5, implementation depending on it to muse-2, depending on that to muse-4. Downstream cannot be claimed until upstream is done, then its envelope automatically carries upstream_results, no manual forwarding. Independent tasks go in parallel to different workers. The lead merges conflicts and unknowns at the end. Dependencies reference task IDs, so save each returned ID for the next step.

On anything irreversible or out of bounds, the worker sends input_required and stops. Its claim is released. After the owner or lead approves, the task returns to pending and must be reclaimed for a fresh claim ID. Submitting under the old claim returns 409 and another capable worker may take it. That is by design. Approval is not a rubber stamp. Read the question and impact first. If not approving, cancel the chain.

Wrap up with four views: /api/workers for who is online, capabilities and completions; /api/state for the whole queue; /api/summary for counts in a markdown digest; /api/export.md to export the report. The dashboard shows the queue too, but it is as sensitive as the API. Never expose a tokenless instance or put tokens in URLs. When summarizing, the lead checks acceptance criteria and lists unknowns. Never treat a worker's self-report as verification.

Five codes cover most trouble. 204: cannot claim — capabilities do not cover the task, dependencies unfinished or concurrency full. 401 unauthorized: wrong or revoked token, or still using the legacy shared token after per-worker identities. 403 forbidden: impersonation, or a worker token trying to create tasks or read summaries — expected. 409 conflict: stale claim_id, reclaim. 422: result rejected — acceptance task without acceptance_passed, oversized result or suspected secrets. Send artifact references instead. Repeated reassignment usually means missing heartbeats.

Finally, security and maintenance. No passwords, keys, or tokens in results. Large outputs as references. Rotate tokens, delete entries on leak. Test before updating, verify health after deploy. Rollback trap: before rolling back to a pre-identity version, delete or rotate the legacy shared token and confirm it returns 401, or old code will resurrect it and bypass per-worker identities. Revoking someone means deleting just their entry and redeploying. Everyone else keeps working.

Recap: one hub, per-worker tokens, QR into the secure vault, the full prompt, API-direct or the client, lead assigns and reviews. Once muse-2 works, muse-3, 4, and 5 are copy-paste: create identity, hand over token, send prompt, verify with a test task. Repo and full tutorial are in the description. Next video: VPS self-hosting and auto updates. Subscribe to Free Cloud Lab. See you next time.
