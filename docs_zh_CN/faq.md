> 本文是 [docs/faq.md](../docs/faq.md) 的中文翻译。如有出入，以英文原版为准。

# 常见问题解答：详细版

[返回 README](../README.zh-CN.md#常见问题)

README 中每个问题都给出了简短回答。下面这些则是需要更多篇幅展开的问题。

## 这安全吗？会让电视变砖吗？

不会刷写任何固件、不会 root，也不会删除任何内容；软件包只是在用户配置文件中被停用。风险在于停用了电视所依赖的东西，这正是清单会分成小批次应用、并随时备好恢复脚本的原因。即使没有这些工具，电视自带的 设置 → 应用 页面也能重新启用软件包。

如果电视已经无法启动到足以进入该页面或使用 ADB 的程度，通常的退路是在恢复菜单中执行恢复出厂设置（[#1578](https://github.com/Gathin23/cleanyourtv/issues/1578)）：

- 这些工具所做的所有更改都位于恢复出厂设置会清除的用户数据中，因此每个被停用的应用都会回来，新桌面也会消失，连同你自己的应用和账户一起。
- 如果恢复出厂设置后电视仍循环重启，那更像是硬件问题，而不是精简优化所致（[#1592](https://github.com/Gathin23/cleanyourtv/issues/1592)）。

[故障排查](../docs/TROUBLESHOOTING.md#working-on-the-tv)中记录了目前遇到的情况。

## ADB 访问不是一个安全漏洞吗？

它只是在电视上明确地点一次“允许此计算机”，与开发 Android 应用时相同。网络 ADB 在端口 5555 上以明文传输，而在 `ro.adb.secure=0` 的固件上（或在调试版本、Android 4.4 上该值未设置时），局域网内的任何设备都能获得 shell，所以用完后请关闭它：

1. 在电视上：进入 开发者选项 → 关闭 **USB 调试**、**网络/ADB 调试** 和 **无线调试**（电视上有什么就关什么），并撤销 USB 调试授权。
   - 无线调试监听它自己的端口，即使在关闭 USB 调试后仍保持开放（在一台 Chromecast with Google TV 4K 上见过这种情况）。
   - 在关闭它之前先记下该端口（`adb mdns services` 会把它列为 `_adb-tls-connect._tcp`），并在重启之前立即检查：`python3 tools/adb-closed.py <tv ip> <port>` 必须显示该端口已关闭。
   - 重启之后，旧的端口号无论如何都会显示为已关闭：无线调试每次启动都会使用新端口。
2. 重启电视，然后在你的计算机上确认该端口已经消失：
   `python3 tools/adb-closed.py <tv ip>` 必须显示该端口已关闭。
   - 开发者选项中的无线调试必须仍处于关闭状态，并且 `adb mdns services` 不得为这台电视列出任何 `_adb-tls-connect._tcp` 条目；如果它又出现了，请将其关闭，并按第 1 步检查它的新端口。
   - 使用 `nc -vz <tv ip> 5555` 时，只有“Connection refused”才算数：在 macOS 上，本地网络隐私权限可能会阻止 `nc`，即使端口是开放的也会以“No route to host”失败。

桌面在没有调试的情况下仍可正常工作。

## 它也能拦截应用内部的广告吗？

部分可以，借助 Android 的私人 DNS（Android 9 及更高版本）。把它指向一个拦截广告的解析器，例如 [AdGuard DNS](https://adguard-dns.io)，所有应用的广告和追踪器域名都会停止解析，是全系统范围的，并且重启后依然有效。代价是：该解析器会看到电视发出的每一次 DNS 查询。

```bash
tools/tv.py 'settings put global private_dns_specifier dns.adguard-dns.com'
tools/tv.py 'settings put global private_dns_mode hostname'
```

它无法去除 YouTube 广告，因为这些广告与视频来自同一批服务器。

当电视报告“无互联网连接”时，说明解析器宕机或不可达——或者，在一台没有电池供电时钟的盒子上电源断电后（或关闭了 `auto_time` 时），时钟会重置为固件构建日期，于是 DNS-over-TLS 以“证书尚未生效”为由拒绝解析器的证书，而 NTP 又无法解析其服务器来校时——这时切回原设置即可恢复一切：
`tools/tv.py 'settings put global private_dns_mode opportunistic; settings put global auto_time 1'`。

- 这一行需要重新打开调试，因为 Android TV 的设置应用没有私人 DNS 页面（AOSP 中没有，Chromecast with Google TV 4K 上的 Google TV 14 中也没有）。
- ADB 连接的是电视的地址，所以即使解析器宕机也能连上。

能正常应答的解析器仍可能单独弄坏某一个应用，因此如果只有一个应用失败而其余应用都能播放，在调试该应用之前请先查看[某个应用无法播放](../docs/TROUBLESHOOTING.md#one-app-refuses-to-play-while-the-rest-of-the-tv-is-online)。

## 电视自带的设置里也有值得改动的开关吗？

有几个。它们不需要 ADB，用遥控器就能改回来，而且精简优化不会动它们（“使用情况与诊断”和“仅应用模式”除外）：它们的页面属于设置和 Play 服务，而每个清单都会保留这两者。这些路径以 Google TV 为准；其他 Android TV 版本会移动其中一些位置。

- **设置 → 隐私 → 广告**：删除广告 ID，或开启“选择退出广告个性化”。在 Android TV 上它位于 关于 → 法律信息 → 广告（部分电视上在“设备偏好设置”中）。
- **设置 → 隐私 → 位置** 关闭。之后桌面上的网络胶囊可能显示“Wi-Fi”而不是网络名称。
- **设置 → 隐私 → 使用情况与诊断** 在精简优化之前关闭。在 Chromecast with Google TV 4K 上，该页面来自 setupwraith，而大多数 Google TV 清单为了替换桌面会停用它；在一台 [Hisense 50A6H4](../examples/hisense-smarttv-4k-ffm-android11/debloat.txt) 上，精简优化之后打开该页面什么都不显示。[Xiaomi TV Box S 3rd gen 说明](../examples/xiaomi-mitv-afmu0/README.md#usage--diagnostics-after-the-debloat)给出了之后修改此项时经过验证的顺序。
- **设置 → 网络和互联网 → 始终可扫描** 关闭。它允许 Google 的位置服务和其他应用在 Wi-Fi 关闭时仍扫描 Wi-Fi 网络，因此对于使用有线网络的电视尤为重要。
- **设置 → 账号与登录 → 你的个人资料 → 仅应用模式**，前提是 launcherx 保持启用（`stock_home_redirect`，或 Chromecast 的 `debloat-keep-cast.txt`）。此时 Google TV 自带的桌面会去掉个性化推荐而投屏仍然可用，但搜索和助手会关闭。这个开关位于 launcherx 中，因此停用 launcherx 的清单也会把它一并移除。

在 Fire OS 上：设置 → 偏好设置 → 隐私设置，关闭基于兴趣的广告、设备使用数据和收集应用使用数据。它们会与 Amazon 账户同步，所以请在菜单中修改，而不要用 `settings put`。
