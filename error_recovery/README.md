# AI-Agent Architecture: Error Recovery & Fallback

Deterministic error classification, recovery policy evaluation, and controlled fallback orchestration for LLM-backed agent workflows.

![BPMN 2.0](https://img.shields.io/badge/Standard-BPMN_2.0-blue) ![DMN 1.3](https://img.shields.io/badge/Decision_Logic-OMG_DMN_1.3-green) ![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-yellow)
## Architecture Overview

This blueprint combines three layers with identical recovery semantics:

- **BPMN 2.0 (Camunda 8):** Models the execution loop, error boundary/classification path, DMN policy evaluation, recovery actions, retry loop-back, and `GRACEFUL_FAIL` termination.
[(./error_recovery/recovery_policy_bpmn_preview.png)
- **DMN 1.3 (`recovery_policy`, `Hit policy: First`):** Evaluates `(error_type, attempt_count, task_criticality)` top-down into `(recovery_action, backoff_seconds, notify_ops)`.
- **Python + Pydantic v2:** Provides typed state and output models (`models.py`), deterministic DMN policy evaluation (`recovery_policy.py`), and the orchestration loop (`orchestrator.py`) with built-in verification checks.
- **Interactive Spec Viewer (`spec_viewer.html`):** Standalone browser viewer for testing DMN rule matching, inspecting recovery branches, and reviewing code snippets.

## Recovery Actions

- `RETRY_BACKOFF`: Waits `backoff_seconds` and retries the step.
- `REPAIR_AND_RETRY`: Validates output against `AgentOutputSchema`, appends schema-repair guidance on invalid JSON or schema mismatch, and retries.
- `SWITCH_FALLBACK_MODEL`: Switches `active_model` to `fallback_model`, notifies ops when configured, and retries.
- `TRIM_AND_RETRY`: Trims `context_items` to reduce prompt size and retries.
- `GRACEFUL_FAIL`: Marks execution as `FAILED_GRACEFUL`, logs an incident, and stops retrying.

## Previews

*(Cropped previews for public display; full-resolution diagrams and complete package are included in the paid archive.)*

- **BPMN 2.0 Process Preview:** `./recovery_policy_BPMN_preview.png`
- **DMN 1.3 Decision Table Preview:** `./dmn_recovery_policy_preview.png`

## Package Contents ($22)

- `recovery_policy_BPMN.bpmn` — Camunda 8 BPMN 2.0 process model.
- `recovery_policy_BPMN.png` — Full-size BPMN diagram export.
- `dmn_recovery_policy.dmn` — Camunda 8 DMN 1.3 decision table (`Hit policy: First`).
- `dmn_recovery_policy.md` — Human-readable specification of inputs, outputs, and rule order.
- `dmn_recovery_policy.png` — Full-size DMN decision table export.
- `models.py` — Pydantic v2 enums, `AgentOutputSchema`, `RecoveryDecision`, and `AgentRunState`.
- `recovery_policy.py` — Python implementation of `evaluate_recovery_policy`.
- `orchestrator.py` — Execution loop, `AgentOutputSchema` validation, error classification, recovery handlers, and `if __name__ == "__main__":` checks.
- `spec_viewer.html` — Interactive HTML specification and DMN simulator.

Get the full package on Lava.top ($22): `YOUR_LAVA_TOP_PRODUCT_URL`

## Quick Verification

Run the built-in checks from the blueprint folder:

```bash
python orchestrator.py
```
