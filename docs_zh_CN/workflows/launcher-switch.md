> 本文是 [docs/workflows/launcher-switch.md](../../docs/workflows/launcher-switch.md) 的中文翻译。如有出入，以英文原版为准。

# 工作流：添加默认关闭的启动器开关

**何时使用：** 现有配置键无法表达的启动器行为或外观。

核心只接受这样一种开关：在主题或 `config.xml` 打开它之前，它不改变任何东西：

1. 把键加入 `launcher/app/src/main/res/values/config.xml`，并用注释说明它做什么以及主题可以设置它，默认关闭（`false`、`0` 或当前行为）。
2. 在 `launcher/app/src/main/java/com/gathin/tvhome/Config.java` 中读取它，分别从资源和主题 JSON 读取，方式与 `show_stats` 等现有键相同。
3. 在 `themes/README.md` 的 Keys 表格中添加一行，并在 `docs/switches.md` 中添加该键的截图行（`docs/switches/<key>.jpg`，来自打开该键的真实 TV：16:9，小于 300 KB，个人信息已模糊处理）；`tests/test_switches.py` 会拒绝没有截图的 Keys 行，因此两者要放在同一个拉取请求中，站点的 Switches 标签页也会从那里读取它。
4. 如果它会在 Launcher 设置中添加一行，把它的字符串加入 `launcher/app/src/main/res/values/strings.xml` 和每一个 `values-*` 文件夹，并在 `docs/launcher.md` 所列的页面显示行清单中给出该行的名称（位于 **Launcher settings and the default home** 之下），使用 TV 上显示的标签：`tests/test_launcher_settings_rows.py` 会读取布局和字符串，因此它在该清单中找不到的行会以 `[('demoSwitch', 'Demo switch')] != []` 失败。
5. 键关闭时，不运行任何新东西：安装脚本中没有新的 receiver、service、写入操作或权限授予。机器人会在 diff 中检查这一点，而不是看描述。
6. 在 `launcher/app/src/test/java/com/gathin/tvhome/` 下为任何无需 TV 即可测试的逻辑添加 JVM 单元测试。
7. 保持小巧，并在设计前先衡量空间：上限写在 `.github/workflows/ci.yml` 中，且所剩空间很少，所以要构建启动器并用上限减去 APK 大小，而不是拿首页印出的取整数字来估算。开关必须非常小，甚至可能完全放不下——剩下的空间优先用于修复错误行为，所以放不下的偏好应放在 fork 中，并在 `SHOWCASE.md` 加一行。在拉取请求中说明它增加多少字节。大小也会印在首页上，因此改变它的开关需要更新 `tools/readme_stats.py` 中的 `STATS`——`docs/card.jpg` 正是根据这个数字绘制的，且每页的 alt 文本也描述它——以及每个展示该卡片的 `README*.md` 中的 `about N KB`：包括 alt 文本、`launcher/build-and-install.sh` 的 Tools 行和 Launcher 一节的第一句话，各页用自己的表述。
8. 在真实 TV 上分别打开和关闭开关进行验证，从每个边缘测试 D-pad，并附上截图。
9. 如果可以，在打开开关的情况下运行 [`perf-ab.md`](perf-ab.md) 中的回归检查：开始前留一份基线，再测你的构建，并在 PR 中给出数字。这是可选的，但欢迎。

任何特定于某台 TV 的内容都放在 `config.xml` 或主题中，不放在代码里。修正错误行为的 bug 修复不需要开关。开关也不能引入新权限：共享启动器只持有其功能所需的权限，在清单中申请其他权限的开关属于 fork，应在 `SHOWCASE.md` 加一行，与第 7 步对待超出大小限制的开关方式相同——默认关闭并不能让它放得下。未经先开 issue，不要在 `launcher/app/build.gradle` 中新增依赖。

然后使用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。
[`README.md` 的手动操作块](../../README.zh-CN.md) 会构建它，`tools/requirements.txt` 也正是在那里放入测试套件导入的 `adb_shell`——在系统 `python3` 下这些检查会被跳过，运行仍显示 OK。图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会添加它，没有它时这些检查会被报告为跳过，而不是失败。
