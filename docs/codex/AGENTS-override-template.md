# AGENTS.override.md Template

Copy this file to the project root as `AGENTS.override.md` for personal overrides that should not be committed. Codex merges `AGENTS.override.md` alongside `AGENTS.md` when present.

```markdown
# Personal Preferences

## Model Preferences
- Prefer gpt-5.5 for multi-document design and architecture decisions
- Use gpt-5.4-mini for quick lookups and low-risk formatting

## Workflow Preferences
- Always run tests after code changes
- Compact context proactively around 60% usage
- Use separate sessions for unrelated workstreams

## Local Environment
- Python command: python (or python3 / py)
- Shell: zsh, bash, or Git Bash
- IDE: VS Code, Cursor, Windsurf, or another editor with Codex access

## Communication Style
- Keep responses concise
- Show file paths in code references
- Explain architectural decisions briefly

## Personal Shortcuts
- When I say "review", focus on correctness, security, regressions, and missing tests
- When I say "status", summarize git status + active sprint progress
```

## Setup

1. Copy this template to the project root as `AGENTS.override.md`.
2. Edit it to match your preferences.
3. Verify `AGENTS.override.md` is ignored by git.
