The rule engine is built to tell you what happened: compile errors carry the
rule, line and column; skipped rules carry a reason; every rejection is
recorded on the release it removed. This page maps the messages — and the
silences — back to causes.

## A rule never fires

In rough order of likelihood:

**Case, or the wrong spelling of a value.** Text comparison is
case-sensitive, and rules see the parser's raw values — `codec` is `"hevc"`,
never `"HEVC"` or `"x265"`; the group is `"FraMeSToR"` exactly as released.
Check what a real title parses to:

```console
$ jhin parse --no-normalize "Frieren.S01E12.1080p.BluRay.10bit.Dual.Audio.x265-GRP"
{"bit_depth":"10bit","codec":"hevc","dual_audio":true,"dubbed":true, … }
```

Fixes: use [`traits`](Attributes#traits--the-rankers-own-detection) (already
canonical, and typos are compile errors), or `lower(…)`, or a `(?i)` regex.

**An absent value reading as zero.** A name with no year has `year == 0`, so
`year < 2016` condemns every undated release. Guard it:
`year > 0 and year < 2016`. The same applies to empty text (`""`) and empty
lists.

**The release never reached the rules.** A release the profile's own filters
rejected still shows in output (marked rejected), but no amount of rule
points revives it. Check its rejection list for entries without the `rule:`
prefix — those came from the profile's filters, not from rules.

**The rule is scoped and the search is not.** A `[movie]` rule fires only
when the application says the search *is* for a movie. A search with no kind
runs only unscoped rules.

**It's `[off]`.** It happens. Note that a disabled rule also makes every
`matched("…")` reference to it false.

**Dual audio, and how it is spelled.** The trait is `dualaudio` and the
field is `dualAudio`; `dual_audio` is neither, and writing it is a compile
error that names the right spelling. `dubbed` is a different question — it
is "this carries a dub", where `dualAudio` is "this carries two or more
audio tracks", so a plain single-track dub sets `dubbed` alone.

## A rule shows up as skipped

Skipping is deliberate: a rule that cannot be answered for this release is
reported instead of being guessed at. The reasons:

| Reason | Meaning |
|---|---|
| `needs a probed file` (or another tier's description) | The rule's outcome turns on a [confidence tier](Attributes#confidence-tiers) this release carries nothing in — in the condition, the score or the grouping. Not an error — the rule will fire for releases that have the data. If only one branch of an `or` needs the tier, the rule still fires when the other branch holds. |
| `asks about the result set, and nothing in it could answer` | The rule uses `count`/`exists`/`none` over data no release in this set can answer — e.g. a probe condition on a fresh search where nothing was probed. |
| `the score could not be worked out: …` | The score expression failed at runtime — usually a division by a value that turned out to be zero. |
| `the grouping could not be worked out: …` | Same, for a `keep … per` grouping. |

The rule of the house: **an inconclusive rule never removes a release.**
Anything that cannot be evaluated skips; only a condition that affirmatively
holds acts.

## The save failed

Compilation is strict on purpose — a rule set that saved will not fail later.
The messages name the rule; positions are line and column within its
condition.

| Message | Cause and fix |
|---|---|
| `unknown attribute "resolutoin" (did you mean "resolution"?)` | Typo'd name. The [Attributes](Attributes) page has the full list. |
| `traits never holds "remuxx" (did you mean "remux"?)` | The value, not the name, is the typo. Traits are a closed vocabulary. |
| `cannot compare num with string` | Type mismatch: `year > "2016"`. Drop the quotes, or convert with `num(…)`. |
| `and joins yes/no values, got …` | Something that is not a condition on one side of `and`/`or` — often a bare attribute that is text, not a flag. |
| `comparisons do not chain; parenthesise the one you mean` | `1000 < grabs < 2000` — write `grabs > 1000 and grabs < 2000`. |
| `bad pattern "…"` | The `matches` regex does not compile. RE2 has no lookahead — express the exception as a second condition instead. |
| `matched("X") names no rule` | The referenced rule does not exist — the name must match exactly, including case. |
| `matched("X") is ambiguous: two rules share that name` | Rename one. |
| `matched("X") closes a loop: A → B → A` | Two rules referencing each other cannot both be defined first. Restate one without the reference. |
| `another rule already has this name` | Enabled rules need distinct names — everything a rule does is reported under its name. |
| `expected \`Name: action if condition\`` | A line the text form cannot read — usually a missing colon, or a continuation line that is not indented. |
| `no condition: a rule needs \`if <condition>\`` | The `if` went missing. A rule that should always apply is `… if true`. |
| `a string cannot continue on the next line; write \n for a line break` | A quote left open, or a deliberate multi-line string. Rules are one line per rule; `\n` spells a line break. |
| `keep needs a number, e.g. \`keep 3\`` | `keep` without a count. |

## "profile uses rule syntax N, this build understands M — upgrade jhin"

The profile records the rule-language version it was written against
(`"syntax"` in the JSON). A profile from a newer jhin is refused whole with
this message rather than half-understood — a condition using syntax an old
build has never heard of would otherwise surface as a confusing "unknown
attribute" somewhere misleading. The fix is what it says: update the
application (or jhin itself).

## Surprising, but correct

- **Rule order never matters.** Result-set counts are taken before any rule
  fires, references are resolved by copying, and caps are settled after
  sorting. Reordering a rule file changes nothing but readability.
- **A rejected release still shows its score.** Ranking is always computed,
  even for releases that are filtered out — that is what makes "why was this
  rejected *and* how would it have ranked" answerable.
- **`exists(…)` ignores releases the profile rejected.** "A remux exists" is
  false when the only remux was thrown out as trash or for its language — it
  is not on offer, so it does not count.
- **Caps pick winners after all scoring.** `keep 2` keeps the best two by
  final score, not the first two the indexer returned.
- **`define` rules pay nothing and never appear in a breakdown**, no matter
  what points look like they should flow through a `matched()` reference.
  References copy the *condition* only.
- **Rule points count toward the profile's minimum rank.** A big penalty can
  push a release under the floor; a big bonus can rescue one.

## Getting eyes on a decision

```console
$ jhin parse --no-normalize "<title>"     # what the rules will see
$ jhin rules check my.rules               # does it compile; what does each rule do
$ jhin rules fmt my.rules                 # canonical form (comments are not kept)
$ jhin rank --rules my.rules --all --json "<title>" …   # full verdicts, scores, skips, rejections
```

`--all` keeps rejected releases in the output so you can read their rejection
lists; `--json` includes rule matches, skips and effects per release.
