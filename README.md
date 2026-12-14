# SEQUEL blight ver.2.10 — 剧情编辑记录

本仓库用两个提交保存一次可审查的修改：

1. `baseline: original VX Ace data` — 修改前的完整 Data/ 与文本导出。
2. `edit: give Rabi's first line a ♥ expression` — 修改后数据，GitHub diff 可直接看出变化。

## 改了什么

- 位置：地图 2「废弃设施」→ EV002 → page 0 → 第 42 号 Show Text（拉比第一次开口）
- 修改前：`\NAME[？？？？]戴亚！\n侵入成功哟！`
- 修改后：`\NAME[？？？？]戴亚！\n侵入成功哟！♥`
- `♥` 在该版本现有译文中已出现 654 次，确认游戏字体可显示。
- 只改了 1 个文本条目，只写入 `Data/Map002.rvdata2`；全量导出 26753 条逐条比对，仅 1 条不同。

## 文件说明

- `Data/` — 游戏数据（修改后版本），其中 `Map002.rvdata2` 是本次唯一变动的二进制文件。
- `before/Data/Map002.rvdata2` — 该文件的修改前副本，便于手动比较。
- `events/map002_ev002_before.md` / `after.md` — 事件脚本前后全文。
- `text/opening_dialogue_before.txt` / `after.txt` — 台词前后对照，diff 中可见那一行。
- `text/dialogues.tsv` — 全量对白索引（key + 文本，每行一条）；第二个提交中只有一行变化。
- `text/text_export_before.json` / `after.json` — rpgvxace-mcp 全量文本导出。
- `changes/opening_dialogue.diff` — 本次修改的统一 diff。
- `maps/map_list.json` — 429 张地图清单。
- `verification/validate.json` — 完整性校验结果。

## 安全说明

- 工具：rpgvxace-mcp（纯 Python，无需 Ruby），导出到独立目录后仅导入 1 个条目。
- 校验：429 张地图，error 0，warning 1（既存 tileset 缺图，与本次无关）。
- 按约定不上传图片、音频与 exe；System/ 下的 RGSS DLL 为引擎运行库，保留在仓库中。
- 修改前完整 Data 备份位于本地 `D:\Game\SEQUEL\.workbuddy\backups\blight-Data-original`。
- 注意：不要用 RPG Maker 编辑器保存项目，否则会重写整个 Data 并覆盖这次修改。
