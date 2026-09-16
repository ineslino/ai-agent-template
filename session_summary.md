# Session Summary

## Session date

- 2026-09-16

## What was accomplished

- Audited the repository against the current global and project agent-instruction model.
- Replaced the old project-specific English `AGENTS.md` with a portable PT-PT baseline.
- Removed private paths, personal setup, organization-specific guidance and provider-specific operational rules from reusable instructions.
- Reworked `AI_INSTRUCTIONS.md` to make session start, execution gates, validation and closeout explicit.
- Reduced `CLAUDE.md` to a thin provider wrapper.
- Corrected the stale session-protocol reference and aligned the documentation ownership model.
- Simplified bootstrap, feature-specification and architecture-decision guidance.
- Passed structural, local-link, private-reference, diff and disposable-copy checks; synchronized copies also match the local agent files.

## Decisions made and rationale

- **Universal instructions remain provider-agnostic:** provider integrations belong only in their wrappers.
- **The repository remains the source of truth:** no external storage, machine path or personal setup is required by the template.
- **Documentation and implementation are separate evidence layers:** intent comes from the owning document, while executable behavior must be verified from code, configuration or tests.
- **The template has no runtime claim:** setup and validation placeholders must be replaced when bootstrapping a real project.

## Open questions or issues discovered

- No blocking issue remains in the template baseline.
- Runtime validation is `N/A` by design because this repository has no application runtime to exercise.

## Exact next steps to resume work

1. Validate the template with a real derived project when a representative project is available.
2. Add or retain provider wrappers only where the derived project needs them.

## Files modified

- `AGENTS.md`
- `AI_INSTRUCTIONS.md`
- `CLAUDE.md`
- `README.md`
- `docs/project_context.md`
- `docs/authority.md`
- `docs/file_creation_guide.md`
- `docs/architecture_decisions.md`
- `docs/progress.md`
- `docs/setup.md`
- `docs/feature_specs/README.md`
- `session_summary.md`
