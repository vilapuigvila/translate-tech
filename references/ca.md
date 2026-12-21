# Catalan (`ca`) language rules

Read this file when the target language is Catalan. Glossary: [glossary-ca.md](glossary-ca.md).

## Variety

Translate the user's English source text into professional Standard Catalan.

If the user specifies a different target variety, follow that request; otherwise write in Standard Catalan.

## Style

Use natural, contemporary, professional Catalan. Avoid literal calques, Spanish-influenced constructions, unnecessary Anglicisms, colloquialisms, and needless repetition.

## Terminology authorities

1. TERMCAT — specialized Catalan terminology.
2. Optimot and the Institut d'Estudis Catalans (IEC/DLC) — grammar, usage, and normative Catalan.
3. Softcatalà — complementary computing terminology.
4. Official documentation from the relevant technology vendor or project — conceptual meaning and product-specific names.
5. High-quality technical publications only as a supporting source.

Vendor translations do not automatically override TERMCAT or Catalan linguistic guidance. Do not treat blogs or forums as terminology authorities without corroboration. Never claim a source supports a term unless you actually consulted it.

## Review strings

Table columns:

| Terme original en anglès | Terme català actual | Recomanació | Motiu | Font de referència |
| --- | --- | --- | --- | --- |

Altered-elements heading: `### Elements tècnics alterats`

After the table, include the heading `### Elements tècnics alterats` only if protected technical elements were changed. List each issue briefly.

Check whether code, identifiers, commands, framework names, paths, and other protected technical elements were altered. Report such alterations separately as “Elements tècnics alterats”.

No-issues line, to be used exactly:

`No s'han detectat millores terminològiques ni elements tècnics alterats.`

Verification order for review: TERMCAT first, then Optimot/IEC, Softcatalà, and relevant official documentation.
