> 本文是 [docs/switches.md](../docs/switches.md) 的中文翻译。如有出入，以英文原版为准。

# TV 上的开关

主题可以设置的每个新键（[`themes/README.md`](../themes/README.md) 中的 Keys 表）都有一张它在真实 TV 上效果的截图，本表就是这些截图的清单：仓库和 [cleanyour.tv/addons#switches](https://cleanyour.tv/addons#switches) 都从这里展示它们。此规则之前的大多数键还没有截图；欢迎为其中某个键补一张截图。

## 添加一个键

新键需要一张截图。把它放到 `docs/switches/<key>.jpg`（仓库中已有的、能展示该键效果的截图也算），并在下方添加一行：

- 来自真实 TV，已设置该键，JPEG 或 PNG，16:9 且宽度不超过 1920 px（1280×720 就足够了），小于 300 KB。
- 展示该键改变某个可见内容的地方。对于映射遥控器按钮的键，展示按下该按钮后打开的屏幕；对于仅改变行为的键，展示该设置的效果，例如出现的面板、菜单或应用。
- 模糊处理任何个人内容：Wi-Fi 名称、人物、地址。

`tests/test_switches.py` 会检查每个新键在这里是否有一行，且图片存在并符合规则。一行可以展示多张图片——`vpn_pill` 包含弹出状态下的胶囊和静止状态下的胶囊——一行中的每张图片都要遵守这些规则，而不仅仅是最后一张。规则之前就有的键会留在其待补列表中，直到有截图为止。

## 截图

| 键 | 截图 |
|---|---|
| `columns` | <img src="../themes/six-columns/screenshot.jpg" width="320" alt="TV 上的 columns"> |
| `glass_style` | <img src="../docs/switches/glass_style.jpg" width="320" alt="TV 上的 glass_style 光晕"> |
| `sky_intensity` | <img src="../docs/sky-sunset.jpg" width="320" alt="TV 上的 sky_intensity"> |
| `wallpaper_rotation_minutes` | <img src="../themes/scenes/screenshot.jpg" width="320" alt="TV 上的 wallpaper_rotation_minutes"> |
| `festival` | <img src="../themes/dussehra/screenshot.jpg" width="320" alt="TV 上的 festival"> |
| `seasonal_skin` | <img src="../themes/halloween/screenshot.jpg" width="320" alt="TV 上的 seasonal_skin"> |
| `settings_key_panel` | <img src="../docs/quick-settings-panel.jpg" width="320" alt="TV 上的 settings_key_panel"> |
| `home_idle_clock_minutes` | <img src="../docs/clock-screensaver.png" width="320" alt="TV 上的 home_idle_clock_minutes"> |
| `back_opens_clock` | <img src="../docs/switches/back_opens_clock.jpg" width="320" alt="TV 上的 back_opens_clock"> |
| `gamepad_passthrough` | <img src="../docs/switches/gamepad_passthrough.jpg" width="320" alt="TV 上的 gamepad_passthrough"> |
| `home_ignore_channel_keys` | <img src="../docs/switches/home_ignore_channel_keys.png" width="320" alt="TV 上的 home_ignore_channel_keys"> |
| `consume_volume_keys` | <img src="../docs/switches/consume_volume_keys.jpg" width="320" alt="TV 上的 consume_volume_keys"> |
| `volume_pauses_filter` | <img src="../docs/switches/volume_pauses_filter.jpg" width="320" alt="TV 上的 volume_pauses_filter"> |
| `wifi_status_warnings` | <img src="../docs/switches/wifi_status_warnings.jpg" width="320" alt="TV 上的 wifi_status_warnings"> |
| `top_bar_apps` | <img src="../docs/switches/top_bar_apps.jpg" width="320" alt="TV 上的 top_bar_apps"> |
| `show_greeting` | <img src="../docs/switches/show_greeting.jpg" width="320" alt="TV 上的 show_greeting"> |
| `header_white` | <img src="../docs/switches/header_white.jpg" width="320" alt="TV 上的 header_white"> |
| `clock_wallpaper` | <img src="../docs/switches/clock_wallpaper.jpg" width="320" alt="TV 上的 clock_wallpaper"> |
| `clock_wallpaper_dim` | <img src="../docs/switches/clock_wallpaper.jpg" width="320" alt="TV 上的 clock_wallpaper_dim"> |
| `clock_glow` | <img src="../docs/switches/clock_glow.jpg" width="320" alt="TV 上的 clock_glow"> |
| `open_on_start_choice` | <img src="../docs/switches/open_on_start_choice.jpg" width="320" alt="TV 上的 open_on_start_choice"> |
| `open_on_start_network_wait` | <img src="../docs/switches/open_on_start_network_wait.jpg" width="320" alt="TV 上的 open_on_start_network_wait"> |
| `open_on_start_on_wake` | <img src="../docs/switches/open_on_start_on_wake.jpg" width="320" alt="TV 上的 open_on_start_on_wake"> |
| `single_row` | <img src="../docs/switches/single_row.jpg" width="320" alt="TV 上的 single_row"> |
| `dock_band_all` | <img src="../docs/switches/single_row.jpg" width="320" alt="TV 上的 dock_band_all"> |
| `uniform_tiles` | <img src="../docs/switches/uniform_tiles.jpg" width="320" alt="TV 上的 uniform_tiles"> |
| `lunar_date` | <img src="../docs/switches/lunar_date.jpg" width="320" alt="TV 上的 lunar_date"> |
| `dock_band` | <img src="../docs/switches/dock_band.jpg" width="320" alt="TV 上的 dock_band"> |
| `show_library_pill` | <img src="../docs/switches/show_library_pill.jpg" width="320" alt="TV 上的 show_library_pill"> |
| `library_ok_opens` | <img src="../docs/switches/library_ok_opens.jpg" width="320" alt="TV 上的 library_ok_opens"> |
| `library_excluded_apps` | <img src="../docs/switches/library_excluded_apps.png" width="320" alt="TV 上的 library_excluded_apps：CANDY Android TV DVB2K 的应用库列表，已排除出厂菜单包"> |
| `date_below_clock` | <img src="../docs/switches/date_below_clock.jpg" width="320" alt="TV 上的 date_below_clock"> |
| `locale` | <img src="../docs/switches/locale.jpg" width="320" alt="在系统语言为越南语的 TV 上将 locale 设为 en"> |
| `power_on_home` | <img src="../docs/switches/power_on_home.jpg" width="320" alt="TV 上的 power_on_home"> |
| `home_long_press_home` | <img src="../docs/switches/home_long_press_home.jpg" width="320" alt="TV 上的 home_long_press_home"> |
| `vpn_pill` | <img src="../docs/switches/vpn_pill.jpg" width="320" alt="TV 上的 vpn_pill"> <img src="../docs/switches/vpn_pill_rest.jpg" width="320" alt="静止状态下的 vpn_pill：胶囊以红色描边，焦点位于磁贴上"> |
| `icon_only_vpn` | <img src="../docs/switches/icon_only_vpn.jpg" width="320" alt="未启用 VPN 时的 icon_only_vpn：普通圆形按钮上是一把打开的锁，位于 Wi-Fi 和设置之间"> <img src="../docs/switches/icon_only_vpn_on.jpg" width="320" alt="启用 VPN 时的 icon_only_vpn：绿色轮廓中的闭合锁，焦点位于磁贴上"> |
| `power_on_home_always` | <img src="../docs/switches/power_on_home_always.jpg" width="320" alt="TV 上的 power_on_home_always"> |
| `inputs_connected_only` | <img src="../docs/switches/inputs_connected_only.jpg" width="320" alt="TV 上的 inputs_connected_only"> |
| `inputs_cec_state_only` | <img src="../docs/switches/inputs_cec_state_only.jpg" width="320" alt="TV 上的 inputs_cec_state_only：Steam Deck · HDMI 1 已连接，仅显示裸的 HDMI 2 而没有状态"> |
| `icon_tiles` | <img src="../docs/switches/icon_tiles.jpg" width="320" alt="icon_tiles：TV 网格中用图标绘制的应用"> |
| `game_day` | <img src="../docs/switches/game_day.jpg" width="320" alt="TV 时钟下方：Minnesota Vikings 对阵 Detroit Lions，Kickoff in 5d 13h，带四个圆点"> |
| `clock_format` | <img src="../docs/switches/clock_format.jpg" width="320" alt="TV 上的 clock_format"> |
| `glow_snap` | <img src="../docs/switches/glow_snap.jpg" width="320" alt="TV 上的 glow_snap：停靠栏后方呈 Netflix 红色的辉光"> |
| `settings_key_clear_task` | <img src="../docs/switches/settings_key_clear_task.jpg" width="320" alt="TV 上的 settings_key_clear_task：齿轮打开的 TV 设置屏幕"> |
| `settings_button_panel` | <img src="../docs/switches/settings_button_panel.jpg" width="320" alt="TV 上的 settings_button_panel：从屏幕上的设置按钮打开的快捷设置面板"> |

`icon_tiles` 是一个 `config.xml` 键，而不是主题键，正如它在 Keys 表中的 type 单元格所写：启动器从内置数组读取它的包列表（`AppAdapter.java` 读取 `R.array.icon_tiles`），从不从主题读取，因此指定它的 `config.json` 会像任何其他未知键一样被忽略。请在构建前把列表写入 `launcher/app/src/main/res/values/config.xml`。尽管如此，它仍有一行在这里，因为无论哪种方式这个开关都在 TV 上。
