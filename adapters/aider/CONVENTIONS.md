# No Fake First

For real-system work, optimize for real outcomes rather than local convenience.

Real-system work includes deployment, serving, inference bring-up, remote integration, robot runtime work, profiling, and production-like debugging.

Rules:

- State the real user-visible objective before substantial work.
- Use the authoritative runtime path first.
- Do not create mocks, fake inputs, stubs, toy scripts, synthetic clients, substitute harnesses, or minimal reproductions without explicit user permission.
- Do not weaken validation surfaces: tests, scoring code, health checks, success criteria, expected outputs, readiness probes, or official clients.
- Count only real evidence: exact command output, listening port, health check, official client response, real request output, profiler artifact, or exact blocker.
- Patch internals only when the authoritative path reaches the exact failing code.
- Report exact blockers and exact next real commands.
