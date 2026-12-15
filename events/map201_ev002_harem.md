# Map201 / EV002 - 后宫会合页 v3 (伪拉比前置 + 立绘切换 + face 修正)

```
=== EV002 page 7 (trigger autorun) ===
  0| Wait: 15 frames
  1| Show Picture 1: Talkactor01-5 at (160, 0)
  2| Move Picture 1: to (160, 0) over 10 frames
  3| Tint Screen: tone (-68, -68, -68, 0), 10 frames, wait
  4| Play BGM: Theme1
  5| Conditional Branch: switch 113 is ON
  6|   Show Text (no face)
  7|   "（偽ラビィ把\N[21]叫到了一旁。）"
  8|   Fadeout Screen
  9|   Erase Picture 1
 10|   Show Picture 1: Talkactor05-2 at (160, 0)
 11|   Move Picture 1: to (160, 0) over 10 frames
 12|   Tint Screen: tone (-68, -68, -68, 0), 10 frames, wait
 13|   Wait: 30 frames
 14|   Fadein Screen
 15|   Play BGM: Scene3
 16|   Show Text (face 偽ラビィ[0])
 17|   "那个啊，\N[21]。能陪我一会儿吗？就我们两个。"
 18|   "我的身体里，几乎没有玛娜的呢——也就是半生半死的状态吧。"
 19|   "那是因为我的生命被用作戴亚的动力了。戴亚在动的时候，我就动不了了。反过来也是一样的。"
 20|   Show Picture 1: Talkactor05-7 at (160, 0)
 21|   Show Text (face 偽ラビィ[0])
 22|   "将能生成玛娜的人类作为机械的动力使用。我啊，以前就是被当作这种实验的材料的呢。"
 23|   "……不过实验失败掉了。含我在内的实验材料就全部被废弃掉了。"
 24|   "而其中，只有我和戴亚勉强活了下来。不过也已经到了极限，都无法动弹了呢……"
 25|   Show Picture 1: Talkactor05-1 at (160, 0)
 26|   Show Text (face 偽ラビィ[0])
 27|   "……突然和你说这些，吓到了吗？但…我果然还是希望你知道呢。我啊……就只是这样的残次品呀。"
 28|   "……你啊，真是的。为什么那么老好人了啦。"
 29|   "你这么说的话，我也……会想活下去的啊。会不甘愿只当戴亚的能量来源的啊。"
 30|   "\N[21]。那个答复……下次见面时告诉我吧。那时就可以决定一切了呢。我，会等着你的呢。"
 31|   Fadeout Screen
 32|   Erase Picture 1
 33|   Wait: 30 frames
 34|   Fadein Screen
 35|   Play BGM: Theme1
 36| End Branch
 37| Show Text (face ラビィ[0])
 38| "啊，\N[21]！太好了，你没事啊……！"
 39| "……\N[21]，我啊。我从最初遇到你以来，就一直……就一直很在意你呢。"
 40| "我想应该也有因为男人很珍惜吧。不过那种想法也只是一开始的时候哦。"
 41| "我知道现在肯定已经不是因为那种原因了呢。诶嘿嘿。"
 42| "真正的原因，等我们出去再告诉你！"
 43| Show Picture 1: Talkactor02-5 at (160, 0)
 44| Show Text (face ウーラ[0])
 45| "\N[21]！你没事啊！"
 46| "实际上有来所以帮大忙了呢。\!……我遇到麻烦的时候，\N[21]总是会来帮助我呢。"
 47| "像现在也是一样，还有在旅人的休息处那次也是。要不是有\N[21]在的话，我……"
 48| "……那个！平安出去之后，能两个人稍微聊一聊吗。有些……想告诉你的事情。"
 49| Show Picture 1: Talkactor03-5 at (160, 0)
 50| Show Text (face ニクス[0])
 51| "\N[21]……！你没事……太好了。"
 52| "……一直都是这样。\N[21]愿意和我在一起。有需要我……"
 53| "……我也需要\N[21]。一直一直都需要。"
 54| "……嗯嗯。后续等下次再说……现在就早点出去吧。"
 55| Show Picture 1: Talkactor04-5 at (160, 0)
 56| Show Text (face ティレマ[0])
 57| "\N[21]先生！你没事啊，真是太好了……！"
 58| "……是啊，很不安啊。\N[21]先生，我是……我是、很懦弱的人类来的。"
 59| "是军中不该有的胆小鬼来的。所以才会，为了能变成大家能够依赖的人……"
 60| "一直欺骗着自己活了过来。还自以为已经变强了。"
 61| "……但是。最近，似乎我也终于找到属于自己的内心支柱了。"
 62| "现在看到你的脸，听到你的声音，才终于发现了。"
 63| Conditional Branch: switch 113 is ON
 64|   Show Text (face ダイア[0])
 65|   "结束了吗……吓到了？也用不着问啊。"
 66|   "那家伙是个奇怪的家伙，取向也是。不过，是个好家伙啊……是应该获得幸福的存在。"
 67|   "……就拜托你了。"
 68| End Branch
 69| Fadeout BGM (1)
 70| Fadeout Screen
 71| Erase Picture 1
 72| Tint Screen: tone (0, 0, 0, 0), 10 frames, wait
 73| Wait: 30 frames
 74| Control Self Switch: A = ON
 75| Fadein Screen
 76| Play SE: Key
 77| Wait: 30 frames
 78| Show Text (face ラビィ[0])
 79| "唔？刚才是不是有开锁一样的声音？"
 80| "……是不是可以继续前进了呢。"
 81| 
=== EV002 page 8 (trigger action button) ===
  0| Wait: 1 frames
  1| 
=== EV004 后宫站位-拉比 @(12,12) Actordot1 idx0 cond sw109/sw110 ===
=== EV005 后宫站位-乌菈 @(14,12) Actordot1 idx1 cond sw109/sw110 ===
=== EV006 后宫站位-尼克丝 @(16,12) Actordot1 idx2 cond sw109/sw110 ===
=== EV007 后宫站位-缇蕾玛 @(11,11) Actordot1 idx3 cond sw109/sw110 ===
=== EV008 后宫站位-戴亚 @(17,11) Actordot1 idx4 cond sw109/sw113 ===
```
