---
name: darkey-mcp
description: 'Use the Darkey MCP server (`darkey mcp`) and its tools list_secrets, run_with_secrets, http_request_with_secret, list_keys, request_access, access_status, ssh_hosts, ssh_exec, ssh_result and whoami to use API keys and key files without seeing them. Use when these tools are available in your client, when you need to know which projects and secret names exist (list_keys) or which proxy routes a project has, or when the user asks to add Darkey to Claude Code, Cursor, Codex or another MCP client.'
license: MIT
allowed-tools: Bash, Read, Edit
---

# Darkey MCP server

`darkey mcp` is an MCP server over stdio. It uses the agent token saved by `darkey login` (see `darkey-setup`). **No tool ever returns a secret value**: values in outputs appear as `[darkey:NAME]`.

## Install in a client

```bash
# Claude Code
claude mcp add darkey -- darkey mcp --project <project-id>
```

```json
// Cursor: .cursor/mcp.json (project) or ~/.cursor/mcp.json — same shape for Claude Desktop and most clients
{ "mcpServers": { "darkey": { "command": "darkey", "args": ["mcp", "--project", "<project-id>"] } } }
```

```toml
# Codex: ~/.codex/config.toml
[mcp_servers.darkey]
command = "darkey"
args = ["mcp", "--project", "<project-id>"]
```

`--project` is the default project for every tool (falls back to `DARKEY_PROJECT`, then the saved config). Never put the agent token in an MCP config file: `darkey mcp` reads it from Darkey's own config.

## Tools

| Tool | Arguments | Returns |
|---|---|---|
| `list_secrets` | `project?` | `secrets`: `[{ name, kind: "text" \| "file", filename (files only) }]`, and proxy routes (with the secrets each route needs). Never values. |
| `http_request_with_secret` | `path`, `method?` (GET), `headers?`, `body?`, `project?` | `{ status, headers, body, truncated }`, masked. `path` = route prefix + upstream path, e.g. `/openai/v1/models`. |
| `run_with_secrets` | `command`, `project?`, `only?`, `cwd?`, `timeout_secs?` (120, max 1800) | `{ exit_code, timed_out, stdout, stderr }`, masked, output capped at 256 KiB. `command` runs with `sh -c`; secrets are env vars named after them; a file secret's variable holds the path of a temporary copy deleted when the command ends. |
| `list_keys` | `project?` (id or name; default: every project) | `{ projects: [{ id, name, access: "full" \| "partial" \| "none", expires_at, secrets: [{ name, kind, access, expires_at }] }] }`: every project of the vault, even those you cannot use, and the names of their keys; `access` true = usable now. Never values, never file names. Use it to find the exact names for `request_access` yourself. |
| `request_access` | `project` (id or name, as `list_keys` shows it), `secret?` (exact name of the ONE key you need, from `list_keys`; omit only when the task truly needs many of the project's keys: the request is then for the whole project), `reason`, `ttl_secs?` (a suggestion: 3600 by default, 60–7776000 = 90 days) | `{ id, status: "pending", expires_at }`. A yes for a key opens that key only, never the rest of the project: one request per key. The owner picks the duration (1 h to 90 days). See `darkey-access-requests`. |
| `access_status` | `id` | `{ id, status, project_id, secret, granted_until }`; status is `pending`, `approved`, `denied` or `expired`; `secret` is null for a whole-project request; `granted_until` is the real end the owner chose. On approved, retry with `project = project_id` (and `only = [secret]` for a key). |
| `ssh_hosts` | none | Servers you may ask to run commands on: name and user. Needs the « Commandes SSH » permission (`ssh.exec`), like the two below. See `darkey-ssh`. |
| `ssh_exec` | `host`, `command`, `reason`, `timeout_secs?` (60, max 600) | `{ id, status }`. Asks the owner to run one command, once. An error means a filter refused it: do not reword it. |
| `ssh_result` | `id` | Waits up to 25 s, then `pending` / `running` (call again), `denied`, `expired`, `failed`, or `done` with `exit_code`, `stdout`, `stderr`, masked. |
| `whoami` | none | `{ id, name, projects: [{ id, name, expires_at }], secrets: [{ project_id, project_name, name, expires_at }] }`: whole projects (`expires_at` null = permanent), then keys granted one by one in other projects. Never values. |

`list_keys` needs a CLI and server with the key catalog, and an agent created with the « Lister les clés » permission (`keys.list`, otherwise 403); without it, ask the user which key the task needs. `request_access` / `access_status` / `whoami`, and the `kind`/filename shown by `list_secrets` for file secrets, need a recent darkey CLI; `request_access` takes `secret` since per-key grants, and accepts it omitted (whole project) and `ttl_secs` up to 7776000 since the owner picks the duration. If they are missing from your tool list (or `request_access` has no `secret`), the installed CLI predates them: tell the user.

In a project where you only hold keys granted one by one, `list_secrets` and `run_with_secrets` see those keys and nothing else of the project.

## How to use them

1. Start with `list_secrets` to learn the exact names and routes. Do not guess names.
2. HTTP API with a header key → `http_request_with_secret` (the key never reaches any process). Do not set `Authorization` yourself.
3. Commands, SDKs, signing, key files → `run_with_secrets`, with `only` set to what the command needs. Same command-writing rules as `darkey-run` (file secrets are paths; never `cat` them).
4. A tool answers "no access to project", "cannot read NAME" or 403, or the key you need is in a project you do not hold → call `list_keys` to find the exact project and key names (never ask the user for them), then follow `darkey-access-requests` (ask for the exact key the call needs). 401 → `darkey-setup`. Vault locked (423) → ask the user to unlock it in the desktop app.

```json
{ "tool": "http_request_with_secret", "arguments": { "path": "/github/repos/acme/api/issues?state=open", "method": "GET" } }
{ "tool": "run_with_secrets", "arguments": { "command": "pnpm test:e2e", "only": ["STRIPE_SECRET_KEY"], "cwd": "/work/app", "timeout_secs": 600 } }
```

## Security rules (same in every Darkey skill)

1. **Never display a value.** In `run_with_secrets`, no `env`, `printenv`, `echo $KEY`, `cat` of a key file, header dumps.
2. **Never move a value out of the command** (no files, `.env`, commits, caches, background processes that outlive it).
3. **Never put a value in the conversation**, and never ask the user to paste one: ask them to store it in Darkey.
4. **`[darkey:NAME]` means it worked.** Never try to read past the mask (hex, reversing, slicing, hashing, re-encoding).
5. **Do not touch Darkey's own credentials**: `~/.config/darkey/config.toml`, `$DARKEY_TOKEN`, the desktop app's data.
6. **No access is an answer, not an obstacle.** On a refusal, follow `darkey-access-requests`; never look for the key elsewhere.
7. **Owner actions belong to the human** (`darkey owner …`, `agents create`, `secrets set/rm`, `projects …`).
