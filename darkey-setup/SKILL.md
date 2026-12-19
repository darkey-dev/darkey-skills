---
name: darkey-setup
description: 'Connect the darkey CLI to a Darkey server with the user''s help and check it works: `darkey login --server … --fingerprint …` (token typed by the human), `darkey status`, `darkey me`, `darkey keys`, `darkey logout`, DARKEY_SERVER / DARKEY_FINGERPRINT / DARKEY_TOKEN / DARKEY_PROJECT. Use when darkey says "no server configured", "no agent token configured", a 401 (token missing, expired or revoked), a certificate or fingerprint error, or when the user asks to set up Darkey for an agent. Also lists what an agent must never do (create owner tokens, unlock the vault, see the recovery phrase).'
license: MIT
allowed-tools: Bash
---

# Darkey setup

Darkey has two roles. The **owner** (the human) holds the vault: master password, 13-word recovery phrase, projects, secrets, agent tokens, approvals, all in the desktop app. The **agent** (you) holds one agent token (`dk_agent_…`), scoped to some projects, and only *uses* secrets through `darkey run`, `darkey proxy` and `darkey mcp`.

## Install

```bash
cargo install --git https://github.com/darkey-dev/darkey-cli
darkey --help
```

## Log in (the human types the token)

The owner creates an agent token in the desktop app; it is shown once. It must go from the app to the CLI **without passing through you**. Give the user this command to run in their own terminal:

```bash
darkey login --server https://127.0.0.1:7700 --fingerprint <sha256-fingerprint> --project <project-id>
# Agent token: (hidden prompt, the user pastes it here)
```

- `--server`: `https://` only (TLS 1.3).
- `--fingerprint`: SHA-256 of the server certificate, printed by darkey-api at startup. It pins the certificate (needed for a local self-signed server). Not a secret; you may fill it in. Without it, the certificate must be signed by a trusted CA (VPS with Let's Encrypt).
- `--project`: default project for `run`, `proxy`, `mcp`.
- `--token-stdin` reads the token from stdin (CI). Do not suggest `--token dk_agent_…`: it ends up in shell history and in your context.

The config goes to `~/.config/darkey/config.toml` (or `$XDG_CONFIG_HOME/darkey/`, `$DARKEY_CONFIG`, `--config`), mode 0600. In CI, `DARKEY_SERVER`, `DARKEY_FINGERPRINT`, `DARKEY_TOKEN`, `DARKEY_PROJECT` override it, and are never passed to child processes. Set them from the CI's secret store, never in a committed file.

## Check

```bash
darkey status   # config path, server, pinned cert, agent token set/not set, default project, vault reachable/locked
darkey me       # (recent CLI) your agent name, the projects you can use and the keys granted one by one, with grant expiry
darkey keys     # (recent CLI, agent needs keys.list) every project and the names of its keys (never values), ✓ = usable now
```

`darkey me` prints:

```
agent:    ci (3b1f…)
projects:
  ios  6d0c…  permanent
secrets (granted one by one, the rest of their project stays closed):
  billing/STRIPE_SECRET_KEY  91aa…  until 1766150000 (in 42m)
```

`projects` are opened whole (all their keys), permanently or, after an approved whole-project request, until the time shown. `secrets` are single keys of other projects, opened by an approved access request until the time shown; the other keys of those projects stay closed. With none, it prints `projects: none` and `secrets:  none granted one by one`, pointing to `darkey request --secret NAME` (see `darkey-access-requests`).

`darkey keys` is the catalog to pick from: an agent created with the « Lister les clés » permission (`keys.list`) sees every project and key name even with no project at all (without it, `darkey keys` answers 403: ask the user to give the agent that permission), so it finds what to request itself (see `darkey-access-requests`); never ask the user for a project or key name.

`darkey status` says whether a token is set, never the token. If the vault shows `locked`, ask the user to unlock it in the desktop app.

| Symptom | Fix (by the user) |
|---|---|
| `no server configured` / `no agent token configured` | run `darkey login` |
| `darkey-api: 401 …` (token missing, expired or revoked) | create a new agent token in the app, `darkey login` again |
| certificate / fingerprint error | the server certificate was regenerated: `darkey login` with the new fingerprint |
| `this agent token has no access to project …` | not a setup problem: see `darkey-access-requests` |

`darkey logout` deletes the saved tokens. Only run it when the user asks.

## What an agent must never do

- **Never handle the agent token**: don't ask for it in chat, don't type it, don't read `config.toml` or `$DARKEY_TOKEN`, don't copy it to another machine, file or MCP config.
- **Never act as the owner**: no `darkey owner init|unlock|lock`, `darkey agents create|revoke`, `darkey secrets set|rm`, `darkey projects create|delete`, no owner API calls, no approving your own access requests. These need the owner session; if a task seems to need one, tell the user what to do in the app.
- **Never ask for, type or store the master password or the recovery phrase**, and never read `darkey owner init` output. If the user starts pasting one, tell them to stop and keep it offline.
- **Never touch the desktop app's data folder** or the server's database/keys.
- Don't weaken TLS: no `http://` server URL, no dropping `--fingerprint` to "make it work", no fingerprint you did not get from the user or the server's own startup output.

## Security rules (same in every Darkey skill)

1. **Never display a value.** 2. **Never move a value out of where Darkey put it.** 3. **Never put a value in the conversation**, or ask the user to paste one. 4. **`[darkey:NAME]` means it worked**; never read past the mask. 5. **Do not touch Darkey's own credentials** (`~/.config/darkey/config.toml`, `$DARKEY_TOKEN`, the app's data). 6. **No access is an answer, not an obstacle.** 7. **Owner actions belong to the human.** Details in `darkey-run`.
