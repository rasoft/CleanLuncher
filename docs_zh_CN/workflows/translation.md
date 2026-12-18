# 工作流程：新增或修正桌面翻译

> 本文是 [docs/workflows/translation.md](../../docs/workflows/translation.md) 的中文翻译。如有出入，以英文原版为准。

**何时使用：** 新增一种桌面语言，或补齐现有语言中缺失的字符串。

1. 创建 `launcher/app/src/main/res/values-<qualifier>/strings.xml`，翻译
   `launcher/app/src/main/res/values/strings.xml` 中的每一条字符串，跳过标记为 `translatable="false"` 的条目。保持
   占位符（`%1$s`、`%d`）和 XML 转义不变：`tests/test_string_format_arguments.py` 会把每种语言的每条字符串
   与英文对照，格式说明符若移动了位置或改变了字母（计数本该写 `%1$d` 却写成 `%1$s`）
   在绘制该行的代码处会抛出 `IllegalFormatConversionException`，只在设置为该语言的电视上出现，
   其他任何地方都不会——该行永远不出现，而构建仍然通过。
   文件夹后缀是 Android 读取的限定符：
   `de` 表示一种语言，`zh-rCN` 表示带地区的语言，或使用目录树中同样在用的 BCP-47 形式
   `b+sr+Latn` 表示带文字系统的语言（`values-sr-Latn` 不是它会读取的文件夹）。
2. 某种语言可能还需要 `values/` 携带的其他文件之一。仅当 `values/` 中有同名文件时才添加，且只添加该文件
   定义的名称：`tests/test_translation_recipe_files.py` 同时约束这两点。
   - `bools.xml`：当该语言的工作日和月份名称无法放在一行内时，把 `date_single_line` 设为 false
     （`values-de`、`values-el`、`values-es`、`values-b+es+419`、`values-ast`、`values-pt`、`values-ru`、
     `values-sl`、`values-uk` 和 `values-hu` 已设置），从右到左的语言把 `rtl_app_grid`/`rtl_menu_bar` 设为 true
     （`values-iw`）。
   - `fonts.xml`：当捆绑的 Outfit 没有该语言字母的字形时，把 `font_body`、`font_regular` 及其他 `font_*`
     指向系统字体族（`values-vi`，#833）。
   - `lunar.xml`：农历日期格式、闰月措辞以及天干地支名称，供自己命名这些的语言使用
     （`values-zh-rCN`、`values-zh-rTW`、`values-vi`、`values-ko`）。保持
     `lunar_stems` 为十项、`lunar_branches` 为十二项：`Lunar.java` 按位置索引二者，
     因此较短的列表会让运行该语言的电视上的桌面崩溃，其他任何地方都不会。
3. 将语言环境添加到 `launcher/app/src/main/res/xml/locales_config.xml`，使用标签形式：未在那里注册的语言
   文件夹在 Android 13+ 上无法仅为桌面单独选择。
4. 将该语言添加到 `docs/launcher.md` 的 Languages 列表中（使用该列表所用的名称），并把相同的
   名称添加到 `tests/test_locales_registered.py` 的 `NAMES` 表中。该表是 Android 读取的限定符（`sr-Latn`）
   到页面使用的英文名称（"Serbian (Latin)"）的唯一映射，因此两者都到位之前
   `test_the_name_table_covers_every_folder` 会一直失败："a language has no English name
   in this test's table"。第 3 步的 `locales_config.xml` 条目不能满足它。
5. 要修复现有语言中缺失的字符串，尽可能把它添加到每个 `values-*` 文件夹，顺序与
   默认的 `strings.xml` 一致。缺失的字符串会回退到英文（`launcher/app/lint.xml`），但新增开关
   必须在每种语言中都有其字符串。反向同样成立：在
   `launcher/app/src/main/res/values/strings.xml` 中重命名或删除的字符串，也必须在每种语言中同步重命名或删除，
   因为默认文件已不再拥有的名称不会被任何地方读取——
   `tests/test_string_format_arguments.py` 会按文件夹报告一次该名称，因此重命名一个键会让每个仍带有旧名称的语言
   文件夹变红——每个文件夹一次失败，而不是总共一次。
6. 欢迎将硬编码文本移入资源；不要把它与无关的构建改动捆绑在一起。
7. 推送前检查大小闸门。一种语言的字符串会随发布版 APK 发布，而该 APK 必须
   保持在 655,360 B（640 KB）以下：`launcher/app/build/outputs/apk/release/app-release.apk`，在 Linux 上用
   `stat -c %s` 测量，在 macOS 上用 `stat -f %z`，并在每次 pull request 上由 "Launcher build and unit tests"
   任务检查。`README.md` 中桌面标称约 609 KB，所以一种完整语言就可能决定
   构建是通过还是失败。放不下的语言由维护者决定，不能通过删减字符串来强行加入
   （[#1271](https://github.com/Gathin23/cleanyourtv/issues/1271)）。
8. 构建桌面，设置电视的语言（Android 13+：`tools/tv.py 'cmd locale set-app-locales com.gathin.tvhome --locales <tag>'`），
   并附上一张截图。从右到左的语言会像希伯来语那样镜像布局；`tests/test_hebrew_resources.py`
   检查 `layout-iw` 保留每个视图。
9. 语言数量随文件夹变化。六个首页在卡片的 alt 文本和
   `| **N languages** |` 行中声明它——`README.md`、`README.nl.md`、`README.de.md`、`README.uk.md`、
   `README.tr.md` 和 `README.hu.md`——而 `tools/readme_stats.py` 的 `STATS` 为
   图片携带该数量，因此添加语言而不更新它们，会让那些页面和卡片仍声称旧数字。
   另有六个只在那一行中用数字声明：`README.he.md`、`README.pt-BR.md`、`README.uz.md`、
   `README.fr.md`、`README.es.md` 和 `README.el.md`。这六个都不携带
   生成的品牌区块或卡片，所以 `tools/gen_tables.py` 根本不会写它们，也没有其他东西
   读取它们：添加语言却不改动这些行，会让希伯来语和葡萄牙语首页
   提供的语言比桌面实际发布的少一种，而套件仍然通过；乌兹别克语页面——其行
   写的是 `til`，而不是检查已经认识的土耳其语 `dil`——也不在检查范围内。
   `tests/test_readme_language_count.py` 读取全部十二个页面的该行。
   `tests/test_gen_tables_translated_counts.py` 在此期间会对翻译页面报错（'355 tv-modellen ·
   97 merken · 30 talen · ' != '… 29 talen · '）。添加文件夹后运行 `python3 tools/gen_tables.py`：它会
   更新它写入的页面中的数字以及 `STATS`，并提示需要用字体重绘 `docs/stats.png` 和 `docs/card.jpg`
   （`--font Fredoka.ttf`），而它的 `--check`——也就是 CI 的 "README tables" 任务运行的——在二者一致之前
   以状态码 1 退出。

然后用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。
[`README.md` 的手动步骤](../../README.zh-CN.md)会构建它，`tools/requirements.txt` 也正是把测试套件导入的
`adb_shell` 装在那里——用系统的 `python3` 时这些检查会被跳过，而运行结果仍然显示 OK。
图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会安装它，没有它时
这些检查会被报告为跳过，而不是失败。
