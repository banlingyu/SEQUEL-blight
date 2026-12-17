# Map414 EV12「空想战」适配剧情模式（var6=3）记录

文件：`Data/Map414.rvdata2`（MD5 e1552419671e3d5591e7a2c7a21f95b0 → baf8c677780fd639a85acbeb90c4e68f）
事件：EV12「旅人」page 1 / page 2（page 0 开场对话无难度逻辑，未动）。
工具：`.workbuddy/tools/patch_map414_story.py`（往返字节一致 + 结构校验 + 回读断言）。

## 战前（page1 原 idx4–15 / page2 同，由 12 条改为 15 条）
```
if var6 == 1
  var3 = 1
  var6 = 0
else
  if var6 == 2
    var3 = 2
    var6 = 0
  else
    if var6 == 3
      var3 = 3          # 保持 var6=3，本场战斗也吃 0.01 倍率
    else
      var3 = 0          # 顺带修正：原逻辑 0 档会沿用上一次残留的 var3
    end
  end
end
```

## 战后胜利（page1 原 idx26–35 / page2 原 idx25–34，由 10 条改为 11 条）
```
if var3 == 1
  var6 = 1
else
  if var3 == 2
    var6 = 2
  else
    if var3 == 3
      var6 = 3
    end
  end
end
```
（战败分支 603/604 原本就不改 var6；剧情模式下战前从未清零 var6，所以战败后仍是 3。）

## 说明文本（两页各 1 处）
`\C[17]・即使改变难易度对手的强度也不会改变。`
→ `\C[17]・即使改变难易度对手的强度也不会改变（剧情模式除外）。`

## 逻辑验证
| 进入时 var6 | 战前 var3 / var6 | 胜利后 var6 | 说明 |
|---|---|---|---|
| 0 普通 | 0 / 0 | 0 | 原样普通 |
| 1 休闲 | 1 / 0 | 1 | 原样休闲 |
| 2 恐怖 | 2 / 0 | 2 | 原样恐怖 |
| 3 剧情 | 3 / 3 | 3 | 整场 0.01；600,000→6,000、800,000→8,000 |

校验：仓库 validate error 0 / warning 0 / info 0；正式版 error 0 / warning 0（info 仍为既存缺 RTP 音频）。
