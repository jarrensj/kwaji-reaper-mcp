# Hardened local setup (macOS Apple Silicon)

This fork is maintained for **hardened local builds** of `reaper-mcp`: clone a pinned commit, build it yourself, keep telemetry and update checks off, and review every upstream change before it lands on the machine that talks to REAPER.

The steps below are for **macOS on Apple Silicon**, **REAPER 7 Universal**, and the **Claude Code CLI**. Command names and paths were checked against this repository (`setup`, `init`, `doctor`, `pnpm build`, `~/.claude/settings.json`, REAPER's web interface on port `8099`).

Do **not** use `./scripts/install.sh` for this path. It runs dependency lifecycle scripts and pre-approves every REAPER tool in Claude Code.

## What you need

| | |
|---|---|
| Mac | Apple Silicon |
| REAPER | 7 Universal build from [reaper.fm](https://www.reaper.fm/). Start it once, then quit it, so `~/Library/Application Support/REAPER/reaper.ini` exists |
| Claude Code | CLI on your `PATH` (`claude`). Install it **before** `init` |
| Node.js | 20 or newer, Apple Silicon build |
| pnpm | The version in `package.json` (`pnpm@10.28.1`). `corepack enable && corepack prepare pnpm@10.28.1 --activate` |
| Git | To clone this fork and, later, to add the upstream remote |

SWS Extensions are optional. Python is only needed if you later choose to install the audio sidecar.

## 1. Safe local clone and build

Pin to the audited commit `999fb83` (`v0.122.1`). Confirm the SHA after checkout; do not build whatever `main` happens to be that day.

```bash
git clone https://github.com/jarrensj/kwaji-reaper-mcp.git
cd kwaji-reaper-mcp
git checkout --detach 999fb83
git rev-parse HEAD
# 999fb83ea78d1de2aba2f1204a610060097db26e
```

`v0.122.1` is the annotated tag for that commit on upstream (`mthines/reaper-mcp`). After you add the `upstream` remote (see [Safe upstream updates](#5-safe-upstream-updates)), `git rev-parse v0.122.1^{commit}` should print the same SHA.

Install exactly the lockfile, and skip lifecycle scripts (`prepare` / husky, and any dependency `install` scripts):

```bash
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
```

`pnpm build` runs `nx build reaper-mcp-server`. Nx also builds the projects that target depends on, including the bridge status page. You should end up with:

- `dist/apps/reaper-mcp-server/main.js` — the CLI and MCP server
- `dist/apps/bridge-ui/mcp_bridge.html` — the status page `setup` copies into REAPER

`--ignore-scripts` is enough for this build: Nx, esbuild, and Vite run from the installed packages. There is no `reaper-mcp` binary on your `PATH` unless you link one yourself, so the commands below call the built file with `node`.

Optional check:

```bash
node dist/apps/reaper-mcp-server/main.js --help
```

## 2. Run `setup`, `init`, and `doctor` with telemetry and update checks off

Two environment variables stay off for every CLI invocation **and** for the MCP server Claude Code starts later:

| Variable | Effect |
|---|---|
| `REAPER_MCP_TELEMETRY=0` | CLI and MCP server send no usage telemetry. Set this **before** `setup` / `init` so the first-run telemetry notice is skipped and no opt-out event is sent |
| `REAPER_MCP_UPDATE_CHECK=0` | Stops the once-a-day check for a newer release. A git clone already skips that check; keep the variable set anyway so a later npm-style path cannot turn it back on |

Quit REAPER before `setup`. `setup` edits `reaper.ini` to enable the web interface, and REAPER rewrites that file when it exits.

From the clone root:

```bash
export REAPER_MCP_TELEMETRY=0
export REAPER_MCP_UPDATE_CHECK=0

# Install the Lua bridge, JSFX meters, and status page. --no-init so init is a separate, visible step.
node dist/apps/reaper-mcp-server/main.js setup --no-init
```

If `setup` asks to install the Python sidecar, answer **no** (see [Skip `setup-sidecar`](#skip-setup-sidecar-unless-you-need-audio-analysis)).

Link the mix skills and knowledge `doctor` expects from a clone, then connect Claude Code only:

```bash
./scripts/sync-symlinks.sh

node dist/apps/reaper-mcp-server/main.js init --harness claude
```

From a clone, `init` writes:

- the REAPER tool allow-list into `~/.claude/settings.json` (every `mcp__reaper__*` tool — trim this next)
- a `.mcp.json` in the clone that runs `node <clone>/dist/apps/reaper-mcp-server/main.js serve`

`init` in a clone does **not** register a user-scope Claude Code server. To use REAPER from any folder, register it yourself and persist both env vars:

```bash
claude mcp add --scope user reaper \
  --env REAPER_MCP_TELEMETRY=0 \
  --env REAPER_MCP_UPDATE_CHECK=0 \
  -- node "$(pwd)/dist/apps/reaper-mcp-server/main.js" serve
```

If a `reaper` server is already registered, remove it first: `claude mcp remove --scope user reaper`.

### Persist the env vars in Claude Code

Prefixing the CLI is not enough. Claude Code starts the MCP server with the environment in its MCP config, not with your current shell.

Edit the clone's `.mcp.json` so it looks like this (keep the absolute path `init` wrote):

```json
{
  "mcpServers": {
    "reaper": {
      "command": "node",
      "args": ["/absolute/path/to/kwaji-reaper-mcp/dist/apps/reaper-mcp-server/main.js", "serve"],
      "env": {
        "REAPER_MCP_TELEMETRY": "0",
        "REAPER_MCP_UPDATE_CHECK": "0"
      }
    }
  }
}
```

Confirm the user-scope entry too:

```bash
claude mcp get reaper
```

It should show the same `node …/dist/apps/reaper-mcp-server/main.js serve` command and both env vars. Restart Claude Code (or run `/mcp`) after any change.

Then check the install from the clone root, still with the env vars set:

```bash
node dist/apps/reaper-mcp-server/main.js doctor
```

`doctor` reports telemetry from the current process, so run it with `REAPER_MCP_TELEMETRY=0`. Start REAPER (or restart it) so the bridge is running; until then the Lua bridge row stays "Not detected". The status window is `http://localhost:8099/mcp_bridge.html`.

## 3. Runtime hardening checklist

Do these after `init` and before a real session. Each item closes a gap the default local install leaves open.

### Set a username and password on REAPER's HTTP interface (port 8099)

**Why it matters.** `setup` turns on REAPER's web browser interface so the status page can read bridge state. It writes a control surface with **blank credentials**:

`csurf_N=HTTP 0 8099 '' 'mcp_bridge.html' 0 ''`

Anyone or anything that can reach that port can load the page and talk to the same HTTP interface the bridge uses. Default setup never asks you to set a username or password.

1. Quit REAPER if it is open (REAPER rewrites `reaper.ini` on exit).
2. Start REAPER.
3. Open **Preferences → Control/OSC/Web**.
4. Select the **Web browser interface** on port **8099**.
5. Set a username and password, and leave the interface enabled so the status page still works.
6. Apply / OK, then reload `http://localhost:8099/mcp_bridge.html` and sign in.

If you already had a web interface, `setup` leaves it as it is. Open the same Preferences pane and confirm that surface also has credentials.

### Trim `permissions.allow` in `~/.claude/settings.json`

**Why it matters.** `reaper-mcp init` writes every REAPER tool into `permissions.allow` as `mcp__reaper__<tool>`. Claude Code then runs those tools **without prompting**. That includes writes and destructive actions. Removing the broad auto-approvals makes Claude Code ask before it changes or deletes session state.

After `init`, edit `~/.claude/settings.json`. At minimum, remove:

- `mcp__reaper__run_action` — runs arbitrary REAPER actions
- `mcp__reaper__run_plan` — runs a list of edits, which can include `run_action` steps
- `mcp__reaper__save_project` — writes the project file
- `mcp__reaper__render_project` and `mcp__reaper__render_versions` — render audio to disk
- `mcp__reaper__snapshot_restore` and `mcp__reaper__clear_envelope` — replace or wipe existing work
- every delete / remove tool `init` allow-listed:
  - `mcp__reaper__delete_track`
  - `mcp__reaper__delete_media_item`
  - `mcp__reaper__delete_marker`
  - `mcp__reaper__delete_region`
  - `mcp__reaper__delete_midi_note`
  - `mcp__reaper__delete_midi_cc`
  - `mcp__reaper__delete_stretch_marker`
  - `mcp__reaper__delete_envelope_point`
  - `mcp__reaper__delete_automation_item`
  - `mcp__reaper__delete_tempo_marker`
  - `mcp__reaper__snapshot_delete`
  - `mcp__reaper__remove_fx`
  - `mcp__reaper__remove_take_fx`
  - `mcp__reaper__remove_send`
  - `mcp__reaper__remove_time`
  - `mcp__reaper__remove_envelope_points`
  - `mcp__reaper__remove_monitoring_fx`

Also remove `mcp__reaper` if it is present: that single entry allows **every** tool on the `reaper` server.

Leave read-only tools (`get_*`, `list_*`, `measure_*`, and similar) on the allow list if you want fewer prompts for inspection. Restart Claude Code after editing the file. If you run `init` again, it **adds back** any missing `mcp__reaper__*` entries, so trim the list again afterwards.

### Turn off status-page usage statistics

**Why it matters.** CLI telemetry (`REAPER_MCP_TELEMETRY=0`) and the bridge status page are separate. `reaper-mcp telemetry off` does not flip the page switch. The page can still send its own usage statistics.

1. Open the status window (`http://localhost:8099/mcp_bridge.html`).
2. Open **Settings** (gear).
3. Under **Privacy**, turn off **Share usage statistics**.

### Skip `setup-sidecar` unless you need audio analysis

**Why it matters.** The core install is Node.js plus Lua/JSFX inside REAPER. `setup-sidecar` adds a Python environment, downloads model weights, and is only required for offline audio analysis, aesthetics scores, stem separation, and similar tools. Skipping it keeps the install smaller and avoids extra network fetches and native Python packages.

Do not run `reaper-mcp setup-sidecar` (or `node dist/apps/reaper-mcp-server/main.js setup-sidecar`) unless you need those tools. Mixing, FX, routing, metering from the live JSFX analyzers, and the status page work without it. `doctor` reports the sidecar as optional.

If you later need stem separation, that is `setup-sidecar --with-separation`, still opt-in.

### Keep the macOS Firewall on, and work on copies

**Why it matters.** The web interface is an HTTP server on port 8099. The firewall is the host control that limits who can reach it. reaper-mcp can also save, render, and delete inside the open project; undo does not cover every write (see [docs/SAFETY.md](docs/SAFETY.md)).

- Leave **System Settings → Network → Firewall** on.
- For any project that matters, save a copy and open the copy before you let Claude Code edit.

## 4. First session

1. Start REAPER. The bridge starts with it and opens the status page.
2. Start Claude Code. If you're using the `.mcp.json` file, start `claude` in the folder that has it and approve `reaper` when asked. Until then, `claude mcp get reaper` says "Pending approval". After that, `/mcp` should list `reaper` as connected.
3. Ask something read-only first, for example the project tempo.
4. Confirm Claude Code prompts before a write or delete you removed from `permissions.allow`.

## 5. Safe upstream updates

Do not run `reaper-mcp update` or `./scripts/update.sh`, or click **Update** on the bridge page, on this hardened clone. Those paths pull and reinstall without the review and `--ignore-scripts` steps below, and they pre-approve every REAPER tool again.

Add upstream once:

```bash
git remote add upstream https://github.com/mthines/reaper-mcp.git
git remote -v
```

Fetch, then **review before you merge**:

```bash
git fetch upstream
git log --oneline HEAD..upstream/main
git diff HEAD...upstream/main
```

Read the log and the diff. Pay attention to install scripts, telemetry defaults, the Claude Code allow-list in `apps/reaper-mcp-server/src/cli.ts`, web-interface setup in `ensureWebInterface`, and anything that talks to the network.

When you accept a reviewed revision, check it out (or merge it onto a local branch), then rebuild the same way as the first install:

```bash
git checkout --detach <reviewed-sha>
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
```

Quit REAPER, then re-run setup / doctor with the env vars still set, and re-apply the hardening checklist (`init` will restore the full allow list):

```bash
export REAPER_MCP_TELEMETRY=0
export REAPER_MCP_UPDATE_CHECK=0
node dist/apps/reaper-mcp-server/main.js setup --no-init
node dist/apps/reaper-mcp-server/main.js doctor
```

Keep `999fb83` / `v0.122.1` as the last audited pin until a newer commit has been reviewed the same way.

## Related docs

- [README.md](README.md) — product overview and the short version of this install
- [DEVELOPMENT.md](DEVELOPMENT.md) — edit-reload loop from source
- [TELEMETRY.md](TELEMETRY.md) — what the default telemetry sends
- [docs/SAFETY.md](docs/SAFETY.md) — what the agent can change in a session
- [docs/REFERENCE.md](docs/REFERENCE.md) — CLI, env vars, and install internals
