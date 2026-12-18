> 本文是 [docs/workflows/showcase.md](../../docs/workflows/showcase.md) 的中文翻译。如有出入，以英文原版为准。

# 工作流：添加 Showcase 条目

**何时使用：** 一个基于本仓库构建、但住在自己仓库里的项目。

1. 在 `SHOWCASE.md` 中合适的版块（主屏幕、fork、屏保和附加组件、工具、其他平台）添加一行，并在“Find a project by TV brand”下的对应电视品牌中添加该项目——如果它没有点名某个品牌，就像手机应用那样放在“Any Android TV (emulator or generic)”下。每个品牌在该索引中保持一行：把链接加到该品牌已有的那一行，永远不要为同一品牌再加第二个项目符号。`tests/test_showcase_brand_index.py` 会在品牌出现两次时失败——“a brand is listed twice in 'Find a project by TV brand', so a project on one of the lines is hard to find”——并打印只出现在其中一行上的链接，那是滚动看第一行的人看不到的 fork。它还会反向读取该索引：地址没有被任何表格行携带的链接会被报告，所以在表格中重命名或重新固定的项目会从那一行中移除，而不是留下它以前指向的提交。这一行本身是表格行，位于它所属版块的表格内，而不是该版块末尾或品牌索引之下的一行文字：GitHub 会把表格外的“|”行渲染成纯文本，项目在那里无法阅读，`tests/test_showcase_tables.py` 会按行号报告它（“these lines start with '|' but are not in a table, so GitHub renders them as text”）。同一检查还要求每一行都具备表头指明的四个单元格——第一个是项目链接，然后是它是什么、电视或平台，最后是作者链接——所以少一格的粘贴行也会让测试失败。fork 要放在 Forks 四个 `###` 分组中最合适的一个下（界面与重制、新增功能、专为一台电视或品牌打造、移植到旧版 Android），位于该组表格的末尾。
2. 在每个写明计数的地方把数字加一：`SHOWCASE.md` 开头有一行 `N projects so far.`，而“Built something on top?”行在首页及其九个翻译版本中携带同一个数字——`README.md`（“... projects already live”）和 `README.pt-BR.md`（“que já reúne ... projetos”）用词语拼写，而 `README.de.md`、`README.nl.md`、`README.uk.md`、`README.uz.md`、`README.fr.md`、`README.es.md`、`README.el.md` 和 `README.hu.md` 用数字写出，因为德语或匈牙利语的复合词、乌兹别克语的分类数词无法从中读出数字。`tests/test_showcase_project_count.py` 会统计行数，并用每页所需的解析器或数字读取器读取其 `COUNT_PAGES` 表中的每一页，拒绝让任何页面掉队的改动：这里列出的页面是目前携带该数字的页面，该表就是一次加一必须覆盖的清单——开始写明计数的翻译也要加入该表，并同时加入这一步。
3. 每个单元格保持一行：它是什么、它基于什么构建和测试、以及作者。借用了名字的项目——另一家公司的产品或电视品牌，或者本仓库自己的名字——要在“它是什么”单元格中说明它是非官方的，例如：“Unofficial, fan-made tvOS-style fork (not affiliated with Apple)”。读者必须能分辨外观相似的应用和公司自己的应用，漏写这一点的行会在拉取请求中被要求补上（#4258、#4314）。如果项目申请了比本仓库启动器更多的权限，也要在那个单元格中用几个词说明：`no INTERNET permission`、`INTERNET` for the cover art、`RECEIVE_BOOT_COMPLETED to start at boot`。这正是 SHOWCASE.md 中“Before you install anything from this page”块告诉读者要注意的内容；仓库内的附加组件则在它的 Permissions 列中说明。
4. 项目是开源的，提供人们可以阅读和构建的链接，说明在什么电视上测试过，除了其 README 所述之外不收集任何东西，并且是你自己的项目或有作者许可列出的项目。只在模拟器上运行过的项目要在“基于什么构建”单元格中说明这一点，而不是写一台它没运行过的电视——`Android TV 11 emulator (API 30, 1080p); not yet run on a TV`，即这里已有行使用的格式——在模拟器上拍摄的截图也要说明这一点。
5. 在 PR 描述中放一张截图；条目会链接到它，而且该链接必须能打开：`.github/maintainer/MAINTAINER.md` 中的 SHOWCASE 规则要求条目链接到能打开的截图（#2211）。有两种情况会返回 404——图片提交到了项目自己的 gitignore 排除的文件夹中，所以它从未随仓库推送，以及链接指向的分支后来被重命名或强制推送。把截图提交到项目跟踪的某处，并让链接指向那个提交而不是分支，这样项目迁移后该条目仍然有效。

然后使用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。
[`README.md` 的手动操作块](../../README.zh-CN.md) 会构建它，`tools/requirements.txt` 也正是在那里放入测试套件导入的 `adb_shell`——在系统 `python3` 下这些检查会被跳过，运行仍显示 OK。图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会添加它，没有它时这些检查会被报告为跳过，而不是失败。
