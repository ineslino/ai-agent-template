# AI-Assisted Project Template

A documentation-first template for software projects developed with AI assistance. It provides a portable working method, explicit sources of truth and enough continuity for a project to be resumed after a long gap.

## Purpose

The template helps a project remain understandable to:

- different AI providers;
- new contributors;
- the same team after a long interruption.

The repository is the source of truth for the project. Conversation history may provide context, but it is not a substitute for the files in this repository.

## Quick start

### For an agent starting a session

1. Read `AGENTS.md`.
2. Read `AI_INSTRUCTIONS.md`.
3. Read `docs/project_context.md`, `docs/progress.md` and `session_summary.md`.
4. Read the relevant specifications, decisions, setup, contracts, examples, configuration and tests.
5. Read a provider-specific wrapper only when one is present and applicable.
6. Surface material gaps before changing code or configuration.

### For a project bootstrap

1. Copy this template.
2. Replace `docs/project_context.md` with the real project context.
3. Replace `docs/setup.md` with actual prerequisites and commands.
4. Initialise `docs/progress.md` and `session_summary.md` with the current state.
5. Create `docs/feature_specs/prd.md` or a dated feature specification only when the scope needs one.
6. Review the universal instructions and remove unused provider wrappers if they are not part of the project workflow.

## File structure

See [docs/documentation_structure.md](docs/documentation_structure.md) for the responsibilities of each file and [docs/file_creation_guide.md](docs/file_creation_guide.md) for creation rules.

```text
.
├── AGENTS.md                         # Agent behavior, reasoning and execution limits
├── AI_INSTRUCTIONS.md                # Session protocol and continuity
├── session_summary.md                 # Most recent session snapshot
├── CLAUDE.md                         # Optional Claude-specific wrapper
├── .cursorrules                      # Optional Cursor-specific wrapper
├── .github/
│   └── copilot-instructions.md       # Optional GitHub Copilot-specific wrapper
└── docs/
    ├── project_context.md            # Stable project scope and reality
    ├── progress.md                   # Current execution state
    ├── architecture_decisions.md    # Significant technical decisions
    ├── authority.md                  # Documentation precedence
    ├── documentation_structure.md   # Documentation map
    ├── file_creation_guide.md        # When and where to create files
    ├── future_notes.md               # Non-binding ideas
    ├── setup.md                      # Setup, execution and troubleshooting
    └── feature_specs/                 # Requirements and acceptance criteria
```

## Documentation precedence

Within the repository, use this order for interpretation. The complete rules are in [docs/authority.md](docs/authority.md):

1. `AGENTS.md` for agent behavior and execution limits.
2. `AI_INSTRUCTIONS.md` for session protocol.
3. Provider-specific wrappers for provider integration only.
4. Approved feature specifications for scope and acceptance criteria.
5. `docs/project_context.md` for stable project reality and scope.
6. `docs/architecture_decisions.md` for historical technical decisions.
7. `docs/progress.md` and `session_summary.md` for execution state.
8. Other documentation for supplementary information.

Executable code, configuration and tests are evidence of observed behavior. If they conflict with documentation, report the mismatch and update the document that owns the information before claiming completion.

## Core principles

- Read relevant documentation before acting.
- Make assumptions, risks, scope and rollback explicit.
- Prefer the smallest reversible change that satisfies the requirements.
- Keep universal instructions portable and provider-specific files narrow.
- Validate the real changed behavior, not only a build or a static check.
- Never expose credentials, tokens, personal data or machine-specific paths.

## Template boundaries

This repository intentionally contains no application source, dependency manifest, runtime or universal test command. Template validation is therefore structural and documentary; a derived project must replace placeholders and define its own runtime validation.

The template provides guardrails, not business requirements or a predefined architecture.
