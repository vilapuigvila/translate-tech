# Translate Tech EN → CA / ES

A Claude Code plugin for high-quality English-to-Catalan and English-to-Spanish technical translation in software engineering, software architecture, programming, cloud infrastructure, DevOps, and artificial intelligence.

## Included skills

- `/translate-tech:translate` translates English technical prose into Catalan (default) or Spain Spanish. It preserves code and formatting, and defaults to a natural professional translation.
- `/translate-tech:terminology-review` compares an English source with its Catalan or Spanish translation and reports terminology improvements in a compact table. It detects the language from the translation and writes its output in that language.

Language rules and terminology live in `references/` (`ca.md`, `es.md`, `glossary-ca.md`, `glossary-es.md`), separate from the skill instructions, so glossaries can grow without changing the workflow.

## Install

From GitHub:

```
/plugin marketplace add vilapuigvila/translate-tech
/plugin install translate-tech@translate-tech
```

Or, to try it locally: `/plugin marketplace add /path/to/translate-tech`.

### Upgrading from 1.x

The plugin was renamed in 2.0.0 (the 1.x name had the `-en-ca` suffix). Uninstall the old one and install the new one:

```
/plugin install translate-tech@translate-tech
```

Skills are now invoked as `/translate-tech:translate` and `/translate-tech:terminology-review`. Catalan behaviour is unchanged.

## Choosing the target language

Name the target language in the request, as a code or a word:

- `ca` (also Catalan, català): the default when no language is named.
- `es` (also Spanish, español, castellano): Spain (peninsular) Spanish. If you name another variety, the skill follows it.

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

Then invoke a skill, for example (Catalan, the default):

```text
/translate-tech:translate

Translate this into Catalan:
The service uses dependency injection to provide a database client.
```

Spanish:

```text
/translate-tech:translate es

Translate this into Spanish:
The service uses dependency injection to provide a database client.
```

Expected: `El servicio usa inyección de dependencias para proporcionar un cliente de base de datos.`

For a terminology audit, provide both the English original and the translation:

```text
/translate-tech:terminology-review

Original English: ...
Translation (Catalan or Spanish): ...
```

## Terminology sources

When a term needs verification and browsing is available, the skills use an authority order per language. The plugin never invents sources or claims external verification it did not perform.

- Catalan: TERMCAT, then Optimot and the IEC, then Softcatalà, then official vendor or project documentation.
- Spanish: RAE (DLE, DPD, Ortografía), then FundéuRAE, then official vendor or project documentation.
