---
name: terminology-review
description: Review an English-to-Catalan or English-to-Spanish technical translation for inaccurate or inconsistent terminology. Use when the user asks to check, improve, or audit a Catalan or Spanish technical translation.
argument-hint: "<English original> <translation>"
allowed-tools: WebSearch WebFetch
model: claude-haiku-5-5
effort: high
---

# Technical Translation Terminology Review

Review the supplied English source and its translation for technical terminology quality in software engineering, architecture, programming, cloud, DevOps, and AI.

## Target language

Detect the target language from the translation (`ca` Catalan or `es` Spain Spanish); if the request names it, use that. If the translation is in neither, say so. Then read the rules for that language:

- Catalan: [references/ca.md](../../references/ca.md) and [references/glossary-ca.md](../../references/glossary-ca.md).
- Spanish: [references/es.md](../../references/es.md) and [references/glossary-es.md](../../references/glossary-es.md).

Use the same linguistic and technical standards as the `translate` skill, including the glossary for that language. Write the review output in that language, using the table headers, altered-elements heading and no-issues line given in its language file. Preserve correct terms; do not propose changes merely to prefer a personal style.

## Review method

1. Compare the English source and the translation in context.
2. Identify terms that are incorrect, misleading, inconsistent, unnecessarily literal, or less suitable than an established alternative.
3. Check whether code, identifiers, commands, framework names, paths, and other protected technical elements were altered. Report such alterations separately under the altered-elements heading from the language file.
4. Where a term is novel, ambiguous, or contested and web access is available, verify it using the authority order in the language file. Do not manufacture sources or claim verification that did not happen.
5. Prefer keeping English terminology when no natural, established equivalent in the target language exists.

## Output

Return a Markdown table only when improvements are needed, with the five columns from the language file, in this order: original English term, current term in the translation, recommendation, reason, reference source.

For the source column, name an authoritative source only when you actually consulted it; otherwise write `—`.

After the table, include the altered-elements heading from the language file only if protected technical elements were changed. List each issue briefly.

If no terminology or protected-element issues are found, reply exactly with the no-issues line from the language file.
