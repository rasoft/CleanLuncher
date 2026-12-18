> 本文是 [docs/firmware-updates.md](../docs/firmware-updates.md) 的中文翻译。如有出入，以英文原版为准。

# 固件更新之后

[返回 README](../README.md#after-a-firmware-update)

更新是覆盖在已清理的系统之上安装的：清单里的软件包会回来，HOME 会切回原始桌面，还会出现没有任何清单提到的新预装应用。这里的其他东西都不会察觉这些变化，所以要拿你应用过的清单来对照电视。

## 重新打开 ADB，然后检查

检查与 `--fix` 都是通过网络 ADB 访问电视的。如果你按[ADB 访问不是一个安全漏洞吗？](faq.md#adb-访问不是一个安全漏洞吗)所述关闭了 ADB，请先重新打开：按照[快速开始](../README.zh-CN.md#快速开始)第 1 步重新开启 USB 调试，以及电视上若有的网络/ADB 调试。如果一台电视的 5555 端口只能通过无线调试打开，也请开启无线调试，并用原版 `adb` 重新配对。从那时起两种方式都可行：要么像[手动操作](../README.zh-CN.md#手动操作)中那样执行 `adb tcpip 5555`（通常只在电视重启前有效），要么保持 5555 关闭、通过已配对的传输通道来检查，下文命令之后的那一段会说明后者。
关闭 ADB 已撤销了这台计算机的授权，因此走 5555 方式时，检查连接时电视上会弹出“允许 USB 调试？”，而配对方式则什么都不问：它的配对码在你配对时已经输入过了。在 ADB 关闭期间，即使电视开着且 `TV_HOST` 正确，检查也只能报告“无法连接电视”。做完之后请用同样的方式关闭 ADB。打开 ADB 后执行：

```bash
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/<your tv>/debloat.txt
```

在 Windows 上同样的命令是 `tools\venv\Scripts\python.exe -I tools\check.py <list>`。

只提供无线调试的电视根本不需要这个明文端口：跳过 `adb tcpip 5555`，将 `TV_ADB_BINARY` 指向同一个 platform-tools 的 `adb`，并把 `TV_HOST` 设为无线调试的连接端口，检查就会通过已经配对的通道进行，5555 上没有任何监听，也不会弹出需要接受的“允许 USB 调试？”（[tools/native-adb.md](../tools/native-adb.md)）。每次运行前都要重新读取该端口，因为它会随无线调试的开关而变化。

## 退出代码，以及每周任务

当电视仍与清单一致时以 `0` 退出，有内容发生偏离时以 `1` 退出，完全无法检查时以 `2` 退出：电视没有应答、没有人及时接受“允许 USB 调试？”提示、清单路径不存在、清单停用了 Android 的核心软件包，或者在 `--fix` 下，该电视和该清单的恢复记录无法读取或更新（此时电视上不会有任何更改）。无法判断哪个应用拥有 HOME 的电视同样以 2 退出：`cmd package` 在 Android 7 之前并不存在，而当 `dumpsys activity` 也没有给出任何 HOME 进程时，这次运行没有可报告的内容，也不会做任何更改（[#795](https://github.com/Gathin23/cleanyourtv/issues/795)）。这类电视从 `dumpsys activity` 读取，也就是 `tools/disable.sh` 已经在读的同一行，因此在其中给出 HOME 进程的电视会被照常检查。
只有 1 才代表偏离，所以一个只在退出码为 1 时才发邮件的任务，在检查根本没运行时反而会保持沉默；对任何非 0 的退出码发邮件，或者把 2 也包含进去，在家庭服务器或树莓派上跑一个每周任务就足以让你得知：

```bash
0 9 * * 1 cd ~/cleanyourtv && TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/<your tv>/debloat.txt
```

`TV_HOST` 会在上述一切之前被读取：未设置它的运行会在 `tools/tv.py` 中带着自己的提示停下并以 2 退出，也就是检查从未运行时的代码，所以要像上面那样把它写在任务行里，因为 cron 不会从你的 shell 继承它。在一台工具的 venv 已经不见了的计算机上运行任务，同样会返回 2，并指出构建它的那行命令。

只有当电视在两次运行之间始终监听网络 ADB，并且已经为运行该任务的计算机接受过“允许 USB 调试？”且勾选了“始终允许来自此计算机”，任务才能得到回应：不勾选的话，电视每次运行都会再问一次，而现场无人接受时，运行就会以 2 退出。留着一个监听中的端口正是[ADB 访问不是一个安全漏洞吗？](faq.md#adb-访问不是一个安全漏洞吗)所说应当关闭的情况，因为网络上的任何东西都能访问它。如果按那里所述关闭了 ADB，每次运行都会以 2 退出：那就改为在更新后手动运行检查，并像上面那样重新打开 ADB。

## 用 `--fix` 恢复

`--fix` 会把清单重新应用到发生偏离的地方：它先把 HOME 切换到清单未停用的那个桌面（如果你用的是 fork，就把软件包名作为第二个参数传入），然后停用重新出现的清单内软件包，再回读电视以确认这两项。它从不自行写入恢复记录，因为只有第一次运行的记录才保存了清理前的状态。如果存在这样一份记录，`--fix` 会先向它补充第二次运行 `tools/disable.sh` 时会加入的内容（清单新增的名称，以及当时未安装、如今已安装并启用的软件包），这样之后 `tools/restore.sh` 仍能把电视恢复到原始状态。HOME 会最先被修复；如果没有桌面可以接管 HOME，`--fix` 不会做任何更改并会说明这一点。

在停用任何东西之前，它会运行与 `tools/disable.sh` 相同的安全检查，因为更新正是这些检查重新变得重要的时刻：如果已保存的 Wi-Fi 网络属于 setupwraith，它会让 setupwraith 保持启用（在以太网下用 `FORCE_SETUPWRAITH=1`）；保留 HDMI/AV 输入所需的软件包（如果你确实想停用它们，用 `TVINPUT_ALLOW=1`）；保留电视用来打开输入和设置的应用（`HANDLERS_ALLOW=1`）；并且绝不会把 HOME 交给厂商的 `FallbackHome` 或工厂测试应用。
每一个被它保留启用的软件包都会附带原因，并以 1 退出，因为在你手动处理掉那个软件包之前，电视还没有回到与清单一致的状态。

## 原始桌面被有意保留为 HOME 的情况

配合 `stock_home_redirect`，原始桌面可以有意保留为 HOME：清单不包含它，安装脚本以 `STOCK_LAUNCHER=none` 运行，Android 把它保留为 HOME，而 `HomeKeyService` 会把它的主屏幕转发给这个桌面。在 Chromecast with Google TV 4K 上，这种配置对应文件夹里的 `debloat-keep-cast.txt`，而不是它的 `debloat.txt`——后者会停用 setupwraith 和重定向配置所保留的那对屏保应用。在 Acer AR55AR2851UDPRO 上则是该文件夹的 `debloat.txt`。检查这些清单时要把原始桌面的软件包作为第二个参数传入。不传的话，检查会期望 HOME 上是 `com.gathin.tvhome`，于是每次运行都会把 HOME 报告为偏离，而 `--fix` 会尝试把 HOME 移过去，而这些电视不会保持住：

```bash
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/google-chromecast-gtv-4k/debloat-keep-cast.txt com.google.android.apps.tv.launcherx
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/acer-ar55ar2851udpro/debloat.txt com.google.android.tvlauncher
```

在原始桌面应当被停用的地方，不要传入这个参数。在安装脚本会停用它的情况下，例如 Chromecast 的 `debloat.txt` 和 XGIMI MoGo 3 Pro 的清单（在那里重定向只是为固件把它重新打开时兜底），HOME 上出现原始桌面就是偏离，而把它作为第二个参数传入反而会掩盖这一偏离。在清单自己停用它的地方，例如 XGIMI MoGo 4 的清单，`check.py` 会以退出码 2 拒绝该参数并且不做任何检查：被清单停用的桌面不可能是 HOME 所保持的那个。

## 停用了更新器的清单

同时停用更新器的清单完全收不到更新。要安装更新，请在电视上重新启用更新器，让电视完成更新，运行 `check.py --fix`，然后再次停用更新器。

## 更新后无法启动时

以上一切都假设更新能够安装成功。有一种情况并非如此：电视下载了更新，重启，然后再也起不来。

其中一例报告是 [#4619](https://github.com/Gathin23/cleanyourtv/issues/4619)：一台 Xiaomi TV S Pro 100 Mini LED 2025（MiTV-MFFU0，`finch`，中国固件 `OS3.0.115.0.UFFMATV`，HyperOS 3）用 `examples/xiaomi-mitv-mffu0/debloat.txt` 清理，该清单保持更新器启用：升级到 HyperOS 4 的 OTA 无法启动，只有在恢复菜单中清除用户数据后电视才恢复过来。机主攻克它的办法，也是最值得提前规划的一点，是在更新*之前*恢复出厂设置：启动电视，恢复出厂设置，然后接收更新，这样更新就完成了。

该报告没有点名任何软件包，也没有附带任何日志，所以这里无法说明是清单中的哪一行导致的，甚至无法说明是清单导致的。一台这样失败的电视上的 `pm list packages` 和 `logcat` 才能回答这个问题，而 issue 就是放置它们的地方。

恢复出厂设置的代价不仅是数据，还有清理成果：每个软件包都会回来，本仓库安装的桌面也随之消失，所以之后要重新安装它并再次应用清单。在这台电视上，这意味着要按其文件夹头部描述的、已加入允许清单的 application id 重新构建。如果更新失败后电视仍能通过 ADB 应答，`tools/restore.sh <list>` 无需恢复菜单就能把系统恢复原状，如[恢复页面](restore.md)所述。

## 更新的 Android 版本

清理不会改变系统版本：`tools/disable.sh` 只停用软件包，而桌面也只是一个 APK，所以电视会停留在其固件所携带的 Android 版本上。机主问这台电视能否升级到 Android 8 或 9（[#4625](https://github.com/Gathin23/cleanyourtv/issues/4625)，一台运行 7.1.1 的 Realtek ATV），实际上是在要厂商必须为该确切型号发布的固件，而厂商的支持页面或更新工具所需要的是型号和构建字符串，`tools/tv.py --probe` 会打印它们。本仓库中没有任何东西会刷写固件，而且除非清单头部另有说明，清单不会动更新器，所以仍在接收更新的电视会照常更新（见上文）。

在低于 Android 8.0（API 26）的电视上完全无法安装这个桌面——APK 的 `minSdk` 是编译期下限，不是一个设置项——但只要固件允许 shell 停用软件包，清单仍然可以应用。[故障排查](../docs/TROUBLESHOOTING.md)中的 `INSTALL_FAILED_OLDER_SDK` 条目列出了在做出任何更改之前需要读取的两个数字。

## 更新器提示系统已是最新版本时

“已是最新”指的是厂商提供给那一台设备的东西，而不是同型号另一台电视所运行的最新构建，所以两台电视可以停留在不同的构建上，却都被告知没有可安装的更新。这里有一个文件夹记录了这种情况：[`examples/xiaomi-mitv-moor2`](../examples/xiaomi-mitv-moor2/debloat.txt) 记录了同型号的 MiTV-MOOR2（venom，MediaTek）运行 `RTM5.220609.003.2674`，而作为其第四台设备运行更旧的 `RTM5.220609.003.1917`；在后一台上清单原样应用，其中三行被跳过，因为该构建不预装这些软件包。[#4760](https://github.com/Gathin23/cleanyourtv/issues/4760) 就是该型号的一位机主，其更新器报告软件已是最新，因此一直停留在 `.1917` 上。

这里没有任何东西会改变一台电视被提供哪个构建：清单只停用软件包，所以一台厂商还没更新的设备并不是在等这个页面上的什么。值得发送的是型号、代号和构建号，`tools/tv.py --probe` 会把它们打印为 `ro.product.model`、`ro.product.device` 和 `ro.build.display.id`：这正是厂商支持页面和更新工具会询问的三项，也是为同型号另一台设备撰写说明时所需的三项。
