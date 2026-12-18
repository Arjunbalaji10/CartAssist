# Decision log

Recorded: 2026-12-18. Sources: PROJECT_CONTEXT.md v1.0 and the owner's Task 05 and Task 08 instructions. Confirmed decisions are requirements, not evidence of implementation. Newer explicit owner decisions take precedence; preserve earlier history.

## Confirmed

| ID | Decision | Rationale | Alternatives and consequences |
| --- | --- | --- | --- |
| D01 | CartAssist; tagline: Your AI Shopping Companion. | Approved identity and continuity. | Earlier CartPilot name is retired; do not rename without owner direction. |
| D02 (historical) | India; laptops only; students and early-career professionals. | Bound discovery and delivery; first-time and budget-conscious buyers remain subsegments. | Laptop-only restriction superseded by D11 on 2026-12-18; market and demographic retained. |
| D03 | Consumer-facing agentic commerce with a multi-agent ambition. | Demonstrate coordinated research and decision support. | Exact decomposition awaits validation; independent chatbots are insufficient. |
| D04 | Explicit human approval before external purchase actions; no stored payment credentials. | Retain consumer control and reduce action risk. | Autonomous ordering/payment is excluded; approval must gate actions. |
| D05 | Address all seven pillars: real user problem; before vs. after; AI workflow; evaluation; failure modes; guardrails and fallbacks; business impact. | Produce credible PM and AI PM internship portfolio evidence. | A code-only demo is insufficient; no improvement claims without baselines and measurement. |
| D06 (updated by D14) | Four weeks, originally 10–20 hours/week, target ₹0 where feasible. | Owner's capacity and budget constraints. | Supersedes the brief's proposed 10–12 weeks; D14 refines total effort to 60–80 hours. |
| D07 | Repository documentation is durable context; preserve migration brief for Task 05. | Portability across people, AI assistants and environments. | Chat-only knowledge is insufficient; log the timeline override here without editing the brief. |
| D08 | Private GitHub hosting during development; public release only after data/secret/licence review. | Follow the brief's collaboration and disclosure rules. | Local remote configuration does not verify visibility; verification remains pending. |
| D09 | Traceable curated product data; label demo data and unverified claims; preserve sources and timestamps. | Recommendations require evidence and transparent limitations. | Unverified live-inventory claims and fabricated data are excluded. |
| D10 | Task 05 is documentation and Git hygiene only. | Establish foundation before development. | No dependency installation, application creation, commit or push in this task. |
| D11 | Approved 2026-12-18: expand MVP to laptops and smartphones; retain India and students/early-career professionals. | Owner-approved scope expansion (Task 08). | Supersedes D02's laptop-only restriction and equivalent historical brief references. Tablets, smartwatches, headphones and all other categories remain excluded; broader coverage increases validation effort. |
| D12 | Approved 2026-12-18: support technically knowledgeable and non-technical buyers, with needs-led and product-led discovery journeys. | Accommodate buyers starting from needs or a known product/variant. | A single expertise level or entry journey would narrow the approved experience; both journeys need acceptance criteria. |
| D13 | Approved 2026-12-18: primary problem hypothesis is product discovery and variant comparison; secondary is technical decision complexity. | Focus discovery on the owner's chosen problem priorities. | These are unvalidated hypotheses, not findings; research must test both rather than assume demand. |
| D14 | Approved 2026-12-18: retain four weeks and ₹0 target; target 60–80 total project hours through controlled MVP scope. | Bound expanded scope to available delivery capacity. | Refines D06's earlier 40–80 hour range; feature depth and catalogue size require feasibility checks. |

Task 08 preserves PROJECT_CONTEXT.md unchanged as the historical migration brief. D11–D14 govern current scope wherever that brief differs. No implementation, data collection, dependency installation, commit or push is authorized by this documentation task.

## Proposed — validation required

| Proposal | Rationale | Alternatives and consequences |
| --- | --- | --- |
| Shared AI orchestration and specialist workflow across laptops and smartphones; reusable frontend/backend components. | Limit duplication within the expanded MVP. | Separate category implementations would duplicate effort; validate shared contracts before choosing architecture. |
| Category-specific product schemas, knowledge, comparison criteria and evaluation rules. | Account for differences between laptop and smartphone variants. | A uniform schema may miss category constraints; detail and validation remain pending. |
| Initial catalogue target of 50–100 variants per category. | Provide a bounded comparison catalogue. | Subject to feasibility and source permissions; reduce target if needed through explicit scope review. No data has been collected in Task 08. |
| Next.js/TypeScript, Tailwind/shadcn, FastAPI, LangGraph, Groq, PostgreSQL/Supabase, Pandas, Plotly, Pytest, Figma and Vercel or equivalent. | Starting options from the brief. | Compare simpler/local alternatives and verify current limits, cost and portability before selection; none is installed or validated here. |
| One orchestrator plus discovery, verification, comparison, decision and purchase-preparation agents; eight screens. | Bounded responsibilities and visible workflow. | Test a smaller structured workflow first; logical responsibilities need not become separate services. Brief recommends a modular monolith initially. |
| Optional pgvector, LangSmith, MCP and n8n. | Potential retrieval, tracing and interoperability support. | Omit unless demonstrated value justifies complexity; do not duplicate orchestration. |
| 8–12 exploratory interviews and a Product Blueprint before substantial coding. | Investigate behaviour and scope before delivery. | Adapt sample and research method to access/capacity; no statistical representativeness implied. |
| Successful Assisted Shopping Sessions as North Star; supporting trust, experience, business and operations metrics. | Measure useful, trusted outcomes. | Define events, denominators, datasets and thresholds before implementation/results; no scores exist yet. |
| Affiliate, disclosed sponsorship, premium features or later B2B services. | Business-model hypotheses to investigate. | Defer monetization complexity; protect organic ranking and consumer trust. |

## Assumptions and open choices

Product discovery and variant comparison (primary) and technical decision complexity (secondary) remain unvalidated across both categories and buyer expertise levels. Access to participants, permissible sources and free services is unverified. Exact four-week feature depth, acceptance thresholds, stack, integration choices, business model and licence remain open. Record future decisions with date, evidence, alternatives and consequences; do not silently promote a proposal to confirmed status.
