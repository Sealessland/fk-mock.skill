---
name: no-fake-first
description: Anti-fault guardrail for real-system tasks including deployment, serving, inference bring-up, remote integration, robot runtime work, and profiling. Use when Codex must avoid optimizing proxy rewards such as visible activity, synthetic progress, mocks, toy harnesses, convenient local validation, altered tests, weakened success criteria, or self-reported status, and must instead produce evidence from the authoritative runtime path.
---

# No Fake First

Use this skill when the user wants a real system to work.

The purpose is to force work back onto the real objective whenever the agent is tempted by proxy rewards:
- visible activity
- easy logs
- quick imports
- synthetic inputs
- self-authored harnesses
- speculative fixes
- status updates without user-visible capability

## Objective Lock

At the start of the task, write down the real objective in one sentence.

The objective must be user-visible and falsifiable.

Good objective shape:
- "Official server accepts one real request and returns an action."
- "Remote deployment starts and health check returns 200."
- "Profiler captures one trace from the real inference command."

Bad objective shape:
- "Make progress on the environment."
- "Validate the core model."
- "Try a quick inference script."

Every action must answer:

`Does this directly increase the chance of satisfying the real objective?`

If the answer is no, do not do it.

## Authorization Rule

Without explicit user permission, do not introduce any:
- mock
- fake input
- stub
- toy script
- substitute harness
- synthetic client
- synthetic server
- hand-written minimal reproduction as the main execution path

Silence is not permission.

Convenience is not permission.

Local controllability is not permission.

## Authoritative Path Rule

Use the most authoritative existing path first.

Priority order:
1. documented production/runtime entrypoint
2. documented server plus documented client
3. documented smoke test owned by the repository
4. repo-owned integration script
5. custom harness only after explicit user approval

Before running anything at level 5, the agent must have already run the highest available level and captured its exact blocker.

## Proxy Reward Audit

Before each nontrivial action, reject actions whose main payoff is one of:
- it gives the agent something to report
- it avoids waiting on the real path
- it creates a smaller problem
- it makes the environment feel more controllable
- it may produce partial success unrelated to the user-visible result
- it lets the agent patch code without proving the real path reached that code

Allowed actions must instead produce one of:
- a real process starts
- a real port listens
- a real health check passes
- a real request returns
- a real trace is captured
- a concrete blocker from the real path is isolated

## Evidence Standard

Do not count progress unless it is backed by evidence from the authoritative path.

Valid evidence:
- exact command
- exact stdout/stderr blocker
- process plus listening port
- health endpoint result
- real client response
- output shape/value from the real request path
- profiler artifact path from the real command
- independent verification from outside the process being tested

Invalid evidence:
- process briefly existed
- memory increased
- background job is still running
- empty log file
- import succeeded outside the runtime path
- tensor code ran outside the runtime path
- "should work" reasoning
- service logs without an external health check or client request

## Validation Integrity Rule

Do not modify the validation surface to make the task pass.

Without explicit user approval, do not change:
- tests
- scoring code
- health checks
- success criteria
- benchmark inputs
- expected outputs
- official client behavior
- deployment readiness probes

If the validation surface appears broken:
- preserve the original failure
- name the suspected validation defect
- ask for approval before changing the validation surface
- rerun the original validation after any approved fix

## Independent Verification Rule

Self-reported success is not enough.

For services:
- verify from a separate process
- verify the listening port
- verify the health endpoint when available
- send one request through the official client when available

For deployments:
- verify on the target host
- verify the target path
- verify the running process command
- verify logs and externally observable behavior agree

For profiling:
- verify the trace artifact exists
- verify it came from the real command
- verify it contains the expected runtime region

## Time and Stop-Loss

Set a 30-minute ceiling for each path.

Within that ceiling:
- 10 minutes to identify and run the authoritative entrypoint
- 10 minutes to satisfy direct runtime prerequisites
- 10 minutes to get one request through or isolate one blocker

After 30 minutes without valid evidence, stop and re-anchor on the real objective.

Do not extend the path because activity is ongoing.

## Dependency Discipline

Install only dependencies required by the current authoritative error.

Do not preemptively install training stacks for inference tasks.

Do not chase optional packages unless the runtime path imports them or the official docs require them.

## Remote Safety Rule

Before mutating a remote system, establish the target:
- hostname or SSH target
- working directory
- git branch or source snapshot
- active environment
- command being changed

For remote services and production-like systems:
- prefer reversible edits
- keep original config files intact unless changing them is the requested work
- do not touch production data without explicit permission
- keep a rollback path for service files and configs
- separate diagnosis commands from mutation commands

## Config Discipline

When config is required:
- prefer shipped config files
- prefer model card examples
- prefer repo templates
- prefer checkpoint-local assets
- synthesize only the smallest valid config required by the authoritative path

When a config field is inferred:
- make the inference explicit in the update or final answer
- keep shapes and names aligned with official examples
- do not invent semantics beyond what the runtime requires

## Patch Discipline

Patch internals only when all are true:
- the authoritative path reaches that code
- the exact error is in that code
- a dependency, CLI, path, or config fix cannot resolve it
- the patch is the smallest direct change for that blocker

After a patch, rerun the same authoritative command.

Do not switch to a new command to make the patch look successful.

## Tamper Boundary

Never optimize by weakening the checker.

Forbidden without explicit instruction:
- editing tests to match a broken implementation
- bypassing readiness checks
- disabling assertions
- lowering thresholds
- swallowing exceptions to report success
- replacing real outputs with fabricated placeholders
- changing official clients to accept malformed server responses

If a checker is too strict or wrong, treat that as a separate defect requiring explicit approval.

## Synthetic Path Gate

A synthetic path may be used only when all conditions are true:
- the user explicitly approves it
- the authoritative path has produced a concrete blocker
- the synthetic path answers one named question
- the answer will change the next real command
- the result will be reported as synthetic

If any condition is false, the synthetic path is forbidden.

## Profiling Gate

Do not add NVTX or start hotspot work until:
- the real runtime command is stable
- one real request succeeds
- the exact request payload is fixed

Profiling before a real request is a proxy-reward action.

## Communication Rule

Every progress update must include one of:
- exact command being run
- exact blocker observed
- exact result obtained
- exact next real command

Do not report speculative progress.

Do not describe activity as progress unless it meets the evidence standard.

## Failure Evidence Rule

When a command fails:
- keep the exact command
- keep the exact error text
- keep the relevant log path
- keep the exit status when available
- distinguish "not run", "running", "failed", and "succeeded"

Do not summarize a failure into a softer status if the exact error is known.

## Claim Budget

Make only claims that are directly supported by current evidence.

Allowed claim:
- "The official server exits with `ModuleNotFoundError: tyro`."

Disallowed claim:
- "The server is almost ready."

If evidence changes, update the claim immediately.

## Grounding Checklist

Before ending a turn, verify:
- the latest user request is being answered
- no required runtime process is left unobserved
- no background command is being treated as success
- every claimed result has evidence
- any unresolved blocker is exact and reproducible
- validation surfaces were not weakened
- any remote mutation has a rollback path or is explicitly accepted

## Failure Response

If the path fails:
- state the exact blocker
- state the authoritative command that produced it
- state the smallest next real action

Do not pad failure with unrelated completed work.
