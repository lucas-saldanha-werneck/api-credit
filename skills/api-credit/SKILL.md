---
name: api-credit
description: Make a script, robot or scheduled job that calls `claude -p` use the plan's monthly API credit first, and the subscription when the API refuses, through the `claude-credito` command. Use when the user says "use the API credit for the robots", "run this script on the API credit", "claude-credito", "why did this job use the subscription?", "is the API credit being used?", "store the Console key", or when a `claude -p` job fails with "Credit balance is too low" or "Invalid API key".
version: "0.4.0"
metadata:
  author: Lucas Saldanha Werneck <lucas@2olhares.com>
  tags: [api, credit, claude-p, automation, billing]
---

# claude-credito

`claude-credito` takes the same arguments as `claude`. With `-p`/`--print` it runs on the user's Console API key (the plan's monthly API credit). If the API refuses (no credit, bad key), the API is paused 24 hours for that key and the same call runs again on the subscription when no turn ran yet (credit ending mid-call, after a tool may have acted: the error is returned instead). Without `-p` it goes straight to `claude`: interactive sessions are not covered. The command keeps its name; the skill is `api-credit`.

## Steps

1. **Find it:** `command -v claude-credito || ls ~/.local/bin/claude-credito`. Missing: it comes from `${CLAUDE_PLUGIN_ROOT}/install.sh` (writes to `~/.local/bin`) or a clone of https://github.com/lucas-saldanha-werneck/api-credit. Show `./install.sh --dry-run` and ask before running it.
2. **State:** `claude-credito --credit-status` (key stored?, API paused?, which `claude`, last log lines). Log lines say where each call ran: `api rc=0`, `subscription (paused)`, `subscription (no key stored ...)`, or `API REFUSED (...)` then `subscription rc=...`. Log file: `~/Library/Logs/claude-credito.log` on macOS (no prompt, no key).
3. **No key stored:** the key is a Console API key. Never ask for it in the chat and never put it on a command line: tell the user to run `claude-credito --credit-store-key` in their own terminal (hidden input; macOS Keychain, elsewhere `~/.config/claude-credito/key` mode 600). With a password manager, `CLAUDE_CREDITO_KEY_COMMAND` in `~/.config/claude-credito/config` (a command that prints the key) removes the typing.
4. **Point the script at it.** Read the script first to see how it calls claude, then take the smallest change, keeping a backup of any file you change:
   1. A setting or variable for the claude path: set it to `claude-credito` (full path for launchd or cron, which have a short PATH).
   2. A bare `claude` you should not edit: `PATH="$HOME/.local/share/claude-credito/shim:$PATH" the-script`.
   3. Otherwise replace the `claude` path in the call.
   For a tool other people also use, detect instead of requiring: `claude-credito` when it exists, else `claude`.
5. **Test** with one real call, run `claude-credito --credit-status`, and show the user the new `api rc=0` line.

## Things to know

- No streaming: output arrives when the call ends. Not for output read line by line while it runs (`--output-format stream-json` consumed live).
- A `claude -p` test started inside a Claude Code session inherits its environment and can give a false result: test with a clean one (`env -i HOME=... PATH=...`).
- With a key the API rejects, `claude -p` in text mode can exit 0 and print the error as the answer; claude-credito reads claude's error channel (transcript or json result), not the answer text or exit code.
- If the Console organization has paid credits or auto-reload on, the API does not refuse when the monthly credit ends: it uses the paid balance. Tell the user to check the Console billing page.
- `CLAUDE_CREDITO=off` in a job's environment sends that job to the subscription only.
- `claude-credito --credit-resume` ends the 24-hour pauses (for example after the credit renews); offer it when a job shows `API REFUSED` or `subscription (paused)`.
