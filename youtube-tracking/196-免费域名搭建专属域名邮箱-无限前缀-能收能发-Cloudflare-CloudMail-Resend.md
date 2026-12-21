# 免费域名搭建专属域名邮箱！无限前缀、能收能发 | Cloudflare + CloudMail + Resend

- 原链接：https://www.youtube.com/watch?v=8KdqaAe9wNQ
- 时间：2026-12-19
- 分类：追踪视频·半路极客
- 板块：YouTuber 追踪

## 概括

用囤的免费域名+Cloudflare+开源项目CloudMail（GitHub约1.7万Star）搭建0服务器成本域名邮箱：无限前缀、集中管理多域名、可开放注册/邀请码。Cloudflare原生只能收信，再整合Resend实现发信，视频完整演示部署、绑定、路由与收发测试。

## 要点

- 部署前两步：先Fork CloudMail到自己仓库，再在Cloudflare Workers and Pages从Git仓库创建应用，高级设置路径填mail-worker后部署；随后绑定自定义域名（如mail前缀），因默认域名国内被墙且太长。
- 四个环境变量（全小写）：域名（双括号双引号格式，多域名逗号分隔）、admin管理员账号、jwt_secret随机字符串、password密码，每加一个都要部署。
- 存储绑定：创建D1数据库（登记发件人/时间/主题便于查找）和KV空间（存邮件本体），在项目设置里分别以变量名db、KV绑定。
- 收信配置：域名下开启电子邮件路由并激活，路由规则操作选发送到Worker、目标选cloudmail并启用状态，即可登录后台收信。
- 发信靠Resend：免费套餐每天100封、每月3000封、可绑3个域名；复制API KEY、添加并验证域名、Webhook地址填mail域名+/api/webhooks并勾选bounced/complained/delivered/delivery_delayed/failed五项，最后把KEY填入CloudMail系统设置的Resend TOKEN，回复测试成功。

> 转写稿待补（空间内尚未补齐）。
