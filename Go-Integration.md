How an application embeds jhin: parse and rank a batch, compile a rule set,
attach it, and read the outcome. The [Extending the Registry](Extending-the-Registry)
page covers adding your own attributes; this one is the lifecycle.

```console
$ go get github.com/dreulavelle/jhin
```

## Parse → rank → sort

Without rules, the pipeline is three calls:

```go
p := rank.Default()                        // or rank.Load("profile.json")
r, err := rank.New(p)                      // compiles the profile once

torrents := r.RankAll(titles)              // parallel; index-aligned with input
sorted := rank.Sort(torrents, rank.SortOptions{FetchableOnly: true})
```

Each `Torrent` carries the full parse (`Data`), the score (`Rank`), the
verdict (`Fetch`), and every reason for a rejection (`Rejections`).
`RankEntries` is `RankAll` with per-release identity — infohashes and, once
rules are involved, per-release facts:

```go
entries := []rank.Entry{{Title: t, Infohash: h, Facts: myFacts}}
torrents := r.RankEntries(entries, rank.RankOptions{Kind: "movie"})
```

A `Ranker` is immutable and safe for concurrent use; construction snapshots
the profile, so later mutation of the caller's copy changes nothing.

## Attaching rules

Rules are data on the profile (`Profile.Rules`, `Profile.RuleLibrary`,
`Profile.SyntaxVersion`). Compile once, attach at construction, and resolve
caps after sorting:

```go
p.Rules, err = rules.ParseText(ruleText)   // or unmarshal them with the profile JSON
if err != nil { /* names the line */ }

eng, err := p.CompileRules(nil)            // nil registry = jhin's own vocabulary
if err != nil { /* names the rule, line and column — show this to the user */ }

r, err := rank.New(p, rank.WithRules(eng))

sorted := rank.Sort(r.RankEntries(entries, opt), rank.SortOptions{})
rank.ApplyLimits(sorted)                   // settles keep-N rules, needs final order
```

Points to hold on to:

- **Compile at save time, not search time.** `CompileRules` is the strict
  gate — everything after it is infallible evaluation. Compiling per search
  works but wastes the best property of the design.
- **A profile with rules but no engine is inert.** `rank.New(p)` without
  `WithRules` scores exactly as if the rules were not there; nothing is
  half-applied.
- **`ApplyLimits` needs the sorted slice.** "Keep the best 2" is undefined
  until final order exists. Skipping the call means `keep` rules match but
  never reject.
- **`RankOptions.Kind` is what rule scopes match against.** No kind means
  scoped rules do not run.
- An `Engine` is immutable; one instance serves every goroutine and every
  batch until the profile changes.

## Supplying facts

Rules read application data through the `rules.Facts` interface — two
methods, no registration of values:

```go
type releaseFacts struct{ sizeGB, grabs float64; probed bool; probedBD float64 }

func (f releaseFacts) Lookup(path string) (rules.Value, bool) {
    switch path {
    case "sizeGB":          return rules.NumOf(f.sizeGB), true
    case "grabs":           return rules.NumOf(f.grabs), true
    case "probed.bitDepth": return rules.NumOf(f.probedBD), true
    }
    return rules.Value{}, false
}

func (f releaseFacts) TierPresent(tier string) bool {
    switch tier {
    case "reported": return true
    case "measured": return f.probed      // fail-open hinges on honesty here
    }
    return tier == ""
}
```

Attach per release via `Entry.Facts` (or batch-wide via `RankOptions.Facts`).
jhin layers your facts over its own name-derived ones, your answers winning,
so a measured value can override a parsed one under the same path.

`TierPresent` is the fail-open contract: report a tier only when this release
genuinely has data in it. Reporting `measured` for an unprobed release turns
"skip the rule" into "judge against zeros", which is exactly the disaster the
tier system exists to prevent. `rules.MapFacts` covers the dynamic case, and
`rules.Layer` stacks sources.

When a lookup is expensive (a network call, a probe), ask the engine first:

```go
if eng.ReadsTier("measured") { /* only now is probing worth it */ }
```

## Reading the outcome

Everything a rule did — or declined to do — lands on the `Torrent`:

| Field | Contents |
|---|---|
| `Rank` | Total score, rule points included. Computed even for rejected releases. |
| `Fetch` | The verdict after every filter, rule and cap. |
| `Rejections` | Every reason, in order. Rule rejections are prefixed `rule:`; cap rejections read `rule:Name (over the limit of N)`. |
| `RuleMatches` | Each rule that paid out: name, points, and the score expression as written. |
| `RuleSkipped` | Each rule that could not be judged, with the reason — surface these; they answer "why didn't my probe rule work". |
| `Effects` | Application-defined actions that fired: `{Name, Value}`. jhin records them and does nothing else. |

`Ranker.Explain` folds rule contributions into the same per-attribute breakdown
the baseline scoring uses, for a "why this score" view.

## The CLI as a reference implementation

`cmd/jhin` wires all of the above in a few hundred lines —
`rank --rules <file>` is the whole lifecycle in one command, and
`rules check` / `rules fields` / `rules funcs` / `rules fmt` are the
editor-support surface (`check` compiles and reports what each rule does;
`fields` and `funcs` list the vocabulary; `fmt` canonicalizes). If you are building rule support into an
app, reading `cmd/jhin/rank_cmd.go` first is the fastest orientation.

## Versioning

- Rules ride the profile, so they serialize with it — there is no separate
  file format to manage unless you want the text form; `rules.ParseText` /
  `rules.FormatText` convert between the two (rules round-trip exactly,
  comments are not part of a rule and do not survive).
- Set `Profile.SyntaxVersion = rules.SyntaxVersion` when writing a profile.
  A profile from a newer rule language is refused by `CompileRules` with an
  "upgrade jhin" error instead of misparsing.
- To tell clients what a build understands, read it off the registry —
  `Fields()`, `Funcs()`, `TierDetails()` — and report `rules.SyntaxVersion`
  with it; see [Extending the Registry](Extending-the-Registry#reporting-the-vocabulary).
- jhin follows semver; the rules API is additive since its introduction.
