# Translate Tech EN → CA

A Claude Code plugin for high-quality English-to-Catalan technical translation in software engineering, software architecture, programming, cloud infrastructure, DevOps, and artificial intelligence.

## Included skills

- `/translate-tech-en-ca:translate` translates English technical prose into Standard Catalan. It preserves code and formatting, and defaults to a natural professional translation.
- `/translate-tech-en-ca:terminology-review` compares an English source with its Catalan translation and reports terminology improvements in a compact table.

The plugin keeps terminology in `references/glossary.md`, separate from its instructions, so the glossary can grow without changing the translation workflow.

## Install

From GitHub:

```
/plugin marketplace add vilapuigvila/translate-tech
/plugin install translate-tech-en-ca@translate-tech
```

Or, to try it locally: `/plugin marketplace add /path/to/translate-tech`.

## Translation modes

Add one of the following to a translation request:

- `Technical literal translation`
- `Natural translation` (default)
- `Editorial translation`

## Use locally in Claude Code

From the directory containing this plugin, validate it and start Claude Code with it loaded:

```sh
claude plugin validate .
claude --plugin-dir .
```

Then invoke a skill, for example:

```text
/translate-tech-en-ca:translate

Translate this into Catalan:
The service uses dependency injection to provide a database client.
```

For a terminology audit, provide both the English original and the Catalan translation:

```text
/translate-tech-en-ca:terminology-review

Original English: ...
Catalan translation: ...
```

## Terminology sources

When a term needs verification and browsing is available, the skills prioritize TERMCAT, Optimot and the IEC, then Softcatalà and official vendor or project documentation. The plugin never invents sources or claims external verification it did not perform.
