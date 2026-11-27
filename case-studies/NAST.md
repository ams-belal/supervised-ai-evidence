# Case study: NAST, supervising an LLM translation reviewer with human authority and deterministic gates

*About a two-minute read. Every claim links to evidence in this package. Source repository: private, commit `fc987f0`.*

## Problem

Newsrooms want AI help checking translations: meaning shifts, omissions, unsupported additions. But an LLM reviewer has three practical failure modes:
- **It errs silently.** "No findings" looks like "safe".
- **It can be bypassed.** Policy configuration can quietly switch protections off.
- **It drifts into authority.** Its verdict starts acting as a publish decision.

## What we built

NAST is a supervision layer around an LLM translation evaluator, piloted on English↔Arabic.
- **The LLM produces evidence, never decisions.**
- **Humans dispose findings.**
- **A deterministic policy kernel computes release.**

```mermaid
flowchart LR
    S[Source + translation] --> P{Pre-execution controls<br/>policy pack}
    P -- block / escalate --> R
    P -- proceed --> L[LLM evaluator]
    L --> V{Schema + model-identity check<br/>exact-quote evidence binding}
    V -- invalid / failed --> F[EVALUATOR_FAILURE<br/>→ editor review]
    V -- admitted findings --> H[Human reviewers<br/>accept / reject / reclassify / escalate<br/>role-tier checked]
    F --> H
    H --> K{Policy kernel<br/>restrictiveness-ordered<br/>safety floor enforced}
    K --> R[Receipt: approved / escalated / blocked<br/>fingerprinted, revisioned]
```

### The model is boxed in

- Its output must pass a JSON schema check.
- Its reported identity must match the configured model.
- Each finding must quote the source *exactly* to be admitted.
- A result can never grant publication.

See [code §2](../evidence/nast/01_supervision_controls_code.md).

### Failure is never clearance

- An error on a required control produces `incomplete_evaluation`.
- Only advisory outcomes can project to `approved`.
- Zero findings is labelled "not exhaustive clearance".

See [§1](../evidence/nast/01_supervision_controls_code.md).

### Humans decide within role tiers

- Closing an escalated finding needs a higher-tier reviewer.
- Unauthorised actions are rejected and audited.

See [§3](../evidence/nast/01_supervision_controls_code.md).

### Policy packs cannot remove the safety floor

Every pack must keep five protected capabilities, or it is refused at admission ([§4](../evidence/nast/01_supervision_controls_code.md)). The same case can be blocked under one pack and escalated under another, and the receipt records which applied ([receipt](../evidence/nast/02_policy_pack_comparison_receipt.md)).

## Results, part 1: software verification of the control logic

These tests check that the gates, refusals, role checks, receipts and recovery behave as specified. They run on fixtures with **no model calls**, so they say nothing about how accurate the evaluator is.

- **Full suite, re-run 2026-11-27 on a clean clone: 1,929 passed, 2 skipped.** This matches the recorded baseline ([record](../evidence/nast/04_test_run_2026-11-27.md)).
- **Supervision subset: 654 passed.** It includes 155 safety-floor, 81 operator-console and 23 reviewer-workflow tests.
- **Adversarial audits.** An independent audit found a real bypass: a policy pack that superseded the protected controls reached `release=approved`. The fix refuses such packs at admission, and the record shows before and after verbatim ([probe](../evidence/nast/03_bypass_probe_before_after.md)). Four further re-audits each found something to fix. The closure is proven on fixtures, not on live Arabic cases.
- **Acceptance.** A pre-registered conformance bank passed 20/20. The cases and pass rule were fixed before the validator was built.

## Results, part 2: measured evaluator accuracy (experimental, not re-run)

These numbers measure the LLM evaluator itself, on small samples. They were not re-run for this package ([details](../evidence/nast/05_translation_evaluation_results.md)).

- **Sealed validation, 18 cases:** precision 62.5%, recall 71.4%. The audited 95% interval on precision is 39–82%, too wide for directional claims.
- **Calibration, 14 runs:** 14 valid outputs, 0 invalid. These base rates decided which finding classes stay advisory.
- **Controlled editor trial:** 1 editor and 3 cases. Findings were judged useful in 1 of the 3.
- **The current prompt version has no sealed validation.**
- **Independent assessment:** the system "supports a bounded translation-review session and an inspectable human revision decision", but "does not establish reliable, useful AI assistance on real newsroom drafts."

**In short:** the supervision logic is strongly tested. The evaluator's accuracy and usefulness are **not** established.

## Limitations

- Pilot scope is EN→AR.
- There is no CMS integration, no production deployment, and no customers.
- NAST and AEO are independent projects. No integration or joint validation is claimed.

## Commercial relevance

For a team delivering agentic systems to clients, NAST is a worked engineering example of the work *around* the model call:
- schema and identity gates,
- evidence binding,
- human disposition with role tiers,
- client-configurable policy that cannot weaken a safety floor,
- receipts,
- an adversarial audit loop reported honestly.

It is offered as engineering evidence, not as a proven product.
