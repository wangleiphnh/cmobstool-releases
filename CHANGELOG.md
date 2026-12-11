# 更新日志

这里归档 CMObsTool 正式发布版本的更新说明，最新版本在前。

此文件根据 GitHub Releases 自动同步。修改版本说明请编辑对应 Release。

<!-- cmobstool-changelog:start -->

## [0.1.60](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.60)

发布日期：2026-12-12 00:34（UTC+8）

- 月光可乐的自动更新迁移至 OSS 下载渠道。
- 已安装旧版的用户可在应用内更新至 0.1.60。安装完成后，后续版本仍可在应用内检查和下载安装。

---

## [0.1.59](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.59)

发布日期：2026-12-11 21:20（UTC+8）

- 改进 Interception 本机长按：保持 500 毫秒后持续补发按下事件，保留停止、失焦与异常清理保护，改善持续攻击只触发一次的问题。
- 功能检测新增「长按测试」，使用当前攻击键按住 5 秒、松开 0.5 秒、再按住 5 秒，支持中途停止与清理。
- 定时技能新增冷却浮动比例，并将方向、释放概率等设置收进每行设置弹窗；普通点按固定保持 100 毫秒。
- 调整剑豪长按的转向概率，以及普通职业、剑豪定点转向后的随机休息规则。
- 经验 Buff 补按后不再额外发送 Esc。

---

## [0.1.58](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.58)

发布日期：2026-12-11 14:19（UTC+8）

- 双机采集卡直连新增「游戏全屏」。勾选后使用整帧游戏画面和鼠标坐标，手动裁剪后可重置回整帧。
- 改进窗口化游戏区域识别，支持亮色场景打断窗口上沿，以及小地图收起时通过底部状态栏定位。
- 捡物路线可逐点设置模糊到达、到达后执行的按键组和释放概率。小地图新增两点测量工具。
- 修复检查更新期间无法查询采集卡设备的问题。

---

## [0.1.57](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.57)

发布日期：2026-12-10 22:27（UTC+8）

- 定点攻击中断后恢复时，根据角色当前位置前往最近的已配置传送门；定时巡游回程也使用同一规则。
- 「打怪设置 → 定点打怪 → 职业攻击方式」提供「剑豪长按」。到达攻击点并确认站稳后持续按住攻击键，偏离攻击点或被其他动作打断时释放按键。

---

## [0.1.56](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.56)

发布日期：2026-12-10 20:50（UTC+8）

- 将经验 Buff 检测匹配阈值调整为 0.80，继续兼容灰色进度遮罩。
- 经验 Buff 按键松开后等待 1 秒，再点按 Esc；等待期间停止任务会取消后续输入。
- 定时技能支持调整顺序和填写备注，并优化同冷却技能组的执行与调度。

---

## [0.1.55](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.55)

发布日期：2026-12-10 14:19（UTC+8）

- 修复经验 Buff 图标被灰色进度遮罩覆盖时漏识别、可能重复补按的问题。
- 将“打怪与捡物”改为“打怪设置”，“自动捡物”改为“巡游设置”，同步多语言和相关说明。

---

## [0.1.54](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.54)

发布日期：2026-12-09 22:59（UTC+8）

- 修复开启软件伪装时，桌面或开始菜单中目标路径异常的快捷方式导致切换失败的问题。此类快捷方式会原样保留。

---

## [0.1.53](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.53)

发布日期：2026-12-09 21:09（UTC+8）

- 定位玩家、蘑菇测谎和黑龙房的鼠标移动更平滑，分段限制步距，保留画面时效检查和点击前复核。
- 「功能检测 → 定位玩家位置」新增「移动到屏幕中间」。使用当前输入通道，无需绑定窗口。
- 支持按住目标画面上的瞄准图标拖到游戏窗口，松开即可绑定。

---

## [0.1.52](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.52)

发布日期：2026-12-09 13:15（UTC+8）

安全升级。

新增经验 Buff 检测，可自定义按键、检测间隔和按键后的等待时间，并展示识别图标与使用说明。

---

## [0.1.51](https://github.com/wangleiphnh/cmobstool-releases/releases/tag/v0.1.51)

发布日期：2026-12-09 12:41（UTC+8）

安全升级。

<!-- cmobstool-changelog:end -->
