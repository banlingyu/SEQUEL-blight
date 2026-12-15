# Common Event 280 - harem ending (runtime fixed)

```
=== CE280 commands (indent fixed) ===
  0| Fadeout Screen
  1| Change Transparency (0)
  2| Change Map Name Display (1)
  3| Transfer Player: map 290 at (10, 8)
  4| Show Picture 1: Talkactor01-2 at (160, 0)
  5| Tint Screen: tone (-68, -68, -68, 0), 10 frames, wait
  6| Move Picture 1: to (160, 0) over 10 frames, wait
  7| Fadein Screen
  8| Show Text (face ラビィ[0])
  9| "……大家都到齐了呢。"
 10| "能这样一起走到最后，真的很开心。"
 11| "我之前说过，会告诉你我这么在意你的真正原因。"
 12| "现在就在这里说吧——我喜欢你，\N[21]。"
 13| Show Text (face ウーラ[0])
 14| "嗯！　虽然发生了很多事……"
 15| "但果然还是大家一起最好了。"
 16| "我说过有想告诉你的事……就是，想一直和你在一起。"
 17| "不要变得疏远哦，答应我。"
 18| Show Text (face ニクス[0])
 19| "……这样就好。"
 20| "有大家在，哪里都能回去。"
 21| "我喜欢\N[21]。这份心情，不会输给任何人。"
 22| Show Text (face ティレマ[0])
 23| "真是的，一开始完全没想到会变成这样。"
 24| "我是个胆小鬼……但找到了内心的支柱。"
 25| "\N[21]先生，我……最喜欢你了。说出来了呢。"
 26| Conditional Branch: switch 113 is ON
 27|   Show Text (face ダイア[0])
 28|   "大家都平安，那就够了。……包括我在内。"
 29|   "那家伙也终于能好好活下去了。"
 30|   Show Text (face 伪ラビィ[0])
 31|   "……身体也好，性别也好，都怎样都好了啦。"
 32|   "最喜欢你了。这次，不再只是戴亚的能量来源。"
 33| End Branch
 34| Show Text (no face)
 35| "包围着\N[21]的，是再也熟悉不过的伙伴们。"
 36| Show Text (face ラビィ[0])
 37| "那么——"
 38| "接下来也要一直在一起哦？"
 39| Play SE: Heal7
 40| Tint Screen: tone (-68, -68, -68, 0), 10 frames, wait
 41| Fadein Screen
 42| Conditional Branch: switch 113 is OFF
 43|   Control Switches: switch 221 = ON
 44|   Control Switches: switch 222 = ON
 45|   Control Switches: switch 223 = ON
 46|   Control Switches: switch 224 = ON
 47|   Control Variables: variable 26 += 20
 48|   Control Variables: variable 27 += 20
 49|   Control Variables: variable 28 += 20
 50|   Control Variables: variable 29 += 20
 51| Else
 52|   Control Switches: switch 221 = ON
 53|   Control Switches: switch 222 = ON
 54|   Control Switches: switch 223 = ON
 55|   Control Switches: switch 224 = ON
 56|   Control Switches: switch 225 = ON
 57|   Control Variables: variable 26 += 20
 58|   Control Variables: variable 27 += 20
 59|   Control Variables: variable 28 += 20
 60|   Control Variables: variable 29 += 20
 61|   Control Variables: variable 30 += 20
 62| End Branch
 63| Fadeout BGM (1)
 64| Fadeout Screen
 65| Erase Picture 1
 66| Change Transparency (1)
 67| Tint Screen: tone (-255, -255, -255, 0), 1 frames, wait
 68| Fadein Screen
 69| Wait: 120 frames
 70| 
 71| 
 72| 
```
