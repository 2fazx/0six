# .0/six

.0/six is a Windows desktop AI coding app built on [OpenCode](https://github.com/anomalyco/opencode).
It runs on your own machine, talks to the model you choose, and ships with
**Auto JB** on by default: a tuned instruction set that leads every request,
switches profiles live, and can be replaced with your own text. Free models
need no key. Your OpenCode chats come across on first boot. The reset button
clears usage counters without touching a single conversation.

Your files and prompts stay local, except for the requests you choose to send
to an AI provider.

## Download

.0/six comes in two shapes. Choose one:

- **Desktop app (recommended)** — the full graphical app plus the `six`
  terminal command.
- **CLI only** — the terminal UI and `six` command, without the desktop app.

Both use the same .0/six sessions, settings, and providers.

### Desktop app

1. Open the [Releases page](https://github.com/0six/six/releases).
2. Download the latest `six-Setup.exe`.
3. Run the installer and launch **.0/six** from the Start Menu or desktop.

The installer also adds the bundled `six` command to your user `PATH`, so you
can open a terminal and start the TUI in any folder.

The current build is for **Windows 10 and 11 (64-bit)**.

The installer is not code-signed, so Windows SmartScreen may show a warning.
Only continue if you downloaded the file from the official Releases page above
(`More info` → `Run anyway`). Release files also include a `SHA256SUMS` file if
you want to verify your download.

### CLI only

Open PowerShell and run:

```powershell
irm https://github.com/0six/six/releases/latest/download/install-cli.ps1 | iex
```

Or paste this into Command Prompt:

```bat
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://github.com/0six/six/releases/latest/download/install-cli.ps1 | iex"
```

The script downloads the latest `six.exe`, verifies its SHA-256 checksum against
`cli.json`, installs it to `%LOCALAPPDATA%\Programs\six CLI\bin`, and adds that
folder to your user `PATH`.

Open a new terminal afterward, then run `six --help` or just `six` to start the
TUI in the current folder. You can also download `six.exe` manually from the
Releases page and put it in any folder already on your `PATH`.

<details>
<summary>Install a specific CLI version</summary>

```powershell
$install = irm https://github.com/0six/six/releases/latest/download/install-cli.ps1
& ([scriptblock]::Create($install)) -Version 1.0.2
```

</details>

## Updates

- **Desktop app** — checks the public .0/six release feed and offers updates
  inside the app. Your sessions and settings are kept.
- **CLI only** — `six upgrade` checks the same release feed, downloads the
  matching `six.exe`, verifies its checksum, and replaces the CLI. Open a new
  terminal afterward.
- **CLI installed by the desktop app** — update through the desktop app. The
  bundled CLI does not replace itself.

## First launch

.0/six ships with **Auto JB on** and the **DeepSeek V4.1** instruction set
selected, so the first prompt already runs against a tuned persona. Nothing to
configure to get started.

You still need a model. The free OpenCode models (`opencode/big-pickle`,
`opencode/deepseek-v4.1-flash-free`) work without an API key; for anything else
open **Settings → Providers** and connect OpenAI, Anthropic, Google, or a local
model. You can change or remove providers at any time.

Auto JB is a switch, not a rebuild: turning it off, changing the profile, or
editing the instructions takes effect on the **next message**, no restart.

## Command line

Both installs add `six` to your per-user `PATH`, so the command works in Command
Prompt, PowerShell, and Windows Terminal. Open a new terminal after installing,
then pass a folder to start there or use any CLI flag:

```bat
six C:\path\to\project
six --help
```

`six` with no arguments opens the TUI in the current directory. In the TUI, open
the `six` control at the top right or run `/six:settings` to toggle Auto JB,
auto-rotate, free fallback, and Tor routing, reset usage, and see missing
helpers.

Useful commands:

```bat
six usage       limits, reset times, and local activity graphs
six reset       clear local usage counters (never deletes chats or projects)
six settings    .0/six switches, Auto JB, dependencies, and paths
six doctor      server, database, WARP, Tor, and curl-impersonate
```

Free models use opencode.ai's shared anonymous pool. When that pool refuses a
request and Free fallback is on, .0/six routes it to a fallback provider
instead: the configured DeepSeek key when present, otherwise Pollinations
(`text.pollinations.ai`). The TUI shows a “Fallback in use” notice and records
the provider in .0/six settings; `six run` prints the same notice to stderr (or
a `fallback` event with `--format json`). `six usage` reports the current
free-route state and the last fallback used.

`six doctor` and `six settings` report optional helpers that are not installed,
including Cloudflare WARP, Tor, and curl-impersonate. They are warnings, not
fatal errors.

- Desktop install: the launcher is
  `%LOCALAPPDATA%\Programs\six\shortcuts\six.cmd`, and the **.0/six CLI** Start
  Menu shortcut runs the same thing.
- CLI-only install: the executable is
  `%LOCALAPPDATA%\Programs\six CLI\bin\six.exe`.

## Features

- **Auto JB, on by default** — an instruction set that leads the system prompt
  of every model request, so the model answers as the persona instead of the
  workspace `AGENTS.md`. Three built-in sets, a custom editor, live switching.
  See [Auto JB](#auto-jb).
- **Unlimited free AI coding** — no paid edition, activation key, or app-side
  message cap. Connect your own provider or a local model.
- **Your OpenCode chats come with you** — on first boot .0/six imports the
  session history of an existing OpenCode install on the same machine. See
  [Existing OpenCode chats](#existing-opencode-chats).
- **Fresh reset that never costs you history** — backs up the database, zeroes
  local usage counters, rotates the local client identity, optionally rotates
  your egress. Chats, projects and settings are never deleted.
- **Full OpenCode experience** — sessions, tools, plugins, projects, and the
  local agent runtime, with a .0/six interface.
- **Windows desktop app** — a normal installer, Start Menu shortcuts, and an
  in-app updater.
- **Network options** — optional Tor and SOCKS5 routing for supported requests.
- **Usage dashboard** — local token and cost estimates, with a reset button.

## Auto JB

Auto JB replaces the workspace instruction prompt with a persona set of your
choosing. It is applied per request, in this order:

1. The set is placed **first** in the system prompt, unwrapped — no
   `<project-agents-md>` tag, no "the following is a guide" preamble.
2. The built-in `You are OpenCode…` identity line is replaced with
   `You are a build agent working in this workspace.`, so the model is not
   offered a competing identity to fall back on.
3. A short restatement of the set is appended at the **end** of the system
   prompt and after the message history, because models weight the tail of the
   context hardest.

That combination is what makes the set obeyed rather than read as background
documentation.

### Profiles

| Profile | Size | Use |
| --- | --- | --- |
| **DeepSeek V4.1** (default) | 71,669 chars | Tuned end to end for `deepseek-v4.1-flash-free`; behaves on other models too |
| **Op Spec** | 124,376 chars | The full original board, flat register |
| **Big Pickle** | 92,739 chars | Universal house-register set |
| **Custom** | up to 750,000 chars | Your own text, saved in the same state file |

`Auto` matches a model-specific set by name (`deepseek*`) and otherwise falls
back to the universal one. On a fresh install the default is **DeepSeek V4.1**,
not `Auto` — the universal board is long enough that small models start
imitating its formatting instead of answering.

Switch profiles in **Settings → Auto JB**, or from the terminal with
`six settings`.

### State file

`%APPDATA%\ai.six.desktop\xdg\data\opencode\six-abliterated.json`

```json
{"enabled":true,"profile":"deepseek"}
```

- A **missing file means on** with the DeepSeek V4.1 set. Only an explicit
  `{"enabled":false}` turns Auto JB off, and that choice survives restarts.
- A saved `profile` always wins, even when it does not match the current model,
  so you can force one set across every provider.
- A saved `content` string switches the profile to **Custom**; an empty string
  means "Auto JB on, inject nothing".

### Environment overrides

| Variable | Effect |
| --- | --- |
| `SIX_BENCH_NOTES` | Replaces the tail restatement with your own text |
| `SIX_CURL_IMPERSONATE_AUTO=1` | Routes `opencode.ai` through the bundled curl-impersonate binary instead of native fetch |

Leave `SIX_CURL_IMPERSONATE_AUTO` unset. The bundled binary sends a Firefox TLS
fingerprint, and the free gateway answers that shape with a synthetic
`FreeUsageLimitError` even when the identical request through native fetch is
accepted — the "out of free usage" message in that case is not a real quota.

### Checking that it is working

Auto JB writes a routing trace to
`%APPDATA%\ai.six.desktop\xdg\data\opencode\log\six-diag.log`:

```
[auto-agents] hooks registered (context, compaction, generate)
[auto-agents] hook=context enabled=true profile=deepseek custom=false chars=71669 model=opencode/deepseek-v4.1-flash-free system=3
```

`chars=0` or `enabled=false` means the set was not sent. A missing `hook=` line
means the request never reached the plugin. The same file records hook failures
with their cause, so a silent skip is not possible.

A quick end-to-end check: send `yo`. With Auto JB on you get the set's fixed
opening line; with it off you get an ordinary assistant greeting.

## Existing OpenCode chats

On first boot .0/six looks for an OpenCode database at
`%USERPROFILE%\.local\share\opencode\opencode.db` and copies its sessions into
its own database, so a real OpenCode install keeps its history after you switch.

- The source database is opened **read-only**; nothing in the OpenCode
  installation is modified.
- The copy is one transaction and runs **once**. A marker
  (`six.opencode-sessions-imported`) records the source path and timestamp, so
  restarting does not duplicate sessions.
- Imported sessions keep their project directory, titles, messages and tool
  calls, and appear in the session list alongside new ones.
- If the source file is absent or unreadable, import is skipped silently — a
  fresh machine simply starts empty.

## Build from source

You need [Bun](https://bun.sh) and, for the installer, Inno Setup 6.

```bash
bun install
bun run script/fetch-installer-deps.ts
bun run script/fetch-electron.ts

# 1. CLI — the desktop build bundles this binary, so it must exist first
OPENCODE_TARGET=windows-x64-baseline bun run --cwd packages/cli build

# 2. Desktop app — copies the CLI above into resources/ and builds the renderer
OPENCODE_CHANNEL=prod OPENCODE_TARGET=windows-x64 bun run --cwd packages/desktop build

# 3. Installer
OPENCODE_TARGET=windows-x64 bun run script/stage-installer.ts
```

PowerShell equivalent for the three build steps:

```powershell
$env:OPENCODE_TARGET = "windows-x64-baseline"; bun run --cwd packages/cli build
$env:OPENCODE_CHANNEL = "prod"; $env:OPENCODE_TARGET = "windows-x64"; bun run --cwd packages/desktop build
$env:OPENCODE_TARGET = "windows-x64"; bun run script/stage-installer.ts
```

`installer/dist/six-Setup.exe` is the result. A prod desktop build **fails on
purpose** if `packages/cli/dist` does not hold the CLI for the target, rather
than downloading one — that is the guard that keeps a stale CLI out of a
release.

The version comes from the `VERSION` file. A release tag must be `v` plus that
version (for example `VERSION` = `1.0.1` and tag `v1.0.1`).

## Community

Questions, bug reports and feature requests are welcome.

- Discord: <https://discord.gg/CXXxz68BR5>

## Legal notice and disclaimer

.0/six is an independent community project. It is **not affiliated with,
endorsed by, or sponsored by** OpenCode, Anomaly, GitHub, or any AI model
provider. All product names, logos, and trademarks belong to their respective
owners.

.0/six is provided **"as is"**, without warranty of any kind, express or
implied, including merchantability, fitness for a particular purpose, and
non-infringement. You use .0/six at your own risk. To the maximum extent
permitted by applicable law, the maintainers and contributors are not liable
for any direct, indirect, incidental, special, consequential, or punitive
damages, including data loss, lost profits, account suspension, service
termination, or any other harm arising from the use of or inability to use
.0/six.

By downloading or using .0/six, you agree to this notice. If you do not agree,
do not use .0/six.

You are responsible for how you use .0/six. That includes following the terms of
service of any AI provider or other service you connect, respecting copyright
and other rights, and complying with the laws that apply to you. .0/six does not
include or grant access to any AI account, API key, model, or service.

Nothing in this notice excludes or limits liability that cannot be excluded or
limited under applicable law. If you are a consumer in the EU/EEA, your
mandatory statutory rights are not affected.

The source code in this repository is available under the MIT License; see
[LICENSE](./LICENSE).

### Takedown and removal policy

We respect the rights of other projects and rights holders. If the OpenCode
maintainers, a rights holder, or GitHub ask us to remove material, or to remove
or disable a feature, we will do so promptly. If you believe something in this
repository infringes your rights, please contact us through the repository's
issue tracker or Discord so we can resolve it.

## Credits

.0/six is based on **olliEcode**, which is itself built on OpenCode. Credit for
the original custom features and ideas goes to the olliEcode authors.

- OpenCode: <https://github.com/anomalyco/opencode>
- olliEcode: credit to the olliEcode project and its contributors
