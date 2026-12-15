# Map202 / EV002 page7 - 后宫地牢页 v5 (开门流程 + 幸福之石按角色位置：5人4颗/4人3颗 + 闪光动画)

```
=== EV002 page 7 (trigger player touch, priority 0) ===
  0| Conditional Branch: switch 113 is OFF
  1|   Control Switches: switch 258 = ON
  2|   Set Move Route: player
  3|   > Turn Up
  4|   Show Balloon Icon: player, balloon 1, wait
  5|   Set Move Route: player
  6|   > Move Down
  7|   > Move Down
  8|   Show Balloon Icon: player, balloon 8, wait
  9|   Show Text (no face)
 10|   "戴亚还被关在里面的牢房里。"
 11|   "入口的门似乎可以从外面打开。"
 12|   Play SE: Open3
 13|   Control Variables: variable 213 += 1
 14|   Wait: 30 frames
 15|   Set Move Route: player
 16|   > Move Up
 17|   > Move Up
 18|   Play SE: Open3
 19|   Control Variables: variable 213 += 1
 20|   Show Balloon Icon: event 6, balloon 1
 21|   Set Move Route: event 6
 22|   > Turn Down
 23|   Wait: 60 frames
 24|   Set Move Route: event 6
 25|   > Move Left
 26|   > Move Down
 27|   Fadeout Screen
 28|   Set Move Route: player
 29|   > Turn Down
 30|   Control Variables: variable 213 += 1
 31|   Call Common Event: 19
 32|   Call Common Event: 42
 33|   Control Switches: switch 2 = OFF
 34|   Change Items: item 72 - 1
 35|   Control Switches: switch 2 = ON
 36|   Wait: 60 frames
 37|   Fadein Screen
 38|   Show Balloon Icon: player, balloon 3, wait
 39|   Show Text (face ダイア[0])
 40|   "……哦，来得正好。"
 41|   Show Text (face ダイア[0])
 42|   "门开了？看样子，是时候出发了。"
 43|   Show Text (face ラビィ[0])
 44|   "太好了……这下大家真的都到齐了呢！"
 45|   Show Text (face ティレマ[0])
 46|   "能像这样一起走下去……真是太好了。"
 47|   Show Text (face ウーラ[0])
 48|   "嗯！无论发生什么，我们都一起面对吧！"
 49|   Show Text (face ニクス[0])
 50|   "……这样就好。"
 51|   Fadeout Screen
 52|   Wait: 60 frames
 53|   Control Self Switch: A = ON
 54|   Fadein Screen
 55|   Play SE: Ice1
 56|   Show Text (no face)
 57|   "【情报】"
 58|   "菜单可以显示，"
 59|   "也可以进行保存了。"
 60|   Play SE: Ice1
 61|   Show Text (no face)
 62|   "\C[17]当前目的\C[0]更新了。"
 63|   Control Variables: variable 1 += 1
 64| Else
 65|   Control Switches: switch 258 = OFF
 66|   Set Move Route: player
 67|   > Turn Up
 68|   Show Balloon Icon: player, balloon 1, wait
 69|   Set Move Route: player
 70|   > Move Down
 71|   > Move Down
 72|   Show Balloon Icon: player, balloon 8, wait
 73|   Show Text (no face)
 74|   "牢房的门……可以从这边解开。"
 75|   "先把这前面的门打开吧。"
 76|   Play SE: Open3
 77|   Control Variables: variable 213 += 1
 78|   Wait: 40 frames
 79|   Set Move Route: player
 80|   > Move Up
 81|   > Move Up
 82|   Play SE: Open3
 83|   Control Variables: variable 213 += 1
 84|   Wait: 40 frames
 85|   Fadeout Screen
 86|   Set Move Route: player
 87|   > Turn Down
 88|   Control Variables: variable 213 += 1
 89|   Call Common Event: 19
 90|   Call Common Event: 42
 91|   Control Switches: switch 2 = OFF
 92|   Change Items: item 72 - 1
 93|   Control Switches: switch 2 = ON
 94|   Wait: 60 frames
 95|   Control Self Switch: A = ON
 96|   Fadein Screen
 97|   Play SE: Ice1
 98|   Show Text (no face)
 99|   "【情报】"
100|   "菜单可以显示，"
101|   "也可以进行保存了。"
102|   Play SE: Ice1
103|   Show Text (no face)
104|   "\C[17]当前目的\C[0]更新了。"
105|   Control Variables: variable 1 += 1
106| End Branch
107| 
=== EV002 page 8 (trigger action button, priority 0) ===
  0| Wait: 1 frames
  1| 
=== EV003 EV003 @(15,19) page0 trig=action button prio=1 gfx=!Other3 idx6 dir2 pattern0 step_anime=False dir_fix=True cond sw1=- sw2=- var=->=- self=- ===
=== EV003 EV003 @(15,19) page1 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=213>=2 self=- ===
=== EV004 EV004 @(15,23) page0 trig=action button prio=1 gfx=!Other3 idx6 dir2 pattern0 step_anime=False dir_fix=True cond sw1=- sw2=- var=->=- self=- ===
=== EV004 EV004 @(15,23) page1 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=213>=1 self=- ===
=== EV005 ラビィ @(14,15) page0 trig=action button prio=1 gfx=Actordot1 idx0 dir6 pattern1 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=- ===
=== EV005 ラビィ @(14,15) page1 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=109 sw2=- var=->=- self=- ===
=== EV005 ラビィ @(14,15) page2 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=213>=3 self=- ===
=== EV006 ダイア @(16,15) page0 trig=action button prio=1 gfx=Actordot1 idx4 dir4 pattern1 step_anime=True dir_fix=False cond sw1=- sw2=- var=->=- self=- ===
=== EV006 ダイア @(16,15) page1 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=113 sw2=- var=->=- self=- ===
=== EV006 ダイア @(16,15) page2 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=213>=3 self=- ===
=== EV007 ニクス @(11,24) page0 trig=action button prio=1 gfx=Actordot1 idx2 dir2 pattern1 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=- ===
=== EV007 ニクス @(11,24) page1 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=111 sw2=- var=->=- self=- ===
=== EV007 ニクス @(11,24) page2 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=213>=3 self=- ===
=== EV008 ティレマ @(14,26) page0 trig=action button prio=1 gfx=Actordot1 idx3 dir4 pattern1 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=- ===
=== EV008 ティレマ @(14,26) page1 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=112 sw2=- var=->=- self=- ===
=== EV008 ティレマ @(14,26) page2 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=213>=3 self=- ===
=== EV009 ウーラ @(10,25) page0 trig=action button prio=1 gfx=Actordot1 idx1 dir6 pattern1 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=- ===
=== EV009 ウーラ @(10,25) page1 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=110 sw2=- var=->=- self=- ===
=== EV009 ウーラ @(10,25) page2 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=213>=3 self=- ===
=== EV010 EV010 @(14,1) page0 trig=player touch prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=- ===
=== EV012 后宫石-戴亚位 @(16,15) page0 trig=player touch prio=0 gfx=!$_sparkle idx0 dir2 pattern1 step_anime=True dir_fix=True cond sw1=109 sw2=110 var=->=- self=- ===
=== EV012 后宫石-戴亚位 @(16,15) page1 trig=player touch prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=A ===
=== EV012 后宫石-戴亚位 @(16,15) page2 trig=action button prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=258 sw2=- var=->=- self=- ===
=== EV013 后宫石-尼克丝位 @(11,24) page0 trig=player touch prio=0 gfx=!$_sparkle idx0 dir2 pattern1 step_anime=True dir_fix=True cond sw1=109 sw2=110 var=->=- self=- ===
=== EV013 后宫石-尼克丝位 @(11,24) page1 trig=player touch prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=A ===
=== EV014 后宫石-缇蕾玛位 @(14,26) page0 trig=player touch prio=0 gfx=!$_sparkle idx0 dir2 pattern1 step_anime=True dir_fix=True cond sw1=109 sw2=110 var=->=- self=- ===
=== EV014 后宫石-缇蕾玛位 @(14,26) page1 trig=player touch prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=A ===
=== EV015 后宫石-乌菈位 @(10,25) page0 trig=player touch prio=0 gfx=!$_sparkle idx0 dir2 pattern1 step_anime=True dir_fix=True cond sw1=109 sw2=110 var=->=- self=- ===
=== EV015 后宫石-乌菈位 @(10,25) page1 trig=player touch prio=0 gfx= idx0 dir2 pattern0 step_anime=False dir_fix=False cond sw1=- sw2=- var=->=- self=A ===
```
