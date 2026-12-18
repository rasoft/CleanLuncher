> 本文是 [docs/modules.md](../docs/modules.md) 的中文翻译。如有出入，以英文原版为准。

# 制作模块

模块是一个普通的 Android TV 应用，它为这个启动器声明一张卡片。你的仓库、你的许可证、你的签名密钥，以 APK 形式随意发布，例如放在你的 GitHub Releases 页面并附上其 SHA-256。TV 拥有者像安装任何其他应用一样旁加载它。启动器找到卡片并询问拥有者一次；如果他们回答 Show，你的应用从此就会作为一张卡片出现：你的 label、可选的 caption，以及你的颜色融入环境辉光，排在按字母排序的网格之前。

契约是 [`docs/specs/card.md`](../docs/specs/card.md)。本页是简要版本。

## 1. 声明卡片

在已有 `LEANBACK_LAUNCHER` 过滤器的 activity 上，再添加一个过滤器和一个 `meta-data` 条目：

```xml
<activity android:name=".LibraryActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
    </intent-filter>
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="com.gathin.tvhome.category.DOCK_CARD" />
    </intent-filter>
    <meta-data android:name="com.gathin.tvhome.card" android:resource="@xml/module_card" />
</activity>
```

然后创建 `res/xml/module_card.xml`：

```xml
<?xml version="1.0" encoding="utf-8"?>
<card spec="1" label="Retro" caption="NES games" accent="#E8A33D" />
```

- `label`：1 到 24 个字符，字母、数字、空格和 `. & + ' -`，两端不能有空格，且至少包含一个字母或数字。保持简短；它是磁贴上和顶部栏中的名称。像 "verified" 或 "official" 这样的词、启动器自身的 UI 名称以及 HDMI 等输入名称会被拒绝；新卡片的 label（或其应用 label）如果是 TV 上已安装的另一个应用的名称，也会被拒绝（完整列表见规范）。在更新中更改 label 会让拥有者重新决定，所以请一次选定。
- `caption`：可选，最多 32 个字符，字符集与 `label` 相同——字母、数字、空格和 `. & + ' -`，因此 `/`、逗号或冒号不会被读取。集合外的字符会使整张卡片被丢弃，而不是不带 caption 显示（`logcat -s TvHomeCards` 会输出 `caption has characters outside A-Z a-z 0-9 space . & + ' -`），两端的空格也一样（`caption starts or ends with a space`），这也是 label 遵循的规则。labels 中被拒绝的背书词在这里同样被拒绝。磁贴下方的名称行只有一行；在 4 列网格中，label 和 caption 合计显示约 26 个字符，所以 caption 保持几个词即可。`tests/test_addon_module_cards.py` 要求 `addons/` 下的每张卡片都符合这些规则。
- `accent`：可选的 `#RRGGBB`，卡片在 dock 中获得焦点时其背后的辉光颜色。
- 将值写为字面文本。spec 1 中不解析 `@string` 引用。

卡片必须位于带有你的 `LEANBACK_LAUNCHER` 过滤器的同一个 activity 上，且该 activity 必须已导出并启用。否则卡片会被丢弃。

## 2. 保持轻量

启动器面向 RAM 为 1 GB 的 TV，而拥有者信任他们放在主屏幕上的东西。

- 除非功能需要，否则不要使用后台服务；如有需要请在 README 中说明。
- 未经用户选择加入不得遥测。不得有广告。
- 不要捆绑你无权再分发的内容。
- 使用你自己的美术资源。不要使用其他公司的标志作为横幅或图标。
- 在你的 README 中说明你请求的每一项权限。

## 3. 在 TV 上测试

通过 ADB 安装，按 Home，提示就会出现：

```bash
adb install -r app/build/outputs/apk/release/app-release.apk
adb shell input keyevent KEYCODE_HOME
```

（本仓库的 `tools/tv.py` 在 `adb` 二进制被阻止的地方也能用；见 README。）

有用的检查：

```bash
# Did the card filter and the meta-data land on the right activity?
adb shell pm dump io.github.udhaykumarbala.retro | grep -B2 -A6 DOCK_CARD

# Why was a card rejected? One line per reason.
adb logcat -s TvHomeCards
```

然后：回答 Keep hidden 并检查应用保留其普通磁贴；在 Settings 上按住 OK，打开 Module cards 列表，将其设为 Shown，并检查卡片占据该磁贴的位置；在卡片上按 OK，检查你的应用打开；卸载并检查卡片消失。为你的 README 截一张卡片在网格中获得焦点时的截图。

## 4. 发布并保管好你的密钥

拥有者的回答与你的签名证书绑定。每次发布时都公布证书摘要，以便人们核对他们安装的内容：

```bash
apksigner verify -print-certs app-release.apk | grep 'SHA-256'
```

（`apksigner` 的选项既接受单短横线也接受双短横线。）

"Signer #1 certificate SHA-256 digest" 这一行正是启动器在 TV 上计算的内容。每次更新都用同一个密钥签名：换了密钥会让每台 TV 重新询问，卡片会一直隐藏，直到拥有者再次回答。用一个证书签名；启动器会拒绝有多个签名者的 APK。将 keystore 排除在你的仓库之外。

同时在其旁边公布 APK 自身的 SHA-256。

## 参考模块

Retro，一个用于 TV 的 NES 游戏库，完全按上述方式声明卡片：
<https://github.com/udhaykumarbala/tv-vibehack-retro>。

希望读取其他应用“继续观看”行的启动器可以这样做，见 [`docs/watch-next.md`](watch-next.md)。

## 主页上每队的下一场比赛 (game_day)

应用可以向主页提供一份简短的即将到来的赛事列表，启动器会在时钟下方 F1 面板的位置显示它并轮播，主题的 F1 周末作为额外一轮。启动器只读取；它从不写入应用，也从不联网，所以获取由应用完成。拥有者通过在 `game_day` 键（`config.xml` 或主题）中指定应用包名来选择加入；没有对应的卡片提示。

1. 在你的 `<application>` 上的 `meta-data` 中指定一个只读内容提供者：

   ```xml
   <meta-data android:name="com.gathin.tvhome.games" android:value="com.example.games" />
   <provider android:name=".GamesProvider" android:authorities="com.example.games" android:exported="true" />
   ```

   提供者必须属于拥有者指定的包；启动器会忽略由其他应用持有的 authority。

2. 对 `content://<authority>/turns` 的查询返回以下列，每轮一行，按开始时间排序：

   | 列 | 类型 | 含义 |
   |---|---|---|
   | `top_line` | text | 顶部小字，例如 "Minnesota Wild at Dallas Stars"。没有它的行会被跳过。 |
   | `word` | text | 倒计时前的词："Puck drop" 显示 "Puck drop in 2h 18m"。为空则只显示倒计时。 |
   | `start_ms`, `end_ms` | integer | Epoch 毫秒。开始时间显示在 top line 下方，作为其日期和时间，遵循时钟的日期顺序和 12/24 小时制。两者之间面板显示 "Live now"；超过 `end_ms` 后该行被丢弃。 |
   | `colour` | integer | 短条的 ARGB。 |
   | `calendar` | text | 行的来源；不显示。 |
   | `turn_seconds` | integer | 每轮秒数，10 到 120；其他值表示 30。从第一行读取。 |

   空 cursor 会隐藏面板。只保留主页本来就会显示的内容：该提供者是导出的且没有权限，因此它不得包含链接、账户或其他私人数据。

3. 当行发生变化时，对该 URI 调用 `notifyChange`。启动器会在返回主页时、在主页上按 Home 时、一行刚结束时以及每次变化时查询，并且仅在主页位于屏幕上时监听。

[Game Day](../addons/README.md) 插件根据用户添加的日历链接实现此功能。
