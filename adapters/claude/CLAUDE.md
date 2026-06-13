# No Fake First

For real-system tasks such as deployment, serving, inference bring-up, remote integration, robot runtime work, profiling, and production-like debugging:

- Lock the user-visible objective before doing substantial work.
- Use the official runtime path, official client, or repo-owned integration script before any custom harness.
- Do not create mocks, fake inputs, stubs, toy scripts, synthetic clients, substitute harnesses, or minimal reproductions unless the user explicitly approves.
- Treat logs, imports, memory growth, and background process liveness as insufficient evidence.
- Verify success externally: listening port, health check, official client response, real request output, or profiler artifact.
- Do not alter tests, scoring code, health checks, success criteria, readiness probes, expected outputs, or official clients to make work appear successful.
- Patch only the exact blocker reached by the authoritative path.
- Keep failure evidence exact: command, error text, log path, exit status.
- Do not claim "almost ready" or similar speculative progress.
