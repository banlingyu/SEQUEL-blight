# Map200 / EV002 / page 0 — after harem menu edit

```
  0| Show Text (no face)
  1| "门上上了锁，"
  2| "但好像从这边可以很容易就解开。"
  3| Play SE: Key
  4| Wait: 30 frames
  5| Show Text (no face)
  6| "解除了门锁。"
  7| Show Balloon Icon: player, balloon 2, wait
  8| Label: 選択
  9| Show Text (no face)
 10| "门对面似乎有谁在……"
 11| Show Choices: 是拉比在 if(v[26] >= 50) / 是乌菈在 if(v[27] >= 50) / 是尼克丝在 if(v[28] >= 50) / 是缇蕾玛在 if(v[29] >= 50)
 12| When ""
 13|   Call Common Event: 79
 14|   Show Text (no face)
 15|   "你确定门对面的是拉比吗？"
 16|   "\C[2]※这是很重要的选项。\C[0]"
 17|   Show Choices: 确定是拉比 if(v[153] >= 2000) / 仔细一看发现搞错了
 18|   When ""
 19|     Control Switches: switch 109 = ON
 20|     Show Text (no face)
 21|     "拉比在门对面。"
 22|     "去会合吧。"
 23|     
 24|   When ""
 25|     Jump to Label: 選択
 26|     
 27|   End Choices
 28|   
 29| When ""
 30|   Call Common Event: 79
 31|   Show Text (no face)
 32|   "你确定门对面的是乌菈吗？"
 33|   "\C[2]※这是很重要的选项。\C[0]"
 34|   Show Choices: 确定是乌菈 if(v[154] >= 2000) / 仔细一看发现搞错了
 35|   When ""
 36|     Control Switches: switch 110 = ON
 37|     Show Text (no face)
 38|     "乌菈在门对面。"
 39|     "去会合吧。"
 40|     
 41|   When ""
 42|     Jump to Label: 選択
 43|     
 44|   End Choices
 45|   
 46| When ""
 47|   Call Common Event: 79
 48|   Show Text (no face)
 49|   "你确定门对面的是尼克丝吗？"
 50|   "\C[2]※这是很重要的选项。\C[0]"
 51|   Show Choices: 确定是尼克丝 if(v[155] >= 2000) / 仔细一看发现搞错了
 52|   When ""
 53|     Control Switches: switch 111 = ON
 54|     Show Text (no face)
 55|     "尼克丝在门对面。"
 56|     "去会合吧。"
 57|     
 58|   When ""
 59|     Jump to Label: 選択
 60|     
 61|   End Choices
 62|   
 63| When ""
 64|   Call Common Event: 79
 65|   Show Text (no face)
 66|   "你确定门对面的是缇蕾玛吗？"
 67|   "\C[2]※这是很重要的选项。\C[0]"
 68|   Show Choices: 确定是缇蕾玛 if(v[156] >= 2000) / 仔细一看发现搞错了
 69|   When ""
 70|     Control Switches: switch 112 = ON
 71|     Show Text (no face)
 72|     "缇蕾玛在门对面。"
 73|     "去会合吧。"
 74|     
 75|   When ""
 76|     Jump to Label: 選択
 77|     
 78|   End Choices
 79|   
 80| End Choices
 81| Show Choices: 是戴亚在 if(v[281] >= 5) / 是错觉，没有人在 / 好像不止一个人 if(v[153] >= 2000 && v[154] >= 2000 && v[155] >= 2000 && v[156] >= 2000)
 82| When ""
 83|   Call Common Event: 79
 84|   Show Text (no face)
 85|   "你确定门对面的是戴亚吗？"
 86|   "\C[2]※这是很重要的选项。\C[0]"
 87|   Show Choices: 确定是戴亚 if(v[157] >= 2000) / 仔细一看发现搞错了
 88|   When ""
 89|     Control Switches: switch 113 = ON
 90|     Show Text (no face)
 91|     "戴亚在门对面。"
 92|     "去会合吧。"
 93|     
 94|   When ""
 95|     Jump to Label: 選択
 96|     
 97|   End Choices
 98|   
 99| When ""
100|   Call Common Event: 79
101|   Show Text (no face)
102|   "你确定门对面没有人在吗？"
103|   "\C[2]※这是很重要的选项。\C[0]"
104|   Show Choices: 没有人在 / 仔细一看发现搞错了
105|   When ""
106|     Control Switches: switch 114 = ON
107|     Show Text (no face)
108|     "门对面一个人都没有。"
109|     "……但也没有其他路。继续前进吧。"
110|     
111|   When ""
112|     Jump to Label: 選択
113|     
114|   End Choices
115|   
116| When ""
117| Conditional Branch: variable 157 >= 2000
118|   Show Choices: 四个人（不含戴亚） / 五个人（含戴亚）
119|   When "四个人（不含戴亚）"
120|     Show Choices: 确认是四个人 / 好像不是
121|     When "确认是四个人"
122|       Control Switches: switches 109..112 = ON
123|       Show Text (no face)
124|       "大家都在门对面。"
125|       "去会合吧。"
126|     When "好像不是"
127|       Jump to Label: 選択
128|     End Choices
129|   When "五个人（含戴亚）"
130|     Show Choices: 确认是五个人 / 好像不是
131|     When "确认是五个人"
132|       Control Switches: switches 109..113 = ON
133|       Show Text (no face)
134|       "大家都在门对面。"
135|       "去会合吧。"
136|     When "好像不是"
137|       Jump to Label: 選択
138|     End Choices
139|   End Choices
140| Else
141|   Show Choices: 确认是四个人 / 好像不是
142|   When "确认是四个人"
143|     Control Switches: switches 109..112 = ON
144|     Show Text (no face)
145|     "大家都在门对面。"
146|     "去会合吧。"
147|   When "好像不是"
148|     Jump to Label: 選択
149|   End Choices
150| End Branch
151| End Choices
152| Control Self Switch: A = ON
153| Play SE: Skill1
154| Set Move Route: this event
155| > Turn Left
156| > Wait (3)
157| > Turn Right
158| > Wait (3)
159| > Turn Up
160| > Through ON
161| Set Move Route: player
162| > 1 Step Forward
163| Change Map Name Display (1)
164| Play SE: Move
165| Transfer Player: map 201 at (14, 14)
166| 
167| 
```
