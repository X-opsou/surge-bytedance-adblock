# 字节系广告拦截

Surge iOS / macOS 的独立模块。v1.1.0 增加番茄广告子域及少量 HTTPS 路径规则，不运行脚本，也不修改代理策略。

## 安装

在 Surge 的「模块 → 安装新模块 → 从 URL 安装」输入：

https://raw.githubusercontent.com/X-opsou/surge-bytedance-adblock/main/ByteDance-AdBlock.sgmodule

已安装旧版可在 Surge 更新同一个模块。域名拦截无需证书；HTTPS 路径规则需要开启 Surge 的 MITM，并在 iOS 信任 Surge 自己生成的证书。MITM 仅追加模块所列三个主机；如 App 因证书校验出现转圈，先关闭本模块排查。

## 范围和限制

- 目标是减少番茄小说、红果等 App 使用独立广告域名的开屏、插屏和素材请求。规则也可能命中其他使用穿山甲的 App。
- 不封整个 zijieapi.com、snssdk.com、fqnovel.com 或字节图片 CDN；不拦 TNC、dig.bdurl.net、正文与听书域名。不会伪造会员状态或奖励。
- 与正文混在同一响应内的广告未做内容过滤，已缓存的广告或留白也可能保留。观看广告换取奖励的功能可能不可用。
- 规则经过静态检查，未在当前版本的番茄小说／红果 App 实测。启用后可在 Surge 请求记录确认规则命中并对比新章、听书、评论和书架；有异常先关闭本模块。建议别和旧版字节整域拦截模块同时启用。

## 参考

- [Surge 模块规范](https://manual.nssurge.com/profile/module.html)
- [番茄小说旧规则及听书问题](https://github.com/zqzess/rule_for_quantumultX/issues/66)
- [字节广告域名与共享接口的社区核查](https://github.com/xiaolei7172/ADS)
- [穿山甲与字节广告子域参考](https://github.com/k6nfmm7dbr-commits/hongguo-lite)

- [番茄广告专用子域的排查记录](https://github.com/abclq/home-dns-adblock/blob/main/docs/domain-list.md)
- [番茄社区重写规则](https://github.com/zqzess/rule_for_quantumultX/blob/master/QuantumultX/rewrite/FanQieNovel.qxrewrite)
