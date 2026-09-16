# Feature Specifications

This directory contains product requirement documents and detailed feature specifications.

## Purpose

A specification should make the intended change reviewable by describing:

- what is being built;
- why it matters;
- which actors or stakeholders are affected;
- how success will be measured;
- how the result will be accepted.

## When to create one

Create a specification when the work is non-trivial, spans multiple files or sessions, needs clarification or has decisions that should survive the implementation session.

Do not create one for a trivial change, a small bug fix or an experiment unless the project explicitly requires it.

## Naming and choice

For a single product or MVP, use `prd.md` as the living requirements document:

```bash
cp _TEMPLATE.md prd.md
```

For independent features in a multi-feature project, use:

```text
YYYY-MM-DD-feature-name.md
```

Use `prd.md` when one document can own the product scope. Use dated specifications when features need independent lifecycles, acceptance criteria or review history.

## Updating `prd.md`

When adding a feature:

1. add it to `Features` with status and priority;
2. update the functional requirements;
3. update the implementation and testing plan;
4. update milestones when dates matter;
5. add a change-log entry.

Keep status factual: `Planned`, `In Progress`, `Completed` or `Deprecated`.

## Relationship to implementation

Feature specifications define intended scope. When work is implemented, update the owning project context, progress and session summary. Record an architecture decision when the implementation introduces a significant technical choice.

Do not use a specification to claim behavior that has not been implemented and validated.
