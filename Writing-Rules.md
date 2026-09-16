A rule is one line of text: a name, an action, and a condition.

```
DV without fallback: reject if dolbyVision and not hdrFallback
```

When the condition holds for a release, the action happens. Everything else —
[the expression language](Syntax-Reference), [the attributes](Attributes),
[the recipes](Recipes) — is a variation on that line.

Rules exist for the things a keyword list cannot say: a threshold with an
exception, a score computed from a value, a rejection that depends on what
else the search returned. If your application exposes a rules box or a rules
file, this page is how to fill it.

## Your first rules file

```
# Comment lines start with # or //. Blank lines separate rules.

No CAMs:            reject if "cam" in traits
Remux worship:      score 4000 if "remux" in traits
DV needs fallback:  reject if dolbyVision and not hdrFallback
Best 2 per flavour: keep 2 per resolution + " " + quality if true
```

If you have the `jhin` command-line tool, check the file and try it before
trusting it with a search:

```console
$ jhin rules check my.rules
4 rules, 4 act
  reject     No CAMs
  score      Remux worship
  reject     DV needs fallback
  keep       Best 2 per flavour

$ jhin rank --rules my.rules "Dune.2021.2160p.UHD.BluRay.REMUX.DV.HDR10.HEVC-FraMeSToR"
```

Rules are checked when they are saved, not when a search runs. A typo'd
attribute, a value the attribute can never hold, a type mismatch — each one
fails the save with the rule's name, the line and the column, usually with a
"did you mean" suggestion. A rule set that saved cleanly will not surprise you
later with a syntax error.

## The shape of a rule

```
Name [scope] [off]: action if condition
```

| Part | Meaning |
|---|---|
| `Name` | Identifies the rule in score breakdowns and to [`matched()`](Syntax-Reference#referring-to-another-rule--matched). One line; must be unique among enabled rules. |
| `[scope]` | Optional. Content kinds this rule applies to: `[movie]`, `[movie, series]`. The words are defined by your application; jhin only matches them. A rule without a scope applies to everything. |
| `[off]` | Optional. Disables the rule without deleting it. `[disabled]` means the same. A disabled rule is never compiled, so a half-written one cannot block a save. Because these two words are reserved, a scope cannot be named `off` or `disabled`. |
| `action` | What happens when the condition holds — see below. |
| `condition` | Any yes/no expression from the [Syntax Reference](Syntax-Reference). |

The brackets can appear in either order: `Name [movie] [off]:` and
`Name [off] [movie]:` mean the same thing.

## The actions

### `score` — add points

```
Atmos bonus: score 800 if "atmos" in traits
Old penalty: score -500 if year > 0 and year < 2000
```

The amount is an **expression**, not just a number, so points can be computed
from the release:

```
Seeders:    score min(grabs, 200) * 15                  if grabs > 0
Sweet spot: score 2000 - abs(sizeGB - 4) * 300          if sizeGB > 0
Tiered:     score resolution == "2160p" ? 3000 : 500    if true
```

(`grabs` and `sizeGB` are examples of attributes an application adds — see
[Attributes](Attributes#what-your-application-adds).)

Rule points are part of the final rank. If the profile sets a minimum rank, a
rule can sink a release below it or lift one over it.

### `reject` — remove the release

```
No screeners: reject if "screener" in traits
```

The release is filtered out, and its rejection list records `rule:No screeners`
so the decision is traceable.

### `keep` — cap how many survive

```
Best three 4K:  keep 3 if resolution == "2160p"
Per flavour:    keep 2 per resolution + " " + quality if true
```

"At most three of these" is decided by **final score order** — which three are
best is only known after all points are in. The survivors are the best
matching releases by final score, not the first ones the indexer returned.

The `per <grouping>` form counts the cap separately for every distinct value
of the grouping, which replaces a stack of near-identical rules with one.
Releases something else already rejected hold no slot, and caps count
independently of each other, so neither rule order nor cap order changes who
survives.

### `define` — a named condition, nothing more

```
UHD T1: define if group in ["FraMeSToR", "W4NK3R"]
```

A `define` rule never scores, never rejects, and never appears in a breakdown.
It exists to be referenced by name:

```
Trusted 4K: score 3000 if resolution == "2160p" and matched("UHD T1")
```

Edit the `UHD T1` list and every rule that references it follows. See
[the Syntax Reference](Syntax-Reference#referring-to-another-rule--matched)
for how references behave.

### Anything else — an application action

An application can register its own actions. The rule supplies a value; the
application decides what it means:

```
Route UHD: route "uhd-box" if resolution == "2160p"
```

Your application's documentation says which actions it registers, if any.

## Long conditions

A condition that outgrows one line continues on indented lines. Rule names
start at the left margin, so indentation is all that marks a continuation,
and a blank line ends the rule:

```
Untrusted UHD encode: reject if
    resolution == "2160p" and "bluray" in traits
    and not (matched("UHD T1") or matched("UHD T2"))
    and exists(resolution == "2160p" and "remux" in traits)
```

One thing cannot span lines: a quoted string. Write `\n` inside the string if
you genuinely need a line break in a value (release names never contain one).

## Asking about the whole result set

Everything above judges one release at a time. Three functions judge the
**set of results** instead, which turns an unconditional rejection into a
conditional one:

```
Bad upscale: reject if upscaled and exists(resolution == "2160p" and "remux" in traits)
Scarce 4K:   score 500 if count(resolution == "2160p") < 3
No WEB yet:  score 200 if none(quality == "WEB-DL")
```

The first rule reads: *reject the upscale, but only when a real 4K remux
actually turned up to replace it.* When the upscale is all there is, it
survives — it is the best you can get.

The set these functions see is every release the profile's own filters let
through, counted once before any rule fires. Three consequences:

- A release the profile already rejected — wrong language, trash — is not
  "something better", and does not count.
- A rule that rejects can never change what another rule counted, so **the
  order of your rules never matters**.
- Two rules asking the same question share one answer.

## Rules that read data beyond the name

An application can feed rules more than the release name says: indexer data
(size, age, grab counts), probe results, availability. Those attributes
belong to **confidence tiers**, and a rule that reads a tier fails open:

> **A rule whose outcome turns on data this release does not have is
> skipped, not run.**

`probed.bitDepth >= 10` does not run against a release nobody probed —
it is reported as skipped ("needs a probed file"), and the release is judged
by the rules that *can* answer. Without this, one probe rule would wipe out
every unprobed release by comparing missing values as zero.

Only the outcome has to be in doubt. A read of missing data is *unknown*,
and `and`/`or` settle it when the other side can:

| Condition, on an unprobed 1080p release | Outcome |
|---|---|
| `resolution == "1080p" or probed.bitDepth == 10` | fires |
| `resolution == "720p" or probed.bitDepth == 10` | skipped |
| `resolution == "1080p" and probed.bitDepth == 10` | skipped |
| `resolution == "720p" and probed.bitDepth == 10` | does not fire |
| `not probed.dolbyVision` | skipped |

So "reward this, or that as a fallback" is one rule:

```
Good enough: score 500 if "remux" in traits or probed.bitDepth == 10
```

pays out on the name alone for an unprobed remux, and is skipped only for a
non-remux, where the probe would have decided. The same reading applies to
a score expression, a `keep … per` grouping, a function bound to a tier and
the inside of `exists`/`count`/`none`.

The practical consequence: a rule over probe data can reward probed releases
or remove probed releases, but can never demote everything else by omission.
See [Attributes](Attributes#confidence-tiers) for the tier vocabulary.

## The JSON form

Some applications store rules inside a profile as JSON rather than text. The
fields correspond one to one:

```json
{
  "rules": [
    {
      "name": "Untrusted 4K",
      "action": "reject",
      "when": "resolution == \"2160p\" and not matched(\"UHD T1\")",
      "scope": ["movie"]
    },
    { "name": "Seeders", "when": "grabs > 0", "score": "min(grabs, 200) * 15" },
    { "name": "Best 2", "action": "limit", "count": 2, "group_by": "resolution", "when": "true" },
    { "name": "UHD T1", "action": "define", "when": "group in [\"FraMeSToR\"]" },
    { "name": "Old idea", "when": "proper", "score": "50", "enabled": false }
  ],
  "syntax": 1
}
```

| Key | Text-form equivalent |
|---|---|
| `name` | the part before the colon |
| `action` | `score` (default when empty) · `reject` · `limit` · `define` · an application action |
| `when` | the condition after `if` |
| `score` | the expression after `score`, or the value for an application action |
| `count`, `group_by` | `keep <count> per <group_by>` |
| `scope` | the `[...]` bracket |
| `enabled` | `false` is the `[off]` bracket |
| `syntax` | the rule-language version this profile was written against — see [Troubleshooting](Troubleshooting#the-profile-says-upgrade-jhin) |

## What you get back

Applications that show their work surface these per release; the names below
are jhin's, and app UIs usually mirror them:

- **Rule matches** — which rules paid out, how many points, and the score
  expression that produced them.
- **Skipped rules** — which rules did not run and why ("needs a probed
  file", "asks about the result set, and nothing in it could answer").
- **Rejections** — every reason a release was removed; rule rejections are
  prefixed `rule:`.
- **Effects** — application actions that fired, with their values.

When a result surprises you, the answer is in one of those four lists —
see [Troubleshooting](Troubleshooting).
