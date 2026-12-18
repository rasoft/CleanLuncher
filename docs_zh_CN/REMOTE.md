> 本文是 [docs/REMOTE.md](../docs/REMOTE.md) 的中文翻译。如有出入，以英文原版为准。

# 帮助住在另一个家的人

本仓库中的所有内容都假设你的电脑和 TV 在同一个 Wi-Fi 上。当 TV 在父母或朋友家时，在你的电脑和他们家之间建立一条私有 [Tailscale](https://tailscale.com) 链路。此后 TV 的行为就如同在你的网络上一样：提示词、`tools/tv.py`、截图和启动器安装都无需更改即可工作，只需使用 `100.x.y.z` 地址代替本地地址。Tailscale 的个人套餐是免费的。

**绝不要在他们家的路由器上把 5555 端口转发到互联网。** ADB 是对 TV 的完全控制，而且机器人会主动扫描互联网上开放的 ADB 端口。

## 你需要什么

- 在你电脑上已登录的 Tailscale。Mac 和 Windows 应用会自动获取子网路由；在 Linux 上还要运行 `sudo tailscale set --accept-routes`。你的电脑不能是 [tagged](https://tailscale.com/kb/1068/tags) 设备，因为 tagged 机器无法访问共享的机器。
- 有人拿着遥控器守在 TV 旁，能和你通电话约二十分钟。
- 以下两种方案之一。

## 方案 A：在 TV 上运行 Tailscale

当 TV 能运行它时最简单的方案：

- **Android TV 和 Google TV：** 从 Play Store 安装 Tailscale。
- **Fire TV：** 从 Amazon Appstore 安装 Tailscale，大多数 2018 年及之后的设备可用。Fire TV Stick 4K Select 不支持，因为它运行 Vega OS（而且那款本来也无法通过 ADB 去臃肿）。

打开应用会显示一个二维码。然后任选其一：

1. **他们把它留在自己的 tailnet 中，并将 TV 共享给你**（家庭场景推荐）。他们用手机扫描二维码并用自己免费的账户登录。然后，在管理控制台（Machines → 那台 TV → **Share**）中，他们向你发送邀请，你接受它。你只能看到那一台 TV，看不到他们家中的其他任何东西，而且他们随时可以撤销。
2. **它加入你的 tailnet。** 他们扫码，你在他们手机上用你的账户登录。更快，但从此这台 TV 就是你设备之一，直到你将其移除。

TV 的 `100.x.y.z` 地址显示在 TV 上的 Tailscale 应用以及你的机器列表中。

## 方案 B：用一台辅助设备作为子网路由器

当 Tailscale 无法安装在 TV 上，或者他们不想在 TV 上安装时使用此方案。他们家里的另一台设备把你的连接转发到 TV 的常规本地地址：

- 一台在会话期间保持开机的 Mac、Windows PC 或 Linux 机器，或一台用于长期设置的 Raspberry Pi；
- 一台 Apple TV，通过其 Tailscale 应用中的 Subnet Router 选项；
- 一台 Synology NAS，从 Package Center 安装 Tailscale。它的 Tailscale 页面（DSM 或 5252 端口）有 Subnet router 部分，但从 tagged 设备打开时是只读的。如果没有 SSH，可运行一次性的任务计划程序任务（控制面板 → 任务计划程序 → 创建 → 触发的任务 → 用户定义的脚本，用户 root，然后运行并删除它）来执行 `/var/packages/Tailscale/target/bin/tailscale set --advertise-routes=192.168.1.0/24`；该设置会持久保留；
- 不要用手机：Android 和 iOS 应用无法路由其家庭网络。

辅助设备必须位于**你的** tailnet 中，因为共享机器不会把它们的子网路由带入其他 tailnet。（如果他们已经运行 tailnet，比如在公司，反向也适用：他们把你添加为用户，你在 Tailscale 应用中把他们的 tailnet 添加为第二个账户，并在会话期间切换到它。）在其上安装 Tailscale，把它显示的登录链接发给你自己；在已登录你的账户的浏览器中打开它。然后广播他们的家庭网络（TV 地址的前三个数字，从 TV 的网络设置中获取）：

```bash
# Mac (standalone app without the CLI: /Applications/Tailscale.app/Contents/MacOS/Tailscale set ...)
sudo tailscale set --advertise-routes=192.168.1.0/24
# Windows, PowerShell as administrator, after enabling IP forwarding
tailscale set --advertise-routes=192.168.1.0/24
# Linux, after enabling IP forwarding (https://tailscale.com/kb/1019/subnets)
sudo tailscale set --advertise-routes=192.168.1.0/24
```

在你的管理控制台中批准该路由：Machines → 辅助设备 → Subnets → Edit。然后你就可以通过其本地地址访问 TV，例如 `TV_HOST=192.168.1.50`。

**两个网络不能重叠。** 如果他们的家与你的使用相同网段（比如都是 `192.168.1.x`），你的电脑就无法区分他们的 TV 和你家里的设备。请使用方案 A，或从另一个网络连接。

## 连接

请他们完全按照[快速开始](../README.zh-CN.md#快速开始)中的步骤打开调试，然后：

```bash
TV_HOST=100.x.y.z tools/tv.py --probe
```

通话期间他们在 TV 上接受 "Allow USB debugging?" 即可。提示词的其余部分照常运行；告诉你的助手这台 TV 是远程的并给它这个地址，以免它扫描你自己的网络。

**只提供无线调试的 TV**（部分 Google TV 机型）：mDNS 发现无法穿越隧道，所以需要他们从开发者选项 > 无线调试中为你读出三样东西：该屏幕上的 IP 地址和端口，以及“使用配对码配对设备”下方的配对端口和配对码。用原生的 `adb` 配对并连接一次：

```bash
adb pair 100.x.y.z:<pairing port> <code>
adb connect 100.x.y.z:<connect port>
```

从那里有两条路线可以到达 TV，其中只有一条会打开明文端口。通过配对本身、且没有其他监听的情况下：将 `TV_ADB_BINARY` 指向同一个 `adb`，保持 `TV_HOST` 为屏幕上的连接端口，工具就会通过已配对的传输运行（[tools/native-adb.md](../tools/native-adb.md)）：

```bash
export TV_ADB_BINARY=/absolute/path/to/adb
TV_HOST=100.x.y.z:<connect port> tools/venv/bin/python -I tools/tv.py --probe
```

或者打开 5555 端口并使用客户端的常规路径：`adb -s 100.x.y.z:<connect port> tcpip 5555`，然后 `TV_HOST=100.x.y.z tools/tv.py --probe`。5555 端口通常会在下次重启以及每次切换无线调试时关闭，而本会话两件事都会发生（下文的“之后”会重启 TV），所以每次都需要重新执行那行 `tcpip`；配对路线没有任何需要重新打开的东西，离开前 5555 上也没有监听需要关闭。

使用方案 B 时，用 TV 的本地地址代替 `100.x.y.z`。

## 你不在场时更重要的事

- **Wi-Fi 是你唯一的入口。** 任何让 TV 掉线 Wi-Fi 的操作也会让你掉线，而且只有 TV 旁的人才能修复。在 Google TV 上，禁用设置向导前先检查保存的网络归谁所有（`dumpsys wifi | grep -o 'cname=[^ ]*'`，见 [TROUBLESHOOTING.md](../docs/TROUBLESHOOTING.md)）。如果显示 setupwraith，请他们先在“设置”中忘记并重新加入该网络。
- **询问，不要猜测。** 提示词中的清单问题（哪些应用、dock、投屏、语音、更新）由他们回答，USB 端口插了什么也一样。
- **把恢复脚本留给他们**，或者至少把它放在你下次连接时能运行的位置。
- **使用方案 A 时，在关闭 ADB 前确保 Tailscale 能在重启后继续工作。** Google TV 的“设置”中没有 VPN 屏幕，所以请通过 ADB 将 Tailscale 设为常开 VPN，重启一次，并检查 `100.x.y.z` 地址是否再次响应：

  ```bash
  TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure always_on_vpn_app com.tailscale.ipn'
  TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure always_on_vpn_lockdown 0'
  ```

  `lockdown 0` 会在 Tailscale 断开时保持互联网可用。在一台 [TCL 43P755](../examples/tcl-g03-google-tv/debloat.txt)（Google TV 11, AR11）上，Tailscale 在启动时启动了但没有重新连接，即使允许了 TCL 的 `APP_AUTO_START` app-op；设置常开后，它在下次启动约 90 秒后恢复到了其 tailnet 地址。撤销：`settings put secure always_on_vpn_app ""`。

## 之后

像 [README](../README.zh-CN.md) FAQ 中“ADB 访问难道不是安全漏洞吗？”那样关闭 ADB，并在移除访问权限前检查它：一旦隧道消失，他们家门外的任何人都无法检查。`<tv ip>` 是你连接时使用的地址：`100.x.y.z`，或方案 B 下 TV 的本地地址。

1. 他们在开发者选项中关闭 **USB 调试**、**网络/ADB 调试**和**无线调试**（取决于 TV 有哪些），并撤销 USB 调试授权。启动器继续工作。如果你是通过无线调试连接的，请他们在关闭前再从无线调试屏幕读出端口；mDNS 无法穿越隧道，所以只有他们能看到。不要复用 Connecting 中的连接端口：无线调试每次启动都会取一个新端口，而在一台 [TCL 65Q7D Pro](../examples/tcl-q7c-google-tv/README.md#connecting-wireless-debugging-only-and-its-port-moves) 上，`tcpip 5555` 重启 adbd 时端口立刻就变了。在无线调试刚关闭后、重启前立即检查该端口：`python3 tools/adb-closed.py <tv ip> <port>` 必须报告该端口已关闭。
2. 他们重启 TV。等它重新回到隧道后，`python3 tools/adb-closed.py <tv ip>` 必须报告端口已关闭，且开发者选项中的无线调试必须仍然关闭。如果它又回来了，让他们关闭它，然后你按步骤 1 检查新端口。使用方案 A 时，他们可能需要先在 TV 上重新打开 Tailscale：在一台 [XGIMI Horizon S Pro](../examples/xgimi-horizon-s-pro/debloat.txt) 上，它重启后不会自行恢复。在它恢复之前，“没有响应”证明不了任何事。
3. 然后移除访问权限：他们撤销共享，或者你在管理控制台中从你的 tailnet 中移除 TV 或辅助设备（或者关闭其路由）。除非他们使用 Tailscale，否则从 TV 上卸载它。

在某台 TV 上发现有所不同？在 pull request 中在此添加一行，并保留使用 `100.x.y.z` 作为地址：TV 的 Tailscale 应用显示的数字标识那一台设备，在页面中写出它们会让每位读者都指向某个人的家。`tests/test_doc_addresses.py` 会拒绝本仓库发布的页面、列表和指南中的真实地址。
