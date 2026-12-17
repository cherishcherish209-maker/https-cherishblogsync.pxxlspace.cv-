# Cloudflare零成本部署EdgeEver云笔记个人知识管理系统，支持多设备同步变成统一的个人知识库，Evernote、Obsidian、Notion、思源笔记免费平替

- 原链接：https://www.youtube.com/watch?v=Nh2ZDakewWk
- 时间：2026-12-17
- 分类：追踪视频·半路极客
- 板块：YouTuber 追踪

## 概括

半路极客演示把开源笔记与个人知识管理系统 EdgeEver 零成本部署到 Cloudflare 免费额度内：先 fork 项目，再建 D1 数据库存笔记、R2 储存桶存图片附件，创建 Worker 并设置至少 32 位的管理密钥，连接 GitHub 仓库、给 API 令牌补上 D1 读取权限，最后用 GitHub Actions 触发部署，约 6 分钟后用默认账号 admin 登录并绑定自定义域名实测新建笔记和插入图片。看点在于它主打自己掌握数据、多设备瞬时同步和接入 AI，可作为 Notion、Evernote、Obsidian、思源笔记的平替并支持从这些平台迁移资料，免去买 VPS、维护服务器和为同步付订阅费。

## 要点

- EdgeEver 是开源笔记/个人知识库（视频称 GitHub 4400 多 star），支持多端瞬时同步、经典三栏、多维表格、白板图表与原生 MCP/ACP，也可 Docker 自托管，并支持从 Evernote、Obsidian、Notion、思源笔记迁移资料。
- 部署前置资源：fork 项目到自己仓库；在 Cloudflare 创建 D1 数据库存笔记数据，创建 R2 对象储存桶存图片和附件（R2 需先订阅激活，视频提到可用虚拟卡）。
- 创建 Cloudflare Worker（从 Hello World 开始，命名 EdgeEver）并添加变量设置管理密码，密钥至少 32 个字符；再连接 GitHub 仓库。
- 配置部署权限：创建 Cloudflare API 令牌后到 API 凭据里编辑，给账户策略补上 D1 读取权限并改名 EdgeEver；然后在 GitHub Actions 启用工作流、运行“更新部署”，等待约 6 分钟部署完成。
- 用分配的网址以 admin 和自设的 32 位密码登录开启工作区，可再绑定自定义域名（如视频中的 halfgeek.CV），实测新建笔记、上传附件插入图片均可即时完成。