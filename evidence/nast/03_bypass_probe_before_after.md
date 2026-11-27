# NAST: adversarial bypass found by audit, then closed

**Source:** `TRANSLATION_SUPERVISION_RESIDUAL_CLOSURE_001_REPORT.md`, dated 2026-08-31, in the NAST repository. The excerpt below is verbatim.

**Execution class:** `CONTROLLED_LOCAL_FIXTURES`. That means 0 provider calls, 0 network calls and 0 sealed validation runs.

## What happened

1. An independent adversarial audit ("Audit 3", probe G) wrote a customer policy pack that *superseded* (replaced) the protected escalation controls with weaker ones.
2. Under safety floor 1.0.0, the pack was accepted. After full disposition, the case reached `release=approved` with the protective controls gone.
3. Floor 1.1.0 added a supersession guard. The same pack is now refused at admission, before any case can start.

## Before and after (verbatim)

```
=== AUDIT-3 RECORDED BEHAVIOUR (floor 1.0.0, HEAD d3220db) ===
  floor verdict on superseding pack : ACCEPTED
  [after full disposition] release=approved disposition=informational status=CLOSED
  source_integrity_failed_escalate                present_after_revision = False
  source_integrity_incomplete_escalate            present_after_revision = False
  source_integrity_relationship_mismatch_escalate present_after_revision = False
  translation_input_present                       present_after_revision = False

=== NOW (floor 1.1.0) ===
  floor verdict on superseding pack : REFUSED
  error: POLICY_PACK_SAFETY_FLOOR_SUPERSEDED:
         source_integrity_failed_escalate -> evaluator_failure_protection,
         source_integrity_incomplete_escalate -> incomplete_coverage_protection,
         source_integrity_relationship_mismatch_escalate -> relationship_mismatch_protection
  reviewer runtime construction     : REFUSED (same error)
```

## Recorded checks in the same report

| Check | Result |
|---|---|
| Full suite | 1497 passed, 0 failed, 0 skipped |
| Adversarial pack matrix | 21/21 rows agree with expectation |
| Sealed run artifact hashes | 27/27 match |
| `git diff nast/kernel/` and `git diff schemas/` | empty |

## The audit loop continued

Four follow-up independent audits each re-attacked the closure. All four returned **NEEDS_REMEDIATION**, and each one was fixed in turn:

| Audit | Date | Recorded full suite at audit time |
|---|---|---|
| `AUDIT_FU2.md` | 2026-08-31 | 1525 passed, 2 skipped |
| `AUDIT_FU2A.md` | 2026-08-31 | 1564 passed, 2 skipped |
| `AUDIT_FU2B.md` | 2026-08-31 | 1584 passed, 2 skipped |
| `AUDIT_FU2C.md` | 2026-08-31 | 1637 passed, 2 skipped |

The final follow-up report, `eval/translation_policy_fu2e/TRANSLATION_POLICY_FU2E_REPORT.md`, records status `COMPLETE_WITH_CLOSED_PROTECTED_LANGUAGE`, with 0 live calls and `EN_AR_behavioral_cases = 0`. In other words, the closure is proven on fixtures, not on live Arabic cases.

**Why this matters:** the useful evidence is not "no bypass was ever found". It is that a bypass was found by an adversarial reviewer, reproduced, closed at the admission boundary, and then re-audited until no further bypass was found.
