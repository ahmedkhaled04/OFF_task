# Data Engineering & Modeling Assessment — Submission

Candidate: Ahmed Khaled Hassan
Track: Data cleaning, dataset preparation, and applied ML for a product-catalog use case

Data source: full Open Food Facts export (tab-separated CSV,
`en.openfoodfacts.org.products.csv.gz`), loaded via DuckDB — **4,535,553
rows**, no sampling.

---

## Task 1 — Cleaning & Deduplication

**Output:** [https://drive.google.com/file/d/1uhP8yxxUEpeizdBmDIdfSlcwdNngT3NL/view?usp=sharing]

Barcode validation uses GS1 mod-10 (not Luhn), classifying every code into
`valid_gtin` / `rcn` / `invalid` / `unrecoverable` — RCN prefixes (02, 04,
200–299) are routed separately since they're not globally unique, and
malformed codes are flagged `unrecoverable` rather than "repaired" by
guessing a missing check digit.

Deduplication is handled as four distinct cases rather than one blanket
`.drop_duplicates()`:

| Case | Rule | Rows removed |
|---|---|---|
| Exact duplicates | Same `source_code`, kept most recent via `last_modified_t` | 60 |
| Reformatted duplicates | Same normalized `gtin14`, deduped only within `valid_gtin` | 0 |
| Product variants | Same brand+name, different GTIN — detected & reported, not merged | 249,819 patterns (preserved) |
| RCN rows | Never merged across rows on a shared code | 592,524 (preserved unmerged) |

Country is never used as a dedup key (only barcode, within the
`valid_gtin` bucket, drives deduplication).

**Result:** 4,535,553 → 4,535,493 rows.

---

## Task 2 — HS6 Commodity Code Mapping

**Output:** [https://drive.google.com/file/d/1-7Co677-ziF_LPNIpmhxWsxPKJpWzoHh/view?usp=sharing] — 
**Hand-labeled validation set:** [https://drive.google.com/file/d/18sbfA0TL2SXEldZQRyqyllLhs9_2cREx/view?usp=drive_link] (220 rows)

### Approach

A two-layer hybrid:
1. **Rule-based layer** — deterministic `pnns_groups_1/2 → HS6` dictionary
   for unambiguous categories.
2. **Model-based fallback** — `BAAI/bge-m3` dense retrieval (top-1) against
   a FAISS index of the WCO HS6 nomenclature (chapters 1–22), for
   everything the rules didn't confidently catch. Confidence threshold:
   0.60; below that, routed to `needs_manual_review`.

Earlier iterations tried before settling here: TF-IDF + FAISS (dropped —
lexical overlap doesn't bridge product-name-to-tariff-nomenclature
vocabulary), a single flat dense-embedding index (no chapter structure to
disambiguate close matches), and a chapter-hierarchical FAISS index with a
cross-encoder reranking stage (dropped from the final run for inference
speed — see Known Limitations).

### Coverage

| Layer | Products | % |
|---|---|---|
| Rule-based | 997,098 | 21.98% |
| Model-based | 545,011 | 12.02% |
| Needs manual review | 2,993,564 | 66.00% |
| **Total** | **4,535,673** | 100% |

### Validation results

Evaluated against the hand-labeled set (220 of 300 rows matched after
join — see Known Limitations):

| Metric | Value |
|---|---|
| Exact-match accuracy | 22.27% |
| Weighted precision | 25.44% |
| Weighted F1 | 19.43% |

### Error analysis

Hardest categories (most items landing in manual review): Snacks,
Beverages, Dietary supplements, Sandwiches, Pizzas, Frozen foods, protein
powders — mostly composite/mixed-ingredient packaged goods, where HS6
classification often hinges on ingredient ratios (e.g. cocoa %, meat
content) that a category tag alone doesn't capture.

### Known limitations

- The threshold sweep found 0.30 as the best accuracy/retention balance
  (31.82% accuracy at 50% retention), but when we looked to the data confidance destrubition 
  from my prespective it should be 0.60 —


---

## Task 3 — Normalized Schema (bonus)



Manufacturers, brands, categories, and products are split into normalized
tables with FKs; multi-value OFF fields (countries, labels, packagings,
origins, traces, additives) are each modeled as a catalog table + junction
table rather than flattened columns. Nutrients use an EAV pattern
(`nutrients` + `product_nutriments`) rather than ~100 sparse columns.
Barcode uniqueness is enforced with a partial unique index scoped to
`valid_gtin` rows only — see `task3_design_notes.md` for the full
reasoning, since this was the specific trap the task was testing for.

---

