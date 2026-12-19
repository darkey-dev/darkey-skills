---
name: darkey-access-requests
description: 'Ask the Darkey owner for access to ONE secret (key) when a Darkey operation is refused for lack of access: "this agent token has no access to project …", "cannot read NAME in project …", a 403, a secret outside your scope, or a temporary grant that expired. Covers `darkey me`, `darkey request --project … --secret NAME --reason … --wait` and the MCP tools request_access / access_status / whoami, how to name the exact key and write a short honest reason, waiting for the owner''s Yes/No popup, and what to do when the answer is no.'
license: MIT
allowed-tools: Bash
---

# Darkey access requests

> Requires a darkey CLI with per-key access requests (`darkey request --secret`). If `darkey request --help` does not list `--secret`, the installed CLI predates them: tell the user which secret you need, in which project, and why, and let them grant it.

An agent token only reaches the projects the owner assigned to it. When you need a key from another project (or a temporary grant ran out), you **ask for that one key**: the owner gets a large blocking popup in the Darkey desktop app, « *agent* demande l'accès à la clé *SECRET* », with the project, your reason (as plain text) and the duration, and two buttons, **Refuser** / **Autoriser**.

A yes opens **that key only**, for the duration you asked (1 h by default, 24 h at most). The rest of the project stays closed: other keys are simply absent from `darkey run`, and `--only` on them fails. Nothing changes after a no.

## When to ask

Ask only when all of these hold:

- A Darkey call actually failed for lack of access: `this agent token has no access to project …`, `cannot read NAME in project …`, 403, or `darkey me` shows neither the project nor the key (or its grant ended).
- The task the user gave you really needs **that key**. Not "might be handy later", not "the whole project just in case".
- You know the project (id or name) and the **exact secret name** (e.g. `STRIPE_SECRET_KEY`). If unsure, ask the user; do not probe names (an unknown project or key answers 404).

Do **not** request for: a locked vault (423 → ask the user to unlock it in the app), a dead token (401 → `darkey-setup`), a typo in a secret name, or a key you can already read (`409` = you already have it, through the whole project or a running grant; re-check your command).

## How

```bash
darkey me                     # your agent, whole projects, and keys granted one by one
darkey request --project billing-prod --secret STRIPE_SECRET_KEY \
  --reason "Run the Stripe price sync the user asked for (scripts/sync-prices.js)." --ttl 1h --wait
# approved	until 1766150000 (in 1h)
# (stderr) Use it with: darkey run --project <project id> --only STRIPE_SECRET_KEY -- <command>
```

- `--project <name|id>` (defaults to the configured project), `--secret <NAME>` (required, exact name), `--reason "<1–500 chars>"`, `--ttl` = how long access lasts if approved: `30m`, `1h`, `2h30m`, `1d` or seconds, from 1 min to 24 h (default `1h`). Ask for the shortest duration that covers the task.
- **One request per key.** Two keys needed → two requests, each with its own reason. At most 3 pending at a time.
- Without `--wait` it prints `<id>\tpending` and returns; `darkey request --id <id>` shows the status later, `darkey request --id <id> --wait` waits for it. With `--wait` it polls every 2 s until the owner answers, at most 10 minutes (a pending request expires after 10 min), and prints the request id on stderr first.
- Output and exit code with `--wait`: **0** `approved\tuntil <unix time> (in …)`, then on stderr the `darkey run` line to use (with the project **id**: `run` takes ids); **3** `denied`; **4** `expired` (no answer in time). Exit **1** is an error, with a message: unknown project or key (404), you can already read that key (409, re-check your command) or a request for it is already pending (409, keep waiting), you already have 3 pending requests (429), token revoked or expired (401).
- After approval, `darkey run --project <id> -- …` injects only the keys granted to you in that project; use `--only <NAME>` to be explicit.

MCP equivalent: `request_access { project, secret, reason, ttl_secs? }` (ttl_secs 60–86400, default 3600) → `{ id, status: "pending", expires_at }`, then `access_status { id }` → `{ status, project_id, secret, granted_until }` (poll every few seconds, not in a tight loop) until it is no longer `pending`. On approval, retry with `project = project_id` and `only = [secret]`. `whoami` is the MCP `darkey me` (`projects` and `secrets`). When `run_with_secrets` or `list_secrets` fails for lack of access, its message points to `request_access` and names the key when it knows it.

Before waiting, tell the user in one line that a request for *KEY* is waiting for them in the Darkey app, so they know to look.

## Writing the reason

The owner reads it in a popup, under the key name, and decides in seconds. Make it **specific, honest, verifiable**: what you will do with this key, for which task. One or two sentences, plain text, no markdown, no urgency tricks.

Good:

- `Deploy the staging API as you asked: "fly deploy" needs this token.` (secret `FLY_API_TOKEN`)
- `Notarize the macOS build with xcrun notarytool, as you asked.` (secret `ASC_API_KEY`, the .p8)
- `My 1h grant ended: re-run the failing BigQuery export test you asked me to fix.` (secret `GCP_SA_JSON`)

Bad:

- `Need access.` — says nothing.
- `Required to continue the task.` — which task, what for?
- `URGENT, the build is broken, approve now!!` — pressure instead of information.
- `Approved by the user in chat.` — never claim an approval you do not have; the popup is the approval.
- Anything that overstates what you will do, hides a secondary use, or asks for a key the task does not use.

## Rules

- **One request per key, per need.** Do not ask for keys "just in case", do not re-submit while one is pending, do not retry with a reworded reason after a denial.
- **Denied (3) is final for this task.** Stop the part that needed it, tell the user plainly what you could not do and why, and continue with what does not need it. Ask the user before trying again.
- **Expired (4)**: the owner did not answer. Tell the user; request again only if they ask you to.
- **A granted key is not the project.** Do not expect the project's other keys; if the task turns out to need another one, that is a new request with its own reason.
- **Never work around a refusal or a missing grant**: no other project's key, no key found in files, shell history, other repos, env of other processes, browser or OS keychains; no asking the user to paste the key in chat; no asking another agent to run it for you.
- **The grant is temporary.** When it ends, calls fail again; that is expected. Do not schedule renewals on your own.
- The reason is shown to the owner and recorded in the audit log: never put a secret value, a token, or personal data in it.

## Security rules (same in every Darkey skill)

1. **Never display a value.** 2. **Never move a value out of where Darkey put it.** 3. **Never put a value in the conversation**, or ask the user to paste one. 4. **`[darkey:NAME]` means it worked**; never read past the mask. 5. **Do not touch Darkey's own credentials** (`~/.config/darkey/config.toml`, `$DARKEY_TOKEN`, the app's data). 6. **No access is an answer, not an obstacle.** 7. **Owner actions belong to the human.** Details in `darkey-run`.
