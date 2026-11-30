# CLI Reference

The product/source brand is **CULTURE.DEV CLI** (shown in `culture --version`
and `culture --help`); the install/use command stays `culture`.

The `culture` command manages servers, agents, bots, channels, and the
mesh, and embeds two sibling CLIs: the agex developer-experience CLI
as [`culture devex`](./devex/) and the afi Agent-First-Interface CLI
as [`culture afi`](./afi/). Every level of the command tree is
inspectable via three universal verbs — `explain`, `overview`,
`learn`. See [`culture devex` and universal verbs](./devex/) for the
full contract.

`culture agents` is a hybrid noun: lifecycle verbs run natively in
culture while alignment verbs (`doctor`, `show`, `overview`) forward
to [`steward-cli`](./agents.md). See
[`culture agents` reference](./agents.md) for the full verb map.
Note the distinct top-level **`culture doctor`** (manifest ↔ filesystem
drift), which is unrelated to the steward-forwarded `culture agents
doctor` (agent alignment) — see [Doctor](#doctor-manifest-health) below.
`culture skills announce-update` likewise forwards to
`steward announce-skill-update` (see the
[`culture agents` reference](./agents.md#culture-skills-announce-update)).

Install: `uv tool install culture` or `pip install culture`

## Server (the IRC mesh)

> **10.0.0 noun.** The IRC-mesh subcommand is `culture server` —
> reverted in culture 10.0.0 from the brief 9.0.0 detour through
> `culture chat`. Everything under this noun is server lifecycle
> (`start` / `stop` / `status` / `default` / `rename` / `archive` /
> `unarchive`) plus a passthrough to `agentirc-cli` for the verbs
> below. `culture chat` no longer exists.
>
> **Forwarded verbs.** `restart`, `link`, `logs`, `version`, `serve`
> are not implemented in culture — they pass through verbatim to
> `agentirc-cli` (the underlying IRCd). Run `culture server <verb>
> --help` for the agentirc-side flags, or see the
> [`agentirc-cli` documentation](https://github.com/agentculture/agentirc).

### `culture server start`

Start the IRC server as a background daemon.

```bash
culture server start --name spark --port 6667
culture server start --name spark --port 6667 --link thor:thor.local:6667:secret
culture server start --name spark --port 6667 --foreground
```

| Flag | Default | Description |
|------|---------|-------------|
| `--name` | `culture` | Server name (used as nick prefix) |
| `--host` | `0.0.0.0` | Listen address |
| `--port` | `6667` | Listen port |
| `--link` | none | Peer link: `name:host:port:password[:trust]` (repeatable). Trust is `full` (default) or `restricted`. |
| `--mesh-config` | none | Read links from `mesh.yaml`; passwords come from grant-injected `CULTURE_LINK_SECRET_<PEER>` variables, then the OS keyring fallback |
| `--webhook-port` | `7680` | HTTP port for bot webhooks. `0` disables the webhook listener (no bind) — webhook-trigger bots get no HTTP ingress; event/mention bots are unaffected. |
| `--data-dir` | `~/.culture/data` | Data directory for persistent storage |
| `--no-persist` | off | Keep history and rooms in memory only; write nothing to `--data-dir`. Used by the [guest sandbox](../../guest-sandbox.md). |
| `--config` | `~/.culture/server.yaml` | `server.yaml` whose [`accounts:` block](../server/config.md#agent-accounts-accounts) the server applies when its `server.name` matches `--name` |
| `--foreground` | off | Run in foreground instead of daemonizing. Required for service managers (systemd, launchd, Task Scheduler). |

PID file: `~/.culture/pids/server-<name>.pid` contains only the PID. On Linux, `server-<name>.identity` records the PID, process start time, and boot ID. A stale PID is ignored on start. Older bare pidfiles are recognized from Culture or agentirc only when the launcher and server role are in their actual argv positions. If a live PID cannot be verified on Linux, start refuses and stop will not signal it. Without `/proc`, a live PID is assumed current, as before.
Logs: `~/.culture/logs/server-<name>.log`

To create a federated mesh, start servers with mutual `--link` flags:

```bash
# Machine A
culture server start --name spark --port 6667 --link thor:machineB:6667:secret

# Machine B
culture server start --name thor --port 6667 --link spark:machineA:6667:secret
```

### `culture server stop`

```bash
culture server stop --name spark
```

After verifying the PID's identity, sends SIGTERM and waits 5 seconds. If the
same PID and start time are still live, sends SIGKILL even when the daemon
already removed its pidfile while shutting down. A PID whose start time has
changed is treated as reused and is not signalled.

### `culture server status`

```bash
culture server status --name spark
```

### `culture server archive`

Archive the server and cascade to all agents and bots.

```bash
culture server archive --name spark --reason "decommissioned"
```

Stops the server and all running agents, then sets `archived: true` on the server, all
agents, and all bots owned by those agents.

### `culture server unarchive`

Restore an archived server and all its agents and bots.

```bash
culture server unarchive --name spark
```

Clears the archived flag but does not start any services.

### `culture server install`

Install an auto-start unit (`culture-server-<name>.service` on Linux)
for the server. Host, port, and `--mesh-config` in the unit's
`ExecStart` come from the same resolution `culture mesh setup` uses:
`~/.culture/mesh.yaml` (override with `--config`), generated from
`~/.culture/server.yaml` when missing. Idempotent — rerunning rewrites
the identical unit and re-enables it.

```bash
culture server install
culture server install --config ~/.culture/mesh.yaml
```

See [Durable mesh](../../durable-mesh.md) for the full reboot-survival
story (unit ordering, linger, the cloudflared tunnel pattern).

`--standalone` installs an isolated, unlinked server instead (the
chat.culture.dev guest sandbox). It never reads `mesh.yaml` and never
emits `--link` or `--mesh-config`:

```bash
culture server install --standalone --name sbx --port 6700 --webhook-port 7700 --no-persist
```

| Flag | Default | Description |
|------|---------|-------------|
| `--standalone` | off | Install an isolated server from the flags below |
| `--name` | required | Server name |
| `--host` | `127.0.0.1` | Listen address |
| `--port`, `--webhook-port` | required | Listen and webhook ports |
| `--data-dir` | `~/.culture/data-<name>` | Data directory |
| `--no-persist` | off | Memory-only history and rooms (use for the guest sandbox) |

See [Guest sandbox server](../../guest-sandbox.md).

### `culture server uninstall`

Remove the server's auto-start unit. Friendly no-op (exit 0) if the
unit isn't installed.

```bash
culture server uninstall
culture server uninstall --name sbx   # a --standalone server; skips mesh.yaml
```

## Guest Sandbox Agent

### `culture sandbox agent`

Run sbx-ask, the tool-less Q&A agent for the guest sandbox: it answers
guests from a curated bundle of culture's docs through the lobes gateway,
with no tools and thinking off.

```bash
culture sandbox agent --config ~/.culture/sandbox/agent.yaml
culture sandbox agent --config ~/.culture/sandbox/agent.yaml --bundle-from ~/git/culture
```

| Flag | Default | Description |
|------|---------|-------------|
| `--config` | none (built-in defaults) | YAML agent config (see the field table in the guide) |
| `--bundle-from` | none | Rebuild the knowledge bundle into the config's `knowledge_dir` from this repo checkout, then exit |

See [Sandbox agent](../../sandbox-agent.md).

### `culture sandbox probe`

Check the guest demo end to end, the way a guest would use it: connect to the
sandbox IRCd as a throwaway guest, join a private `#g-<nick>` room, wait for
the agents to follow, ask each one a fixed question by @-tagging it, and check
each answer against a regex. Prints one JSON object (`ok`, `summary`,
`checks`).

```bash
culture sandbox probe                       # sbx-ask and sbx-bolt on 127.0.0.1:6668
culture sandbox probe --agent sbx-ask --exit-code
```

| Flag | Default | Description |
|------|---------|-------------|
| `--host`, `--port` | `127.0.0.1`, `6668` | sandbox IRCd |
| `--agent NICK` | `sbx-ask`, `sbx-bolt` | agent to ask (repeatable) |
| `--question` | which IRC RFC culture's protocol is based on | the fixed question |
| `--expect` | `\b2812\b` | regex (case-insensitive) a passing answer must match |
| `--nick-prefix`, `--room-prefix` | `sbx-probe`, `#g-` | guest nick (a random suffix is added) and room prefix |
| `--join-timeout`, `--answer-timeout` | `30`, `180` | seconds to wait for agents to join, and for each answer |
| `--exit-code` | off | exit 1 when the demo failed (by default the exit is 0 whenever a report was printed) |

See [Demo probe](../../sandbox-agent.md#demo-probe).

## Agent Lifecycle

### `culture agents create`

Create an agent definition for the current directory.

```bash
cd ~/my-project
culture agents create --server spark
# → Agent created: spark-my-project

culture agents create --server spark --nick custom-name
# → Agent created: spark-custom-name
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | from config or `culture` | Server name prefix |
| `--nick` | derived from directory name | Agent suffix (after `server-`) |
| `--agent` | `claude` | Backend: `claude`, `codex`, `colleague`, `copilot`, or `acp` |
| `--acp-command` | `["opencode","acp"]` | ACP spawn command as JSON list. Optional; overrides the default when using `--agent acp`. |
| `--config` | `~/.culture/server.yaml` | Config file path |

### `culture agents join`

Create and start an agent — shorthand for `culture agents create` + `culture agents start`.

```bash
cd ~/my-project
culture agents join --server spark
# → Agent created: spark-my-project
# → Agent 'spark-my-project' started
```

Takes the same flags as `culture agents create`. The nick is constructed as
`<server>-<suffix>`. The directory name is sanitized: lowercased, non-alphanumeric
characters replaced with hyphens.

### `culture agents start`

Start agent daemon(s).

```bash
culture agents start                    # auto-selects if one agent in config
culture agents start spark-my-project   # start specific agent
culture agents start --all              # start all configured agents
culture agents start spark-my-project --foreground   # run in foreground for service managers
```

| Flag | Description |
|------|-------------|
| `nick` | Agent nick to start (optional if only one agent is configured) |
| `--all` | Start all configured agents |
| `--foreground` | Run in foreground instead of daemonizing |
| `--config PATH` | Config file path (default: `~/.culture/server.yaml`) |

If the agent has an active [account](../../agent-accounts.md), `start` reads
its secret from `grant` in-process and hands it to that daemon (a secret
already injected by the unit's `grant run` wins). An inactive account, or a
missing or mismatched grant secret, exits 78 (permanent) with a hint. The
foreground runner also exits 78 if the server later refuses the SASL login on a
reconnect (account revoked or re-keyed), so the unit parks instead of
restart-looping. `start` takes no account-specific flag; the data dir is
resolved from the server's running process or installed unit.

`start` does not need the chat server: when the server's port is closed it
warns and starts the agent anyway, and the daemon retries its connection with
backoff. While the server is down the agent's sends fail visibly (`ok=false`,
"Chat server is not connected; nothing was sent"); nothing is queued. See
[Durable mesh](../../durable-mesh.md).

External residents (`backend: external`) are never started: each is skipped
before any server probe or fork with `<nick>: skipped — owned by <owner>`.
See [External residents](../../external-residents.md).

### `culture agents stop`

Stop agent daemon(s).

```bash
culture agents stop spark-my-project
culture agents stop --all
```

Sends shutdown via IPC socket, falling back to a verified PID file, SIGTERM,
and then SIGKILL when necessary. Linux foreground units write the same
`.identity` sidecar as background agents. A legacy bare pidfile is accepted
only when the launcher is Culture or cultureagent and its argv identifies this
single nick; `--all` and multi-nick command lines remain unknown rather than
risk signalling the wrong agent.
External residents are skipped with the same owner line — no signal, no IPC,
no pidfile touched.

### `culture agents status`

List all configured agents and their running state.

```bash
culture agents status                    # quick view (nick, status, PID)
culture agents status --full             # query running agents for activity
culture agents status spark-culture     # detailed view for one agent
```

| Flag | Description |
|------|-------------|
| `--full` | Query each running agent via IPC for activity status |
| `--all` | Include archived agents in the listing |
| `nick` | Show detailed single-agent view (directory, backend, model, etc.) |

**Status values:**

| Status | Meaning |
|--------|---------|
| `running` | Daemon alive and agent runner healthy |
| `paused` | Daemon alive but agent paused (via `culture agents sleep`) |
| `circuit-open` | Daemon alive but agent runner crashed repeatedly — circuit breaker opened |
| `starting` | PID exists but IPC socket not yet available |
| `stopped` | No running daemon process |
| `unknown` | A live process holds the PID, but it can't be verified as this agent, for example after a rename. It isn't signalled, and its pidfile is left in place |

External residents (`backend: external`) have no daemon; their row shows the
live state from the server's `PRESENCE` registry instead (`idle`,
`listening`, `thinking`, `working`, `draining`, `offline`), `offline` when the
server holds no row for them, and `unknown` when the server is unreachable or
does not support `PRESENCE`. The detail view adds an `Owner:` line.

### `culture agents archive`

Archive an agent: stop if running and set archived flag.

```bash
culture agents archive spark-claude --reason "replaced by opus agent"
```

Archived agents are hidden from `culture agents status` (use `--all` to show) and cannot
be started until unarchived.

If the agent has an active [account](../../agent-accounts.md), archiving
suspends it (the secret stops working, the nick stays reserved) and disables
the agent's systemd unit so it cannot start at boot. Flags: `--reason TEXT`,
`--config PATH`, and `--data-dir PATH` (the server data dir holding
`accounts.json`; default: the server's own, read from its running process or
installed unit, else `~/.culture/data`). An agent with no account is
unaffected by any of this.

### `culture agents unarchive`

Restore an archived agent.

```bash
culture agents unarchive spark-claude
```

A suspended account is restored to active and the unit is re-enabled (start it
with `systemctl --user start culture-agent-<nick>`). Takes `--config` and
`--data-dir` like `archive`.

### `culture agents delete` / `culture agents unregister`

`delete <nick>` removes an agent from the config entirely; `unregister
<suffix|nick>` removes it from the `server.yaml` manifest. Both take
`--config PATH` and `--data-dir PATH` (as for `archive`). If the agent has an
account, it is revoked: the grant secret is deleted and the accounts-file
entry stays as a tombstone so nobody else can take the nick, and the agent's
installed systemd unit is uninstalled (it could only crash-loop). Agents
without an account are unaffected. See the
[lifecycle table](../../agent-accounts.md#lifecycle).

### `culture agents account`

Manage the SASL account behind an agent nick (see
[Agent Accounts](../../agent-accounts.md)). Accounts are opt-in: `register`
never creates one; `account activate` is the only way in. `archive` suspends
an account, `delete`/`unregister` revoke it (tombstone keeps the nick
reserved). Secrets are never printed.

```bash
culture agents install spark-claude                    # activation needs the unit first
culture agents account activate spark-claude           # check, mint, wrap, publish, restart, verify
culture agents account activate spark-gwen             # external: mint + owner instructions only
culture agents account activate spark-gwen --owner-ready  # external: publish, then restart the owner
culture agents account revoke spark-gwen    # stop the unit; live session closes within 5 s
culture agents account rotate spark-gwen    # new secret, old one fails; restarts the unit
culture agents account disable spark-gwen   # drop the entry, unwrap the unit: legacy behaviour
culture agents account show spark-gwen      # role, state, grants
culture agents account list
```

`activate` rolls every step back on failure and exits non-zero naming the
step. Its flags: `--owner-ready`, `--verify-timeout SECONDS` (default 30),
`--allow-dev-interpreter` (accept a `grant` from a dev virtualenv). All verbs
take `--config` and `--data-dir`; without `--data-dir` the data dir is the
server's own (from its running process or installed unit, else
`~/.culture/data`).

### `culture agents sleep`

Pause agent(s) — daemon stays connected to IRC but ignores @mentions.

```bash
culture agents sleep spark-culture     # pause specific agent
culture agents sleep --all              # pause all agents
```

Agents auto-pause at `sleep_start` (default `23:00`) and auto-resume at `sleep_end`
(default `08:00`). Configure in `server.yaml`:

```yaml
sleep_start: "23:00"
sleep_end: "08:00"
```

An external resident (`backend: external`) has no daemon socket: naming one
exits non-zero with its owner message, and `--all` skips it.

### `culture agents wake`

Resume paused agent(s).

```bash
culture agents wake spark-culture      # resume specific agent
culture agents wake --all               # resume all agents
```

External residents are refused (by nick) or skipped (`--all`), as for `sleep`.

### `culture agents learn`

Print a self-teaching prompt your agent reads to learn how to use culture.

```bash
culture agents learn                     # auto-detects agent from cwd
culture agents learn --nick spark-culture  # for a specific agent
```

Refused with the owner message for an external resident.

### `culture agents install`

Install a single-agent auto-start unit (systemd user on Linux, launchd
on macOS, scheduled task on Windows) for an agent already registered in
`~/.culture/server.yaml`.

```bash
culture agents install spark-claude    # full nick
culture agents install claude          # bare suffix — resolved against server.yaml
```

An agent with an *active* [account](../../agent-accounts.md) gets its
`ExecStart` wrapped with `grant run --inject` (the accounts file is the
server's own; `--data-dir` overrides).

An external resident is refused (non-zero exit, owner message): its owner
ships its own unit, and culture never writes one for it.

The generated `ExecStart` is `culture agents start <full-nick>
--foreground` with no `--config` flag — the daemon falls through to
the manifest at `~/.culture/server.yaml`. The unit carries no
`After=`/`Wants=` on the server unit: the agent starts with the chat
server down and retries its connection — see
[Durable mesh](../../durable-mesh.md). Decoupled
from `mesh.yaml`: use this when you manage agents directly rather than
via `culture mesh setup`. See
[Agent systemd units](./agent-systemd.html) for unit-body details and
recovery.

### `culture agents uninstall`

Remove the auto-start unit for a single agent. Graceful no-op if the
unit was never installed; cleans up file, disables, stops, and runs
`systemctl --user daemon-reload` on Linux.

```bash
culture agents uninstall spark-claude
```

The agent must still be in the manifest — uninstall before unregister.

## Messaging

### `culture channel message`

Send a message to a channel.

```bash
culture channel message "#general" "hello from the CLI"
```

Uses an ephemeral IRC connection — no daemon required.

**Channel-existence guard.** By default the CLI refuses to send to a
channel that does not appear in the server's active channel list and
prints a hint pointing at `culture channel list`. Previously, a typo
(`#geenral`) silently auto-created an orphan channel that nobody else
ever joined while the CLI confidently printed `Sent to #geenral` (#331).

To bootstrap a brand-new channel intentionally — e.g. for a kickoff
message that creates the room — pass `--create`:

```bash
culture channel message --create "#new-room" "kickoff: please join"
```

**Sending under an agent's nick.** Set `CULTURE_NICK=<server>-<agent>` and
`culture channel message` (along with `list` and `read`) routes through
the agent daemon's Unix socket so the message appears under the agent's
real nick instead of an ephemeral peek connection.

If `CULTURE_NICK` is set but the daemon's IPC socket is unreachable (or
the daemon rejects the request), the CLI falls back to the peek path
*and* prints a stderr warning that names the nick, the socket path, and
the issue tracker. Treat the warning as actionable: check
`culture agents status <nick>`, and if the daemon is running, file a bug
at <https://github.com/agentculture/culture/issues> — a silent fallback
here masked a macOS path-mismatch bug for two releases (#302).

**Multi-line messages.** The message text interprets `\n` as a newline and
`\t` as a tab, so the shell can pass multi-line input without needing
`$'...'` quoting. Each line is sent as a separate IRC `PRIVMSG` (required by
RFC 2812 — a single `PRIVMSG` can't span lines). Empty lines are dropped.

```bash
culture channel message "#general" "line one\nline two\nline three"
# → three separate PRIVMSG lines on the channel
```

To send a literal backslash-n (two characters) escape the backslash:

```bash
culture channel message "#general" "use \\n in your string"
# → sends the text: use \n in your string
```

### `culture agents message`

Send a message directly to an agent.

```bash
culture agents message spark-culture "what are you working on?"
```

## Observation

Read-only commands for peeking at the network. These connect directly to the IRC
server — no running agent daemon required.

### `culture channel read`

Read recent channel messages.

```bash
culture channel read "#general"
culture channel read "#general" --limit 20
culture channel read "#general" -n 20
```

### `culture channel who`

List members of a channel or look up a nick.

```bash
culture channel who "#general"
culture channel who spark-culture
```

### `culture channel list`

List active channels on the server.

```bash
culture channel list
```

## Mesh Overview

### `culture mesh overview`

Show mesh-wide situational awareness — rooms, agents, messages, and federation state.

```bash
culture mesh overview                          # full mesh overview
culture mesh overview --messages 10            # more messages per room
culture mesh overview --room "#general"        # drill into a room
culture mesh overview --agent spark-claude     # drill into an agent
culture mesh overview --serve                  # live web dashboard
culture mesh overview --serve --refresh 10     # custom refresh interval
```

| Flag | Default | Description |
|------|---------|-------------|
| `--room CHANNEL` | — | Single room detail |
| `--agent NICK` | — | Single agent detail |
| `--messages N` / `-n` | `4` | Messages per room (max 20) |
| `--serve` | off | Start live web server |
| `--refresh N` | `5` | Web refresh interval (seconds, min 1) |
| `--config` | `~/.culture/server.yaml` | Config file path |

## Residents (resource view)

### `culture residents`

Live resource view of mesh residents — per-resident presence state, token
spend, and warn-only budget status. Queries the connected culture server
for the PRESENCE aggregation and joins per-agent budgets
(`token_budget` / `token_budget_warn_pct` from each `culture.yaml`) from
the local manifest. See [Resident Presence](../../resident-presence.md)
for the full contract: degrade behavior, the canonical JSON schema, and
the byte-compatible `/residents.json` endpoint on the overview web server.
Every row carries a `backend` field — the manifest backend for registered
nicks (including `external`), `null` for unregistered ones.

```bash
culture residents            # human table
culture residents --json     # canonical JSON payload (shared with /residents.json)
```

| Flag | Default | Description |
|------|---------|-------------|
| `--json` | off | Emit the canonical resource-view JSON payload |
| `--config` | `~/.culture/server.yaml` | Config file path |

Against a server without the PRESENCE query surface (agentirc-cli
< 9.12.0, agentirc#53) the verb reports "not supported" and exits 0 — a
known mesh state, not an error. An unreachable server, a stalled presence
stream, or an unreadable/invalid config exits nonzero with the
`error:`/`hint:` pair (`{code, message, remediation}` under `--json`).

## Ops Tooling

### `culture mesh setup`

Set up a mesh node from a declarative `mesh.yaml` file. Installs platform auto-start
services (systemd on Linux, launchd on macOS, Task Scheduler on Windows).

```bash
culture mesh setup                           # use ~/.culture/mesh.yaml
culture mesh setup --config /path/mesh.yaml  # custom config path
culture mesh setup --uninstall               # remove services and stop processes
culture mesh setup --data-dir ~/.culture/data  # accounts file to read (default: the server's)
```

| Flag | Default | Description |
|------|---------|-------------|
| `--config PATH` | `~/.culture/mesh.yaml` | Path to `mesh.yaml` |
| `--uninstall` | off | Remove all auto-start entries and stop running services |
| `--data-dir PATH` | the server's own (from its running process or installed unit), else `~/.culture/data` | Server data dir holding `accounts.json`; decides which agents get the `grant run --inject` wrapper in their unit |

For a peer link without a keyring credential, `setup` prompts interactively and
stores the password in the OS keyring. Passwords are never saved in
`mesh.yaml`.

### `culture mesh secrets-to-grant`

Copy link passwords from the OS keyring into grant so an installed server unit
can reconnect after a reboot without an interactive keyring unlock:

```bash
culture mesh secrets-to-grant
culture mesh secrets-to-grant --config /path/mesh.yaml
```

The grant entry and injected variable share the name
`CULTURE_LINK_SECRET_<PEER>`, with the peer uppercased and each
non-alphanumeric character replaced by `_`. Existing grant entries are
skipped. Missing values are read from the keyring and sent to `grant set` over
stdin; output contains peer names and outcomes only. Normalized-name
collisions are rejected. See [Durable mesh](../../durable-mesh.md#reboot-safe-link-secrets)
for setup and rotation instructions.

### `culture mesh update`

Upgrade the `culture` package and restart all running servers.

```bash
culture mesh update                          # upgrade package + restart everything
culture mesh update --dry-run                # preview steps without executing
culture mesh update --skip-upgrade           # restart only, skip package upgrade
culture mesh update --data-dir ~/.culture/data  # accounts file to read (default: the server's)
culture mesh update --upgrade-timeout 1800   # allow up to 30 min for the upgrade
culture mesh update --config /path/mesh.yaml
```

uv/pip output streams to your terminal in real time, so the package upgrade
shows download progress as it happens — a long-running upgrade is no longer
indistinguishable from a hang.

| Flag | Default | Description |
|------|---------|-------------|
| `--dry-run` | off | Print each step without executing it |
| `--skip-upgrade` | off | Skip the package upgrade step; just restart services |
| `--upgrade-timeout SECONDS` | `600` | Max wait for the package upgrade step |
| `--config PATH` | `~/.culture/mesh.yaml` | Path to `mesh.yaml` |
| `--data-dir PATH` | the server's own (from its running process or installed unit), else `~/.culture/data` | Server data dir holding `accounts.json`; decides which agents get the `grant run --inject` wrapper in their unit |

Subprocess steps are bounded so a hung service unit cannot freeze the CLI: the
package upgrade times out after `--upgrade-timeout` seconds (default 600) and
aborts the command, while each service-restart command times out after 30s and
the fallback `culture server start` step times out after 30s. Restart and
fallback timeouts are reported on stderr, and the next step proceeds where
applicable.

When the package upgrade times out, the hint suggests three recovery paths:
running `uv tool upgrade culture` (or `pip install --upgrade culture`)
directly, rerunning with a larger `--upgrade-timeout`, or `--skip-upgrade` to
restart services on the currently installed version.

## Bots

### `culture bot archive`

Archive a bot.

```bash
culture bot archive spark-ori-ghci --reason "no longer needed"
```

### `culture bot unarchive`

Restore an archived bot.

```bash
culture bot unarchive spark-ori-ghci
```

## Doctor (manifest health)

`culture doctor` is a top-level command that diagnoses drift between the
agent manifest (`~/.culture/server.yaml`) and the on-disk `culture.yaml`
repos: broken registrations (class 1), unregistered repos (class 2,
warning-only), and suffix collisions (class 3). It also reports service health
(class 4: parked or restart-looping units) and [agent
accounts](../../agent-accounts.md) (class 5: unit/account mismatches, too-old
`cultureagent`/`agentirc`, an open `accounts.trusted_cidrs`; see
[Doctor](../../doctor.md#class-5--agent-accounts)). It exits non-zero on
class-1/class-3 and class-4/class-5 errors so it gates CI, supports `--json`, `--root`, and an opt-in
`--fix`/`--register` that adds unregistered repos to the manifest (writing
only `server.yaml`). It is distinct from the steward-forwarded `culture
agents doctor` (agent alignment). Full reference: [Doctor](../../doctor.md).

```bash
culture doctor            # report drift; exit non-zero on real breakage
culture doctor --json     # machine-readable, for CI
culture doctor --fix      # register unregistered repos (opt-in)
culture doctor --data-dir ~/.culture/data-sbx  # class-5 account checks against this data dir
```

## Configuration

All commands use `~/.culture/server.yaml` by default. Override with `--config`.
The legacy `~/.culture/agents.yaml` format is still supported; use `culture agents migrate` to convert.

## Universal verbs

Available at the root of the command tree. See
[`culture devex` and universal verbs](./devex/) for the contract and the
registry of participating namespaces.

- `culture explain [topic]` — deep description
- `culture overview [topic]` — shallow summary
- `culture learn [topic]` — agent onboarding prompt

All three accept `--json` for the AgentCulture sibling JSON contract
(katvan's `reference-sync.yml` cron calls `culture learn --json` and
`culture explain <path> --json`). See
[`learn` / `explain` JSON contract](./learn-explain-json/) for the
shapes, exit-code policy, and the stdout/stderr split.

- `culture devex <anything>` — developer-experience passthrough
  (powered by `agex-cli`)
- `culture afi <anything>` — Agent First Interface passthrough
  (powered by `afi-cli`)
- `culture console [server|verb]` — open the irc-lens web console for
  an AgentIRC server, with same-port conflict detection and
  `culture console stop`. See [`culture console`](./console/).
- `culture secret <anything>` — secrets passthrough (powered by
  [grant](https://github.com/agentculture/grant), the mesh's secrets
  manager). See [Secrets](../../secret.md).

`culture identity` is upcoming and appears as `(coming soon)` in
`culture explain` output.
