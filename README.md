# Surge 共享模块

公开维护的 Surge iOS / macOS 实用模块合集，覆盖 Apple Intelligence、Apple 下载加速（金山云江苏电信）、视频去 PCDN 加速、金融服务分流、T3 Code 代理加速以及 iOS SideStore 刷新模式。

> **非常欢迎并鼓励各种 Pull Request 与 Issue！** 无论是补充新的视频 PCDN 域名、报告某个地区/运营商下的误伤或死片、优化已有模块，还是提交你常用的新 Surge 模块，都欢迎直接提 PR。详情见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## Apple Intelligence & English Siri

文件：`AppleIntelligence.sgmodule`

它把英文 Siri、Apple Intelligence、Private Cloud Compute、OHTTP 中继和照片高质量消除需要的域名送到同一个代理策略。

安装时只声明一个参数 `Policy`。默认值是 `TW-UrlTest`，也就是你现在使用的手动选择组。这个组需要支持 TCP 和 UDP/QUIC。如果 PCC 或照片消除持续报错，建议改成一个固定的节点，避免会话中途更换出口 IP。

模块不包含 MITM，也不需要安装证书。

## 金融服务 · 美国（GitHub 版）

文件：`Finance-US.sgmodule`（Mac 与 iPhone 共用）

统一维护金融服务分流规则：PayPal 及其生态/风控域名走主配置里的 `PayPal` 策略组，Bybit 走模块参数 `BybitPolicy`（默认 `Proxies`，安装后可在 Surge 模块参数中改为任意固定节点或地区组），常见海外金融（含 Infini、`okx.com`/`okex.com`）走 `US`，其余收录的 OKX 域名走 `Proxies`。

> 注意：Surge 模块不支持定义 `[Proxy Group]`，`PayPal` / `US` / `Proxies` 策略组仍保留在主配置中。

## 视频去 PCDN 加速（官源 CDN）

文件：`VideoPCDN-Block.sgmodule`（Mac 与 iPhone 共用，需开启 MitM 与 Rewrite 才能启用 `:4483` 302 跳转）

- 秒拒 B 站家宽与调度 PCDN（`mcdn.bilivideo.*`、`xy*x*x*x*xy.edge.mountaintoys.cn`、`szbdyd.com`、`*pcdn*.biliapi.net`、`ppio.bilivideo.com`、`upos-*302ppio*.bilivideo.com`、`solseed.cn`）、抖音金山云网格与跨网家宽 PCDN（`bvmlt.top`、`shenzhyu.work`、`yingt.fun`、`110.43.121.3`、`ydycdn.cn`、`ndcpp.com`、`*.free-lbv*.idouyinvod.com`，不触碰 `douyinvod.com` 官源）以及网心云、腾讯视频、爱奇艺、快手、斗鱼、虎牙等第三方 PCDN 子域；
- 保留不直接拒掉 `b-baaa*.edge.mountaintoys.cn:4483`（实测直接封死整个 `mountaintoys.cn` 会导致约一半 B 站视频无备胎而黑屏/无声）与明文跨网跳转域 `*.yirujs.com`，改为仅对 `/upgcxcode/` 点播分片返回 `HTTP 302` 跳转至官方商业 CDN；
- 支持通过模块参数 `MirrorHost` 随时切换目标官源：默认 `upos-sz-mirrorali.bilivideo.com`（阿里云），也可改为 `upos-sz-mirrorhw.bilivideo.com`（华为云）、`upos-sz-mirrorcos.bilivideo.com`（腾讯云）或 `upos-sz-mirrorbd.bilivideo.com`（百度云）；
- 因为是 `302` 跳转，视频正文直连官方商业 CDN 下载，不经过 Surge MitM 解密。

> 各地区、各运营商（电信 / 联通 / 移动 / 广电）和视频平台的 PCDN 马甲域名变化很快，特别欢迎提交 PR 补充新域名或反馈误杀！

## T3 Code 代理加速

文件：`T3Code-Proxy.sgmodule`

将 T3 Code 远端中继域名（`t3.codes` / `t3coderelay.com`）交给 `Proxies` 策略组，避免国内直连 Cloudflare 晚高峰丢包与高延迟；不需要时一键关闭即可恢复直连。

## SideStore 刷新模式（关闭 IPv6 VIF）

文件：`SideStore-Refresh.sgmodule`（仅 iOS）

主配置日常保持 `ipv6-vif = auto` 接管 IPv6 流量；每 7 天需要通过 SideStore 刷新签名时，临时启用该模块覆盖为 `ipv6-vif = disabled`，刷完关闭即可。

## Apple 下载加速 · 金山云江苏电信

文件：`AppleCDN-Kingsoft-JSCT.sgmodule`

将 App Store（`iosapps.itunes.apple.com`）与系统更新（`updates.cdn-apple.com`）定向到苹果金山云江苏电信专用池（`*.jsd.ksyunv5.com`），避开阿里云单连接限速节点。适合江苏电信宽带，出国漫游或下载异常时一键关闭即可。

## 安装

在 iPhone 或 Mac 上直接点下面的链接：

- [安装 Apple Intelligence & English Siri](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FAppleIntelligence.sgmodule)
- [安装金融服务 · 美国（Mac / iPhone）](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FFinance-US.sgmodule)
- [安装视频去 PCDN 加速（官源 CDN）](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FVideoPCDN-Block.sgmodule)
- [安装 T3 Code 代理加速](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FT3Code-Proxy.sgmodule)
- [在 iPhone 安装 SideStore 刷新模式（关闭 IPv6 VIF）](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FSideStore-Refresh.sgmodule)
- [安装 Apple 下载加速 · 金山云江苏电信](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FAppleCDN-Kingsoft-JSCT.sgmodule)

也可以在 Surge 的模块页面里选择从 URL 安装：

```text
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/AppleIntelligence.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/Finance-US.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/VideoPCDN-Block.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/T3Code-Proxy.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/SideStore-Refresh.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/AppleCDN-Kingsoft-JSCT.sgmodule
```

## 欢迎贡献（PR & Issue）

非常鼓励并接受各类贡献，不限大小：

- **补充或修正 PCDN / 广告 / 分流域名**：比如 B 站、爱奇艺、腾讯视频、优酷、抖音、快手、斗鱼、虎牙等平台新出现的 PCDN 域名，或某个规则在特定运营商下误伤正常播放；
- **新增实用 Surge 模块**：欢迎贡献通用、可参数化、一键可开关的 `.sgmodule`；
- **改进兼容性与文档**：补充不同 iOS / macOS / Surge 版本的实测说明、优化规则顺序或注释。

提交前请快速看一眼 [CONTRIBUTING.md](CONTRIBUTING.md)（重点：**绝不要提交个人节点、密码、订阅链接、CA 证书或私钥**）。

## 注意事项

普通 Apple 流量仍由主配置里的 `Apple_All.list` 处理。Apple Intelligence 模块要在它之前匹配，否则 `apple.com` 的宽泛规则会先命中。

这个仓库只放公开模块源码。不要提交 Surge 主配置、节点密码、订阅链接、Surge CA 证书或私钥。
