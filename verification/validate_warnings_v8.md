# 原版校验 warning 清理与资产调查（v8）

原 `validate` 共 11 条 warning（error=0），全部为原版数据自带、与后宫结局改造无关。按用户指示处理：
BGM 大小写不一致的 10 条修复，图块集缺失的 1 条先不改、调查疑似原版资产。

## 1. BGM 大小写不一致（已修复，10 → 0）

`Audio/BGM/Town1.ogg` 实际文件名首字母大写，而 10 张地图的 `@bgm.name` 写成了 `town1`。
Windows 下可正常读取，但在区分大小写的文件系统上会找不到 BGM。用 `map_edit` 的 `patch`
只改 `bgm.name`，保留 `volume=100, pitch=100`：

| 地图 | 文件 | 改动 | 语义 diff（改前备份 vs 改后） |
|---|---|---|---|
| 4 | Map004.rvdata2 | `bgm.name: "town1" -> "Town1"` | 仅 `.bgm.name` |
| 7 | Map007.rvdata2 | 同上 | 仅 `.bgm.name` |
| 8 | Map008.rvdata2 | 同上 | 仅 `.bgm.name` |
| 9 | Map009.rvdata2 | 同上 | 仅 `.bgm.name` |
| 207 | Map207.rvdata2 | 同上 | 仅 `.bgm.name` |
| 209 | Map209.rvdata2 | 同上 | 仅 `.bgm.name` |
| 289 | Map289.rvdata2 | 同上 | 仅 `.bgm.name` |
| 307 | Map307.rvdata2 | 同上 | 仅 `.bgm.name` |
| 313 | Map313.rvdata2 | 同上 | 仅 `.bgm.name` |
| 341 | Map341.rvdata2 | 同上 | 仅 `.bgm.name` |

- 备份：`.workbuddy/backups/before-bgm-case-v8-20261215-195155/`（10 个 Map 文件）
- 全库扫描：Data 下仅这 10 个文件含小写 `town1`，无其他事件/脚本引用残留。
- 正式版、验证副本、仓库三处 10 个地图文件 MD5 一致。

## 2. 图块集缺失（未修改，1 条保留）

`tilesets 7 (和風フィールド)` 的 A2 槽引用 `和TileA2外`，但 `Graphics/Tilesets` 下不存在该文件。

资产调查：
- `D:/Game/RPGVXAce资产` **不存在**；实际存在 `D:/Game/RPGVXAce`（解压后的 VX Ace RTP）与
  `D:/Game/RPGVXAce.zip`（802 项、约 204MB）。zip 内 Tilesets 仅有 `Dungeon_* / Inside_* /
  Outside_* / World_*` 等标准 RTP 素材，无任何「和」字头或和风图块。
- `D:/Game` 全盘按名称查找 `和TileA2外*` 无结果。
- 同引擎作品 `SEQUEL awake Ver.1.10` 的 Tilesets 第 7 项同样是
  `['和TileA1', '和TileA2外', '', '', '', '和TileB', '', '', '']`，同样缺失该文件。
  两作共用同一份数据库模板，应为作者素材改名前的历史残留。
- blight 实际有 `和TileA2.png`（512×384）与 `外側.png`（512×512），没有改名映射证据。
- **实际影响为零的依据**：blight 全部 429 张地图中无一使用 tileset 7（awake 同样无一使用），
  该图块集是数据库中的未使用条目，游戏运行不会加载 `和TileA2外`。

结论：保留原样，等待进一步确认是否要指向 `和TileA2` 或删除该未用条目。

## 3. 校验结果

- 正式版：`error=0 / warning=1 / info=0`（仅剩上条 `missing_graphic`）。
- 验证副本：`error=0 / warning=1 / info=0`。
- `fix_all_tone.py` dry：`TOTAL fixed: 0`。
- 实机回归：纯数据字段改名，不影响事件流程；三处 Data 的 10 张地图 MD5 一致。
