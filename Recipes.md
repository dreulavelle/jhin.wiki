Working rules for real situations. Every one of these compiles against the
current release — copy it, rename it, adjust the numbers.

Recipes marked *(app data)* read attributes an application registers —
`sizeGB`, `grabs`, `probed.*` — and are silently skipped in applications that
do not supply them; everything else works everywhere.

## Picture

1. **"Block Dolby Vision my TV can't play, but keep DV+HDR10 hybrids."**

```
DV without fallback: reject if dolbyVision and not hdrFallback
```

2. **"Reject AI upscales — but only when a real 4K remux actually showed up."**

```
Bad upscale: reject if upscaled and exists(resolution == "2160p" and "remux" in traits)
```

Alone in the results, the upscale survives; it is the best you can get.

3. **"HDR10+ is worth something to my panel."**

```
HDR10+ present: score 300 if count(hdr, # == "HDR10+") > 0
```

4. **"A WEB-DL beats a WEBRip of the same thing."**

```
Web from the source: score 400 if "webdl" in traits and not "webrip" in traits
```

5. **"No 3D, ever."**

```
No 3D: reject if threeD
```

## Sound and language

6. **"German audio, or nothing."** (language codes are ISO: `de`, `en`, `fr`, …)

```
German audio: score 500 if "de" in languages
```

For a hard requirement, make it a rejection the other way around:
`reject if not ("de" in languages)`.

7. **"Anime dual-audio first."**

```
Dual audio [anime]: score 1200 if dualAudio
```

`dualAudio` is two or more audio tracks, so this does not also reward a
plain single-track dub the way `dubbed` would.

8. **"Lossless audio or bust."**

```
Lossless audio: score 800 if "truehd" in traits or "dts_lossless" in traits or "flac" in traits
```

9. **"Burned-in subtitles ruin it."**

```
No burned subs: reject if hardcoded
```

## Groups and trust

10. **"Keep my release-group tiers in one place."**

```
UHD T1: define if group in ["FraMeSToR", "W4NK3R"]
UHD T2: define if group in ["HiFi", "Positive"]

Trusted 4K: score 3000 if resolution == "2160p" and matched("UHD T1")
Known 4K:   score 1500 if resolution == "2160p" and matched("UHD T2")
```

11. **"These groups, never — whatever case they typed it in."**

```
Banned groups: reject if group matches "(?i)^(EVO|YIFY|RARBG)$"
```

12. **"Untrusted 4K encodes go, but only when something trusted exists."**

```
Untrusted UHD encode: reject if
    resolution == "2160p" and "bluray" in traits
    and not (matched("UHD T1") or matched("UHD T2"))
    and exists(resolution == "2160p" and "remux" in traits)
```

## Quality of the copy

13. **"No CAMs, no screeners, no telesyncs."**

```
No CAMs:      reject if "cam" in traits
No screeners: reject if "screener" in traits
No telesync:  reject if "telesync" in traits or "telecine" in traits
```

14. **"A PROPER or REPACK replaced something broken — prefer it."**

```
Fresh fixes: score 150 if proper or repack
```

15. **"Extended and remastered cuts over theatrical."**

```
Extended cuts: score 100 if remastered or edition contains "Extended"
```

## Series and packs

16. **"Season packs only — no single episodes."**

```
Whole seasons only [series]: reject if not seasonPack
```

17. **"Nothing older than 2016, but don't punish undated releases."**

```
Modern only: reject if year > 0 and year < 2016
```

The `year > 0` guard matters: a name with no year reads as `0`, and without
the guard this rule would reject every undated release.

## Keeping the list short

18. **"At most two of every resolution-and-quality flavour."**

```
Best 2 per flavour: keep 2 per resolution + " " + quality if true
```

One rule, one bucket per flavour, the best two of each by final score.

19. **"Three 4K results are plenty."**

```
Best three 4K: keep 3 if resolution == "2160p"
```

## Reading the room

20. **"When 4K is scarce, value what there is."**

```
Scarce 4K: score 500 if resolution == "2160p" and count(resolution == "2160p") < 3
```

21. **"Nothing from streaming services yet? Reward the first WEB-DL."**

```
No WEB yet: score 200 if none(quality == "WEB-DL")
```

## With application data *(app data)*

22. **"Score by seeders and freshness, not at a flat rate."**

```
Seeders:   score min(grabs, 200) * 15 if grabs > 0
Freshness: score max(0, 500 - ageDays * 5) if true
```

23. **"Around 4 GB is my sweet spot; drift costs points."**

```
Sweet spot: score 2000 - abs(sizeGB - 4) * 300 if sizeGB > 0
```

24. **"30 GB is fine for 4K, absurd for 1080p."**

```
Oversized: reject if sizeGB > 30 and resolution != "2160p"
```

25. **"Trust the probe over the name — and catch releases that lied."**

```
Real 10-bit:  score 400 if probed.bitDepth >= 10
Caught lying: reject if bitDepth >= 10 and probed.bitDepth < 10
```

Both skip gracefully for releases nobody probed.

26. **"Send 4K to a different download client."** (an application action —
works only in apps that register `route`)

```
Route UHD: route "uhd-box" if resolution == "2160p"
```

27. **"Reward a remux — or a real 10-bit file, once something has probed it."**

```
Good enough: score 500 if "remux" in traits or probed.bitDepth == 10
```

Pays out on the name alone for an unprobed remux; a non-remux nobody has
probed is skipped, because the probe would have decided it. One rule, not
one per branch.

## Patterns worth stealing

- **Guard against zero**: `year > 0 and year < 2016` — absent values read as
  zero, and a bare `year < 2016` would condemn every undated release.
- **Case-insensitive matching**: `group matches "(?i)^…$"` or
  `lower(group) == "framestor"` — plain text comparison is case-sensitive.
- **Named tiers over repeated lists**: any list you would paste twice belongs
  in a `define` rule, referenced with `matched()`.
- **Fallbacks in one rule**: `A or probed.X` fires on `A` even when nothing
  has probed the file, and is skipped only when `A` is false and the probe
  would have mattered. Splitting it per branch is no longer needed.
- **Reject conditionally with `exists`**: "X is bad" is usually "X is bad
  *when there is a better Y*" — say the second thing, and the rule stops
  costing you releases on thin results.
