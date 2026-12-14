# Surge 共享模块

这个仓库维护 Apple Intelligence、抖音直连、金融服务、Apple 金山云下载加速、T3 Code 代理加速以及 iOS SideStore 刷新模式模块。两端通用模块供 iPhone 与 Mac 共享，标注 iOS 专用的模块仅在 iPhone 启用。

## Apple Intelligence & English Siri

文件：`AppleIntelligence.sgmodule`

它把英文 Siri、Apple Intelligence、Private Cloud Compute、OHTTP 中继和照片高质量消除需要的域名送到同一个代理策略。

安装时只声明一个参数 `Policy`。默认值是 `TW-UrlTest`，也就是你现在使用的手动选择组。这个组需要支持 TCP 和 UDP/QUIC。如果 PCC 或照片消除持续报错，建议改成一个固定的节点，避免会话中途更换出口 IP。

模块不包含 MITM，也不需要安装证书。

## 抖音 / 字节跳动直连

文件：`Douyin-Direct.sgmodule`

它把抖音、豆包、西瓜视频、今日头条和常见的字节跳动域名固定为 `DIRECT`。主配置里不再需要 `DouYin` 策略组和 `DouYin.list`。

## 金融服务 · 美国（GitHub 版）

文件：`Finance-US.sgmodule`（Mac 与 iPhone 共用）

统一维护金融服务分流规则：PayPal 及其生态/风控域名走主配置里的 `PayPal` 策略组，Bybit 固定走土耳其节点，常见海外金融（含 Infini、`okx.com`/`okex.com`）走 `US`，其余收录的 OKX 域名走 `Proxies`。

> 注意：Surge 模块不支持定义 `[Proxy Group]`，`PayPal` / `US` / `Proxies` 策略组仍保留在主配置 `xtsurge.conf` 中；两端启用 GitHub 版后即可移除旧的本地金融模块。

## Apple 下载加速 · 金山云江苏电信

文件：`AppleCDN-Kingsoft-JSCT.sgmodule`

将 App Store（`iosapps.itunes.apple.com`）与系统更新（`updates.cdn-apple.com`）定向至苹果金山云江苏电信专用池（`*.jsd.ksyunv5.com`），避开阿里云单连接限速节点。出国漫游或换运营商时可一键关闭。

## T3 Code 代理加速

文件：`T3Code-Proxy.sgmodule`

将 T3 Code 远端中继域名（`t3.codes` / `t3coderelay.com`）交给 `Proxies` 策略组，避免国内直连 Cloudflare 晚高峰丢包与高延迟；不需要时一键关闭即可恢复直连。

## SideStore 刷新模式（关闭 IPv6 VIF）

文件：`SideStore-Refresh.sgmodule`（仅 iOS）

主配置日常保持 `ipv6-vif = auto` 接管 IPv6 流量；每 7 天需要通过 SideStore 刷新签名时，临时启用该模块覆盖为 `ipv6-vif = disabled`，刷完关闭即可。

## 安装

在 iPhone 或 Mac 上直接点下面的链接：

- [安装 Apple Intelligence & English Siri](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FAppleIntelligence.sgmodule)
- [安装抖音 / 字节跳动直连](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FDouyin-Direct.sgmodule)
- [安装金融服务 · 美国（Mac / iPhone）](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FFinance-US.sgmodule)
- [安装 Apple 下载加速 · 金山云江苏电信](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FAppleCDN-Kingsoft-JSCT.sgmodule)
- [安装 T3 Code 代理加速](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FT3Code-Proxy.sgmodule)
- [在 iPhone 安装 SideStore 刷新模式（关闭 IPv6 VIF）](surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsummer87279149%2Fsurge-shared-modules%2Fmain%2FSideStore-Refresh.sgmodule)

也可以在 Surge 的模块页面里选择从 URL 安装：

```text
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/AppleIntelligence.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/Douyin-Direct.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/Finance-US.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/AppleCDN-Kingsoft-JSCT.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/T3Code-Proxy.sgmodule
https://raw.githubusercontent.com/summer87279149/surge-shared-modules/main/SideStore-Refresh.sgmodule
```

## 注意事项

普通 Apple 流量仍由主配置里的 `Apple_All.list` 处理。Apple Intelligence 模块要在它之前匹配，否则 `apple.com` 的宽泛规则会先命中。

这个仓库只放模块。不要提交 Surge 配置、节点密码、Surge CA 证书或私钥。
