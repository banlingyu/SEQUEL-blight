# Common Event 280 - harem ending (v7)

四女主结局改为**群像交错**：不再四段单线独白拼接，而是四人在同一场闲聊里互相插嘴、起哄、安慰、接话；各自的单线内核台词、人设口吻、立绘表情切换（Talkactor01/02/03/04-*）全部保留；四次 `主动倾诉心意` 选项、四次结缘旁白「与XX相思相爱了。」+ `s221-224 ON` / `v26-29 +20` 保留；结尾加四人和乐收束。五人路线（s113 ON）在四女主段后逐渐黑屏 → 对话框「（伪拉比把\N[21]叫到了一旁。）」（已译名）→ Talkactor05-2 登场 → CE054 伪拉比完整单线结局段（含 `s225 ON` / `v30 +20`）→ 收尾。无任何戴亚（ダイア）台词。结束后回到 M206「要保存吗？」。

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
 15| Show Picture 1: Talkactor02-7 at (160, 0)
 16| Show Text (face ウーラ[0])
 17| "呼……还真是发生了好多事啊。"
 18| "还是第一次这么累呢。"
 19| Show Picture 1: Talkactor02-2 at (160, 0)
 20| Show Text (face ウーラ[0])
 21| "不过事情也都处理完了呢。"
 22| "都是多亏有大家努力呢……当然我也是！"
 23| Show Picture 1: Talkactor01-8 at (160, 0)
 24| Show Text (face ラビィ[0])
 25| "诶嘿嘿，乌菈嘴上这么说，其实很开心吧？"
 26| Show Picture 1: Talkactor02-5 at (160, 0)
 27| Show Text (face ウーラ[0])
 28| "呜欸？！才、才没有那种事！"
 29| Show Picture 1: Talkactor02-1 at (160, 0)
 30| Show Text (face ウーラ[0])
 31| "……说起来，之后要怎么办呢？"
 32| "现在的成员都就这样解散了吗？"
 33| "有点寂寞呢……"
 34| Show Picture 1: Talkactor03-2 at (160, 0)
 35| Show Text (face ニクス[0])
 36| "\N[21]……默默头。"
 37| "我，加油了。"
 38| "出了好多不得了的事情……但是，告一段落。"
 39| Show Text (face ニクス[0])
 40| "我，能被\N[21]找到，太好了。"
 41| "拉比、乌菈、缇蕾玛……"
 42| "还交到了其他朋友，好开心。"
 43| Show Picture 1: Talkactor04-6 at (160, 0)
 44| Show Text (face ティレマ[0])
 45| "哈啊，这次的任务真是累人。"
 46| "没想到大竞技场的事情会扩大到这么严重的事态。"
 47| Show Picture 1: Talkactor04-4 at (160, 0)
 48| Show Text (face ティレマ[0])
 49| "对军队来说也是，失去了元帅……"
 50| "真的是，重大的骚动啊。"
 51| "真想请一段时间休假了。"
 52| Show Picture 1: Talkactor01-2 at (160, 0)
 53| Show Text (face ラビィ[0])
 54| "那～休假的时候，大家一起出去玩吧！"
 55| Show Picture 1: Talkactor02-1 at (160, 0)
 56| Show Text (face ウーラ[0])
 57| "……我说啊。现在在说的不是解散的事吗？"
 58| "怎么就变成去玩了。"
 59| Show Picture 1: Talkactor03-1 at (160, 0)
 60| Show Text (face ニクス[0])
 61| "……解散。不要。"
 62| "想一直……在一起。"
 63| Show Picture 1: Talkactor04-1 at (160, 0)
 64| Show Text (face ティレマ[0])
 65| "……呼呼。看来大家想的事情，"
 66| "其实都一样呢。"
 67| Show Picture 1: Talkactor02-3 at (160, 0)
 68| Show Text (face ウーラ[0])
 69| "……那个。"
 70| "就算解散了也请偶尔来见见我嘛。"
 71| "我也会尽量空出时间的。"
 72| Show Picture 1: Talkactor02-4 at (160, 0)
 73| Show Text (face ウーラ[0])
 74| "不想和\N[21]……那个，变得疏远起来。"
 75| "想一直……一直在一起更好。"
 76| Show Picture 1: Talkactor01-2 at (160, 0)
 77| Show Text (face ラビィ[0])
 78| "……而且，我也和\N[21]想继续呆在一起呢。"
 79| "一直呆在一起。"
 80| Show Picture 1: Talkactor01-8 at (160, 0)
 81| Show Text (face ラビィ[0])
 82| "乌菈真是的～，直接说「不想分开」不就好了嘛！"
 83| Show Picture 1: Talkactor02-5 at (160, 0)
 84| Show Text (face ウーラ[0])
 85| "吵、吵死了！我、我是在说你们啦！"
 86| "……真是的。"
 87| Show Picture 1: Talkactor04-1 at (160, 0)
 88| Show Text (face ティレマ[0])
 89| "呵呵……看来，暂时是解散不了了呢。"
 90| Show Picture 1: Talkactor01-3 at (160, 0)
 91| Show Text (face ラビィ[0])
 92| "……对了！"
 93| "我们之前约定过的吧。"
 94| "会那么在意\N[21]的原因！"
 95| Show Picture 1: Talkactor02-1 at (160, 0)
 96| Show Text (face ウーラ[0])
 97| "……约、约定？什么约定？"
 98| Show Picture 1: Talkactor03-1 at (160, 0)
 99| Show Text (face ニクス[0])
100| "……在意。\N[21]的事。"
101| Show Picture 1: Talkactor04-1 at (160, 0)
102| Show Text (face ティレマ[0])
103| "……看来，大家都有话想对\N[21]先生说呢。"
104| Show Picture 1: Talkactor01-3 at (160, 0)
105| Show Text (face ラビィ[0])
106| "呃，那个。"
107| "啊——……"
108| Show Text (face ラビィ[0])
109| "…………"
110| Show Picture 1: Talkactor02-3 at (160, 0)
111| Show Text (face ウーラ[0])
112| "……其实，我也一样。"
113| "之前我说了吧，有想告诉你的事情。"
114| "那个，想现在说出来。所以请好好听好哦。"
115| Show Picture 1: Talkactor01-5 at (160, 0)
116| Show Text (face ラビィ[0])
117| "诶、诶诶？！乌菈也要说？"
118| Show Picture 1: Talkactor03-1 at (160, 0)
119| Show Text (face ニクス[0])
120| "我也有。"
121| "想继续之前说的……被抓起来的时候说的。"
122| "我需要\N[21]的那件事。"
123| Show Picture 1: Talkactor04-1 at (160, 0)
124| Show Text (face ティレマ[0])
125| "我之前，有说过吧……我其实是很懦弱的人类。"
126| "但是找到了内心的支柱。"
127| "……我想继续那个话题。"
128| Show Picture 1: Talkactor01-5 at (160, 0)
129| Show Text (face ラビィ[0])
130| "呜、呜哇……大家都好认真……"
131| "这、这样的话，得决定谁先说了呢。"
132| Show Picture 1: Talkactor02-7 at (160, 0)
133| Show Text (face ウーラ[0])
134| "……真是的。这样僵着也不是办法。"
135| "……那，谁先说？"
136| Show Picture 1: Talkactor01-3 at (160, 0)
137| Show Text (face ラビィ[0])
138| "那、那从我先来！"
139| "本来就是这么打算的……！"
140| Show Picture 1: Talkactor01-4 at (160, 0)
141| Show Text (face ラビィ[0])
142| "……唔。"
143| "到了……真要说的时候就紧张起来了。"
144| Show Choices: 主动倾诉心意
145| When ""
146|   
147| End Choices
148| Show Text (no face)
149| "明确地说出了自己喜欢拉比。"
150| Show Picture 1: Talkactor01-5 at (160, 0)
151| Show Text (face ラビィ[0])
152| "嚄？"
153| "哦……"
154| Show Text (face ラビィ[0])
155| "…………"
156| Show Picture 1: Talkactor01-8 at (160, 0)
157| Show Text (face ラビィ[0])
158| "……耶、耶耶？"
159| "本来是我该说……被抢先了。"
160| Show Picture 1: Talkactor02-5 at (160, 0)
161| Show Text (face ウーラ[0])
162| "等、等一下！？"
163| "被抢先……是什么意思，拉比？！"
164| Show Picture 1: Talkactor01-5 at (160, 0)
165| Show Text (face ラビィ[0])
166| "诶……\N[21]，喜欢我，吗……？"
167| "不是恭维而已吗？"
168| Show Picture 1: Talkactor03-8 at (160, 0)
169| Show Text (face ニクス[0])
170| "……喜欢。拉比。"
171| "\N[21]说的。"
172| Show Picture 1: Talkactor04-5 at (160, 0)
173| Show Text (face ティレマ[0])
174| "……诶？啊……"
175| "那个，这是……"
176| Show Picture 1: Talkactor01-2 at (160, 0)
177| Show Text (face ラビィ[0])
178| "……这样啊。"
179| "诶嘿嘿……\!那个。"
180| Show Picture 1: Talkactor01-8 at (160, 0)
181| Show Text (face ラビィ[0])
182| "我也，最喜欢\N[21]了！"
183| Show Text (no face)
184| "拉比抱紧了过来。"
185| "能感受到她的温暖……"
186| Play SE: Heal7
187| Show Text (no face)
188| "与拉比相思相爱了。"
189| Control Variables: variable 26 += 20
190| Control Switches: switch 221 = ON
191| Show Picture 1: Talkactor02-7 at (160, 0)
192| Show Text (face ウーラ[0])
193| "…………"
194| "……真是的。当着大家的面，也太大胆了吧。"
195| Show Picture 1: Talkactor01-8 at (160, 0)
196| Show Text (face ラビィ[0])
197| "诶嘿嘿……乌菈，脸比我还红哦？"
198| Show Picture 1: Talkactor02-3 at (160, 0)
199| Show Text (face ウーラ[0])
200| "……咳。"
201| "既然都到这一步了，我也不能一直拖下去。"
202| "……那个，\N[21]。"
203| Show Text (face ウーラ[0])
204| "之前我说了吧，有想告诉你的事情。"
205| "所以请好好听好哦。"
206| Show Picture 1: Talkactor02-7 at (160, 0)
207| Show Text (face ウーラ[0])
208| "…………"
209| Show Text (no face)
210| "乌菈磨磨蹭蹭的。"
211| "就是一直不说出来。"
212| Show Picture 1: Talkactor01-2 at (160, 0)
213| Show Text (face ラビィ[0])
214| "乌菈，加油～！"
215| Show Picture 1: Talkactor03-1 at (160, 0)
216| Show Text (face ニクス[0])
217| "……乌菈，加油。"
218| Show Picture 1: Talkactor04-1 at (160, 0)
219| Show Text (face ティレマ[0])
220| "……慢慢来就好。"
221| Show Choices: 主动倾诉心意
222| When ""
223|   
224| End Choices
225| Show Text (no face)
226| "明确地说出了自己喜欢乌菈。"
227| Show Picture 1: Talkactor02-5 at (160, 0)
228| Show Text (face ウーラ[0])
229| "呜欸？"
230| "等、等一下啊！"
231| "是要我先……"
232| Show Text (face ウーラ[0])
233| "…………"
234| Show Picture 1: Talkactor02-1 at (160, 0)
235| Show Text (face ウーラ[0])
236| "……嗯？"
237| "喜欢……我……吗？"
238| Show Picture 1: Talkactor02-4 at (160, 0)
239| Show Text (face ウーラ[0])
240| "我……虽然不太想承认，但确实像小孩一样……"
241| "也配不上\N[21]……一直这么想的……"
242| Show Text (face ウーラ[0])
243| "…………"
244| Show Text (face ウーラ[0])
245| "……可以吗？像我这种人。"
246| "不会后悔吗？"
247| Show Picture 1: Talkactor01-3 at (160, 0)
248| Show Text (face ラビィ[0])
249| "什么嘛！才没有那种事呢！"
250| "乌菈明明一直都那么可靠！"
251| Show Picture 1: Talkactor03-3 at (160, 0)
252| Show Text (face ニクス[0])
253| "乌菈，很厉害。"
254| "……一直帮了大家很多。"
255| Show Picture 1: Talkactor04-1 at (160, 0)
256| Show Text (face ティレマ[0])
257| "……以我来看，你完全配得上。"
258| "至少，\N[21]先生是这么想的吧？"
259| Show Picture 1: Talkactor02-8 at (160, 0)
260| Show Text (face ウーラ[0])
261| "……\N[21]。"
262| "我也喜欢你哦。"
263| "最喜欢了。"
264| Show Text (face ウーラ[0])
265| "请、一直一直在一起吧。"
266| "在我身旁……"
267| Show Text (no face)
268| "乌菈贴近过来。"
269| "能感受到她的温暖……"
270| Play SE: Heal7
271| Show Text (no face)
272| "与乌菈相思相爱了。"
273| Control Variables: variable 27 += 20
274| Control Switches: switch 222 = ON
275| Show Picture 1: Talkactor01-8 at (160, 0)
276| Show Text (face ラビィ[0])
277| "哇……乌菈，好大胆！"
278| Show Picture 1: Talkactor02-5 at (160, 0)
279| Show Text (face ウーラ[0])
280| "才、才没有！……是你们逼我的啦！"
281| Show Picture 1: Talkactor03-2 at (160, 0)
282| Show Text (face ニクス[0])
283| "……啊。呐\N[21]。"
284| "轮到我。"
285| "想继续之前说的……被抓起来的时候说的。"
286| Show Text (face ニクス[0])
287| "我需要\N[21]的那件事。"
288| Show Picture 1: Talkactor02-1 at (160, 0)
289| Show Text (face ウーラ[0])
290| "……嗯。我们听着呢。"
291| Show Picture 1: Talkactor01-2 at (160, 0)
292| Show Text (face ラビィ[0])
293| "尼克丝，慢慢说就好！"
294| Show Picture 1: Talkactor03-6 at (160, 0)
295| Show Text (face ニクス[0])
296| "……\N[21]。"
297| "喜欢。"
298| Show Text (no face)
299| "尼克丝说出了听惯了的话。"
300| "但是感觉却和平时的不太一样。"
301| Show Picture 1: Talkactor02-5 at (160, 0)
302| Show Text (face ウーラ[0])
303| "……！？"
304| "这、这也太直接了吧……"
305| Show Picture 1: Talkactor01-5 at (160, 0)
306| Show Text (face ラビィ[0])
307| "哇～……！尼克丝，好大胆！"
308| Show Choices: 主动倾诉心意
309| When ""
310|   
311| End Choices
312| Show Text (no face)
313| "明确地说出了自己喜欢尼克丝。"
314| Show Picture 1: Talkactor03-5 at (160, 0)
315| Show Text (face ニクス[0])
316| "！"
317| "…………"
318| Show Picture 1: Talkactor03-8 at (160, 0)
319| Show Text (face ニクス[0])
320| "……唔。"
321| "真的……？"
322| "真的喜欢我吗……？"
323| Show Text (face ニクス[0])
324| "…………"
325| Show Picture 1: Talkactor03-7 at (160, 0)
326| Show Text (face ニクス[0])
327| "……但还是。"
328| Show Picture 1: Talkactor03-2 at (160, 0)
329| Show Text (face ニクス[0])
330| "我更喜欢嘛。"
331| "喜欢\N[21]……最喜欢了。"
332| "这份心情不会输给任何人的……"
333| Show Picture 1: Talkactor01-5 at (160, 0)
334| Show Text (face ラビィ[0])
335| "诶诶诶～！？"
336| "这句话我可不能当没听见！"
337| Show Picture 1: Talkactor02-5 at (160, 0)
338| Show Text (face ウーラ[0])
339| "哼、哼……挺有自信的嘛。"
340| Show Picture 1: Talkactor03-2 at (160, 0)
341| Show Text (face ニクス[0])
342| "……\N[21]。"
343| "啾—。"
344| Show Text (no face)
345| "尼克丝抱了过来。"
346| "能感受到她的温暖……"
347| Play SE: Heal7
348| Show Text (no face)
349| "与尼克丝相思相爱了。"
350| Control Variables: variable 28 += 20
351| Control Switches: switch 223 = ON
352| Show Picture 1: Talkactor04-4 at (160, 0)
353| Show Text (face ティレマ[0])
354| "哈啊……大家还真是一点都不客气呢。"
355| Show Picture 1: Talkactor04-1 at (160, 0)
356| Show Text (face ティレマ[0])
357| "……不过，我也不能一直只在旁边看着呢。"
358| "说起来，\N[21]先生。"
359| "我们换个话题吧。"
360| Show Text (face ティレマ[0])
361| "我之前，有说过吧……我其实是很懦弱的人类。"
362| "但是找到了内心的支柱。"
363| "……我想继续那个话题。"
364| Show Picture 1: Talkactor01-2 at (160, 0)
365| Show Text (face ラビィ[0])
366| "缇蕾玛！我们都听着呢！"
367| Show Picture 1: Talkactor03-1 at (160, 0)
368| Show Text (face ニクス[0])
369| "……加油。"
370| Show Picture 1: Talkactor02-3 at (160, 0)
371| Show Text (face ウーラ[0])
372| "……好啦好啦，这次没人抢你的，慢慢说。"
373| Show Picture 1: Talkactor04-3 at (160, 0)
374| Show Text (face ティレマ[0])
375| "\N[21]先生。"
376| "我……"
377| Show Text (face ティレマ[0])
378| "…………"
379| Show Picture 1: Talkactor04-4 at (160, 0)
380| Show Text (face ティレマ[0])
381| "……哈啊。"
382| "果然……我很懦弱呢。"
383| "连这么简单的一句话都无法传达……"
384| Show Text (face ティレマ[0])
385| "真是十分抱歉，\N[21]先生。"
386| "果然这件事还是等下次再……"
387| Show Picture 1: Talkactor02-5 at (160, 0)
388| Show Text (face ウーラ[0])
389| "喂喂，都到这份上了还想逃啊？"
390| Show Picture 1: Talkactor01-5 at (160, 0)
391| Show Text (face ラビィ[0])
392| "不行不行！我们都听到一半了！"
393| Show Picture 1: Talkactor03-7 at (160, 0)
394| Show Text (face ニクス[0])
395| "……不能逃。"
396| Show Choices: 主动倾诉心意
397| When ""
398|   
399| End Choices
400| Show Text (no face)
401| "明确地说出了自己喜欢缇蕾玛。"
402| Show Picture 1: Talkactor04-5 at (160, 0)
403| Show Text (face ティレマ[0])
404| "……诶？"
405| "啊……"
406| Show Text (face ティレマ[0])
407| "…………"
408| Show Picture 1: Talkactor04-6 at (160, 0)
409| Show Text (face ティレマ[0])
410| "……那个。"
411| "能、能作为一个人被如此评价，我很高兴……"
412| Show Text (face ティレマ[0])
413| "…………"
414| Show Text (face ティレマ[0])
415| "……是、是异性说的吗？"
416| "那、那个……"
417| Show Picture 1: Talkactor04-7 at (160, 0)
418| Show Text (face ティレマ[0])
419| "……呜呜。"
420| "真的好吗，像我这种人……"
421| "真的配的上你吗……"
422| Show Text (face ティレマ[0])
423| "\N[21]先生……谢谢。"
424| "我也、对你……"
425| Show Text (face ティレマ[0])
426| "……最喜欢了。\!"
427| "呼呼、说出来了呢。"
428| "能夸夸我吗？"
429| Show Picture 1: Talkactor01-8 at (160, 0)
430| Show Text (face ラビィ[0])
431| "哇～！缇蕾玛，好可爱！"
432| Show Picture 1: Talkactor02-5 at (160, 0)
433| Show Text (face ウーラ[0])
434| "……咳、恭喜你。"
435| Show Picture 1: Talkactor03-2 at (160, 0)
436| Show Text (face ニクス[0])
437| "……夸夸。很努力。"
438| Show Text (no face)
439| "缇蕾玛靠了过来。"
440| "能感受到她的温暖……"
441| Play SE: Heal7
442| Show Text (no face)
443| "与缇蕾玛相思相爱了。"
444| Control Variables: variable 29 += 20
445| Control Switches: switch 224 = ON
446| Show Picture 1: Talkactor01-8 at (160, 0)
447| Show Text (face ラビィ[0])
448| "诶嘿嘿……结果，变成这样了呢！"
449| "那，今晚开个庆祝会吧！"
450| Show Picture 1: Talkactor02-5 at (160, 0)
451| Show Text (face ウーラ[0])
452| "……你只是想吃好吃的吧。"
453| Show Picture 1: Talkactor03-2 at (160, 0)
454| Show Text (face ニクス[0])
455| "……赞同。肚子，饿了。"
456| Show Picture 1: Talkactor04-1 at (160, 0)
457| Show Text (face ティレマ[0])
458| "呵呵……那就用我的休假来奉陪吧。"
459| Show Picture 1: Talkactor01-8 at (160, 0)
460| Show Text (face ラビィ[0])
461| "那就决定了！"
462| "今后也请多多指教啦，\N[21]！"
463| Show Picture 1: Talkactor02-8 at (160, 0)
464| Show Text (face ウーラ[0])
465| "……哼。"
466| "请多指教了。"
467| Show Picture 1: Talkactor03-2 at (160, 0)
468| Show Text (face ニクス[0])
469| "……请多指教。"
470| Show Picture 1: Talkactor04-1 at (160, 0)
471| Show Text (face ティレマ[0])
472| "呼呼……请多指教，\N[21]先生。"
473| Show Text (no face)
474| "四个人面面相觑，不知是谁先笑了出来，"
475| "紧接着大家也都笑了。"
476| "看来今后的日子，会比之前更加热闹。"
477| Show Text (no face)
478| "和她们一起的热闹日常，现在才刚刚开始。"
479| Conditional Branch: switch 113 is ON
480|   Fadeout Screen
481|   Erase Picture 1
482|   Tint Screen: tone (-255, -255, -255, 0), 1 frames, wait
483|   Fadein Screen
484|   Wait: 60 frames
485|   Show Text (no face)
486|   "（伪拉比把\N[21]叫到了一旁。）"
487|   Fadeout Screen
488|   Show Picture 1: Talkactor05-2 at (160, 0)
489|   Tint Screen: tone (-68, -68, -68, 0), 1 frames, wait
490|   Wait: 60 frames
491|   Fadein Screen
492|   Show Text (face 偽ラビィ[0])
493|   "\N[21]，辛苦啦—！"
494|   "好像你们遇到了不少事呢。"
495|   Show Text (face 偽ラビィ[0])
496|   "听说\N[21]的特别的力量有大活跃呢。"
497|   "真帅啊。被选之人！　的感觉呢。"
498|   Show Text (face 偽ラビィ[0])
499|   "……和我完全不同呢。"
500|   "和连满足地活着都做不到的我……"
501|   Show Picture 1: Talkactor05-1 at (160, 0)
502|   Show Text (face 偽ラビィ[0])
503|   "\N[21]。"
504|   "今天，能告诉我吗。"
505|   "回答。"
506|   Show Picture 1: Talkactor05-7 at (160, 0)
507|   Show Text (face 偽ラビィ[0])
508|   "啊啊，不用顾虑我勉强自己说什么好话的啦。"
509|   "讨厌的话就说讨厌就好。"
510|   "那样我也会更轻松呢。"
511|   Show Picture 1: Talkactor05-3 at (160, 0)
512|   Show Text (face 偽ラビィ[0])
513|   "……呐，我再问一次哦。"
514|   "我喜欢你。"
515|   "你……"
516|   Show Text (face 偽ラビィ[0])
517|   "……你，对我是什么想法呢？"
518|   Show Choices: 倾诉心意
519|   When ""
520|     
521|   End Choices
522|   Show Text (no face)
523|   "明确地说出了自己喜欢伪拉比。"
524|   Show Picture 1: Talkactor05-5 at (160, 0)
525|   Show Text (face 偽ラビィ[0])
526|   "…………"
527|   Show Picture 1: Talkactor05-6 at (160, 0)
528|   Show Text (face 偽ラビィ[0])
529|   "……\N[21]，有好好在想吗？"
530|   "我，身体又不自由……而且是男人哦？"
531|   Show Picture 1: Talkactor05-7 at (160, 0)
532|   Show Text (face 偽ラビィ[0])
533|   "\N[21]的身边还有很多可爱的女孩子哦。"
534|   "就算这样也要……也要选我吗？"
535|   Show Text (face 偽ラビィ[0])
536|   "…………"
537|   Show Picture 1: Talkactor05-8 at (160, 0)
538|   Show Text (face 偽ラビィ[0])
539|   "……是认真的啊。"
540|   "认真的喜欢我吗。"
541|   Show Picture 1: Talkactor05-2 at (160, 0)
542|   Show Text (face 偽ラビィ[0])
543|   "那，我也不再想多余的事情了。"
544|   "性别什么的，身体什么的，都怎样都好了啦。"
545|   Show Text (face 偽ラビィ[0])
546|   "……最喜欢了！"
547|   Show Text (no face)
548|   "伪拉比抱紧了过来。"
549|   "能感觉到他的温暖……"
550|   Play SE: Heal7
551|   Show Text (no face)
552|   "与伪拉比相思相爱了。"
553|   Control Variables: variable 30 += 20
554|   Control Switches: switch 225 = ON
555| End Branch
556| Fadeout BGM (1)
557| Fadeout Screen
558| Erase Picture 1
559| Change Transparency (1)
560| Tint Screen: tone (-255, -255, -255, 0), 1 frames, wait
561| Fadein Screen
562| Wait: 120 frames
563| 
```
