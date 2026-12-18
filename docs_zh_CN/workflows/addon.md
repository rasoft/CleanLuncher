> 本文是 [docs/workflows/addon.md](../../docs/workflows/addon.md) 的中文翻译。如有出入，以英文原版为准。

# 工作流：添加附加组件

**何时使用：** 一个可以独立成小型应用的组件或磁贴，通过模块卡片展示。

如果要修改已有的附加组件，而改动是大规模重做、新增权限或更改安装脚本，则需要该组件作者的同意：在拉取请求的评论中说明你想改什么并请求他们同意，因为此类 PR 的评审正是这样要求的。小修复或 issue 中提出的改动不需要同意。

1. 创建 `addons/<name>/` 作为独立的 Gradle 项目（`settings.gradle`，或者像 `addons/tv-hub` 那样使用 `settings.gradle.kts`——`tests/test_addons.py` 两者都接受——以及自己的 `gradlew`、`gradlew.bat` 包装器和一个 `app` 模块），并使用自己的包名。从已有附加组件复制这两个包装器：附加组件构建在 macOS 和 Linux 上使用 `./gradlew`，在命令提示符中使用 `gradlew.bat`，`tests/test_addons.py` 会拒绝缺少其中任何一个的文件夹。脚本并不是包装器的全部：`gradlew` 会运行 `gradle-wrapper.jar` 并从旁边的 gradle 文件夹读取 `gradle-wrapper.properties`，所以只有这两个文件会因缺少类而停下来——把这两个也复制过去，或者改用多个附加组件提供的四行版 `gradlew` 和 `gradlew.bat`，它们通过 `-p` 把构建交给 `launcher/gradlew`，不需要 jar。根 `build.gradle` 也要复制：`app` 模块的 `plugins { id 'com.android.application' }` 不带版本号，而插件版本正是在那个文件里以 `apply false` 声明的。
2. 把邻近组件的 `.gitignore` 也复制进该文件夹，这样构建后不会留下需要提交的东西：它会把 Gradle 输出以及 Android Studio 写入你本地 SDK 路径的 local.properties 文件排除在 git 之外。`tests/test_addon_local_properties_ignored.py` 会逐个向 git 查询这些文件。
3. 它只通过模块卡片契约（`docs/modules.md`、`docs/specs/card.md`）与启动器交互。`launcher/` 下不做任何改动，`launcher/` 也永远不提及 `addons/`。如果这个想法需要改动启动器，那它就不是附加组件：请开一个 issue。
4. 它的 `README.md` 有 Permissions 一节，列出每项权限及其原因，使用其 `AndroidManifest.xml` 中的名称（`RECEIVE_BOOT_COMPLETED`、`SYSTEM_ALERT_WINDOW`），并说明任何网络访问或后台服务。未经用户主动选择不得有遥测，不得有广告，素材须自有。
5. 添加 `addons/<name>/screenshot.jpg`：附加组件在真实 TV 上的截图，可以是网格中的卡片或它自己的界面，JPEG，16:9（1280x720 足够），小于 300 KB，Wi-Fi 名称和任何个人信息都要模糊处理。缺少它 `tests/test_addons.py` 会失败。
6. 在 `addons/README.md` 的表格中添加一行，链接到 `<name>/`，写明测试用的 TV、在 Permissions 列中按表格已有的说法（"start at boot"、"overlay"）填写其清单请求的权限，并在该行的 Screenshot 列放上截图。`tests/test_addons.py` 会检查这一行和该文件夹，`tests/test_addon_permissions_index.py` 会把附加组件自己的页面和这一列与清单核对。
7. 仓库中不放 APK。`tests/test_addons.py` 检查以上所有内容；`.github/workflows/addons.yml` 使用 `./gradlew --no-daemon assembleRelease` 构建有改动的附加组件。

然后使用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。
[`README.md` 的手动操作块](../../README.zh-CN.md) 会构建它，`tools/requirements.txt` 也正是在那里放入测试套件导入的 `adb_shell`——在系统 `python3` 下这些检查会被跳过，运行仍显示 OK。图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会添加它，没有它时这些检查会被报告为跳过，而不是失败。
