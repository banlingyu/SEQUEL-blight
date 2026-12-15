# Map202 - 后宫地牢页与原位幸福之石 (v2, indent fixed)

```
=== M202 EV002 page 7 ===
  0| Play SE: Open3
  1| Show Text (no face)
  2| "牢房的门……可以从这边解开。"
  3| Play SE: Open3
  4| Wait: 30 frames
  5| Conditional Branch: switch 113 is OFF
  6|   Control Switches: switch 258 = ON
  7|   Show Text (no face)
  8|   "戴亚还被关在里面的牢房里。"
  9|   "去把他也救出来吧。"
 10|   Fadeout Screen
 11|   Wait: 40 frames
 12|   Fadein Screen
 13|   Show Text (face ダイア[0])
 14|   "……哦，来得正好。"
 15|   "门开了？看样子，是时候出发了。"
 16|   Show Text (face ラビィ[0])
 17|   "这下大家真的都到齐了！"
 18|   Show Text (face ティレマ[0])
 19|   "能这样一起走下去……真好呢。"
 20|   Show Text (face ウーラ[0])
 21|   "嗯！无论发生什么，我们一起面对。\!"
 22|   Show Text (face ニクス[0])
 23|   "……这样就好。"
 24| End Branch
 25| Conditional Branch: switch 113 is ON
 26|   Show Text (no face)
 27|   "牢房里已经没有人了。"
 28|   "大家都在，那就出发吧。"
 29| End Branch
 30| Play SE: Ice1
 31| Show Text (no face)
 32| "【情报】"
 33| "菜单可以显示，也可以进行保存了。"
 34| Control Variables: variable 1 += 1
 35| Control Self Switch: A = ON
 36| 
 37| 
=== M202 EV002 page 8 ===
  0| Wait: 1 frames
  1| 
=== M202 EV012 后宫石-拉比位 ===
  page 0:
      0| Play SE: Heal7
      1| Show Text (no face)
      2| "捡到了幸福之石。"
      3| Change Items: item 81 + 1
      4| Control Self Switch: A = ON
      5| 
  page 1:
      0| Wait: 1 frames
      1| 
=== M202 EV013 后宫石-尼克丝位 ===
  page 0:
      0| Play SE: Heal7
      1| Show Text (no face)
      2| "捡到了幸福之石。"
      3| Change Items: item 81 + 1
      4| Control Self Switch: A = ON
      5| 
  page 1:
      0| Wait: 1 frames
      1| 
=== M202 EV014 后宫石-缇蕾玛位 ===
  page 0:
      0| Play SE: Heal7
      1| Show Text (no face)
      2| "捡到了幸福之石。"
      3| Change Items: item 81 + 1
      4| Control Self Switch: A = ON
      5| 
  page 1:
      0| Wait: 1 frames
      1| 
  page 2:
      0| Wait: 1 frames
      1| 
=== M202 EV015 后宫石-乌菈位 ===
  page 0:
      0| Play SE: Heal7
      1| Show Text (no face)
      2| "捡到了幸福之石。"
      3| Change Items: item 81 + 1
      4| Control Self Switch: A = ON
      5| 
  page 1:
      0| Wait: 1 frames
      1| 
```
