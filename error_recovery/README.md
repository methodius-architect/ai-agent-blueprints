# Blueprint №2: Error Recovery & Fallback (`02_Error_Recovery_Fallback`)

Deterministic error classification, recovery policy evaluation, and controlled fallback orchestration for LLM-backed agent workflows.

## Architecture Overview

This blueprint combines three layers with identical recovery semantics:

- **BPMN 2.0 (Camunda 8):** Models the execution loop, error boundary/classification path, DMN policy evaluation, recovery actions, retry loop-back, and `GRACEFUL_FAIL` termination.
- **DMN 1.3 (`recovery_policy`, `Hit policy: First`):** Evaluates `(error_type, attempt_count, task_criticality)` top-down into `(recovery_action, backoff_seconds, notify_ops)`.
- **Python + Pydantic v2:** Provides typed state models (`models.py`), deterministic DMN policy evaluation (`recovery_policy.py`), and the orchestration loop (`orchestrator.py`).
- **Interactive Spec Viewer (`spec_viewer.html`):** Standalone browser viewer for testing DMN rule matching, inspecting recovery branches, and reviewing code snippets.

## Recovery Actions

- `RETRY_BACKOFF`: Waits `backoff_seconds` and retries the step.
- `REPAIR_AND_RETRY`: Appends repair guidance using the last raw output and retries.
- `SWITCH_FALLBACK_MODEL`: Switches `active_model` to `fallback_model` and retries.
- `TRIM_AND_RETRY`: Trims `context_items` to reduce prompt size and retries.
- `GRACEFUL_FAIL`: Marks execution as `FAILED_GRACEFUL`, logs an incident, and stops retrying.

## Repository Contents

- `02_error_recovery.bpmn` — Camunda 8 BPMN 2.0 process model.
- `02_recovery_policy.dmn` — Camunda 8 DMN 1.3 decision table (`Hit policy: First`).
- `02_recovery_policy.vd` — Human-readable specification of inputs, outputs, and rule order.
- `models.py` — Pydantic v2 enums, decision output model, and `AgentRunState`.
- `recovery_policy.py` — Python implementation of `evaluate_recovery_policy`.
- `orchestrator.py` — Execution loop, JSON validation, error classification, and recovery handlers.
- `spec_viewer.html` — Interactive HTML specification and DMN simulator.

## Quick Verification

Run a quick policy check from the blueprint folder:

```bash
python -c "from models import ErrorType; from recovery_policy import evaluate_recovery_policy; print(evaluate_recovery_policy(ErrorType.RATE_LIMIT, 1, 'STANDARD'))"
```
