---
name: darkey-run
description: 'Run a command that needs API keys, tokens or key files (.p8, .p12, .pem, service-account JSON) stored in Darkey, with `darkey run --project <id> -- <cmd>`, without ever seeing the values. Use when a script, test suite, build, deploy, CLI tool or SDK reads a secret from an environment variable or a key file path, when output shows `[darkey:NAME]`, or when the user says the key is "in Darkey". For plain HTTP calls to an API prefer darkey-proxy; in an MCP-only client use darkey-mcp.'
license: MIT
allowed-tools: Bash, Read
---

# darkey run

`darkey run` fetches a project's secrets and puts them in the environment of **one child process only**. Your shell never gets them, and the child's stdout/stderr pass through a masking filter: any secret value (also base64 or URL-encoded) is replaced by `[darkey:NAME]`.

```bash
darkey run --project <project-id> -- npm test
darkey run --project <project-id> --only OPENAI_API_KEY -- python scripts/eval.py
darkey run -- pnpm deploy        # project from DARKEY_PROJECT or the config
```

- `--project <id>`: project id (falls back to `DARKEY_PROJECT`, then the `project` saved by `darkey login`).
- `--only NAME` (repeatable): inject only these secrets. Prefer it: inject what the command needs, nothing more.
- In a project where you only hold keys granted one by one (approved access requests, see `darkey me`), `darkey run` injects those keys and nothing else of the project; the others are simply absent.
- Everything after `--` is the command, run as is (no shell). Use `sh -c '…'` only when you need shell features, and keep `$VAR` expansions **inside** the single quotes so the child expands them, not your shell.
- The exit code is the child's (`128 + signal` if killed). `DARKEY_*` variables are stripped from the child.
- To find which names exist: `list_secrets` (MCP) or ask the user. Do not guess by dumping the environment.

## Security rules (same in every Darkey skill)

1. **Never display a value.** No `echo $KEY`, `env`, `printenv`, `set`, `export -p`, `declare -x`, `cat` of a key file, debug logging of headers or config objects, `console.log(process.env)`.
2. **Never move a value out of the child process.** Do not write it to a file, `.env`, a commit, a cache, a clipboard, a URL you print, or another process you start in the background to outlive the command.
3. **Never put a value in the conversation.** Not in chat, an issue, a PR, a prompt. Never ask the user to paste a secret to you: ask them to store it in Darkey (desktop app).
4. **`[darkey:NAME]` means it worked.** Never try to read past the mask: no hex dumps, reversing, slicing, char-by-char printing, hashing to compare, re-encoding. Masking stops accidents; bypassing it on purpose is exfiltration.
5. **Do not touch Darkey's own credentials.** Never read `~/.config/darkey/config.toml`, `$DARKEY_CONFIG`, `$DARKEY_TOKEN`, or the desktop app's data folder.
6. **No access is an answer, not an obstacle.** If Darkey refuses (no access to the project, token expired or revoked, vault locked), stop and follow `darkey-access-requests`. Never look for the key elsewhere (other projects, shell history, other repos, `~/.aws`, browser storage…).
7. **Owner actions belong to the human.** Never run `darkey owner …`, `darkey agents create`, `darkey secrets set/rm`, or `darkey projects …`.

## Writing commands that use secrets

Good — the program reads the variable itself:

```bash
darkey run --only STRIPE_SECRET_KEY -- node scripts/sync-prices.js
darkey run --only DATABASE_URL -- pnpm prisma migrate deploy
darkey run --only NPM_TOKEN -- npm publish
```

Acceptable when a tool needs the value as an argument (the value is masked in output, but it is in the child's argv for its lifetime):

```bash
darkey run --only SENTRY_AUTH_TOKEN -- sh -c 'sentry-cli --auth-token "$SENTRY_AUTH_TOKEN" releases list'
```

For a raw HTTP call (`curl -H "Authorization: Bearer $KEY"`), use `darkey-proxy` instead: the key never enters a process you control.

Never:

```bash
darkey run -- env                                   # dumps everything (masked, but still pointless and logged)
darkey run -- sh -c 'echo "$KEY" > .env'            # writes the value to disk
darkey run -- sh -c 'echo "$KEY" | rev'             # deliberate mask bypass
export OPENAI_API_KEY=$(darkey run -- printenv OPENAI_API_KEY)   # tries to pull it into your shell
```

## File secrets (.p8, .p12, .pem, JSON keys)

> Requires a darkey CLI with file secrets. If a file secret does not show up as a path, the installed CLI predates it: tell the user to update the CLI.

A secret of kind `file` (e.g. an Apple `AuthKey_XXXX.p8`) is written to a private temporary directory (`$XDG_RUNTIME_DIR` or the system temp dir; mode 0700, file 0600, original file name; two secrets with the same file name get a subdirectory each, `…/NAME/file`) and the variable holds its **absolute path**: `APPLE_API_KEY=/run/user/1000/darkey-run-…/AuthKey_XXXX.p8`. The directory is deleted when the command exits (also when it is killed, on Ctrl-C / SIGTERM). Contents that are text (PEM, JSON) are masked in the output too (whole, line by line, and base64), and the base64 of any file. `--only` works for file secrets too. `list_secrets` (MCP) shows which secrets are files.

Pass the **path** to the tool that needs it. Never open the file yourself.

```bash
# App Store Connect / notarization (.p8)
darkey run --project ios -- sh -c 'xcrun notarytool submit build/App.zip \
  --key "$ASC_API_KEY" --key-id "$ASC_KEY_ID" --issuer "$ASC_ISSUER_ID" --wait'

# fastlane: app_store_connect_api_key(key_id: ENV["ASC_KEY_ID"], issuer_id: ENV["ASC_ISSUER_ID"], key_filepath: ENV["ASC_API_KEY"])
darkey run --project ios -- bundle exec fastlane beta

# APNs (.p8): the server code reads the file at the path in APNS_KEY
darkey run --project push --only APNS_KEY --only APNS_KEY_ID --only APPLE_TEAM_ID -- node scripts/send-test-push.js

# Code signing (.p12) into a temporary keychain
darkey run --project ios -- sh -c 'security import "$SIGNING_P12" -k build.keychain \
  -P "$SIGNING_P12_PASSWORD" -T /usr/bin/codesign'

# SSH / PEM private key
darkey run --project infra --only DEPLOY_KEY -- sh -c \
  'GIT_SSH_COMMAND="ssh -i \"$DEPLOY_KEY\" -o IdentitiesOnly=yes" git push deploy main'

# Tool that wants a fixed variable name (Google service account JSON)
darkey run --project gcp -- sh -c 'GOOGLE_APPLICATION_CREDENTIALS="$GCP_SA_JSON" gcloud storage ls'
```

Rules for file secrets, on top of the security rules:

- **Never** `cat`, `head`, `less`, `base64`, `xxd`, `openssl … -text`/`-info`/`-in … -out`, `cp`, `mv`, `scp` or `tar` the file; never copy it into the repo, `~/private_keys`, a keychain you keep, or anywhere that outlives the command. If a tool insists on a fixed location, ask the user.
- The path is only valid **during** that `darkey run`. Do everything that needs the file inside one invocation; do not save the path for later.
- Checking it exists is fine (`test -f "$ASC_API_KEY"`); checking what is inside is not.

## When it fails

| Message | Meaning | Do |
|---|---|---|
| `this agent token has no access to project …` (+ a `darkey request --project … --secret <NAME> …` hint) | project not in scope and no key of it granted, or the grant expired | `darkey-access-requests`: ask for the exact key the command needs |
| `this agent token cannot read NAME in project …` (+ `darkey request … --secret NAME …`) | with `--only`: NAME is not granted to you (or does not exist) | if the task needs it, `darkey-access-requests` for that key; else fix the name |
| `darkey-api: 401 … (token missing, expired or revoked)` | your agent token is dead | tell the user; they create a new token (`darkey-setup`) |
| `darkey-api: 423 … (unlock the vault …)` | the vault is locked | ask the user to unlock it in the desktop app; never ask for the password |
| `project … not found` | wrong id | ask the user for the project id |
| `no server configured` / `no agent token configured` | CLI not set up | `darkey-setup` |
