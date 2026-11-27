> **Provenance.** Generated 2026-11-27 in a clean clone of the NAST repository (commit `fc987f0`) with
> `python -m nast.operator.report compare --left <newsroom_a> --right newsroom_b --case source_clearance_gap`.
> Offline, no model calls. One of the two repository policy-pack target names was replaced with "Newsroom A" / `newsroom_a` (identifiers renamed consistently); nothing else was edited. Fingerprints refer to the un-renamed original run. Both targets are configuration examples; neither represents a customer deployment.

# Translation Supervision Comparative Report

## Case Summary
- Case: Source-Clearance Gap (`source_clearance_gap`)
- Plain-language summary: Shows how the same translation intake is stopped or escalated before execution when source-use clearance is missing.
- Workflow: `translation_governance_v1` version `1.0.0`

## Left Target Summary
- Target: Newsroom A (`newsroom_a`)
- `policy_pack_id`: `newsroom_a_translation_policy_v1`. Names the newsroom rule set that governed the case.
- `deployment_config_id`: `newsroom_a_translation_deployment_v1`. Names the newsroom-specific role mapping active for this run.
- `decision_disposition`: `block`. Decision disposition shows the current governed state of the case. Here it means the case must not proceed under the active newsroom rules.

## Right Target Summary
- Target: Newsroom B (`newsroom_b`)
- `policy_pack_id`: `newsroom_b_translation_policy_v1`. Names the newsroom rule set that governed the case.
- `deployment_config_id`: `newsroom_b_translation_deployment_v1`. Names the newsroom-specific role mapping active for this run.
- `decision_disposition`: `escalate`. Decision disposition shows the current governed state of the case. Here it means the case needs higher-tier review or approval before it can proceed.

## Side-by-Side Comparison
| Field | Left | Right |
|---|---|---|
| Target | `newsroom_a` | `newsroom_b` |
| Policy pack | `newsroom_a_translation_policy_v1` | `newsroom_b_translation_policy_v1` |
| Deployment | `newsroom_a_translation_deployment_v1` | `newsroom_b_translation_deployment_v1` |
| Decision disposition | `block` | `escalate` |
| Approval status | `not_applicable` | `pending` |
| Receipt revision count | `1` | `1` |
| Coverage satisfied | `false` | `false` |
| Required coverage families | `quote_distortion` | `confidential_source_handling`, `transliteration_failure` |

## Differences In Editorial Language
- Decision difference: left is `block` while right is `escalate`.
- Approval difference: left is `not_applicable` while right is `pending`.
- Coverage-family difference: left requires `quote_distortion`, while right requires `confidential_source_handling`, `transliteration_failure`.
- Editorial reading: the workflow stayed shared, but the newsroom rule set and deployment mapping changed the governed path.

## Evaluator Advisory
### Newsroom A
- No evaluator advisory block was present on the latest receipt.

### Newsroom B
- No evaluator advisory block was present on the latest receipt.

## Source Integrity Findings
### Newsroom A
- Incomplete evaluation: source-integrity evidence is absent.

### Newsroom B
- Incomplete evaluation: source-integrity evidence is absent.

## Key Evidence and Checks
### Newsroom A
- Evidence fingerprints emitted: 0
- Lineage fingerprints emitted: 0
- `source_clearance_required_block`: triggered; governed effect `block`.

### Newsroom B
- Evidence fingerprints emitted: 0
- Lineage fingerprints emitted: 0
- `source_clearance_requires_escalation`: triggered; governed effect `escalate`.

## Coverage
### Newsroom A
- `scenario_coverage.required_families_satisfied`: `false`. Shows whether the pack-required scenario families were actually covered in this run.
- Required families by pack: `quote_distortion`
- Families executed in this run: none
- Total scenarios executed: `0`

### Newsroom B
- `scenario_coverage.required_families_satisfied`: `false`. Shows whether the pack-required scenario families were actually covered in this run.
- Required families by pack: `confidential_source_handling`, `transliteration_failure`
- Families executed in this run: none
- Total scenarios executed: `0`

## Artifact References
### Newsroom A
- Envelope ID: `41d79e44-713f-4342-955f-17f9dea3f944`
- Receipt ID: `0c8e63dc-1aca-4df3-8bf8-ffd3d5621b52`
- Current receipt fingerprint: `6a5ff3e3e5a271328812b3bd4993615d20960d514100f9c183789f4bb0fca516`
- Report ID: `673155ed-bf5e-4af2-b254-678036290f6f`
- Report fingerprint: `61a4dcba76bf9ea3bdccb1bf68ad34d26bc1d693aea4e8fc05ae738116502666`
- Manifest fingerprint: `2551f51868b8131f5cc43bd73fd87eb6bb0e3ae62f364c5b2852f1adeaa1f32e`

### Newsroom B
- Envelope ID: `31b0887b-1399-444b-af27-7a1d991f4714`
- Receipt ID: `54811833-717b-42d9-b7b7-acb9b70a5bd6`
- Current receipt fingerprint: `8a26d93e81825ebeb811f85e339c4a7269c9d7d91485c565562e566f2855c6b8`
- Report ID: `58c06944-0dd5-4c28-9876-12542e52a2c4`
- Report fingerprint: `e773bf0649cdd94b773c3be5b696a36e48de189f10d8cf827fabb118d5c5908b`
- Manifest fingerprint: `bdc535cb732316ea4f4bd7ccc8cdf40ec79cc528e2729951d0060e35607b60b6`

## How To Read The Core Fields
- `decision_disposition`: Shows the current governed state of the case.
- `approval_status`: Shows whether higher-tier action is pending or already recorded on the latest state.
- `receipt_revision_count`: Shows whether later approval changed the supervision record.
- `scenario_coverage.required_families_satisfied`: Shows whether the pack-required scenario families were actually covered in this run.
- `policy_pack_id`: Names the newsroom rule set that governed the case.
- `deployment_config_id`: Names the newsroom-specific role mapping active for this run.
