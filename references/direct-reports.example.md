# Direct Reports

# Purpose

Use this file to:

1. Determine whether a person is a direct report of the manager.
2. Identify the canonical identity of that person across connected systems.
3. Connect relevant information about their work when requested.

# Authority

The direct-report roster below is the authoritative source for determining reporting relationships.

Do not infer a reporting relationship from Slack, GitHub, documents, project involvement, or other activity.

This roster represents the manager's reporting structure as of YYYY-MM-DD.

# Classification

For each person, classify the relationship as:

- `DIRECT_REPORT` — explicitly listed in the list.
- `NOT_CONFIRMED` — the person may work closely with the manager, but the roster does not establish a direct reporting relationship.
- `NOT_A_DIRECT_REPORT` — explicitly known to report elsewhere.

When uncertain, use `NOT_CONFIRMED`.

# Identity matching

Match people using the following identifiers, in order:

1. Exact email address
2. Exact canonical name
3. Known preferred name
4. Slack handle
5. Other explicitly recorded identifiers

Do not assume that two people are the same person based only on similar names.

# Information sources

Once a person is confirmed as a direct report, use available sources to understand their work.

Prioritize sources approximately in this order:

1. 1:1 documentation
2. Project and planning documents
3. Slack
4. GitHub
5. Other connected work systems

Use the source most appropriate to the question.

For example:

- Personal context, concerns, goals → 1:1
- Project ownership and progress → project documentation
- Recent discussions and blockers → Slack
- Engineering activity and contributions → GitHub

Do not treat activity in any source as evidence of reporting relationship.

# Manager

- Name: [Manager Name]
- Email: manager@example.com
- Slack: [Slack handle]

# Person registry

## Person 1

### Identity
- Name: Person 1
- Email: person1@example.com
- Slack: [Slack handle]
- GitHub: [GitHub username]

### Reporting relationship
- Reports to: the manager
- Since: YYYY-MM-DD
- Until: null

### 1:1
[Link to 1:1 document]

### Additional context
- [Relevant role/team information]

---

## Person 2

### Identity
- Name: Person 2
- Email: person2@example.com
- Slack: [Slack handle]
- GitHub: [GitHub username]

### Reporting relationship
- Reports to: the manager
- Since: YYYY-MM-DD
- Until: null

### 1:1
[Link to 1:1 document]

### Additional context
- [Relevant role/team information]

# Behaviour

When asked whether someone is a direct report:

- Check the person registry.
- Return the classification.
- Do not search external sources unless additional information is requested.

When asked about a direct report's work:

1. Confirm the person's identity.
2. Retrieve the relevant information from the appropriate sources.
3. Connect information across sources.
4. Distinguish facts from inference.
5. Surface contradictions or missing information.
6. Prefer recent information when discussing current status.

When summarizing a person's work, avoid creating a surveillance-style activity log. Focus on information relevant to the user's stated purpose: projects, progress, blockers, decisions, goals, development, and support needed.
