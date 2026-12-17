# VPS+3X-UI搭建自己的节点完整教程｜购买、装面板、建节点，从电脑端到IOS端和Android端都能使用，操作简单，过程详细，YouTube实测4K秒开，零基础搭建教程，新手一学就会！

- 原链接：https://www.youtube.com/watch?v=4Lbktkuk8Rw
- 时间：2026-12-15
- 分类：节点/代理/IP
- 板块：YouTube 收集

## 概括

一路向前全程演示用 Vultr 5 美元美国服务器（Debian 12）加 3X-UI 面板自建独享节点：从注册、支付宝充值 10 美元、选机并 ping 通 IP，到用 FinalShell SSH 登录、关防火墙装面板、创建两个入站并添加客户端拿订阅链接。随后分别在电脑端 v2rayN、Clash Verge 和 iOS 小火箭、Android v2rayNG/Karing 上导入实测，YouTube 4K 播放测速约 5.6万–11.7万（视频内读数），最后在 x-ui 菜单开启 BBR 加速。

频道：一路向前（@一路向前-d1f）

收集日期：2026-12-15

## 要点

- 选机：Vultr 充值 10 美元，选 5 美元档美国服务器、Debian 12、关闭备份；创建后先 ping IP，ping 不通就换实例重建
- 装面板：FinalShell 以 SSH 登录，演示中直接关闭防火墙（也可放行端口），安装 3X-UI 时选随机端口、不使用域名、不用 IPv6、监听端口保持默认，保存好输出的面板 URL 与账号密码
- 建节点：添加 VLESS 入站（端口 443 等常见端口，选低延迟目标并启用相关选项）再建第二个入站，添加客户端时关联全部入站、flow 选第二项，再复制订阅链接或扫二维码
- 多端导入：电脑端 v2rayN 直接粘贴订阅更新，Clash Verge 需先在面板设置里打开 Clash/Mihomo 订阅再复制对应地址导入；iOS 小火箭粘贴配置下载，Android v2rayNG/Karing 从剪贴板导入
- 实测与收尾：各端测延迟后打开 Google/YouTube 验证，YouTube 4K 拖动播放测速约 5.6万–11.7万；最后回 FinalShell 输入 x-ui，选第 26 项开启 BBR 加速

> 全文转写稿在 YouTuber 追踪空间内（收集 id 22），本站只同步概括与要点。
