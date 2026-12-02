# Warframe-Vault 设置说明

## 初始化步骤

1. 在 Obsidian 中选择「打开文件夹作为库」，打开本目录。
2. 进入「设置 → 核心插件」，启用 `Templates`。
3. 进入「设置 → Templates」，将模板目录设为 `_Templates`，日期格式保留默认。
4. 在「设置 → 社区插件」关闭安全模式，安装并启用 `Dataview`。
5. 按需启用 `Backlinks`、`Tag Pane`、`Advanced Tables`；可选安装 `QuickAdd` 与 `Calendar`。
6. 打开 `00_主页索引_README.md`，确认 Dataview 能渲染表格。

## 模板

| 模板 | 用途 |
|---|---|
| `模板A_战甲武器词条` | 战甲、武器与长期概念词条 |
| `模板B_Build配卡` | 单个配卡方案 |
| `模板C_速刷路线` | 可重复执行的路线 |
| `模板D_速记碎片` | 30 秒内记录的临时结论 |

## 元数据约定

- `game_version`：内容第一次记录时的游戏版本。
- `last_checked_version`：最后一次确认内容仍有效的游戏版本。
- `confidence`：只能使用 `已验证`、`待验证`、`有争议`。
- `status`：待刷、进行中、已刷、失效等状态一律写入这里，不用标签表达。
- 图片只引用 Immich 分享直链，不要把截图放进 Vault。

## Git

首次提交前确认 `.gitignore` 已生效；`.obsidian/workspace*`、缓存、回收站和草稿附件不提交。提交信息使用 `版本号: 变更类型` 格式。
