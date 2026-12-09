# Methodius — AI Agent Architecture Blueprints

![Static Badge](https://img.shields.io/badge/Standard-BPMN_2.0-blue)

![Static Badge](https://img.shields.io/badge/Decision_Logic-OMG_DMN_1.3-green)

![Static Badge](https://img.shields.io/badge/Python-3.10%2B-yellow)


Production-ready architectural specifications for AI automation engineers, solution analysts, and agencies. Stop shipping fragile prompts—deliver auditable, enterprise-grade agent workflows to your clients.

---

## Featured Blueprint: Human-in-the-Loop (HITL) Governance

A complete architectural standard for safely delegating high-risk actions (refunds, data mutations, VIP communications) to autonomous AI agents without risking hallucinations, unauthorized mutations, or infinite loops.

### Visual Architecture Previews
*(Cropped previews from the production package)*

#### 1. BPMN 2.0 Orchestration & Separation of Concerns
![BPMN Architecture Preview](./preview_bpmn.png)

#### 2. DMN 1.3 Risk Evaluation Matrix
![DMN Risk Policy Preview](./dmn_risk_preview.png)

#### 3. Interactive Browser Spec Simulator
![Interactive Simulator Preview](./preview_viewer.png)

---

### What’s Inside the Full Package ($19):
- **BPMN 2.0 Process Model (`.bpmn` & high-res `.png`):** Built in Camunda Modeler. Clearly separates deterministic orchestration (`Orchestrator Engine`) from non-deterministic LLM reasoning (`LLM & Risk Evaluator`), featuring an `Event-Based Gateway`, message flows, state persistence (`DB`), retry caps (`<= 3`), and a `4-hour` SLA escalation timer.
- **DMN 1.3 Decision Table (`.dmn`, `.png` & `.md`):** Ready-to-use `FIRST` hit-policy risk matrix evaluating Action Category, Financial Impact ($), LLM Confidence, and Customer Tier.
- **Interactive HTML Spec Viewer (`.html`):** Self-contained browser simulator to walk clients through all 4 execution paths (Auto-Execute, Human Approved, Rejected + Feedback Retry Loop, and 4h Timeout Escalation).
- **Unit-Tested Python Reference Code (`.py`):** Clean Pydantic implementation matching the BPMN/DMN logic 1:1 with built-in automated assertions.

### Get the Full Production Package
👉 **[Download Complete ZIP Package on Lava.top ($19)](https://app.lava.top/products/91f0fc7d-5765-483f-8470-7e6865c41315)**

---

### Custom Consulting & Questions
Need a tailored BPMN/DMN architecture for your AI agent workflow? Open an **[Issue](https://github.com/methodius-architect/ai-agent-blueprints/issues)** in this repository.
