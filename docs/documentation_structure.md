# Documentation Structure

This map describes the default structure of the template. A derived project may add files when they have a distinct, justified responsibility.

See also:

- [authority.md](authority.md) for precedence when sources conflict;
- [file_creation_guide.md](file_creation_guide.md) for creation rules;
- [README.md](../README.md) for bootstrap instructions.

## Root-level files

### Universal

- `README.md`: purpose, quick start and structure.
- `AGENTS.md`: agent behavior, reasoning, safety and execution limits.
- `AI_INSTRUCTIONS.md`: session protocol and continuity.
- `session_summary.md`: most recent session snapshot.

### Optional provider wrappers

- `CLAUDE.md`: Claude-specific integration.
- `.cursorrules`: Cursor-specific integration.
- `.github/copilot-instructions.md`: GitHub Copilot-specific integration.

Provider wrappers must remain thin and defer to the universal files.

## `docs/` directory

- `project_context.md`: project purpose, scope and stable reality.
- `progress.md`: current focus, completed work, blockers and next actions.
- `architecture_decisions.md`: significant technical decisions and rationale.
- `authority.md`: documentation precedence and governance.
- `documentation_structure.md`: this map.
- `file_creation_guide.md`: when and where to create files.
- `setup.md`: prerequisites, installation, execution, tests and troubleshooting.
- `future_notes.md`: non-binding ideas and hypotheses.
- `feature_specs/`: requirements and acceptance criteria when needed.
  - `README.md`: feature-specification guidance.
  - `_TEMPLATE.md`: starting structure for a specification.
  - `prd.md`: living product requirements document when applicable.
  - `YYYY-MM-DD-feature-name.md`: independent feature specification when applicable.

## Ownership rule

Each document should own one category of information. Update the existing owner before creating a new file, and keep the map and cross-references aligned when the structure changes.
