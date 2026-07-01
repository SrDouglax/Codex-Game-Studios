# Path-Scoped Instructions

Path-scoped instructions are enforced through nested `AGENTS.md` files in the
matching directories:

| AGENTS File | Path Pattern | Enforces |
| ---- | ---- | ---- |
| `src/gameplay/AGENTS.md` | `src/gameplay/**` | Data-driven values, delta time, no UI references |
| `src/core/AGENTS.md` | `src/core/**` | Zero allocs in hot paths, thread safety, API stability |
| `src/ai/AGENTS.md` | `src/ai/**` | Performance budgets, debuggability, data-driven params |
| `src/networking/AGENTS.md` | `src/networking/**` | Server-authoritative, versioned messages, security |
| `src/ui/AGENTS.md` | `src/ui/**` | No game state ownership, localization-ready, accessibility |
| `design/gdd/AGENTS.md` | `design/gdd/**` | Required 8 sections, formula format, edge cases |
| `design/narrative/AGENTS.md` | `design/narrative/**` | Lore consistency, character voice, canon levels |
| `assets/data/AGENTS.md` | `assets/data/**` | JSON validity, naming conventions, schema rules |
| `tests/AGENTS.md` | `tests/**` | Test naming, coverage requirements, fixture patterns |
| `prototypes/AGENTS.md` | `prototypes/**` | Relaxed standards, README required, hypothesis documented |
| `assets/shaders/AGENTS.md` | `assets/shaders/**` | Naming conventions, performance targets, cross-platform rules |
