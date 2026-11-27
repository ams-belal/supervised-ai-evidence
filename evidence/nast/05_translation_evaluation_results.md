# NAST: translation evaluation results (recorded, not re-run)

None of these were re-run for this package, because that would need paid model calls. All figures are quoted as recorded in the repository or in the independent assessment. Article text and outlet names are omitted.

## 1. Evaluator calibration (experimental)

**Source:** `evaluator_calibration_report.md`, 2026-06-07. Evaluator model "Claude Sonnet 4-6", prompt v0_1b.

- 14 cases, 14 successful runs, 0 invalid outputs, 13 findings.
- Findings by type: meaning_shift 9, unsupported_addition 3, material_omission 1.
- Medium-severity meaning-shift base rate: 21.43%.
- **Design decision taken from this:** keep that finding class advisory rather than blocking, to avoid flooding editors with escalations.

## 2. Sealed validation of the Source Integrity evaluator (experimental, small n)

**Source:** sealed validation #4. All nine values were confirmed by the independent audit in `AUDIT_SOURCE_INTEGRITY.md`, row C8.

| Metric | Value |
|---|---|
| Sealed partition | 18 cases (9 EN→AR, 9 AR→EN) |
| Precision | 10/16 = 62.50% |
| Recall | 10/14 = 71.43% |
| EN→AR precision / recall | 3/8 = 37.5% / 3/6 = 50.0% |
| False positives on clean cases | 0/3 |
| Fail-closed outputs | 2 |

### The audit's own reading

- The 95% interval on overall precision is **[38.6%, 81.5%]**. Quote: "the sealed set is too small to support any directional claim."
- Part of the recall deficit is a measurement artifact in how spans were matched. Re-scoring the same outputs with symmetric matching gives 11/14 = 78.57%. This is arithmetic on existing outputs, not a new run.
- The over-projection and duplicate-identity failures are real, and remain after those corrections.
- The current operational prompt (v0.16) has **no** sealed validation. Its only figures come from targeted development cases, so they are not cited here.

## 3. Pre-registered acceptance bank

**Source:** `viability/evaluation_case_v0/TECHNICAL_RESULT.md`, 2026-10-08.

- Result: `TECHNICAL_PASS`, 20/20.
- The case bank and the pass rule were committed before the validator existed (commits `7264b75` → `eafed61` → `8cc8f5b`).
- The operator scoresheet is **empty**, so there is no human-rated result.

## 4. Independent assessment

**Source:** independent assessment, 2026-10-28, against commit `7425c7f`. A separate document outside the repository.

**Verdict (verbatim):**
> "the repository supports a bounded translation-review session and an inspectable human revision decision. It does not establish reliable, useful AI assistance on real newsroom drafts."

Its other findings:
- 371 targeted offline tests passed.
- Five preserved prospective cases all ended the same way: evaluation failed, zero findings admitted, the human recorded `REVISION_REQUIRED`, and release stayed `escalated`. So the system failed safe every time, but it did not demonstrate usefulness.
- An earlier controlled trial involved 1 editor and 3 cases. The tool was rated useful in 1 of the 3.

## 5. Pre-registered next experiment

**Source:** `exp03/PROTOCOL.md`, registered 2026-11-26.

The primary endpoint and the exposure gate were fixed before any data was collected. **Zero enrollments so far.**

## Classification

| Claim | Status |
|---|---|
| Control logic (gates, refusals, roles, receipts) | Implemented and tested |
| Evaluator precision and recall | Experimental, small n, wide intervals |
| Benefit to editors | Not established |
| Production use, CMS integration, customer adoption | **None.** `CURRENT.md` states the code "does not authorize ... production deployment"; CMS integration is "NOT IMPLEMENTED". |
