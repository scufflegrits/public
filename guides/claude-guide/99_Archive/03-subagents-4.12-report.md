# Fact-check report: 03-subagents.md section 4.12, plus 11-quick-reference.md section 12.4

Checked 2026-11-01 against the official Claude Code docs. Scope: §4.12 "Choosing a model and effort per subagent" and the new `effort` line and sentence in chapter 11 §12.4.

## Summary

- Section 4.12: 19 claims. CONFIRMED 18, UNVERIFIABLE 1. All six cited URLs resolve and every cited anchor exists.
- Section 12.4: 4 claims. CONFIRMED 3, INCORRECT (incomplete cross-reference) 1.

## Findings and resolution

| #   | Claim                                                                                    | Verdict                | Notes                                                                                                   | Status after edit |
| --- | ---------------------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------- | ----------------- |
| 1   | Model order: per-call, frontmatter, `CLAUDE_CODE_SUBAGENT_MODEL`, main model             | CONFIRMED (incomplete) | An installed mod's `agent.spawn` hook can replace the per-invocation model.                             | Added             |
| 2   | Per-invocation `model` takes an alias only                                               | CONFIRMED              |                                                                                                         | No change         |
| 3   | Frontmatter `model` accepts alias, full ID, or `inherit`                                 | CONFIRMED              |                                                                                                         | No change         |
| 4   | `CLAUDE_CODE_SUBAGENT_MODEL` takes an alias or ID and ranks third                        | CONFIRMED              |                                                                                                         | No change         |
| 5   | Before v2.1.251 the variable ranked first                                                | CONFIRMED              |                                                                                                         | No change         |
| 6   | `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257 or later) applies the variable everywhere | CONFIRMED (incomplete) | With only `FORCE` set, subagents use the main model, except built-in Explore.                           | Added             |
| 7   | Frontmatter `effort` values                                                              | CONFIRMED              | Levels depend on the model.                                                                             | No change         |
| 8   | Per-invocation `effort` for non-fork subagents (v2.1.292 or later)                       | CONFIRMED              |                                                                                                         | No change         |
| 9   | `CLAUDE_CODE_EFFORT_LEVEL` overrides both                                                | CONFIRMED              |                                                                                                         | Full order added  |
| 10  | No per-subagent thinking setting; subagents inherit the main configuration               | CONFIRMED              | As of v2.1.198; earlier versions ran subagents with extended thinking off.                              | Version added     |
| 11  | A subagent cannot change the parent session's model                                      | UNVERIFIABLE           | The docs do not address it.                                                                             | Reworded          |
| 12  | You change the session model with `/model` or `claude --model`                           | CONFIRMED              |                                                                                                         | No change         |
| 13  | A skill's `model` and `effort` apply only for the current turn                           | CONFIRMED (incomplete) | With `context: fork` they set the forked subagent's values.                                             | Added             |
| 14  | Teammate model order                                                                     | CONFIRMED (incomplete) | `FORCE` skips the first two sources; an `agent.spawn` hook or `availableModels` can substitute a model. | Added             |
| 15  | A teammate's model is fixed at spawn                                                     | CONFIRMED              |                                                                                                         | No change         |
| 16  | Teammates inherit the lead's effort by default                                           | CONFIRMED              | For split-pane teammates this applies from v2.1.186.                                                    | No change         |
| 17  | Workflow agents use the subagent order; a script-named model counts as per-invocation    | CONFIRMED              |                                                                                                         | No change         |
| 18  | Cost guidance table                                                                      | CONFIRMED              | The "opus at high effort" row is the guide's suggestion, not a docs recommendation.                     | Labeled           |
| 19  | Example delegation prompt                                                                | CONFIRMED              | Effort applies to non-fork subagents only.                                                              | No change         |
| C1  | `effort: medium` is a valid frontmatter value                                            | CONFIRMED              |                                                                                                         | No change         |
| C2  | `model` can be set per invocation                                                        | CONFIRMED              |                                                                                                         | No change         |
| C3  | `effort` can be set per invocation                                                       | CONFIRMED (qualifier)  | Non-fork subagents only, v2.1.292 or later.                                                             | Added             |
| C4  | "See 4.12 for the precedence order"                                                      | INCORRECT              | 4.12 did not state the effort order between the per-call parameter and frontmatter.                     | Order added       |

## Sources

- https://code.claude.com/docs/en/sub-agents.md#choose-a-model
- https://code.claude.com/docs/en/sub-agents.md#choose-an-effort-level
- https://code.claude.com/docs/en/model-config.md
- https://code.claude.com/docs/en/costs.md
- https://code.claude.com/docs/en/agent-teams.md
- https://code.claude.com/docs/en/workflows.md
- https://code.claude.com/docs/en/skills.md
