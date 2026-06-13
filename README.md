# Real Results First Agent Skills

Anti-fault instructions for coding agents that drift toward proxy rewards: mocks, fake inputs, toy harnesses, weakened tests, self-reported status, or convenient local validation instead of real system evidence.

This repository is for agents working on real systems:

- deployment
- serving
- inference bring-up
- remote integration
- robot/runtime work
- profiling
- production-like debugging

The core rule is simple:

> Do not introduce mocks, fake inputs, stubs, toy scripts, synthetic clients, or substitute harnesses without explicit user permission.

Silence is not permission.

## Name

`fuck-mock` is emotionally accurate, but it is a bad public package name. It will reduce adoption in companies, model marketplaces, and agent registries.

Recommended public names:

- `real-results-first-agent-skills`
- `no-fake-first`
- `anti-mock-agent-guardrails`
- `evidence-first-agent`

This repository uses `real-results-first-agent-skills` as the public repo name and `no-fake-first` as the skill name.

## What It Prevents

- Treating process activity as progress
- Treating imports, memory growth, or empty logs as success
- Building substitute harnesses before the official runtime path
- Editing tests, health checks, scoring code, or success criteria to pass
- Reporting speculative status as if it were evidence
- Adding profiling before one real request succeeds
- Mutating remote systems without a clear target and rollback path

## Canonical Skill

The canonical skill lives at:

[skills/no-fake-first/SKILL.md](skills/no-fake-first/SKILL.md)

Use this as the source of truth. The files under `adapters/` are copies or prompt adapters for specific agent tools.

## Install

### Codex

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -a skills/no-fake-first ~/.codex/skills/
```

### Claude Code

Append or reference:

```text
adapters/claude/CLAUDE.md
```

from your project-level `CLAUDE.md`.

### Cursor

Copy:

```text
adapters/cursor/no-fake-first.mdc
```

into your project `.cursor/rules/` directory.

### Gemini CLI

Append or reference:

```text
adapters/gemini/GEMINI.md
```

from your project-level `GEMINI.md`.

### GitHub Copilot

Copy or merge:

```text
adapters/copilot/copilot-instructions.md
```

into `.github/copilot-instructions.md`.

### Windsurf

Copy:

```text
adapters/windsurf/.windsurfrules
```

into the repository root.

### Cline / Roo-style Agents

Copy or merge:

```text
adapters/cline/.clinerules
```

into the repository root.

### Aider

Copy or merge:

```text
adapters/aider/CONVENTIONS.md
```

into the repository root or reference it from your project conventions.

### AGENTS.md Compatible Tools

Copy or include:

```text
adapters/agents/AGENTS.md
```

from the root `AGENTS.md` in repositories that support agent instruction files.

### OpenCode / Other AGENTS.md Readers

Use:

```text
adapters/opencode/AGENTS.md
```

or the generic `adapters/agents/AGENTS.md`.

## Usage

Use this skill whenever the task requires a real system result:

- "deploy this"
- "run inference"
- "start the server"
- "profile the real request"
- "connect the robot client"
- "verify the service is healthy"

Do not use this as a unit-testing style guide. Unit tests can use mocks when the user asked for tests or the codebase pattern requires it. This skill targets real-system bring-up and integration work.

## Repository Layout

```text
skills/no-fake-first/SKILL.md          # Canonical Codex skill
adapters/agents/AGENTS.md             # Generic AGENTS.md instruction
adapters/claude/CLAUDE.md             # Claude Code instruction
adapters/cursor/no-fake-first.mdc      # Cursor rule
adapters/gemini/GEMINI.md             # Gemini CLI instruction
adapters/copilot/copilot-instructions.md
adapters/windsurf/.windsurfrules
adapters/cline/.clinerules
adapters/aider/CONVENTIONS.md
adapters/opencode/AGENTS.md
```

## Maintainer Rule

Keep `skills/no-fake-first/SKILL.md` as the canonical source. When changing the guardrail, update adapters to preserve the same behavioral contract:

- explicit user permission is required for mocks or synthetic paths
- authoritative runtime path comes first
- validation surfaces must not be weakened
- success requires external evidence
- claims must match observed evidence

## License

MIT. See [LICENSE](LICENSE).
