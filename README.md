# AutoPIL Examples

Sample implementations showing how to use [AutoPIL](https://autopil.ai) — a runtime
policy enforcement, audit logging, and agent registry layer for AI agents — with
different agent frameworks.

## Demos

All demos below live under [`autopil-LangGraph`](./autopil-LangGraph), orchestrated
with [LangGraph](https://www.langchain.com/langgraph). Each is reasoning-driven: agents
get a real tool-calling loop and a toolbelt wider than their AutoPIL policy actually
authorizes, so a denial happens because the model reasoned its way toward an
out-of-scope source — not because a scripted branch forced it to.

| Demo | What it shows | Links |
|---|---|---|
| **Fraud Investigation** | 5 specialist agents (orchestrator, transaction analyst, account profiler, KYC specialist, SAR generator) investigate fraud cases, with a human-in-the-loop compliance review before the disposition is final. | [README](./autopil-LangGraph/examples/fraud_investigation/README.md) · [DESIGN](./autopil-LangGraph/examples/fraud_investigation/DESIGN.md) |
| **Client Analysis** | 3 roles (junior analyst, senior analyst, wealth advisor) share the *exact same* Databricks Unity Catalog toolbelt — AutoPIL's policy, not the tool layer, decides what each role can reach, including purpose limitation (`task_bindings`) and a sensitivity-ceiling case. AWS Bedrock-first provider chain. | [README](./autopil-LangGraph/examples/client_analysis/README.md) · [DESIGN](./autopil-LangGraph/examples/client_analysis/DESIGN.md) |
| **Institutional Portfolio Review** | 8 roles enforced under *two* real AutoPIL policy files at once — which file governs a role is a property of the role, not the source it reaches for. A single orchestrator classifies each review into a real institutional workflow (research → advisory → rebalancing → settlement → reporting). | [README](./autopil-LangGraph/examples/institutional_portfolio_review/README.md) · [DESIGN](./autopil-LangGraph/examples/institutional_portfolio_review/DESIGN.md) |
| **AML & Compliance** | 3 roles (AML investigator, KYC agent, compliance officer) run a fixed investigation chain — split out of Institutional Portfolio Review, where this financial-crime-governance workflow sat split across two policy files. One dedicated policy file, human-in-the-loop sign-off before the disposition is final. | [README](./autopil-LangGraph/examples/aml_compliance/README.md) · [DESIGN](./autopil-LangGraph/examples/aml_compliance/DESIGN.md) |
| **Trading Desk Ops (Equities + Fixed Income)** | 8 roles at Meridian Bank's Trading Unit handle two sub-domains: Equities (a block equity order — MSFT, NVDA, AAPL, AMZN, GOOG — through allocation, same-day affirmation, DTCC/NSCC settlement verification, and exception investigation, inside a T+1 window) and Fixed Income (a corporate bond/agency MBS TBA pool/Treasury note through instrument classification, day-count/accrued-interest cash-break detection, FICC GSD/MBSD settlement verification including a proactive pool-notification deadline check, and exception investigation, including FICC's Fails Charge Trading Practice penalty on a genuine Treasury fails-to-deliver). The orchestrator's trigger AND sub-domain classification is genuinely dynamic, and a two-tier human review (ops-analyst vs. compliance-officer) is grounded in real fixture data, not the case ID. Two of a planned 5-sub-domain build. | [README](./autopil-LangGraph/examples/trading_desk_ops/README.md) · [DESIGN](./autopil-LangGraph/examples/trading_desk_ops/DESIGN.md) |
| **SOC / Splunk SecOps** | 5 roles governing Splunk data forwarded from `z/OS` SMF mainframe logs — the closest sibling of Fraud Investigation, moved into security operations instead of financial services. Optional hosted AutoPIL SaaS trial mode and an AutoPIL MCP-server audit-trail transport, both added after the initial round. | [README](./autopil-LangGraph/examples/splunk_secops/README.md) · [DESIGN](./autopil-LangGraph/examples/splunk_secops/DESIGN.md) |
| **Hospital Revenue Cycle** | 6 roles (orchestrator, clinical documentation, CDI specialist, medical coding, charge reconciliation, billing compliance) find real revenue leakage across 4 patient encounters — the first demo outside Financial Services. Adapted from a scripted, REST-only example into this repo's reasoning-driven pattern. | [README](./autopil-LangGraph/examples/hospital_revenue_cycle/README.md) · [DESIGN](./autopil-LangGraph/examples/hospital_revenue_cycle/DESIGN.md) |
| **Care Coordination** | 5 roles (coordinator, triage, clinical summary, medication review, care-gap outreach) review point-of-care patient cases — the front-of-house half of Healthcare's AI governance surface, where Hospital Revenue Cycle covers the back office. Adapted from a real AutoPIL policy file with no orchestrator role at all. | [README](./autopil-LangGraph/examples/care_coordination/README.md) · [DESIGN](./autopil-LangGraph/examples/care_coordination/DESIGN.md) |
| **Quality Control** | 5 roles (orchestrator, defect detection, SPC, supplier quality, calibration) trace a manufacturing defect to root cause — internal process drift, an equipment calibration lapse, or a supplier material issue — the third vertical this repo covers, after Financial Services and Healthcare. Adapted from a real AutoPIL policy stub with no orchestrator role and no task_bindings at all. | [README](./autopil-LangGraph/examples/quality_control/README.md) · [DESIGN](./autopil-LangGraph/examples/quality_control/DESIGN.md) |

Also included: [`01_basics.py`](./autopil-LangGraph/01_basics.py), a minimal
LangGraph nodes/edges/routing example with no AutoPIL involved.

## Setup

Each example directory is self-contained with its own `requirements.txt` and
`.env.example`. See the README inside each directory for setup and run instructions.

### Quick start

From the repo root, once the virtual environment is set up:

```bash
cd autopil-LangGraph
source .venv/bin/activate
langgraph dev
```

## Live viewer

Each demo has its own standalone browser frontend under `examples/<demo>/frontend/`.
Or run [`autopil-LangGraph/frontend`](./autopil-LangGraph/frontend) once to get every
demo from a single `npm run dev` server — same `langgraph dev` backend, one nav to
switch between demos instead of running a separate frontend per demo.
