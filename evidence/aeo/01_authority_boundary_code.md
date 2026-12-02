# AEO: authority boundary in code

These are short excerpts, copied verbatim from the AEO-V1 repository at commit `d153692` (private repo). Line numbers refer to that commit. A `[...]` marks omitted lines.

"Constitutional" in these names (`ConstitutionalViolation`, `LAW_1_…`, the constitutional tests) refers to a small numbered set of always-on rules that implementation work is not allowed to edit. It is a naming convention in the code, not a legal claim.

## 1. One stage holds blocking authority

The pipeline declares six stages. Five are `observer` stages. Only `verify_post` is `blocking`, and only it may write governance or decision state.

`aeo/pipeline/orchestrator.py:88-103`
```python
    StageSpec(
        stage_id="verify_post",
        authority="blocking",
        requires=[
            "task_spec",
            "verifier_output",
            "primitive_results",
            "error_prediction_pre",
        ],
        emits=["error_prediction_post", "governance_result"],
        allowed_side_effects=["ledger_append"],
        determinism_class="deterministic",
        admissibility_rules=[],
        writes_governance_state=True,
        writes_decision_state=True,
    ),
```

## 2. The stage graph is validated before anything executes

`aeo/core/verifier.py:218-226`, called from `orchestrator.py:941` before the first stage runs:
```python
    blocking_stage_ids = [
        spec.stage_id for spec in normalized_stage_specs if spec.authority == "blocking"
    ]
    if blocking_stage_ids != [LIVE_STAGE_GRAPH_GOVERNANCE_WRITER]:
        _raise_stage_graph_violation(
            stage_id="stage_graph",
            law=LAW_1_BLOCKING_AUTHORITY_BOUNDARY,
            detail="only verify_post may be declared blocking on the live stage graph",
```

## 3. Each stage's output is admitted before it is used

A stage that oversteps its declared authority raises an exception; it is not silently ignored.

`aeo/pipeline/orchestrator.py:413-431`
```python
        if stage_result.halt_reason is not None and not stage_spec.can_halt_pipeline:
            raise ConstitutionalViolation(
                stage_id=stage_result.stage_id,
                law=LAW_1_BLOCKING_AUTHORITY_BOUNDARY,
                detail="non-blocking stage proposed a halt reason",
                [...]
        if stage_result.governance_effects and not stage_spec.writes_governance_state:
            raise ConstitutionalViolation(
                [...]
                detail="stage emitted governance effects without governance-write capability",
```
The same function also rejects stages with undeclared inputs, undeclared decision effects or undeclared artifacts (`orchestrator.py:388-460`).

## 4. The risk model advises but cannot block

`aeo/pipeline/orchestrator.py:1056-1059`
```python
            # AUTHORITY BOUNDARY: EP results are observation only. The execution loop
            # MUST NOT skip, retry, or modify primitives based on inter-primitive risk.
            # Only Verifier and Governance Engine are blocking authorities.
```
`aeo/core/governance_engine.py:160-169`: the governance engine explicitly discards Error Predictor signals rather than turning them into blocks.

## 5. Release requires an explicit governance approval

`aeo/pipeline/orchestrator.py:1130-1150`. Any governance status other than `approved` or `approved_with_warnings` sets a halt reason. The run then returns `status: "blocked"` and never materializes output.
```python
            governance_result: GovernanceResult = self.governance_engine.evaluate(
                [...]
            if governance_result.get("status") not in ("approved", "approved_with_warnings"):
                verify_post_status = "failed"
                verify_post_halt_reason = self._detect_halt_reason(
```

## 6. CI enforcement gate fails closed when it is enabled

`scripts/ci_governance_v2_enforce.sh:20-33`
```bash
if [[ "$ENFORCE" != "1" ]]; then
  echo "Enforcement disabled. (Set AEO_GOV2_ENFORCE=1 to enable.)"
  exit 0
fi
if [[ "$MODE" != "blocking" && "$MODE" != "strict" ]]; then
  echo "ERROR: invalid AEO_GOV2_ENFORCE_MODE='$MODE' (expected 'blocking' or 'strict')"
  exit 30
fi
if [[ ! -s "$OUTCOME_JSON" ]]; then
  echo "ERROR: outcome JSON missing or empty: $OUTCOME_JSON"
  exit 30
fi
```
Caveat: this gate is **opt-in**, and is disabled by default.

## 7. Other verified fail-closed mechanisms

| Mechanism | Evidence |
|---|---|
| Malformed but parseable workflow specs are rejected before the pipeline runs | `tests/test_runtime_spec_schema_enforcement.py::test_workflows_reject_malformed_parseable_specs_before_pipeline` (passed 2026-11-27) |
| A malformed governance rule file fails explicitly rather than falling back | `tests/test_ci_nru_wave2_governance_binding.py::test_wave2_nru_malformed_rule_file_fails_explicitly_rather_than_fallback` (passed 2026-11-27) |
| Pipeline exceptions are recorded as `error`, then re-raised | `aeo/pipeline/orchestrator.py:1475-1489` |

## 8. Where AEO does NOT fail closed (verified in code)

| Path | Behaviour | Location |
|---|---|---|
| Workflow without a governance rules file | The resolver returns `None`; the workflow falls back to minimal built-in checks. Only 4 of 6 workflows ship a rules file. | `src/workflows/press_release_v2.py:144-148`; `contracts/governance_v2/` |
| Verifier | "Minimal tolerant verifier": missing ids and count mismatches are recorded as warnings | `aeo/core/verifier.py:922-982` |
| CI enforcement gate | Disabled unless `AEO_GOV2_ENFORCE=1` | `scripts/ci_governance_v2_enforce.sh:20-23` |
| Sandbox executor | An unknown `execution_mode` is treated as `simulated`; the command allowlist is not enforced | `aeo/core/dev_worker_sandbox_executor.py:92-96` |

## Tests that pin these properties

All of these passed in the 2026-11-27 run (see `03_test_run_2026-11-27.md`).

| Property | Test |
|---|---|
| Non-blocking stage cannot halt | `tests/test_ci_stage_contract.py::test_non_blocking_stage_may_not_propose_halt` |
| Illegal governance writer rejected | `tests/test_ci_stage_contract.py::test_validate_stage_graph_rejects_illegal_governance_writer` |
| Graph validated before execution | `tests/test_ci_stage_contract.py::test_orchestrator_invokes_stage_graph_validation_before_verify_and_execution` |
| High predicted risk does not block clean execution | `tests/test_ci_constitutional_invariants.py::TestLaw1_BlockingAuthorityBoundary` (3 tests) |
| No pre-risk gate exists | `tests/test_ep_advisory_only_contract.py::test_orchestrator_has_no_pre_risk_gate_method` |
| Enforcement gate errors on missing outcome or invalid mode | `tests/test_ci_governance_v2_enforce_contract.py` (8 tests) |
| Identical inputs give identical SHA-256 fingerprints | `TestLaw2_Determinism`, `tests/test_ci_determinism_contract.py` |
| Live headline workflow blocks rule violations | `tests/test_headline_approval_v1.py::test_live_path_headline_approval_v1_{empty_headline,all_caps,too_long}_blocked` |
