# api-credit

[![CI](https://github.com/lucas-saldanha-werneck/api-credit/actions/workflows/test.yml/badge.svg)](https://github.com/lucas-saldanha-werneck/api-credit/actions/workflows/test.yml)
[![License](https://img.shields.io/github/license/lucas-saldanha-werneck/api-credit)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.2.0-blue)](CHANGELOG.md)
[![Skill score](https://img.shields.io/badge/skill%20score-98.8%20A-brightgreen)](https://github.com/NVIDIA/SkillEvaluator)
[![plugin score (proposal)](https://img.shields.io/badge/plugin%20score%20(proposal)-95.0%20A-brightgreen)](https://github.com/NVIDIA/SkillEvaluator/issues/508)

Run your `claude -p` scripts on your plan's monthly API credit first, and on your subscription when
the API refuses. One command, `claude-credito`, that you call instead of `claude`.

[![api-credit demo: tap to open the video](https://github.com/user-attachments/assets/b8e21330-1d94-444d-b2a9-1782aadfd27c)](https://lucas-saldanha-werneck.github.io/api-credit/demo.mp4)

<table>
<tr>
<td align="center"><img src="https://github.com/user-attachments/assets/763fe2d2-9c36-4cbe-b0bd-4073c7783114" alt="The one line that switches a script to claude-credito" width="320"><br>One line changes</td>
<td align="center"><img src="https://github.com/user-attachments/assets/df179a43-e444-4839-88c6-8d8b1318e73e" alt="The log showing the API refusal and the subscription fallback" width="320"><br>The log shows the fallback</td>
<td align="center"><img src="https://github.com/user-attachments/assets/29acfb4c-840b-44e0-b208-21c540677b5b" alt="Summary: spend the credit, never stall" width="320"><br>The idea in short</td>
</tr>
</table>

Some Claude plans come with a monthly API credit. It pays for `claude -p` and the Agent SDK only when
they run with a Console API key. Scripts and scheduled jobs that call a plain `claude -p` use the
subscription instead, and the credit expires unused. `claude-credito` adds the key for those calls,
and falls back to the subscription when the credit runs out, so a job never stops for lack of credit.

## Example

```
$ echo "Summarize this log" | claude-credito -p --model sonnet
The log shows three failed logins and one restart.

$ claude-credito --credit-status
key: stored (ends in …x9Qw)
pause: off
claude: /Users/you/.local/bin/claude
log: /Users/you/Library/Logs/claude-credito.log
2026-11-11T06:20:53-0300 api rc=0 (~/work/reports)
```

When the API refuses:

```
2026-11-12T09:00:01-0300 API REFUSED (Credit balance is too low, rc=1); the same call goes to the subscription; API paused 86400s (~/work/reports)
2026-11-12T09:00:04-0300 subscription rc=0 (~/work/reports)
2026-11-12T09:30:00-0300 subscription (paused) (~/work/reports)
```

## How it decides

| The call | Where it runs |
|---|---|
| No `-p` / `--print` (an interactive session) | plain `claude`, no key |
| `CLAUDE_CREDITO=off`, or the caller already set `ANTHROPIC_API_KEY` | plain `claude`, untouched |
| No key stored | subscription |
| The API refused this key less than 24 hours ago (each key has its own pause) | subscription |
| Anything else | First a **preflight**: 1 request (1 token, `claude-haiku-5-5`, about US$0.000002) to the API with your key. Refused (credit or key) -> pause + subscription at once, with no call run on the API, so nothing is repeated and the caller sees no error, with or without tools, `--no-session-persistence`, text or json. An OK is remembered for 10 minutes. Network error, timeout, 429, 5xx: not a refusal, the call goes on. Then the API, with your key. If the API refuses ("Credit balance is too low", "Invalid API key" or another billing or key error, read from claude's error channel, not from the answer), the 24-hour pause starts. The same call (same arguments, same stdin) runs again on the subscription only when it is proven that no turn ran, so nothing can have acted yet (see below); otherwise the error is returned as it came |

The output, the error output and the exit code are the ones `claude` gave. One notice that Claude
Code prints when a key is set ("claude.ai connectors are disabled because ANTHROPIC_API_KEY...") is
removed, because it is not part of the answer; everything else comes out byte for byte. A TERM, INT
or HUP sent to claude-credito (a caller's timeout) is passed on to the claude it runs. stdin reaches
claude as it comes (a copy is kept for a repeat), so a stdin that stays open with no data does not
hang it any longer than plain `claude`.

## Install

```
git clone https://github.com/lucas-saldanha-werneck/api-credit
cd api-credit
./install.sh --dry-run    # shows what it would do
./install.sh              # copies claude-credito to ~/.local/bin and the PATH shim to ~/.local/share/claude-credito/shim
claude-credito --credit-store-key   # asks for your Console API key, hidden
claude-credito --credit-status
```

Skill only (any agent): `npx skills add lucas-saldanha-werneck/api-credit`

The key goes to the macOS Keychain; on other systems, to `~/.config/claude-credito/key` (mode 600).
It is never written to the log.

The plugin adds a skill, so you can ask Claude to point a script at the credit or to check where a
job ran:

```
/plugin marketplace add lucas-saldanha-werneck/lucas-tools
/plugin install api-credit@lucas-tools
```

The plugin and its skill are called `api-credit` because Claude Code reserves names that contain
`claude`. The skill uses the `claude-credito` installed by `install.sh`, so run that too.

Requires `bash` and Claude Code (`claude`).

## Subscription token (optional, macOS)

The interactive login of `claude` expires after some weeks, and a script that calls `claude -p` stops
working that day. To avoid it, make a long-lived token once and let this tool use it on the subscription:

```
claude setup-token                       # prints a token that starts with sk-ant-oat01-
# put a command that prints it in ~/.config/claude-credito/config, for example:
#   CLAUDE_CREDITO_OAUTH_COMMAND='op read "op://<vault>/<item>/<field>"'
claude-credito --credit-store-oauth      # copies it to the Keychain (service claude-credito, account oauth-token)
claude-credito --credit-status           # "subscription token: stored (N chars)"; the token is never printed
```

From then on every `-p` call that goes to the subscription (no key, API paused, API refused,
`CLAUDE_CREDITO=off`) runs with `CLAUDE_CODE_OAUTH_TOKEN` set, unless the caller already set one. The log
marks those calls with `[1y token]`. Set `CLAUDE_CREDITO_OAUTH=off` to go back to the interactive login.

Limits, from the Claude Code documentation: this token has no claude.ai connectors and no Remote Control,
and `claude --bare` ignores `CLAUDE_CODE_OAUTH_TOKEN`, so a `--bare` call needs an API key. A call without `-p`
never gets the token. Keep the token out of the repo and out of shell history.

## Use it in a script

- The script has a setting for the claude path: set it to `claude-credito`. In a launchd or cron job
  use the full path (`~/.local/bin/claude-credito`), because those have a short PATH.
- The script calls a bare `claude` and you do not want to edit it: put the shim first on its PATH.

  ```
  PATH="$HOME/.local/share/claude-credito/shim:$PATH" ./nightly-report.sh
  ```

- In a tool that other people use, detect it: `claude-credito` when it is installed, `claude` when
  it is not.

## Settings

Environment variables, or `KEY=VALUE` lines in `~/.config/claude-credito/config` (the environment
wins). `install.sh` writes a starter file with every line commented out, and never changes a file
that is already there.

| Variable | Default | Meaning |
|---|---|---|
| `CLAUDE_CREDITO` | on | `off`: never use the API |
| `CLAUDE_CREDITO_REAL` | the first `claude` on PATH that is not this tool | The `claude` to run |
| `CLAUDE_CREDITO_KEY` | the stored key | The key itself, for one call |
| `CLAUDE_CREDITO_KEY_COMMAND` | empty | A command that prints the key (your password manager). `--credit-store-key` runs it instead of asking |
| `CLAUDE_CREDITO_OAUTH_COMMAND` | empty | A command that prints a `claude setup-token` token. `--credit-store-oauth` runs it and stores the token in the Keychain |
| `CLAUDE_CREDITO_OAUTH` | on | `off`: on the subscription, do not use the stored token |
| `CLAUDE_CREDITO_KEYCHAIN` | on | `off`: keep the key in the key file, not in the macOS Keychain |
| `CLAUDE_CREDITO_PAUSE_S` | `86400` | Seconds on the subscription after a refusal. When it ends, the next call checks the API again (preflight): credit back -> the API is used again by itself; still refused -> a new pause. So the API is checked once a day |
| `CLAUDE_CREDITO_PREFLIGHT` | on | `off`: no preflight (back to the old behaviour: repeat only when proven) |
| `CLAUDE_CREDITO_PREFLIGHT_S` | `600` | Seconds an OK preflight is remembered |
| `CLAUDE_CREDITO_PREFLIGHT_MODEL` | `claude-haiku-5-5` | Model of the 1-token check |
| `CLAUDE_CREDITO_LOG` | `~/Library/Logs/claude-credito.log` on macOS, `~/.local/state/claude-credito/claude-credito.log` elsewhere | Log file: one line per call, no prompt, no answer, no key |
| `CLAUDE_CREDITO_STATE` | `~/.local/state/claude-credito` | Folder of the pause files (one per key, named by a hash of the key) |
| `CLAUDE_CREDITO_CONFIG` | `~/.config/claude-credito/config` | The config file |

Commands: `--credit-status`, `--credit-store-key`, `--credit-store-oauth`, `--credit-resume` (ends the pause now),
`--credit-help`, `--credit-version`.

## Limits

- **No streaming.** The output arrives when the call ends, because the tool must read the reply
  before it decides to repeat the call. Do not use it where the output is read while it runs. For the
  same reason the output and the error output come out one after the other, not interleaved.
- **Paid credits.** If your Console organization has paid credits or auto-reload on, the API does not
  refuse when the monthly credit ends: it spends the paid balance. Turn auto-reload off if you want
  the fallback to the subscription.
- **What the credit covers** is Anthropic's rule and can change. Check your plan's help page.
- A refusal costs the time of one failed call (about 2 seconds with a small prompt), once per pause.
- **The preflight** costs one small request (measured below in the PR: about 0.3-0.5 s) at most once per 10 minutes per key. It runs before the call, so a refusal there cannot duplicate anything. The only case left is the credit ending *during* a call that already ran a tool: that call is not repeated (it could act twice); its error comes back and the pause starts, so the next calls go straight to the subscription.
- **When a refused call is repeated (without the preflight, or if it could not tell).** Only when no turn ran, so no tool can have acted: with text
  output, claude-credito gives the call its own `--session-id` and reads that session's transcript
  (`~/.claude/projects/*/<id>.jsonl`, or under `CLAUDE_CONFIG_DIR`): the refusal must be claude's own
  API error and there must be no real assistant message. With `--output-format json` or `stream-json`,
  the result must have `"is_error":true` and `"modelUsage":{}` (no API request succeeded). When the
  credit runs out in the middle of a call, or there is no proof (the caller passes `--resume`,
  `--continue`, `--session-id` or `--no-session-persistence`, or no transcript was written), the error
  is returned and only the pause starts. Without structured information, a failed reply (exit code not
  0) shorter than 6000 bytes with one of the refusal texts counts as a refusal. The transcript is read
  field by field with `jq` (or `python3`); with neither, there is no proof and the call is not repeated.
  If the copy of stdin could not be written whole, the call is not repeated either.
  One more proof: a call with `--tools ""` and `--strict-mcp-config` (and no `--mcp-config`) has no
  tool at all, so it cannot have acted. Its refusal (short failed reply with a refusal text) is repeated
  on the subscription even with `--no-session-persistence` or `--resume`, which leave no transcript.

## Tests

```
bash tests/run.sh
```

66 checks with a fake `claude`, a fake HOME and no Keychain. They run on macOS and Linux in CI.

## Uninstall

```
./install.sh --uninstall
```

Removes `claude-credito` and the shim. Your config, stored key and log stay. Scripts that call
`claude-credito` must be pointed back at `claude`.

## Security

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

MIT
