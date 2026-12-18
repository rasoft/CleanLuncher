# 工作流程：测量桌面性能改动的前后对比

> 本文是 [docs/workflows/perf-ab.md](../../docs/workflows/perf-ab.md) 的中文翻译。如有出入，以英文原版为准。

**何时使用：** `launcher/` 下的任何改动。对大多数改动来说，下面的回归检查是可选的
（在一台电视上大约需要六分钟），但欢迎进行。旨在让桌面更快或更轻的改动，或者检查未通过的改动，
则应遵循 #666 所用的完整方法，以展示改善了多少以及时间耗在了哪里。

## 回归检查，适用于任何桌面改动（可选）

1. **在改动任何东西之前，**用 `launcher/build-and-install.sh` 安装基线构建并运行：

   ```bash
   TV_HOST=<tv ip> tools/venv/bin/python -I tools/bench.py --out-dir work/bench-before
   ```

2. 进行改动，用同样的方式安装你的构建，然后运行
   `tools/venv/bin/python -I tools/bench.py --out-dir work/bench-after`。
3. 比较两个 `result.json` 文件。忽略在两个文件中都为 `null` 的字段：

   | 字段 | 当改动后的值满足以下条件时判定失败 |
   |---|---|
   | `response_ms.p50` | 比改动前高出超过 10% 且超过 5 ms |
   | `return_to_home_ms.p50` | 比改动前高出超过 10% 且超过 10 ms |
   | `cold_start_ms.p50` | 比改动前高出超过 10% 且超过 30 ms |
   | `jank_pct` | 比改动前高出超过 1 个百分点 |
   | `pss_mb` | 比改动前高出超过 2 MB |
   | `idle_launcher_cpu_pct` | 比改动前高出超过 0.5 个百分点 |

   同一文件中还有两个数字在这里没有设限。`movement_ms` 是按键触发的那批帧的结束时间，
   因此让焦点更晚稳定下来的改动——更长的焦点高亮滑动、新增的弹跳、更慢的滚动——会移动它，
   而 `response_ms` 保持不变：当你的改动涉及动态效果时，用与比较 `response_ms` 相同的方式比较它。
   `idle_cpu_pct` 是整台电视的待机 CPU 占用，而不是桌面的（后者是上面的
   `idle_launcher_cpu_pct`），所以其他应用也会影响它；把它当作背景参考。

4. **如果某个字段失败，**用该方法对相应场景（`home`、`cold` 或 `nav`）找出开销所在。
   修复后回到第 2 步。通常有效的修复：
   - 把工作放到第一帧之后；
   - 没有变化时跳过工作；
   - 按显示尺寸解码图片；
   - 保留结果而不是重新计算。
5. 把改动前后的六个字段写进 PR，如果改动涉及动态效果，再加上 `movement_ms`。如果某项功能
   必须付出代价，给出数字和原因。功能可用之后，再花一轮处理它的开销。

关于这些数字的一些说明：
- **噪声：** 在 TCL C755 上对同一构建运行两次，按键响应相差 0 ms，冷启动最多相差 45 ms，
  PSS 最多相差 1 MB，而各阈值高于这些差异。如果某个字段接近其阈值，请重新运行两个构建。
- **运行时间：** 完整运行大约需要 6 分钟，期间电视必须保持唤醒：进入待机的电视会断开 ADB，
  运行会就此停止且不会写出 `result.json`。
- **不记录注入按键的电视：** `return_to_home_ms` 为 `null`，且 `response_ms` 包含 ADB
  往返时间。它仍然可以比较同一台电视上的两个构建。在信任它之前，先对照 `keys.lost` 查看 `keys.measured`：
  如果几乎测不到按键（在 Sony BRAVIA UR3 上是 108 次中的 34 次，其 `input` 约需 480 ms），
  请用 `--frame-time` 重新运行两个构建。这样每个响应帧都按自己的 vsync 计时，返回 Home 则按 `am start -W` 的
  `TotalTime` 计时，`result.json` 中会写明 `"timing": "frame"`。这些数字不包含按键到达应用
  本身的时间，所以按帧计时的运行只能与另一个构建的按帧计时运行比较，
  绝不能与默认运行比较。

## 完整方法

工具：[`tools/trace.py` 和 `tools/trace_report.py`](../../tools/trace.md)、
[`tools/flamechart.py`](../../tools/flamechart.md) 和 [`tools/screendiff.py`](../../tools/screendiff.md)。
安装一次：

```bash
tools/venv/bin/pip install -r tools/requirements-perf.txt
```

把这份清单复制到你的笔记中并逐项勾选：

```
- [ ] 1. Write down the scenario and the slices you expect to shrink
- [ ] 2. Trace the base build, 5 runs
- [ ] 3. Trace your build, 5 runs
- [ ] 4. Report; if the change isn't there, go back to your code
- [ ] 5. Draw the flame charts
- [ ] 6. Screenshots identical, or the visual change described
- [ ] 7. Check the behaviour your change could break
- [ ] 8. Write it up
```

## 1. 测量前先决定

写下两件事：
- **场景：** `home`（返回 Home）、`cold`（启动）或 `nav`（方向键、绘制）。
- **切片名称：** 你的改动应该移除或缩短的切片，例如 `activityResume`、`RV OnBindView`。

它们会成为 `trace.py` 的场景和 `flamechart.py` 的 `--highlight`。在看到结果之后才选择它们
证明不了任何东西。

## 2–3. 追踪两个构建

用相同的配置、主题和壁纸，分别通过 `launcher/build-and-install.sh` 安装每个构建。
每次安装后让 Home 停留一分钟，然后记录：

```bash
tools/venv/bin/python -I tools/trace.py home --runs 5 --out traces/before   # base build installed
tools/venv/bin/python -I tools/trace.py home --runs 5 --out traces/after    # your build installed
```

## 4. 报告

```bash
tools/venv/bin/python tools/trace_report.py traces/before --vs traces/after --markdown
```

- **没有变化，或移动的步骤不对：** 在绘制任何东西之前先修代码。
- **带星号的运行**（超过中位数两倍的一次）会保留在表格中，并标记为离群值。

## 5. 绘制

```bash
tools/venv/bin/python tools/flamechart.py traces/before traces/after \
    --highlight '<the slices from step 1>' \
    --subtitle '<TV>, <Android version> · magenta: <what they are>' --out work/chart.png
```

对于涉及 Home 的改动，加上启动之后的帧：

```bash
tools/venv/bin/python tools/flamechart.py traces/before traces/after \
    --window start:1500 --threads RenderThread --highlight '^DrawFrame' --out work/frames.png
```

两张图片都会写入 `work/`，第 1 步的 bench 结果本来就在该文件夹中，git 也会把它排除在树之外：
如果你跳过了那项检查，请先执行 `mkdir -p work`。

## 6. 截图

在两个构建上截取相同的截图，然后比较：

```bash
tools/venv/bin/python -I tools/tv.py --screenshot shots/before.png HOME DPAD_RIGHT   # each build
tools/venv/bin/python tools/screendiff.py shots/before.png shots/after.png \
    --mask <clock box> --blur <network name box> --out shots/before-after.png
```

`identical` 支持"没有可见变化"的说法。如果它输出 `different`，请在发布前查明原因。

## 7. 行为

在电视上检查你的改动可能破坏的行为，并记录你看到的情况。例如对于返回 Home：
- 在另一个应用位于前台时被停用的应用，返回后已经不在了；
- 焦点回到你离开时的那个磁贴；
- 在 Home 上按 Home 会回到第一个磁贴。

## 8. Pull request

- **测试机型：** 电视、Android 版本和固件。
- **表格：** `trace_report.py --markdown` 的改动前、改动后和变化量，并注明离群值。
- **图表：** 每张都写明其 `--highlight`。
- **截图：** 来自 `screendiff.py` 的成对截图及其结果。
- **行为检查：** 你检查了什么以及看到了什么。
- **不要包含** `traces/` 和原始截图：它们体积大，并且包含你电视的详细信息。图表
  也出于同样的原因绘制到 `work/`：它们应放在 PR 描述中，而不是仓库树中。
