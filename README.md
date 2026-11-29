# 猎人状态计时器 v0.5
适用于游戏数据为 MHGU 1.4.0、内置 Forge 2.0 的 MHGU Recomp。已在 Windows 版 MHGU Recomp 0.20.0 验证。

## 下载

从 [Releases](https://github.com/tsubami8/MHGU-Hunter-Effect-Timers/releases) 下载 `MHGU-Hunter-Effect-Timers-v0.5.zip`（解压后把 `EffectTimers` 放进 `mods\`）。源码在本仓库 `source/`。

## 安装

1. 退出游戏。
2. 全新安装时，把压缩包中的 `EffectTimers` 文件夹复制到 `MHGURecomp\mods\`。升级时替换插件 `hunter_effect_timers.nro`，并保留模组目录里已有的 `mhgu_effect_timers.cfg`。如果旧配置还在 Recomp 根目录，而且模组的 `romfs\nativeNX\plugins` 下没有配置，把旧配置移到该目录即可保留设置。
3. 启动游戏。按 `Insert` 打开 Forge，展开 **Plugin UI → 猎人状态计时器**。英文界面中的名称为 **Hunter Effect Timers**。如果自定义了 Forge 的菜单按键，请用对应的按键。

手柄可从 Recomp 的 **设置 → 模组 → 打开 Forge 菜单** 进入。

使用压缩包中的文件夹名时，插件文件路径为 `MHGURecomp\mods\EffectTimers\romfs\nativeNX\plugins\hunter_effect_timers.nro`。启动日志出现 `Item name tracking active` 时，道具名称识别已启用。若手工维护的 `mods\load_order.txt` 仅加载列出的模组，请把实际的模组文件夹名加入列表。

## 设置 HUD

- **横向位置 / 上沿位置** 用 `0–100%` 调整。列表上沿固定，行数增加时向下延伸。放到屏幕底部时，可显示的行数取决于下方空间。
- **增益与异常分栏** 默认关闭。开启后，增益在左列，异常在右列，两列的上沿对齐，各自按当前排序方式排列。只有一类效果时，该列仍留在原位。横向位置控制两列的整体位置。
- **大小** 在 `65–200%` 范围内调整。
- **行高** 在 `20–76 px` 范围内调整，以 1080p、大小 100% 为基准。
- **背景透明度** 在 `0–100%` 范围内调整。`0%` 为不透明，`100%` 为完全透明。此项控制计时条的黑色底槽。
- **排序方式** 支持剩余时间从短到长、从长到短、增益优先、异常优先。后两种模式的同组效果按剩余时间从短到长排列。
- 展开 **按道具名称筛选**，分别开关狂奔药、狂奔药G、怪力种子、怪力药丸等。**通用增益效果** 控制无从确认道具来源的计时以及其他增益，**异常状态** 按状态开关。
- 展开模组设置时可预览位置、大小、排序和筛选结果。
- 收起设置或关闭 Forge 菜单时会保存，也可以点 **保存设置**。设置保存在模组的 `romfs\nativeNX\plugins\mhgu_effect_timers.cfg`。如果使用了压缩包附带的初始配置，插件启动时会尝试导入根目录的旧配置，之后可移走根目录的旧文件。

增益用蓝框，异常状态用偏红的警示框，两者采用相同的阶梯端框。相邻行共用分隔线，与异常行相邻的分隔线显示为红色。填充从右向左缩短，百分比显示为整数。`100–51%` 为绿色，`50–25%` 为黄色，`24–0%` 为红色。填充色取自本机 01 号显血模组目前配置。

## 支持的效果

| 计时内容 | 支持的道具或状态 |
| --- | --- |
| 强走 | 狂奔药、狂奔药G、疲劳菇、半生肉、烤熟的肉 |
| 临时攻防提升 | 怪力种子、怪力药丸、忍耐种子、忍耐药丸 |
| 耐寒与耐热 | 热饮、热烤肉、特产菇泡菜、冷饮、冷烤肉、冰结晶草莓 |
| 自然回复 | 活力剂、炼金活力剂、结云温泉蛋、丹治亚土豆片、烤熟的鱼、刺身鱼、蘑菇猪肉干 |
| 追踪与计量槽 | 千里眼之药、狩技饮料、狩技饮料补给品、炼金摇摇药 |
| 其他 | 克服狂龙病毒、中毒、防御力下降、火／水／雷／冰／龙属性异常、狂龙病毒发作、昏厥 |

道具名来自本地猎人在任务中实际生效的道具。共用游戏计时槽的道具会随游戏的覆盖结果更新名称和时间。食物或技能只在确实启动计时效果时才显示。来源无法确定时，显示通用效果名。昏厥显示未做输入、未被打断时距自然解除的最长剩余时间。冷热饮和狂奔药的秒数可随区域或双刀鬼人化状态变化。

进度以效果生效或重新生效时的游戏计时值为满格。如果插件首次读到效果时它已经在倒计时，则用首次读到的剩余值作为这一轮的满格基准。

此版覆盖表中的 26 种道具。鬼人药和硬化药等持续至任务结束或力尽的道具没有秒数倒计时。狩猎笛旋律、刃药、麻痹、睡眠、裂伤等尚未收录。

## 卸载

退出游戏后，从 `mods` 中移除 `EffectTimers` 文件夹，配置也会随模组文件夹移除。要继续使用模组并恢复原始设置，请在 Forge 菜单中点 **恢复默认**。

## 源码

`source` 目录含插件源码。使用 Python 3.9+、支持 ARM 目标的 Clang 和 LLD 可重新构建：

```powershell
python source/build.py --output "EffectTimers/romfs/nativeNX/plugins/hunter_effect_timers.nro"
```

首次安装自行构建的插件时，将 `source/mhgu_effect_timers.cfg` 一并复制到插件所在目录。

可用 `--clang`、`--lld` 指定对应的可执行文件。此项目使用 [MHGU Forge](https://github.com/Fexty12573/forge) 的插件 ABI，参考 [MHGU Recomp](https://github.com/morerokk/MHGURecomp/blob/master/docs/STATUS.md) 的游戏结构和计时说明，并对照 MHGU 1.4.0 游戏代码确认字段。

## 自动化构建

`.github/workflows/build.yml` 在推送 `v*` 标签时自动用 clang + ld.lld 构建，并打包成可直接放进 `mods` 的压缩包挂到对应 Release；也可以在 Actions 页面手动 Run workflow（只构建、产出 Artifact，不动 Release）。

## 许可证

[MIT](LICENSE)
