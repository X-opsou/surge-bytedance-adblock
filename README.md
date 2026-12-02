# 字节系广告拦截

Surge iOS / macOS 的独立模块。v1.2.0 保留上一版的 HTTPS 路径规则，并参考可莉番茄专用模块，补充阅读场景的活动推广、小游戏接口与监测主机。

## 安装

在 Surge 的「模块 → 安装新模块 → 从 URL 安装」输入：

https://raw.githubusercontent.com/X-opsou/surge-bytedance-adblock/main/ByteDance-AdBlock.sgmodule

已安装旧版可在 Surge 更新同一个模块。域名拦截无需证书；HTTPS 路径规则需要开启 Surge 的 MITM，并在 iOS 信任 Surge 自己生成的证书。MITM 仅追加模块所列三个主机；如 App 因证书校验出现转圈，先关闭本模块排查。

## 范围和限制

- 目标是减少番茄小说、红果等 App 使用独立广告域名的开屏、插屏和素材请求。规则也可能命中其他使用穿山甲的 App。
- 不封整个 zijieapi.com、snssdk.com、fqnovel.com 或字节图片 CDN；不拦 TNC、dig.bdurl.net、正文与听书域名。不会伪造会员状态或奖励。
- 与正文混在同一响应内的广告未做内容过滤，已缓存的广告或留白也可能保留。观看广告换取奖励的功能可能不可用。
- 规则经过静态检查，未在当前版本的番茄小说／红果 App 实测。启用后可在 Surge 请求记录确认规则命中并对比新章、听书、评论和书架；有异常先关闭本模块。建议别和旧版字节整域拦截模块同时启用。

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
