# jhin

jhin parses, ranks, filters and sorts torrent release names. It has zero
runtime dependencies, and applications built on it can be tuned with **rules**
— conditions written as configuration, in a small expression language this
wiki documents completely.

## Writing rules

You use an application built on jhin — StreamNZB or another — and you want to
change what it picks. No Go required.

| Page | What it covers |
|---|---|
| [Writing Rules](Writing-Rules) | Start here. What a rule is, the actions, the file format, checking your work. |
| [Syntax Reference](Syntax-Reference) | The complete expression language: every operator, function, literal form and limit. |
| [Attributes](Attributes) | Every value a rule can read, with the exact spellings the parser produces. |
| [Recipes](Recipes) | Working rules for real situations, ready to paste and adapt. |
| [Troubleshooting](Troubleshooting) | Why a rule did not fire, what the error messages mean, the mistakes everyone makes once. |

Pointing an AI assistant at this wiki works: the [Syntax Reference](Syntax-Reference)
and [Attributes](Attributes) pages are written to be complete and unambiguous,
so an assistant that has read them can write valid rules.

## Building on jhin

You are writing the application: embedding the parser and ranker, wiring the
rule engine, registering your own facts.

| Page | What it covers |
|---|---|
| [Go Integration](Go-Integration) | Parse, rank, sort; compiling and attaching a rule engine; reading the outcome. |
| [Extending the Registry](Extending-the-Registry) | Your own attributes, confidence tiers, functions and effects — and the guarantees the engine keeps while you do. |

In-repo documentation: [README](https://github.com/dreulavelle/jhin#readme) ·
[rules reference](https://github.com/dreulavelle/jhin/blob/main/docs/rules.md) ·
[benchmarks](https://github.com/dreulavelle/jhin/blob/main/docs/benchmark.md)
