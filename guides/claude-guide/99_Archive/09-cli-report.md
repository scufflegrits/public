# Fact-check report: 09-cli.md (re-review)

Checked 2026-11-01 against the raw markdown of https://code.claude.com/docs/en/workflows.md, headless.md, agent-teams.md, sub-agents.md, skills.md and env-vars.md, and the local `00-README.md`.

## Summary

- Total claims checked: 16
- CONFIRMED: 16
- INCORRECT: 0
- OUTDATED: 0
- UNVERIFIABLE: 0

The chapter is accurate. All previously flagged gaps are resolved, and the one previously unverifiable item (the README cross-reference) is now verified.

## Previously flagged items

| Item                                                                         | Status   | Notes                                   |
| ---------------------------------------------------------------------------- | -------- | --------------------------------------- |
| Agent teams are disabled until `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` is set | Resolved | §10.1 now says so.                      |
| On Pro, dynamic workflows must be turned on from `/config`                   | Resolved | §10.1 states this.                      |
| Launching a workflow in `claude -p` needs a rule, mode, or hook              | Resolved | §10.1 lists the options.                |
| Skill locations incomplete                                                   | Resolved | §10.3 lists all scopes.                 |
| Add `--agents` flag and plugin `agents/` directories                         | Resolved | §10.3 lists both.                       |
| README cross-reference unverifiable                                          | Resolved | `00-README.md` has a `## Status` table. |

## Claims

| #   | Claim (section)                                                                                           | Verdict   | Correction / Notes                                                                                                         | Source                                    |
| --- | --------------------------------------------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| 1   | §10.1: interactive sessions fully support subagents, skills, workflows, and teams                         | CONFIRMED | Chapter notes teams need the §10.2 variable.                                                                               | workflows.md; agent-teams.md              |
| 2   | §10.1: on Pro, turn on workflows from the Dynamic workflows row in `/config`                              | CONFIRMED |                                                                                                                            | workflows.md                              |
| 3   | §10.1: headless `claude -p` supports subagents                                                            | CONFIRMED |                                                                                                                            | headless.md                               |
| 4   | §10.1: headless `claude -p` supports dynamic workflows                                                    | CONFIRMED |                                                                                                                            | workflows.md                              |
| 5   | §10.1: launch needs a `Workflow`/`Workflow(name)` allow rule, auto or bypass mode, or a `PreToolUse` hook | CONFIRMED | Omits host approval via `--permission-prompt-tool` or a `canUseTool` callback. The hook option does not work in plan mode. | workflows.md                              |
| 6   | §10.1: otherwise the launch is denied                                                                     | CONFIRMED |                                                                                                                            | headless.md; workflows.md                 |
| 7   | §10.1: agent teams do not work in `claude -p`                                                             | CONFIRMED |                                                                                                                            | agent-teams.md                            |
| 8   | §10.2: `export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`                                                    | CONFIRMED |                                                                                                                            | agent-teams.md; env-vars.md               |
| 9   | §10.2: or set it in `settings.json` under `env`                                                           | CONFIRMED |                                                                                                                            | agent-teams.md                            |
| 10  | §10.2 Reference: agent-teams.md                                                                           | CONFIRMED | URL is real.                                                                                                               | agent-teams.md                            |
| 11  | §10.3: custom agents in `.claude/agents/` or `~/.claude/agents/`                                          | CONFIRMED |                                                                                                                            | sub-agents.md                             |
| 12  | §10.3: other sources are `--agents`, managed settings, plugin `agents/`                                   | CONFIRMED |                                                                                                                            | sub-agents.md                             |
| 13  | §10.3: skill locations (project, personal, nested, `--add-dir`, plugins, managed)                         | CONFIRMED |                                                                                                                            | skills.md                                 |
| 14  | §10.3: you mainly work in one terminal session while background agents or workflows run                   | CONFIRMED |                                                                                                                            | workflows.md                              |
| 15  | §10.3: check the README status table                                                                      | CONFIRMED | Internal check.                                                                                                            | 00-README.md                              |
| 16  | §10.1 and §10.2 Reference lines                                                                           | CONFIRMED | All URLs return HTTP 200.                                                                                                  | workflows.md; headless.md; agent-teams.md |

## Recommended edits

No required edits. Optional: in §10.1, mention `--permission-prompt-tool` and a host `canUseTool` callback as other ways to approve a `-p` workflow launch.
