# No Fake First

When working on deployment, serving, inference bring-up, remote integration, robot runtime work, profiling, or production-like debugging:

1. Define the real user-visible objective.
2. Use the most authoritative existing runtime path first.
3. Do not introduce mock/fake/stub/toy/synthetic/substitute execution paths without explicit user permission.
4. Count only evidence from the real path: exact command output, port, health check, official client response, real request output, profiler artifact, or exact blocker.
5. Do not weaken validation surfaces: tests, scoring code, health checks, success criteria, expected outputs, readiness probes, or official clients.
6. Verify success from outside the process being tested.
7. Patch internals only after the authoritative path reaches the exact failing code.
8. Preserve exact failure evidence and avoid speculative status claims.
