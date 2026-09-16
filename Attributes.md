Every value a rule can read. The first two sections are what jhin itself
supplies — readable in every application. The last section is the shape of
what applications add on top.

Two things to know before writing conditions against these:

- **Text comparisons are case-sensitive, and rules see the parser's raw
  values** — not the display-normalized ones some tools show. The codec is
  `"hevc"`, not `"HEVC"`; the resolution is `"2160p"`, not `"4k"`. When in
  doubt, inspect a real title: `jhin parse --no-normalize "<title>"` prints
  exactly what rules will see.
- For sources, codecs, HDR and audio formats, prefer
  [`traits`](#traits--the-rankers-own-detection) over matching text
  yourself — traits are canonical, lowercase, and the compiler checks them
  against the full vocabulary, so a typo cannot silently never match.

## From the release name

Always present — a release always has a name. Absent values read as empty
text, `0`, `false`, or an empty list.

### Identity

| Attribute | Type | Example value |
|---|---|---|
| `title` | text | `Dune Part Two` |
| `year` | number | `2024` (`0` when the name has none) |
| `releaseName` | text | the raw name, exactly as given |

### Picture

| Attribute | Type | Example values |
|---|---|---|
| `resolution` | text | `2160p` `1080p` `720p` `480p` (empty when unstated) |
| `quality` | text | `BluRay` `BluRay REMUX` `WEB-DL` `WEBRip` `HDTV` `DVDRip` `CAM` |
| `codec` | text | `hevc` `avc` `av1` `vc1` `xvid` `mpeg` |
| `bitDepth` | number | `10` for a 10bit release, `0` when unstated |
| `hdr` | list of text | tags as written: `DV` `HDR` `HDR10+` `HLG` `SDR` |
| `dolbyVision` | yes/no | the name carries a DV tag, however spelled |
| `hdrFallback` | yes/no | see below |
| `upscaled` | yes/no | an AI-upscale marker: `Upscaled`, `AI.Enhanced`. IMAX Enhanced is a certification and does not count |
| `threeD` | yes/no | |

`dolbyVision` and `hdrFallback` exist because the raw `hdr` list is awkward to
ask the one question that matters: **will a device that cannot decode Dolby
Vision still get an HDR picture?** `hdrFallback` is yes when a non-DV HDR tag
is present alongside whatever else. It is no for SDR releases and for DV-only
releases alike, so the classic rule is exactly:

```
DV without fallback: reject if dolbyVision and not hdrFallback
```

### Sound and language

| Attribute | Type | Example values |
|---|---|---|
| `audio` | list of text | `Atmos` `TrueHD` `DTS:X` `DTS Lossless` `Dolby Digital Plus` `Dolby Digital` `DTS-ES` `DTS Lossy` `FLAC` `AAC` `MP3` |
| `channels` | list of text | `7.1` `6.1` `5.1` `2.0` |
| `languages` | list of text | ISO codes: `en` `de` `fr` `hu` `ko` `ja` … Latino audio is `es-419`, Castilian is `es` |
| `dubbed` | yes/no | a dub marker in the name |
| `dualAudio` | yes/no | two or more audio tracks: an explicit `Dual Audio`/`Multi-Audio` marker, or a dubbed release naming 2+ languages |
| `subbed` | yes/no | subtitle marker in the name |
| `subtitles` | list of text | the languages named as subtitle evidence: `ENGSUB`, `Sub Eng Esp Tur`, `[Subs.EN]`. Usually a subset of `languages`, but a subtitle-only language lands here alone |
| `hardcoded` | yes/no | burned-in subtitles |
| `commentary` | yes/no | |

### Numbering

| Attribute | Type | Notes |
|---|---|---|
| `seasons` | list of numbers | `[3]` for S03, `[1, 2, 3]` for a run |
| `episodes` | list of numbers | `[1]` for E01, empty for a season pack |
| `volumes` | list of numbers | anime volume releases |
| `episodeCode` | text | the checksum code some anime releases carry: `B1D9F1E2` |
| `seasonPack` | yes/no | seasons named, no episodes named |
| `complete` | yes/no | a COMPLETE marker |

### Provenance

| Attribute | Type | Example values |
|---|---|---|
| `group` | text | `FraMeSToR` — exactly as written, case and all |
| `edition` | text | `Extended Edition` `Remastered` |
| `network` | text | `Netflix` `Amazon` |
| `container` / `extension` | text | `mkv` `mp4` |
| `region` | text | disc region code: `R5` |
| `country` | text | |
| `site` | text | a tracker or site tag. It has to be delimited — in brackets or at one end of the name — so a title word before a `.tv`/`.co` is not mistaken for one |
| `date` | text | `2024-04-13` — dated releases such as PPV events |
| `size` | text | `8.5GB` as written in the name; use `num(…)` carefully, or prefer an application-supplied size |
| `bitrate` | text | as written |
| `extras` | list of text | NCED/NCOP/sample-style extra markers |

### Flags

| Attribute | Meaning |
|---|---|
| `proper` / `repack` | a fixed re-release |
| `remastered` | remaster marker |
| `retail` | retail source marker |
| `scene` | scene-style naming detected |
| `convert` | converted from another source |
| `documentary` | |
| `adult` | adult content |
| `trash` | jhin's own trash heuristics matched |
| `uncensored` / `unrated` | |
| `ppv` | pay-per-view event |
| `torrent` | the name ends in `.torrent` |

## `traits` — the ranker's own detection

`traits` is the list of attributes jhin's scoring detected for this release,
under the same keys the scoring configuration uses. One detection pass feeds
both, so a rule and the built-in weights can never disagree about what a
release is.

```
"cam" in traits
"remux" in traits and "atmos" in traits
```

The vocabulary is **closed and compile-checked**: a value outside this list
is refused when the rule is saved, with a suggestion —
`traits never holds "remuxx" (did you mean "remux"?)`. All 72:

| Group | Traits |
|---|---|
| Disc and rip sources | `bluray` `remux` `bdrip` `brrip` `uhdrip` `dvd` `dvdrip` `r5` `vhs` `vhsrip` |
| Web sources | `web` `webdl` `webrip` `webdlrip` `webmux` |
| Broadcast sources | `hdtv` `pdtv` `satrip` `tvrip` `ppvrip` `hdrip` |
| In-cinema sources | `cam` `telesync` `telecine` `screener` `workprint` |
| Codecs | `av1` `avc` `hevc` `mpeg` `vc1` `xvid` |
| Dynamic range and depth | `dolby_vision` `hdr` `hdr10plus` `hlg` `sdr` `10bit` |
| Audio formats | `aac` `atmos` `clean_audio` `dolby_digital` `dolby_digital_plus` `dts_es` `dts_lossless` `dts_lossy` `dts_x` `flac` `mp3` `opus` `pcm` `truehd` |
| Channels | `mono` `stereo` `surround` |
| Everything else | `3d` `converted` `documentary` `dualaudio` `dubbed` `edition` `hardcoded` `network` `proper` `repack` `retail` `scene` `site` `size` `subbed` `uncensored` `upscaled` |

Notes:

- `dubbed` and `dualaudio` are different questions. `dubbed` is "this
  carries a dub"; `dualaudio` is "this carries two or more audio tracks", so
  it does not fire on a plain single-track dub. Note the trait is
  `dualaudio` while the field is `dualAudio` — `dual_audio` is neither, and
  the compiler says so with the right spelling.
- The source traits are one-per-release in practice (`webdl` *or* `webrip`),
  so `"webdl" in traits and not "webrip" in traits` distinguishes a
  direct-from-service file from a captured stream.
- Flag-like traits (`proper`, `subbed`, `edition` …) mirror the fields above;
  use whichever reads better.

## What your application adds

Everything a release name cannot say — file size as a number, age, grab
counts, probe measurements, availability — comes from the application, which
registers its own attributes. They read exactly like the built-ins:

```
sizeGB > 30 and resolution != "2160p"
probed.bitDepth >= 10
grabs > 100
```

The names are the application's to choose, so check its documentation (or run
`jhin rules fields` against its registry, if it ships a CLI). The examples on
this wiki use a conventional set: `sizeGB`, `ageDays`, `grabs`, and a
`probed.*` namespace.

### Confidence tiers

Application attributes carry a **tier** — how far the value can be trusted,
and whether it exists at all for a given release:

| Tier | Convention |
|---|---|
| *(always present)* | Everything from the release name — the tables above. |
| `reported` | Claimed by an indexer: size, age, grabs. |
| `community` | An availability database. Possibly stale. |
| `measured` | What a probe found in the actual file. Ground truth, but only for releases something has opened. |

A rule whose outcome turns on a tier this release carries nothing in is
**skipped, not run** — see
[Writing Rules](Writing-Rules#rules-that-read-data-beyond-the-name). This is
what makes it safe to write `probed.bitDepth >= 10` on a search where almost
nothing has been probed, and what lets `"remux" in traits or
probed.bitDepth == 10` still pay out for an unprobed remux.
