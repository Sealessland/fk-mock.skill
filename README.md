# real-results-first-agent-skills

Guardrails for agent work on real systems: deployment, serving, inference bring-up, remote integration, robot/runtime work, profiling, and production-like debugging.

The only rule that matters:

> Do not use mocks, fake inputs, stubs, toy scripts, synthetic clients, or substitute harnesses without explicit user permission. Silence is not permission.

Use this skill when the task must produce a real, observable result—not activity, not imports, not logs, not "almost ready."

## What it prevents

- Treating process activity as progress
- Treating imports, memory growth, or empty logs as success
- Building substitute harnesses before the official runtime path
- Editing tests, health checks, scoring code, or success criteria to pass
- Reporting speculative status as if it were evidence
- Adding profiling before one real request succeeds
- Mutating remote systems without a clear target and rollback path

## Install

### Codex

```bash
mkdir -p ~/.codex/skills
cp -a skills/no-fake-first ~/.codex/skills/
```

### Claude Code

Reference or append `adapters/claude/CLAUDE.md` to your project-level `CLAUDE.md`.

### Cursor

Copy `adapters/cursor/no-fake-first.mdc` into `.cursor/rules/`.

### Gemini CLI

Reference or append `adapters/gemini/GEMINI.md` to your project-level `GEMINI.md`.

### GitHub Copilot

Copy or merge `adapters/copilot/copilot-instructions.md` into `.github/copilot-instructions.md`.

### Windsurf

Copy `adapters/windsurf/.windsurfrules` into the repository root.

### Cline / Roo-style agents

Copy or merge `adapters/cline/.clinerules` into the repository root.

### Aider

Copy or merge `adapters/aider/CONVENTIONS.md` into the repository root or your project conventions.

### AGENTS.md-compatible tools

Copy or include `adapters/agents/AGENTS.md` in the root `AGENTS.md` of repositories that support agent instruction files.

### OpenCode / other AGENTS.md readers

Use `adapters/opencode/AGENTS.md` or the generic `adapters/agents/AGENTS.md`.

### Kimi Code

```bash
mkdir -p ~/.kimi-code/skills
cp -a skills/no-fake-first ~/.kimi-code/skills/
```

## Usage

Use whenever the task requires a real system result:

- "deploy this"
- "run inference"
- "start the server"
- "profile the real request"
- "connect the robot client"
- "verify the service is healthy"

Do not use this as a unit-testing style guide. Unit tests can use mocks when the user asked for tests or the codebase pattern requires it. This skill targets real-system bring-up and integration work.

## Repository layout

```text
skills/no-fake-first/SKILL.md          # canonical Codex skill
adapters/agents/AGENTS.md              # generic AGENTS.md instruction
adapters/claude/CLAUDE.md              # Claude Code instruction
adapters/cursor/no-fake-first.mdc      # Cursor rule
adapters/gemini/GEMINI.md              # Gemini CLI instruction
adapters/copilot/copilot-instructions.md
adapters/windsurf/.windsurfrules
adapters/cline/.clinerules
adapters/aider/CONVENTIONS.md
adapters/opencode/AGENTS.md
```

Keep `skills/no-fake-first/SKILL.md` as the canonical source. When the guardrail changes, update adapters to preserve the same behavioral contract:

- explicit user permission is required for mocks or synthetic paths
- authoritative runtime path comes first
- validation surfaces must not be weakened
- success requires external evidence
- claims must match observed evidence

## License

MIT. See [LICENSE](LICENSE).
