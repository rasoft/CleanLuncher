> 本文是 [docs/launcher.md](../docs/launcher.md) 的中文翻译。如有出入，以英文原版为准。

# 桌面

[返回 README](../README.zh-CN.md#桌面功能)

一款面向 Android TV 的小巧原生桌面：**约 609 KB**，纯 Java 编写，专为 1 GB 内存的电视设计。没有模糊效果，没有视频，不申请网络权限，也没有后台服务。本页介绍 README 未展开的细节：设置、语言、遥控器按键以及自行编译。主题可以设置的每一个键都在 [`themes/README.md`](../themes/README.md#keys) 中，可选开关及其截图见 [`docs/switches.md`](switches.md)。

## 适用电视

**电视**需要 Android 8.0（API 26）或更高版本：`minSdk` 是 [`launcher/app/build.gradle`](../launcher/app/build.gradle) 中的编译下限，安装脚本会在编译前向电视查询 `ro.build.version.sdk`，因此较旧的电视会同时获知这两个最低版本要求，而不是在 `pm install` 时直接失败（这类电视上还能做什么，见[故障排查](../docs/TROUBLESHOOTING.md)）。

## 自行编译

需要 JDK 17 和 Android SDK platform 34。在 macOS 上：`brew install openjdk@17 android-commandlinetools` 以及 `sdkmanager "platforms;android-34" "build-tools;34.0.0"`。在 Linux 上，安装脚本会查找 `~/Android/Sdk` 和 PATH 中的 `java`。

编译过程会读取两个项目属性。第一个是 `launcherApplicationId`（见 [`launcher/app/build.gradle`](../launcher/app/build.gradle)），未传入时默认为 `com.gathin.tvhome`。它之所以存在，是因为某些固件只接受其白名单中允许作为 Home 的包名，因此这类电视需要用另一个 id 编译——中国大陆版小米使用 `com.ts.launcher`，酷开（Coocaa）使用 `com.coocaa.tvhome`。`launcher/build-and-install.sh` 会以默认 id 编译并安装，也可以自行指定另一个 id：`LAUNCHER_APPLICATION_ID=com.ts.launcher launcher/build-and-install.sh`（PowerShell 版本对应 `-LauncherApplicationId`）会以该 id 编译 APK，并在后续步骤——启动检查、Home 交接、辅助功能授权——中针对它而非默认 id 操作。该选项需要显式启用，不做自动检测：白名单是所安装桌面的属性，事前没有任何方法区分中国大陆版电视和国际版电视。类名不跟随 id 变化，因此组件写作 `com.ts.launcher/com.gathin.tvhome.MainActivity`；当两个名称不同时，脚本会明确写出类名。不通过脚本编译同样可行：`./gradlew assembleRelease -PlauncherApplicationId=<id>` 会在 `launcher/app/build/outputs/apk/release/app-release.apk` 生成 APK。[各设备说明](../docs/devices/)和[故障排查](../docs/TROUBLESHOOTING.md)列出了每款这类电视需要的 id。

第二个是 `bootListing`，未传入时为 `false`。`BOOT_LISTING=1 launcher/build-and-install.sh`（PowerShell 版本对应 `-BootListing`）会在编译时启用桌面中一个什么都不做的 `BOOT_COMPLETED` 接收器，使海信的启动管理能列出该桌面并在此将其开启。运行 Android 11 的海信 `songshan` 机型需要它，遥控器的辅助功能才能在重启后重新绑定；见[故障排查](../docs/TROUBLESHOOTING.md)。

## 配置

[`config.xml`](../launcher/app/src/main/res/values/config.xml) 可设置：

- 快捷栏顺序、隐藏的应用以及直播电视（Live TV）的包名；
- 列数（从 5 列起卡片会缩小）以及快捷栏下方的行数；
- 网络按钮可选关联的 VPN 应用；
- `reduced_motion`，用于 GPU 性能跟不上动效的电视。

主题可以设置相同的键，另外还能设置背景色和壁纸。

## 桌面设置与默认桌面

短按**设置**打开电视自身的系统设置；在它上面长按确定可打开其菜单：

- **桌面设置**。启用 `launcher_settings_button` 后，短按会直接打开桌面设置，菜单中也不再列出该项。
- **原生设置**，用于电视在 Android 设置之外自带一套设置应用的情况——小米中国版、TCL/FFALCON 和 Fire OS 都在 `settings_fallback_components` 中——因为那套应用里有 Android 设置没有的页面，例如带 ADB 开关的小米「账号与安全」。
- **模块卡片**，需启用 `module_cards`。
- **编辑快捷栏**，需启用 `dock_row`。
- **调整应用顺序**：按确定拿起应用，方向键移动，按返回放下，再按一次返回结束。启用 `tile_menu`（自 3.3 起默认开启）后，在卡片上长按确定会提供**移动**，可直接拿起该应用。
- **重新启动…**，在 `HomeKeyService` 运行时出现，用于打开系统电源菜单（桌面应用本身不能重启电视）。

**卡片菜单。** 启用 `tile_menu`（自 3.3 起默认开启）后，在卡片上长按确定——或按遥控器的菜单键——会打开一个小菜单：不在快捷栏中的卡片有**添加到快捷栏**，已在快捷栏中的卡片有**替换为其他应用**（两者都需 `dock_row`），然后是**移动**、**从首页移除**（需启用应用库）以及固件提供该页面时的**应用信息**。添加到快捷栏会让你选择一个快捷栏位置并把该应用换进去；替换为其他应用则让你选择要换入的应用，两者互换位置。按返回退回一步，在第一步按返回则关闭菜单。快捷栏中的空位没有菜单。

**编辑快捷栏**（设置菜单中的一项，需 `dock_row`）是从另一端进入同一模式：焦点首先位于快捷栏上，在一个位置上按确定会将其余位置变暗，随后焦点移到应用网格，在任意卡片上按确定就会把该应用换入所选位置并结束模式。方向键照常移动焦点，模式开启时，确定键上的应用永远不会被打开。按返回退回一步——从选择应用退回选择位置，再退一步退出模式——新顺序在退出模式时保存，因此连按两次返回可以在不替换的情况下退出。

桌面设置页面从上到下有这些选项：

- **调整应用顺序**，仅在启用 `launcher_settings_button` 时出现，功能与菜单中的相同。
- **每行应用数** 4、5、6 或 7；**快捷栏下方行数** 0 到 3，即快捷栏区域下方保持可见的卡片行数；**快捷栏区域不透明度** 100%、70%、50% 或 30%。后两项仅在快捷栏独占一行（`dock_row`，默认开启）时生效。
- **时钟**：**跟随系统**遵循电视的 12 或 24 小时制设置；**12 小时制**或**24 小时制**则无论电视使用哪种制式，都把桌面的时钟（首页和时钟屏保）设为所选制式（主题中的 `clock_format`）。
- **壁纸**：主题图库中的一张图片（或它的 `wallpaper.jpg`）、**无**，或**主题默认**。选定后会固定显示该图片并停止轮换，直到你选择主题默认、按「跟随主题」，或再次推送主题。
- **动效**开启或关闭；开启动效后还会出现**高级效果**（卡片上浮、图标缩放和平滑的环境色过渡；可能占用更多内存）。
- **开机时打开**，仅在启用 `open_on_start_choice` 时出现：关闭，或选择一个应用，在电视启动后第一次出现首页时用它代替首页打开。每次开机只生效一次，因此按 Home 和返回仍能回到桌面。
- **跟随主题（重置电视端选择）**，清除以上所有选择。推送或重置主题也会清除它们。
- **选择默认桌面**会打开 Android 的桌面选择器，**电视系统设置**则打开电视自身的设置页面。

**更改默认桌面：** 桌面设置和可选的「默认桌面」卡片（`show_home_settings_shortcut`）都会打开 Android 的桌面选择器。选择原始桌面即可不再将 CleanYourTV 作为 Home，选择 CleanYourTV 则恢复使用它。原始桌面必须处于启用状态；如果它已被安装脚本停用，请先运行[恢复脚本](../README.zh-CN.md#恢复原始桌面和应用)。部分电视不提供桌面选择器。

## 语言

英语、德语、丹麦语、西班牙语、拉丁美洲西班牙语、加泰罗尼亚语、法语、俄语、塞尔维亚语（拉丁字母）、斯洛文尼亚语、波兰语、捷克语、意大利语、葡萄牙语、土耳其语、阿拉伯语、希伯来语、简体中文、繁体中文（台湾）、泰语、芬兰语、越南语、孟加拉语、印度尼西亚语、挪威博克马尔语、瑞典语、荷兰语、乌兹别克语（拉丁字母）、乌克兰语、日语、韩语、阿斯图里亚斯语、匈牙利语、希腊语和斯洛伐克语。桌面会跟随电视的语言。Android 13 及以上可以只给桌面单独设置语言：`tools/tv.py 'cmd locale set-app-locales com.gathin.tvhome --locales ca'`。

希伯来语采用镜像布局：

- 菜单按钮在左侧，日期和时钟在右侧，问候语位于其上；
- 快捷栏和应用行从右侧开始，遥控器导航方向也随之对应；
- 输入源选择器的图标和标签在右侧；
- 日期带有月份前缀 ב（例如 19 באוקטובר）。

| ![希伯来语首页：按钮在左侧，问候语、时钟和日期在右侧](../docs/hebrew-home.png) | ![快捷栏与网格：两行都从右侧开始](../docs/hebrew-apps.png) |
|---|---|
| ![输入源菜单：来源名称和图标在右侧，未连接的项在左侧](../docs/hebrew-inputs.png) | ![时钟屏保：日期在时间下方，位于中心偏右](../docs/hebrew-screensaver.png) |

时钟屏保的日期和时间右对齐。俄语覆盖所有界面，包括比赛周末、节日问候和波斯历（Shamsi）日期。其他语言保持原有布局。

## 模块卡片

任何电视应用都可以声明自己的卡片（标题、说明、光晕）。桌面会对每个应用询问一次，默认将其隐藏，并按该应用的签名密钥和卡片名称记住你的回答。在设置上长按确定，选择「模块卡片」即可更改。制作方法见 [`docs/modules.md`](modules.md)；约定见 [`docs/specs/card.md`](../docs/specs/card.md)。现成的模块在 [`addons/`](../addons/) 中，[cleanyour.tv/addons](https://cleanyour.tv/addons) 集中展示了主题、开关和扩展应用。

## 时钟屏保

在电视的屏保设置中选择「Clock」，或通过 ADB 设置：

```bash
tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream; settings put secure screensaver_enabled 1'
```

## 遥控器按键

- 一个可选的辅助功能服务可让遥控器的**输入源**按键在 Google TV 上继续工作（安装时使用 `INPUT_KEY_SERVICE=1`）。
- 它还能恢复原本只有原始桌面会响应的其他按键，例如 **YouTube** 键（通过 `config.xml` 或主题中的 `app_keys` 和 `input_key_keycodes`；`HOME_KEY_SERVICE=1` 也会读取 `app_keys`）。
- `app_keys` 条目上的 `hold:` 前缀可给该按键指定第二个应用：普通按压打开不带前缀的应用，按住半秒则打开带 hold 前缀的应用（可按按键码或 `hold:scan:...` 指定）。条目也可以指向某个 activity（`package/.Activity`），例如扩展应用的快捷栏，而不是应用的启动入口。`front:` 前缀设置当该按键对应的应用已在前台时，短按会打开什么。这需要绑定 `HomeKeyService`（`HOME_KEY_SERVICE=1`）；此时 `InputKeyService` 也会跟随它。
- `app_keys` 条目也可以用动作代替应用：`back`、`home`、`recents`、`mute`、`sleep`（待机，Android 9 及以上）、`screensaver`、`settings`、`wifi`、`library`（打开首页并展开应用库，用于遥控器的应用键；需要 `app_library`）、`ignore`（按键不执行任何操作）或 `notifications`（系统的通知面板：带音频输出和 Wi-Fi 卡片的 Google TV 仪表盘），这样闲置的彩色按键可以用来静音，长按则让电视进入待机。`action:<intent action>` 会启动对应的 intent action，用于那些若不通过该 action 打开就会自行关闭的厂商界面，例如 TCL 的图像面板（`action:android.settings.DISPLAY_SETTINGS`）。
- `HOME_KEY_SERVICE=1` 还会修复 Home 键发送 ALL_APPS 的电视棒，并让遥控器的**齿轮**按键打开设置，即使该键是 Android 未映射的（在 config.xml 中配置扫描码或按键码）。
- 启用 `settings_key_panel` 后，齿轮键会在首页或任意应用之上打开一个[小型快捷设置面板](../docs/quick-settings-panel.jpg)：电视设置、显示、网络、应用和桌面设置。

完整的 `app_keys` 格式见 [`themes/README.md` 的按键表](../themes/README.md#keys)。

## 导航与应用图像

向上和向下每次移动一行。顶部按钮不会向下穿透到卡片，从顶部按钮按向下会回到此前所在的快捷栏卡片。桌面会记住上次聚焦的应用，安装或卸载应用时，若首页处于打开状态，卡片会即时刷新。应用横幅按 xhdpi 或更高分辨率加载，因此低密度电视界面不会在焦点放大前先将其降采样。
