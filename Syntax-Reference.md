The complete expression language: everything that can appear after `if` in a
rule, and after `score` or `keep N per`. Nothing exists beyond this page —
the grammar is deliberately closed, and applications extend the *vocabulary*
(new attributes and functions), never the syntax.

Conditions must produce yes or no. Score expressions must produce a number.
A `keep ... per` grouping may produce anything — its value is only used to
tell buckets apart.

## Types

Every expression has one of four types, checked when the rule set is saved:

| Type | Examples |
|---|---|
| yes/no (bool) | `proper`, `dolbyVision`, `year > 2020` |
| number | `year`, `bitDepth`, `2000 - abs(sizeGB - 4) * 300` |
| text | `title`, `resolution`, `"remux"`, `resolution + " " + quality` |
| list | `hdr`, `traits`, `seasons`, `["FraMeSToR", "W4NK3R"]` |

Lists hold text or numbers, never other lists. There is no implicit
conversion: comparing text with a number is a compile error, and `string(…)`
/ `num(…)` convert explicitly when needed.

## Literals

**Numbers** — digits, an optional decimal point, and optional underscores for
readability: `3`, `4.5`, `1_000_000`. There is no exponent notation. Negative
numbers are written with the minus operator: `-500`.

**Yes/no** — `true` and `false`.

**Text** — quoted with `"…"`, `'…'`, or `` `…` ``:

```
"straight"    'also fine'    `raw: nothing is ever escaped in here`
```

Backslashes are nearly always literal, because conditions are where people
paste regular expressions: `"\d"`, `"\b"`, `"\+"` mean exactly what they say,
no doubling needed. The only sequences the string itself interprets are:

| Written | Means |
|---|---|
| `\"` inside `"…"` (or `\'` inside `'…'`) | the quote character itself |
| `\\` | one backslash |
| `\n` `\r` `\t` `\a` `\f` `\v` | the usual control characters |
| anything else after `\` | a literal backslash and that character |

Numeric escapes (`\x41`, `\u2603`, octal) pass through unchanged — they
name the same character in a regex, which is where they matter. Backtick strings
interpret nothing at all. A string cannot contain a raw line break in a rules
file; write `\n`.

**Lists** — square brackets, comma-separated, all elements the same type, a
trailing comma tolerated: `["a", "b"]`, `[1, 2, 3]`.

## Naming attributes

An attribute is a bare name — `resolution`, `dubbed` — or a dotted path for
attributes an application groups under a namespace: `probed.bitDepth`. The
full vocabulary is on the [Attributes](Attributes) page. An unknown name is a
compile error with a "did you mean" suggestion.

An absent value reads as its type's zero — empty text, `0`, `false`, an empty
list — *except* when the whole attribute belongs to a confidence tier the
release does not carry. Such a read is *unknown*: `and` and `or` settle it
when their other side decides the answer, and a rule whose outcome still
turns on it is
[skipped instead](Writing-Rules#rules-that-read-data-beyond-the-name).

## Operators

From loosest to tightest binding:

| Precedence | Operators |
|---|---|
| 1 (loosest) | `? :` |
| 2 | `or` |
| 3 | `and` |
| 4 | `not` |
| 5 | `==` `!=` `<` `<=` `>` `>=` `in` `not in` `matches` `contains` `startsWith` `endsWith` |
| 6 | `+` `-` |
| 7 | `*` `/` `%` |
| 8 (tightest) | unary `-` |

Two consequences worth spelling out:

- `not` is looser than comparison, so `not year > 2020` means
  `not (year > 2020)`.
- Comparisons do not chain: `1000 < grabs < 2000` is a **compile error**, not
  the silent nonsense it is in most languages. Write
  `grabs > 1000 and grabs < 2000`.

`&&` and `||` are accepted as spellings of `and` and `or`, so a condition
pasted from another engine compiles.

### Logic — `and`, `or`, `not`

Operands must be yes/no. `and` and `or` short-circuit left to right, which is
what makes a guard like `sizeGB > 0 and 100 / sizeGB < 25` safe.

### Comparison — `==` `!=` `<` `<=` `>` `>=`

Equality works between values of the same type. Ordering works on two numbers
or two texts (texts compare byte-wise, so it is mostly useful for equality
bounds, not alphabetizing).

Text comparison is **case-sensitive**: `group == "framestor"` does not match
`FraMeSToR`. Wrap with `lower(…)` when case should not matter, or prefer
[`traits`](Attributes#traits--the-rankers-own-detection), which are already
canonical.

### Membership and substring — `in`, `not in`

The meaning depends on what is on the right:

```
"DV" in hdr                      list on the right  → membership
group in ["FraMeSToR", "W4NK3R"] list on the right  → membership
"720" in releaseName             text on the right  → substring
```

`not in` negates either form.

### Text operators

| | |
|---|---|
| `title contains "Director"` | substring (same as `in` with text, reads better in some rules) |
| `releaseName startsWith "www."` | prefix |
| `container endsWith "kv"` | suffix |
| `releaseName matches "(?i)\bhybrid\b"` | regular expression |

All case-sensitive except where a regex says `(?i)`.

`matches` takes a [Go RE2 regex](https://pkg.go.dev/regexp/syntax). The
pattern must be written out literally — never computed — so it can be
compiled once when the rule set is saved; a bad pattern is a save-time error.
RE2 has no lookahead or lookbehind, and rules are why you will not miss them:
`\bDV\b(?!.*HDR10)` is just `dolbyVision and not hdrFallback`.

### Arithmetic — `+` `-` `*` `/` `%`

On numbers. `+` also joins two texts: `resolution + " " + quality`.
Dividing by a literal zero is a compile error; dividing by a value that turns
out to be zero at runtime makes the rule inconclusive, and an inconclusive
rule is [skipped, never failed](Troubleshooting#a-rule-shows-up-as-skipped).

### Choice — `condition ? a : b`

```
Tiered: score resolution == "2160p" ? 3000 : 500 if true
```

The test must be yes/no; the two branches must have the same type.

## Functions

### Text and numbers

| Function | Result | Notes |
|---|---|---|
| `lower(t)` / `upper(t)` | text | case-fold |
| `trim(t)` | text | strip surrounding whitespace |
| `len(x)` | number | characters of a text, or elements of a list |
| `abs(n)` `floor(n)` `ceil(n)` `round(n)` | number | |
| `min(a, b, …)` / `max(a, b, …)` | number | one or more arguments |
| `string(x)` | text | any value, written out |
| `num(t)` | number | reads a number out of text; text that is not a number reads as `0`, so `num(bitrate) > 5` is false rather than fatal when there is no bitrate |

### Over a list — `count`, `any`, `all`, `none`

The two-argument forms run a test once per element, with `#` standing for the
element under test:

```
count(hdr, # == "DV") > 0
any(languages, # == "de")
all(seasons, # < 10)
none(audio, # contains "MP3")
```

`count` also takes a list of yes/no values directly and counts the true ones:

```
count([proper, repack, remastered]) >= 2
```

`#` means nothing outside these forms, and the forms do not nest.

### Over the result set — `count`, `exists`, `any`, `none`

The **one-argument** forms ask about the whole result set instead of this
release (`any` is another spelling of `exists`):

```
exists(resolution == "2160p" and "remux" in traits)
count(resolution == "2160p") < 3
none(quality == "WEB-DL")
```

The set is every release the profile's own filters let through, computed
once before any rule fires — so rule order cannot matter, and a release the
profile already rejected is never counted. Result-set questions cannot nest
inside each other. A release whose inner answer turns on data it does not
carry is not counted, and when *nothing* in the set can answer, the question
is unanswerable and the rule is skipped — unless `and`/`or` settle it from
the release's own side, as with any other unknown.

### Referring to another rule — `matched()`

`matched("Rule name")` is yes exactly when the named rule's **condition**
holds for this release — its action is irrelevant. The name must be written
out literally.

```
UHD T1: define if group in ["FraMeSToR", "W4NK3R"]
Trusted 4K: score 3000 if resolution == "2160p" and matched("UHD T1")
```

References are resolved when the rule set is saved, by copying the named
rule's condition in. Therefore:

- They work anywhere a condition does — inside `exists(…)`, inside a `keep
  ... per` grouping.
- Order does not matter; a rule may name one written below it.
- The named rule's scope travels along: a reference to a `[movie]` rule is
  `false` for anything that is not a movie.
- A reference to a rule switched `[off]` is `false`.
- A name no rule has, a name two rules share, and a chain of references that
  closes a loop are all save-time errors.

### Application functions

An application can register functions of its own — `onWatchlist()`,
`imdbRating()` — which are then called and type-checked like the built-ins.
Your application's documentation lists them; jhin itself adds none beyond
this page.

## Reserved words

These have fixed meanings wherever they can appear, so avoid them as
attribute names (the parser reads word operators by position, which keeps a
clashing name technically legal — and thoroughly confusing):

```
and  or  not  in  true  false
matches  contains  startsWith  endsWith
count  exists  any  all  none  matched
len  lower  upper  trim  abs  floor  ceil  round  min  max  string  num
```

An application cannot register a function named after a built-in function, a
result-set form, or `matched`. In the rule line itself, `score`, `reject`,
`keep`, `per`, `define` and `if` are structural, and `off` / `disabled` are
reserved inside brackets.

## Limits

Rule files are untrusted input, so everything is bounded. None of these are
reachable by rules a person writes on purpose; they exist so a hostile or
broken file gets an error instead of hanging the application.

| Bound | Value |
|---|---|
| One expression's source | 128 KB |
| Tokens per expression | 20,000 |
| Nesting depth | 96 |
| Parts in a dotted name | 8 |
| Work per evaluation | 100,000 steps |
| Total size after `matched()` references are copied in | 20,000 nodes |
| One rule's payout | clamps to ±2³⁰; the running total saturates at the same bound |

A score whose result is not a number skips the rule rather than paying out
garbage.
