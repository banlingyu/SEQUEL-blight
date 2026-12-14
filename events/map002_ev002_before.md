# Map002 / EV002 / page 0 (before)

```
  0| Set Move Route: event 6
  1| > Transparent ON
  2| Show Text (no face)
  3| "打不开门。"
  4| "似乎被什么机关锁住了。"
  5| Show Balloon Icon: player, balloon 8, wait
  6| Show Balloon Icon: player, balloon 1, wait
  7| Show Text (no face)
  8| "对面有谁在尝试开门！"
  9| Set Move Route: event 1
 10| > Move Lower Right
 11| > Turn Down
 12| Set Move Route: event 3
 13| > Move Lower Left
 14| > Turn Down
 15| Set Move Route: player
 16| > Change Speed (3)
 17| > 1 Step Backward
 18| > 1 Step Backward
 19| > Change Speed (4)
 20| Wait: 30 frames
 21| Play SE: Earth5
 22| Shake Screen: power 1, speed 9, 6 frames
 23| Wait: 60 frames
 24| Play SE: Skill1
 25| Set Move Route: this event
 26| > Direction Fix OFF
 27| > Turn Left
 28| > Wait (3)
 29| > Turn Right
 30| > Wait (3)
 31| > Turn Up
 32| > Through ON
 33| Wait: 30 frames
 34| Play SE: Move
 35| Control Switches: switch 21 = ON
 36| Wait: 60 frames
 37| Set Move Route: event 1
 38| > 1 Step Forward
 39| Show Balloon Icon: event 1, balloon 3, wait
 40| Play BGS: 
 41| Play BGM: Theme1
 42| Show Text (face ラビィ[0])
 43| "\NAME[？？？？]戴亚！"
 44| "侵入成功哟！"
 45| Play SE: Move
 46| Control Switches: switch 22 = ON
 47| Wait: 60 frames
 48| Show Text (face ダイア[0])
 49| "居然用蛮力打开……"
 50| "要是触发了什么陷阱可怎么办啊。"
 51| Set Move Route: event 1
 52| > Turn Up
 53| Show Text (face ラビィ[0])
 54| "\NAME[？？？？]这不是没触发吗？"
 55| Show Text (face ダイア[0])
 56| "是没有啦。"
 57| "但拉比你还是有点太轻率……"
 58| Set Move Route: event 1
 59| > Turn Down
 60| Show Balloon Icon: event 1, balloon 2, wait
 61| Show Text (face ラビィ[0])
 62| "哎呀哎呀？"
 63| "有人在耶。"
 64| Show Text (face ダイア[0])
 65| "听我说完啊。"
 66| Set Move Route: event 3
 67| > Move Down
 68| Set Move Route: event 1
 69| > Move Down
 70| Comment: 
 71| "立ち絵会話"
 72| "　"
 73| Show Picture 1: Talkactor01-5 at (160, 0)
 74| Tint Screen: tone (-68, -68, -68, 0), 10 frames, wait
 75| Move Picture 1: to (160, 0) over 10 frames, wait
 76| Show Text (face ラビィ[0])
 77| "哦哦？"
 78| "戴亚，是男人欸！"
 79| Show Text (face ダイア[0])
 80| "什么？"
 81| "真稀奇啊。"
 82| Show Picture 1: Talkactor01-2 at (160, 0)
 83| Show Text (face ラビィ[0])
 84| "初次见面，我叫做拉比。"
 85| "你的名字是？"
 86| Show Choices: 道出姓名 / 不予回应
 87| When ""
 88|   Show Text (no face)
 89|   "对拉比她们说出了自己的名字。"
 90|   Show Text (face ラビィ[0])
 91|   "你叫\N[21]啊。"
 92|   "诶嘿嘿，请多指教啦。"
 93|   
 94| When ""
 95|   Show Picture 1: Talkactor01-4 at (160, 0)
 96|   Show Text (face ラビィ[0])
 97|   "不肯说吗？"
 98|   "为什么啦。"
 99|   Show Text (face ダイア[0])
100|   "你太自来熟了人家警戒起来了而已。"
101|   Show Picture 1: Talkactor01-3 at (160, 0)
102|   Show Text (face ラビィ[0])
103|   "没事的哦，我不是什么可疑的人哦！"
104|   "安心吧！"
105|   Show Text (no face)
106|   "无可奈何地道出了姓名。"
107|   Show Picture 1: Talkactor01-2 at (160, 0)
108|   Show Text (face ラビィ[0])
109|   "你叫\N[21]啊，请多指教啦！"
110|   
111| End Choices
112| Show Picture 1: Talkactor01-1 at (160, 0)
113| Show Text (face ラビィ[0])
114| "啊…然后……\!"
115| "对了对了，这边只有头的这位是戴亚。"
116| Show Text (face ダイア[0])
117| "说得像顺带一样啊。"
118| "而且什么叫只有头啊。"
119| Show Text (face ラビィ[0])
120| "不是事实嘛。"
121| Show Text (face ダイア[0])
122| "确实是啦。"
123| "嘛啊，总之我是戴亚。"
124| "算是辅助拉比的吧。"
125| Show Text (face ラビィ[0])
126| "我们在为了收集\C[17]玛娜\C[0]而四处探索。"
127| "所以……"
128| Show Picture 1: Talkactor01-3 at (160, 0)
129| Show Text (face ラビィ[0])
130| "……可不能放跑了\N[21]！"
131| "你就一起跟来吧！"
132| Show Text (face ダイア[0])
133| "喂，你这么强硬……"
134| Show Text (face ラビィ[0])
135| "没问题，现在而已，就一会而已！"
136| "总之先一起去镇上吧！"
137| Comment: 
138| "ここまで立ち絵会話"
139| "　"
140| Fadeout Screen
141| Fadeout BGM (1)
142| Erase Picture 1
143| Tint Screen: tone (0, 0, 0, 0), 1 frames, wait
144| Conditional Branch: switch 4 is ON
145|   Change Party Member: add actor 1
146|   
147| Else
148|   Change Party Member: add actor 1 (initialized)
149|   
150| End Branch
151| Change Party Member: remove actor 21
152| Control Switches: switch 1 = ON
153| Control Switches: switch 23 = ON
154| Control Switches: switch 5 = OFF
155| Control Switches: switch 6 = ON
156| Change Menu Access (1)
157| Change Save Access (1)
158| Change Map Name Display (1)
159| Wait: 60 frames
160| Play BGS: Resonance2
161| Fadein Screen
162| Show Text (no face)
163| "接下来暂时会操作拉比。"
164| Call Common Event: 14
165| Play SE: Ice1
166| Show Text (no face)
167| "\C[17]当前目的\C[0]更新了。"
168| "（当前目的可以在菜单画面的\C[17]事件\C[0]中确认）"
169| 
```
