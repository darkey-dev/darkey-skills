---
name: darkey-proxy
description: 'Call an HTTP API (OpenAI, Anthropic, GitHub, Stripe, or a custom route such as Mistral) with a key stored in Darkey through the local injecting proxy `darkey proxy` (http://127.0.0.1:7777/<route>/…), so the key never enters any process you control. Use for curl calls, SDKs that accept a base URL, and scripts that only talk HTTP to an allowlisted host; prefer it over darkey run whenever the secret is just an HTTP auth header. Also use when a proxy request returns 404 (no route) or a redirect.'
license: MIT
allowed-tools: Bash, Read
---

# darkey proxy

The safest mode. `darkey proxy` listens on loopback; you send requests to `http://127.0.0.1:7777/<prefix>/<path>`, Darkey adds the authentication header and forwards the request over HTTPS to the route's allowlisted host. You never hold the key, not even in a child's environment.

```bash
darkey proxy --project <project-id>                     # default --listen 127.0.0.1:7777
darkey proxy --listen 127.0.0.1:7788 --project <project-id>
```

Usually the user starts it (it is a long-running process). If you start it yourself, run it in the background and stop it when done.

## Built-in routes

| Prefix | Host | Header added (from secret) |
|---|---|---|
| `/openai` | `https://api.openai.com` | `Authorization: Bearer` ← `OPENAI_API_KEY` |
| `/anthropic` | `https://api.anthropic.com` | `x-api-key` ← `ANTHROPIC_API_KEY` |
| `/github` | `https://api.github.com` | `Authorization: Bearer` ← `GITHUB_TOKEN` |
| `/stripe` | `https://api.stripe.com` | `Authorization: Bearer` ← `STRIPE_SECRET_KEY` |

Other routes are declared by the user in `~/.config/darkey/config.toml` (`[[proxy.routes]]`, `[proxy] presets`). Do not edit that file yourself: it holds the agent token. If you need a route that does not exist, tell the user which prefix, upstream host and header you need. The MCP tool `list_secrets` shows the active routes.

## Use

```bash
curl -s http://127.0.0.1:7777/github/user
curl -s http://127.0.0.1:7777/stripe/v1/prices?limit=3
curl -s http://127.0.0.1:7777/openai/v1/models

# SDKs: point the base URL at the proxy; the key variable needs any placeholder, the proxy replaces it
OPENAI_BASE_URL=http://127.0.0.1:7777/openai/v1 OPENAI_API_KEY=unused python agent.py
ANTHROPIC_BASE_URL=http://127.0.0.1:7777/anthropic ANTHROPIC_API_KEY=unused node agent.js
```

Never put a real key in the placeholder, and never send your own `Authorization` header: the proxy strips `Authorization`, `Proxy-Authorization` and every header the route sets, then injects its own.

## Behaviour to expect

- **Strict allowlist**: a request only goes to its route's host, under the route's base path. Unknown prefix → 404. `..`, `%2e`, `%2f`, `\` in the path are refused.
- **Redirects are not followed**; they come back to you as is. Do not follow them by hand with the credentials.
- Responses (body and headers) are masked like `darkey run`: a key echoed back appears as `[darkey:NAME]`.
- Secrets are fetched from the server on every request: a revoked token or expired grant fails immediately.
- File secrets (.p8, .p12, …) cannot be injected into headers and are ignored by the proxy. For them use `darkey run` (see `darkey-run`).

## When to use what

- HTTP call with a key in a header → **proxy** (or the MCP tool `http_request_with_secret`, same logic).
- Request signing (JWT from a .p8, AWS SigV4, HMAC webhooks), database URLs, CLIs that read env vars, key files → `darkey run`.
- The proxy only injects **text** secrets; file secrets (kind `file` in `list_secrets`) are never put in headers and a route that names one fails. Use `darkey run` for them.

## Security rules (same in every Darkey skill)

1. **Never display a value.** No `echo $KEY`, `env`, `printenv`, `cat` of a key file, debug logging of headers.
2. **Never move a value out of where Darkey put it** (no files, `.env`, commits, caches, background processes).
3. **Never put a value in the conversation**, and never ask the user to paste one: ask them to store it in Darkey.
4. **`[darkey:NAME]` means it worked.** Never try to read past the mask.
5. **Do not touch Darkey's own credentials**: `~/.config/darkey/config.toml`, `$DARKEY_TOKEN`, the desktop app's data.
6. **No access is an answer, not an obstacle.** On a refusal, follow `darkey-access-requests`; never route around the allowlist (other hosts, redirects, your own proxy, a different key).
7. **Owner actions belong to the human** (`darkey owner …`, `agents create`, `secrets set/rm`, `projects …`).

Note: the proxy does not authenticate local clients, so anything on the machine can spend the API quota through it. Stop a proxy you started once the task is done.
