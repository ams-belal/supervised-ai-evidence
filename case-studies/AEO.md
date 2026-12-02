# Case study: AEO, separating judgment from authority in an AI execution pipeline

*About a two-minute read. Every claim links to evidence in this package. Source repository: private, commit `d153692`.*

## Problem

When an AI component both proposes and judges an action, the system's reliability is only as good as that component's judgment on its worst day. Risk scores, confidence values and agent "self-checks" tend to drift into acting as gates. Once they do, nobody can say which component actually authorised a given output, or why.

## What we built

AEO (AI Engineering Orchestrator) is a research pipeline for governed multi-step AI workflows. Its core design rule is that **exactly one stage may block or release a run, and it is deterministic.**

```mermaid
flowchart LR
    A[Request + inputs] --> B[Plan / spec<br/>observer]
    B --> C[Execute primitives<br/>observer]
    C --> D[Risk prediction<br/>ADVISORY ONLY]
    C --> E{verify_post<br/>Verifier + Governance<br/>SOLE BLOCKING STAGE}
    D -. recorded, cannot block .-> E
    E -- approved --> F[Materialize output]
    E -- anything else --> G[status: blocked<br/>rule IDs + halt reason]
    F & G --> H[SHA-256 fingerprint<br/>+ ledger entry]
```

- **Authority is declared, then enforced at runtime.** Every stage declares its authority. The stage graph is validated *before* execution, and only `verify_post` may be blocking ([code §1–2](../evidence/aeo/01_authority_boundary_code.md)).
- **Overstepping a stage's role raises an exception.** A stage that proposes a halt, writes governance state, or emits undeclared artifacts raises `ConstitutionalViolation` rather than being silently ignored ([§3](../evidence/aeo/01_authority_boundary_code.md)).
- **The risk model advises but cannot block.** High predicted risk never blocks a clean run. This is pinned by "constitutional" tests that implementation work is not allowed to edit ([§4](../evidence/aeo/01_authority_boundary_code.md)).
- **Runs are deterministic.** Identical inputs produce identical SHA-256 artifact fingerprints.

## Fail-closed: exactly where it is verified

AEO is **not** fail-closed everywhere. It is verified to fail closed in these specific mechanisms ([§5–7](../evidence/aeo/01_authority_boundary_code.md)):

| Mechanism | Behaviour | Verified by |
|---|---|---|
| Release decision | Any governance status other than `approved` / `approved_with_warnings` halts the run; no output is materialized | Code plus live-path tests and the demo trace |
| Stage admission and stage graph | Violations raise exceptions before the stage's output is used | Code plus stage-contract tests |
| Malformed workflow specs | Rejected before the pipeline runs | Test |
| Malformed governance rule file | Fails explicitly, with no silent fallback | Test |
| Pipeline exceptions | Recorded as `error`, then re-raised, not swallowed | Code |
| CI enforcement gate, **when enabled** | Exits non-zero on a missing outcome or an invalid mode | Script plus 8 tests |

Where it does **not** fail closed (the same file, §8):
- A workflow with **no** rules file silently falls back to minimal built-in checks. Only 4 of 6 workflows have one.
- The verifier records missing identifiers as warnings.
- The CI enforcement gate is off by default.
- The sandbox treats an unknown execution mode as "simulated".

## Evidence

- **Blocked run.** The headline-approval workflow blocked an all-caps headline under rule `headline_approval_v1.inputs.headline.no_all_caps_segments`, and the outputs were empty. The advisory risk model rated the same run *low* risk. Governance made the call, not the predictor ([trace](../evidence/aeo/02b_headline_run_blocked.json)).
- **Approved run.** A compliant headline passed all four checks ([trace](../evidence/aeo/02a_headline_run_approved.json)).
- **Reproducibility.** Three separate runs of the blocked case produced the same fingerprint (`ffce52b9…602f0`).

## Test results

These were re-run on 2026-11-27 on a clean clone, offline ([record](../evidence/aeo/03_test_run_2026-11-27.md)).

- **Governance subset: 131 of 133 passed.** All 8 constitutional tests passed, along with all stage-contract (27), determinism (31) and enforcement-gate (8) tests.
- **The 2 failures are disclosed and classified as stale test assertions.** Both check that a workflow uses its validated spec when the file changes between reads. The observed behaviour is correct: the validated spec is used and the drifted read is not. The assertion fails because it expects an exact match, and the runtime now adds metadata fields. The diagnosis was confirmed again on 2026-12-02, and both tests were fixed that day (see below).
- **Full suite, re-run on 2026-12-02: 1,287 passed, 15 failed** (counting 7 tests that fail only when the test helpers cannot find the virtualenv). Of the 15: 5 are stale tests (the 2 above and 3 dated against the change they missed), 3 are likely stale, 1 is a disagreement between a governance predicate and its contract test, and 6 are not yet classified ([record](../evidence/aeo/03_test_run_2026-12-02.md)). An independent audit on 2026-09-05 recorded 1,278 passed and 24 failed.
- **All 15 resolved the same day in commit `e6ae160`: full suite 1,302 passed, 0 failed.** Most were stale tests, fixed by updating the tests. Two fixes changed behaviour: the governance check `non_empty` now rejects values of the wrong type, and the default demo now supplies the inputs its governance rules require. Each cause is in the [record](../evidence/aeo/03_test_run_2026-12-02.md#follow-up-fixed-at-e6ae160).

## Limitations

- **Research system.** There is no production deployment and no external users.
- **No live LLM in the authority path.** The "judgment" being contained is a risk-prediction model and the proposal stages.
- **Not enforced in code:**
  - API authentication is a documented policy only.
  - The sandbox command allowlist exists in a contract file, but the executor does not enforce it.
- **The ledger is not tamper-evident.** Entries are hashed individually but not chained.

## Commercial relevance

For teams that evaluate agents acting on real systems, a useful question beyond "did the agent succeed" is "**which component was allowed to decide, and can you show it?**"

AEO is one worked, tested example of the patterns involved:
- declared stage authority,
- runtime admission checks,
- advisory-only risk scoring,
- rule-ID-bearing, fingerprinted outcomes.

It is offered as engineering evidence, not as a proven product.
