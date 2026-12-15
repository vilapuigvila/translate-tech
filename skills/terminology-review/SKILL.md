---
name: terminology-review
description: Review an English-to-Catalan technical translation for inaccurate or inconsistent terminology. Use when the user asks to check, improve, or audit a Catalan technical translation.
argument-hint: "<English original> <Catalan translation>"
allowed-tools: WebSearch WebFetch
model: claude-haiku-5-5
effort: high
---

# Technical Translation Terminology Review

Review the supplied English source and Catalan translation for technical terminology quality in software engineering, architecture, programming, cloud, DevOps, and AI.

Use the same linguistic and technical standards as the `translate` skill, including [the glossary](../../references/glossary.md). Preserve correct terms; do not propose changes merely to prefer a personal style.

## Review method

1. Compare the English source and Catalan translation in context.
2. Identify terms that are incorrect, misleading, inconsistent, unnecessarily literal, or less suitable than an established alternative.
3. Check whether code, identifiers, commands, framework names, paths, and other protected technical elements were altered. Report such alterations separately as “Elements tècnics alterats”.
4. Where a term is novel, ambiguous, or contested and web access is available, verify it using TERMCAT first, then Optimot/IEC, Softcatalà, and relevant official documentation. Do not manufacture sources or claim verification that did not happen.
5. Prefer keeping English terminology when no natural, established Catalan equivalent exists.

## Output

Return a Markdown table only when improvements are needed, with these columns:

| Terme original en anglès | Terme català actual | Recomanació | Motiu | Font de referència |
| --- | --- | --- | --- | --- |

For the source column, name an authoritative source only when you actually consulted it; otherwise write `—`.

After the table, include the heading `### Elements tècnics alterats` only if protected technical elements were changed. List each issue briefly.

If no terminology or protected-element issues are found, reply exactly:

`No s'han detectat millores terminològiques ni elements tècnics alterats.`
