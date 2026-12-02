# Technical evidence: supervised AI execution

Two short case studies covering two research systems, each backed by selected excerpts of the underlying evidence. Both systems are about one question: **how do you let AI components do useful work without letting them hold authority they shouldn't have?**

AEO and NAST are **independent projects** with separate code, tests and evidence. No integration between them, and no joint validation, is claimed.

| Case study | Focus | Read |
|---|---|---|
| **AEO**: AI Engineering Orchestrator | Separating judgment from execution authority; fail-closed release; deterministic, fingerprinted runs | [case-studies/AEO.md](case-studies/AEO.md) |
| **NAST**: translation supervision | LLM evaluator supervision; human-in-the-loop with role tiers; deterministic policy gates; translation evaluation; regression, acceptance and adversarial-audit testing | [case-studies/NAST.md](case-studies/NAST.md) |

## Evidence

```
evidence/
  aeo/
    01_authority_boundary_code.md      verbatim code excerpts + the tests that pin them
    02a_headline_run_approved.json     governed run trace, approved
    02b_headline_run_blocked.json      governed run trace, blocked by rule ID
    03_test_run_2026-11-27.md          fresh test run + previously recorded results
    03_test_run_2026-12-02.md          full-suite re-run, every failure classified, then fixed
  nast/
    01_supervision_controls_code.md    verbatim code excerpts + the tests that pin them
    02_policy_pack_comparison_receipt.md  same case, two policy packs: block vs escalate
    03_bypass_probe_before_after.md    audit-found bypass, before/after closure
    04_test_run_2026-11-27.md          fresh full-suite and subset runs
    05_translation_evaluation_results.md  evaluator metrics, as recorded
```

## How to read the claims

Each claim falls into one of four classes, and the case studies keep them separate:

| Class | Meaning |
|---|---|
| **Implemented** | The code exists; an excerpt and its location are cited. |
| **Tested** | An existing automated test pins the behaviour, and the test was re-run on 2026-11-27 on a clean clone, offline, with no model calls. Software tests verify control logic only; they do not measure model accuracy. |
| **Experimental** | A recorded evaluation result, quoted with its sample size. Not re-run, because that would need paid model calls. |
| **Production-validated** | **None.** Neither system is deployed in production or used by customers. |

## Provenance

- The source repositories are private.
- Code excerpts are verbatim, with commit hash and line numbers.
- Generated traces and receipts come from the projects' own documented commands, run on 2026-11-27.
- The only edits to evidence are:
  - removal of auto-generated ROI estimates from the AEO traces;
  - renaming of one policy-pack target name in the NAST receipt.

Both are noted in the files themselves.
