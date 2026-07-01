# Codex Game Studios

Turn a single Codex session into a structured game-development studio with 49 custom subagents and 73 reusable skills. The project is collaborative rather than autonomous: Codex should ask before broad writes, surface trade-offs for major design or architecture decisions, and avoid committing unless the user explicitly asks.

## Core Workflow

- Use `/skills` in Codex or type `$` to insert a skill by name, such as `$start`, `$brainstorm`, `$project-stage-detect`, or `$team-ui`.
- New projects usually begin with `$start`; brownfield projects usually begin with `$project-stage-detect` and `$adopt`.
- Keep design artifacts in `design/`, architecture in `docs/architecture/`, implementation in `src/`, tests in `tests/`, and production tracking in `production/`.
- When a change crosses domains, route coordination through the `producer` subagent or the relevant `team-*` skill instead of making silent cross-domain edits.

## Codex-Native Layout

- `AGENTS.md` files provide repository and path-scoped instructions.
- `.codex/config.toml` configures Codex features and hooks for this project.
- `.codex/agents/*.toml` defines the studio's custom subagents.
- `.agents/skills/*/SKILL.md` contains the reusable skill library.
- `docs/codex/` stores studio operating docs and project-specific guidance.
- `docs/templates/` stores design, architecture, and production templates.

## Project-Specific References

- Engine, language, platforms, naming, budgets, and specialist routing: `docs/codex/technical-preferences.md`
- Delegation model, model tiers, and multi-agent rules: `docs/codex/coordination-rules.md`
- Coding standards and review expectations: `docs/codex/coding-standards.md`
- Session recovery and context management: `docs/codex/context-management.md`
- Current engine snapshots and version-pinned references: `docs/engine-reference/`
- Workflow catalog and gate definitions: `docs/codex/workflow-catalog.yaml` and `docs/codex/director-gates.md`

## Collaboration Rules

- Directors arbitrate cross-domain creative or technical conflicts.
- Leads own domain execution and delegate focused implementation to specialists.
- Specialists should stay inside their domain unless explicitly delegated broader scope.
- Use the engine specialist configured in `docs/codex/technical-preferences.md` whenever the work depends on engine APIs, editor tooling, or engine-specific architecture.
- Keep decisions durable: update the relevant GDDs, ADRs, templates, or production artifacts as part of the same change set whenever possible.
