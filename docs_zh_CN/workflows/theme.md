> 本文是 [docs/workflows/theme.md](../../docs/workflows/theme.md) 的中文翻译。如有出入，以英文原版为准。

# 工作流：添加主题

**何时使用：** 想要的新外观已经可以由 `themes/README.md` 中的键实现。

1. 仅使用 `themes/README.md` 表格中的键创建 `themes/<name>/config.json`；`themes/default/config.json` 是起点。保持在 64 KB 以内：启动器根本不会读取更大的文件，因此推送时会直接拒绝，而不是发送一个 TV 会丢弃的主题。
2. 如果用到壁纸，添加 `wallpaper.jpg` 或 `wallpapers/` 文件夹：深色、1920x1080、每张约 300 KB 以内，并且是你有权使用的美术素材。`tests/test_theme_wallpapers.py` 会按照这些数值约束每张图片（较小的 16:9 图片也可以，启动器会缩放它），并指出启动器永远不会绘制的图片：`wallpapers/` 中不是 JPEG、PNG 或 WebP 的文件，或不是 `wallpaper.jpg` 的单张图片。不是你绘制的图片需要在其旁边提供 `CREDITS.md`，格式参见 `themes/sweden/CREDITS.md`：`tests/test_theme_picture_credits.py` 要求该文件夹附带的每张图片都在其中有一行记录。
3. 用 `TV_HOST=<tv ip> tools/theme.sh themes/<name>` 把它推送到真实 TV，并拍摄 Home 上焦点位于 dock 的 `screenshot.jpg`：1280x720（16:9）的 JPEG，不超过 300 KB。不是效果图，不是模拟器。缺少它 `tests/test_themes.py` 会失败。
4. 在 `themes/README.md` 的表格中添加一行来展示截图，与其他行一样。邻近条目中常写的三类信息会被 `tests/test_theme_row_claims.py` 回读校验：列数以及 dock 下方的网格行（“六列”“dock 下方没有网格行”）要与该主题的 `columns` 和 `rows_below_dock` 对应；轮换（“每 20 分钟换一张新图”）要与 `wallpaper_rotation_minutes` 对应；许可（“CC BY，而非 MIT”）要与它的 `CREDITS.md` 对应，此时该文件夹必须附带该文件。
5. 在每个写明数量的首页中，把 Themes 功能行的计数加一：目前的页面是 `README.md`（“`N ship in themes/`”）、`README.de.md`、`README.nl.md`、`README.uk.md`、`README.hu.md`、`README.tr.md`、`README.pt-BR.md`、`README.he.md`、`README.uz.md`、`README.fr.md`、`README.es.md` 和 `README.el.md`（后七个用数字），每页用自己的表述；这十二页是当前的页面，而不是规则本身。`tests/test_readme_theme_count.py` 会统计带有 `config.json` 的文件夹数，并在某页的数字与之不符时失败，指出页面和文件夹（`README.nl.md says 10 themes and themes/ holds 11: aurora, ...`）。如果某种语言表达数字的词还没有出现在测试的表中，测试就读不了那一页，因此新翻译如果写明计数，就需要把那些词加入它的表格——或者用数字写计数，这样就不需要表格行。链接无论两侧是否有代码反引号都能被读取，所以把 `themes/` 写成普通链接的页面会和其他页面一样被判断，而不会被排除在计数之外。
6. 需要新键的外观要先作为启动器开关，在单独的 PR 中实现。

然后使用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。
[`README.md` 的手动操作块](../../README.zh-CN.md) 会构建它，`tools/requirements.txt` 也正是在那里放入测试套件导入的 `adb_shell`——在系统 `python3` 下这些检查会被跳过，运行仍显示 OK。图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会添加它，没有它时这些检查会被报告为跳过，而不是失败。
