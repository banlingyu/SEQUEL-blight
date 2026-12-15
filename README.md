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


---

## 后宫结局改造（进行中）

第三个提交 `edit: M200 door choice — add harem branch (dry-run verified)` 记录后宫线的第一步：

- 位置：地图 200「mana 研究所」→ EV002 → page 0 门后选择窗口。
- 在原窗口末尾加第 7 项「好像不止一个人」，显示门槛 `v153≥2000 && v154≥2000 && v155≥2000 && v156≥2000`（四位女主专属事件全做完）。
- 有戴亚（`v157≥2000`）：二级选四/五人 → 三级「确认 / 好像不是」；无戴亚：二级直接「确认是四个人 / 好像不是」。
- 每条「好像不是」都跳回一级；确认后开 `s109–112`（四人）或 `s109–113`（五人）。
- 脚本扩充槽 160「1.20 選択肢拡張」把两组 Show Choices 合并为一个最多 8 项窗口，新增第 7 项在上限内。
- 文本导出 26753 → 26765，**新增 12 条、删除 0、改动 0**；全量校验 429 地图 error 0（warning 均为既存资源问题）。
- 只写入 `Data/Map200.rvdata2`；修改前副本在 `before/Data/Map200.rvdata2`；新增选项是纯事件命令，不改图片/音频/exe。


---

### 第二步：M201 门后对话全员出场

四个提交 `edit: M201 door dialogue - flatten to parallel ifs`：

- 位置：地图 201「坠落的月亮」→ EV003 → page 0。
- 原版是 5 层嵌套互斥 `if/else`（s109→s110→s111→s112→s113），门后只选 1 人时只触发 1 段对话。
- 改成 5 个**并列独立 if**：单人线只开 1 个开关 → 行为与原版完全一致；后宫线开 4/5 个开关 → 对应人物依次发言。
- **台词一字未改**，纯结构变化；全量文本导出前后 0 变化；429 地图 error 0。
- `events/map201_ev003_{before,after}.md` 与 `changes/harem_m201_structure.diff` 记录结构差异；只写 `Data/Map201.rvdata2`。
