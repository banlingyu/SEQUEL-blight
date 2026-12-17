# CE11 / CE12 after story-mode edit

## CommonEvent 11 難易度変更 (commands=167)
```
  0| Conditional Branch: variable 6 == 0
  1|   Show Text (no face)
  2|   "请选择游戏难度。"
  3|   "※当前难度：\C[17]普通\C[0]"
  4|   Show Choices: 不变更 / 休闲 / 普通 / 恐怖 if(s[4])
  5|   When ""
  6|     
  7|   When ""
  8|     Control Variables: variable 6 = 1
  9|     Control Switches: switch 3 = ON
 10|     Control Switches: switch 377 = OFF
 11|     Play SE: Decision2
 12|     Show Text (no face)
 13|     "游戏难度设定为\C[17]休闲\C[0]了。"
 14|     
 15|   When ""
 16|     Control Variables: variable 6 = 0
 17|     Control Switches: switch 377 = OFF
 18|     Play SE: Decision2
 19|     Show Text (no face)
 20|     "游戏难度设定为\C[17]普通\C[0]了。"
 21|     
 22|   When ""
 23|     Control Variables: variable 6 = 2
 24|     Play SE: Monster1
 25|     Show Text (no face)
 26|     "\C[2]难度变得恐怖起来……\C[0]"
 27|     
 28|   End Choices
 29|   Show Choices: 剧情
 30|   When ""
 31|     Control Variables: variable 6 = 3
 32|     Control Switches: switch 3 = ON
 33|     Control Switches: switch 377 = OFF
 34|     Play SE: Decision2
 35|     Show Text (no face)
 36|     "游戏难度设定为\C[17]剧情\C[0]了。"
 37|     
 38|   End Choices
 39|   
 40| Else
 41|   Conditional Branch: variable 6 == 1
 42|     Show Text (no face)
 43|     "请选择游戏难度。"
 44|     "※当前难度：\C[17]休闲\C[0]"
 45|     Show Choices: 不变更 / 休闲 / 普通 / 恐怖 if(s[4])
 46|     When ""
 47|       
 48|     When ""
 49|       Control Variables: variable 6 = 1
 50|       Control Switches: switch 3 = ON
 51|       Control Switches: switch 377 = OFF
 52|       Play SE: Decision2
 53|       Show Text (no face)
 54|       "游戏难度设定为\C[17]休闲\C[0]了。"
 55|       
 56|     When ""
 57|       Control Variables: variable 6 = 0
 58|       Control Switches: switch 377 = OFF
 59|       Play SE: Decision2
 60|       Show Text (no face)
 61|       "游戏难度设定为\C[17]普通\C[0]了。"
 62|       
 63|     When ""
 64|       Control Variables: variable 6 = 2
 65|       Play SE: Monster1
 66|       Show Text (no face)
 67|       "\C[2]难度变得恐怖起来……\C[0]"
 68|       
 69|     End Choices
 70|     Show Choices: 剧情
 71|     When ""
 72|       Control Variables: variable 6 = 3
 73|       Control Switches: switch 3 = ON
 74|       Control Switches: switch 377 = OFF
 75|       Play SE: Decision2
 76|       Show Text (no face)
 77|       "游戏难度设定为\C[17]剧情\C[0]了。"
 78|       
 79|     End Choices
 80|     
 81|   Else
 82|     Conditional Branch: variable 6 == 2
 83|       Show Text (no face)
 84|       "请选择游戏难度。"
 85|       "※当前难度：\C[17]恐怖\C[0]"
 86|       Show Choices: 不变更 / 休闲 / 普通 / 恐怖 if(s[4])
 87|       When ""
 88|         
 89|       When ""
 90|         Control Variables: variable 6 = 1
 91|         Control Switches: switch 3 = ON
 92|         Control Switches: switch 377 = OFF
 93|         Play SE: Decision2
 94|         Show Text (no face)
 95|         "游戏难度设定为\C[17]休闲\C[0]了。"
 96|         
 97|       When ""
 98|         Control Variables: variable 6 = 0
 99|         Control Switches: switch 377 = OFF
100|         Play SE: Decision2
101|         Show Text (no face)
102|         "游戏难度设定为\C[17]普通\C[0]了。"
103|         
104|       When ""
105|         Control Variables: variable 6 = 2
106|         Play SE: Monster1
107|         Show Text (no face)
108|         "\C[2]难度变得恐怖起来……\C[0]"
109|         
110|       End Choices
111|       Show Choices: 剧情
112|       When ""
113|         Control Variables: variable 6 = 3
114|         Control Switches: switch 3 = ON
115|         Control Switches: switch 377 = OFF
116|         Play SE: Decision2
117|         Show Text (no face)
118|         "游戏难度设定为\C[17]剧情\C[0]了。"
119|         
120|       End Choices
121|       
122|     Else
123|       Show Text (no face)
124|       "请选择游戏难度。"
125|       "※当前难度：\C[17]剧情\C[0]"
126|       Show Choices: 不变更 / 休闲 / 普通 / 恐怖 if(s[4])
127|       When ""
128|         
129|       When ""
130|         Control Variables: variable 6 = 1
131|         Control Switches: switch 3 = ON
132|         Control Switches: switch 377 = OFF
133|         Play SE: Decision2
134|         Show Text (no face)
135|         "游戏难度设定为\C[17]休闲\C[0]了。"
136|         
137|       When ""
138|         Control Variables: variable 6 = 0
139|         Control Switches: switch 377 = OFF
140|         Play SE: Decision2
141|         Show Text (no face)
142|         "游戏难度设定为\C[17]普通\C[0]了。"
143|         
144|       When ""
145|         Control Variables: variable 6 = 2
146|         Play SE: Monster1
147|         Show Text (no face)
148|         "\C[2]难度变得恐怖起来……\C[0]"
149|         
150|       End Choices
151|       Show Choices: 剧情
152|       When ""
153|         Control Variables: variable 6 = 3
154|         Control Switches: switch 3 = ON
155|         Control Switches: switch 377 = OFF
156|         Play SE: Decision2
157|         Show Text (no face)
158|         "游戏难度设定为\C[17]剧情\C[0]了。"
159|         
160|       End Choices
161|       
162|     End Branch
163|   End Branch
164|   
165| End Branch
166| 
```

## CommonEvent 12 ■初期設定 (commands=132)
```
  0| Play BGM: Theme1
  1| Show Picture 10: setting01 at (0, 0)
  2| Move Picture 10: to (0, 0) over 60 frames, wait
  3| Label: 難易度設定
  4| Show Text (no face)
  5| "请选择游戏难度。"
  6| Show Choices: 关于难易度 / 休闲 / 普通 / 恐怖 if(s[4])
  7| When ""
  8|   Show Text (no face)
  9|   "难易度会影响战斗的难度。"
 10|   "\C[17]休闲是较简单的难度\C[0]、\C[17]普通就是普通的难度\C[0]。"
 11|   Show Text (no face)
 12|   "难度不会影响游戏中发生的事件等等。"
 13|   "\C[17]剧情模式下敌人会变得非常弱，能轻松推进故事。\C[0]"
 14|   "此外，开始游戏后也可再改变游戏难度。"
 15|   Jump to Label: 難易度設定
 16|   
 17| When ""
 18|   Control Variables: variable 6 = 1
 19|   Control Switches: switch 3 = ON
 20|   Play SE: Decision2
 21|   Show Text (no face)
 22|   "游戏难度设定为\C[17]休闲\C[0]了。"
 23|   
 24| When ""
 25|   Control Variables: variable 6 = 0
 26|   Play SE: Decision2
 27|   Show Text (no face)
 28|   "游戏难度设定为\C[17]普通\C[0]了。"
 29|   
 30| When ""
 31|   Call Common Event: 79
 32|   Show Text (no face)
 33|   "\C[2]这个难度非常非常恐怖哦。"
 34|   "真的可以吗？\C[0]"
 35|   Show Choices: 可以 / 还是别了
 36|   When ""
 37|     Control Variables: variable 6 = 2
 38|     Control Switches: switch 377 = ON
 39|     Play SE: Monster1
 40|     Show Text (no face)
 41|     "\C[2]难度变得恐怖起来……\C[0]"
 42|     
 43|   When ""
 44|     Jump to Label: 難易度設定
 45|     
 46|   End Choices
 47|   
 48| End Choices
 49| Show Choices: 剧情
 50| When ""
 51|   Control Variables: variable 6 = 3
 52|   Control Switches: switch 3 = ON
 53|   Control Switches: switch 377 = OFF
 54|   Play SE: Decision2
 55|   Show Text (no face)
 56|   "游戏难度设定为\C[17]剧情\C[0]了。"
 57|   
 58| End Choices
 59| Comment: ▼▼▼▼▼▼▼
 60| "▼見た目設定▼"
 61| "▼▼▼▼▼▼▼"
 62| Label: グラフィック設定
 63| Show Picture 1: setting02 at (0, 160)
 64| Move Picture 1: to (0, 170) over 10 frames, wait
 65| Show Text (no face)
 66| "请设定你的外貌。"
 67| Show Choices: Ａ / Ｂ / Ｃ / Ｄ
 68| When ""
 69|   Play SE: Decision2
 70|   Change Actor Graphic (21, "you", 0, "", 0)
 71|   Control Variables: variable 25 = 1
 72|   
 73| When ""
 74|   Play SE: Decision2
 75|   Change Actor Graphic (21, "you", 1, "", 0)
 76|   Control Variables: variable 25 = 2
 77|   
 78| When ""
 79|   Play SE: Decision2
 80|   Change Actor Graphic (21, "you", 2, "", 0)
 81|   Control Variables: variable 25 = 3
 82|   
 83| When ""
 84|   Play SE: Decision2
 85|   Change Actor Graphic (21, "you", 3, "", 0)
 86|   Control Variables: variable 25 = 4
 87|   
 88| End Choices
 89| Move Picture 1: to (0, 160) over 10 frames, wait
 90| Erase Picture 1
 91| Conditional Branch: variable 21 == 1
 92|   Jump to Label: 設定完了
 93|   
 94| End Branch
 95| Comment: ▼▼▼▼▼▼
 96| "▼名前設定▼"
 97| "▼▼▼▼▼▼"
 98| Label: 名前設定
 99| Show Text (no face)
100| "请设置你的名字。"
101| Conditional Branch: switch 4 is OFF
102|   Change Actor Name (21, "")
103|   
104| End Branch
105| Name Input Processing: actor 21, up to 6 characters
106| Conditional Branch: variable 21 == 1
107|   Jump to Label: 設定完了
108|   
109| End Branch
110| Comment: ▼▼▼▼▼▼
111| "▼設定完了▼"
112| "▼▼▼▼▼▼"
113| Control Variables: variable 21 = 1
114| Label: 設定完了
115| Show Text (no face)
116| "关于你的设定已完成。"
117| Show Choices: 开始游戏 / 重新选择外貌 / 重新选择名字
118| When ""
119|   Control Variables: variable 416 += 1
120|   Play SE: Ice10
121|   Move Picture 10: to (0, 0) over 10 frames, wait
122|   Erase Picture 10
123|   
124| When ""
125|   Jump to Label: グラフィック設定
126|   
127| When ""
128|   Jump to Label: 名前設定
129|   
130| End Choices
131| 
```
