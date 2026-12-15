# Map206 / EV001 / page 0 - before

```
  0| Play BGM: Scene1
  1| Comment: スタッフロール
  2| Wait: 200 frames
  3| Show Picture 1: ending1 at (0, 0)
  4| Move Picture 1: to (0, 0) over 180 frames, wait
  5| Comment: 
  6| "クレジット　テストプレイ後に差し替え"
  7| "　"
  8| Show Picture 2: ending2 at (0, 480)
  9| Move Picture 2: to (0, 130) over 600 frames, wait
 10| Move Picture 2: to (0, -36) over 600 frames, wait
 11| Move Picture 2: to (0, -570) over 600 frames, wait
 12| Move Picture 2: to (0, -920) over 600 frames, wait
 13| Move Picture 2: to (0, -1270) over 600 frames, wait
 14| Move Picture 2: to (0, -1305) over 60 frames, wait
 15| Erase Picture 2
 16| Comment: 
 17| "クレジット　テストプレイ後に差し替え"
 18| "　"
 19| Move Picture 1: to (0, 0) over 240 frames, wait
 20| Wait: 300 frames
 21| Fadeout BGM (5)
 22| Move Picture 1: to (0, 0) over 300 frames, wait
 23| Erase Picture 1
 24| Wait: 200 frames
 25| Comment: 
 26| "エンディング分岐"
 27| "　"
 28| Conditional Branch: switch 114 is ON
 29|   
 30| Else
 31|   Conditional Branch: switch 109 is ON
 32|     Call Common Event: 50
 33|     
 34|   Else
 35|     Conditional Branch: switch 110 is ON
 36|       Call Common Event: 51
 37|       
 38|     Else
 39|       Conditional Branch: switch 111 is ON
 40|         Call Common Event: 52
 41|         
 42|       Else
 43|         Conditional Branch: switch 112 is ON
 44|           Call Common Event: 53
 45|           
 46|         Else
 47|           Conditional Branch: switch 113 is ON
 48|             Call Common Event: 54
 49|             
 50|           End Branch
 51|           
 52|         End Branch
 53|         
 54|       End Branch
 55|       
 56|     End Branch
 57|     
 58|   End Branch
 59|   
 60| End Branch
 61| Comment: 
 62| "エンディング分岐"
 63| "　"
 64| Show Text (no face)
 65| "要保存吗？"
 66| Show Choices: 保存 / 不保存
 67| When ""
 68|   Open Save Screen
 69|   
 70| When ""
 71|   
 72| End Choices
 73| Change Battle BGM (<RPG::BGM>)
 74| Control Switches: switch 119 = ON
 75| Comment: 
 76| "　　幕間"
 77| "　　"
 78| Control Switches: switch 399 = OFF
 79| Wait: 60 frames
 80| Show Picture 1: logoback at (0, 0)
 81| Show Picture 2: sequel at (0, 180)
 82| Move Picture 1: to (0, 0) over 60 frames, wait
 83| Move Picture 2: to (0, 160) over 20 frames, wait
 84| Wait: 150 frames
 85| Move Picture 2: to (0, 140) over 20 frames, wait
 86| Wait: 60 frames
 87| Move Picture 1: to (0, 0) over 60 frames, wait
 88| Comment: 
 89| "　　幕間"
 90| "　　"
 91| Fadeout Screen
 92| Tint Screen: tone (0, 0, 0, 0), 1 frames, wait
 93| Call Common Event: 18
 94| Call Common Event: 8
 95| Change Map Name Display (1)
 96| Change Transparency (1)
 97| Transfer Player: map 6 at (12, 9)
 98| Fadein Screen
 99| Change Map Name Display (0)
100| 
```
