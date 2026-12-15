# Map201 / EV002 - 后宫会合页 v5 (倒过来的凹站位 + 先叫到一旁 + 戴亚先说 + 归队隐藏 s260)

```
=== EV002 page 7 (trigger autorun, priority 1, through False) ===
  0| Control Switches: switch 260 = OFF
  1| Wait: 20 frames
  2| Conditional Branch: switch 113 is ON
  3|   Control Switches: switch 258 = OFF
  4|   Set Move Route: player
  5|   > Move Up
  6|   > Move Up
  7|   > Move Up
  8|   > Move Left
  9|   > Move Left
 10|   > Move Left
 11|   Show Text (no face)
 12|   "（偽ラビィ把\N[21]叫到了一旁。）"
 13|   Fadeout Screen
 14|   Show Picture 1: Talkactor05-2 at (160, 0)
 15|   Tint Screen: tone (-68, -68, -68, 0), 1 frames, wait
 16|   Wait: 60 frames
 17|   Fadein Screen
 18|   Play BGM: Scene3
 19|   Show Text (face 偽ラビィ[0])
 20|   "耶——。"
 21|   Show Text (no face)
 22|   "伪拉比突然出现在了\N[21]面前。"
 23|   Show Choices: 怎么回事 / 戴亚是伪拉比来的吗
 24|   When ""
 25|     Show Text (face 偽ラビィ[0])
 26|     "吓到了？"
 27|     "其实我就是戴亚的真身！"
 28|     Show Text (face 偽ラビィ[0])
 29|     "……什么的是骗你的啦。"
 30|     "我和戴亚的关系的话，稍稍有些复杂呢。"
 31|     
 32|   When ""
 33|     Show Text (face 偽ラビィ[0])
 34|     "嗯……有点不对吧。"
 35|     "戴亚是戴亚，我是我哟。"
 36|     "完全是不一样的存在。"
 37|     
 38|   End Choices
 39|   Show Picture 1: Talkactor05-1 at (160, 0)
 40|   Show Text (face 偽ラビィ[0])
 41|   "那个啊，\N[21]。"
 42|   "我的身体里，几乎没有玛娜的呢——"
 43|   "也就是半生半死的状态吧。"
 44|   Show Text (face 偽ラビィ[0])
 45|   "要问原因的话，"
 46|   "那是因为我的生命被用作戴亚的动力了。"
 47|   "戴亚在动的时候，我就动不了了。"
 48|   "反过来也是一样的。"
 49|   Show Text (face 偽ラビィ[0])
 50|   "将能生成玛娜的人类"
 51|   "作为机械的动力使用。"
 52|   "我啊，以前就是被当作这种实验的材料的呢。"
 53|   Show Picture 1: Talkactor05-7 at (160, 0)
 54|   Show Text (face 偽ラビィ[0])
 55|   "不过实验失败掉了。"
 56|   "可能是因为用了人类的玛娜吧，"
 57|   "以我作为动力源的机械们，都一点不像机械……"
 58|   Show Text (face 偽ラビィ[0])
 59|   "……就像有自我意识的戴亚那样呢。"
 60|   "也就是说，它们并不会服从于人类呢。"
 61|   "所以含我在内的实验材料就全部被废弃掉了。"
 62|   Show Text (face 偽ラビィ[0])
 63|   "而其中，只有我和戴亚勉强活了下来。"
 64|   "不过也已经到了极限，都无法动弹了呢……"
 65|   "然后就是那时，拉比意外出现了。"
 66|   Show Text (face 偽ラビィ[0])
 67|   "那时我决定要以戴亚优先。"
 68|   "那时有些自暴自弃了呢，觉得自己这种人得救也没用呀。"
 69|   "所以当时的我，在拉比看来应该是已经死掉了的呢。"
 70|   Show Picture 1: Talkactor05-1 at (160, 0)
 71|   Show Text (face 偽ラビィ[0])
 72|   "但是，拉比连同我也一起救了——我马上就逃走了。"
 73|   "因为，戴亚才是有用的那一个嘛。"
 74|   Show Text (face 偽ラビィ[0])
 75|   "我那时的想法可没错哦。"
 76|   "实际上戴亚至今都一直是拉比的好搭档呢。"
 77|   "所以我也只要能维持戴亚的能源就好。"
 78|   Show Picture 1: Talkactor05-7 at (160, 0)
 79|   Show Text (face 偽ラビィ[0])
 80|   "只是，戴亚好像倒并不这么想呢。"
 81|   "虽然他也尊重了我的意志，一言不发地"
 82|   "和拉比一起走了……"
 83|   Show Text (face 偽ラビィ[0])
 84|   "但只要拉比在家，安全的时候他就会停止自己的机能，"
 85|   "让我也能够复苏过来。"
 86|   "明明只是机械……还这么顾虑我。"
 87|   Show Picture 1: Talkactor05-2 at (160, 0)
 88|   Show Text (face 偽ラビィ[0])
 89|   "……突然和你说这些，吓到了吗？"
 90|   "但…我果然还是希望你知道呢。"
 91|   "我啊……就只是这样的残次品呀。"
 92|   Show Text (face 偽ラビィ[0])
 93|   "呼呼……对我失望了吗。"
 94|   "不过这样倒也是没办法的呢……"
 95|   Show Choices: 能更了解伪拉比很开心 / 抱紧他
 96|   When ""
 97|     Show Picture 1: Talkactor05-5 at (160, 0)
 98|     Show Text (face 偽ラビィ[0])
 99|     "诶……？"
100|     Show Text (face 偽ラビィ[0])
101|     "…………"
102|     Show Picture 1: Talkactor05-2 at (160, 0)
103|     Show Text (face 偽ラビィ[0])
104|     "……你啊，真是的。"
105|     "为什么那么老好人了啦。"
106|     Show Text (face 偽ラビィ[0])
107|     "你这么说的话，我也……会想活下去的啊。"
108|     "会不甘愿只当戴亚的能量来源的啊。"
109|     Show Text (face 偽ラビィ[0])
110|     "\N[21]。"
111|     "那个答复……下次见面时告诉我吧。"
112|     "那时就可以决定一切了呢。"
113|     Show Text (face 偽ラビィ[0])
114|     "我，会等着你的呢。"
115|     
116|   When ""
117|     Show Picture 1: Talkactor05-5 at (160, 0)
118|     Show Text (face 偽ラビィ[0])
119|     "啊……"
120|     Show Picture 1: Talkactor05-8 at (160, 0)
121|     Show Text (face 偽ラビィ[0])
122|     "\N[21]……不行的啦。"
123|     "被这样对待的话，我会……想要活下去的呀。"
124|     "会不甘愿只当戴亚的能量来源的啊。"
125|     Show Picture 1: Talkactor05-2 at (160, 0)
126|     Show Text (face 偽ラビィ[0])
127|     "……那个啊。"
128|     "回应，等下次见面时告诉我吧"
129|     "那样就双方都能下定决心了呢……"
130|     
131|   End Choices
132|   Fadeout BGM (1)
133|   Fadeout Screen
134|   Erase Picture 1
135|   Tint Screen: tone (0, 0, 0, 0), 1 frames, wait
136|   Wait: 60 frames
137|   Fadein Screen
138|   Set Move Route: player
139|   > Move Right
140|   > Move Right
141|   > Move Right
142|   > Move Up
143|   > Move Up
144|   > Move Up
145|   > Move Up
146|   Show Text (face ダイア[0])
147|   "……结束了吗。"
148|   "那家伙是个奇怪的家伙，取向也是。"
149|   "不过，是个好家伙啊……是应该获得幸福的存在。"
150|   Show Text (face ダイア[0])
151|   "……就拜托你了。"
152| Else
153|   Control Switches: switch 258 = ON
154|   Set Move Route: player
155|   > Move Up
156|   > Move Up
157|   > Move Up
158|   > Move Up
159|   > Move Up
160|   > Move Up
161|   > Move Up
162| End Branch
163| Show Picture 1: Talkactor01-5 at (160, 0)
164| Tint Screen: tone (-68, -68, -68, 0), 10 frames, wait
165| Move Picture 1: to (160, 0) over 10 frames
166| Play BGM: Theme1
167| Show Text (face ラビィ[0])
168| "啊，\N[21]！"
169| "太好了，你没事啊……！"
170| Show Picture 1: Talkactor01-6 at (160, 0)
171| Show Text (face ラビィ[0])
172| "这前面的门踢都踢不开，"
173| "\N[21]来的那扇门也打不开……"
174| "完全是被封死在这里面来着呢。"
175| Show Picture 1: Talkactor01-2 at (160, 0)
176| Show Text (face ラビィ[0])
177| "……\N[21]，我啊。"
178| "我从最初遇到你以来，就一直……"
179| "……就一直很在意你呢。"
180| Show Text (face ラビィ[0])
181| "……诶嘿嘿。"
182| "真正的原因，等我们出去再告诉你！"
183| Show Picture 1: Talkactor02-5 at (160, 0)
184| Show Text (face ウーラ[0])
185| "啊，\N[21]！你没事啊！"
186| Show Picture 1: Talkactor02-1 at (160, 0)
187| Show Text (face ウーラ[0])
188| "这前面的门也不知是锁住了还是坏掉了，"
189| "怎么样都打不开。"
190| "……\N[21]来的门也打不开哟。"
191| Show Picture 1: Talkactor02-2 at (160, 0)
192| Show Text (face ウーラ[0])
193| "实际上有来所以帮大忙了呢。\!"
194| "……我遇到麻烦的时候，"
195| "\N[21]总是会来帮助我呢。"
196| Show Picture 1: Talkactor02-3 at (160, 0)
197| Show Text (face ウーラ[0])
198| "……那个！"
199| "平安出去之后，能两个人稍微聊一聊吗。"
200| "有些……想告诉你的事情。"
201| Show Text (face ウーラ[0])
202| "现、现在说不出口的啦。"
203| "现在就专心想办法逃出这里吧！"
204| Show Picture 1: Talkactor03-5 at (160, 0)
205| Show Text (face ニクス[0])
206| "\N[21]……！你没事……太好了。"
207| Show Picture 1: Talkactor03-7 at (160, 0)
208| Show Text (face ニクス[0])
209| "这个门打不开……"
210| "\N[21]来的门也打不开。"
211| "我还以为……要被一直关在这里了呢。"
212| Show Picture 1: Talkactor03-2 at (160, 0)
213| Show Text (face ニクス[0])
214| "但是，\N[21]来了。"
215| "来找到我了……"
216| Show Text (face ニクス[0])
217| "……一直都是这样。"
218| "\N[21]愿意和我在一起。"
219| "有需要我……"
220| Show Picture 1: Talkactor03-3 at (160, 0)
221| Show Text (face ニクス[0])
222| "……我也需要\N[21]。"
223| "一直一直都需要。"
224| "所以，那个……"
225| Show Picture 1: Talkactor03-6 at (160, 0)
226| Show Text (face ニクス[0])
227| "……嗯嗯。"
228| "后续等下次再说……"
229| "现在就早点出去吧。"
230| Show Picture 1: Talkactor04-5 at (160, 0)
231| Show Text (face ティレマ[0])
232| "\N[21]先生！你没事啊，真是太好了……！"
233| Show Picture 1: Talkactor04-1 at (160, 0)
234| Show Text (face ティレマ[0])
235| "就我个人来说情况倒确实是变好了就是了呢。"
236| "刚才那种被关在这里的处境……"
237| "很让人……不安呢。"
238| Show Picture 1: Talkactor04-4 at (160, 0)
239| Show Text (face ティレマ[0])
240| "……是啊，很不安啊。"
241| "\N[21]先生，我是……我是、很懦弱的人类来的。"
242| "是军中不该有的胆小鬼来的。"
243| Show Text (face ティレマ[0])
244| "所以才会，为了能变成大家能够依赖的人……"
245| "一直欺骗着自己活了过来。"
246| "还自以为已经变强了。"
247| Show Picture 1: Talkactor04-2 at (160, 0)
248| Show Text (face ティレマ[0])
249| "……但是。"
250| "最近，似乎我也终于找到属于自己的内心支柱了。"
251| "现在看到你的脸，听到你的声音，才终于发现了。"
252| Show Text (face ティレマ[0])
253| "好了，\N[21]先生。"
254| "我们出去这里吧。"
255| Fadeout BGM (1)
256| Fadeout Screen
257| Erase Picture 1
258| Tint Screen: tone (0, 0, 0, 0), 1 frames, wait
259| Wait: 60 frames
260| Control Self Switch: A = ON
261| Control Switches: switch 260 = ON
262| Fadein Screen
263| Play SE: Key
264| Wait: 30 frames
265| Show Balloon Icon: player, balloon 2, wait
266| Show Text (face ラビィ[0])
267| "唔？"
268| "刚才是不是有开锁一样的声音？"
269| "是不是可以继续前进了呢？"
270| 
=== EV002 page 8 (trigger action button, priority 0, through False) ===
  0| Wait: 1 frames
  1| 
=== EV004 后宫站位-拉比 @(14,6) page0 trig=action button prio=1 through=True gfx=Actordot1 idx0 dir2 cond sw1=109 sw2=110 cmds=2 ===
=== EV004 后宫站位-拉比 @(14,6) page1 trig=action button prio=0 through=False gfx= idx0 dir2 cond sw1=260 sw2=- cmds=2 ===
=== EV005 后宫站位-乌菈 @(13,6) page0 trig=action button prio=1 through=True gfx=Actordot1 idx1 dir2 cond sw1=109 sw2=110 cmds=2 ===
=== EV005 后宫站位-乌菈 @(13,6) page1 trig=action button prio=0 through=False gfx= idx0 dir2 cond sw1=260 sw2=- cmds=2 ===
=== EV006 后宫站位-尼克丝 @(15,6) page0 trig=action button prio=1 through=True gfx=Actordot1 idx2 dir2 cond sw1=109 sw2=110 cmds=2 ===
=== EV006 后宫站位-尼克丝 @(15,6) page1 trig=action button prio=0 through=False gfx= idx0 dir2 cond sw1=260 sw2=- cmds=2 ===
=== EV007 后宫站位-缇蕾玛 @(13,7) page0 trig=action button prio=1 through=True gfx=Actordot1 idx3 dir6 cond sw1=109 sw2=110 cmds=2 ===
=== EV007 后宫站位-缇蕾玛 @(13,7) page1 trig=action button prio=0 through=False gfx= idx0 dir2 cond sw1=260 sw2=- cmds=2 ===
=== EV008 后宫站位-戴亚 @(15,7) page0 trig=action button prio=1 through=True gfx=Actordot1 idx4 dir4 cond sw1=109 sw2=113 cmds=2 ===
=== EV008 后宫站位-戴亚 @(15,7) page1 trig=action button prio=0 through=False gfx= idx0 dir2 cond sw1=260 sw2=- cmds=2 ===
```
