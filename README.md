# darkey-skills

Agent skills for [Darkey](https://github.com/darkey-dev): use secrets through the CLI, the MCP server and access requests, without ever seeing them.

> 🇫🇷 Des skills pour apprendre aux agents IA (Claude Code, Cursor, Codex…) à utiliser Darkey correctement : se servir des clés sans jamais les voir.

Darkey is an open-source (MIT) secrets manager for AI agents. The owner keeps API keys and key files in an encrypted vault; agents use them through `darkey run`, the local injecting proxy or the MCP server, and only ever see `[darkey:NAME]`. These skills teach an agent how to do that correctly, and what never to do.

## Available skills

- [`darkey-run`](./darkey-run/SKILL.md) — run commands that need secrets with `darkey run`; file secrets (.p8, .p12, .pem) as paths; the shared security rules.
- [`darkey-proxy`](./darkey-proxy/SKILL.md) — call HTTP APIs through the local injecting proxy (host allowlist); when to prefer it.
- [`darkey-mcp`](./darkey-mcp/SKILL.md) — the `darkey mcp` server: tools (including `list_keys`, the key catalog), and config for Claude Code, Cursor, Codex.
- [`darkey-access-requests`](./darkey-access-requests/SKILL.md) — find the exact project and key names with `darkey keys` / `list_keys` (never ask the user for them), then ask the owner for one key at a time (Yes/No popup in the desktop app) with an honest reason, or exceptionally for a whole project; a yes opens what was asked only, for the duration the owner picks (90 days max); accept the answer.
- [`darkey-ssh`](./darkey-ssh/SKILL.md) — run a command on one of the owner's servers without the SSH key: the owner reads the exact command and answers, Darkey runs it and returns the masked output; how to write a command that is easy to judge, and never work around a filter.
- [`darkey-setup`](./darkey-setup/SKILL.md) — human-assisted `darkey login`, `darkey status` / `darkey me` / `darkey keys`, and what an agent must never do as the owner.

Every skill repeats the same seven security rules, so each one stands alone.

## Installation

Uses the [`skills`](https://github.com/vercel-labs/skills) CLI ([Vercel Skills](https://github.com/vercel-labs/skills) format).

```bash
# All skills, for the agents detected in the project
npx skills add darkey-dev/darkey-skills

# Only for Claude Code
npx skills add darkey-dev/darkey-skills --agent claude-code

# List, or pick one
npx skills add darkey-dev/darkey-skills --list
npx skills add darkey-dev/darkey-skills --skill darkey-run

# Global (every project), no prompts
npx skills add darkey-dev/darkey-skills --global --all -y
```

| Flag           | Description                                                        |
| -------------- | ------------------------------------------------------------------ |
| `-g, --global` | Install to user directory (`~/[agent]/skills/`) instead of project |
| `-a, --agent`  | Target specific agent (e.g., `claude-code`, `cursor`)              |
| `-s, --skill`  | Install specific skill by name (use `*` for all)                   |
| `-l, --list`   | List available skills without installing                           |
| `-y, --yes`    | Skip confirmation prompts                                          |
| `--all`        | Install all skills to all agents                                   |

The skills assume the `darkey` CLI is installed (`cargo install --git https://github.com/darkey-dev/darkey-cli`) and logged in (see `darkey-setup`).

## Structure

```text
<skill>/
  SKILL.md      # YAML front matter: name, description (when to use it), license, allowed-tools
```

The `description` is what makes an agent load a skill: keep it precise about **when** to use it. Keep each `SKILL.md` short: rules and commands, no marketing. Flags must match `darkey --help`; never document one that does not exist.

## License

MIT
