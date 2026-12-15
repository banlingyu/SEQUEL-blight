# Common Event 280 - harem ending (v6)

完整单线结局复用：CE050(拉比) → CE051(乌菈) → CE052(尼克丝) → CE053(缇蕾玛) 的完整结尾段落（多段立绘切换 Talkactor01/02/03/04-*、`主动倾诉心意` 选项、结缘「与XX相思相爱了。」+ s221-224 / v26-29 +20）；5 人路线（s113 ON）额外接：逐渐黑屏 → 对话框「（偽ラビィ把\N[21]叫到了一旁。）」→ 伪拉比 05-2 登场 → CE054(偽ラビィ) 完整段落（含 s225 / v30 +20）→ 收尾。无任何戴亚（ダイア）台词。结束后回到 M206「要保存吗？」。

```
  0| Fadeout Screen
  1| Change Transparency (0)
  2| Change Map Name Display (1)
  3| Transfer Player: map 290 at (10, 8)
  4| Show Picture 1: Talkactor01-2 at (160, 0)
  5| Tint Screen: tone (-68, -68, -68, 0), 10 frames, wait
  6| Move Picture 1: to (160, 0) over 10 frames, wait
  7| Fadein Screen
  8| Show Text (face ラビィ[0])
  9| "哎呀～，虽然发生了很多。"
 10| "最后还是可喜可贺可喜可贺呢。"
 11| Show Text (face ラビィ[0])
 12| "这样就又可以像以前那样开心地寻找玛娜了吗？"
 13| "啊，可是也好想再和大家一起冒险啊。"
 14| "去问问看的话会不会愿意一起来呢。"
 15| Show Text (face ラビィ[0])
 16| "和\N[21]也想继续呆在一起呢。"
 17| "一直呆在一起。"
 18| Show Picture 1: Talkactor01-3 at (160, 0)
 19| Show Text (face ラビィ[0])
 20| "……对了！"
 21| "我们之前约定过的吧。"
 22| "会那么在意\N[21]的原因！"
 23| Show Text (face ラビィ[0])
 24| "呃，那个。"
 25| "啊——……"
 26| Show Text (face ラビィ[0])
 27| "…………"
 28| Show Picture 1: Talkactor01-4 at (160, 0)
 29| Show Text (face ラビィ[0])
 30| "……唔。"
 31| "到了……真要说的时候就紧张起来了。"
 32| Show Choices: 主动倾诉心意
 33| When ""
 34|   
 35| End Choices
 36| Show Text (no face)
 37| "明确地说出了自己喜欢拉比。"
 38| Show Picture 1: Talkactor01-5 at (160, 0)
 39| Show Text (face ラビィ[0])
 40| "嚄？"
 41| "哦……"
 42| Show Text (face ラビィ[0])
 43| "…………"
 44| Show Picture 1: Talkactor01-8 at (160, 0)
 45| Show Text (face ラビィ[0])
 46| "……耶、耶耶？"
 47| "本来是我该说……被抢先了。"
 48| Show Picture 1: Talkactor01-5 at (160, 0)
 49| Show Text (face ラビィ[0])
 50| "诶……\N[21]，喜欢我，吗……？"
 51| "不是恭维而已吗？"
 52| Show Text (face ラビィ[0])
 53| "…………"
 54| Show Picture 1: Talkactor01-2 at (160, 0)
 55| Show Text (face ラビィ[0])
 56| "……这样啊。"
 57| "诶嘿嘿……\!那个。"
 58| Show Picture 1: Talkactor01-8 at (160, 0)
 59| Show Text (face ラビィ[0])
 60| "我也，最喜欢\N[21]了！"
 61| Show Text (no face)
 62| "拉比抱紧了过来。"
 63| "能感受到她的温暖……"
 64| Play SE: Heal7
 65| Show Text (no face)
 66| "与拉比相思相爱了。"
 67| Control Variables: variable 26 += 20
 68| Control Switches: switch 221 = ON
 69| Show Picture 1: Talkactor02-7 at (160, 0)
 70| Show Text (face ウーラ[0])
 71| "呼……还真是发生了好多事啊。"
 72| "还是第一次这么累呢。"
 73| Show Picture 1: Talkactor02-2 at (160, 0)
 74| Show Text (face ウーラ[0])
 75| "不过事情也都处理完了呢。"
 76| "都是多亏有大家努力呢……当然我也是！"
 77| Show Picture 1: Talkactor02-1 at (160, 0)
 78| Show Text (face ウーラ[0])
 79| "说起来之后要怎么办呢？"
 80| "现在的成员都就这样解散了吗？"
 81| "有点寂寞呢……"
 82| Show Text (face ウーラ[0])
 83| "…………"
 84| Show Picture 1: Talkactor02-3 at (160, 0)
 85| Show Text (face ウーラ[0])
 86| "……那个。"
 87| "就算解散了也请偶尔来见见我嘛。"
 88| "我也会尽量空出时间的。"
 89| Show Picture 1: Talkactor02-4 at (160, 0)
 90| Show Text (face ウーラ[0])
 91| "不想和\N[21]……那个，变得疏远起来。"
 92| "想一直……一直在一起更好。"
 93| Show Picture 1: Talkactor02-3 at (160, 0)
 94| Show Text (face ウーラ[0])
 95| "……之前我说了吧，有想告诉你的事情。"
 96| "那个，想现在说出来。"
 97| "所以请好好听好哦。"
 98| Show Text (face ウーラ[0])
 99| "…………"
100| Show Picture 1: Talkactor02-7 at (160, 0)
101| Show Text (face ウーラ[0])
102| "…………"
103| Show Text (no face)
104| "乌菈磨磨蹭蹭的。"
105| "就是一直不说出来。"
106| Show Choices: 主动倾诉心意
107| When ""
108|   
109| End Choices
110| Show Text (no face)
111| "明确地说出了自己喜欢乌菈。"
112| Show Picture 1: Talkactor02-5 at (160, 0)
113| Show Text (face ウーラ[0])
114| "呜欸？"
115| "等、等一下啊！"
116| "是要我先……"
117| Show Text (face ウーラ[0])
118| "…………"
119| Show Picture 1: Talkactor02-1 at (160, 0)
120| Show Text (face ウーラ[0])
121| "……嗯？"
122| "喜欢……我……吗？"
123| Show Picture 1: Talkactor02-4 at (160, 0)
124| Show Text (face ウーラ[0])
125| "我……虽然不太想承认，但确实像小孩一样……"
126| "也配不上\N[21]……一直这么想的……"
127| Show Text (face ウーラ[0])
128| "……可以吗？像我这种人。"
129| "不会后悔吗？"
130| Show Text (face ウーラ[0])
131| "…………"
132| Show Picture 1: Talkactor02-8 at (160, 0)
133| Show Text (face ウーラ[0])
134| "……\N[21]。"
135| "我也喜欢你哦。"
136| "最喜欢了。"
137| Show Text (face ウーラ[0])
138| "请、一直一直在一起吧。"
139| "在我身旁……"
140| Show Text (no face)
141| "乌菈贴近过来。"
142| "能感受到她的温暖……"
143| Play SE: Heal7
144| Show Text (no face)
145| "与乌菈相思相爱了。"
146| Control Variables: variable 27 += 20
147| Control Switches: switch 222 = ON
148| Show Picture 1: Talkactor03-2 at (160, 0)
149| Show Text (face ニクス[0])
150| "\N[21]……默默头。"
151| "我，加油了。"
152| Show Text (face ニクス[0])
153| "出了好多不得了的事情……"
154| "但是，告一段落。"
155| Show Text (face ニクス[0])
156| "我，能被\N[21]找到，太好了。"
157| "拉比、乌菈、缇蕾玛……"
158| "还交到了其他朋友，好开心。"
159| Show Picture 1: Talkactor03-1 at (160, 0)
160| Show Text (face ニクス[0])
161| "……啊。"
162| "呐\N[21]。"
163| Show Text (face ニクス[0])
164| "想继续之前说的……被抓起来的时候说的。"
165| "我需要\N[21]的那件事。"
166| Show Text (face ニクス[0])
167| "…………"
168| Show Picture 1: Talkactor03-6 at (160, 0)
169| Show Text (face ニクス[0])
170| "……\N[21]。"
171| "喜欢。"
172| Show Text (no face)
173| "尼克丝说出了听惯了的话。"
174| "但是感觉却和平时的不太一样。"
175| Show Choices: 主动倾诉心意
176| When ""
177|   
178| End Choices
179| Show Text (no face)
180| "明确地说出了自己喜欢尼克丝。"
181| Show Picture 1: Talkactor03-5 at (160, 0)
182| Show Text (face ニクス[0])
183| "！"
184| Show Text (face ニクス[0])
185| "…………"
186| Show Picture 1: Talkactor03-8 at (160, 0)
187| Show Text (face ニクス[0])
188| "……唔。"
189| "真的……？"
190| "真的喜欢我吗……？"
191| Show Text (face ニクス[0])
192| "…………"
193| Show Picture 1: Talkactor03-7 at (160, 0)
194| Show Text (face ニクス[0])
195| "……但还是。"
196| Show Picture 1: Talkactor03-2 at (160, 0)
197| Show Text (face ニクス[0])
198| "我更喜欢嘛。"
199| "喜欢\N[21]……最喜欢了。"
200| "这份心情不会输给任何人的……"
201| Show Text (face ニクス[0])
202| "……\N[21]。"
203| "啾—。"
204| Show Text (no face)
205| "尼克丝抱了过来。"
206| "能感受到她的温暖……"
207| Play SE: Heal7
208| Show Text (no face)
209| "与尼克丝相思相爱了。"
210| Control Variables: variable 28 += 20
211| Control Switches: switch 223 = ON
212| Show Picture 1: Talkactor04-6 at (160, 0)
213| Show Text (face ティレマ[0])
214| "哈啊，这次的任务真是累人。"
215| "没想到大竞技场的事情会扩大到这么严重的事态。"
216| Show Picture 1: Talkactor04-4 at (160, 0)
217| Show Text (face ティレマ[0])
218| "对军队来说也是，失去了元帅……"
219| "真的是，重大的骚动啊。"
220| "真想请一段时间休假了。"
221| Show Picture 1: Talkactor04-1 at (160, 0)
222| Show Text (face ティレマ[0])
223| "……说起来，\N[21]先生。"
224| "我们换个话题吧。"
225| Show Text (face ティレマ[0])
226| "我之前，有说过吧……我其实是很懦弱的人类。"
227| "但是找到了内心的支柱。"
228| "……我想继续那个话题。"
229| Show Picture 1: Talkactor04-3 at (160, 0)
230| Show Text (face ティレマ[0])
231| "\N[21]先生。"
232| "我……"
233| Show Text (face ティレマ[0])
234| "…………"
235| Show Picture 1: Talkactor04-4 at (160, 0)
236| Show Text (face ティレマ[0])
237| "……哈啊。"
238| "果然……我很懦弱呢。"
239| "连这么简单的一句话都无法传达……"
240| Show Text (face ティレマ[0])
241| "真是十分抱歉，\N[21]先生。"
242| "果然这件事还是等下次再……"
243| Show Choices: 主动倾诉心意
244| When ""
245|   
246| End Choices
247| Show Text (no face)
248| "明确地说出了自己喜欢缇蕾玛。"
249| Show Picture 1: Talkactor04-5 at (160, 0)
250| Show Text (face ティレマ[0])
251| "……诶？"
252| "啊……"
253| Show Text (face ティレマ[0])
254| "…………"
255| Show Picture 1: Talkactor04-6 at (160, 0)
256| Show Text (face ティレマ[0])
257| "……那个。"
258| "能、能作为一个人被如此评价，我很高兴……"
259| Show Text (face ティレマ[0])
260| "…………"
261| Show Text (face ティレマ[0])
262| "……是、是作为异性说的吗？"
263| "那、那个……"
264| Show Picture 1: Talkactor04-7 at (160, 0)
265| Show Text (face ティレマ[0])
266| "……呜呜。"
267| "真的好吗，像我这种人……"
268| "真的配的上你吗……"
269| Show Text (face ティレマ[0])
270| "\N[21]先生……谢谢。"
271| "我也、对你……"
272| Show Text (face ティレマ[0])
273| "……最喜欢了。\!"
274| "呼呼、说出来了呢。"
275| "能夸夸我吗？"
276| Show Text (no face)
277| "缇蕾玛靠了过来。"
278| "能感受到她的温暖……"
279| Play SE: Heal7
280| Show Text (no face)
281| "与缇蕾玛相思相爱了。"
282| Control Variables: variable 29 += 20
283| Control Switches: switch 224 = ON
284| Conditional Branch: switch 113 is ON
285|   Fadeout Screen
286|   Erase Picture 1
287|   Tint Screen: tone (-255, -255, -255, 0), 1 frames, wait
288|   Fadein Screen
289|   Wait: 60 frames
290|   Show Text (no face)
291|   "（偽ラビィ把\N[21]叫到了一旁。）"
292|   Fadeout Screen
293|   Show Picture 1: Talkactor05-2 at (160, 0)
294|   Tint Screen: tone (-68, -68, -68, 0), 1 frames, wait
295|   Wait: 60 frames
296|   Fadein Screen
297|   Show Text (face 偽ラビィ[0])
298|   "\N[21]，辛苦啦—！"
299|   "好像你们遇到了不少事呢。"
300|   Show Text (face 偽ラビィ[0])
301|   "听说\N[21]的特别的力量有大活跃呢。"
302|   "真帅啊。被选之人！　的感觉呢。"
303|   Show Text (face 偽ラビィ[0])
304|   "……和我完全不同呢。"
305|   "和连满足地活着都做不到的我……"
306|   Show Picture 1: Talkactor05-1 at (160, 0)
307|   Show Text (face 偽ラビィ[0])
308|   "\N[21]。"
309|   "今天，能告诉我吗。"
310|   "回答。"
311|   Show Picture 1: Talkactor05-7 at (160, 0)
312|   Show Text (face 偽ラビィ[0])
313|   "啊啊，不用顾虑我勉强自己说什么好话的啦。"
314|   "讨厌的话就说讨厌就好。"
315|   "那样我也会更轻松呢。"
316|   Show Picture 1: Talkactor05-3 at (160, 0)
317|   Show Text (face 偽ラビィ[0])
318|   "……呐，我再问一次哦。"
319|   "我喜欢你。"
320|   "你……"
321|   Show Text (face 偽ラビィ[0])
322|   "……你，对我是什么想法呢？"
323|   Show Choices: 倾诉心意
324|   When ""
325|     
326|   End Choices
327|   Show Text (no face)
328|   "明确地说出了自己喜欢伪拉比。"
329|   Show Picture 1: Talkactor05-5 at (160, 0)
330|   Show Text (face 偽ラビィ[0])
331|   "…………"
332|   Show Picture 1: Talkactor05-6 at (160, 0)
333|   Show Text (face 偽ラビィ[0])
334|   "……\N[21]，有好好在想吗？"
335|   "我，身体又不自由……而且是男人哦？"
336|   Show Picture 1: Talkactor05-7 at (160, 0)
337|   Show Text (face 偽ラビィ[0])
338|   "\N[21]的身边还有很多可爱的女孩子哦。"
339|   "就算这样也要……也要选我吗？"
340|   Show Text (face 偽ラビィ[0])
341|   "…………"
342|   Show Picture 1: Talkactor05-8 at (160, 0)
343|   Show Text (face 偽ラビィ[0])
344|   "……是认真的啊。"
345|   "认真的喜欢我吗。"
346|   Show Picture 1: Talkactor05-2 at (160, 0)
347|   Show Text (face 偽ラビィ[0])
348|   "那，我也不再想多余的事情了。"
349|   "性别什么的，身体什么的，都怎样都好了啦。"
350|   Show Text (face 偽ラビィ[0])
351|   "……最喜欢了！"
352|   Show Text (no face)
353|   "伪拉比抱紧了过来。"
354|   "能感觉到他的温暖……"
355|   Play SE: Heal7
356|   Show Text (no face)
357|   "与伪拉比相思相爱了。"
358|   Control Variables: variable 30 += 20
359|   Control Switches: switch 225 = ON
360| End Branch
361| Fadeout BGM (1)
362| Fadeout Screen
363| Erase Picture 1
364| Change Transparency (1)
365| Tint Screen: tone (-255, -255, -255, 0), 1 frames, wait
366| Fadein Screen
367| Wait: 120 frames
368| 
```
