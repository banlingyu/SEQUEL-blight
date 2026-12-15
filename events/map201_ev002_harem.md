# Map201 / EV002 - 后宫会合页 + 站位事件 (runtime fixed)

```
=== M201 后宫相关 ===
=== EV002 page 7 (trigger autorun) ===
  0| Fadeout Screen
  1| Show Picture 1: Talkactor01-5 at (160, 0)
  2| Tint Screen: tone (-68, -68, -68, 0), 10 frames, wait
  3| Play BGM: Theme1
  4| Fadein Screen
  5| Show Text (face ラビィ[0])
  6| "啊，\N[21]！太好了，你没事啊……！"
  7| "……\N[21]，我啊。我从最初遇到你以来，就一直……就一直很在意你呢。"
  8| "我想应该也有因为男人很珍惜吧。不过那种想法也只是一开始的时候哦。"
  9| "我知道现在肯定已经不是因为那种原因了呢。诶嘿嘿。"
 10| "真正的原因，等我们出去再告诉你！"
 11| Show Text (face ウーラ[0])
 12| "\N[21]！你没事啊！"
 13| "实际上有来所以帮大忙了呢。\!……我遇到麻烦的时候，\N[21]总是会来帮助我呢。"
 14| "像现在也是一样，还有在旅人的休息处那次也是。要不是有\N[21]在的话，我……"
 15| "……那个！平安出去之后，能两个人稍微聊一聊吗。有些……想告诉你的事情。"
 16| Show Text (face ニクス[0])
 17| "\N[21]……！你没事……太好了。"
 18| "……一直都是这样。\N[21]愿意和我在一起。有需要我……"
 19| "……我也需要\N[21]。一直一直都需要。"
 20| "……嗯嗯。后续等下次再说……现在就早点出去吧。"
 21| Show Text (face ティレマ[0])
 22| "\N[21]先生！你没事啊，真是太好了……！"
 23| "……是啊，很不安啊。\N[21]先生，我是……我是、很懦弱的人类来的。"
 24| "是军中不该有的胆小鬼来的。所以才会，为了能变成大家能够依赖的人……"
 25| "一直欺骗着自己活了过来。还自以为已经变强了。"
 26| "……但是。最近，似乎我也终于找到属于自己的内心支柱了。"
 27| "现在看到你的脸，听到你的声音，才终于发现了。"
 28| Conditional Branch: switch 113 is ON
 29|   Fadeout Screen
 30|   Erase Picture 1
 31|   Play SE: Key
 32|   Wait: 30 frames
 33|   Show Text (no face)
 34|   "（戴亚把\N[21]叫到了一旁。）"
 35|   Show Picture 1: Talkactor05-1 at (160, 0)
 36|   Play BGM: Theme1
 37|   Fadein Screen
 38|   Show Text (face 伪ラビィ[0])
 39|   "那个啊，\N[21]。能陪我一会儿吗？就我们两个。"
 40|   "我的身体里，几乎没有玛娜的呢——也就是半生半死的状态吧。"
 41|   "那是因为我的生命被用作戴亚的动力了。戴亚在动的时候，我就动不了了。反过来也是一样的。"
 42|   "将能生成玛娜的人类作为机械的动力使用。我啊，以前就是被当作这种实验的材料的呢。"
 43|   "……不过实验失败掉了。含我在内的实验材料就全部被废弃掉了。"
 44|   "而其中，只有我和戴亚勉强活了下来。不过也已经到了极限，都无法动弹了呢……"
 45|   "……突然和你说这些，吓到了吗？但…我果然还是希望你知道呢。我啊……就只是这样的残次品呀。"
 46|   "……你啊，真是的。为什么那么老好人了啦。"
 47|   "你这么说的话，我也……会想活下去的啊。会不甘愿只当戴亚的能量来源的啊。"
 48|   "\N[21]。那个答复……下次见面时告诉我吧。那时就可以决定一切了呢。我，会等着你的呢。"
 49|   Fadeout Screen
 50|   Erase Picture 1
 51|   Wait: 40 frames
 52|   Fadein Screen
 53|   Show Text (face ダイア[0])
 54|   "结束了吗……吓到了？也用不着问啊。"
 55|   "那家伙是个奇怪的家伙，取向也是。不过，是个好家伙啊……是应该获得幸福的存在。"
 56|   "……就拜托你了。"
 57| End Branch
 58| Play SE: Key
 59| Wait: 30 frames
 60| Show Text (face ラビィ[0])
 61| "唔？刚才是不是有开锁一样的声音？"
 62| "……是不是可以继续前进了呢。"
 63| Fadeout BGM (1)
 64| Fadeout Screen
 65| Erase Picture 1
 66| Tint Screen: tone (0, 0, 0, 0), 1 frames, wait
 67| Fadein Screen
 68| Control Self Switch: A = ON
 69| 
=== EV002 page 8 (trigger action button) ===
  0| Wait: 1 frames
  1| 
=== EV004 后宫站位-拉比 @(12,12) graphic Actordot1 idx 0 cond sw109/sw110 ===
=== EV005 后宫站位-乌菈 @(14,12) graphic Actordot1 idx 1 cond sw109/sw110 ===
=== EV006 后宫站位-尼克丝 @(16,12) graphic Actordot1 idx 2 cond sw109/sw110 ===
=== EV007 后宫站位-缇蕾玛 @(11,11) graphic Actordot1 idx 3 cond sw109/sw110 ===
=== EV008 后宫站位-戴亚 @(17,11) graphic Actordot1 idx 4 cond sw109/sw113 ===
```
