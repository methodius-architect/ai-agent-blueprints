# AI Agent Architecture Blueprints
![BPMN 2.0](https://img.shields.io/badge/Standard-BPMN_2.0-blue) ![DMN 1.3](https://img.shields.io/badge/Decision_Logic-OMG_DMN_1.3-green) ![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-yellow)

Deterministic process models (BPMN 2.0), decision tables (DMN 1.3), and typed Python / Pydantic v2 reference implementations for AI agent and LLM-backed workflows.

## Roadmap: 5 Blueprints

This repository is structured around a 5-blueprint roadmap for enterprise AI agent architectures. Public folders include documentation and cropped preview visuals (`*preview*`); full-resolution diagrams, complete specifications, and full implementation packages are available on Lava.top.

1. **Human-in-the-Loop** (`./human-in-loop/`) — *Ready*
2. **Error Recovery & Fallback** (`./error_recovery/`) — *Ready*
3. *Upcoming Blueprint 3* — *In planning*
4. *Upcoming Blueprint 4* — *In planning*
5. *Upcoming Blueprint 5* — *In planning*


## Ready Blueprints

### Human-in-the-Loop (`./human-in-loop/`)
Controlled human review and approval gates for AI agent workflows, pairing BPMN 2.0 process flows and DMN decision logic with Pydantic v2 models, orchestration code, and a system prompt template.

- **Folder:** `./human-in-loop/`
- **Core Stack:** BPMN 2.0 (Camunda Modeler), DMN 1.3, Python + Pydantic v2, system prompt template, preview assets
- **Package Price:** $22
👉 **[Download Complete ZIP Package on Lava.top ($22)](https://app.lava.top/products/91f0fc7d-5765-483f-8470-7e6865c41315)**
---
### Error Recovery & Fallback (`./error_recovery/`)
Deterministic error classification, recovery policy evaluation (`recovery_policy`, `Hit policy: First`), and controlled retry/fallback orchestration for LLM failures such as `RATE_LIMIT`, `TIMEOUT_OR_5XX`, `INVALID_JSON` / schema mismatches (`AgentOutputSchema`), `CONTEXT_OVERFLOW`, and `AUTH_OR_FATAL`.

- **Folder:** `./error_recovery/`
- **Core Stack:** BPMN 2.0 (Camunda Modeler), DMN 1.3, Python + Pydantic v2, standalone HTML spec viewer
- **Package Price:** $22
👉 **[Download Complete ZIP Package on Lava.top ($22)](https://app.lava.top/products/1d99f5db-f64a-41a3-a0b3-eb6dadd0dcfe)**

---

## Repository Structure

```text
ai-agent-blueprints/
├── README.md
├── human-in-loop/
│   ├── README.md
│   └── *preview* assets
└── error_recovery/
    ├── README.md
    └── *preview* assets
```
---
### Custom Consulting & Questions
Need a tailored BPMN/DMN architecture for your AI agent workflow? Open an **[Issue](https://github.com/methodius-architect/ai-agent-blueprints/issues)** in this repository.
