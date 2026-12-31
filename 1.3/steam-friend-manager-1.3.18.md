# Steam 好友管理器 1.3.17 → 1.3.18 更新日志

本版没有新功能，也没有界面变化，只是一次代码整理：把重复的内联样式、分组折叠和导出下载逻辑抽成公共实现，并清理了几条已经用不到的样式。

## 实现说明（无功能变化）

- 抽出公共内联样式常量 `STYLE_FILL_SCROLL`（滚动区铺满）与 `STYLE_FOOT_RIGHT`（底部分页右对齐），替换家庭组、个人游戏库、预购页等多处重复写法
- 预购页「按分组折叠」的展开/收起逻辑合并为 `makeGroupToggle`，已发售分组与未发售分组共用
- 好友列表与家庭组的 CSV / JSON 导出合并为 `downloadCSV` / `downloadJSON`，导出字段与文件名规则不变
- 清理已无引用的 CSS：`.sfd-pl-header-actions`、`.sfd-family-game-info`、`.sfd-family-game-name`
- 其余仅版本号变化

## 🧾 你需要注意的

- 本版无任何使用上的变化，不需要清理缓存或重新配置
