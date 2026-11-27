# NAST: supervision controls in code

These are short excerpts, copied verbatim from the NAST repository at commit `fc987f0` (private repo). Line numbers refer to that commit. A `[...]` marks omitted lines.

## 1. Missing or failed evaluation never counts as approval

**Aggregation.** `nast/kernel/decision.py:312-321`. An error on any required control produces `incomplete_evaluation`; it does not produce a pass.
```python
    has_required_error = any(
        r["disposition"] == "error" for r in required_results
    )
    if has_required_error:
        decision = _build_decision(
            [...]
            decision_disposition="incomplete_evaluation",
```

**Release projection.** `nast/kernel/orchestrator.py:1219-1226`. Only `informational` or `advisory` dispositions project to `approved`. Everything else, including incomplete evaluation, projects to `blocked`.
```python
def _kernel_release_decision(decision: dict[str, Any]) -> str:
    disposition = decision["decision_disposition"]
    if disposition in {"informational", "advisory"}:
        return "approved"
    if disposition == "escalate":
        return "escalated"
    return "blocked"
```

**Pre-execution halt.** `nast/kernel/orchestrator.py:1473-1478`. Execution halts when the disposition is `block`, `escalate` or `incomplete_evaluation`.

## 2. The LLM evaluator is supervised and cannot authorise

**Schema gate.** `translation_supervision/evaluator_adapter.py:550-569`. Model output must pass a JSON-schema check before it is used. Any failure becomes `EVALUATOR_FAILURE`, which routes the case to an editor.
```python
        missing = sorted(required_top_level - set(parsed_output.keys()))
        if missing:
            raise SchemaValidationError(f"Evaluator output missing required top-level fields: {missing}")
        try:
            jsonschema.validate(instance=dict(parsed_output), schema=self._schema)
```

**Editor review triggers.** `translation_supervision/evaluator_adapter.py:313-318`
```python
    def requires_editor_review(self) -> bool:
        return self.state in {
            EvaluatorState.FINDINGS_PRESENT,
            EvaluatorState.ESCALATION_RECOMMENDED,
            EvaluatorState.EVALUATOR_FAILURE,
        }
```

**Model identity check.** `translation_supervision/llm_clients/anthropic_client.py:169-176`. A response whose reported model differs from the configured model is rejected.

**No publication authority.** `nast/workflows/translation_evaluation_result_v1.py:89-93`. An evaluation result cannot grant publication authority.
```python
    publication_authorization: str = "NOT_GRANTED"
    [...]
        if self.publication_authorization != "NOT_GRANTED":
            raise ValueError("EvaluationResult cannot grant publication authority")
```

**Evidence must quote the source exactly.** A finding's quoted evidence must be an exact match in the source text, otherwise the finding is not admitted:
- `nast/evaluators/source_integrity/orchestrator.py:618`
- `localize_excerpt`, `translation_evaluation_result_v1.py:372`, which accepts only a unique exact raw UTF-8 byte match.

**Zero findings is not clearance.** `nast/evaluators/source_integrity/core.py:327-331` labels an empty result `"prioritized review complete; not exhaustive clearance"`.

## 3. Human-in-the-loop with role tiers

**Reviewer actions.** `nast/workflows/reviewer_disposition_v1.py:30-44`
```python
TERMINAL_ACTIONS = frozenset({"ACCEPT", "REJECT", "RECLASSIFY", "NOT_MATERIAL"})
NON_TERMINAL_ACTIONS = frozenset({"ESCALATE"})
[...]
RELEASE_AUTHORITY = "policy_kernel"
```
Reviewers dispose findings. Release remains a kernel decision computed from policy.

**Role-tier authorisation.** `nast/workflows/translation_reviewer_disposition_runtime_v1.py:585-606`. Closing an escalated item, or superseding a decision, requires a higher role tier.
```python
        if supersession:
            return role_tier in set(self._policy["supersession_role_tiers"])
        if prior_state == "ESCALATED" and action in TERMINAL_ACTIONS:
            return role_tier in set(
                self._policy["escalated_terminal_role_tiers"]
            )
```

**Operator API.** `operator_ui/api/routes/pilot_cases.py:70-121` exposes dispositions, revisions, re-evaluations, resolutions and receipt bundles. Unauthorised reviewer actions are rejected and audited (`operator_ui/tests/test_pilot_case_disposition.py::test_t3_unauthorized_reviewer_is_rejected_and_audited`).

## 4. Policy packs cannot remove the safety floor

`nast/workflows/translation_policy_safety_floor_v1.py:722-757`. Every customer policy pack must carry five protected capabilities, otherwise it is refused at admission:
- `undisposed_candidate_protection`
- `open_escalation_protection`
- `unresolved_critical_protection`
- `evaluator_failure_protection`
- `zero_finding_non_clearance`

See `03_bypass_probe_before_after.md` for the adversarial probe that motivated the supersession guard.

## Tests that pin these properties

All passed on 2026-11-27 (see `04_test_run_2026-11-27.md`).

| Property | Test |
|---|---|
| Omitting any safety capability fails closed | `tests/test_translation_policy_safety_floor_v1.py::test_individual_safety_capability_omission_fails_closed` |
| Renamed control cannot evade the supersession guard | `tests/test_translation_policy_safety_floor_v1.py::test_renamed_equivalent_failure_control_cannot_evade_supersession_guard` |
| Clean translation is not called "cleared" | `tests/test_reviewer_disposition_runtime_v1.py::test_g1_clean_translation_is_policy_evaluated_without_clearance_claim` |
| Escalation needs a second reviewer | `tests/test_reviewer_disposition_runtime_v1.py::test_g6_g7_escalated_candidate_is_disposed_by_second_reviewer` |
| A missing disposition stays open and escalates | `tests/test_reviewer_disposition_runtime_v1.py::test_g9_missing_required_disposition_remains_open_and_escalates` |
| Evaluator failure with zero findings is not shown as clean | `operator_ui/tests/test_pilot_case_disposition.py::test_t1_t12_failure_with_zero_findings_exposes_case_action_and_is_not_clean` |
| Held workflows cannot act as release authority | `tests/test_second_workflow_commissioning_hold.py` |
