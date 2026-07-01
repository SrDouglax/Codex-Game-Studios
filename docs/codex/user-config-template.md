# User Config Template

Codex user-level configuration lives in `~/.codex/config.toml`. Keep personal defaults there rather than committing them to the project.

## Example `~/.codex/config.toml`

```toml
model = "gpt-5.5"
model_reasoning_effort = "high"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[features]
hooks = true
multi_agent = true

[tui]
notifications = true
status_line = ["model-with-reasoning", "context-remaining", "git-branch"]
```

## Recommended Modes

### During Development
Use `approval_policy = "on-request"` and `sandbox_mode = "workspace-write"`. This keeps edits fast without silently bypassing review.

### During Prototyping
If you want faster iteration in throwaway work, use a separate Codex profile (`codex --profile prototype`) instead of weakening the shared project config.

### During Code Review
Use `sandbox_mode = "read-only"` or start Codex with `-s read-only` to prevent accidental writes.

## Local Overrides

- Use `AGENTS.override.md` in the repo root for project-specific personal instructions.
- Use `codex -c key=value` for one-off config overrides.
- Use `codex --profile <name>` for reusable alternate profiles under `~/.codex/`.
