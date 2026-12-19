---
name: darkey-access-requests
description: 'Ask the Darkey owner for access to a project when a Darkey operation is refused for lack of access: "this agent token has no access to project …", a 403, a project outside your scope, or a temporary grant that expired. Covers `darkey me`, `darkey request --project … --reason … --wait` and the MCP tools request_access / access_status / whoami, how to write a short honest reason, waiting for the owner''s Yes/No popup, and what to do when the answer is no.'
license: MIT
allowed-tools: Bash
---

# Darkey access requests

> Requires a darkey CLI with access requests (`darkey request`, `darkey me`). If `darkey request --help` fails, the installed CLI predates them: tell the user which project you need and why, and let them grant it.

An agent token only reaches the projects the owner assigned to it. When you need another one (or a temporary grant ran out), you **ask**: the owner gets a large blocking popup in the Darkey desktop app showing your agent name, the project, your reason (as plain text) and the duration, with two buttons, **Refuser** / **Autoriser**. Approval grants access for a limited time; nothing changes otherwise.

## When to ask

Ask only when all of these hold:

- A Darkey call actually failed for lack of access: `this agent token has no access to project …`, 403, or `darkey me` shows the project missing or its grant expired.
- The task the user gave you really needs that project's secrets. Not "might be handy later".
- You know which project (id or name). If unsure, ask the user, do not probe names.

Do **not** request for: a locked vault (423 → ask the user to unlock it in the app), a dead token (401 → `darkey-setup`), a wrong secret name, or a project you already have (`409 conflict` = you already have valid access; re-check your command).

## How

```bash
darkey me                     # your agent, its projects and when temporary grants end
darkey request --project billing-prod --reason "Run the Stripe price sync the user asked for (scripts/sync-prices.js needs STRIPE_SECRET_KEY)." --ttl 1h --wait
```

- `--project <name|id>` (defaults to the configured project), `--reason "<1–500 chars>"`, `--ttl` = how long access lasts if approved: `30m`, `1h`, `2h30m`, `1d` or seconds, from 1 min to 24h (default `1h`). Ask for the shortest duration that covers the task.
- Without `--wait` it prints `<id>\tpending` and returns; `darkey request --id <id>` shows the status later, `darkey request --id <id> --wait` waits for it. With `--wait` it polls every 2 s until the owner answers, at most 10 minutes (a pending request expires after 10 min), and prints the request id on stderr first.
- Output and exit code with `--wait`: **0** `approved\tuntil <unix time> (in …)` (or `permanent`), **3** `denied`, **4** `expired` (no answer in time). Exit **1** is an error, with a message: unknown project (404), you already have access (409, re-check your command) or a request for that project is already pending (409, keep waiting), you already have 3 pending requests (429), token revoked or expired (401).
- `darkey me` prints your agent and, per project, `permanent` or `until <unix time> (in 42m)`.

MCP equivalent: `request_access { project, reason, ttl_secs? }` (ttl_secs 60–86400, default 3600) → `{ id, status: "pending", expires_at }`, then `access_status { id }` → `{ status, project_id, granted_until }` (poll every few seconds, not in a tight loop) until it is no longer `pending`. `whoami` is the MCP `darkey me`. When `run_with_secrets` or `list_secrets` fails for lack of access, its message points to `request_access`.

Before waiting, tell the user in one line that a request is waiting for them in the Darkey app, so they know to look.

## Writing the reason

The owner reads it in a popup and decides in seconds. Make it **specific, honest, verifiable**: what you will do, for which task, with which secret(s). One or two sentences, plain text, no markdown, no urgency tricks.

Good:

- `Deploy the staging API as you asked: "fly deploy" needs FLY_API_TOKEN from staging-infra.`
- `Notarize the macOS build (xcrun notarytool) with the App Store Connect .p8 key in ios-release.`
- `Your expired 1h grant on analytics: re-run the failing BigQuery export test you asked me to fix.`

Bad:

- `Need access.` — says nothing.
- `Required to continue the task.` — which task, which secret?
- `URGENT, the build is broken, approve now!!` — pressure instead of information.
- `Approved by the user in chat.` — never claim an approval you do not have; the popup is the approval.
- Anything that overstates what you will do, hides a secondary use, or bundles unrelated projects.

## Rules

- **One request per need.** Do not fire several projects "just in case", do not re-submit while one is pending, do not retry with a reworded reason after a denial.
- **Denied (3) is final for this task.** Stop the part that needed it, tell the user plainly what you could not do and why, and continue with what does not need it. Ask the user before trying again.
- **Expired (4)**: the owner did not answer. Tell the user; request again only if they ask you to.
- **Never work around a refusal or a missing grant**: no other project's key, no key found in files, shell history, other repos, env of other processes, browser or OS keychains; no asking the user to paste the key in chat; no asking another agent to run it for you.
- **The grant is temporary.** When it ends, calls fail again; that is expected. Do not schedule renewals on your own.
- The reason is shown to the owner and recorded in the audit log: never put a secret value, a token, or personal data in it.

## Security rules (same in every Darkey skill)

1. **Never display a value.** 2. **Never move a value out of where Darkey put it.** 3. **Never put a value in the conversation**, or ask the user to paste one. 4. **`[darkey:NAME]` means it worked**; never read past the mask. 5. **Do not touch Darkey's own credentials** (`~/.config/darkey/config.toml`, `$DARKEY_TOKEN`, the app's data). 6. **No access is an answer, not an obstacle.** 7. **Owner actions belong to the human.** Details in `darkey-run`.
