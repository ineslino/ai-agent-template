# Project Context: AI-Assisted Project Template

## 1. Purpose

This repository is a reusable template for software projects developed with AI assistance. It standardises how agents reason, how work is documented and how context is reconstructed across sessions and providers.

The template provides portable behavior rules, a session protocol, a documentation structure and guardrails against scope drift, unverified claims and unnecessary complexity.

## 2. Scope

This template defines:

- how work is organised;
- how an agent communicates and makes decisions;
- where project context, requirements, decisions and execution state belong;
- how changes are validated and handed over.

It does not define application code, business requirements, a technology stack, a runtime architecture or a deployment model. Those decisions belong to the derived project.

## 3. Sources of truth

[docs/authority.md](authority.md) defines precedence within the repository. In particular:

1. `AGENTS.md` owns agent behavior and execution limits.
2. `AI_INSTRUCTIONS.md` owns the session workflow.
3. This file owns the template's purpose, scope and boundaries.
4. Project-specific requirements, code, configuration and tests are defined after bootstrap.

Do not infer project-specific decisions from this template.

## 4. Documentation model

- `AGENTS.md`: behavior, reasoning, safety and validation rules.
- `AI_INSTRUCTIONS.md`: session start, execution and session end protocol.
- `README.md`: template purpose, quick start and structure.
- `docs/project_context.md`: stable description of the derived project.
- `docs/feature_specs/`: requirements, scope and acceptance criteria.
- `docs/architecture_decisions.md`: significant technical decisions and consequences.
- `docs/progress.md`: current focus, completed work, blockers and next actions.
- `session_summary.md`: most recent work summary and resume steps.
- `docs/setup.md`: prerequisites, installation, execution, tests and troubleshooting.
- `docs/future_notes.md`: ideas that are not committed scope.

Each document should own one responsibility. Update an existing owner before creating another document.

## 5. Bootstrap workflow

When using this template for a real project:

1. review and adapt `AGENTS.md` only for explicit project constraints;
2. replace this file with project-specific context;
3. replace `docs/setup.md` with real setup and validation commands;
4. initialise `docs/progress.md` and `session_summary.md`;
5. define requirements in `docs/feature_specs/` when the scope warrants it;
6. keep code, configuration, tests and documentation aligned.

## 6. Non-goals

The template does not:

- enforce a particular language, framework, cloud or deployment model;
- replace engineering judgment or project governance;
- require a feature specification for trivial changes;
- auto-generate documentation without material value;
- provide answers for decisions that belong to a derived project.

## 7. Scope boundary

Anything not defined by this template must be decided explicitly in the derived project and recorded in the document that owns it. The template provides guardrails, not project-specific answers.
