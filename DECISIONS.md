# Decision log

Recorded: 2026-12-18. Sources: PROJECT_CONTEXT.md v1.0 and the owner's Task 05 instructions. Confirmed decisions are requirements, not evidence of implementation. Newer explicit owner decisions take precedence; preserve earlier history.

## Confirmed

| ID | Decision | Rationale | Alternatives and consequences |
| --- | --- | --- | --- |
| D01 | CartAssist; tagline: Your AI Shopping Companion. | Approved identity and continuity. | Earlier CartPilot name is retired; do not rename without owner direction. |
| D02 | India; laptops only; students and early-career professionals. | Bound discovery and delivery; first-time and budget-conscious buyers remain subsegments. | Broad ecommerce or other categories deferred until validation. |
| D03 | Consumer-facing agentic commerce with a multi-agent ambition. | Demonstrate coordinated research and decision support. | Exact decomposition awaits validation; independent chatbots are insufficient. |
| D04 | Explicit human approval before external purchase actions; no stored payment credentials. | Retain consumer control and reduce action risk. | Autonomous ordering/payment is excluded; approval must gate actions. |
| D05 | Address all seven pillars: real user problem; before vs. after; AI workflow; evaluation; failure modes; guardrails and fallbacks; business impact. | Produce credible PM and AI PM internship portfolio evidence. | A code-only demo is insufficient; no improvement claims without baselines and measurement. |
| D06 | Four weeks, 10–20 hours/week, target ₹0 where feasible. | Owner's current capacity and budget constraints. | Supersedes the brief's proposed 10–12 weeks; 40–80 hours requires prioritization, not a promise of every feature. |
| D07 | Repository documentation is durable context; preserve migration brief for Task 05. | Portability across people, AI assistants and environments. | Chat-only knowledge is insufficient; log the timeline override here without editing the brief. |
| D08 | Private GitHub hosting during development; public release only after data/secret/licence review. | Follow the brief's collaboration and disclosure rules. | Local remote configuration does not verify visibility; verification remains pending. |
| D09 | Traceable curated product data; label demo data and unverified claims; preserve sources and timestamps. | Recommendations require evidence and transparent limitations. | Unverified live-inventory claims and fabricated data are excluded. |
| D10 | Task 05 is documentation and Git hygiene only. | Establish foundation before development. | No dependency installation, application creation, commit or push in this task. |

## Proposed — validation required

| Proposal | Rationale | Alternatives and consequences |
| --- | --- | --- |
| Next.js/TypeScript, Tailwind/shadcn, FastAPI, LangGraph, Groq, PostgreSQL/Supabase, Pandas, Plotly, Pytest, Figma and Vercel or equivalent. | Starting options from the brief. | Compare simpler/local alternatives and verify current limits, cost and portability before selection; none is installed or validated here. |
| One orchestrator plus discovery, verification, comparison, decision and purchase-preparation agents; eight screens. | Bounded responsibilities and visible workflow. | Test a smaller structured workflow first; logical responsibilities need not become separate services. Brief recommends a modular monolith initially. |
| Optional pgvector, LangSmith, MCP and n8n. | Potential retrieval, tracing and interoperability support. | Omit unless demonstrated value justifies complexity; do not duplicate orchestration. |
| 8–12 exploratory interviews and a Product Blueprint before substantial coding. | Investigate behaviour and scope before delivery. | Adapt sample and research method to access/capacity; no statistical representativeness implied. |
| Successful Assisted Shopping Sessions as North Star; supporting trust, experience, business and operations metrics. | Measure useful, trusted outcomes. | Define events, denominators, datasets and thresholds before implementation/results; no scores exist yet. |
| Affiliate, disclosed sponsorship, premium features or later B2B services. | Business-model hypotheses to investigate. | Defer monetization complexity; protect organic ranking and consumer trust. |

## Assumptions and open choices

Laptop research friction is a hypothesis, not a research finding. Access to participants, permissible sources and free services is unverified. Exact four-week scope, acceptance thresholds, stack, integration choices, business model and licence remain open. Record future decisions with date, evidence, alternatives and consequences; do not silently promote a proposal to confirmed status.
