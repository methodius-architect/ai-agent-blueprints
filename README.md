# AI Agent Architecture Blueprints
![BPMN 2.0](https://img.shields.io/badge/Standard-BPMN_2.0-blue) ![DMN 1.3](https://img.shields.io/badge/Decision_Logic-OMG_DMN_1.3-green) ![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-yellow)

Deterministic process models (BPMN 2.0), decision tables (DMN 1.3), and typed Python / Pydantic v2 reference implementations for AI agent and LLM-backed workflows.

## Roadmap: 5 Blueprints

This repository is structured around a 5-blueprint roadmap for deterministic AI agent architectures. Public folders provide documentation, architecture notes, and cropped preview visuals (`*preview*`); full-resolution Camunda Modeler diagrams, complete specifications, and full reference implementations are available on Lava.top[cite: 4].

1. **Human-in-the-Loop (`./human_in_loop/`)** — *Ready*[cite: 3, 4]
   Approval gates, confidence/risk thresholds, and explicit human review checkpoints before executing high-impact actions[cite: 4].
2. **Error Recovery & Fallback (`./error_recovery/`)** — *Ready*[cite: 3, 4]
   Structured exception handling, retry limits, fallback routing, and safe termination when an LLM call or tool fails[cite: 3, 4].
3. *Upcoming Blueprint 3* — *In planning*[cite: 4]
4. *Upcoming Blueprint 4* — *In planning*[cite: 4]
5. *Upcoming Blueprint 5* — *In planning*[cite: 4]

---

## Ready Blueprints

### Human-in-the-Loop (`./human_in_loop/`)
Controlled human review and approval gates for AI agent workflows, pairing BPMN 2.0 process flows and DMN 1.3 decision rules with typed Python / Pydantic v2 contracts[cite: 3, 4].

* **What it solves:** Prevents autonomous or semi-autonomous agents from sending external communications, modifying records, or triggering side effects without explicit sign-off when uncertainty or business risk is high.
* **How it is structured:** A BPMN 2.0 flow routes outputs through a DMN 1.3 decision table to classify low-risk vs. review-required cases, pausing at a human task checkpoint before continuing or rejecting.
* **What's inside:** Preview diagram, DMN decision logic overview, and Python / Pydantic v2 payload schemas (`./human_in_loop/`)[cite: 3, 4].
* **Folder:** `./human-in-loop/`
- **Core Stack:** BPMN 2.0 (Camunda Modeler), DMN 1.3, Python + Pydantic v2, system prompt template, preview assets
- **Package Price:** $22
👉 **[Download Complete ZIP Package on Lava.top ($22)](https://app.lava.top/products/91f0fc7d-5765-483f-8470-7e6865c41315)**
---
  
### Error Recovery & Fallback (`./error_recovery/`)
Deterministic failure handling and recovery routing for LLM steps, external APIs, and schema validation errors[cite: 3, 4].

* **What it solves:** Stops fragile agent loops from silently repeating bad outputs, burning tokens in infinite retries, or crashing an entire workflow on malformed responses.
* **How it is structured:** Captures validation or execution failures, evaluates retry budgets and error types via deterministic rules, and branches cleanly into a bounded retry, a fallback path, or a safe stop.
* **What's inside:** Preview diagram, recovery flow notes, and typed Python / Pydantic v2 validation & fallback examples (`./error_recovery/`)[cite: 3, 4].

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
