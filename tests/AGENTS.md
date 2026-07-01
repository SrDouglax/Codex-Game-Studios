# Test Rules

- Name tests with a clear `test_[system]_[scenario]_[expected_result]` pattern when the framework allows it.
- Keep arrange, act, and assert stages obvious.
- Unit tests must stay deterministic and isolated from external state.
- Integration tests must clean up after themselves.
- Every bug fix needs a regression test when the environment supports it.
