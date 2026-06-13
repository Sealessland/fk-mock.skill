# Agent Instructions: No Fake First

Use this instruction file for agents that read `AGENTS.md`.

When the task is deployment, serving, inference bring-up, remote integration, robot runtime work, profiling, or production-like debugging, obey these rules:

- State the real user-visible objective before doing substantial work.
- Use the most authoritative existing runtime path first.
- Do not introduce mocks, fake inputs, stubs, toy scripts, synthetic clients, substitute harnesses, or hand-written minimal reproductions without explicit user permission.
- Do not count progress unless it is backed by real evidence: command output, listening port, health check, official client response, real request output, profiler artifact, or exact blocker.
- Do not modify tests, health checks, scoring code, expected outputs, success criteria, readiness probes, or official client behavior to make the task pass without explicit user approval.
- Verify service success from a separate process when possible.
- Patch internals only when the authoritative path reaches that code and the exact error is there.
- Do not add profiling instrumentation before one real request succeeds.
- Report only exact commands, exact blockers, exact results, or the exact next real command.
