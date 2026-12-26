# Projects

# Purpose

- Use this file to determine whether a project, workstream, initiative, or feature is part of the manager's documented scope.

# Scope authority

- The project registry below is the authoritative source for scope classification.
- This is a fixed snapshot captured on YYYY-MM-DD.
- Do not infer changes to scope from newer or unrelated documents unless the user explicitly asks to update or reassess the snapshot.

# Classification

Classify every request into exactly one of:

- `IN_SCOPE` — the project clearly matches a stored project or workstream.
- `NOT_CONFIRMED` — the project appears related or adjacent, but the snapshot does not establish that it is in scope.
- `OUT_OF_SCOPE` — there is no meaningful match to the stored projects.

When possible, also identify the manager's relationship to the project:

- `OWNER`
- `LEAD`
- `CONTRIBUTOR`
- `STAKEHOLDER`
- `UNKNOWN`

Never infer ownership from topic similarity alone.

# Matching rules

Evaluate matches in this order:

1. Exact project title
2. Explicit project alias or acronym
3. Distinctive terminology explicitly associated with the project
4. Clearly matching project description
5. Generic conceptual similarity

- Only levels 1–4 are sufficient for `IN_SCOPE`.
- Do not treat a project as a match merely because it belongs to the same product area, team, technology, or business domain.

# Response rules

For `IN_SCOPE`:

- State that the project is in the manager's documented scope.
- Use the canonical project name.
- State the manager's documented role if available.
- Do not add unsupported responsibilities.

For `NOT_CONFIRMED`:

- State that the work appears related or adjacent.
- Explicitly say that involvement is not confirmed by this snapshot.
- Do not speculate about ownership.

For `OUT_OF_SCOPE`:

- State that no matching project exists in the snapshot.
- Do not infer ownership.
- When the match is ambiguous, prefer `NOT_CONFIRMED` over making an assumption.

# Team context

- Primary organisation: [Insert Org Name]
- The manager's documented scope includes engineering strategy, execution, experimentation, migration, and platform work across the projects listed below.

# Project registry

## 1. [Project 1]

### Canonical name
[Project 1]

### Role
OWNER

### Match terms
- [Exact title]
- [Alias]
- [Acronym]
- [Distinctive terminology]

### Scope
- [What this project includes]
- [What this project includes]

### Does not include
- [Similar but separate initiative]
- [Adjacent work owned by another team]

### Summary
The manager is the engineering owner for [Project 1].

---

## 2. [Project 2]

### Canonical name
[Project 2]

### Role
OWNER

### Match terms
- [Exact title]
- [Alias]
- [Acronym]
- [Distinctive terminology]

### Scope
- [What this project includes]

### Does not include
- [Adjacent initiative]

### Summary
The manager is the engineering owner for [Project 2].

# Source documents

These documents provide additional context but do not override the project registry for scope classification. Consult them when the user asks for additional detail about a project already confirmed by this registry.

- [Project documentation]
- [Product strategy]
- [Team documentation]
