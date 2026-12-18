# 工作流程：新增一条媒体报道

> 本文是 [docs/workflows/press.md](../../docs/workflows/press.md) 的中文翻译。如有出入，以英文原版为准。

**何时使用：** 一篇关于本项目的文章，或一个 YouTube 视频。

1. 在 `docs/PRESS.md` 对应国家的分区中添加一行 `| Outlet | [Headline](<url>) | Date |`，标题使用其
   原本语言。链接必须能打开并显示该文章：不接受联合转载副本、不接受自动生成的
   列表，也不接受无法核实的内容。每篇文章一行：媒体常会为自己已经收录的文章发布自己的短链接
   （WordPress 站点上的 `?p=<id>`、`?cod=<id>`、`/article<id>.html`），为此地址再加
   一行会把同一篇文章算两次——短链接会重定向到永久链接，所以请把
   永久链接放进已有的那一行。判断链接最终落在哪里只需一条命令：
   `curl -sIL -o /dev/null -w '%{url_effective}\n' <url>` 会输出它最终指向的地址，因此某一行的输出
   若不是该行中的 URL，那就是页面已有文章的另一个地址。同一家媒体给同一篇文章
   改标题是另一种情形，重定向无法暴露它：要靠媒体名称和标题才能看出
   两行是同一篇文章。
2. 更新 `tests/test_press_counts.py` 检查的每一处计数：`docs/PRESS.md` 的引言行、它的
   索引行，每个展示 `docs/card.jpg` 的 `README*.md` 中卡片的 alt 文本——今天是 `README.md`
   （"and N more: N articles from N countries"）、荷兰语 `README.nl.md`（"nog N media: N artikelen uit N landen"）和
   德语 `README.de.md`（"und N weitere: N Artikel aus N Ländern"）、乌克兰语
   `README.uk.md`（"та ще N видань: N статей із N країн"）、土耳其语 `README.tr.md`
   （"ve N yayın daha: N ülkeden N makale"，国家数在文章总数之前）和匈牙利语
   `README.hu.md`（"és további N helyen: N cikk N országból"）——以及
   `tools/readme_featured.py` 中的 `MORE`。每个页面展示同一张图片，所以照搬它的翻译会用自己的话
   陈述相同的数字：这里列出的页面是目前携带它的页面，而不是规则。
   每个页面故事部分的结尾还会用散文把三个数字再重复一遍（"The coverage:
   `<articles>` articles from `<countries>` countries and `<videos>` videos on YouTube and Bilibili, all in
   `docs/PRESS.md`"），同一个测试也会读取那句话：页面把计数陈述了两次，一次在
   卡片的 alt 文本中，一次在那句话中，所以读者若在图片中看到一个数字、在故事部分看到
   另一个数字，看到的正是只更新了一半的页面。如果那句话里没有计数，测试会说该段落
   不再携带它们。那句话还会标注数字的日期，写在紧接着媒体链接后的括号中（"(numbers as of 31 October 2026)"、"(Stand: 31.
   Oktober 2026)"、"(stand 31 oktober 2026)"、"(станом на 31 жовтня 2026 року)"、"(a számok 2026. december 6-i
   állapot szerint)"、"(rakamlar 31 Ekim 2026
   itibarıyla)"、"(dados de 31 de outubro de 2026)"、"(chiffres au 9 novembre 2026)"、"(datos del 9 de
   noviembre de 2026)"，希伯来语 "(המספרים נכון ל־14 בנובמבר 2026)"，其中月份带有
   希伯来语日期在其前面加的 ב 前缀），所以日期会随轮次移动：它不得写出早于 `docs/PRESS.md` 中
   最新文章行的日期，这正是第 3 步已对 "views as of" 应用的规则，因为 30 日读到的计数不可能包含 31 日
   发布的文章。
   `tests/test_press_as_of_date.py` 会用每个页面自己的文字读取那个括号，读取
   故事段落携带该链接的每个页面，所以照搬那句话的翻译在落地当天就会被读取；
   没有写该括号的页面不受评判。那个段落也会在没有卡片的首页上被读取：
   `README.pt-BR.md`、希伯来语 `README.he.md`、乌兹别克语 `README.uz.md`、法语
   `README.fr.md`、西班牙语 `README.es.md` 和希腊语 `README.el.md` 不展示 `docs/card.jpg`，所以它们的
   数字单独与 `README.md` 的 alt 文本和 `docs/PRESS.md` 对照，并且它们的报道分句
   必须像其他页面那样以冒号开头（"A repercussão: 412 artigos ..."、"סיקור בתקשורת: 412 כתבות ..."、
   "Matbuotdagi aks: 412 maqola ..."、"La couverture médiatique : 534 articles ..."），因为
   读者正是凭这个冒号切出三个数字。
   乌兹别克语页面也会标注日期（"(raqamlar 2026-yil 31-oktabr holatiga)"），年在日前、月份用其自身
   语言，日期检查会像读取其他十一种形式那样读取这种形式。一个页面凭借其段落被计入
   其中，所以照搬故事段落却不配图片的翻译无需修改测试就会被读取——最后落地的法语和西班牙语页面，
   需要把它们的月份名称加入检查的表格，并把它们的名称加入旁边的固定列表。
   重绘 `docs/featured.png` 和 `docs/card.jpg` 需要 Pillow，性能需求文件会安装它：
   `tools/venv/bin/pip install -r tools/requirements-perf.txt`，然后
   `tools/venv/bin/python -I tools/readme_featured.py Fredoka.ttf docs/featured.png` 和
   `tools/venv/bin/python -I tools/readme_card.py Fredoka.ttf docs/card.jpg`。Fredoka 是来自 Google Fonts 的可变 TTF，
   其文件不在仓库中，所以第一个参数是你所下载副本的路径；路径错误时每个脚本都会
   提示。如果你无法重绘它们，请在 PR 中说明。
3. 视频放在同一页面末尾的 `## Videos` 小节中，而不是某个国家分区里：
   `| Channel | [Title](<url>) | Date | Views |`，使用表格的日期格式（`27&nbsp;Oct`），最新的在前。
   该表格上方的两个数字由 `tests/test_press_counts.py` 从各行读取并随之变化：
   引言行末尾的 `[N videos]` 计数（其链接指向该小节本身），以及
   `views as of <date>` 中的日期——不得早于最新一行的日期，所以最后读取之后发布的视频会让该行
   过时（"the views are 'as of 27 Oct' and the newest video is dated 28 Oct"）。添加一行却不更新计数
   会失败并提示 "the intro says 229 videos and the Videos section holds 230 rows"。

然后用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。
[`README.md` 的手动步骤](../../README.zh-CN.md)会构建它，`tools/requirements.txt` 也正是把测试套件导入的
`adb_shell` 装在那里——用系统的 `python3` 时这些检查会被跳过，而运行结果仍然显示 OK。
图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会安装它，没有它时
这些检查会被报告为跳过，而不是失败。
