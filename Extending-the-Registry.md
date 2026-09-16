The rule grammar is closed: no application adds syntax, ever. Everything an
application needs is added to the **registry** instead — new attributes, new
functions, new actions — and is then parsed, type-checked, suggested-on-typo
and evaluated exactly like the built-ins. This is the whole extension
surface, and it is what keeps every rule file portable, checkable and safe.

```go
reg := rank.CoreRegistry()   // jhin's vocabulary, trait value-set included

reg.Tier("reported", "size, age or grabs, which a release name does not carry")
reg.Tier("measured", "a probed file")

reg.Field("sizeGB", rules.Num, "reported")
reg.Field("ageDays", rules.Num, "reported")
reg.Namespace("probed", "measured").Num("height").Num("bitDepth").Bool("dolbyVision")

reg.Func("onWatchlist", nil, rules.Bool, watchlistFn)
reg.Effect("route", rules.Str)

if err := reg.Err(); err != nil { /* first bad registration */ }
eng, err := profile.CompileRules(reg)
```

Start from `rank.CoreRegistry()` (jhin's attributes plus the checked trait
vocabulary); `rules.Core()` is the same without the trait value set, and
`rules.NewRegistry()` is empty, for the rare consumer that wants no
name-derived attributes at all.

## Tiers

A tier answers two questions at once: *how far can this value be trusted*,
and *does it exist for this release at all*. Declare one per data source:

```go
reg.Tier("measured", "a probed file")
```

The description is user-facing — it becomes the skip reason
(`skipped: needs a probed file`), so write it as the noun the rule needs.

A read of a tier is unknown for releases whose
[`TierPresent`](Go-Integration#supplying-facts) says no, and a rule is
skipped exactly when that unknown could have changed its outcome —
`resolution == "1080p" or probed.bitDepth == 10` still fires for an unprobed
1080p release. That contract — **a rule that cannot be answered never removes
a release** — is enforced by the engine; your only job is answering
`TierPresent` honestly.

The conventional names (`reported`, `community`, `measured`) are convention
only. jhin hard-codes none of them.

## Fields and namespaces

```go
reg.Field("sizeGB", rules.Num, "reported")
reg.Namespace("probed", "measured").Num("height").Str("dynamicRange").StrList("audioCodecs")
```

Types: `rules.Bool`, `rules.Num`, `rules.Str`, `rules.StrList`,
`rules.NumList`. A namespace groups fields under one prefix and one tier —
`probed.height` — and dotted paths are single names to the language, not
member access.

Registration is validated as it happens: duplicate paths, undeclared tiers
and invalid names set a sticky error that `Err()` (and `Compile`) report.

**Naming advice.** Names are user-facing API — renaming one breaks every
rule file that uses it. Prefer the units in the name (`sizeGB`, `ageDays`)
over ambiguous bareness (`size` — which jhin already uses for the name's own
size *text*). Avoid the [words with fixed meanings](Syntax-Reference#reserved-words).

### Closed value sets

When a text attribute's values are a known, finite set, declare them:

```go
reg.Field("avail.status", rules.Str, "community")
reg.Values("avail.status", "available", "unavailable", "unknown")
```

Now `avail.status == "avaliable"` is a save-time error with a suggestion
instead of a rule that silently never fires — the same protection `traits`
ships with. Only declare a set that is genuinely closed; a release group is
not, and a wrongly-declared set turns legitimate rules into errors.

## Functions

Anything the grammar deliberately cannot say, Go can:

```go
reg.Func("closerThan", []rules.Type{rules.Num, rules.Num}, rules.Bool, fn)
reg.Func("onWatchlist", nil, rules.Bool, fn)         // nil params = no arguments
reg.FuncTier("imdbRating", nil, rules.Num, "community", fn)
```

The signature is exact — the checker rejects calls with the wrong arity or
types at save time. `FuncTier` binds the function to a tier, so calling it
fails open exactly as reading one of that tier's fields would.

The implementation receives the release's `Facts` and the evaluated
arguments:

```go
func fn(f rules.Facts, args []rules.Value) (rules.Value, error)
```

Returning an error skips the rule (inconclusive, never destructive). A
compiled `Engine` may be shared across goroutines, so the function must be
safe for concurrent calls — and it runs per release per rule, so cache
anything slow behind it.

## Effects

An effect is an action jhin evaluates but does not interpret:

```go
reg.Effect("route", rules.Str)     // the type is what the rule's value must produce
reg.Effect("notify", rules.Bool)
```

A rule whose action is `route` shows up in the outcome as
`Effect{Name: "route", Value: …}` — routing, tagging, webhooks, whatever the
application invents, with no engine changes. Built-in action names
(`score`, `reject`, `limit`, `define`) are refused.

## Scopes

Scopes are opaque strings jhin lowercases and compares — `[movie]`,
`[series]`, `[anime]` mean whatever your application means by them via
`RankOptions.Kind`. There is nothing to register; just document the
vocabulary your app passes.

## Reporting the vocabulary

The registry reports what it holds, so a rule editor's completions or a
capabilities endpoint read the same vocabulary rules are checked against
rather than a copy that drifts:

```go
reg.Fields()        // every attribute path, sorted
reg.Lookup(path)    // one attribute's type, tier and value set
reg.TierDetails()   // every tier with the description a skip report uses
reg.Funcs()         // every callable name with its signature
```

`Funcs()` lists jhin's builtins as well as what you registered, each as a
`FuncInfo` with its parameters, result, form and tier. The overloaded names
come out once per shape: `count`, `any` and `none` are a *collection*
predicate over `(list, bool)` and an *aggregate* question over `(bool)`;
`all` is only the former, `exists` only the latter. A parameter of
`rules.Any` (as in `len` and `string`) takes any value, and an untyped list
takes a list of anything. `matched()` is not listed — it names a rule rather
than calling one. Types marshal to JSON as their names, so the list
serialises readably.

Report `rules.SyntaxVersion` alongside: it tracks the language, not the
release, and is the number a client should branch on.

## The guarantees you inherit

These hold for every registry, and they are the reason to extend the
registry rather than post-process results:

| Guarantee | Mechanism |
|---|---|
| A rule set that saved cannot fail later | All parsing, name resolution, typing, regex compilation and reference inlining happen in `Compile`. |
| An inconclusive rule never removes a release | A read of a missing tier is unknown, and a rule acts only when its outcome does not turn on it; runtime errors (division by zero, a failing `Func`) skip the rule too. |
| Rule order never matters | Result-set questions are computed once before any rule fires; references are copies; caps settle after sorting and count independently. |
| Hostile input cannot hang or crash a save | Source ≤ 128 KB, ≤ 20,000 tokens, nesting ≤ 96, reference expansion budgeted to 20,000 nodes and charged as it grows, evaluation ≤ 100,000 steps. Fuzzed continuously. |
| Scores cannot overflow | A payout clamps to ±2³⁰ and the total saturates there — exact arithmetic on every platform, 32-bit included. |
| One engine, many goroutines | `Compile` snapshots the registry; the engine and its trees are immutable from then on. |
| The library stays silent | No logging, ever. Failures come back as errors and data: `Rejections`, `RuleSkipped`, `Explain`. |

And the meta-guarantee: **zero runtime dependencies**. The lexer, parser,
checker and evaluator are hand-written in the `rules` package precisely so
that embedding jhin costs nothing but jhin.

## Why the grammar is closed

Every "can rules do X?" has one of two answers: it is expressible today, or
it is a registration — a field, a function, an effect. Never new syntax.
That policy is what keeps three promises at once: any rule file is checkable
by any jhin build (given the app's registry), the whole language stays small
enough to fuzz exhaustively, and documentation like this wiki can be
complete. If you find yourself wanting syntax, the escape hatch is
`reg.Func` — if Go can compute it, a rule can call it.
