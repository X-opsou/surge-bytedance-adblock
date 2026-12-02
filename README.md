# 字节系广告拦截

Surge iOS / macOS 的独立模块。用广告专用域名拦截、HTTPS 路径拦截及 Surge 内置 JQ 响应过滤，减少广告素材和接口下发的广告条目。

## 安装

在 Surge 的「模块 → 安装新模块 → 从 URL 安装」输入：

https://raw.githubusercontent.com/X-opsou/surge-bytedance-adblock/main/ByteDance-AdBlock.sgmodule

已安装旧版可在 Surge 更新同一个模块。域名拦截无需证书；HTTPS 路径规则需要开启 Surge 的 MITM，并在 iOS 信任 Surge 自己生成的证书。MITM 仅追加模块所列三个主机；如 App 因证书校验出现转圈，先关闭本模块排查。

## 范围和限制

- 目标是减少番茄小说、红果等 App 使用独立广告域名的开屏、插屏和素材请求。规则也可能命中其他使用穿山甲的 App。
- 不封整个 zijieapi.com、snssdk.com、fqnovel.com 或字节图片 CDN；不拦 TNC、dig.bdurl.net、正文与听书域名。不会伪造会员状态或奖励。
- 只处理已列明接口的 JSON 广告字段；超出系统限制、二进制响应或本地插入的广告可能保留。观看广告换取奖励的功能可能不可用。
- 当前试用规则已通过静态检查，去广告效果和正常媒体仍待实机验证。启用后可在 Surge 请求记录确认规则命中并对比新章、听书、评论和书架；有异常先关闭本模块。建议别和旧版字节整域拦截模块同时启用。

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
