# Daily Manager Review

An agent skill that prepares a short daily review for a manager: what changed, what matters, and what needs a decision. It leaves out routine updates and gives a source for every finding.

The output is a Markdown note formatted for [Logseq](https://logseq.com).

## Example

From made-up data:

```markdown
# [[2026-12-25]]

## Important TODOs

- TODO [P0] Decide: revert or hold the one-page checkout rollout — [[Checkout Revamp]] — paused at 20% after a sample ratio mismatch alert; Ife asked for a decision on 12-24 — [Slack #checkout, 2026-12-24 10:02]
- TODO [P1] Approve or decline the contractor extension by 12-29 — [[Search Migration]] — the cutover slips two weeks without it — [Email from Tom, 2026-12-24 15:00]

## Sources not checked

- Google Drive — not connected
```

## Install

For Claude Code:

```bash
git clone <repo-url> ~/.claude/skills/daily-manager-review
cd ~/.claude/skills/daily-manager-review/references
cp direct-reports.example.md direct-reports.md
cp projects.example.md projects.md
```

Fill in both copies:

- `direct-reports.md`: your name, and the people who report to you
- `projects.md`: the projects you own or lead, with the aliases people use for them

The skill stops and asks if either file is missing or not filled in.

## Connect your sources

The skill reads whatever your agent can already access, such as Slack, email, Google Drive and experiment dashboards. It lists any source it couldn't check in the review.

## Use

Ask for "my daily review", or type `/daily-manager-review`.

## Privacy

Your filled-in registries contain names, email addresses and links to 1:1 notes. Git ignores them, so they stay out of commits. Only the blank `.example.md` templates are tracked. Reviews can also contain sensitive information, so take care where you save them.

## Licence

[MIT](LICENSE)
