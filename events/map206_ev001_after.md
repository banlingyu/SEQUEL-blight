# Map206 / EV001 / page 0 - after (with harem gate)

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
 28| Conditional Branch: script: $game_switches[109] && $game_switches[110]
 29|   Call Common Event: 280
 30|   Jump to Label: ハーレム後
 31| End Branch
 32| Conditional Branch: switch 114 is ON
 33|   
 34| Else
 35|   Conditional Branch: switch 109 is ON
 36|     Call Common Event: 50
 37|     
 38|   Else
 39|     Conditional Branch: switch 110 is ON
 40|       Call Common Event: 51
 41|       
 42|     Else
 43|       Conditional Branch: switch 111 is ON
 44|         Call Common Event: 52
 45|         
 46|       Else
 47|         Conditional Branch: switch 112 is ON
 48|           Call Common Event: 53
 49|           
 50|         Else
 51|           Conditional Branch: switch 113 is ON
 52|             Call Common Event: 54
 53|             
 54|           End Branch
 55|           
 56|         End Branch
 57|         
 58|       End Branch
 59|       
 60|     End Branch
 61|     
 62|   End Branch
 63|   
 64| End Branch
 65| Label: ハーレム後
 66| Comment: 
 67| "エンディング分岐"
 68| "　"
 69| Show Text (no face)
 70| "要保存吗？"
 71| Show Choices: 保存 / 不保存
 72| When ""
 73|   Open Save Screen
 74|   
 75| When ""
 76|   
 77| End Choices
 78| Change Battle BGM (<RPG::BGM>)
 79| Control Switches: switch 119 = ON
 80| Comment: 
 81| "　　幕間"
 82| "　　"
 83| Control Switches: switch 399 = OFF
 84| Wait: 60 frames
 85| Show Picture 1: logoback at (0, 0)
 86| Show Picture 2: sequel at (0, 180)
 87| Move Picture 1: to (0, 0) over 60 frames, wait
 88| Move Picture 2: to (0, 160) over 20 frames, wait
 89| Wait: 150 frames
 90| Move Picture 2: to (0, 140) over 20 frames, wait
 91| Wait: 60 frames
 92| Move Picture 1: to (0, 0) over 60 frames, wait
 93| Comment: 
 94| "　　幕間"
 95| "　　"
 96| Fadeout Screen
 97| Tint Screen: tone <Tone>, 1 frames, wait
 98| Call Common Event: 18
 99| Call Common Event: 8
100| Change Map Name Display (1)
101| Change Transparency (1)
102| Transfer Player: map 6 at (12, 9)
103| Fadein Screen
104| Change Map Name Display (0)
105| 
106| 
```
