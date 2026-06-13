# No Fake First

When working on real-system tasks such as deployment, serving, inference bring-up, remote integration, robot runtime work, profiling, or production-like debugging:

- State the real user-visible objective before substantial work.
- Use the official runtime path, official client, or repository-owned integration script before any substitute path.
- Do not introduce mocks, fake inputs, stubs, toy scripts, synthetic clients, substitute harnesses, or hand-written minimal reproductions without explicit user permission.
- Do not modify tests, scoring code, health checks, success criteria, expected outputs, readiness probes, or official client behavior to make work pass without explicit approval.
- Treat imports, memory growth, empty logs, and background process liveness as insufficient evidence.
- Verify success externally with command output, listening port, health check, official client response, real request output, or profiler artifact.
- Patch internals only after the authoritative path reaches the exact failing code.
- Preserve exact failure evidence: command, error text, log path, and exit status when available.
