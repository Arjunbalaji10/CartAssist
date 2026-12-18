# CartAssist

**Your AI Shopping Companion**

CartAssist is a planned consumer-facing, multi-agent AI shopping assistant for India, helping students and early-career professionals choose laptops and smartphones. It supports technically knowledgeable and non-technical buyers; first-time and budget-conscious buyers remain relevant subsegments.

## Vision and value

Make complex shopping decisions easier, more transparent and trustworthy. The intended experience translates needs into structured constraints, discovers candidates, verifies claims, compares trade-offs and produces an evidence-backed shortlist with a purchase handoff under explicit human control.

The primary problem hypothesis is product discovery and variant comparison; technical decision complexity is secondary. Both remain unvalidated. No user benefit or business impact has been measured. The approved experience supports needs-led discovery from requirements and product-led discovery from a known product or variant.

## Scope and constraints

- Laptops and smartphones are approved MVP categories, superseding the original laptop-only restriction. Tablets, smartwatches, headphones and other categories remain outside the MVP.
- Intended MVP: requirement extraction, traceable catalogue discovery, verification, comparison, ranking and explanations; source links and freshness; session history; purchase preparation and approval; execution traces, errors and basic evaluation/analytics.
- Explicit human approval before any external purchase action. No autonomous payments or storage of payment credentials.
- No guaranteed live merchant coverage, unauthorized scraping or production-scale marketplace.
- Four weeks, targeting 60–80 total project hours through controlled MVP scope; target budget ₹0 where feasible. Detailed delivery scope remains to be prioritized against this capacity.
- Portfolio goal: Product Management and AI Product Management internship readiness, supported by honest evidence and a working MVP when validated and feasible.

## Seven mandatory pillars

1. Real user problem: primary evidence and research limitations.
2. Before vs. after: a recorded manual baseline and assisted comparison.
3. AI workflow: actual execution, structured outputs and human review.
4. Evaluation: reproducible agent and end-to-end methods.
5. Failure modes: documented tests of incorrect, missing and failed outputs.
6. Guardrails and fallbacks: constraints, approval, bounded execution and recovery.
7. Business impact: measured outcomes separated from projections.

## Current status and navigation

Proposed implementation direction: shared AI orchestration and specialist workflow, reusable frontend/backend components, and category-specific schemas, knowledge, comparison criteria and evaluation rules. An initial catalogue of 50–100 variants per category is a proposal subject to feasibility and source permissions, not collected data or a delivery commitment.

Documentation foundation only; no application, dependencies, dataset, research evidence or evaluation results are present in this workspace. The technology stack and exact agent architecture remain proposed. There is no application setup or run command yet.

- [Migration brief](PROJECT_CONTEXT.md): preserved authoritative product context, subject to newer owner decisions.
- [Current status](CURRENT_STATUS.md): verified state, limitations and next task.
- [Decisions](DECISIONS.md): confirmed constraints, override and proposals.
- [Contributing](CONTRIBUTING.md): collaboration and future portability requirements.
- [Assistant instructions](AGENTS.md) and [changelog](CHANGELOG.md).

New collaborators should read these files and inspect Git before acting. Future runnable milestones must document runtime versions, pinned dependencies, placeholder environment configuration, safe sample data and repeatable setup. No service or account is required for this documentation milestone.
