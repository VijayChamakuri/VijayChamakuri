# CPAP claim-line eval (real CMS rules)

Each row is one claim line. The model answers pass or fail for that row's one check. Gold comes only from a quoted rule in a52467.md, never from judgment.

## Columns
- line_id: row id.
- hcpcs: the device code. E0601 is a CPAP device, E0470 a bi-level device without backup rate.
- icd10: the diagnosis on the line.
- modifiers: payment modifiers on the line, space-separated (blank means none).
- order_received_before_delivery: yes or no.
- check_type: which one rule this row tests.
  - dx_supports: does the diagnosis support medical necessity? (rule D1)
  - modifier_present: does the line carry GA, GZ or KX? (rule M1)
  - ey_when_order_late: if the order came after delivery, is EY on the line? (rule E1)
- gold: pass or fail for that one check. pass does not mean Medicare pays; the article says the right diagnosis "is not sufficient by itself to assure coverage."
- source and rule: the file and rule id that prove the gold.

## Mix
18 lines: 7 pass, 11 fail. dx_supports 9, modifier_present 6, ey_when_order_late 3.
Tricky ones: G47.30 (sleep apnea, unspecified) and G47.31 (central sleep apnea) sit right next to G47.33 but fail. L18 has a valid GA but still fails, because the order came late and EY is missing.

## How gold was set
- D1: only G47.33 is listed; every other code is in the "do not support" group. So G47.33 passes and anything else fails.
- M1: no GA, GZ or KX means "rejected as missing information".
- E1: order after delivery needs EY.

## What this does not test
- Reading a chart (sleep test, visits, adherence). Real charts are protected health information.
- Whether Medicare actually pays. Each row checks one rule only.

## Not included, and why
- NCCI code-pair edits: CMS publishes no DME supplier pair file. The practitioner pair files (2026 Q4) sit behind an AMA licence you'd have to accept yourself.
- MUE unit limits: the DME table is a ZIP this environment couldn't download. To add it, download https://www.cms.gov/files/zip/medicare-ncci-2026-q4-dme-supplier-services-mue-table.zip yourself, find the E0601 and A7030 rows, and add unit-limit lines with the row as the source.
- ICD-10 descriptions other than G47.33 aren't in the file, since the article doesn't list them. Gold doesn't depend on them.
