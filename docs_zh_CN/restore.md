> 本文是 [docs/restore.md](../docs/restore.md) 的中文翻译。如有出入，以英文原版为准。

# 恢复电视

[返回 README](../README.zh-CN.md#恢复原始桌面和应用)

保留你当时应用的列表。一行命令即可让电视恢复到原来的状态：

```bash
TV_HOST=192.168.1.50 tools/restore.sh examples/<your tv>/debloat.txt                                    # Android TV
TV_HOST=192.168.1.50 tools/restore.sh examples/<your tv>/debloat.txt com.google.android.apps.tv.launcherx  # Google TV
```

在 Windows 上，同样的撤销操作是：

```powershell
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost 192.168.1.50 examples\<your tv>\debloat.txt
```

在 Google TV 上，调用时还要在列表之后加上原始桌面，即 `-Stock com.google.android.apps.tv.launcherx`。`TV_HOST=... tools/restore.sh` 这种写法无法在 PowerShell 中运行：它会设置一个变量，然后调用 Windows 上并不存在的程序。

## 记录中包含什么

`tools/disable.sh` 在做出任何更改之前，会记下电视当时的状态：

- 列表中每个应用包是已启用、已停用还是未安装；
- 哪个组件拥有 Home；
- 三项动画缩放值。

这些记录保存在 `~/.cleanyourtv/` 中，每台电视和每个列表对应一个文件。

- 文件名取自连接电视时使用的地址，因此由 `TV_HOST` 决定选用哪条记录：未设置它时，运行会停在 tv.py 输出的提示行处，不向电视发送任何内容，而不会因为没有可命名的记录就退回到启用整个列表。
- 列表本身也是文件名的一部分：地址之后的八个字符是该列表路径（先解析为真实路径）的哈希，因此 `examples/x/debloat.txt`、在该目录下的 `./examples/x/debloat.txt` 以及指向该文件的软链接都会对应同一条记录。列表的副本——比如你另存的一份，或另一份仓库检出——则是另一个文件，拥有自己的名字：用它执行恢复会找不到记录，会输出 `no recovery record for this TV and list`（而副本原件的记录其实就在 `~/.cleanyourtv/` 中），并走上文提到的无记录流程，进而启用列表中的每个应用包，包括你自己原本就停用的那些。请使用当时应用的列表，并在清理该电视时所用的那份仓库检出中执行恢复。
- 同一个文件也可能算出两个哈希。硬链接，或在忽略大小写的磁盘（macOS 默认如此）上以不同大小写写出的同一列表，都是同一个文件但经由不同路径哈希：运行会找到为该文件保存的记录，并打印它使用了哪一条（`using <record>, the record taken for this list under another spelling of its path`），而不是退回到启用整个列表。
- 若两条记录都指向这台电视和这个列表，脚本不会二选一：运行会打印两个路径，并在向电视发送任何内容之前停下（先输出 `this TV and list have two recovery records:`，再输出 `Nothing was changed on the TV`）。它们要么是同一地址的新旧两个文件名，要么是在上述查找逻辑出现之前，两种列表写法各自写入了一条记录；对于清理前电视的状态，两条记录可能互相矛盾——脚本无法判断哪一条才属于这台电视。请主动把不属于这台电视清理前状态的那条移到别处，然后重新运行。
- 同一个列表第二次运行时，会保留第一次的记录，而不会用清理后的状态覆盖它。
- 如果你之后向列表中添加了应用包，该次运行会在停用它们之前先把它们补记到记录中；列表中当时未安装、现在已安装且处于启用状态的应用包会记录为已启用。
- `check.py --fix` 在停用任何内容之前也会做同样的事。

保留你当时应用的列表。恢复脚本会重放这条记录，因此你自己停用的应用包保持停用，Home 也会回到原来拥有它的组件。

## 原始桌面参数

`stock launcher` 参数只是后备手段：有记录时，会被重新设为 Home 的是当时实际拥有 Home 的桌面；只有当时没有任何组件响应 HOME，或由本项目的桌面拥有 Home 时，才会使用这个参数。

记录中还会记下已知的原始桌面是否处于启用状态（无论它是否在列表中），只有当时处于启用状态的原始桌面才会被重新启用：

- 当时已关闭的（出厂即关闭，或安装脚本在你应用此列表之前已将其停用）保持关闭；如果当时 Home 由本项目的桌面拥有，则 Home 回到它那里。
- 在此项记录加入之前生成的记录没有这一信息，因此脚本会让该桌面保持原样，并打印用于启用它的 `tools/tv.py 'pm enable <package>'`。

## 没有记录时

没有记录时（较早的运行、你删除的记录，或通过新地址连接的电视——记录是以采集时的地址归档的），脚本会说明这一点，并退回到启用整个列表、把动画缩放重置为 `1.0`，这也是它过去的做法。

同一列表在另一个地址下的记录会在该批次执行前连同文件名一起列出，因为在这种情况下，后备流程会启用你在清理前自己停用的应用包：请改用那个地址执行撤销，或把记录移动到运行所打印的名称下。如果另一个地址是你用同一列表清理的第二台电视，那么两条记录都是正确的，本身没有问题。

## 发送前查看计划

撤销过程在发送每条命令时都会以 `$ ` 前缀打印它。也可以只打印同一批次而不发送任何内容：

```bash
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/recovery.py --commands examples/<your tv>/debloat.txt
```

它会打印 `pm enable` 各行、用于恢复 Home 的 `cmd package set-home-activity` 以及三项动画缩放值。此过程不需要电视，也不需要 ADB 客户端：`TV_HOST` 中的地址只用于命名记录，因此未设置时运行会停下并给出提示，而不是去查找一个它无从得知的名称。这也是在无记录后备流程执行前预先查看它的方法：该地址下没有记录时，这个批次会启用列表中的每个应用包，该命令会把它打印出来并加以说明，而不是发送出去。

## 运行结束后会检查什么

执行完批次后，`tools/restore.sh` 会回读电视；如果恢复最终没有生效，则以退出码 1 结束——例如计划中要启用的某个应用包对用户 0 仍处于停用状态（`Still disabled after the restore, although the plan enables them`），或 Home 解析到了记录中的组件之外的组件（`Home did not go back`）。这些提示行末尾都会附上用 `tools/tv.py` 手动完成该应用包或该 Home 恢复的命令。如果读取失败或没有读到组件，则只会提示无法执行检查（`Could not check Home`），这与恢复失败不是一回事。

退出码 2 表示问题出在命令行而不是恢复过程：传入了一个既非停用列表也不是可选原始桌面包名的词——例如从其他脚本抄来的参数、第二个列表、多余的文字——此时不会向电视发送任何内容。

## 用 `pm hide` 应用的列表

这里有三份列表使用 `pm hide` 而不是 `pm disable-user` 应用，因为对应固件拒绝 shell 执行后者：[FFALCON r34a0](../examples/ffalcon-r34a0-cn/debloat.txt)、[PPTV p34a4p](../examples/pptv-p34a4p/debloat.txt) 和 [Redmi MiTV-ANTL0](../examples/redmi-mitv-antl0/debloat.txt)。[XGIMI H1](../docs/devices/xgimi-h1.md) 出于同样原因也采用隐藏方式，但没有对应列表。在这类电视上，上述撤销操作无法把应用包恢复回来：它发送的是 `pm enable`，只改变应用包是否启用，已隐藏的仍然隐藏；而检查读取的 `pm list packages -d --user 0` 也不会列出它——因此运行可能看似正常结束，电视却毫无变化。这些列表的开头会说明这一点，并给出把 `pm enable` 换成 `pm unhide` 的批次：

```bash
grep -vE '^\s*(#|$)' examples/<your tv>/debloat.txt | sed -E 's/\s+#.*$//' \
  | awk '{print "pm unhide " $1}' | TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --batch
```

`pm unhide` 需要 `MANAGE_USERS` 权限，shell 在 Android 6 及以下拥有该权限，从 7.0 起则不再拥有，因此这一方法只适用于较老的电视；关于该限制的更多内容见[故障排查页面](../docs/TROUBLESHOOTING.md#working-on-the-tv)。

## 恢复操作不会改动什么

它会让新桌面保持已安装状态（如果想移除它，请到电视的「设置 → 应用」中卸载），也不会处理你在列表之外停用的应用包。以后若要重新切换回新桌面，再次运行安装脚本即可；即使 Home 已退回 Android 的桌面选择器，脚本也能判断应该停用哪个桌面。如果电视无法连接，也可以通过电视自身的「设置 → 应用」页面重新启用应用包。

屏保也不在记录之中。如果你选择了 Clock 屏保（见 [`docs/launcher.md`](launcher.md)），或某个机型目录的说明让你设置了别的屏保，撤销操作会保留该选择：记录只包含应用包、Home 组件和三项动画缩放，不含其他设置。之后若移除了新桌面，屏保设置的仍是 `com.gathin.tvhome/.ClockDream`，而电视上已没有这个应用——请在电视的屏保设置中重新选择所需的屏保，或通过 ADB 设置 `settings put secure screensaver_components <component>` 和 `screensaver_default_component`。你按照机型说明手动做的其他更改，例如环绕声格式或自定义输入源标签，也同样保持你设置的状态。
