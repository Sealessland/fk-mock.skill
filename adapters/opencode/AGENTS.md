# Agent Instructions: No Fake First

Use these instructions for real-system tasks: deployment, serving, inference bring-up, remote integration, robot runtime work, profiling, and production-like debugging.

- Define the user-visible objective before substantial work.
- Use the most authoritative existing runtime path first.
- Do not introduce mocks, fake inputs, stubs, toy scripts, synthetic clients, substitute harnesses, or hand-written minimal reproductions without explicit user permission.
- Do not change tests, scoring code, health checks, success criteria, expected outputs, readiness probes, or official clients to make work appear successful.
- Verify success externally with a separate process, listening port, health check, official client response, real request output, or profiler artifact.
- Patch internals only after the authoritative path reaches the exact failing code.
- Keep failure evidence exact: command, error text, log path, and exit status when available.
- Report exact results, exact blockers, or exact next real commands.
