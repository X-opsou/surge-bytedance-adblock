# 字节系广告拦截

Surge iOS / macOS 的独立模块。用广告专用域名拦截，减少番茄小说阅读页的激励视频、插页、广告素材和广告 SDK 请求。

## 安装

在 Surge 的「模块 → 安装新模块 → 从 URL 安装」输入：

https://raw.githubusercontent.com/X-opsou/surge-bytedance-adblock/main/ByteDance-AdBlock.sgmodule

已安装旧版可在 Surge 更新同一个模块。v1.6.0 起只使用域名规则，不需要开启 MITM，也不要求信任证书。

## 范围和限制

- 目标是减少番茄小说、红果等 App 使用独立广告域名的开屏、插屏、激励视频和素材请求。规则也可能命中其他使用穿山甲的 App。
- 不封整个 zijieapi.com、snssdk.com、fqnovel.com 或字节图片 CDN；不拦正文、TNC、听书/TTS 主域。不会伪造会员状态或奖励。
- 被拦截的广告如果已经下载到 App 缓存，仍可能显示到缓存失效；清一次番茄内置缓存后再测试更准确。
- 观看广告换取金币/免广告的功能可能不可用或出现空白页；这是拦截广告决策和素材后的预期副作用。
- 当前规则按实机请求链补齐；阅读正文已实测正常。页面插页广告的最终对照仍需在免广告权益结束后复测。

## v1.6.5 变更（2026-12-03）

- 将视频域名的子串规则换成 `DOMAIN-WILDCARD,v[0-9]*-novelapp.fqnovelvod.com`，覆盖已观测的 `v5-novelapp`、`v5-se-zjnbtc-novelapp`、`v95-aw-novelapp` 与 `v95-ynkmtc-novelapp`，不会匹配所测听书、正文及仅包含相同字符串的其他后缀域名。
- 保留 `pre-matching`、`extended-matching` 两种匹配及全部其他规则；不新增 MITM、重写或远程脚本。继续用原模块安装链接。
- 本次验证只覆盖配置和域名样本，没有进行 iPhone 实机复测。自然翻页插页与主动看视频领奖是不同场景，需分别验证。禁用原模块即可对照。

## v1.6.4 变更（2026-12-03）

- 复测发现广告主机被 DNS REJECT 后，仍然能从 `v95-ynkmtc-novelapp.fqnovelvod.com` 下载 1.23 MB：番茄使用 HTTPDNS/直连 IP，`pre-matching` 只在域名解析前生效，连接建立后 Surge 只看到 IP，就按 China 规则直连了。
- 为全部 48 条广告域名规则补了对应的 `extended-matching` 规则，用 TLS SNI 在连接建立后继续匹配并 REJECT。
- 这是 v1.4 有、v1.6 重写时丢掉的关键部分；现在 `pre-matching` + `extended-matching` 双保险。

## v1.6.3 变更（2026-12-03）

- v1.6.2 用 `DOMAIN-SUFFIX,novelapp.fqnovelvod.com` 没有命中 `v95-aw-novelapp.fqnovelvod.com`：`-novelapp` 是主机名标签的一部分，不是 `.novelapp` 子域。
- 改用 `DOMAIN-KEYWORD,novelapp.fqnovelvod.com`，可覆盖 `v5-novelapp`、`v5-se-...-novelapp`、`v95-aw-novelapp` 等全部变体。
- 听书/TTS 走 `v11-fq-tts.fqnovelvod.com`，不含 `novelapp` 关键字，不受影响。

## v1.6.2 变更（2026-12-03）

- 30 分钟免广告权益到期后复测阅读页广告，发现视频又换成 `v95-aw-novelapp.fqnovelvod.com`（2.07 MB）。说明广告会在 `v5`、`v5-se-...`、`v95-aw-...` 等 `*-novelapp` 变体之间轮换。
- 改为 `DOMAIN-SUFFIX,novelapp.fqnovelvod.com,REJECT,pre-matching`，覆盖所有 `*-novelapp` 广告视频变体。
- 同期实测听书音频走 `v11-fq-tts.fqnovelvod.com`（约 8.9 MB），不会被该后缀命中；v1.6.2 下听书仍正常播放。

## v1.6.1 变更（2026-12-03）

- 金币页/福利页「看视频赚金币」的激励视频实际使用 `v5-novelapp.fqnovelvod.com`（实机抓到 5.6 MB 视频），不是阅读页的 `v5-se-...-novelapp`。
- v1.6.0 为保听书曾放行 `v5-novelapp`，导致金币页广告仍可播放；v1.6.1 补回该精确域名拦截。
- 实机同时确认：本机听书/TTS 走 `v11-fq-tts.fqnovelvod.com`（约 8.9 MB 音频），与 `v5-novelapp` 分开；v1.6.1 拦截广告域后听书仍能正常播放。若你的账号/版本听书确实走 `v5-novelapp`，先关闭模块，或删除 `v5-novelapp` 那一行再试。

## v1.6.0 变更（2026-12-03）

- 放弃 v1.3–v1.5 的 MITM + URL Rewrite + JQ Body Rewrite：番茄的阅读接口走 QUIC，且自有 API 有证书校验，抓包时无法稳定读出或改写响应；继续依赖这些规则会误判“已修复”。
- 改为纯域名级别的 `pre-matching` 拦截，模块规则先于 profile 里的 China_All 分流命中，不再依赖解密。
- 2026-12-03 00:18 在 iPhone 上通过阅读页的「看视频免广告」入口复现激励视频，抓到完整请求链后新增：
  - 视频本体：`v5-se-zjnbtc-novelapp.fqnovelvod.com`（2.79 MB）、`lf-reward-video.bytedcdn.com`（354 KB）
  - 广告素材：`p3-ad-sign.byteimg.com`（435 KB）、`p9-ad-sign.byteimg.com`（113 KB）
  - 广告决策/SDK：`ads5-normal-lq.zijieapi.com`（19 KB）、`mssdk3-normal-hl.zijieapi.com`（5 KB）
  - 落地页/电商素材：`lf-cdn-tos.bytescm.com`、`sf3-cdn-tos.toutiaostatic.com`、`p26-item.ecombdimg.com`、`p3-aio.ecombdimg.com`、`isaas5-normal-lq.ecombdapi.com`
  - 直播/短剧广告位：`webcast5-open-lq.douyin.com`
- **移除** `v5-novelapp.fqnovelvod.com` 的拦截：该域同时承载听书/TTS，v1.5.1 的精确拦截可能误伤听书；新增的 `v5-se-...-novelapp` 才是本次命中的激励视频。
- 不新增 MITM 主机，不修改账号、会员、金币或正文接口。

## v1.5.1 试用版与实测记录

- iOS 零缓存冷启动，两次复现同一条阅读器插页广告。广告露出前约 8 秒，分别观察到 `p3-ad-sign.byteimg.com` 下载约 407 KB、`v5-novelapp.fqnovelvod.com` 下载约 419 KB。正文 QUIC 连接在广告前 10 秒均仅新增 26 B。没有抓到可确认视频内容的响应，第二个域仍是候选。
- 原模块已覆盖第一个域；这版只新增第二个精确域名，不新增 HTTPS 解密主机，不拦整个视频域后缀，不改正文规则。
- 单独捕获候选域的另一轮快滑 30 次，正文能翻、未出现广告，但也没有抓到这个域的媒体响应。这不是规则有效的证据。
- 更新现有模块后，退出并重开番茄，重点检查章末的全屏广告是否还出现，同时检查正文翻页和正常媒体。新域名可能承载正常媒体；若视频、听书或正文异常，请关闭模块对照。

## v1.5.0 变更

- 仅给现有的 20 个广告专用主机添加提前匹配，不新增域名。对域名已知的请求，避免常规直连分流先命中；保留独立的扩展匹配规则处理直接连 IP、TLS 握手可识别域名的连接。适用于 Surge 的规则模式。
- 已匹配的 JSON 路径增加对 `isAd`、`adInfo`、`pageType`、`pageList` 等字段的识别；只过滤明确标记，不改正文接口、会员或金币状态。
- 不新增 HTTPS 解密主机、不封共享视频 CDN。能否去掉 iOS 阅读器的整页插入仍需实测。若广告素材被拦但页面仍在，建议检查广告出现时阅读接口的域名、路径、命中规则和改写日志，勿分享查询参数、请求头或响应正文。

## v1.4.0 变更

针对少量已列名的广告素材和监测主机启用 Surge 的 extended-matching，允许用 TLS SNI 或 HTTP Host 匹配直接连 IP 的请求。域名列表、HTTPS 解密和正文过滤范围不变；不封共享视频 CDN。

## v1.3.0 变更

Surge iOS 5.14.0+ / macOS 5.9.0+ 可用内置 JQ。保留三个既有 MITM 主机，只在番茄的阅读推荐和少量阅读器候选路径过滤带明确标记的广告条目及广告位数组，不改登录、章节正文或金币字段。已用合成响应校验，尚未 iPhone 实机确认翻页广告是否走这些接口。无远程脚本或数据上报。

## v1.2.0 变更

仅新增七个精确域名，不扩大 HTTPS 解密范围，不新增脚本。不复制上游的安全校验、通用配置、直播、共享正文和听书拦截。vas.snssdk.com 可能连带影响金币、活动等功能，其他字节系 App 也可能命中共享域名；出现异常可关闭模块。不保证跳过由阅读器在本地插入的整页广告，尚无 iPhone 实机结果。

## 参考

- [Surge 模块规范](https://manual.nssurge.com/profile/module.html)
- [番茄小说旧规则及听书问题](https://github.com/zqzess/rule_for_quantumultX/issues/66)
- [字节广告域名与共享接口的社区核查](https://github.com/xiaolei7172/ADS)
- [穿山甲与字节广告子域参考](https://github.com/k6nfmm7dbr-commits/hongguo-lite)

- [番茄广告专用子域的排查记录](https://github.com/abclq/home-dns-adblock/blob/main/docs/domain-list.md)
- [番茄社区重写规则](https://github.com/zqzess/rule_for_quantumultX/blob/master/QuantumultX/rewrite/FanQieNovel.qxrewrite)
- [可莉插件中心](https://hub.kelee.one/)；[用于比对的 Surge 转换版源码](https://raw.githubusercontent.com/zwjtano/kelee-loon-surge-modules/master/modules/DragonRead_remove_ads.sgmodule)
- [Surge JQ Body Rewrite](https://manual.nssurge.com/http/body-rewrite.html#jq-body-rewrite-ios-5-14-0-mac-5-9-0)；[番茄社区公开接口结构](https://github.com/taiji951906413/fanqie-loon)
- [Surge 域名规则与 extended-matching](https://manual.nssurge.com/rules/domain.html)
