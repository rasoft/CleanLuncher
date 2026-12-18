# 工作流程：文档与故障排查记录

> 本文是 [docs/workflows/docs-notes.md](../../docs/workflows/docs-notes.md) 的中文翻译。如有出入，以英文原版为准。

**何时使用：** 新增一条故障排查条目、修正 `PROMPT.md`，或进行任何其他文档改动。

- `docs/TROUBLESHOOTING.md` 按标题分组（连接、在电视上操作，然后较大的问题各占一节）。一条条目是一个列表项，以加粗的症状开头，接着是原因和修复方法，并写明是在哪款电视型号和固件上遇到的。
- 针对你的助手卡住的问题所做的修复，通常适合在 `PROMPT.md` 中再加一句话，并保持品牌中立。品牌相关的知识放在 `examples/` 或 `docs/devices/`。安全规则本身的改动交给维护者。
- 该记到哪一处取决于机型集合，而不是笔记本身：某台设备的产品代码与这里已有的某个 `examples/` 文件夹相符，且构建版本相同（第二台设备、换牌机或同系列的另一尺寸），它就是该集合的第二台设备，其笔记应作为独立小节写入该文件夹的 `README.md`——或写在第一个 `debloat` 列表旁作为第二个列表，即 `docs/workflows/tv-list.md` 第 1 步描述的形式——而不是在 `docs/devices/` 下单独建页；不同的零售型号、地区或固件系列可以有自己的文件夹。`docs/devices/` 下的页面用于尚无实测列表的机型集合，或关于某个文件夹已在测量的那台设备的笔记。
- `docs/devices/` 中的笔记要从读者会经过的页面链接过去：当该型号有自己的列表时，从 `examples/README.md` 中其文件夹所在的行链接；没有时，从该页的 "Notes for models that have no tested list yet" 一节链接。`tests/test_device_notes_index.py` 会在某条笔记没有任何链接指向时失败，三条笔记就是这样被发现一直没人读的。那一节本身也是一种断言：登记在那里的条目表示该型号尚无列表，因此一旦列表出现，链接就要移入对应行，`index_notes_with_their_own_list` 要求如此。
- `docs/` 下的新页面（即使位于自己的新文件夹中）也要从读者会经过的页面链接过去：`CONTRIBUTING.md`、`README.md`、`AGENTS.md`，或 `docs/` 中已被链接的页面。`tests/test_docs_pages_reachable.py` 会遍历 `docs/` 下的每个页面，并在没有任何链接指向它时失败（`pages under docs/ that nothing links to: docs/<the new page>.md`）；代码块中的路径只是示例，不是链接。`docs/DOS-AND-DONTS.md` 就是这样被发现的：该页自己的规则是"`docs/` 中不得有无人链接的截图或报告"，而仓库里没有任何地方提到过它。
- 笔记中的命令和 `Device` 表格是贡献者粘贴自己机型信息的两处，两处都会被读取：`tests/test_doc_addresses.py` 要求原本写设备地址的地方写成 `<tv ip>` 或 `192.168.1.50`，`tests/test_doc_identifiers.py` 要求不出现 MAC 地址和 Android ID，每条问题报告为 `docs/devices/<name>.md:<line>: <the value>`。序列号没有测试能识别的格式，所以只能靠人工排除：`docs/devices/coop-cotv-0001.md` 曾在它的 Device 表格中印出一个序列号，而周围的笔记却说已省略序列号（之后已移除）。这两道检查与列表检查读取的都是 AGENTS.md 中的同一句话。
  笔记中印出的命令还要遵守两条与地址无关的规则。把列表、主题文件夹或 `--reset` 交给 `tools/disable.sh`、`restore.sh` 或 `theme.sh` 的命令必须指明电视，否则 `tests/test_sh_commands_name_the_tv.py` 会将其判为在发送任何内容前就停止的命令，并给出 `Set TV_HOST to your TV's IP address`。
  启动 Python 工具的命令必须在它前面指明解释器，否则 `tests/test_documented_tool_commands.py` 会返回 `Permission denied`（退出码 126）：这些工具在 git 中除 `tv.py` 和 `adb-closed.py` 外都是 100644，因此各页面会在前面写出检出目录的 venv，即 `tools/venv/bin/python -I tools/<x>.py`，因为该 venv 也装有它们导入的包。
  `TV_HOST=<tv ip> tools/venv/bin/python -I tools/check.py --fix <list>` 两条都满足，也正是笔记中已经印出的形式。
- 若干测试会锁定 `docs/devices/` 笔记、`PROMPT.md` 和 `docs/TROUBLESHOOTING.md` 中的事实（即 `tests/test_*_note.py` 文件）。如果你改写了这些段落之一，请运行测试套件并保留其中的事实。
- 其中两个测试不只判断内容，还判断段落所在的位置，所以一句正确的话仍可能让套件变红。`tests/test_g09_key_repeat_note.py` 要求 `key_filter` 开关只在一个小节中被提及，即带有 G09/MOSR4 二分排查的那一节，因此再加一条提到它的列表项就会失败并给出 `key_filter is documented in 2 sections`：把该行为写在开关不是重点的地方。`tests/test_connecting_no_wireless_note.py` 把*第一条*同时提及 `adb tcpip 5555` 和 `adb devices` 的列表项读作它的有线连接方式，因此放在它上面的 Connecting 列表项会取代它，导致三个用例对照旧列表项的要求失败（#1489、`TV_PORT`、`over USB`）：把你的条目加在它下面，或者只提及这两条命令中的一条。
- 文档与 README 保持同步：新列表要带上它的 `tv.json`（电视表格由它生成），主题、附加组件或工具要在相应位置加上它的一行。

然后用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。[`README.md` 的手动步骤](../../README.zh-CN.md)会构建它，`tools/requirements.txt` 也正是把测试套件导入的 `adb_shell` 装在那里——用系统的 `python3` 时这些检查会被跳过，而运行结果仍然显示 OK。图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会安装它，没有它时这些检查会被报告为跳过，而不是失败。
