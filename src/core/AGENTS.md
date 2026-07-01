# Core Engine Rules

- Avoid allocations in hot paths; pool, reuse, and pre-allocate.
- Public engine APIs must be thread-safe or explicitly documented as single-threaded.
- Measure performance before and after every optimization.
- Engine code must not depend on gameplay code.
- Public interfaces need usage examples and migration guidance when they change.
- Check `docs/engine-reference/` before relying on engine APIs.
