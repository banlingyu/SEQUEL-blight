# Common Event 280 - エンディング：ハーレム (harem ending)

```
  0| Fadeout Screen
  1| Change Transparency (0)
  2| Change Map Name Display (1)
  3| Transfer Player: map 290 at (10, 8)
  4| Show Picture 1: Talkactor01-2 at (160, 0)
  5| Tint Screen: tone <Tone>, 10 frames, wait
  6| Move Picture 1: to (160, 0) over 10 frames, wait
  7| Fadein Screen
  8| Show Text (face ラビィ[0])
  9| "……大家都到齐了呢。"
 10| "能这样一起走到最后，真的很开心。"
 11| Show Text (face ウーラ[0])
 12| "嗯！　虽然发生了很多事……"
 13| "但果然还是大家一起最好了。"
 14| Show Text (face ニクス[0])
 15| "……这样就好。"
 16| "有大家在，哪里都能回去。"
 17| Show Text (face ティレマ[0])
 18| "真是的，一开始完全没想到会变成这样。"
 19| "不过，这样的结局也不错呢。"
 20| Show Text (face ダイア[0])
 21| "大家都平安，那就够了。"
 22| "……包括我在内。"
 23| Show Text (no face)
 24| "包围着\N[21]的，是再也熟悉不过的伙伴们。"
 25| Show Text (face ラビィ[0])
 26| "那么——"
 27| "接下来也要一直在一起哦？"
 28| Play SE: Heal7
 29| Tint Screen: tone <Tone>, 10 frames, wait
 30| Fadein Screen
 31| Conditional Branch: switch 113 is OFF
 32|   Control Switches: switch 221 = ON
 33|   Control Switches: switch 222 = ON
 34|   Control Switches: switch 223 = ON
 35|   Control Switches: switch 224 = ON
 36|   Control Variables: variable 26 += 20
 37|   Control Variables: variable 27 += 20
 38|   Control Variables: variable 28 += 20
 39|   Control Variables: variable 29 += 20
 40| Else
 41|   Control Switches: switch 221 = ON
 42|   Control Switches: switch 222 = ON
 43|   Control Switches: switch 223 = ON
 44|   Control Switches: switch 224 = ON
 45|   Control Switches: switch 225 = ON
 46|   Control Variables: variable 26 += 20
 47|   Control Variables: variable 27 += 20
 48|   Control Variables: variable 28 += 20
 49|   Control Variables: variable 29 += 20
 50|   Control Variables: variable 30 += 20
 51| End Branch
 52| Fadeout BGM (1)
 53| Fadeout Screen
 54| Erase Picture 1
 55| Change Transparency (1)
 56| Tint Screen: tone <Tone>, 1 frames, wait
 57| Fadein Screen
 58| Wait: 120 frames
 59| 
```
