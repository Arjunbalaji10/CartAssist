# Contributing

## Start here

Read PROJECT_CONTEXT.md completely, then CURRENT_STATUS.md, DECISIONS.md, README.md and AGENTS.md. Inspect Git status, branch and remote; preserve unrelated work. The brief supplies product context, while newer explicit owner instructions supersede it. Record overrides and keep affected documents synchronized.

Task 05 authorizes foundation documentation only. Application development, dependency installation, commits and pushes are outside this task. No application setup is available yet.

## Evidence and product discipline

- Label confirmed decisions, proposals, assumptions, verified research, implementation and measured results separately.
- Cite research sources and collection dates; document permissions, methods and limitations. Obtain permission for participant quotes and use participant codes.
- Label synthetic/sample products; retain source URLs and retrieval timestamps. State when price, availability or specifications cannot be verified.
- Address all seven mandatory pillars in major reviews, demos and the portfolio: real user problem, before vs. after, AI workflow, evaluation, failure modes, guardrails and fallbacks, business impact.
- Define baselines and metric numerators, denominators, datasets and pass thresholds before reporting improvements or accuracy.
- Keep India, laptops and smartphones, target users, human approval and the four-week/60–80 hour capacity constraint visible in prioritization. Validate proposed technology before adopting it.

## Collaboration and version control

Use focused branches for significant future changes and small descriptive commits when authorized. Review diffs for consistency and sensitive content; run checks appropriate to the change. Update CURRENT_STATUS.md, DECISIONS.md and CHANGELOG.md when their facts change. Tag stable milestones when authorized.

Keep development hosting private and verify visibility separately. Review secrets, personal data, dataset permissions and confidential material before any public release. Licence choice remains pending; do not imply reuse permission.

Do not expose secrets in logs, prompts or documents. .gitignore is a safeguard, not a secret scanner, and does not remove already tracked data. Do not store payment credentials. Require explicit human approval before external purchase actions.

## Future development and portability

When implementation is authorized, use repository-relative paths and document supported Python/Node versions, pinned dependency and lock files, external accounts, service limits and exact local startup commands. Create .env.example only when configuration is defined, with names and placeholders only; keep actual environments private.

Keep prompts and structured schemas version controlled, place model calls behind a configurable provider interface and document fallback behaviour. Record model/provider versions in evaluations and re-evaluate changes. Prefer deterministic calculations, constraints and permission checks.

Use version-controlled database migrations, safe seeds, and documented export/import, backup/restore and health checks when applicable. Track data provenance, licences, cleaning and schemas; separate raw and processed data. Only publish explicitly reviewed sample data. Add folders and tooling when needed, with meaningful verification rather than empty scaffolding.

For handoff, supply the brief, latest status, decisions, relevant artifacts, repository/archive and one specific next task. Document missing setup or evidence honestly; never transfer credentials through the repository.
