---
license: other
license_name: indohealth-nlp-vol3
language:
- en
- id
task_categories:
- translation
tags:
- medical
- indonesian
- nlp
- translation
- healthcare
- dataset
- bilingual-corpus
- llm
pretty_name: IndoHealth-NLP PubMed EN-ID Vol. 3 — Free Sample (150 pairs)
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: train
    path: vol3_sample_150_clean.csv
- config_name: glossary
  data_files:
  - split: train
    path: Medical_Glossary_EN_ID.csv
---

# IndoHealth-NLP PubMed Bilingual Medical Corpus EN–ID Vol. 3 — Free Sample

By Moh. Nafik / IndoHealth-NLP — https://www.linkedin.com/in/indohealth-nlp

This repository is the **free sample** (150 pairs) of Vol. 3. The full
editions are sold on Gumroad: **Commercial Edition 3,238 pairs** and
**Research Edition 3,919 pairs**(US$29).
[Buy the full dataset on Gumroad](https://3929431511879.gumroad.com/l/bjkeqc)

## What is in this sample

- `vol3_sample_150_clean.csv` — 150 aligned English–Indonesian medical
  abstract summary pairs, drawn only from the licence-clean subset
  (source articles licensed CC BY / CC0 / CC BY-SA), stratified by
  publication year, all 18 medical domains represented.
- `Medical_Glossary_EN_ID.csv` — free companion glossary (34 entries).
- `LICENSE` — full licence terms for sample and paid editions.

Columns: `Inggris_Ringkasan` (English summary), `Indonesia_Terjemahan`
(Indonesian translation), `Bahasa_Sumber` = English, `Bahasa_Target` =
Indonesian, `Domain` (18 medical areas, MeSH-based assignment).

## How Vol. 3 was built

5,000 pairs were produced from PubMed Central abstracts (2021–2026,
stratified), each row a structured English summary with a faithful
Indonesian translation. Quality control actually performed:

- 100% content audit of every production batch (99 batches × 50 + 50 pilot)
  against the source abstract; fatal errors corrected, non-medical or
  non-English-primary sources excluded and replaced.
- Deterministic gates on all 5,000 final rows: 0 unresolved gate failures
  (2 documented false-positive flags, verified correct in the data).
- Closing audit: 100 purely random rows (documented seed) re-audited —
  0 fatal findings.
- Per-row source-licence audit of all 5,000 source articles. The paid
  editions include only rows whose source licence permits sharing a
  translation: Commercial 3,238 pairs (CC BY/CC0/CC BY-SA sources),
  Research 3,919 pairs (adds CC BY-NC/CC BY-NC-SA, non-commercial use
  only). 1,081 rows under no-derivatives or unclear licences are excluded
  from both editions. An attribution manifest (row → PMCID → source
  licence) is included in the paid package.

We do not claim "0% error" in absolute terms. The claim is exactly:
0 fatal findings in the closing random-sample audit, 0 unresolved
deterministic gate failures, and a clean audited sample. Minor wording
choices may still differ from your preferred style.

## Honest limitations

- Summaries, not full-text translations; fidelity is to the source abstract.
- Domain labels follow a fixed MeSH-trigger table; borderline papers can
  reasonably sit in a neighbouring area (general medicine is largest).
- Indonesian follows standard (KBBI/EYD) usage with locked corpus
  conventions.
- This dataset is research data, **not medical advice**.

## Licence

Sample: evaluation/research use with attribution to IndoHealth-NLP
(source rows CC BY / CC0 / CC BY-SA; see `LICENSE`). Paid editions:
Commercial = commercial use permitted; Research = non-commercial only.
Redistribution/resale of the dataset itself is not permitted.
