# MILESTONES

[次の一手](GOAL.md) · 実行ループ: [LOOP.md](../LOOP.md) · 運用規約: [AGENTS.md](../AGENTS.md)

### Work READY-001-loop-baseline
Status: ready
Task: Run `make test` at the repository root to establish the verified test baseline; following the LOOP.md candidate order, fix the first failing test with a minimal change, or record the all-pass baseline if no test fails.
Acceptance: `make test` output at the work commit shows all tests passed with exit 0; if a fix was required, the fixing commit also passes `make lint` and is committed per the AGENTS.md commit rules.
