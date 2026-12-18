> 本文是 [docs/DOS-AND-DONTS.md](../docs/DOS-AND-DONTS.md) 的中文翻译。如有出入，以英文原版为准。

# 该做与不该做的事

这些是拉取请求最常被打回修改或被关闭的原因。它们来自维护者的评审，每一行都链接了一个示例。这些内容不能取代 [CONTRIBUTING.md](../CONTRIBUTING.md)：它只是一份可以跳过的错误清单。如有疑问，在动手之前先在 issue 里提问。“感谢先问一声”是常见的回复。

## 开始之前：选对位置

| 该做 | 不该做 |
|---|---|
| 把可以独立成应用的组件或磁贴放到 `addons/`，作为模块卡片提交（[#704](https://github.com/Gathin23/cleanyourtv/pull/704)、[#1086](https://github.com/Gathin23/cleanyourtv/pull/1086)、[#1226](https://github.com/Gathin23/cleanyourtv/pull/1226)） | 把它直接做进 `launcher/`，而 `launcher/` 要保持小巧、离线，并受 1 GB 电视的体积预算约束（[#173](https://github.com/Gathin23/cleanyourtv/pull/173)、[#309](https://github.com/Gathin23/cleanyourtv/pull/309)） |
| 把整个启动器、界面改造、移植或大功能放到你自己的仓库里，再在 [SHOWCASE.md](../SHOWCASE.md) 加一行（[#773](https://github.com/Gathin23/cleanyourtv/pull/773)、[#1229](https://github.com/Gathin23/cleanyourtv/pull/1229)） | 给核心提一个 2,000 行的 PR，希望它能塞得下（[#1109](https://github.com/Gathin23/cleanyourtv/pull/1109)、[#1138](https://github.com/Gathin23/cleanyourtv/pull/1138)） |
| 先搜索未关闭和已合并的 PR，并在已有工作的基础上继续（[#972](https://github.com/Gathin23/cleanyourtv/pull/972)、[#1279](https://github.com/Gathin23/cleanyourtv/pull/1279)） | 为 main 已经具备的功能再加一套按键、映射或附加组件：两套会互相打架（[#864](https://github.com/Gathin23/cleanyourtv/pull/864)、[#1173](https://github.com/Gathin23/cleanyourtv/pull/1173)、[#1288](https://github.com/Gathin23/cleanyourtv/pull/1288)、[#271](https://github.com/Gathin23/cleanyourtv/pull/271)） |
| 每个 PR 只提一个想法，其余的分开提（[#326](https://github.com/Gathin23/cleanyourtv/pull/326)、[#488](https://github.com/Gathin23/cleanyourtv/pull/488)、[#1235](https://github.com/Gathin23/cleanyourtv/pull/1235)） | 把电视清单、启动器改动和主题混在一个 PR 里（[#268](https://github.com/Gathin23/cleanyourtv/pull/268)、[#325](https://github.com/Gathin23/cleanyourtv/pull/325)） |

## 任何地方都绝不

- **不卸载、不 root、不绕过。** 这里的一切都通过 `pm disable-user` 禁用，因此 `tools/restore.sh` 可以复原它。不用 `pm uninstall`，没有配套撤销手段不用 `pm hide`，不用 root，也不以任何方式绕过厂商的安装封锁（[#706](https://github.com/Gathin23/cleanyourtv/pull/706)、[#472](https://github.com/Gathin23/cleanyourtv/pull/472)、[#678](https://github.com/Gathin23/cleanyourtv/pull/678)、[#830](https://github.com/Gathin23/cleanyourtv/pull/830)、[#347](https://github.com/Gathin23/cleanyourtv/pull/347)）。
- **不提交预编译二进制文件。** 不要 APK（哪怕作为工作流产物）、`.so` 文件或 zip 压缩包：所有人都从源码构建（[#761](https://github.com/Gathin23/cleanyourtv/pull/761)、[#398](https://github.com/Gathin23/cleanyourtv/pull/398)、[#637](https://github.com/Gathin23/cleanyourtv/issues/637)、[#1298](https://github.com/Gathin23/cleanyourtv/pull/1298)）。
- **不做自动更新器或发布签名**（[#143](https://github.com/Gathin23/cleanyourtv/pull/143)、[#978](https://github.com/Gathin23/cleanyourtv/pull/978)）。
- **不含个人信息。** 共享文件中不要出现局域网 IP、Wi-Fi 名称、你所在的城市或你自己的 dock（[#25](https://github.com/Gathin23/cleanyourtv/pull/25)、[#268](https://github.com/Gathin23/cleanyourtv/pull/268)、[#1212](https://github.com/Gathin23/cleanyourtv/pull/1212)、[#312](https://github.com/Gathin23/cleanyourtv/issues/312)）。在截图中把它们打码。
- **不夹带 CI 或工作流改动**：无效的工作流会停掉所有构建（[#1265](https://github.com/Gathin23/cleanyourtv/pull/1265)、[#1298](https://github.com/Gathin23/cleanyourtv/pull/1298)、[#513](https://github.com/Gathin23/cleanyourtv/pull/513)）。
- **不提交 agent 或工具配置。** 不要提交 `.claude/`、`.codex/`、`.cursor/` 钩子或类似内容：它们会对任何打开仓库的人执行命令（[#286](https://github.com/Gathin23/cleanyourtv/pull/286)）。
- **不记录按键。** 那会把 logcat 变成击键记录（[#176](https://github.com/Gathin23/cleanyourtv/pull/176)）。
- **不让 ADB 一直开着。** 重启后不应有任何东西让网络 ADB 继续监听（[#877](https://github.com/Gathin23/cleanyourtv/pull/877)）。

## 精简清单（`examples/`）

| 该做 | 不该做 |
|---|---|
| 只列出你禁用并正常使用了几天、确认没问题的软件包，并写明型号、Android 版本、固件以及带日期的 `Status:` 行（[#228](https://github.com/Gathin23/cleanyourtv/pull/228)、[#286](https://github.com/Gathin23/cleanyourtv/pull/286)） | 保留模板里的草稿行，或者在文件头写的电视与你实际测试的不是同一台（[#228](https://github.com/Gathin23/cleanyourtv/pull/228)） |
| 将同一固件的另一台电视作为一个单元并入已有文件夹（[#1085](https://github.com/Gathin23/cleanyourtv/pull/1085)、[#1148](https://github.com/Gathin23/cleanyourtv/pull/1148)、[#1210](https://github.com/Gathin23/cleanyourtv/pull/1210)） | 为同一构建新开一个文件夹，或重命名已有的文件夹（[#228](https://github.com/Gathin23/cleanyourtv/pull/228)、[#800](https://github.com/Gathin23/cleanyourtv/pull/800)） |
| 把固件更新器注释掉，并注明用户可以自行选择是否启用（[#1306](https://github.com/Gathin23/cleanyourtv/pull/1306)、[#858](https://github.com/Gathin23/cleanyourtv/pull/858)） | 因为你自己的选择就为所有人禁用更新 |
| 保留键盘、输入/信号源相关软件包、工厂菜单以及唯一的 Home（[#686](https://github.com/Gathin23/cleanyourtv/pull/686)、[#934](https://github.com/Gathin23/cleanyourtv/pull/934)、[#1210](https://github.com/Gathin23/cleanyourtv/pull/1210)） | 列出 Android 的核心软件包：工具会拒绝它们，因为电视可能无法开机（[#884](https://github.com/Gathin23/cleanyourtv/issues/884)） |
| 在 setupwraith 那一行说明它可能掌管已保存的 Wi-Fi，并且在 Google TV 上禁用它会导致投屏失效（[#1146](https://github.com/Gathin23/cleanyourtv/pull/1146)、[#1257](https://github.com/Gathin23/cleanyourtv/pull/1257)、[#1088](https://github.com/Gathin23/cleanyourtv/pull/1088)） | 告诉人们手动禁用 Home 或 setupwraith；`launcher/build-and-install.sh` 会完成切换 |
| 使用 `tools/restore.sh`、`tools/disable.sh` 和 `launcher/build-and-install.sh`（[#806](https://github.com/Gathin23/cleanyourtv/pull/806)、[#813](https://github.com/Gathin23/cleanyourtv/pull/813)） | 在文件夹里放自己的安装或恢复脚本、备份文件夹，或私有 DNS、AdGuard 步骤：清单只负责更改软件包（[#518](https://github.com/Gathin23/cleanyourtv/pull/518)、[#656](https://github.com/Gathin23/cleanyourtv/pull/656)、[#775](https://github.com/Gathin23/cleanyourtv/pull/775)） |
| 把软件包放在清单本身里，必要时写成注释行（[#1259](https://github.com/Gathin23/cleanyourtv/pull/1259)） | 链接到其他仓库的清单，或可能关闭的 PR 编号，而不是链接到这里的一页（[#1175](https://github.com/Gathin23/cleanyourtv/pull/1175)） |
| 把描述某个固件的发现写成 `docs/devices/` 下的一篇笔记（[#1106](https://github.com/Gathin23/cleanyourtv/issues/1106)、[#1185](https://github.com/Gathin23/cleanyourtv/issues/1185)） | 在笔记里写卸载步骤，哪怕只是作为备选方案（[#1135](https://github.com/Gathin23/cleanyourtv/pull/1135)、[#1355](https://github.com/Gathin23/cleanyourtv/issues/1355)） |

## 启动器开关（`launcher/`）

| 该做 | 不该做 |
|---|---|
| 新开关默认保持关闭，关闭时今天的行为逐字节不变（[#464](https://github.com/Gathin23/cleanyourtv/pull/464)、[#327](https://github.com/Gathin23/cleanyourtv/pull/327)、[#146](https://github.com/Gathin23/cleanyourtv/pull/146)） | 更改所有电视的默认值、dock、列数或点击行为（[#1104](https://github.com/Gathin23/cleanyourtv/pull/1104)、[#261](https://github.com/Gathin23/cleanyourtv/pull/261)、[#221](https://github.com/Gathin23/cleanyourtv/pull/221)） |
| 把它做成主题可以设置的 `config.xml` 键（[#167](https://github.com/Gathin23/cleanyourtv/pull/167)、[#401](https://github.com/Gathin23/cleanyourtv/pull/401)） | 把电视上的开关存在 SharedPreferences 里，覆盖已推送的主题（[#167](https://github.com/Gathin23/cleanyourtv/pull/167)、[#189](https://github.com/Gathin23/cleanyourtv/pull/189)） |
| 在所有语言区域都添加字符串，或者只做成配置项（[#836](https://github.com/Gathin23/cleanyourtv/pull/836)、[#1218](https://github.com/Gathin23/cleanyourtv/pull/1218)） | 在 Launcher 设置里留下仅英文的行 |
| 在 `docs/switches.md` 中为它加上真实 TV 的截图行（[#1132](https://github.com/Gathin23/cleanyourtv/pull/1132)、[#1246](https://github.com/Gathin23/cleanyourtv/pull/1246)） | 把新键加到 `SCREENSHOT_WANTED` 上：那个列表是给规则出现之前的键用的（[#1117](https://github.com/Gathin23/cleanyourtv/pull/1117)） |
| 算清楚字节数：APK 有大小限制，短字符串有帮助（[#908](https://github.com/Gathin23/cleanyourtv/pull/908)、[#173](https://github.com/Gathin23/cleanyourtv/pull/173)） | 添加依赖库或降低 minSdk；启动器保持在 Android 8.0（[#608](https://github.com/Gathin23/cleanyourtv/pull/608)、[#857](https://github.com/Gathin23/cleanyourtv/pull/857)） |
| 在真实 TV 上运行，特别是任何涉及 Home 或安装路径的改动（[#891](https://github.com/Gathin23/cleanyourtv/pull/891)、[#566](https://github.com/Gathin23/cleanyourtv/pull/566)、[#1024](https://github.com/Gathin23/cleanyourtv/pull/1024)） | 给启动器添加 INTERNET、蓝牙、存储、通知监听或安全设置（secure-settings）权限，哪怕藏在开关后面也不行（[#149](https://github.com/Gathin23/cleanyourtv/pull/149)、[#311](https://github.com/Gathin23/cleanyourtv/pull/311)、[#173](https://github.com/Gathin23/cleanyourtv/pull/173)、[#670](https://github.com/Gathin23/cleanyourtv/pull/670)） |
| 把重活（哈希、解码）放到主线程之外，并限制位图不超过 1920 px（[#378](https://github.com/Gathin23/cleanyourtv/pull/378)、[#174](https://github.com/Gathin23/cleanyourtv/pull/174)） | 在所有应用中吞掉音量、静音或媒体键，或 Record 键（[#257](https://github.com/Gathin23/cleanyourtv/pull/257)、[#244](https://github.com/Gathin23/cleanyourtv/pull/244)） |
| 使用公开 API，并让控件名如其功能（[#1337](https://github.com/Gathin23/cleanyourtv/pull/1337)） | 读取隐藏字段，或者用永远通过的测试检查某个组件（[#407](https://github.com/Gathin23/cleanyourtv/pull/407)、[#891](https://github.com/Gathin23/cleanyourtv/pull/891)） |

## 主题（`themes/`）

| 该做 | 不该做 |
|---|---|
| 添加一张在真实 TV 上使用该主题时 Home 的 `screenshot.jpg`，1280×720，小于 300 KB，焦点位于 dock（[#484](https://github.com/Gathin23/cleanyourtv/pull/484)） | 使用效果图、模拟器或广告截帧（[#450](https://github.com/Gathin23/cleanyourtv/pull/450)） |
| 使用自己的图片，或有明确免费许可（CC0、CC BY）并在 `CREDITS.md` 中署名的图片（[#1114](https://github.com/Gathin23/cleanyourtv/pull/1114)、[#1260](https://github.com/Gathin23/cleanyourtv/issues/1260)） | 使用没有许可的壁纸网站、品牌标志或厂商美术素材。仅注明出处不等于获得许可（[#511](https://github.com/Gathin23/cleanyourtv/pull/511)、[#1114](https://github.com/Gathin23/cleanyourtv/pull/1114)） |
| 保持 dock 通用：放大型流媒体应用（[themes/README](../themes/README.md#adding-a-theme)） | 在 dock 或截图中展示与盗版沾边的应用（[#1113](https://github.com/Gathin23/cleanyourtv/pull/1113)、[#1114](https://github.com/Gathin23/cleanyourtv/pull/1114)） |
| 只使用 main 上存在的键，需要某个键的主题要等该键自己的 PR 先合入（[#1257](https://github.com/Gathin23/cleanyourtv/pull/1257)、[#1114](https://github.com/Gathin23/cleanyourtv/pull/1114)） | 依赖启动器没有的键：它会被静默忽略 |
| 为自建启动器制作主题时明确标注为不透明（opaque）（[#1385](https://github.com/Gathin23/cleanyourtv/issues/1385)） | 为所有人重新设计每个界面；那属于 fork（[#937](https://github.com/Gathin23/cleanyourtv/pull/937)） |

## 附加组件（`addons/`）

| 该做 | 不该做 |
|---|---|
| 让它成为独立的 Gradle 项目，附上模块卡片、在 README 中写明权限，并且不改动 `launcher/` 下的任何内容（[addons/README](../addons/README.md)、[#1329](https://github.com/Gathin23/cleanyourtv/issues/1329)） | 提交 APK 或构建产物 |
| 添加来自真实 TV 的 `screenshot.jpg`，16:9，小于 300 KB，并在附加组件表格中添加它的单元格（[#1358](https://github.com/Gathin23/cleanyourtv/pull/1358)） | 不写你在哪台 TV 上测试的（[#823](https://github.com/Gathin23/cleanyourtv/pull/823)） |
| 如果使用网络，在 README 中明确说明发送什么、发到哪里，并保持后端可自托管（[#1329](https://github.com/Gathin23/cleanyourtv/issues/1329)、[#1221](https://github.com/Gathin23/cleanyourtv/pull/1221)） | 登录账号或在 TV 上保存会话密钥（[#1221](https://github.com/Gathin23/cleanyourtv/pull/1221)） |
| 使用官方的、有文档的 API | 依赖非官方、随时可能失效的目录 API（[#1269](https://github.com/Gathin23/cleanyourtv/pull/1269)） |
| 保持权限最小化：尽量使用不读取窗口内容的无障碍服务（[#1072](https://github.com/Gathin23/cleanyourtv/pull/1072)） | 让手机完全控制电视（无提示截屏、向任意窗口输入文字、ADB 开关）（[#1349](https://github.com/Gathin23/cleanyourtv/pull/1349)） |
| 把内存交给 Android 管理 | 发布内存清理器或应用杀手：清单会禁用它们，因为它们会让电视变慢（[#1356](https://github.com/Gathin23/cleanyourtv/pull/1356)） |
| 只申请功能需要的权限 | 只为显示 Wi-Fi 名称就申请精确位置权限（[#1356](https://github.com/Gathin23/cleanyourtv/pull/1356)） |
| 只限你自己的摄像头和串流 | 跨应用播放 M3U/IPTV 播放列表，即使附加组件本身中立：它读起来与盗版问题无异（[#1196](https://github.com/Gathin23/cleanyourtv/pull/1196)） |
| 使用中性的图标 | 使用其他项目或品牌的标志，那意味着需要携带品牌授权（[#1279](https://github.com/Gathin23/cleanyourtv/pull/1279)） |
| 与维护者一起扩展同一服务的已有附加组件（[#972](https://github.com/Gathin23/cleanyourtv/pull/972)、[#1279](https://github.com/Gathin23/cleanyourtv/pull/1279)） | 把共享默认值（城市、服务器）改成你自己的（[#1212](https://github.com/Gathin23/cleanyourtv/pull/1212)） |
| 如果附加组件注册为 Home 应用，说明 Home 会发生什么：关闭它冷重启、卸载它、两者都启用（[#1215](https://github.com/Gathin23/cleanyourtv/pull/1215)） | 想当然地认为 Home 交接一定会成功 |

## 工具（`tools/`）

| 该做 | 不该做 |
|---|---|
| 通过 `tools/tv.py` 操作，因为很多 Mac 上自带的 adb 会被拦截（[#437](https://github.com/Gathin23/cleanyourtv/pull/437)） | 硬编码某台 TV 的 activity、JAVA_HOME 路径或备用 IP（[#36](https://github.com/Gathin23/cleanyourtv/pull/36)、[#286](https://github.com/Gathin23/cleanyourtv/pull/286)） |
| 在任何会执行禁用的操作前，运行与 `disable.sh` 相同的安全检查（[#434](https://github.com/Gathin23/cleanyourtv/pull/434)） | 为启动器添加第二条安装或更新路径；`launcher/build-and-install.sh` 是唯一入口（[#1170](https://github.com/Gathin23/cleanyourtv/pull/1170)） |
| 工具只保留主安装路径需要的内容，可选内容不放进 `tools/requirements.txt`（[#564](https://github.com/Gathin23/cleanyourtv/issues/564)、[#1206](https://github.com/Gathin23/cleanyourtv/pull/1206)） | 编写固定文案精确措辞的测试，或永远为真的测试（[#745](https://github.com/Gathin23/cleanyourtv/pull/745)、[#858](https://github.com/Gathin23/cleanyourtv/pull/858)、[#891](https://github.com/Gathin23/cleanyourtv/pull/891)） |

## Showcase 条目（`SHOWCASE.md`）

- **要**先在真实 TV 上运行，把条目控制在其版块底部的一小句话内，并说明它连接什么以及所需权限（[#338](https://github.com/Gathin23/cleanyourtv/pull/338)、[#1349](https://github.com/Gathin23/cleanyourtv/pull/1349)）。
- **要**在你的仓库里加上 LICENSE 文件：Showcase 要求开源（[#222](https://github.com/Gathin23/cleanyourtv/issues/222)）。
- **要**在功能会把数据发送给第三方（例如 IP 定位服务）时告知用户（[#365](https://github.com/Gathin23/cleanyourtv/pull/365)）。
- **不要**改写别人的条目（[#856](https://github.com/Gathin23/cleanyourtv/pull/856)）。
- **不要**指望任何基于 root 或绕过应用商店保护的东西能获得条目（[#347](https://github.com/Gathin23/cleanyourtv/pull/347)）。

## 让 PR 保持可合并

- **被要求时就 rebase。** main 变化很快。有冲突且约三天无人回复的 PR 会被关闭，你之后可以重新打开它们（[#311](https://github.com/Gathin23/cleanyourtv/pull/311)、[#244](https://github.com/Gathin23/cleanyourtv/pull/244)）。
- **写描述。** 说明改了什么、为什么改、在哪台 TV 上测试。空 PR 或测试 PR 会被关闭（[#803](https://github.com/Gathin23/cleanyourtv/pull/803)、[#1199](https://github.com/Gathin23/cleanyourtv/pull/1199)）。
- **不要留下未链接的文件。** 不要在 `docs/` 里放没有任何链接指向的截图或报告，也不要制造 `.gitignore` 的变动（[#640](https://github.com/Gathin23/cleanyourtv/pull/640)、[#1148](https://github.com/Gathin23/cleanyourtv/pull/1148)）。
- **代码注释用英文写**（[#402](https://github.com/Gathin23/cleanyourtv/pull/402)）。
- **不要编辑自动生成的表格或计数**，README 里的那些来自各文件夹的 `tv.json`（[CONTRIBUTING](../CONTRIBUTING.md#1-add-your-tv-model)）。
