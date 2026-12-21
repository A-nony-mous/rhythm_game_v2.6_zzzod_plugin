# 音游（2.6）插件

绝区零一条龙第三方插件，用于 2.6 常驻音游界面的轨道识别与自动按键。

## 功能

- 识别蓝、粉、绿三种音符颜色。
- 支持三组监测点（`triple`）和两组监测点（`dual`）模式。
- 默认按键映射：蓝色 `F`，粉色 `J`，绿色 `F+J`。
- 支持调试截图，便于排查漏判。

## 使用说明

本插件为半自动工具（`DEFAULT_GROUP = False`），不会默认出现在「一条龙运行」项目列表中。

1. 在一条龙「应用运行」中添加 `音游（2.6）`。
2. 手动进入游戏内 2.6 音游界面（仅支持前台键盘模式，1920×1080）。
3. 点击开始运行。
4. 结束后点击停止，插件会释放按键并停止识别线程。

## 当前说明与限制

- 默认 `head_hsv` 已放宽以覆盖音符左缘的抗锯齿色相渐变区（避免仅靠窄色相范围漏判）；1080p `triple` 模式的 A 点保持在判定框附近（`x691-710`），以兼顾识别命中与按键时机。
- `dual` 模式仍待进一步实机调优（如蓝音符在阈值边缘波动可微调 `head_min_ratio` 或 HSV）。
- `enable_hold`（长按）默认关闭，当前默认仅针对点按音符。
- `head_min_ratio` 默认保留 `0.04`，如在个别场景仍偏敏感或漏判，可在配置文件中微调。

## 配置

运行配置位置：

```text
config/{实例}/one_dragon/music_game_26.yml
```

常用项：

- `roi_mode`：`triple` 或 `dual`。
- `frame_interval_sec`：截图间隔，默认 `0.008`。
- `debug_dump_unknown`：保存调试截图，默认关闭。
- `key_mapping`：颜色到按键映射。
- `head_hsv`、`hold_start_hsv`、`tail_hsv`：HSV 判定范围。

ROI 坐标文件随插件发布：

```text
music_game_26/assets/screen_info/music_game_26.yml
```

插件启动时会将其注册到当前 `ScreenLoader` 内存，无需修改主程序 `assets/`。

## 后续计划

- **全自动流程适配（低优先级）**：自动传送到 2.6 常驻音游入口，检查当前已解锁曲目进度；全部达到目标评级或尚未完成前置时，按账号/实例记录为已完成并跳过（数据存于 `plugin_data/music_game_26/<NN>/`），并提供设置页开关用于手动重置。
- **演奏策略提示**：自动/半自动刷分时推荐携带振刀相关加成，后续如做全自动流程可纳入选曲前检查。
- **识别调优**：根据实机反馈补充 `dual` 模式坐标校验与长按（`enable_hold`）稳定性验证。

## 安装

通过插件市场安装，或将插件包目录 `music_game_26/` 放入主程序 `plugins/music_game_26/` 后刷新插件注册。

## 开发与发布

校验与打包工作流使用 [OneDragon-Anyone/plugin-tools](https://github.com/OneDragon-Anyone/plugin-tools)。

本地可选校验：

```shell
git clone --depth 1 --branch v1 https://github.com/OneDragon-Anyone/plugin-tools.git .plugin-tools
python .plugin-tools/scripts/validate_plugin.py --repo . --strict
python .plugin-tools/scripts/build_zip.py --repo .
```

发布版本时更新 `music_game_26/plugin.json` 中的 `version` 并递增 `versionCode`，推送对应 `v*` tag 触发 Release 工作流。
