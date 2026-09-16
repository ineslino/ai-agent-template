# Authority, Precedence and Documentation Governance

This document defines how repository instructions, documentation and implementation evidence are interpreted. It governs the template's documentation model and does not override higher-level instructions or the explicit task.

See also:

- [documentation_structure.md](documentation_structure.md) for the file map;
- [file_creation_guide.md](file_creation_guide.md) for creation rules;
- [README.md](../README.md) for the quick reference.

## 1. Precedence within the repository

When repository sources conflict, use this order:

1. **`AGENTS.md`**
   Defines agent behavior, reasoning, safety, execution limits and verification expectations.

2. **`AI_INSTRUCTIONS.md`**
   Defines session start, execution, verification and session end protocol.

3. **Provider-specific wrappers**
   `CLAUDE.md`, `.cursorrules` and `.github/copilot-instructions.md` may add provider integration. They must not override universal rules.

4. **Approved feature specifications**
   Define requirements, scope and acceptance criteria. The most recent approved version applies.

5. **`docs/project_context.md`**
   Defines the stable purpose, scope, architecture summary and current project reality.

6. **`docs/architecture_decisions.md`**
   Records why significant decisions were made. It is historical and explanatory, not a source of unapproved scope.

7. **Execution state**
   `docs/progress.md` and `session_summary.md` describe current work, blockers and next actions.

8. **Other documentation**
   Supplementary, exploratory or historical information that cannot override the sources above.

If two sources at the same level conflict, prefer the newer source and the one closer to executable behavior. Record the correction in the document that owns the information.

## 2. Documentation roles

Each document has one primary responsibility:

- **Behavior:** `AGENTS.md`
- **Session protocol:** `AI_INSTRUCTIONS.md`
- **Template and project identity:** `README.md` and `docs/project_context.md`
- **Requirements:** `docs/feature_specs/`
- **Technical history:** `docs/architecture_decisions.md`
- **Active state:** `docs/progress.md` and `session_summary.md`
- **Onboarding and operation:** `docs/setup.md`
- **Exploration:** `docs/future_notes.md`

Do not duplicate the same rule or fact across several files. If information becomes authoritative, move it to the correct owner. If it becomes obsolete, remove it instead of allowing it to drift.

## 3. Documentation and implementation

Documentation describes intent, scope and understanding. Executable code, configuration and tests define or evidence observed behavior.

When documentation and implementation disagree:

1. report the mismatch;
2. verify the behavior with the smallest relevant check;
3. update the owning documentation or obtain a scope decision;
4. do not claim that the intended behavior is implemented without evidence.

## 4. Adding or modifying documentation

- Update an existing document before creating a new one.
- Create a new document only when it adds material value or owns a distinct responsibility.
- Do not put provider-specific instructions in universal files.
- Do not place credentials, personal data, machine-specific paths or organization-specific rules in the reusable template.

The structure succeeds when a new contributor or agent can understand what exists, what is in progress, what changed and how to verify it without relying on conversation history.
