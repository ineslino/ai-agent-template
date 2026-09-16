# File Creation Guide

Use this guide to decide where information belongs. Prefer updating the existing owner over creating another document.

## Files included in the template

### Universal instructions

- `AGENTS.md`: behavior, reasoning, safety and execution limits.
- `AI_INSTRUCTIONS.md`: session protocol and continuity.
- `README.md`: template purpose, quick start and examples.

Preserve these files when deriving a project, but adapt them when explicit project constraints require it. Do not add private or organization-specific context to the reusable baseline.

### Optional provider wrappers

- `CLAUDE.md`
- `.cursorrules`
- `.github/copilot-instructions.md`

Keep only the wrappers supported by the project. Each wrapper must contain provider integration only and must defer to the universal files.

### Documentation framework

- `docs/project_context.md`: template placeholder for stable project context.
- `docs/setup.md`: setup placeholder for real project commands.
- `docs/authority.md`: precedence and governance.
- `docs/documentation_structure.md`: documentation map.
- `docs/file_creation_guide.md`: this guide.
- `docs/architecture_decisions.md`: ADR register.
- `docs/future_notes.md`: non-binding ideas.
- `docs/progress.md`: current execution state.
- `session_summary.md`: latest session snapshot.
- `docs/feature_specs/`: requirements and acceptance criteria when needed.

## Bootstrap a derived project

1. Replace `docs/project_context.md` with the real purpose, scope, architecture summary and current reality.
2. Replace `docs/setup.md` with prerequisites, installation, execution, tests and troubleshooting.
3. Reset `docs/progress.md` to the actual focus, completed work, blockers and next actions.
4. Reset `session_summary.md` with the bootstrap date, decisions, files and resume steps.
5. Create a PRD or feature specification only if the requirements need a durable, reviewable document.
6. Review provider wrappers and remove unsupported ones.

## Feature requirements

For a single product or MVP, copy `_TEMPLATE.md` to `prd.md` and evolve that document as scope changes.

For independent features in a multi-feature project, create `YYYY-MM-DD-feature-name.md` from `_TEMPLATE.md`.

Use a feature specification when the work is non-trivial, spans multiple files or sessions, needs explicit acceptance criteria or has non-obvious decisions. Do not create one for a trivial change unless the project requires it.

## Architectural decisions

Add an entry to `docs/architecture_decisions.md` for decisions that affect structure, technology, security, cost, compatibility, operations or other hard-to-reverse concerns.

Each entry should include context, decision, rationale, consequences, status and date. Record alternatives when they materially influenced the choice.

## Active work and ideas

- Update `docs/progress.md` when focus, completion, blockers or next actions change.
- Update `session_summary.md` at the end of each meaningful session with evidence and resume steps.
- Put uncommitted ideas in `docs/future_notes.md`, clearly marked as non-binding.

## Provider-specific additions

When adding support for another provider, create its native wrapper only if the project uses it. The wrapper should:

1. point to `AGENTS.md` and `AI_INSTRUCTIONS.md`;
2. contain only provider-specific integration details;
3. state that universal rules take precedence;
4. avoid credentials, private paths and project-specific assumptions that do not belong in the wrapper.

## What not to create

Avoid:

- duplicate documentation with overlapping ownership;
- new document types for information already covered by an existing file;
- provider-specific rules in universal files;
- documentation with no operational, decision or continuity value;
- extra README or configuration files unless a separately distributed component needs one.

Do not create a feature specification, ADR, changelog, contribution guide or testing document by default. Add it when the project scope or operational need justifies it.

## Decision tree

```text
New information?
│
├─ Agent behavior, safety or reasoning       → AGENTS.md
├─ Session protocol or continuity            → AI_INSTRUCTIONS.md
├─ Provider integration                       → provider wrapper
├─ Project purpose, scope or stable reality  → docs/project_context.md
├─ Requirement or acceptance criteria         → docs/feature_specs/
├─ Technical decision                         → docs/architecture_decisions.md
├─ Current work, blocker or next action       → docs/progress.md
├─ Latest session and resume evidence         → session_summary.md
├─ Setup, execution or troubleshooting        → docs/setup.md
├─ Non-binding idea                           → docs/future_notes.md
└─ Documentation governance or file map       → docs/authority.md or
                                                docs/documentation_structure.md
```

When the information does not fit one owner, clarify the responsibility before creating a new file.
