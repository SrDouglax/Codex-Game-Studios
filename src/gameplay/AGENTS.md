# Gameplay Code Rules

- Gameplay values must come from config or data files, not hardcoded literals.
- Use delta time for time-dependent behavior.
- Keep gameplay independent from UI; communicate across systems with events or signals.
- State machines need explicit states and transitions.
- Add unit tests for gameplay logic and document which design doc each feature implements.
- Prefer dependency injection over singletons for game state.
