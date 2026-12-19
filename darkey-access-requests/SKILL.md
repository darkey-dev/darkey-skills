---
name: darkey-access-requests
description: 'Ask the Darkey owner for access to ONE secret (key), or exceptionally to a whole project, when a Darkey operation is refused for lack of access: "this agent token has no access to project …", "cannot read NAME in project …", a 403, a secret outside your scope, or a temporary grant that expired. Covers `darkey keys` / MCP list_keys (find the exact project and key names yourself, never ask the user for them), `darkey me`, `darkey request --project … --secret NAME --reason … --wait` and the MCP tools request_access / access_status / whoami, how to name the exact key and write a short honest reason, when a whole-project request is justified, the duration the owner picks (your ttl is only a suggestion, 90 days max), waiting for the owner''s Yes/No popup, and what to do when the answer is no.'
license: MIT
allowed-tools: Bash
---

# Darkey access requests

> `darkey keys` (MCP: `list_keys`) needs a recent CLI and server, and an agent created with the « Lister les clés » permission (`keys.list`). If `darkey keys --help` fails, the server says it has no key catalog, or it answers that this agent may not list keys (403), tell the user (update the CLI/app, or give the agent that permission) and, meanwhile, ask them which key the task needs.
>
> Requires a darkey CLI with per-key access requests (`darkey request --secret`). If `darkey request --help` does not list `--secret`, the installed CLI predates them: tell the user which secret you need, in which project, and why, and let them grant it. Whole-project requests (no `--secret`) and `--ttl` up to `90d` need a CLI where `--secret` is optional and `--ttl` says "1m to 90d"; with an older one, ask key by key.

An agent token only reaches the projects the owner assigned to it. When you need a key from another project (or a temporary grant ran out), you **ask for that one key**: the owner gets a large blocking popup in the Darkey desktop app, « *agent* demande l'accès à la clé *SECRET* », with the project, your reason (as plain text) and the duration, and two buttons, **Refuser** / **Autoriser**.

**The owner picks the duration** in the popup: 1 h, 8 h, 24 h, 7 days, 30 days or 90 days. Your `--ttl` / `ttl_secs` is only a suggestion shown to them (« L'agent propose : 2 h »); the real end of the access is `granted_until` in the answer, and it may be shorter or longer than you asked. Never more than 90 days, never permanent.

A yes opens **that key only**. The rest of the project stays closed: other keys are simply absent from `darkey run`, and `--only` on them fails. Nothing changes after a no.

### Whole project (exceptional)

Without `--secret` (MCP: omit `secret`), the request is for the **whole project**: every key in it, including keys added during the access. The popup says so in red (« *agent* demande l'accès au projet entier *PROJECT* », « Les N clés de *PROJECT* s'ouvrent ») and tells the owner to refuse if a key would do. Ask for a whole project only when **all** of these hold:

- the task genuinely uses many of the project's keys at once (e.g. deploying or releasing an app whose tooling reads its whole configuration: fastlane with the .p8, the .p12 and a service account; a `docker compose up` whose env file lists every key of the project);
- you know which keys it uses, or the user told you the task needs the project's configuration as a whole;
- asking key by key would mean more than about three separate requests for the same task.

Otherwise ask key by key. Never ask for a whole project "to be safe", to explore it, or because you do not know the key's name (run `darkey keys` to find it). Say in the reason why one key is not enough.

## When to ask

Ask only when all of these hold:

- A Darkey call actually failed for lack of access: `this agent token has no access to project …`, `cannot read NAME in project …`, 403, or `darkey me` shows neither the project nor the key (or its grant ended).
- The task the user gave you really needs **that key** (or, exceptionally, that whole project, see above). Not "might be handy later", not "the whole project just in case".
- You know the project (id or name) and the **exact secret name** (e.g. `STRIPE_SECRET_KEY`), **from `darkey keys`** (MCP: `list_keys`), run first. It lists every project of the vault and the names of its keys, never a value: per project `no access`, `some keys` or `full access · …`; per key `file` for a key file and `✓` when you can already use it. Pick the project and key that match the task yourself. **Never ask the user to tell you or spell a name**: that is what the catalog is for. Only if two keys could both fit and the task does not say which, show the user both names and ask which one the task needs. Do not probe names by trial and error (an unknown project or key answers 404, and the error points back to `darkey keys`).

Do **not** request for: a locked vault (423 → ask the user to unlock it in the app), a dead token (401 → `darkey-setup`), a typo in a secret name, or a key you can already read (`409` = you already have it, through the whole project or a running grant; re-check your command). A whole-project request answers `409` when the project is already open to you.

## How

```bash
darkey keys                   # every project and its key names (never values); ✓ = usable now
darkey keys --project GLOBAL  # one project (name or id)
darkey me                     # your agent, whole projects, and keys granted one by one
darkey request --project billing-prod --secret STRIPE_SECRET_KEY \
  --reason "Run the Stripe price sync the user asked for (scripts/sync-prices.js)." --ttl 1h --wait
# approved	until 1766150000 (in 1h)        ← the duration the owner picked
# (stderr) Use it with: darkey run --project <project id> --only STRIPE_SECRET_KEY -- <command>

# Exceptional: the whole project, when the task needs most of its keys
darkey request --project app-ios \
  --reason "Ship build 2.4.1 as you asked: fastlane reads the .p8, the .p12, the Google service account and the GitHub token of this project." --ttl 2h --wait
# approved	until 1766157200 (in 8h)
# (stderr) Use it with: darkey run --project <project id> -- <command>
```

- `--project <name|id>` (defaults to the configured project), `--secret <NAME>` (exact name, as `darkey keys` prints it; omit only for a justified whole-project request), `--reason "<1–500 chars>"`, `--ttl` = the duration you **suggest**: `30m`, `1h`, `2h30m`, `1d`, `2w` or seconds, from 1 min to 90 days (`90d`, default `1h`). Suggest the shortest duration that covers the task; the owner decides (1 h to 90 days).
- **One request per key.** Two keys needed → two requests, each with its own reason. At most 3 pending at a time, and one pending per key (or per whole project).
- Without `--wait` it prints `<id>\tpending` and returns; `darkey request --id <id>` shows the status later, `darkey request --id <id> --wait` waits for it. With `--wait` it polls every 2 s until the owner answers, at most 10 minutes (a pending request expires after 10 min), and prints the request id on stderr first.
- Output and exit code with `--wait`: **0** `approved\tuntil <unix time> (in …)` (the real end, from the owner's choice), then on stderr the `darkey run` line to use (with the project **id**: `run` takes ids); **3** `denied`; **4** `expired` (no answer in time). Exit **1** is an error, with a message: unknown project or key (404), you can already read that key or project (409, re-check your command) or the same request is already pending (409, keep waiting), you already have 3 pending requests (429), token revoked or expired (401).
- After approval, `darkey run --project <id> -- …` injects only the keys granted to you in that project (all of them after a whole-project approval); use `--only <NAME>` to be explicit.

MCP equivalent: first `list_keys { project? }` → `{ projects: [{ id, name, access: "full" | "partial" | "none", expires_at, secrets: [{ name, kind, access, expires_at }] }] }` (names only, never values) to pick the exact names; then `request_access { project, secret?, reason, ttl_secs? }` (`secret` omitted = whole project, same rules as above; ttl_secs is a suggestion, 60–7776000 = 90 days, default 3600) → `{ id, status: "pending", expires_at }`, then `access_status { id }` → `{ status, project_id, secret, granted_until }` (`secret` null for a whole project; `granted_until` = the real end the owner chose; poll every few seconds, not in a tight loop) until it is no longer `pending`. On approval, retry with `project = project_id` and, for a key, `only = [secret]`. `whoami` is the MCP `darkey me` (`projects` and `secrets`). When `run_with_secrets` or `list_secrets` fails for lack of access, its message points to `request_access` and names the key when it knows it.

Before waiting, tell the user in one line that a request for *KEY* (or for the whole project *PROJECT*) is waiting for them in the Darkey app, so they know to look.

## Writing the reason

The owner reads it in a popup, under the key name, and decides in seconds. Make it **specific, honest, verifiable**: what you will do with this key, for which task. One or two sentences, plain text, no markdown, no urgency tricks.

Good:

- `Deploy the staging API as you asked: "fly deploy" needs this token.` (secret `FLY_API_TOKEN`)
- `Notarize the macOS build with xcrun notarytool, as you asked.` (secret `ASC_API_KEY`, the .p8)
- `My 1h grant ended: re-run the failing BigQuery export test you asked me to fix.` (secret `GCP_SA_JSON`)
- `Release the iOS app as you asked: fastlane match + deliver read all 5 keys of app-ios (.p8, .p12, service account, tokens).` (whole project `app-ios`)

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
- **A granted project is for the task you named.** Use its keys for that task only, even if the owner granted days.
- **Never work around a refusal or a missing grant**: no other project's key, no key found in files, shell history, other repos, env of other processes, browser or OS keychains; no asking the user to paste the key in chat; no asking another agent to run it for you.
- **The grant is temporary**, for the duration the owner chose (at most 90 days). When it ends, calls fail again; that is expected. Do not schedule renewals on your own, and do not suggest long durations "to avoid asking again".
- The reason is shown to the owner and recorded in the audit log: never put a secret value, a token, or personal data in it.

## Security rules (same in every Darkey skill)

1. **Never display a value.** 2. **Never move a value out of where Darkey put it.** 3. **Never put a value in the conversation**, or ask the user to paste one. 4. **`[darkey:NAME]` means it worked**; never read past the mask. 5. **Do not touch Darkey's own credentials** (`~/.config/darkey/config.toml`, `$DARKEY_TOKEN`, the app's data). 6. **No access is an answer, not an obstacle.** 7. **Owner actions belong to the human.** Details in `darkey-run`.
