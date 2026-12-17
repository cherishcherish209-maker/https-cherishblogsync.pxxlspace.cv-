# 一条视频讲透Wi-Fi Calling 底层逻辑全解析：美国RedPocket / 德国O2/英国ctexcel和cmlink无线局域网通话 运营商三大校验机制与实测对比！解析运营商漫游风控与认证原理

- 原链接：https://www.youtube.com/watch?v=oTnRik9lVVo
- 时间：2026-11-23
- 分类：eSIM/保号
- 板块：YouTube 收集

## 概括

Kevin 实测美国 RedPocket 与德国 O2 在中国大陆本地家庭网络、无 VPN、不改定位即可拉起 Wi-Fi Calling，并拆解运营商决定放行与否的三大校验：蜂窝基站/IMS 位置、GPS 地理位置、IP 位置（还可能看 IP 是家宽还是机房）。英国 ctexcel 需英国 IP 加英国定位且风控已收紧，cmlink UK 还校验基站位置、在大陆基本无解，因此他建议优先选限制少的海外运营商卡。

频道：kevin科技迷（@kevindayly2030）

收集日期：2026-12-16

## 要点

- 实测：RedPocket（美国）和 O2（德国）连大陆本地家庭网络即可拉起 Wi-Fi Calling，不需要海外 IP、VPN 或改定位，短信收发正常
- 三大校验：运营商可校验基站/IMS 位置、GPS 地理位置、IP 位置，能否拉起完全由运营商规则决定；RedPocket 与 O2 三项基本都放开
- ctexcel（英国）不校验基站，但要求英国 IP 和英国地理位置，还可能区分家宽 IP 与机房 IP；IP 越干净、定位处理越好越容易成功
- cmlink UK 最严：还要校验基站位置，飞行模式也绕不过，在大陆基本无解，只能肉身出海连国外 IMS
- 以前能拉现在拉不起多因风控升级：不上报定位由默认放行变为默认不在英国、机房 IP 被卡；香港 hahaSIM、马来西亚 Hotlink 在大陆同样拉不起，建议尽量买海外运营商而非大陆背景卡

> 全文转写稿在 YouTuber 追踪空间内（收集 id 37），本站只同步概括与要点。
