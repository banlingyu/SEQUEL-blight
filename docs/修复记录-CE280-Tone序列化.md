# 修复记录：CE280 Tone 序列化导致启动崩溃

## 症状
启动游戏弹窗：`DataManager` 第 48 行 `ArgumentError / dump format error`。
第 48 行是 `load_data("Data/CommonEvents.rvdata2")`。

## 根因
后宫结局公共事件 CE280 在生成时，把 3 处「色调变化（Tint Screen，命令 223）」的
Tone 参数写成了**普通 Ruby 对象**（Marshal 类型 `o`，带 `@red/@green/@blue/@gray`）。
VX Ace 引擎要求 Tone 是 `_dump`/`_load` 的用户定义对象（Marshal 类型 `u`，tag `75 'Tone'`），
引擎加载 CommonEvents.rvdata2 时遇到错误的类型就抛 `dump format error`。

对照：原版 CE50 的 Tone 参数 dump 为 `04 75 3a 09 54 6f 6e 65 ...`（`75`=u 类型）；
错误版本是 `04 6f ...`（`6f`=o 类型）。

## 为什么 validate 没发现
`validate` 走 Python 端 Marshal 解析，对对象类型宽松，能读通过所以报 error=0；
只有 Ruby 引擎（RGSS）严格校验类型时才崩溃。这是校验工具的盲区。

## 修复
把 CE280 里 3 处 `RubyObject(cls='Tone')` 换成正确的 `Tone` 用户定义对象：
- cmd 索引 5：`Tone(-68, -68, -68, 0)`（暗转）
- cmd 索引 29：`Tone(-68, -68, -68, 0)`（暗转）
- cmd 索引 56：`Tone(-255, -255, -255, 0)`（全黑）

修复脚本：`.workbuddy/tools/fix_ce280_tone.py`
修复前备份：`.workbuddy/backups/ce280_before_tone_fix.rvdata2`

## 已验证
- 新构造的 Tone dump 字节与 CE50 的 Tone **完全一致**（`u` 类型）。
- 全项目扫描：所有改过的 Data 文件中 `RubyObject(Tone/Color)` 数量 = 0。
- 正式项目与验证副本的 5 个 Data 文件逐字节一致。
- validate：error=0。

## 影响范围
仅 CE280 的 3 处色调参数。其余后宫改造（M200/M201/M202/M206 的开关、变量、选项、
脚本条件、幸福之石）经扫描均无 Tone/Color 类型问题，不受影响。


## 追加修复（同日）：M206 结局演出里的第二个坏 Tone

live 实机测试时，teleport 到 M206 再次触发 `dump format error`，但到 M200/201/202 正常。
二分定位发现：M206/EV001 的结局演出段（我加的后宫 gate 一并引入的色调变化命令 code 223）
也有 1 处 `RubyObject(cls='Tone')`，与 CE280 同类问题。之前的浅层扫描因 RubyHash 遍历方式漏检了它。

修复脚本升级为 `.workbuddy/tools/fix_all_tone.py`，递归遍历所有命令参数，
在正式项目、验证副本、GitHub 仓库三处各修复 1 处（共 2 处），备份在
`.workbuddy/backups/tone_fix_all/`。

### 最终验证（live 实机）
- 同一 server 进程内依次 teleport 到 M200 / M201 / M202 / M206 / M49：**全部 OK**，无 dump error。
- 这正是"握手卡住"的根因链：坏 Tone 使 Ruby 引擎在加载 CommonEvents / Map206 时抛错，
  游戏停在错误对话框，`Graphics.update` 不执行 → bridge 的 ready 标记永远写不出 → 握手超时。
  修复后 live start 4 秒即完成握手（frame=1, scene=Scene_Map），证实了这条因果链。
