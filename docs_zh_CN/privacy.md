> 本文是 [docs/privacy.md](../docs/privacy.md) 的中文翻译。如有出入，以英文原版为准。

# 麦克风，以及关于它能说些什么

[返回 README](../README.md#the-microphone-and-what-can-be-said-about-it)

“这些软件包中哪一个在监听？”没有一个诚实的一句话答案，而权限扫描只会让情况更糟：

- 在许多电视上，大多数软件包都以 `android.uid.system` 身份运行，于是其中五十个都显示 `RECORD_AUDIO: granted=true`，却没有一个真正在录音。
- 在另一些电视上，麦克风在遥控器里而不在面板上，而一个完全没有音频权限的软件包仍能看到屏幕上的一切——像 `tv.inscape.tvclient.inscapeacr` 这样的 ACR 客户端仅凭画面就能识别内容，只需要 `INTERNET`。

`tools/privacy.py` 报告电视实际给出的信息，而不是猜测：
`TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/privacy.py` 会把语音、ACR 和遥测候选包分成最多四组输出——它能说出用途的三种，以及第四组、标题为“仅按名称匹配，其他一概未知”——每个候选都附带：

- 它的证据——由固件自身的 `voice_interaction_service` 指明、来自 [`examples/`](../examples/) 的已知组件，或者仅仅是一个匹配的名称；
- 该软件包是否声明了 `RECORD_AUDIO`，以及它是否共享系统 UID；
- 返回的 AppOps 历史记录中是否包含麦克风访问。仅配置了模式或仅有一次被拒绝的尝试，都不算访问的证据。

`--write privacy.txt` 会把已识别的候选包转成一份普通的精简清单，因此应用它和撤销它用的都是你已经熟悉的命令（`tools/disable.sh`、`tools/restore.sh`）。第四组中仅按名称匹配的软件包默认不会被包含，除非你传入 `--include-low`；它们正是需要先用 `dumpsys package <name>` 检查的包。

审计最多对 25 个软件包读取 `dumpsys package`，所以在一台名称匹配更多的电视上，报告会显示前 25 个并说明省略了多少个，而 `--write` 也只写入这 25 个：其余的请手动检查。

审计做不到的是证明意图。`appops` 只显示某个操作被触碰过，而不显示之后数据流发生了什么；任何对软件包名称的扫描都无法证明一台电视在录音或不在录音。停用助手是一笔有明确损失的交易（遥控器上的麦克风键、应用内的语音搜索），这正是报告针对每个软件包说明其损失、而不是把它称作胜利的原因。

## ACR，以及屏蔽其服务器

ACR 客户端不一定有一个一看就知道的名字。在 TCL 的 Google TV 电视上，Samba TV 的帧服务器就住在 `com.tcl.ttvs` 里面、紧邻固件更新器，所以只搜索软件包名称会漏掉它。`dumpsys package r | grep -i -E 'samba|acr'` 会列出携带它的组件，无论它们位于哪个软件包中；`pm list features | grep -i acr` 则显示固件是否开启了该功能。审计会列出 [`examples/`](../examples/) 中已知的 ACR 软件包，停用它们就是解决办法：关掉的客户端不会发送任何东西。

关闭并不等于清空：在你停用它之前客户端收集的内容仍留在它自己的应用数据中，而停用一个软件包并不会删除这些数据。`pm clear <package>` 才是删除软件包数据的命令——[Haier M638 说明](../docs/devices/haier-m638-mooka-ud-yunos44.md)对四个遥测软件包执行了该命令以清除它们积累的数据，而这些软件包依然保持安装并启用——所以清除客户端数据是关闭客户端之后的第二步。如果该客户端是电视自己要用的某个软件包的组件（比如上面的 `com.tcl.ttvs`），那么清除它删掉的是这个软件包自身的状态，而不是某个追踪器的数据。固件更新也可能把软件包重新启用，这正是[固件更新](firmware-updates.md)和 `tools/check.py` 的用途所在。

DNS 屏蔽是第二层防护，用于你决定保留的客户端，或者随更新又卷土重来的客户端。Android TV 没有无需 root 就能编辑的 hosts 文件，所以屏蔽要放在网络上：由路由器作为 DNS 下发的 Pi-hole 或 AdGuard Home，或者采用你自己规则的私人 DNS 解析器（个人的 AdGuard DNS 或 NextDNS 配置）。[FAQ](faq.md#它也能拦截应用内部的广告吗)中提到的公共 AdGuard DNS 服务器在 2026 年 11 月检查时并未屏蔽 Samba TV 的 `cid.samba.tv` 主机。[Watching the Watchers 屏蔽列表](https://github.com/IlgarNEU/Watching-the-Watchers/tree/main/Blocklist)（东北大学，2026）中的二级域名，以及每个域名所属的 ACR 服务：

| 屏蔽域名 | ACR 服务 |
|---|---|
| `samba.tv` | Samba TV（Sony、Philips 和 TCL 的 Google TV 电视） |
| `alphonso.tv` | Alphonso（LG webOS、部分 Android TV 盒子） |
| `samsungacr.com`, `acr-us-prd.samsungcloud.tv` | Samsung |
| `tvinteractive.tv` | Inscape（Vizio） |
| `acr.unruly.co` | Unruly（VIDAA） |
| `scribe.logs.roku.com` | Roku |

同一份列表还指出 Samba TV 也会连接一个固定地址 `216.183.117.80`，只有路由器防火墙规则才能拦住它。通过自己的 DNS over HTTPS 解析域名的电视会完全绕过 DNS 屏蔽，而且厂商会重命名主机，所以要在解析器的日志中检查新出现的名称，而不要指望这份列表始终完整。

### TCL 自己的服务器：针对保留 `com.tcl.ttvs` 的电视

停用 `com.tcl.ttvs` 也会一并带走固件更新器和“系统更新”页面，所以机主可能会保留它，转而屏蔽它的服务器。下面这些是 TCL 应用中所提及的 TCL 云域名，来自一台 TCL 55C7L（G08_4K_GB、UTT2.250416.001 AU02、EU 固件），以及每个域名的用途，还有那台电视在一周时间里（2026 年 11 月）在解析器日志中实际请求过哪些：

| 屏蔽域名 | TCL 拿它做什么 | 是否被请求 |
|---|---|---|
| `leiniao.com` | TCL 的云：观看与使用分析、设备标识符、远程配置、主屏幕内容、预装应用、搜索以及固件更新（见下文） | 是，多个主机 |
| `cedock.com` | 设备注册（向厂商上报“基本信息”），`eu-`、`as-` 和 `na-` 主机 | 是 |
| `tcllauncher.com` | 主屏幕的 TCL 内容和 TCL Channel | 是 |
| `huan.tv` | 固件过滤器（`eu-filter-upgrade.huan.tv`）以及工厂菜单的管理页面 | 是，即固件过滤器 |
| `tclking.com` | 远程诊断（它下发诊断要访问的地址）和 Alexa 客户端 | 否 |
| `tclai.top` | USB 媒体播放器的海报和标题，随文件名一起发送 | 否 |
| `my7v.com` | 测试和调试主机 | 否 |

屏蔽整个 `leiniao.com` 和 `huan.tv` 也会阻止固件更新：此时 设置 > 系统 > 关于 > 系统更新 会因网络错误而失败。要更新的话，在更新期间放行这三个主机，更新后再重新屏蔽；如果你希望更新自动到达，就保持放行：

```
@@||on-hw-tdp-o.api.leiniao.com^
@@||on-hwupgrade-o.api.leiniao.com^
@@||eu-filter-upgrade.huan.tv^
```

`on-hw-tdp-o` 是更新检查所需的那个：没有它，更新器会记录 `Failed to connect to on-hw-tdp-o.api.leiniao.com`。固件下载本身来自服务器当时下发的某个地址，所以更新期间要留意解析器日志。与 ACR 一样，DNS 屏蔽无法阻止直接连向 IP 地址的连接，而且上面这些名称只是一个构建版本所使用的。
