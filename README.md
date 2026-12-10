# Semantic Layer Generator

Semantic Layer Generator builds a project's semantic layer from available materials and updates it from new evidence, run traces, expected outputs, and user feedback. It works with the project's existing formats, including code that defines semantic rules. The skill runs technical checks on the artifact. The user assesses its meaning and usefulness on real tasks.

## Install

Clone this repository with `gh repo clone ruslanovich/semantic-layer-generator` and copy the whole [`skills/semantic-layer-generator`](skills/semantic-layer-generator) directory into the chosen skills directory. Start a new session in the target project.

| Agent | One project | All local projects | Invoke |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | `$semantic-layer-generator` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/semantic-layer-generator` |

Both agents use the same package. Paths in the project column are relative to the target project's root.

## Use

- **Build** — “Build a semantic layer from the attached handbook and catalog. Use our existing format if the project defines one.” A worked example is useful when available. Source materials alone are enough to start.
- **Revise** — “Review the current layer against this input, output, and trace. I expected it to keep the catalog identifier. Update the layer if the evidence supports a change.” Share whichever parts of the run you have.

The handoff identifies the artifact and its entry point, the scope of the changes, technical check results, and a suggested real task for the user to verify.
