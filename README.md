# Lean Agent Kit

**Less noise. More useful work.**

A small, open-source instruction kit for Claude Code, Codex, and other coding agents. It encourages focused context gathering, direct implementation, concise responses, and honest verification without sacrificing safety or correctness.

## What is included?

| File | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Shared, compact rules for coding agents |
| [CLAUDE.md](CLAUDE.md) | Imports the shared rules into Claude Code |
| [LICENSE](LICENSE) | MIT license |

No dependencies, API keys, background services, or executable installation scripts are required.

## Quick start

1. Clone or download this repository:

```bash
git clone https://github.com/Kairo6000/Lean-Agent-Kit.git
```

2. Copy **AGENTS.md** and **CLAUDE.md** into the root of your coding project. If either file already exists, merge the relevant rules instead of overwriting your existing project instructions.
3. Start a new coding-agent session from the project directory. Claude Code imports the shared file; Codex reads AGENTS.md. Other agents may need to be told explicitly to read AGENTS.md.
4. Add only project-specific build, test, and architecture instructions your agent actually needs.

### Example request

> Fix the login error. Inspect relevant files, implement the smallest correct change, and run the relevant tests. Report changes, verification, and any blockers.

## Verify and measure

- Claude Code: run `/memory` to check loaded instructions and `/context` to inspect context usage.
- Codex: start a new session in the project and ask it to identify its project instructions.
- Compare the same coding task in fresh sessions using the same model and settings. Track input/output tokens when available, tool calls, elapsed time, and test results.

This kit is a set of behavioral instructions, not a token compressor or a way to bypass quotas. Savings vary by task and agent; no percentage reduction is guaranteed. Keep important tests and safety checks even when they cost tokens.

## Contribute

Issues and pull requests are welcome. Please keep the shared instructions compact and provide evidence for changes that claim to improve efficiency.

## License

MIT. See [LICENSE](LICENSE).
