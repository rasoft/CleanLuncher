# 工作流程：新增或更新电视列表

> 本文是 [docs/workflows/tv-list.md](../../docs/workflows/tv-list.md) 的中文翻译。如有出入，以英文原版为准。

**何时使用：** 你测试了一台电视的清理列表几天并想分享它，或者你有第二台设备，或想对已有列表做修正。

1. 先检查 `examples/README.md`。产品代码和固件与某个已有文件夹相同，通常意味着
   第二台设备或换牌机：把笔记添加到该文件夹，而不是新建一个。当型号名称无法确定时，
   请比较包集合而不是名称：先把你的电视的包列表保存一次
   （`tools/venv/bin/python -I tools/tv.py 'pm list packages' > work/packages.txt`，`.gitignore` 会把它排除在
   克隆之外），然后运行 `tools/venv/bin/python -I tools/match.py work/packages.txt`。它会为每个
   包打印 `examples/` 中有多少个列表停用它、多少个将其注释掉，以及它们最常给出的
   备注，因此列表已经包含你大部分包集合的那个文件夹就是起点，
   而没有任何列表提及的包则是只能由你自己的运行来决定的。
2. 创建 `examples/<brand>-<model>/debloat.txt`，名称小写并用连字符。复制
   `examples/xiaomi-mi-tv-4a/debloat.txt` 的格式：
   - 第一行是注释，写明确切的型号、Android 版本和固件构建
     （`tools/tv.py --probe` 会打印它们）。
   - 然后是 Apply 和 Undo 行、原厂桌面和直播电视包（如果不同），以及保留了哪些及原因。
     当文件头说明如何打开 ADB（`Developer options`、`Network debugging`、`adb tcpip 5555`）时，
     也要说明如何再次关闭它：完成后关掉同一个开关，
     `tools/adb-closed.py <tv ip>` 会报告端口已关闭。`docs/DOS-AND-DONTS.md` 中的 "No leaving
     ADB open" 就是这条规则，在某些固件上，只要开关不关，端口在重启后仍会继续监听
     （`tcl-55q9k` 的文件头对其自己的机型就是这样说的）。
     `tests/test_list_gives_commands.py` 会拒绝一个既没有提到五个脚本中任何一个、也没有提 README 的文件头：
     如果某个文件夹的固件需要自己的一批命令，则在其 `README.md` 中给出命令，这也算满足要求。
   - 每行一个包，按说明该组的注释分组，任何不明显的包附带行尾注释。不要重复，
     注释之外只能有包名。
   - 一个文件夹可以在 `debloat.txt` 旁再附带一个列表——`debloat-keep-cast.txt` 用于保留投屏的设备，
     `debloat-65u7esg.txt` 用于另一台设备——以其对应的设备或所保留的内容命名。拥有者
     像第一个列表那样用 `tools/disable.sh` 应用它，因此每个 `debloat*.txt` 都按同样方式读取：各自的
     第一行、各自的 Apply 和 Undo，以及上面的规则（五个脚本之一，或该文件夹的
     `README.md`），`tests/test_list_gives_commands.py` 对每个列表都做此要求，而不只是对 `debloat.txt`
     要求。
3. 只列出你确实停用并且使用了几天的包。记下任何你重新启用的包。
   把未测试的条目标记为注释。
   - 应用列表后重启电视一次，并在文件头中写下哪些保持住了：仍然停用的包、
     Home 仍然正常（如果你安装了桌面，是在你安装的桌面上）以及 Wi-Fi 自行恢复。这正是
     `CONTRIBUTING.md` 要求的检查，大多数文件头都包含它
     （`examples/amazon-fire-tv-stick-4k-max-2021/debloat.txt`："Rebooted twice after applying: everything below
     stayed disabled"）；没有它的列表 PR 会在合并前被要求补上重启验证。
   - 下一位拥有者可能想保留的包，要注释掉而不是放在生效行上。用户自己的流媒体
     应用、固件更新器和手机遥控服务（`com.google.android.tv.remote.service`）是每位拥有者
     各自做出的选择，所以发现其中某个未使用的机型集合会把该行保留在列表中，并附上
     说明此事的注释（`# This set has these off; uncomment the ones you don't use`），而不是对其发送
     `pm disable-user`：生效行会让电视主人想要的应用从电视上消失，而且该行在合并时也会被注释掉。
     `PROMPT.md` 保留的电视中间件也以同样方式书写，留在列表中但绝不发送。
4. 在列表旁添加 `examples/<folder>/tv.json`，类似 `examples/xiaomi-mi-tv-4a/tv.json`：
   ```json
   {
     "tv": "Xiaomi Mi TV 4A (MiTV-MOOQ1)",
     "os": "Android TV 10",
     "brand": "Xiaomi",
     "notes": "PatchWall, Mi analytics, SmartShare, MiLink"
   }
   ```
   `tv` 和 `os` 填入该文件夹在电视表格中的行，`brand` 填入 README 的品牌网格（拼写与那里一致），
   `notes` 填入 `examples/README.md` 的 Notes 单元格：一行 Markdown，链接相对于 `examples/`，竖线写作 `\|`。
   其中的三样东西会被反向读取：用反引号标出且紧跟 `kept`、`disabled` 或 `refused` 的包名
   是对该列表行为的断言，`tests/test_example_readme_package_fates.py` 会将其与文件夹
   附带的列表对照——`kept` 和 `refused` 必须在每个列表的生效行之外，`disabled` 必须在任意列表的生效行上（
   `launcher/build-and-install.sh` 用来接管 Home 的原厂桌面是例外）——因此被注释掉的包不管注释怎么写都不是
   `disabled`，任何列表仍会发送的包都不是 `kept`，而被第二个列表停用的包可以写作 `disabled`。另一样是包
   数量（"19 packages"），同一个测试会把它与 `debloat.txt` 发送的包数比较，因此从 `debloat.txt` 中注释掉
   一行也会相应改变该行中的数字——如果某行还计入了第二个列表，需说明它指的是哪个列表。第三样
   是文件夹中每个列表的名称：在 `debloat.txt` 旁附带 `debloat-*.txt` 的文件夹（第 2 步）
   必须在 `notes` 中写明该文件，因为该行是浏览表格的读者了解该列表存在的唯一地方，
   而写明了文件夹并未附带的列表的行同样会被拒绝——
   `tests/test_second_lists_named_in_row.py` 双向检查。名称之后的其他任何
   措辞都不构成断言，这就是 `notes` 保持自由叙述的原因。`readme_os` 是唯一的可选键：
   它是 `README.nl.md` 中两列表格的 OS 单元格，
   用于某个机型在该表中的行应比 `examples/README.md` 中同一机型行更短的情况——那个表格
   可以容纳 `Google TV launcher on Android TV 11`，而短表格用 `Google TV 11`。
   `tests/test_examples.py` 会检查该文件。
5. 不要改动文件夹之外的任何东西。`examples/README.md` 和 `README.nl.md` 中的表格，
   `README.md`、`README.nl.md`、`README.de.md`、`README.uk.md`、`README.tr.md` 和 `README.hu.md` 中的品牌网格，
   以及计数（卡片 alt 文本中的 `TV models` 数字）都由 `tools/gen_tables.py` 从每个 `tv.json`
   生成，维护者在合并后运行它；CI 只在 `main` 上比较它们。
   那些计数有一份副本位于生成区块之外：在同样六个首页上展示卡片的故事句子
   （"The lists now cover 387 TV models from 103 brands"）是散文，所以重新生成会移动
   图片，却把句子留在原处——把目录树带到 387 个机型的那一轮，在卡片下方两屏的故事中
   仍写着 380。`tests/test_press_counts.py` 从句子中读取这对数字，并将其与旁边的
   alt 文本对照（`README.de.md states (TV models, brands) (380, 101) in its story sentence and its
   card states (387, 103)`），所以它们必须在同一次提交中一起更新。这句话不只出现在展示
   卡片的页面上：`README.pt-BR.md`、`README.he.md`、`README.uz.md`、`README.fr.md`、`README.es.md` 和
   `README.el.md` 也携带没有卡片的故事段落，因此 `tools/gen_tables.py` 不会在那里写入任何东西，而
   同一个检查会用与卡片页面相同的标准，把它们的数字对与 `README.md` 的 alt 文本对照——一次
   重新生成若更新了上面的页面却在此停下，就会让那些页面变红。照搬
   故事段落的翻译在落地当天就会加入它们。
   品牌网格本身在一个页面上是手工维护的：
   `README.he.md` 既不携带卡片也不携带 `tv-brands` 标记，所以 `tools/gen_tables.py` 无法写入
   它，`tests/test_readme_he_brand_block.py` 会对照 README.md 的副本读取其网格、双列表行、单列表名称
   以及 `<summary>` 数字——重新生成会连带移动希伯来语页面，而只动自己文件夹的列表 PR
   会让两个页面都保持原样并通过。
6. 文件夹中欢迎放置用于电视专属笔记的 `README.md` 和带 dock 的 `config.json`。也欢迎
   放置图片，只要某个页面展示了它：留在列表旁却没有任何页面链接的截图，读者永远
   看不到，`tests/test_example_pictures_linked.py` 会逐一列出它们
   （`examples/<folder>/home.jpg`），所以它必须由该文件夹自己的 `README.md` 中的图片或展示它的
   `docs/devices/` 笔记来显示——否则截图应放在 pull request 中，而不是仓库树中。
   后缀也必须属实：`tests/test_image_files.py` 会读取每个图片命名文件的前几个字节，
   因此保存成 base64 文本的 PNG 会被按文件名拒绝，而不是在 GitHub 上显示为损坏的图片（曾有两个
   这样进入仓库）。主题子文件夹的 `wallpapers/` 是第一个检查的例外，因为
   桌面会从该文件夹中挑选一张图片，且没有任何页面提及它。
   笔记是自由叙述；README 中有三样东西会被反向读取，其中两样会与旁边的列表对照。
   完整的主题可以放在列表旁的 theme/ 子文件夹中，而不是放在文件夹根目录的 `config.json`：
   有六个文件夹如此（`motorola-mt4310`、`nokia-streaming-box-8000`、`philips-google-tv-ta7`、
   `tivo-stream-4k`、`xiaomi-mi-box-s`、`xiaomi-mitv-afmu0`），包括一张壁纸和一个 wallpapers/ 集合，
   文件夹自己的 `README.md` 会告诉拥有者在哪里编辑，以及如何用
   `TV_HOST=<tv ip> tools/theme.sh examples/philips-google-tv-ta7/theme` 推送。两个读取已附带 `config.json` 的检查
   （`tests/test_shipped_config_keys_are_read.py` 和 `tests/test_shipped_config_values.py`）会遍历任意深度的
   `examples/`，因此该子文件夹中的键或值会按其所处位置被检查，而不是被跳过。
   `tools/theme.sh` 接收的是包含你要推送的 `config.json` 的文件夹，对于主题来说
   就是那个子文件夹。`examples/xiaomi-mitv-afmu0` 是六个中唯一还在文件夹根目录保留
   `config.json` 的，来自同一块板的第二台设备：子文件夹是其 `README.md` 让拥有者推送的主题，
   而根目录文件是另一台设备的 dock 和按键映射。
   包数量（"The 38 packages that were disabled"、"the debloat list disables 71 packages"、
   "The list disables **N packages**"、"The list contains N packages"、"`debloat.txt` is the list: N
   packages"）会与 `tools/disable.sh` 对该列表将发送的内容比较，因此之后添加或注释掉的行也会相应改变
   README 中的数字：`tests/test_example_list_count.py` 会给出
   `examples/<folder>/README.md says 12 packages in the debloat.txt row and its debloat.txt carries 8`。
   仅在 `debloat.txt` 是该文件夹唯一列表时才会读取只说 "The list disables 10 packages" 的句子，
   而同时附带 `debloat-keep-cast.txt` 或另一个列表的文件夹中则不会，因为那里的措辞
   可能指那个文件。第二个列表自己的文件头就这对列表所作的陈述会被读取：
   "eight more packages are off here than there" 会按该列表发送而 `debloat.txt` 不发送的包计数，
   数字或文字形式均可，由 `tests/test_list_header_counts.py` 完成。页面跨两行换行的句子仍会被当作
   一句读取，所以换行无法隐藏数字。它的撤销则是另一回事：README 展示的恢复命令要与
   列表自己的 Undo 行传入相同的原厂桌面，或者在列表不传入任何原厂桌面时也不传入，
   因为这两处是拥有者寻找回退路径的地方，而传入不同包的副本会让原厂桌面保持停用。
   `tests/test_folder_undo_agrees.py` 会逐一指出差异（Skyworth 7S60_A5 的 README 传入了 Coocaa 桌面，
   而它的列表什么都没传）。第三样是用反引号写出的仓库根路径，这是读者会复制到终端中的内容：
   写全包含后缀的文件 `launcher/build-and-install.sh`，绝不要只写裸名称，
   `tests/test_example_readme_paths.py` 会读取每个文件夹的 README 并指出仓库树中不存在的每个路径
   （用反斜杠写出的 Windows 对应脚本、`examples/<your tv>/debloat.txt` 之类的占位符
   以及 `.gitignore` 列出的文件夹都不会被当作路径读取）。
   该 `config.json` 只能使用 `themes/README.md` 的 Keys 表表明主题可以设置的键：
   表中标记为仅 `config.xml` 的行——厂商设置界面、图标磁贴——永远不会从推送的文件中读取，所以
   `theme.sh` 会不声不响地丢弃它们，桌面保留自己的值。需要这些键的机型集合应把这些行写在文件夹的
   `README.md` 中，供拥有者在构建前于 `launcher/app/src/main/res/values/config.xml` 中设置。
   `tests/test_shipped_config_keys_are_read.py` 会把每个附带的 `config.json` 与
   该表对照。不要添加安装或恢复脚本、Private DNS 或 AdGuard 配置，或 `pm uninstall` 步骤：
   文件夹只做停用，`tools/disable.sh` 和 `tools/restore.sh` 负责其余部分。
   `tests/test_list_folders_ship_lists_only.py` 会要求 `examples/` 下的每个文件夹都如此，因此文件夹中的脚本
   会让套件变红，而不是为每个列表已有的撤销方式再提供第二种方案。

有笔记但尚无数天实测列表的机型，写入 `docs/devices/<brand-model>.md`，并在
`examples/README.md` 末尾的笔记列表下加一行。`examples/` 中的文件夹必须包含包。

## 更新已有列表

保持文件头准确：添加第二台设备的型号、固件和地区，而不是替换第一台。
在注释中解释每个新增或重新启用的包。如果该文件夹的 README 说明列表包含多少个包，
该数字要在同一次编辑中随列表一起更新（第 6 步）。停用固件更新器的列表要在文件头说明
原因；最好保持其启用。`pm hide` 或 `pm block` 需要在文件头写出对应的撤销。对别人列表的
编辑属于主观判断，所以请在 PR 中说明你测试了哪台电视以及测试了多久。如果
该行应写新内容，请修改文件夹的 `tv.json`，而不是表格。

然后用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。
[`README.md` 的手动步骤](../../README.zh-CN.md)会构建它，`tools/requirements.txt` 也正是把测试套件导入的
`adb_shell` 装在那里——用系统的 `python3` 时这些检查会被跳过，而运行结果仍然显示 OK。
图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会安装它，没有它时
这些检查会被报告为跳过，而不是失败。
