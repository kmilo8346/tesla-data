# Europe (ACEA) – notes

## Source
`_/acea/{year}_{month}.pdf`: ACEA monthly press release ("New car registrations"), last-page manufacturer table (`EU + EFTA + UK`) → `eu_efta_uk_registrations_by_brand.csv`.

## Missing months
- **2026-07:** ACEA did not publish a July 2026 press release. After the June 2026 report (`H1 2026`, published 23 July 2026), the next publication is August 2026 (published 24 September 2026).

## Corrections
- **2025-02:** restored 3 rows present in `2025_2.pdf` that the previous parser skipped because superscript footnote markers shifted the brand name `y`-coordinate by ~0.113 (slightly above the old `0.11` tolerance):
  - `VOLKSWAGEN_GROUP_OTHERS`: 613 (0.1%)
  - `FIAT`: 22,980 (2.4%)
  - `STELLANTIS_OTHERS`: 365 (0%)

## Source quirks (kept as published)
- Starting in 2025-07, `MERCEDES_BENZ` is reported as a single row without separate `MERCEDES` / `SMART` sub-rows.
- In 2026-09 and 2026-10, `JAGUAR` has `0` registrations in both the current and previous year, so ACEA leaves the monthly `% Change` column blank.
- Occasional ±1–2 unit differences between a group total (e.g. `VOLKSWAGEN_GROUP`, `BMW_GROUP`) and the sum of its listed brands come from the source PDFs themselves.
