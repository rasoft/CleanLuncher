> 本文是 [docs/workflows/input-sources.md](../../docs/workflows/input-sources.md) 的中文翻译。如有出入，以英文原版为准。

# 工作流：HDMI/AV 输入切换

**何时使用：** 诊断或更改启动器在某台电视上切换到 HDMI 或 AV 输入的方式：Inputs 行打开了错误的东西、缺少 `input_action` / `input_sources`、信号源按钮，或者有人报告“HDMI 不管用”。即使请求只点名了一个型号或一个端口，也要运行整个清单。运行每一项都是强制的；在同一个拉取请求中修复你发现的每个缺口则不是。

输入切换不是单一机制。电视可能使用标准的频道 URI `ACTION_VIEW`（检查哪个应用声明了它，[#805](https://github.com/Gathin23/cleanyourtv/issues/805)）、`input_action` 中的厂商 action 或 component、`input_sources` 中的厂商信号源编号，或者只有它自己的信号源面板。针对一种机制的修复对另一种机制没有任何意义。

## 清单

在拉取请求或任务报告中写出每一项的结果，或说明它为什么不适用。

1. **已有材料。** 阅读该型号的 `examples/` 文件夹和笔记、同一主板或同一品牌的相近型号，以及同一机制相关的未关闭和已关闭 issue 与拉取请求。
2. **机制。** 指出这台电视使用的是哪一种：频道 URI 的标准 `VIEW`、OEM action 或 component，还是其他方式。没有这台电视的证据，不要在机制之间挪动修复。
3. **清点。** 列出电视报告的所有 HDMI/AV 输入（`dumpsys tv_input`），包括其 input id、hardware id 和信号源值，而不只是报告里提到的那个端口。如果一台电视的 `dumpsys tv_input` 什么都不输出，那它根本没有可清点的输入：它的菜单是固件自带的面板，因此映射是 `source_panel_service`（面板的 component，一个 activity 或 service）和/或 `source_panel_action`（它响应的 action），对于某些面板还需要 `source_panel_extra` 来提供 extra——[`examples/vidda-c1s-mt9669`](../../examples/vidda-c1s-mt9669/) 就是这种电视。在那里记录你验证过的 component，而不是 input id。
4. **配置。** 检查该型号是否存在 `input_action`、`input_sources` 或适用的等价项，并且与清点结果一致。一个型号可以有精简清单，却仍缺少它的输入映射。
5. **每个值的证据。** 为每个值标注以下之一：在报告的设备上通过外部画面和声音验证；仅输入或会话检查；借用自相近型号；未测试。
6. **剩余内容。** 列出未检查的内容和超出范围的内容。部分检查、借用的映射或仅会话检查，绝不能被描述为完整的真机验证。
7. **范围。** 让改动停留在证据支持的范围内。报告其他缺口；它们不必在同一个拉取请求中修复。

省略未验证的项然后说“已修复”或“已验证”是不可接受的。未验证的项可以保留，只要它们是可见的。

键：`input_action`、`input_sources`、上面提到的 `source_panel_service` / `source_panel_action` / `source_panel_extra` 面板，以及形如 `input:<input id>` 的 `app_keys` 条目，均在 [`themes/README.md`](../../themes/README.md) 中有说明。

然后使用检出目录的 venv 运行测试：`tools/venv/bin/python -m unittest discover -s tests -v`。
[`README.md` 的手动操作块](../../README.zh-CN.md) 会构建它，`tools/requirements.txt` 也正是在那里放入测试套件导入的 `adb_shell`——在系统 `python3` 下这些检查会被跳过，运行仍显示 OK。图片、卡片和壁纸检查还需要 Pillow：`tools/requirements-perf.txt` 会添加它，没有它时这些检查会被报告为跳过，而不是失败。

`input_sources` 条目由 `tests/test_manage_set_input_sources.py` 约束：`tools/manage.py` 的 `set` 会拒绝启动器会跳过的条目（`InputSources.mapped()`：没有 `=`、`=` 在最前面、左半部分含 `/`、右半部分既不是 `-` 也不是整数，或者已映射的输入出现第二条条目），因此不会对 TV 产生任何效果的映射会在推送主题之前就被报告出来。
