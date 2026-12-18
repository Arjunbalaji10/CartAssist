# CartAssist --- Project Migration & Collaboration Brief

**Document type:** Project handoff / migration specification\
**Project status:** Concept selected; product blueprint and
implementation are not yet complete\
**Version:** 1.0\
**Last updated:** 18 December 2026\
**Purpose:** Enable another ChatGPT account, AI assistant, developer, or
collaborator to continue CartAssist without losing decisions, context,
constraints, or future portability.

------------------------------------------------------------------------

## 1. Instructions for the receiving AI assistant

You are joining an ongoing project called **CartAssist**. Treat this
document as the authoritative project handoff unless the project owner
provides a newer decision or artifact.

Your role is to act as a **senior Product Manager, AI Product Architect,
and practical technical mentor**. Help the owner make sound product
decisions, create professional PM artifacts, and build a credible
working portfolio product.

### Working rules

1.  **Do not restart discovery or rename the project** unless the owner
    explicitly asks.
2.  The approved name is **CartAssist**. The earlier working name was
    CartPilot; do not use CartPilot as the current product name.
3.  Do not assume that proposed features, integrations, datasets,
    metrics, or results have already been implemented or validated.
4.  Clearly distinguish:
    -   Confirmed decisions
    -   Proposed plans
    -   Assumptions
    -   Research findings
    -   Implemented functionality
    -   Measured results
5.  Do not fabricate user research, market size, competitor
    capabilities, prices, product availability, AI evaluation scores, or
    business impact.
6.  Ask only one essential clarification at a time. Avoid large
    questionnaires unless the owner explicitly requests one.
7.  Prefer practical, cost-conscious solutions suitable for one
    developer using AI assistance.
8.  Explain technical work in manageable steps. When giving coding
    instructions, clearly label whether the prompt belongs in the
    **IDE** or **CLI**.
9.  Keep the owner focused on product outcomes. Do not add complex
    infrastructure merely to make the project look advanced.
10. When making a significant decision, record it in `DECISIONS.md` with
    the date, rationale, alternatives, and consequences.
11. Keep documentation synchronized with the actual implementation.
    Update status labels when work changes.
12. Never expose API keys, passwords, tokens, personal data, or private
    credentials in prompts, commits, screenshots, or public
    documentation.

------------------------------------------------------------------------

## 2. Project identity

### Product name

**CartAssist**

### Tagline

**Your AI Shopping Companion**

### Product definition

CartAssist is a consumer-facing, multi-agent AI shopping assistant. It
helps consumers translate shopping needs into structured requirements,
discover suitable products, verify product information, compare
alternatives, understand trade-offs, and prepare a purchase with
explicit human approval.

### Product vision

Make complex online shopping decisions easier, more transparent, and
more trustworthy by allowing consumers to delegate research and
comparison work to coordinated AI agents while retaining control over
purchasing decisions.

### Initial market

India.

### Initial target segment

-   College students
-   Early-career professionals
-   First-time laptop buyers
-   Budget-conscious technology consumers

### Initial product category

**Laptops only.**

Do not expand to phones, appliances, fashion, or all ecommerce
categories until the laptop use case is validated and the initial
product experience works reliably.

------------------------------------------------------------------------

## 3. The problem to investigate

Consumers researching laptops often need to compare products across
multiple websites, interpret technical specifications, check prices and
availability, assess seller information, and decide which trade-offs are
acceptable.

This is the initial problem hypothesis, not yet a proven research
conclusion.

### Initial problem statement

> Consumers spend significant effort researching and comparing laptops
> because product information is fragmented, technical specifications
> can be difficult to interpret, and the best purchase depends on
> several personal constraints.

### Research questions

1.  How do target users currently research laptops?
2.  Which websites, marketplaces, review sources, and people do they
    consult?
3.  Which specifications are difficult to understand?
4.  How much time do they spend comparing options?
5.  What causes confusion, distrust, or decision delay?
6.  Which purchase constraints are non-negotiable?
7.  Would they trust an AI agent to research and shortlist products?
8.  What evidence would they need before accepting a recommendation?
9.  Which actions should always require user approval?
10. What would make them return to CartAssist?

Do not claim the problem is validated until primary research supports
it.

------------------------------------------------------------------------

## 4. Product scope

### MVP objective

Demonstrate that a coordinated AI system can turn a consumer's laptop
requirements into a relevant, evidence-backed shortlist and a
user-approved purchase handoff.

### Core user journey

1.  User describes their needs, budget, and preferences.
2.  CartAssist converts the request into structured constraints.
3.  The orchestrator creates a research plan.
4.  Discovery finds candidate products from approved data sources.
5.  Verification checks product facts, prices, availability, and source
    freshness where supported.
6.  Comparison evaluates candidates against user constraints.
7.  Decision produces a ranked shortlist with explanations and
    trade-offs.
8.  User reviews the evidence and recommendation.
9.  Purchase preparation creates a cart or merchant handoff.
10. User explicitly approves any external purchase action.

### MVP features

-   Shopping request interface
-   Structured requirement extraction
-   Product discovery from a curated, traceable catalogue
-   Product specification verification
-   Product comparison
-   Constraint-aware ranking
-   Explanation of recommendation and trade-offs
-   Source links and data freshness indicators
-   Shopping session history
-   Cart preparation / merchant checkout handoff
-   Human approval checkpoints
-   Agent execution trace and error visibility
-   Basic evaluation and analytics dashboard

### Explicitly out of scope for the first MVP

-   Autonomous payment or placing orders without user approval
-   Storing payment credentials
-   Supporting every ecommerce category
-   Guaranteed live price coverage across all merchants
-   Unverified scraping that violates website terms
-   A production-scale marketplace or merchant integration network
-   Claims of actual conversion lift without a controlled measurement

### Data transparency rule

Every displayed product claim should have a traceable source or be
explicitly labelled as sample/demo data. Show when data was last checked
if a timestamp exists. If price or availability cannot be verified,
state that clearly rather than inventing a current value.

------------------------------------------------------------------------

## 5. The seven mandatory project pillars

Every major project review, demo, and portfolio case study must address
all seven pillars.

### Pillar 1 --- Real user problem

Evidence: - Target segment definition - User interviews and/or survey -
Current shopping journey - Pain-point evidence - Problem statement -
Research limitations

### Pillar 2 --- Before vs. after

Show the manual shopping journey compared with the CartAssist-assisted
journey.

Potential measures: - Time to create a shortlist - Number of websites or
tabs used - Number of products compared - User-reported effort -
Decision confidence

Record a baseline before claiming improvement.

### Pillar 3 --- AI workflow

Show the complete workflow:

**User input → planning → agent/tool execution → verification →
comparison → recommendation → human review → purchase handoff.**

Show actual tool calls, structured agent outputs, state transitions, and
human approval---not merely a diagram of multiple LLM prompts.

### Pillar 4 --- Evaluation

Evaluate both individual agent tasks and end-to-end shopping outcomes.

Candidate metrics: - Constraint satisfaction rate - Product
relevance@5 - Specification accuracy - Price accuracy against a
timestamped source - Source coverage - Task completion rate -
Recommendation acceptance - Average latency - Cost per completed task

Define the numerator, denominator, test dataset, and pass threshold for
each metric before reporting results. Do not report an accuracy score
without a reproducible evaluation method.

### Pillar 5 --- Failure modes

Test and document: - Hallucinated specifications - Stale prices -
Unavailable products - Conflicting sources - Missing data - Incorrect
budget calculations - Recommendations violating hard constraints -
Duplicate or irrelevant products - Agent loops and repeated tool calls -
Orchestrator or tool outages - Invalid structured outputs

### Pillar 6 --- Guardrails and fallbacks

-   Never invent prices, availability, or specifications.
-   Preserve source URLs and retrieval timestamps.
-   Reject or flag recommendations that violate hard constraints.
-   Require user approval before external purchase actions.
-   Apply explicit budget limits.
-   Limit tool calls, retries, and execution time.
-   Provide a clear fallback when a source or agent fails.
-   Escalate uncertain cases to the user.
-   Do not store payment credentials.
-   Log meaningful decisions and errors without exposing secrets.

### Pillar 7 --- Business impact

Potential outcomes to investigate: - Shopping research time saved -
Shortlist completion - Recommendation acceptance - Checkout handoff
rate - Purchase conversion, only if reliably measurable - User trust and
repeat usage - Cost per shopping session - Potential reduction in
unsuitable purchases

Separate measured outcomes from projections and business-case
assumptions.

------------------------------------------------------------------------

## 6. Proposed multi-agent architecture

The design uses one orchestrator and five specialist agents. The exact
implementation should be validated with a small prototype before
expanding.

### Master Orchestrator

Responsibilities: - Parse the user request - Maintain shopping-session
state - Create a plan - Delegate tasks - Enforce workflow order - Handle
timeouts and failures - Request human approval - Produce a final
structured result

### 1. Discovery Agent

Responsibilities: - Search approved product sources or catalogue - Find
candidate products - Return product identifiers and source references -
Avoid unsupported claims

Example output fields: - Product ID - Product title - Brand - Listed
price - Key specifications - Seller / merchant - Source URL - Retrieval
timestamp

### 2. Verification Agent

Responsibilities: - Check specifications against source records - Check
price and availability where the source supports it - Identify
conflicting or missing information - Mark each claim as verified,
unverified, stale, or conflicting

### 3. Comparison Agent

Responsibilities: - Compare products against user requirements -
Separate hard constraints from preferences - Identify trade-offs -
Produce a consistent comparison structure

### 4. Decision Agent

Responsibilities: - Rank suitable products - Explain why each product
matches - Explain compromises and missing information - Avoid presenting
a ranking as objective if weights are subjective

### 5. Purchase Preparation Agent

Responsibilities: - Prepare a selected product/cart summary - Check
budget and chosen variant - Generate a merchant handoff link where
available - Request user confirmation before external actions

### Important architecture principle

Do not build five independent chatbots. Each agent must have: - A
bounded responsibility - Defined input and output schema - Approved
tools - Success criteria - Failure behaviour - Tests

The orchestrator should coordinate actual tasks and pass structured
outputs between agents. Use deterministic code for calculations,
constraint checks, and permissions wherever possible; use an LLM where
language understanding or synthesis is useful.

------------------------------------------------------------------------

## 7. Proposed technology stack

This is the recommended starting stack, not a claim that it has already
been installed or implemented.

  -----------------------------------------------------------------------
  Layer                   Technology              Purpose
  ----------------------- ----------------------- -----------------------
  Frontend                Next.js + TypeScript    Consumer application

  UI                      Tailwind CSS +          Interface and
                          shadcn/ui               components

  Backend API             Python + FastAPI        API and business logic

  Agent orchestration     LangGraph               Stateful multi-agent
                                                  workflow

  LLM inference           Groq API                Model inference

  Database                PostgreSQL / Supabase   Users, products,
                                                  sessions, events

  Semantic retrieval      pgvector, optional      Product and text
                                                  retrieval

  Data analysis           Pandas                  Data preparation and
                                                  analysis

  Visualization           Plotly                  Analytics dashboard

  Testing                 Pytest                  Backend and agent tests

  UI prototyping          Figma                   Wireframes and
                                                  prototypes

  Deployment              Vercel + Supabase or    Hosting
                          equivalent              

  Observability           LangSmith or an         Traces and debugging
                          equivalent, optional    

  Tool interoperability   MCP, optional           Standardized tool
                                                  integration

  Workflow automation     n8n, optional           Peripheral automations
  -----------------------------------------------------------------------

### Cost and complexity rules

-   Prefer free tiers and local development.
-   Verify current pricing and limits before choosing a paid service.
-   Do not introduce vector search unless semantic retrieval provides a
    demonstrated benefit.
-   Do not add n8n if the core workflow is already adequately handled by
    LangGraph.
-   Keep the first data catalogue small, clean, and traceable.
-   Avoid unnecessary microservices.
-   Use a modular monolith initially.

------------------------------------------------------------------------

## 8. Product Management portfolio deliverables

CartAssist must be presented as a complete product case study, not just
a code repository.

### A. Product discovery and strategy

-   Problem statement
-   Research plan
-   Interview guide and findings
-   Survey findings, if collected
-   User personas
-   Customer journey map
-   Pain-point analysis
-   Competitor benchmarking
-   Market opportunity analysis
-   Product vision and positioning
-   Assumptions and risks

### B. Product documentation

-   PRD --- Product Requirements Document
-   BRD --- Business Requirements Document
-   Functional requirements
-   Non-functional requirements
-   User stories
-   Acceptance criteria
-   Scope and prioritization
-   Product roadmap
-   Decision log

### C. UX and design

-   Information architecture
-   User flows
-   Low-fidelity wireframes
-   Mid-fidelity wireframes
-   High-fidelity prototype
-   Usability test plan and findings

### D. Data and business analysis

-   Market sizing (TAM/SAM/SOM), with transparent assumptions
-   Competitor pricing and feature analysis
-   Product catalogue analysis
-   Consumer shopping behaviour analysis
-   Funnel analysis
-   KPI tree
-   Business model
-   Unit economics assumptions
-   Business impact assessment

### E. AI product management

-   Agent architecture
-   Agent input/output contracts
-   Workflow diagrams
-   Evaluation dataset and protocol
-   Evaluation report
-   Failure-mode analysis
-   Guardrail specification
-   Human-in-the-loop design
-   AI cost and latency analysis

### F. Execution evidence

-   Working MVP
-   Test report
-   Deployment
-   Product demo
-   Technical architecture
-   Release notes

### G. Business outcomes

-   Baseline vs. assisted journey
-   Time and effort analysis
-   Recommendation quality
-   User acceptance testing
-   Business case
-   Future roadmap

Do not create documents only to increase the file count. Each artifact
should support a decision, implementation, validation, or communication
need.

------------------------------------------------------------------------

## 9. Initial screens and wireframes

Plan these eight main screens:

1.  **Home page:** Product explanation and shopping request entry.
2.  **Shopping request:** Collect budget, use case, preferences, and
    hard constraints.
3.  **Agent activity:** Show what the agents are doing and which sources
    they are using.
4.  **Product discovery:** Display candidate products and filters.
5.  **Comparison:** Compare specifications and constraints.
6.  **Recommendation:** Show ranking, evidence, confidence, and
    trade-offs.
7.  **Purchase approval:** Review selected product, variant, merchant,
    price, and checkout handoff.
8.  **Analytics dashboard:** Show shopping funnel, agent quality,
    failures, cost, and latency.

Create low-fidelity wireframes before high-fidelity UI. Test the journey
before spending time polishing visuals.

------------------------------------------------------------------------

## 10. KPI framework

### Proposed North Star Metric

**Successful Assisted Shopping Sessions**

A session counts only when the system returns a relevant, sufficiently
verified recommendation and the user explicitly accepts the shopping
decision or proceeds to the approved handoff. Define the exact event and
denominator before implementation.

### Supporting metric groups

**Discovery** - Search success rate - Relevant products found - Product
relevance@5

**Trust** - Specification accuracy - Price accuracy - Source coverage -
Unverified claim rate

**Experience** - Task completion rate - Time to shortlist -
User-reported effort - Recommendation acceptance

**Business** - Cart handoff rate - Purchase conversion, if observable -
Repeat usage - Cost per completed session

**Operations** - Agent failure rate - Human intervention rate - Average
latency - Average model/tool cost per session

Avoid optimizing a single metric in isolation. For example, reducing
latency must not cause a drop in verification quality.

------------------------------------------------------------------------

## 11. Research and data principles

### Primary research

Conduct exploratory interviews with an initial target of 8--12 laptop
buyers. This is a practical discovery target, not a statistically
representative sample.

Ask about actual past behaviour rather than only hypothetical interest.

Capture: - Participant code, not unnecessary personal identifiers -
Buyer context - Purchase task - Current process - Pain points - Evidence
and quotes with permission - Researcher interpretation - Limitations

### Secondary research

Use publicly accessible and appropriately licensed sources. Record: -
Source name - URL - Collection date - Data fields collected - Usage
permission / terms checked - Known limitations

### Product data

Use a curated, traceable dataset for the MVP. Keep sample/demo records
visibly labelled. Do not imply a static catalogue is live inventory.

### Data analysis

Keep notebooks or scripts reproducible. Document data origin, cleaning,
exclusions, assumptions, and definitions. Store raw and processed data
separately where licensing permits.

------------------------------------------------------------------------

## 12. Business model hypotheses

Possible models to investigate, not confirmed decisions:

1.  Affiliate referral revenue, subject to merchant programme approval
    and transparent disclosure.
2.  Sponsored placements, only with clear labelling and separation from
    organic ranking.
3.  Premium shopping research features.
4.  B2B shopping-assistant infrastructure for merchants, as a later
    direction.

The initial MVP should prioritize consumer trust and product usefulness
over monetization complexity.

Do not let affiliate commissions silently influence product ranking. If
monetization is tested, disclose it and preserve ranking integrity.

------------------------------------------------------------------------

## 13. Development roadmap

Indicative solo-developer plan: approximately 10--12 weeks, depending on
availability, research access, integration complexity, and testing.

  Phase                       Main output
  --------------------------- ------------------------------------------
  1\. Discovery               User research and problem validation
  2\. Product strategy        PRD, BRD, scope, KPI tree
  3\. UX                      User flows, wireframes, prototype
  4\. Data foundation         Curated catalogue and source tracking
  5\. Agent prototype         Orchestrator and specialist agents
  6\. Application             Frontend, backend, database integration
  7\. Evaluation and safety   Test suite, failure modes, guardrails
  8\. Portfolio release       Demo, business case, case study, roadmap

### Recommended first milestone

Complete the **CartAssist Product Blueprint** before substantial
coding: - Product vision - Problem and research plan - PRD - BRD - User
journeys - Competitive analysis - KPI tree - MVP scope - Initial
wireframes - Key assumptions and risks

------------------------------------------------------------------------

## 14. Shareability and future migration requirements

This is a mandatory project requirement. CartAssist must remain
understandable and portable if it moves to another ChatGPT account, AI
assistant, developer, laptop, repository, or hosting provider.

### A. Single source of truth

Maintain all important project context in the Git repository, not only
in ChatGPT conversations.

Recommended top-level files:

``` text
CartAssist/
├── README.md
├── PROJECT_CONTEXT.md
├── CURRENT_STATUS.md
├── DECISIONS.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── .env.example
├── docs/
│   ├── product/
│   │   ├── PRODUCT_VISION.md
│   │   ├── PRD.md
│   │   ├── BRD.md
│   │   ├── USER_RESEARCH.md
│   │   ├── COMPETITOR_ANALYSIS.md
│   │   ├── USER_PERSONAS.md
│   │   ├── USER_JOURNEYS.md
│   │   ├── USER_STORIES.md
│   │   ├── KPI_TREE.md
│   │   ├── BUSINESS_CASE.md
│   │   └── ROADMAP.md
│   ├── design/
│   │   ├── USER_FLOWS.md
│   │   └── WIREFRAMES.md
│   ├── architecture/
│   │   ├── SYSTEM_DESIGN.md
│   │   ├── AGENT_ARCHITECTURE.md
│   │   ├── DATA_MODEL.md
│   │   └── API_CONTRACT.md
│   ├── ai/
│   │   ├── EVALUATION.md
│   │   ├── FAILURE_MODES.md
│   │   └── GUARDRAILS.md
│   ├── analytics/
│   │   ├── METRIC_DEFINITIONS.md
│   │   └── DATA_DICTIONARY.md
│   └── operations/
│       ├── SETUP.md
│       ├── DEPLOYMENT.md
│       ├── BACKUP_RESTORE.md
│       └── MIGRATION.md
├── data/
│   ├── README.md
│   ├── sample/
│   └── processed/
├── frontend/
├── backend/
├── evaluation/
├── tests/
└── scripts/
```

Only create folders when they are needed. Keep this structure as the
intended organization, not a claim that these files already exist.

### B. Git and repository rules

-   Use Git for version control.
-   Host the repository in a private GitHub repository during
    development.
-   Make it public only after checking for secrets, personal data,
    licensed datasets, and confidential information.
-   Commit small, meaningful changes.
-   Use descriptive commit messages.
-   Tag stable milestones/releases.
-   Keep a `CHANGELOG.md`.
-   Use branches for significant features.
-   Never commit `.env`, credentials, database dumps containing personal
    data, or private API responses.
-   Include a clear `LICENSE` only after deciding what may legally be
    reused.
-   Include setup instructions and a safe sample dataset so another
    developer can run the project.

### C. Environment portability

-   Pin dependencies (`requirements`/lock files and package lock files).
-   Document supported Python and Node versions.
-   Provide `.env.example` with variable names and placeholder values
    only.
-   Use environment variables for secrets and environment-specific
    settings.
-   Avoid absolute local file paths.
-   Avoid relying on one developer's machine-specific configuration.
-   Provide database migrations.
-   Provide seed scripts for non-sensitive sample data.
-   Document all external services and required accounts.
-   Provide health checks and a repeatable local startup procedure.

### D. Database portability

-   Use PostgreSQL-compatible schema design.
-   Store schema changes in version-controlled migrations.
-   Provide a safe seed dataset.
-   Document backup and restore steps.
-   Document how to export and import records.
-   Keep product source references and timestamps.
-   Avoid depending on undocumented manual database changes.
-   Do not store secrets or payment credentials in the database.

### E. AI-provider portability

Keep the application independent of a single model provider as far as
practical.

-   Put model calls behind a small provider interface.
-   Keep prompts and structured output schemas in version-controlled
    files.
-   Make model name and provider configurable.
-   Avoid provider-specific response formats spreading throughout
    business logic.
-   Define fallback behaviour when a model provider is unavailable.
-   Record model/provider versions in evaluation results.
-   Re-run evaluation when changing models.

### F. Data portability

-   Keep source metadata and collection dates.
-   Document dataset licences and permitted uses.
-   Use CSV or JSON for safe portable sample datasets where appropriate.
-   Use explicit schemas and data dictionaries.
-   Do not bundle restricted third-party data in a public repository.
-   Keep synthetic demo data clearly labelled.
-   Make ingestion repeatable rather than relying on manual edits.

### G. AI-account migration

When moving to another ChatGPT account or AI assistant, provide: 1. This
migration brief. 2. The latest `CURRENT_STATUS.md`. 3. The repository
URL or a repository archive. 4. Relevant PRD, architecture, and decision
documents. 5. A clear next task. 6. No API keys or credentials.

The receiving assistant must inspect the repository and current status
before proposing changes. It must not assume the old conversation is
available.

### H. Handoff checklist

Before handing the project to another person or AI:

-   [ ] Repository is accessible to the recipient.
-   [ ] README explains the product and setup.
-   [ ] Current status is up to date.
-   [ ] Decisions and open questions are documented.
-   [ ] Dependencies are pinned.
-   [ ] `.env.example` is present.
-   [ ] No secrets are committed.
-   [ ] Database migrations are included.
-   [ ] Safe sample data is included.
-   [ ] Tests and known failures are documented.
-   [ ] Deployment and restore instructions are available.
-   [ ] Dataset permissions are documented.
-   [ ] Next actions are specific and prioritized.

------------------------------------------------------------------------

## 15. Project status at handoff

### Confirmed decisions

-   Project name: CartAssist.
-   Product category: Agentic commerce.
-   Initial market: India.
-   Initial category: Laptops.
-   Initial audience: Students and early-career professionals, with
    first-time and budget-conscious buyers as relevant subsegments.
-   Product approach: Consumer-facing multi-agent shopping assistant.
-   Technical ambition: Advanced multi-agent system.
-   Portfolio objective: Demonstrate Product Management and AI Product
    Management capabilities.
-   Mandatory framework: The seven project pillars in Section 5.
-   Purchase actions must remain under explicit human control.
-   Project must be shareable and future-migratable.

### Proposed, not yet confirmed through implementation

-   Next.js, FastAPI, LangGraph, Groq, Supabase/PostgreSQL, Pandas,
    Plotly.
-   Five specialist agents plus orchestrator.
-   Eight core screens.
-   8--12 exploratory interviews.
-   10--12 week development estimate.
-   Candidate metrics and business models.

### Not yet established by this handoff

-   Whether a GitHub repository has been created.
-   Whether any code has been written.
-   Whether user research has been conducted.
-   Whether product data has been collected or licensed.
-   Whether APIs or hosting services have been connected.
-   Whether any AI agents have been implemented.
-   Whether any evaluation results exist.
-   Whether a prototype or deployment exists.

The receiving assistant must verify these items with the owner or
repository rather than assuming progress.

------------------------------------------------------------------------

## 16. Immediate next actions

Work in this order:

1.  Create the CartAssist GitHub repository.
2.  Add this handoff document as `PROJECT_CONTEXT.md` or
    `docs/MIGRATION_BRIEF.md`.
3.  Create `CURRENT_STATUS.md`, `DECISIONS.md`, and `README.md`.
4.  Draft the product vision and research plan.
5.  Conduct exploratory user research.
6.  Build competitor and market analysis from cited sources.
7.  Draft PRD and BRD.
8.  Define the KPI tree and MVP acceptance criteria.
9.  Create user flows and wireframes.
10. Prototype the agent workflow using a small, traceable product
    dataset.

Do not start by implementing all five agents. First validate the problem
and test whether a simpler workflow can deliver the intended user value.

------------------------------------------------------------------------

## 17. Copy-and-paste prompt for the next AI account

You can paste the following prompt into another ChatGPT account after
attaching this document and, ideally, providing the repository.

> I am continuing a project called CartAssist. Read the attached
> CartAssist Project Migration & Collaboration Brief completely and
> treat it as the initial source of truth.
>
> Act as my senior Product Manager, AI Product Architect, and practical
> technical mentor. The project is a consumer-facing multi-agent AI
> shopping assistant for the Indian market, initially focused on laptop
> purchases by students and early-career professionals.
>
> The product should understand user requirements, discover products,
> verify information, compare alternatives, explain trade-offs, and
> prepare a purchase handoff with explicit human approval.
>
> The project must demonstrate seven pillars: (1) real user problem, (2)
> before vs. after, (3) AI workflow, (4) evaluation, (5) failure modes,
> (6) guardrails and fallbacks, and (7) business impact.
>
> Help me build this as a strong Product Management portfolio case
> study. Include user research, competitor analysis, PRD, BRD, user
> stories, acceptance criteria, wireframes, business and data analysis,
> KPI tree, agent architecture, AI evaluation, failure analysis,
> guardrails, a working MVP, and a business case.
>
> Treat the technology stack in the brief as proposed, not implemented.
> Verify the actual repository and project status before suggesting code
> changes. Do not invent completed work, research results, metrics,
> prices, market sizing, or business outcomes.
>
> Keep the project affordable and manageable for one developer using AI
> assistance. Give concise, step-by-step guidance. When providing coding
> prompts, label each one IDE or CLI. Keep project documentation in the
> repository so the work remains shareable and migratable to other AI
> accounts, developers, and environments.
>
> First, summarize the confirmed decisions, identify what is still
> unknown, inspect the available repository if provided, and recommend
> the single highest-priority next action. Do not begin coding until the
> product foundation and immediate task are clear.

------------------------------------------------------------------------

## 18. Change management

Whenever the owner changes the product name, scope, technology, target
audience, architecture, or major requirements:

1.  Update this context document.
2.  Record the decision in `DECISIONS.md`.
3.  Update affected PRD, BRD, architecture, and roadmap documents.
4.  Update `CURRENT_STATUS.md`.
5.  Record implementation changes in `CHANGELOG.md`.
6.  Keep older decisions in the history rather than silently erasing
    them.

**Project continuity rule:** The repository and its version-controlled
documentation are the durable source of truth. ChatGPT conversations are
collaboration sessions, not the only place where project knowledge
lives.

------------------------------------------------------------------------

**End of migration brief.**
