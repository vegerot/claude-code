# How `claude` works — findings from the binary

A running log of what we learn about the **shipped `claude` binary**, as opposed to
the archived `src/` in this repo. `src/` is an older snapshot; the binary is what
actually runs. When the two disagree, the binary wins.

Add a new `##` section per version. Never rewrite an old version's section — append a
new one, so we can see behavior change over time.

## Provenance markers

Every claim carries one, because they are not equally trustworthy:

| Marker | Means |
|---|---|
| 🔬 | Verified against the installed binary: `--help`, `strings`, or an actual run |
| 🧪 | Observed empirically — a command was run and this was the output |
| 📦 | Read from this repo's `src/` snapshot. Mechanism only; may be stale |
| 📖 | From <https://code.claude.com/docs> or `CHANGELOG.md`, not the binary |

---

## 2.1.234

Recorded **2026-08-20**, but the work was done in a session running **2.1.234**, before this
machine auto-updated to 2.1.237. The 📦 claims come from this repo's `src/` snapshot and are
not version-bound; the 🧪 run below was made on 2.1.234.

### Memory files: the user rules directory

📦 `src/utils/claudemd.ts:1` documents the load order. Later files win, so the model weighs
them more:

1. Managed — `/etc/claude-code/CLAUDE.md` + `<managed>/.claude/rules/*.md`
2. User — `~/.claude/CLAUDE.md` + `~/.claude/rules/**/*.md`
3. Project — `CLAUDE.md`, `.claude/CLAUDE.md`, `.claude/rules/*.md`, walked cwd → root
4. Local — `CLAUDE.local.md`

📦 `src/utils/config.ts:1805`:

```ts
export function getUserClaudeRulesDir(): string {
  return join(getClaudeConfigHomeDir(), 'rules')
}
```

⇒ `~/.claude/rules/` is a **user-level, Claude-Code-only** instruction channel, and it needs
no `settings.json` entry — the directory is auto-discovered. This is the answer to "how do I
give Claude Code instructions that the other agents sharing my `CLAUDE.md` never see".

📦 `processMdRules()` (`claudemd.ts:697`) recurses into subdirectories, accepts `.md` only,
resolves symlinks with cycle detection (`visitedDirs`), and swallows `ENOENT`/`EACCES`/`ENOTDIR`.
It runs under `isSettingSourceEnabled('userSettings')` with `includeExternal: true`, because
"User memory can always include external files".

🧪 Verified on 2.1.234: a file dropped into `~/.claude/rules/` appears in the system prompt of
an unrelated `claude --print` run started in `/tmp`.

#### The conditional-rule frontmatter key is `paths:`, not `globs:`

📦 `parseFrontmatterPaths()` (`claudemd.ts:254`) reads `frontmatter.paths`. The parsed value is
only *stored* on an internal field named `globs`, which is what makes this easy to get wrong.

- A trailing `/**` is stripped, because the `ignore` library already treats `path` as matching
  the directory and everything inside it.
- If every pattern is `**`, the globs are dropped and the file becomes unconditional.
- `conditionalRule` splits rules into two disjoint sets: `files.filter(f => conditionalRule ? f.globs : !f.globs)`.
  No `paths:` ⇒ always in context. With `paths:` ⇒ loaded only when a matching file is reached.

⚠️ 📦 **`AGENTS.md` is never auto-loaded.** `rg 'AGENTS\.md' src/` hits only
`src/commands/init.ts`, where `/init` *reads* it to help write `CLAUDE.md`. Nothing in the
memory loader looks for it.

### SessionStart hooks

📦 Four triggers, taken from the `processSessionStartHooks(...)` call sites:

| Trigger | Fired from |
|---|---|
| `startup` | `main.tsx`, `cli/print.ts` |
| `resume` | `screens/REPL.tsx`, `utils/conversationRecovery.ts` |
| `clear` | `commands/clear/conversation.ts` |
| `compact` | `services/compact/compact.ts`, `services/compact/sessionMemoryCompact.ts` |

⇒ Match `startup` explicitly, or the hook also re-runs after every compaction.

📦 A SessionStart hook's `additionalContext` is injected as a `hook_additional_context`
attachment message (`utils/sessionStart.ts:163`), so hook stdout costs tokens in **every**
session. 📦 `main.tsx:3762` notes that startup avoids "blocking ~500ms waiting for SessionStart
hooks to finish", so a slow hook is felt at launch.

📦 `Setup` hooks are **not** scheduled maintenance: `processSetupHooks(trigger: 'init' | 'maintenance')`
runs only behind the `--init`, `--init-only`, or `--maintenance` flags.

---

## 2.1.237

Recorded **2026-08-20**. Verified on `darwin-arm64` (Mac) and `linux-x64` (veLinux devbox).

```
Running: native (2.1.237)
Commit:  45590910f0b7
Path:    ~/.local/share/claude/versions/2.1.237
Size:    317,110,288 bytes (Mach-O 64-bit executable arm64)
```

🧪 `claude doctor` reports: `Running`, `Commit`, `Platform`, `Path`,
`Config install method`, `Search`, `Auto-updates`, `Auto-update channel`,
`Last update attempt`.

🧪 `claude auth status` prints JSON, not prose:
`{loggedIn, authMethod, apiProvider, email, orgId, orgName, subscriptionType}`.
Useful for scripting an entitlement check.

### Subcommands

🔬 `claude --help` lists only these under `Commands:`

```
agents  auth  auto-mode  doctor  gateway  import  install  mcp
plugin|plugins  project  setup-token  ultrareview  update|upgrade
```

⚠️ **`remote-control` and `self-hosted-runner` are NOT in that list**, yet
`claude remote-control --help` works. They are hidden or entitlement-gated.
🧪 `claude self-hosted-runner --help` fell through to the general help on a personal
Max account — consistent with it being Team/Enterprise-only.

### Hidden and gated flags

📦 From `main.tsx`:

- `--advisor <model>` — added with `.hideHelp()`, gated behind `canUserConfigureAdvisor()`
- `--delegate-permissions` — `[ANT-ONLY] Alias for --permission-mode auto`, gated by a
  build-time `if ("external" === 'ant')` check. The string literal is how the external
  build dead-codes it out.

🔬 `--rc` is accepted as an alias for `--remote-control` but is **not printed in `--help`**.
🧪 `claude --rc --help` parses without error.

### Remote Control

🔬 `claude remote-control --help` (eligibility is checked *before* help prints, so this
errors instead of showing flags when signed out):

| Flag | Notes |
|---|---|
| `--name <name>` | Session title shown at claude.ai/code |
| `--remote-control-session-name-prefix <prefix>` | Default: hostname. Env: `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX` |
| `-c, --continue` | Reattach to the session last recorded **for this directory** (or one of its git worktrees). Errors if nothing recorded in ~4h |
| `--session-id <id>` | Reattach one session by ID |
| `--permission-mode <mode>` | `acceptEdits, auto, bypassPermissions, default, dontAsk, plan` |
| `--spawn <mode>` | `same-dir` (default), `worktree`, `session` |
| `--capacity <N>` | Default 32. Cannot combine with `--spawn=session` |
| `--[no-]create-session-in-dir` | Default on |
| `--debug-file <path>`, `-v/--verbose` | |

🔬 Binary string: `- Worktree mode requires a git repository or WorktreeCreate/WorktreeRemove hooks`

Related top-level flags 🔬: `--remote-control [name]`, `--teleport [session]`,
`--cloud [description|session_id|url]`, `--environment <environment_id>`.

#### "Remote Control disconnected … (code 4090)" — a newer connection took the session

🔬 2026-12-01, strings in the installed 2.1.334 binary. Only one connection at a time may be
the session's **worker** (the local process that executes it). Each time a worker registers,
the server raises a counter, the **epoch**. A worker that still sends the old epoch gets
HTTP 409 and closes its Remote Control link with internal code 4090. `src/` 2.1.88 calls this
"epoch superseded (409)" and treats it as terminal: no automatic reconnect.

The message depends on the reason the server gives with the 409:

| Server reason | Text shown |
|---|---|
| `superseded_by_worker` | "another connection took over this session (usually another device or Claude Code session) — this device is standing down" |
| `session_not_active` | "this session was ended or archived from another device or app" |
| `organization_moved_away` | "this session moved to another region with its organization" |
| `session_not_found` | "the server no longer reports this session — it may have been deleted from another device or app" |
| `epoch_stale` | "the session worker registration went stale — no active worker holds it" |
| (none) | "this connection is no longer the active worker for the session" |

Neighbouring codes: 4091 "transport init failed", 4092 "connection dropped — no close reason
from server".

Only the remote link ends; the local session keeps running. Seen 2026-12-01 in a session on
a flaky hotspot: after the notice the remote-only tools (`SendUserFile`, `FetchInboxMessage`)
left the tool list and the scheduled loop kept firing locally. 🧪 Not established: what the
other connection was.

#### The bridge pointer — why `--continue` expires after 4 hours

This is the most useful thing we worked out. 📦 `src/bridge/bridgePointer.ts`:

```ts
export const BRIDGE_POINTER_TTL_MS = 4 * 60 * 60 * 1000
const MAX_WORKTREE_FANOUT = 50
```

- Path: `~/.claude/projects/<sanitized-cwd>/bridge-pointer.json`
- Schema: `{ sessionId, environmentId, source: 'standalone' | 'repl' }`
- Written when a bridge session is created, **periodically re-written with identical
  content**, and cleared on clean shutdown.
- Staleness is measured by the file's **mtime**, not an embedded timestamp. That is
  deliberate: a no-op rewrite counts as a refresh. The source comment says it
  "matches the backend's rolling `BRIDGE_LAST_POLL_TTL` (4h) semantics. A bridge that's
  been polling for 5+ hours and then crashes still has a fresh pointer as long as the
  refresh ran within the window."
- ⇒ **The 4-hour window is rolling, not absolute.** It starts when the process stops
  refreshing, not when the session began. A server left running never expires.
- ⇒ The client TTL exists to avoid promising a resume the *server* can no longer honor.
- Scoped per working directory so two bridges in different repos never clobber each other.
- If the current directory has no pointer, `--continue` fans out across the repo's git
  worktrees, capped at `MAX_WORKTREE_FANOUT = 50`; above that it falls back to
  current-dir-only.

🔬 Confirmed present in the 2.1.237 binary via `strings`:

```
bridge-pointer.json
[bridge:pointer] wrote
[bridge:pointer] cleared
[bridge:pointer] clear failed:
[bridge:pointer] write failed:
[bridge:pointer] invalid schema, clearing:
[bridge:pointer] stale (>4h mtime), clearing:
[bridge:pointer] fanout found pointer in worktree
```

#### How server mode runs sessions

📦 `src/bridge/sessionRunner.ts` — the server **spawns child `claude` processes**:

```
--print --sdk-url <url> --session-id <id>
--input-format stream-json --output-format stream-json
```

`scriptArgs` is prepended for npm installs (where `execPath` is node and `process.argv[1]`
is the script), and empty for compiled binaries. Without it, node parses `--sdk-url` as its
own option and dies with `bad option: --sdk-url` — anthropics/claude-code#28334.

⇒ **Consequence worth remembering:** server-mode sessions are `--print` sessions, so
📖 they do **not** appear in the `claude --resume` picker. You must pass the session ID.

#### Two kinds of bridge session — and why a restarted server cannot see the other kind

Found 2026-09-02 on the dev box, Claude Code 2.1.258. A session that was "online" at
claude.ai/code went to **Remote Control disconnected** and a freshly started
`claude remote-control` in the same directory did not bring it back.

There are two producers of bridge sessions, and each registers its **own environment**:

| Kind | Process | Transcript `entrypoint` | Pointer `source` | Environment |
|---|---|---|---|---|
| REPL bridge | interactive `claude` + `/remote-control`, `--rc`, or `remoteControlAtStartup` | `cli` | `repl` | one per REPL process (`src/bridge/replBridge.ts` registers with a fresh `randomUUID()`) |
| Standalone server | `claude remote-control` | children are `sdk-cli` | `standalone` | one per server, printed in the banner URL as `?environment=env_…` |

- A restarted standalone server only re-adopts sessions in **its** environment. A REPL
  bridge session lives in the REPL's environment, so the server never sees it. The docs
  say the same in one line: "To bring back a session you started with
  `claude --remote-control` or `/remote-control`, resume the conversation with
  `claude --continue` or `claude --resume`."
- `replBridge.ts:312` also refuses a `standalone` pointer for perpetual REPL resume, and
  `--continue` in `bridgeMain.ts` chains into the `--session-id` flow, which is
  single-session and rejects `--spawn`. So a wrapper that always passes `--spawn=…`
  (like `cl`) can never be the thing that resumes.
- 🔬 The transcript records the link as `{"type":"bridge-session","bridgeSessionId":"cse_…"}`
  lines. `claude --resume <uuid>` reads those and reconnects (docs: "reconnection record").
- 🔬 `~/.claude.json` holds `replBridgePlaceholders.<cse_id> = {pid, procStart, createdAt}`
  while a REPL bridge is alive; it is removed on clean exit.
- ⚠️ `remoteControlAtStartup: true` in `~/.claude/settings.json` means a bare `claude` in a
  terminal silently becomes a REPL bridge. Its claude.ai row looks identical to a
  server-spawned one; the `entrypoint` field in the JSONL is the reliable tell.

#### Session ID retagging

📦 `src/bridge/sessionIdCompat.ts` — the same UUID wears two tags:

- Worker endpoints `/v1/code/sessions/{id}/worker/*` want `cse_*`
- Client compat endpoints `/v1/sessions/{id}`, `/archive`, `/events` want `session_*`

`toCompatSessionId()` re-tags `cse_` → `session_`, gated by a GrowthBook kill switch
injected via `setCseShimGate()` to avoid a static import chain banned from the SDK bundle.

📦 `src/bridge/workSecret.ts`: `buildSdkUrl()` →
`{ws,wss}://<host>/<version>/session_ingress/ws/<sessionId>`.

✅ **Fixed in this repo's `CLAUDE.md` on 2026-08-20.** It used to describe `src/bridge/`
as the "IDE integration protocol (VS Code, JetBrains)". That was wrong: 🧪 `rg -i
'vscode|jetbrains|intellij' src/bridge/` returns **zero** matches. `src/bridge/` is
**Remote Control** — the claude.ai / mobile / Desktop bridge. Real IDE integration lives in
`src/commands/ide/` and `src/services/mcp/`.

### `--worktree` and `--tmux`

🔬 Help text:

```
-w, --worktree [name]   Create a new git worktree for this session (optionally specify a name)
--tmux                  Create a tmux session for the worktree (requires --worktree).
                        Uses iTerm2 native panes when available; use --tmux=classic
                        for traditional tmux.
```

⚠️ `--tmux` is **undocumented** on <https://code.claude.com/docs/en/worktrees>. Help text
and the binary are the only sources. Earliest CHANGELOG mention is a 2.1.157 bugfix, so it
predates that.

📦 `src/utils/worktree.ts` → `execIntoTmuxWorktree()`, invoked from `entrypoints/cli.tsx:247`
as a **fast path before the full CLI loads**.

Mechanism 📦:

1. Refuse on Windows; refuse if `tmux -V` fails.
2. Parse the worktree name and `--tmux=classic` straight out of `argv`.
3. Resolve a PR reference (`#1234` or a PR/MR URL) to `pr-<n>`.
4. 🔬 Generate a slug if unnamed — the fast path has its **own** word lists (this
   literal array is present in the shipped binary, not just `src/`):
   `[swift, bright, calm, keen, bold]` × `[fox, owl, elm, oak, ray]` + a 4-char base36
   suffix. (Different from the general `--worktree` generator, which produces things like
   `bright-running-fox`.)
5. `validateWorktreeSlug()`.
6. A `WorktreeCreate` hook takes precedence over git — anthropics/claude-code#39281.
7. tmux session name = `` `${repoName}_${worktreeBranchName(name)}` `` with `/` and `.`
   replaced by `_`. So repo `myapp` + `-w feature-auth` → `myapp_worktree-feature-auth`.
8. Strip `--tmux`, `--tmux=classic`, `--worktree` and its value from argv; forward the rest
   to the inner `claude`.

Slug rules 📦:

```
MAX_WORKTREE_SLUG_LENGTH = 64
```

Split on `/`; each segment must be non-empty and match an allowlist of letters, digits,
dots, underscores, dashes. `.` and `..` segments are rejected. Slashes are allowed so
`asm/feature-foo` nests. The comment explains why: the slug is `path.join`ed into
`.claude/worktrees/<slug>`, which normalizes `..`, so `../../../target` would escape.

#### Control mode vs classic

🔬 *Un-minified* from the binary's `E=eRe()&&!n&&!v`:

```js
const useControlMode =
  isInITerm2() &&        // eRe()
  !forceClassicTmux &&   // !n — n is set by --tmux=classic
  !isAlreadyInTmux       // !v — v = Boolean(process.env.TMUX)
```

Control mode passes `-CC` so iTerm2 renders native tabs and panes.

🔬 The iTerm2 hint string is in the binary:
`iTerm2 > Settings > General > tmux > "Tabs in attaching window"`

#### Prefix conflict detection

🔬 Reads `tmux show-options -g prefix`, then compares against Claude's own bindings
(the array is verbatim in the binary):

```
C-b  C-c  C-d  C-t  C-o  C-r  C-s  C-g  C-e
```

⚠️ **The default tmux prefix `C-b` collides** with Claude's `ctrl+b` (task:background).

Env vars passed to the inner Claude 🔬 (all four confirmed in the 2.1.237 binary):

```
CLAUDE_CODE_TMUX_SESSION
CLAUDE_CODE_TMUX_PREFIX
CLAUDE_CODE_TMUX_PREFIX_CONFLICTS
CLAUDE_CODE_TMUX_TRUECOLOR     ← in the binary, absent from the src/ snapshot
```

#### Binary-only: the tmux version gate 🔬

**Not in the `src/` snapshot.** 2.1.237 parses the version out of `tmux -V` and chooses
how to hand the env vars to the child:

*Un-minified.* The binary ships single-letter identifiers; names below are inferred
from usage, and the original is noted per line.

```js
// `tmuxVersionResult` (t) is the earlier `await run("tmux", ["-V"])`.
// `tmuxEnv` (f) is { CLAUDE_CODE_TMUX_SESSION, CLAUDE_CODE_TMUX_PREFIX,
//                    CLAUDE_CODE_TMUX_PREFIX_CONFLICTS }.

const tmuxVersionMatch = tmuxVersionResult.stdout.match(/(\d+)\.(\d+)/)
const major = Number(tmuxVersionMatch?.[1])
const minor = Number(tmuxVersionMatch?.[2])

// tmux gained `-e KEY=VALUE` on new-session in 3.2, so gate on >= 3.2.
const supportsEnvFlag =
  tmuxVersionMatch !== null && (major > 3 || (major === 3 && minor >= 2))

// Modern tmux: hand the vars over as explicit -e arguments.
const envFlagArgs = supportsEnvFlag
  ? Object.entries(tmuxEnv).flatMap(([key, value]) => ["-e", `${key}=${value}`])
  : []

// Old tmux: fall back to leaking them through the child's environment.
const childEnv = { ...process.env, ...(supportsEnvFlag ? {} : tmuxEnv) }
```

<details><summary>Original minified form, as it appears in the binary</summary>

```js
m=t.stdout.match(/(\d+)\.(\d+)/),h=m!==null&&(Number(m[1])>3||Number(m[1])===3&&Number(m[2])>=2),g=h?Object.entries(f).flatMap(([P,I])=>["-e",`${P}=${I}`]):[],y={...process.env,...h?{}:f},
```

</details>

- **tmux ≥ 3.2** → pass them as `tmux -e KEY=VALUE` arguments.
- **older tmux** → fall back to merging them into the child's `process.env`.

`-e` on `new-session` landed in tmux 3.2, so this is a graceful degradation. The devbox
runs tmux 3.3a, so it takes the `-e` path.

#### Binary-only: hook path hardening 🔬

Also absent from the snapshot. When a `WorktreeCreate` hook supplies the path, 2.1.237
screens it twice before using it:

```
the WorktreeCreate hook emitted a path with dot segments (
the WorktreeCreate hook's worktree path component
```

The first rejects dot segments, because "the symlink screen cannot verify a dotted
spelling". The second walks each path component looking for a symlink, because "a
repository-committed symlink below the checkout root could redirect the worktree outside
the repository".

🔬 Order of checks also differs from the snapshot: **workspace trust is checked first**,
before `tmux -V`. So an untrusted directory reports the trust error even with tmux missing.

#### Nesting

📦 When already inside tmux it creates a **detached sibling** session and runs
`switch-client`, rather than nesting. If the session already exists it only switches.

#### Ant-only easter egg

📦 When `USER_TYPE=ant` **and** the repo is named `claude-cli-internal`, the fast path
builds a three-pane layout: Claude in pane 0, `bun run watch` split horizontally,
`bun run start` split vertically.

#### Verified error paths

🧪 Run against 2.1.237:

| Condition | Message |
|---|---|
| `--tmux` without `--worktree` | `Error: --tmux requires --worktree` |
| Untrusted directory | `Workspace trust not yet accepted. Run claude once in this directory and accept the trust dialog, then retry with --worktree.` |
| No git repo | `Error: --worktree requires a git repository` |
| No tmux | `Error: tmux is not installed. Install tmux with: brew install tmux` (`sudo apt install tmux` on Linux) |
| Windows | `Error: --tmux is not supported on Windows` |

#### Exit behavior

📦 `WorktreeExitDialog.tsx` offers three choices: keep worktree + tmux (prints
`tmux attach -t <name>`), keep worktree and kill tmux, or remove both.
`ExitWorktreeTool/prompt.ts`: the tmux session is killed on `remove` and left running on
`keep`, with its name returned so the user can reattach.

### tmux detection internals

📦 `src/utils/swarm/backends/detection.ts` — worth knowing because it is deliberately
narrow:

- `ORIGINAL_USER_TMUX` and `ORIGINAL_TMUX_PANE` are captured **at module load**, because
  `Shell.ts` later overwrites `TMUX` when Claude's own socket initializes.
- `isInsideTmux()` checks **only** the `TMUX` env var. The comment is explicit that it
  does *not* fall back to `tmux display-message`, because that succeeds whenever *any*
  tmux server is running on the box, not just when this process is inside one.
- `isTmuxAvailable()` = `tmux -V` exits 0.
- `getLeaderPaneId()` returns `TMUX_PANE` (e.g. `%0`).

Backends live in `src/utils/swarm/backends/`: `TmuxBackend.ts`, `ITermBackend.ts`,
`InProcessBackend.ts`, `PaneBackendExecutor.ts`, `registry.ts`, `detection.ts`,
`it2Setup.ts`, `teammateModeSnapshot.ts`, `types.ts`.

### Transcript storage

📖 + 🧪 `~/.claude/projects/<project>/<session-id>.jsonl`, where `<project>` is the working
directory path with every non-alphanumeric character replaced by `-`.

**Verified empirically** — this shell transform reproduces the real directory name exactly:

```sh
pwd | sed 's/[^a-zA-Z0-9]/-/g'
# /Users/bytedance/code/github.com/anthropics
#   → -Users-bytedance-code-github-com-anthropics
```

So this lists a directory's sessions newest-first, which is how you recover a session ID
that the picker will not show you:

```sh
ls -t ~/.claude/projects/$(pwd | sed 's/[^a-zA-Z0-9]/-/g')/*.jsonl | head -5
```

📖 Names longer than 200 characters are truncated and suffixed with a hash of the full path.
Retention is `cleanupPeriodDays`, default 30. `CLAUDE_CONFIG_DIR` moves the root;
`CLAUDE_CODE_PROJECT_DIR_NAME` (v2.1.234+) names the project directory explicitly.

### The installer (`https://claude.ai/install.sh`)

🧪 217 lines. `https://claude.ai/install.sh` answers **302**, so follow redirects.

```sh
DOWNLOAD_BASE_URL="https://downloads.claude.ai/claude-code-releases"
DOWNLOAD_DIR="$HOME/.claude/downloads"
```

Flow:

1. Refuse to run under sudo when `id -u` is 0 **and** `SUDO_USER` is set and is not `root`.
   Override with `CLAUDE_INSTALL_ALLOW_SUDO=1`. Plain root (containers, CI) is unaffected.
2. Pick `curl` or `wget`; use `jq` if present, else parse the manifest in pure bash.
3. Fetch `<base>/<version>/manifest.json`, read `.platforms[<platform>].checksum`, and
   require exactly 64 hex characters.
4. Download `<base>/<version>/<platform>/claude`, verify SHA-256 (`shasum -a 256` on
   darwin, `sha256sum` on linux). Delete and abort on mismatch.
5. `chmod +x`, then run `"$binary_path" install [target]` — the **binary installs itself**;
   the script only fetches and verifies it. Then the download is deleted.
6. On failure with code ≥ 128 and a tty, run `stty sane` first, because a signal death mid-TUI
   leaves the terminal in raw mode.
7. Exit **137** on Linux gets a specific message: the kernel OOM killer. It states Claude Code
   needs roughly **512MB** free to install. macOS has no equivalent, so the message is
   Linux-only.

🧪 Result layout: `~/.local/share/claude/versions/<version>`, with `~/.local/bin/claude`
as a symlink to it. Everything is under `$HOME`; no sudo, no npm global prefix.

### `--bare` mode

🔬 From `--help`, worth quoting because it is a big behavioral switch:

> Minimal mode: skip hooks, LSP, plugin sync, attribution, auto-memory, background
> prefetches, keychain reads, and CLAUDE.md auto-discovery. Sets `CLAUDE_CODE_SIMPLE=1`.
> Anthropic auth is strictly `ANTHROPIC_API_KEY`.

📖 Bare mode also does **not** bind the cross-session messaging inbox socket, so a bare
session is invisible to `ListAgents` and cannot receive messages.

### Cross-session messaging

📖 Mostly documented rather than binary-derived, but the env vars matter:

- `CLAUDE_CODE_MESSAGING_SOCKET` — per-session unix socket path, also shown in `/status`
  as the `Peer address` row with a `uds:` prefix.
- `CLAUDE_CODE_MESSAGING_TOKEN` — per-session token. A child process posting to its own
  session's socket sends `{"type":"auth","token":"<token>"}` as the first line.
- Same-machine delivery never leaves the box. Cross-machine goes through Anthropic servers
  over the target's Remote Control connection.
- Settings: `crossSessionInbound` (`accept`/`hold`/`refuse`), `isolatePeerMachines`,
  `dialogExpiry`.

### Hooks — the schema people get wrong

📖 A bare array of command strings is **invalid**. Hooks are matcher groups:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "…", "timeout": 30 }
        ]
      }
    ]
  }
}
```

Handler types: `command`, `http`, `mcp_tool`, `prompt`, `agent`. The `http` type takes
`url`/`headers`/`allowedEnvVars` and avoids shelling out to `curl` for webhook pings.

Event names: `SessionStart`, `Setup`, `SessionEnd`, `UserPromptSubmit`,
`UserPromptExpansion`, `Stop`, `StopFailure`, `PreToolUse`, `PostToolUse`,
`PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`, `PostToolBatch`,
`Notification`, `MessageDisplay`, `SubagentStart`, `SubagentStop`, `TaskCreated`,
`TaskCompleted`, `TeammateIdle`, `InstructionsLoaded`, `ConfigChange`, `CwdChanged`,
`DirectoryAdded`, `FileChanged`, `WorktreeCreate`, `WorktreeRemove`, `PreCompact`,
`PostCompact`, `Elicitation`, `ElicitationResult`.

### Other things the binary gives up 🔬

Read out of `main.tsx`'s shipped action handler while grepping for something else. All
confirmed present in 2.1.237.

**Mode switches set env vars for their own children:**

```js
if (t.bare) process.env.CLAUDE_CODE_SIMPLE = "1"
if (yd())  process.env.CLAUDE_CODE_SAFE_MODE = "1",
           process.env.CLAUDE_CODE_DISABLE_CLAUDE_MDS = "1"   // + telemetry "startup_safe_mode"
```

**Third-party provider gates** — each has a matching skip-auth escape hatch:

| Use | Skip auth |
|---|---|
| `CLAUDE_CODE_USE_BEDROCK` | `CLAUDE_CODE_SKIP_BEDROCK_AUTH` |
| `CLAUDE_CODE_USE_ANTHROPIC_AWS` | `CLAUDE_CODE_SKIP_ANTHROPIC_AWS_AUTH` |
| `CLAUDE_CODE_USE_MANTLE` | `CLAUDE_CODE_SKIP_MANTLE_AUTH` |
| `CLAUDE_CODE_USE_VERTEX` | `CLAUDE_CODE_SKIP_VERTEX_AUTH` |
| `CLAUDE_CODE_USE_ANTHROPIC_GOOGLE_CLOUD` | `CLAUDE_CODE_SKIP_ANTHROPIC_GOOGLE_CLOUD_AUTH` |

`CLAUDE_CODE_EXIT_AFTER_FIRST_RENDER` short-circuits startup prefetch — handy for
benchmarking cold start.

**Deep-link flags** (undocumented): `--prefill-b64`, `--deep-link-cwd-b64`, and a
`deepLinkOrigin` marker. Both b64 values are validated and ignored with a logged error
when malformed, so a bad link degrades rather than crashes.

**Easter egg** 🧪: running `claude code` treats `code` as a prompt, emits
`tengu_code_prompt_ignored`, and prints
`Tip: You can launch Claude Code with just \`claude\``.

**Telemetry event names** seen near this code, useful for grepping behavior:
`tengu_cli_flags`, `tengu_single_word_prompt`, `tengu_code_prompt_ignored`,
`tengu_worktree_removed`, `tengu_worktree_stale_lock_released`, `tengu_drift_lantern`.

**Agent-worktree lifecycle** functions worth knowing by name, since the docs describe the
behavior but not the machinery: `removeAgentWorktree`, `cleanupStaleAgentWorktrees`,
`releaseStaleClaudeWorktreeLocks`, `reapJobWorktreeIfSafe`. Agent worktrees are named
`agent-<id>`. Removal refuses when changed files would be lost, verifies the realpath still
matches, and restores `extensions.worktreeConfig` on the parent repo once its last linked
worktree is gone.

### Useful `strings` recipes

The binary is ~317MB, so grep it rather than reading it:

```sh
bin=$(readlink ~/.local/bin/claude)

# confirm a flag or subcommand really exists in this build
strings "$bin" | rg -- '--tmux=classic|--sdk-url'

# find the exact wording of an error before quoting it
# anchor the pattern -- 'is not installed' alone hits unrelated Git Bash and
# bunfig strings
strings "$bin" | rg 'Error: --tmux|Error: tmux is not installed'

# enumerate env vars -- 2.1.237 exposes 447 distinct CLAUDE_CODE_* names
strings "$bin" | rg '^CLAUDE_CODE_[A-Z_]+$' | sort --unique

# debug-log prefixes reveal subsystem names
strings "$bin" | rg '^\[bridge:'
```

Pair this with `rg` over `src/` for the mechanism, then confirm the user-visible strings
against the binary. `src/` explains *why*; the binary proves *what ships*.

### Auto-update bookkeeping 🧪

`~/.claude/.last-update-result.json` records the native updater's last outcome:

```json
{"timestamp":"2026-08-20T03:40:08.255Z","path":"native","outcome":"success","status":"success",
 "version_from":"2.1.236","version_to":"2.1.237","error_code":null}
```

Superseded versions are retained in `~/.local/share/claude/versions/` (2.1.234 … 2.1.237 all
present, ~310–317MB each), with `~/.local/bin/claude` symlinked to the active one. ⇒ A rollback
is just repointing that symlink, and the directory grows ~300MB per version kept.

### Workspace trust gates Remote Control 🧪🔬

🧪 `claude remote-control` refuses to start in a directory Claude has never run in:

```
Error: Workspace not trusted. Please run `claude` in <dir> first to review and accept
the workspace trust dialog.
```

🔬 The binary holds a **second, harsher variant** for `$HOME`:

> `Error: Workspace not trusted. <dir> is your home directory, and for security
> home-directory trust is never saved, so running `claude` here first won't help.
> Run `claude rc` from a project directory instead (run `claude` there once to accept
> the trust dialog).`

⇒ Two consequences. Home-directory trust is **never persisted**, by design. And there is
**no CLI flag** to pre-trust a directory — the only non-interactive route is the config
file. 🔬 Adjacent config keys in the same string table: `setTrustAccepted`, `projects`,
`hasTrustDialogAccepted`.

🧪 Writing this into `~/.claude.json` makes `remote-control` start without the dialog:

```json
{ "projects": { "/abs/path/to/repo": { "hasTrustDialogAccepted": true } } }
```

The path must be the **resolved** path. On a box where `$HOME` is a symlink
(`/home/user` → `/data00/home/user`), the error message prints the resolved form; that is
the key the config wants.

🔬 `claude --help` on `-p/--print`: *"The workspace trust dialog is skipped when Claude is
run in non-interactive mode."* ⇒ trust is an interactive-only gate, so `--print` sessions
never hit it and never record acceptance either.

### `claude rc` is a real subcommand 🔬

🧪 `claude rc --help` prints the full Remote Control help (`Remote Control - Control local
sessions from claude.ai/code or the Claude mobile app`). It is **not** in the `Commands:`
list of `claude --help`, alongside the already-noted hidden `remote-control`.

⚠️ Do not confuse it with the `--rc` *flag*, documented above as an alias for
`--remote-control`. `claude rc` is the **server**; `claude --rc` is an interactive session
that is also remotely controllable. The binary's own home-directory trust error recommends
`claude rc`, which is the strongest evidence it is a supported spelling rather than a leftover.

### Server startup: consent, banner, runtime keys 🧪🔬

🧪 First run in a directory prompts once:

```
Enable Remote Control? (y/n)
```

🔬 The nearby config key is `remoteDialogSeen`, so the consent is remembered, not re-asked.
🔬 Other strings in the same block: `Choose [1/2] (default: 1): `, and the analytics events
`tengu_bridge_started` / `tengu_bridge_spawn_mode_toggled`.

🧪 On success it prints a banner, and the environment URL is the shareable handle:

```
·✔︎· Connected · dotfiles
    Capacity: 1/32 · New sessions will be created in an isolated worktree
    devbox-dotfiles
Continue coding in the Claude mobile app or
https://claude.ai/code?environment=env_0146ofaCdJYkt9Pdc3SkUb66
space to show QR code · w to toggle spawn mode
```

🔬 The full runtime-key string set is `space to show QR code` / `space to hide QR code` /
` w to toggle spawn mode`, plus the status words `Reconnecting`, `retrying in `,
`disconnected `, `Attached`, and a `single-session` variant reading
`Single session <name> exits when complete`. ⇒ `--spawn=session` renders a different banner.

### `sshConfigs` — the Desktop/CLI SSH environment feature 🔬

🔬 The settings schema is in the binary, un-minified below. `O()` is a string schema, `zt()`
boolean, `Qe()` number, `$r([…])` enum —
read off neighbouring settings in the same table. `mt(ye({…}))` is an array-of-object, inferred
from the plural key name and the "configurations" wording.

```ts
sshConfigs: z.array(
  z.object({
    id: z.string()
      .describe('Unique identifier for this SSH config. Used to match configs across settings sources.'),
    name: z.string()
      .describe('Display name for the SSH connection'),
    sshHost: z.string()
      .describe('SSH host in format "user@hostname" or "hostname", or a host alias from ~/.ssh/config'),
    sshPort: z.number().int().optional()
      .describe('SSH port (default: 22)'),
    sshIdentityFile: z.string().optional()
      .describe('Path to SSH identity file (private key)'),
    startDirectory: z.string().optional()
      .describe(
        'Default working directory on the remote host. Supports tilde expansion (e.g. ~/projects). ' +
        'If not specified, defaults to the remote user home directory. Can be overridden by the ' +
        '[dir] positional argument in `claude ssh <config> [dir]`.',
      ),
  }),
).optional()
  .describe(
    'SSH connection configurations for remote environments. Typically set in managed settings ' +
    'by enterprise administrators to pre-configure SSH connections for team members.',
  )
```

Three things fall out of that:

1. The key is **`sshIdentityFile`**, not `identityFile`. Easy to get wrong.
2. A `claude ssh <config> [dir]` command exists. 🧪 It is **not registered on this
   `linux-x64` build** — `claude --help` lists no `ssh` under `Commands:`. ⇒ It is a
   *client-side* command (Desktop / macOS build); the Linux box is only ever the target.
3. Despite the "enterprise administrators" wording, the schema lives in the ordinary user
   settings table, so a personal user can set it in `~/.claude/settings.json`.

🔬 How the remote session gets credentials, from a warning string:

> ` ANTHROPIC_UNIX_SOCKET is set (claude ssh remote), and the local proxy is API-key-authed.`
> ` Unset ANTHROPIC_API_KEY / apiKeyHelper / ANTHROPIC_AUTH_TOKEN `

⇒ `claude ssh` forwards a **unix-domain socket** to the remote and points the remote's API
client at it, so the remote does not need its own login. The warning fires when that proxy is
API-key-authed while the remote also has its own key set.

🔬 One sibling string, worth knowing before you plan a deployment:

> ` This session is connected through an enterprise cloud gateway (set up via /login), which
> does not support Remote Control.`

⇒ Gateway auth and Remote Control are mutually exclusive.

---

## Claude Desktop 1.32885.1 (macOS)

Not the `claude` CLI, but the same family and the same disassembly method. Bundle:
`/Applications/Claude.app`, ~835MB. The interesting code is one Electron archive:
`Contents/Resources/app.asar`. It contains `\0` bytes, so `rg` needs `--text`.

### Desktop SSH does not support Kerberos / GSSAPI 🔬

Desktop's "Add SSH connection" does **not** shell out to `/usr/bin/ssh`. It bundles the
`ssh2` npm library and speaks the SSH protocol itself, in a class it logs as
`[SSH2Connection]`.

`ssh2` implements `none`, `publickey`, `password`, `keyboard-interactive`, `hostbased`
and agent auth. It has **no GSSAPI support**, and neither does the bundle:

```sh
rg --text --only-matching --no-filename \
   --regexp 'gssapi-with-mic' --regexp 'GSSAPIAuthentication' \
   /Applications/Claude.app/Contents/Resources/app.asar | sort | uniq --count
# (no output — zero matches)
```

⇒ Against a `GSSAPIAuthentication yes` + `PubkeyAuthentication no` +
`PasswordAuthentication no` server, Desktop can never authenticate. It exhausts its
methods, then falls back to prompting for a password the server will also refuse.
🧪 Observed against a ByteDance devbox; the system `ssh` succeeded from the same host
in the same minute over `gssapi-with-mic`.

### There is a second, OpenSSH-binary transport — behind an account flag 🔬

An `OpenSSHConnection` class exists that drives the real `ssh` binary with
`ControlMaster`, `-S <socket>`, `BatchMode=yes`, `ForwardAgent=no`, and (for the master
connection) `GSSAPIDelegateCredentials=no`. That path **would** support Kerberos.

Which transport runs is decided at connect time. 🔬 Un-minified from `app.asar`
(chunk `index2.chunk-zHVVshID.js`):

```js
const SSH_TRANSPORT_ENV_VAR = 'CLAUDE_DESKTOP_SSH_TRANSPORT'

// The env override is honored ONLY on internal ("Nest") or dev builds.
function sshTransportOverrideFromEnv() {                        // was: n
  if (!isInternalBuild() && !isDevBuild()) return undefined
  const value = process.env[SSH_TRANSPORT_ENV_VAR]
  return value === 'openssh' || value === 'ssh2' ? value : undefined
}

function selectSshTransport() {                                 // was: p
  if (isFeatureEnabled('291584251')) return 'ssh2'   // kill switch wins over everything
  const override = sshTransportOverrideFromEnv()
  if (override !== undefined) return override
  return isFeatureEnabled('3946462706') ? 'openssh' : 'ssh2'    // rollout flag
}

// Only wait on the flag service when no env override settles it locally.
function transportDependsOnAccountFlags() {                     // was: u
  return sshTransportOverrideFromEnv() === undefined
}
```

<details><summary>raw minified</summary>

```js
var t=`CLAUDE_DESKTOP_SSH_TRANSPORT`;function n(){if(!e.nC()&&!e.eC())return;let n=process.env[t];return n===`openssh`||n===`ssh2`?n:void 0}
function p(){if(e.By(`291584251`))return`ssh2`;let t=n();return t===void 0?e.By(`3946462706`)?`openssh`:`ssh2`:t}
function u(){return n()===void 0}
```
</details>

⇒ On a public release build, `CLAUDE_DESKTOP_SSH_TRANSPORT=openssh` is a **no-op**.
The gate waits up to 5s (`a=5e3`) for flags to settle, showing "Loading settings…".
Telemetry `desktop_ssh_connected` reports `ssh_transport` and `ssh_transport_flag_state`
(`fresh` | `cached` | `none`).

### `ProxyCommand` is supported, `ProxyJump` is not 🔬

The `ssh2` path parses `~/.ssh/config` (it logs how many `identityFiles` it resolved) and
honors `ProxyCommand`, spawning it as `sh -c <command>` and using its stdio as the socket.
It expands `%h`, `%p`, `%r`, `%n`. `ProxyJump` throws:

> `SSH host <host> uses ProxyJump (<value>), which is not yet supported. Consider using ProxyCommand instead.`

⚠️ `sshHostAllowlist` validates only the **resolved** `HostName`. The bundle itself warns
that a `ProxyCommand`/`ProxyJump` can therefore reach elsewhere — its own comment points at
`assertResolvedSshTargetAllowed` for the threat model.

### Desktop logs every SSH attempt 🔬

`~/Library/Logs/Claude/ssh.log` — full `ssh2` packet trace (`Outbound: Sending
USERAUTH_REQUEST (...)`, `Inbound: Received USERAUTH_FAILURE (...)`), plus
`[RemoteServerController]` connect/reconnect/flap decisions and `[BinaryDeployment]`.
Sibling logs: `main.log`, `mcp.log`, `coworkd.log`, `cowork_vm_{node,swift}.log`.

Reconnect behavior seen there: auth failures abort auto-reconnect after **1** attempt
unless live processes exist; repeated drops trigger flap detection with exponential
backoff (`FLAP_BACKOFF_BASE_MS`, `FLAP_BACKOFF_CAP_MS`, `FLAP_WINDOW_MS`).

### Other Desktop env vars found 🔬

`CLAUDE_DESKTOP_IS_NEST_BUILD`, `CLAUDE_DESKTOP_BACKGROUND_LAUNCH`,
`CLAUDE_DESKTOP_GITHUB_MCP_BINARY`, `CLAUDE_DESKTOP_LOCAL_FRAME_SHELL`,
`CLAUDE_DESKTOP_RESOLVING_ENVIRONMENT`.

### Recipe

```sh
ASAR=/Applications/Claude.app/Contents/Resources/app.asar
rg --text --only-matching --no-filename '.{300}<symbol>.{600}' "$ASAR" | head
```

---

## 2.1.246

Recorded **2026-08-25** on the veLinux devbox.

```
Running: native (2.1.246)
Commit:  1ba9d2211ae1
Platform: linux-x64
Path:    ~/.local/share/claude/versions/2.1.246
```

### Claude in Chrome: what actually turns it on

The question that produced this section: can a `claude remote-control` server give its
spawned sessions the browser tools? There is no flag for it, so the answer had to come
out of the binary.

🧪 The subcommand rejects the flag outright:

```
$ claude remote-control --chrome
Error: Unknown argument: --chrome
```

🔬 `--chrome` and `--no-chrome` are registered on the **top-level** command only:

```js
.option("--chrome","Enable Claude in Chrome integration")
.option("--no-chrome","Disable Claude in Chrome integration")
```

🧪 So `claude --chrome --remote-control [name]` parses — but that is the single-session
form. The multi-session server (`claude remote-control` / `claude rc`) has no spelling for
it. 📖 anthropics/claude-code#74671 asks for exactly this and is open.

#### The enable predicate 🔬

*Un-minified.* The helpers `E()`,
`d()`, and `_()` are the chunk's own; `E()` is an OAuth-scope check and `d()` reads the
global config. **`_()` I did not resolve** — it is a negative guard that sits between the
env var and the config key.

```js
function isClaudeInChromeEnabled(flagValue) {          // was: Je(e)
  // 1. OAuth scope. The message names the accepted scopes, which is the useful part.
  if (!hasAcceptedOAuthScope()) {
    log("[Claude in Chrome] Disabled: OAuth token has no scope accepted by " +
        "/api/oauth/validate (needs user:profile, user:office, or user:ccr_inference; " +
        "env-var and setup-token sessions default to user:inference only)")
    return false
  }
  // 2. The CLI flag, both ways.
  if (flagValue === true)  return true                 // --chrome
  if (flagValue === false) return false                // --no-chrome
  // 3. The environment variable, both ways. CFC = Claude For Chrome.
  if (env.CLAUDE_CODE_ENABLE_CFC === true)  return true
  if (env.CLAUDE_CODE_ENABLE_CFC === false) return false
  // 4. An unresolved guard.
  if (unresolvedGuard()) return false
  // 5. The /chrome menu's "Enabled by default" toggle, from the global config.
  const config = getGlobalConfig()
  if (config.claudeInChromeDefaultEnabled !== undefined)
    return config.claudeInChromeDefaultEnabled
  return false
}
```

<details><summary>Original minified form, as it appears in the binary</summary>

```js
function Je(e){if(!E())return i("[Claude in Chrome] Disabled: OAuth token has no scope accepted by /api/oauth/validate (needs user:profile, user:office, or user:ccr_inference; env-var and setup-token sessions default to user:inference only)"),!1;if(e===!0)return!0;if(e===!1)return!1;if(m.CLAUDE_CODE_ENABLE_CFC===!0)return!0;if(m.CLAUDE_CODE_ENABLE_CFC===!1)return!1;if(_())return!1;let o=d();if(o.claudeInChromeDefaultEnabled!==void 0)return o.claudeInChromeDefaultEnabled;return!1}
```

</details>

⇒ **`CLAUDE_CODE_ENABLE_CFC=1` is the flag's replacement for any command that will not take
`--chrome`.** A `remote-control` server started with it in its environment passes it to every
child session it spawns, since 📦 `sessionRunner.ts` spawns plain child `claude` processes.

⚠️ Not verified end-to-end here: the devbox has no Chrome extension installed, so no session
on it has actually wired the MCP server. 🧪 What was verified is that the variable reaches the
server process (`/proc/<pid>/environ` on three restarted `claude remote-control` servers).

⚠️ Precedence detail worth keeping: the env var is read **before** the config key, and both
`true` and `false` are honoured at each step. `CLAUDE_CODE_ENABLE_CFC=false` therefore beats
the `/chrome` toggle, and `--no-chrome` beats the env var.

#### Wiring, and what suppresses it 🔬

*Un-minified* from the startup path. `parsedOptions` is Commander's option object.

```js
const chromeEnabled =
  isClaudeInChromeEnabled(parsedOptions.chrome) && secondGate()

const deniedByPolicy   = isMcpServerDenied(serverName, serverConfig())
const enterpriseBlocks = hasEnterpriseMcpConfig() || deniedByPolicy

// Note both skips require the opt-in to have been IMPLICIT: an explicit --chrome or
// CLAUDE_CODE_ENABLE_CFC=1 does not take these branches.
const skipForPolicy =
  chromeEnabled && parsedOptions.chrome !== true &&
  env.CLAUDE_CODE_ENABLE_CFC !== true && enterpriseBlocks

const skipForSafeMode =
  chromeEnabled && parsedOptions.chrome !== true &&
  env.CLAUDE_CODE_ENABLE_CFC !== true && isSafeMode()
```

🔬 The three messages that come out of it, verbatim:

```
[Claude in Chrome] Skipping chrome wiring: blocked by enterprise MCP config or managed deniedMcpServers policy
[Claude in Chrome] Skipping chrome wiring: --safe-mode disables MCP
MCP server blocked by enterprise policy: <name>
```

⇒ Ask explicitly and a policy block becomes a **warning** rather than a silent skip: the
`skipFor*` branches are bypassed and the flow falls through to the third message.

`secondGate()` (`mo()`) is an additional condition I did not identify; three different
functions named `mo` exist in the bundle, so the name alone does not resolve it.

#### The MCP server is the binary talking to itself 🔬

```js
function getClaudeInChromeMcpServerConfig() {           // was: xe()
  return {
    type: "stdio",
    command: process.execPath,                          // the claude binary
    args: ["--claude-in-chrome-mcp"],
    scope: "dynamic",
  }
}
```

🔬 `process.argv[2] === "--claude-in-chrome-mcp"` is dispatched at the very top of the
entrypoint, before the CLI is built, to `runClaudeInChromeMcpServer` (telemetry:
`cli_claude_in_chrome_mcp_path`). A sibling argv mode `--chrome-native-host` is what the
installed native-messaging manifest points at.

🔬 Native-messaging install, done as a side effect of wiring:

```json
{
  "name": "com.anthropic.claude_code_browser_extension",
  "description": "Claude Code Browser Extension Native Host",
  "path": "<claude binary> --chrome-native-host",
  "type": "stdio",
  "allowed_origins": ["chrome-extension://fcoeoabgfenejglbffodgkkbkcdhcgfn/"]
}
```

- File name is `<name>.json`; on Windows the directory is
  `%APPDATA%` (or `<home>/AppData/Local`) + `Claude Code/ChromeNativeHost`, otherwise a
  per-browser list.
- First-time install opens `https://clau.de/chrome/reconnect` in the browser.
- 🔬 When a session runs with permissions bypassed, the MCP server is handed
  `CLAUDE_CHROME_PERMISSION_MODE=skip_all_permission_checks` in its env — the browser
  tools have their own permission mode, separate from the session's.

#### `isRemoteMode` is about **cloud** sessions, not Remote Control 🔬

Two unrelated "remote" concepts share the word, and only one of them touches Chrome.

```js
isRemoteMode: env.CLAUDE_CODE_REMOTE || isCloudSession()
```

*Un-minified*, the predicate that consumes it:

```js
function shouldSuppressChromeOffer({                    // was: to({…}), called as Sp({…})
  isSSHPending, isRemoteMode, hasTeleport, isSafeMode,
  permissionMode, isBypassPermissionsModeAvailable, teammateAgentId,
}) {
  return isSSHPending || isRemoteMode || hasTeleport || isSafeMode ||
    permissionMode === "bypassPermissions" ||
    (permissionMode === "plan" && isBypassPermissionsModeAvailable) ||
    teammateAgentId !== undefined
}
```

🔬 Its only use at the call site is `suppress ? false : offerClaudeInChrome` — it gates the
**onboarding offer**, never the tools. ⇒ A `claude remote-control` session is an ordinary
local session for Chrome purposes: the browser it drives is the one on the machine running
the server, not one on the phone that is driving the session. A **cloud** session
(`CLAUDE_CODE_REMOTE`) is the case with no local browser.

#### Config keys and tool prefixes 🔬

Global config (`~/.claude.json`) keys in this area:

```
claudeInChromeDefaultEnabled        the /chrome "Enabled by default" toggle
hasCompletedClaudeInChromeOnboarding
cachedChromeExtensionInstalled      lets startup skip a probe
chromeExtension.pairedDeviceId      a browser paired on ANOTHER device
```

🔬 The permission layer knows four tool-name prefixes for the same feature, plus a
`remote-devices` carrier:

```js
["mcp__claude-in-chrome__", "mcp__Claude_in_Chrome__",
 "mcp__remote-devices__claude-in-chrome__", "mcp__remote-devices__Claude_in_Chrome__",
 "mcp__Claude_Preview__", "mcp__Claude_Browser__", "mcp__remote-devices__Claude_Browser__"]
```

⇒ Together with `chromeExtension.pairedDeviceId`, that is the seam for driving a browser
attached to a *different* machine than the one running Claude. Not exercised here.

🔬 The `/chrome` menu's own entries: `install-extension`, `select-browser`, `reconnect`,
`toggle-default` (rendered as `Enabled by default: Yes|No`).

### Transcript token accounting — what the JSONL really records 🧪🔬📦

Findings from writing `transcript-usage.ts`, a report that re-derives `/context` and the
session cost from the raw transcript. Source and tests live in
`~/code/github.com/vegerot/coding-model-router/tools/transcript-usage.{ts,test.ts}`;
the `context-deep` skill (`~/.claude/skills/context-deep/SKILL.md`) is the wrapper.
All 🧪 claims below were re-verified on 2.1.246 against a live session transcript.

#### The shape of a conversation on disk

🧪 One session is **one JSONL file** — `~/.claude/projects/<sanitized-cwd>/<session-id>.jsonl`,
append-only, one JSON object per line, no wrapping array and no trailing comma. See
[Transcript storage](#transcript-storage) under 2.1.237 for the path transform and retention.

⇒ Append-only means the file is a **log, not a document**. Rewound branches, abandoned tool
calls, and superseded state all stay in it. The live conversation is a *subset* you have to
reconstruct (see `parentUuid` below).

🧪 Rows fall into two families. Only the first is the conversation:

| Family | `type` values | Has `uuid` / `parentUuid` / `timestamp` |
|---|---|---|
| **Conversation entries** | `user`, `assistant`, `attachment`, `system` | yes |
| **Session state** | `mode`, `last-prompt`, `ai-title`, `atis-latch`, `bridge-session`, `file-history-snapshot` | no |

🧪 Session-state rows are tiny bookmarks re-appended whenever the value changes, keyed only by
`sessionId`. A session that switched mode 11 times has 11 `mode` rows; the last one wins.

```jsonc
{"type":"mode","mode":"normal","sessionId":"d3554ff7-…"}          // permission mode
{"type":"last-prompt","lastPrompt":"…","leafUuid":"784f67ee-…"}   // resume bookmark
{"type":"ai-title","aiTitle":"Consolidate transcript usage…"}      // the picker's label
{"type":"bridge-session","bridgeSessionId":"…","lastSequenceNum":…}// Remote Control cursor
{"type":"file-history-snapshot","messageId":"…","snapshot":{…}}    // rewind/undo checkpoint
{"type":"atis-latch","atis":"v1.…"}                                // opaque token
```

⇒ `leafUuid` on `last-prompt` is the anchor `--continue` resumes from. `ai-title` is why the
session picker shows prose instead of a UUID.

##### The envelope every conversation entry carries

🧪 On 2.1.246 these keys appear on `user`, `assistant`, and `attachment` rows alike:

| Field | Why it matters |
|---|---|
| `uuid` | This entry's id |
| `parentUuid` | The entry before it. `null` only at the root |
| `type` | `user` / `assistant` / `attachment` / `system` |
| `timestamp` | ISO 8601, UTC |
| `sessionId` | Also duplicated as `session_id` on some rows |
| `version` | The Claude Code build that wrote the line — one file can span upgrades |
| `cwd`, `gitBranch` | Where the turn ran |
| `isSidechain` | `true` ⇒ a subagent wrote it, not the main loop |
| `userType` | `external` for a real person |
| `entrypoint` | How the session started (`cli`, …) |

⇒ `parentUuid` makes the file a **tree, not a list**. Walking it backwards from the last
`assistant` entry yields exactly the conversation that was last sent; any entry not on that
chain is a branch that was rewound and is still costing disk but not context.

##### Per-type payload

🧪 **`assistant`** — adds `message` (`{id, model, content[], usage}`), `effort`, and
`requestId`. `message.content` is the block array: `text`, `thinking`, `tool_use`.

🧪 **`user`** — `message.content` is either a plain **string** (a typed prompt) or a block
array holding **`tool_result`** blocks. A tool result is a *user* row, because that is how the
API models it. Extra fields worth knowing:

| Field | Meaning |
|---|---|
| `toolUseResult` | Sibling of `message`. The **full local** result record |
| `sourceToolAssistantUUID` | The `assistant` entry whose `tool_use` this answers |
| `promptId`, `promptSource` | `promptSource: "typed"` for a real keystroke prompt |
| `origin` | `{"kind":"human"}` — separates a person from a replayed/automated prompt |
| `permissionMode` | The mode in force when the prompt was sent, e.g. `auto` |
| `isMeta` | System-injected pseudo-prompt, not something the user typed |
| `isCompactSummary` | This row is a compaction summary standing in for older turns |

⚠️ 🧪 **`toolUseResult` is not what the model saw.** It is the untruncated local record;
`message.content` holds the possibly-truncated version actually sent. Measured in one session:
138,028 bytes of `toolUseResult` against 108,754 bytes of matching `content` (1.27x), and a
single `Bash` row where a large output was spilled to a file stored **32,061 bytes locally
against 2,457 sent** — 13x. A parser that reads `toolUseResult` for token accounting will
overcount, sometimes wildly.

🧪 **`attachment`** — `attachment: {type, …}`, no `message` at all. This is context Claude Code
injects around the conversation: `skill_listing`, `deferred_tools_delta`, `async_hook_response`,
`total_tokens_reminder`, and more. Field names differ per subtype.

🧪 **`system`** — local notices, keyed by `subtype` (`local_command`, `stop_hook_summary`,
`turn_duration`), usually `isMeta: true`. Carries `level` (`info` / `suggestion`) and subtype
specific fields such as `durationMs`, `messageCount`, `hookErrors`, `toolUseID`.

##### What actually fills the file

🧪 One 498KB session, by row type:

```
type                     rows      bytes
user                       26    260,235   ← tool results + toolUseResult duplication
attachment                117    128,051
assistant                  38     86,133
last-prompt                10      3,243
bridge-session             11      2,926
atis-latch                 10      2,710
system                      3      2,452
ai-title                   10      1,320
mode                       11        902
file-history-snapshot       3        705
```

⇒ `user` rows dominate, and they are almost entirely tool output, not typing. `assistant` rows
are a sixth of the file despite being the only ones that cost output tokens.

⇒ **File size is a bad proxy for context cost**, in both directions: `toolUseResult` inflates
it, while the system prompt, tool definitions, memory, and skills cost tokens and appear
nowhere.

#### One API response writes many JSONL lines — dedupe by `message.id`

🧪 Claude Code writes **one line per content block**, and every one of those lines repeats
the *same* `message.usage` object. A thinking + text + tool_use turn is 3 lines, all carrying
the full token count of the request.

```sh
jq -r 'select(.type=="assistant") | .message.id' "$T" | sort | uniq -c | sort -rn | head
#       3 msg_011CeQ8m8x1nasj2RkdABA9C
#       3 msg_011CeQ8kUeuEQCjmsFAYA8X2
```

⇒ Summing `usage` per line **overcounts by 2-3x**. Dedupe on `message.id` first. In the
session that produced this note, 26 assistant lines were 9 real API messages.

⇒ `model: "<synthetic>"` marks a local notice (an error, a cancel, an interrupt) that no API
call produced. Its `usage` is all zeros, but it still occupies an `assistant` line. Skip it.

#### The `usage` block carries more than the four public counters

🧪 A real 2.1.246 `message.usage`, reformatted:

```jsonc
{
  "input_tokens": 2,
  "cache_creation_input_tokens": 1557,
  "cache_read_input_tokens": 86802,
  "output_tokens": 612,
  "output_tokens_details": { "thinking_tokens": 117 },
  "server_tool_use": { "web_search_requests": 0, "web_fetch_requests": 0 },
  "service_tier": "standard",
  // The TTL split. A 1h write costs 2x input, a 5m write 1.25x, so the total alone
  // is not enough to price a message.
  "cache_creation": { "ephemeral_1h_input_tokens": 1557, "ephemeral_5m_input_tokens": 0 },
  "inference_geo": "not_available",
  // Per-request breakdown when one assistant turn made several API round trips.
  "iterations": [ { "input_tokens": 2, "output_tokens": 612, "type": "message", /* ... */ } ],
  // "fast" here is /fast mode, which bills at a premium tier. Recorded per message.
  "speed": "standard"
}
```

⇒ `thinking_tokens` is a **subset** of `output_tokens`, not an addition. Answer tokens are
`output_tokens - thinking_tokens`.

⇒ Older transcripts have `cache_creation_input_tokens` but no `cache_creation` split. Charge
those at the 5m rate.

#### Thinking is billed but stored empty

🧪 On Opus 5 every stored `thinking` block has `thinking: ""` and a non-empty `signature`:

```sh
jq -r '.message.content[]? | select(.type=="thinking")
       | "thinking_len=\(.thinking|length) sig_len=\(.signature|length)"' "$T"
# thinking_len=0 sig_len=488
# thinking_len=0 sig_len=2440
```

⇒ Any tool that measures context by reading block text reports **0 thinking tokens** while
the API billed thousands. The signature is kept so the block can be replayed; the reasoning
text is not. Do not read a `0` here as "thinking was free".

#### Where the per-message context size comes from

🧪 `effort` (`low | medium | high | xhigh | max`) sits on the `assistant` row, not inside
`message`. It is the only place the reasoning effort of a single message is recorded.

⇒ The context Claude Code held for one request is
`input_tokens + cache_read_input_tokens + cache_creation_input_tokens` of that assistant
message. There is no separate "context size" field.

#### Context estimation: 4 bytes per token, and a flat 2000 for images

📦 `src/services/tokenEstimation.ts:203` — un-minified, this is the whole estimator:

```ts
export function roughTokenCountEstimation(content: string, bytesPerToken: number = 4): number {
  return Math.round(content.length / bytesPerToken)
}
```

📦 `bytesPerTokenForFileType()` (same file) drops that to **2** for `json`, `jsonl`, and
`jsonc`, with the reason recorded: "Dense JSON has many single-character tokens (`{`, `}`,
`:`, `,`, `"`) which makes the real ratio closer to 2 rather than the default 4." The
comment says an underestimate "can let an oversized tool result slip into the conversation".

📦 `roughTokenCountEstimationForBlock()` (`tokenEstimation.ts:391`) returns a **flat 2000**
for `image` and `document` blocks, and the comment explains why the catch-all must not see
them: "a 1MB PDF is ~1.33M base64 chars → ~325k estimated tokens, vs the ~2000 the API
actually charges."

⇒ So `/context` image and PDF numbers are a constant, not a measurement. Real cost is
`⌈w/28⌉ × ⌈h/28⌉` patches after the documented downscale — measurable exactly from the PNG
IHDR / JPEG SOF / GIF / WebP header in the stored base64, which is what `transcript-usage.ts`
does.

⇒ `tool_use` is estimated as `name + jsonStringify(input)`, `tool_result` recurses into its
own `content`, and anything unrecognized falls through to `jsonStringify(block)`.

#### Hook stdout is local — only two fields reach the model

🧪 An `async_hook_response` attachment stores `stdout`, `stderr`, `exitCode`, `processId`,
`toolUseID`, `durationMs`. **None of that is sent.** Only
`response.systemMessage` and `response.hookSpecificOutput.additionalContext` are.

🧪 Measured: 52 `async_hook_response` attachments in one session, **0 tokens** of context.

⇒ A chatty hook is free as long as it stays silent in `response`. This contradicts the
intuition that hook output costs context.

#### Attachment types are where the invisible context lives

🧪 `type: "attachment"` entries, by subtype, from one 2.1.246 session:

```
attachment subtype          entries   tokens
skill_listing                     1    3,844
deferred_tools_delta              1    2,529
mcp_instructions_delta            1      784
agent_listing_delta               1      637
total_tokens_reminder             7      153
hook_success                      1       27
auto_mode                         1        6
async_hook_response              52        0
```

⇒ `skill_listing` and `deferred_tools_delta` together cost ~6.4k tokens at session start,
before any work happens. That is the price of installed skills plus the deferred-tool roster.

🧪 `total_tokens_reminder` is the mechanism behind the budget line the model sees:
`{"type":"total_tokens_reminder","text":"<total_tokens>14912564 tokens left</total_tokens>"}`.

#### Two thirds of a real context is not in the transcript

🧪 Live composition of the session that produced this note, at 91,545 tokens of context:

```
actual context:      91,545
estimated messages:  31,146  (34%)
unmeasured:          60,399  (66%)  = system prompt + tool defs + memory + skills + estimate error
```

⇒ The transcript stores the conversation, never the request preamble. System prompt, tool
definitions, `CLAUDE.md` memory, and skill bodies are reconstructed nowhere in the file, so
any transcript-derived report can only show them as a residual. That residual also absorbs
every error in the 4-bytes-per-token estimate, so do not quote it as exact.

⇒ Practical consequence: a session that "feels full" early is usually paying the fixed
preamble, not the messages. Trimming tool results helps the 34%, not the 66%.

#### Recipe

```sh
# The current session's transcript. CLAUDE_CODE_SESSION_ID is set in every session.
T="$(fd --type f "${CLAUDE_CODE_SESSION_ID}.jsonl" ~/.claude/projects)"

# Real API message count, not line count.
jq -r 'select(.type=="assistant" and .message.model != "<synthetic>") | .message.id' "$T" \
  | sort -u | wc -l

# Everything above, as a report.
transcript-usage "$T"          # add --json to compute on the numbers
```

⚠️ Claude Code transcripts only. Codex, Trae CLI, and opencode use a different JSONL shape
(`response_item` / `session_meta` events, no `type: "user"` / `"assistant"` with a `message`
field), so pointing a Claude-Code parser at one silently undercounts instead of erroring.

### Computer use: `--computer-use-mcp` is an entrypoint, not a switch 🔬📦🧪📖

Recorded **2026-08-26** on the work MacBook, same version (2.1.246).

The question: is there a config setting that permanently enables computer use, the way
`permissions.defaultMode` permanently enables bypass mode? Answering it from `src/` alone
produced a **wrong answer**, so the correction matters more than the finding.

**`--computer-use-mcp` does not enable anything.** 📦 `src/entrypoints/cli.tsx:86` matches it
positionally — `process.argv[2] === '--computer-use-mcp'` — and dispatches to
`runComputerUseMcpServer()`. It is the subprocess entrypoint for the MCP server itself, written
into the child args by `src/utils/computerUse/setup.ts:36`. Running `claude --computer-use-mcp`
by hand just starts a bare stdio MCP server. It is the same shape as the neighbouring
`--chrome-native-host` branch.

Amusingly, that spawn never happens: `setup.ts` says the `command`/`args` are *"never spawned —
client.ts intercepts by name and uses the in-process server. The config just needs to exist with
type 'stdio' to hit the right branch."* The MCP wrapper is not ceremony either — the comment
notes the API backend detects `mcp__computer-use__*` tool names and injects a CU availability
hint into the system prompt, which built-in tool names would not trigger.

**How it is actually enabled** 📖🧪 — `/mcp` → select `computer-use` → **Enable**. That persists
**per project**, in `~/.claude.json`, not `settings.json`:

```json
"projects": {
  "/path/to/project": { "enabledMcpServers": ["computer-use"] }
}
```

🧪 Confirmed by reading `~/.claude.json` directly: four projects carried the entry, and the
`mcp__computer-use__*` tools (24 of them) loaded into the running session. There is no global
key — `enabledMcpjsonServers` governs `.mcp.json` servers, not this built-in one.

#### ⚠️ Where `src/` is stale — and how the binary check went wrong

📦 `src/utils/computerUse/gates.ts` describes an **ant-only dogfooding gate**: GrowthBook
`tengu_malort_pedway` defaulting to `enabled: false`, a Max/Pro subscription check, and an
`ALLOW_ANT_COMPUTER_USE_MCP=1` escape hatch for ants whose shell inherited monorepo dev config
(detected via `MONOREPO_ROOT_DIR`).

📖 That is no longer the shipping state. Computer use is a **public research preview** — macOS
only in the CLI, Pro or Max, claude.ai auth (not Bedrock/Vertex/Foundry), interactive sessions
only, v2.1.85+. See <https://code.claude.com/docs/en/computer-use>.

🔬 The trap: `strings` on the installed 2.1.246 still finds both gate names.

```bash
BIN=~/.local/share/claude/versions/2.1.246
for s in computer-use-mcp tengu_malort_pedway ALLOW_ANT_COMPUTER_USE_MCP request_access; do
  printf '%-32s %s\n' "$s" "$(strings "$BIN" | grep --count --fixed-strings "$s")"
done
# computer-use-mcp                 3
# tengu_malort_pedway              2
# ALLOW_ANT_COMPUTER_USE_MCP       2
# request_access                   32
```

Those hits were read as *confirming* the snapshot's ant-only story. They do not. **A live string
proves the code exists, not that it is the path taken** — a shipped feature and the remains of
its rollout gate coexist happily in one binary. This is the counterpart to the
`switch-models-on-flag` failure recorded above: there the binary was never checked, here it was
checked and misread.

📖 `CHANGELOG.md` had the tell, and a too-narrow grep hid it — a single line, *"Fixed
`switch_display` in the computer-use tool returning 'not available in this session' on
multi-monitor setups"*. A **bugfix for a user-facing tool is evidence the tool ships.** When
`src/` says a feature is gated off, grep the changelog wide before repeating it.

#### 🚪 A gateway hides it even when it is enabled 🧪📖

Recorded **2026-10-27** in a Claude Desktop Code-tab session (2.1.311) running through the
local gateway (`ANTHROPIC_BASE_URL=http://127.0.0.1:8317`, auth via `ANTHROPIC_AUTH_TOKEN`).

🧪 `~/.claude.json` still had `"enabledMcpServers": ["computer-use"]` for that project, yet the
session had **zero** `mcp__computer-use__*` tools — not in the tool list, not deferred, not
findable by ToolSearch. The same Desktop reported *"Remote Control isn't available in this
deployment"*, another sign the app treats a gateway as a non-claude.ai deployment.

📖 That matches the docs' eligibility rule: claude.ai authentication on a Pro or Max plan. The
per-project enable flag is necessary but not sufficient — the eligibility check runs first and
the server is simply never registered.

**The code is installed; two gates hide it.** 🔬 The 2.1.311 binary still carries the whole
server (`computer-use.lock`, `request_access`, *"Claude is using your computer"*), and the
Desktop bundle ships `@ant/claude-swift/build/Release/computer_use.node`. Desktop's log shows
it loading (`computer_use.node required in 7ms`).

🔬 **CLI gate** (2.1.311, decompiled): not HIPAA **and** subscription tier is `max` or `pro`
**and** GrowthBook `tengu_malort_pedway.enabled`. Both halves fail in a gateway session:

- The tier comes from the claude.ai OAuth token. `src/utils/auth.ts` `isAnthropicAuthEnabled()`
  returns false when `ANTHROPIC_AUTH_TOKEN` is set, unless the entrypoint is exactly
  `claude-desktop`. The 3P Desktop launches the CLI as `CLAUDE_CODE_ENTRYPOINT=claude-desktop-3p`,
  so the exemption does not apply and the tier is `null`.
- The 3P Desktop also sets `DISABLE_GROWTHBOOK=1`, so the flag falls back to its default,
  `enabled: false`. (The same variable is why Remote Control says it is unavailable.)

🔬 **Desktop gate** (3.6556.2): platform supported **and** not HIPAA **and** GrowthBook
`chicago_config.enabled` **and** the user setting `chicagoEnabled`. The setting was `true` in
`~/Library/Application Support/Claude/config.json`. The flag was the blocker:
`~/Library/Logs/Claude/main.log` logged `enabled=true` through 2026-09-04, while Desktop was
signed in to claude.ai, and `enabled=false` on every launch from 2026-09-10 onward. On
2026-10-26 the log shows OAuth refresh failing and *"User is logged out"*. 🤔 Inferred, not
proven: GrowthBook now evaluates this install anonymously, and anonymous evaluation is off.

🔎 Web search found no public report of computer use through a gateway. The closest is
anthropics/claude-code#43931, where an Anthropic maintainer restates the Pro/Max + `/mcp` rule
and notes that telemetry-disabling env vars block feature checks.

### `permissions.defaultMode: "bypassPermissions"` replaces the CLI flag 📦

📦 `src/utils/permissions/permissionSetup.ts:722` builds `orderedModes` in this precedence:

```
--dangerously-skip-permissions  →  --permission-mode  →  settings permissions.defaultMode
```

`bypassPermissions` is pushed straight from settings, so the flag is **not** a prerequisite for
the settings path — despite the SDK-side error text in `cli/print.ts:4595` ("…because the
session was not launched with `--dangerously-skip-permissions`"), which guards only *runtime*
`setMode` requests. `bypassPermissions` is a member of `EXTERNAL_PERMISSION_MODES`
(`src/types/permissions.ts:16`), so it is valid in `settings.json`.

Two things suppress it:

- `permissions.disableBypassPermissionsMode: "disable"`, or the Statsig gate
  `tengu_disable_bypass_permissions_mode` — the gate outranks settings, and each produces a
  different notification string.
- `CLAUDE_CODE_REMOTE` — only `acceptEdits`, `plan`, and `default` survive there. The comment
  explains why: `bypassPermissions` "would otherwise silently grant full access in a remote
  environment". It logs `tengu_ccr_unsupported_default_mode_ignored` and falls through.

The companion key `skipDangerousModePermissionPrompt: true` suppresses the one-time acceptance
screen. 📦 `settings.ts:882` reads it from **user, local, flag, and policy** settings only —
project settings are deliberately excluded, the same anti-RCE reasoning as `hasAutoModeOptIn()`
directly below it.

🧪 Practical note on macOS: if `~/.claude/settings.json` is a dotfiles symlink, BSD `sed -i`
refuses it outright — *"in-place editing only works for regular files"*. Resolve with
`readlink -f` and edit the real file.

### Shell snapshots: how your rc file reaches the Bash tool 📦🧪

Recorded **2026-08-26** on the work MacBook, same version (2.1.246).

The Bash tool does **not** run `.zshrc` per command. Once per session Claude Code builds a
*shell snapshot* and every Bash call sources it.

📦 `src/utils/bash/ShellSnapshot.ts:456` — the snapshot shell is spawned as a login shell with
three variables forced in:

```js
execFile(binShell, ['-c', '-l', snapshotScript], {
  env: {
    ...(process.env.CLAUDE_CODE_DONT_INHERIT_ENV ? {} : subprocessEnv()),
    SHELL: binShell,
    GIT_EDITOR: 'true',
    CLAUDECODE: '1',
  },
  timeout: SNAPSHOT_CREATION_TIMEOUT,
  maxBuffer: 1024 * 1024,
})
```

**`CLAUDECODE=1` is set while the user's rc file is being read.** That makes it the supported
hook for "define this alias only in my real terminal" — e.g. keeping `alias rm='rm -i'` out of
Claude's non-TTY shell, where the `-i` prompt has nobody to answer it.

📦 `getConfigFile()` chooses the rc file by shell name only: `.zshrc` if the path contains `zsh`,
`.bashrc` if it contains `bash`, otherwise `.profile`. 📦 `getUserSnapshotContent()` then emits
three sections:

| Section | zsh | bash |
|---|---|---|
| `# Functions` | `typeset +f`, filtered by `grep -vE '^_[^_]'`, each dumped with `typeset -f` | `declare -F`, same filter, base64-encoded per function |
| `# Shell Options` | `setopt \| sed 's/^/setopt /'` | `shopt -p`, `set -o`, plus `shopt -s expand_aliases` |
| `# Aliases` | `alias \| sed 's/^alias //g' \| sed 's/^/alias -- /' \| head -n 1000` | same (with a `winpty` filter on msys/cygwin) |

⚠️ Note the **`head -n 1000` cap** on aliases, and the same cap on shell options. A very large rc
file can silently lose the tail.

🧪 On this machine the snapshot is `~/.claude/shell-snapshots/snapshot-zsh-<ms>-<id>.sh`, 4075
lines. Two traps when reading one:

- It **opens with `unalias -a 2>/dev/null || true`**, then re-adds everything. The snapshot is
  authoritative — nothing survives from outside it.
- Aliases are written as `alias -- rm='rm -i'`. Grepping a snapshot for `alias rm` returns
  nothing and looks like evidence the alias came from elsewhere.

🧪 The snapshot is built at session start, so an rc-file change does not affect the session that
is already running. Restart `claude`.

🧪 Reproducing the capture exactly, to test an rc-file guard without restarting:

```sh
CLAUDECODE=1 SHELL=/bin/zsh GIT_EDITOR=true /bin/zsh -c -l \
  'source ~/.zshrc >/dev/null 2>&1; alias | grep "^rm="'
```

⚠️ Test the **unset** branch too. A guard written `[ -z "$CLAUDECODE" ]` is fatal under `nounset`
(`CLAUDECODE: parameter not set`), which aborts the sourced file and silently discards every
alias defined below it. Use `${CLAUDECODE:-}`.

## 2.1.250

Recorded **2026-08-28** on the veLinux devbox, against
`~/.local/share/claude/versions/2.1.250` (224 MB). The active symlink had already moved to
2.1.251 by the time this was written up; the offsets below are for 2.1.250.

### The machine name at claude.ai/code is `os.hostname()`, full stop 🔬

The question: the environment list shows the box as `n251-236-182`. Can it say `devbox`?

🔬 `machineName` appears at 5 byte offsets and `machine_name` at 3. They are one path, with
nothing between the read and the wire:

```js
// 194865608 — the bridge chunk's import
import { hostname as or } from "os";

// 194935815 (`claude remote-control`) and 194947187 (the in-session bridge)
let lt = or();
let C = { dir: P, machineName: lt, machineId: Gt, branch: pt, gitRepoUrl: dt, ... };

// 194866944 — registration
rt.post(`${e.baseUrl}/v1/environments/bridge`, {
  machine_name: o.machineName,
  ...(o.machineId != null && { machine_id: o.machineId }),
  directory: o.dir, branch: o.branch, git_repo_url: xY(o.gitRepoUrl), ...
})
```

⇒ **No setting, no config key, no flag.** 🔬 `grep -E 'CLAUDE_[A-Z_]*MACHINE[A-Z_]*'` over the
whole binary returns nothing, so no env var overrides it either.

⚠️ `machine_id` is not the display name. It comes from `getOrCreateRemoteControlMachineId`
(`chunk-yvtrda2c.js`), awaited and persisted, and is independent of the hostname.

🎣 Two flags look like the answer and are not: `--name` sets the **session** title, and
`--remote-control-session-name-prefix` (env `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX`) sets
the **session** name prefix. The prefix merely *defaults* to the hostname, which is what makes
it look right. Both are already in the 2.1.237 flag table above.

⇒ To rename the machine you must change what `gethostname(2)` returns:
`sudo hostnamectl set-hostname devbox` system-wide, or give the bridge its own UTS namespace.

### Faking the hostname for one process 🧪

🧪 The single-`unshare` form does **not** work:

```
$ unshare --user --uts --map-current-user bash -c 'hostname devbox'
CapPrm: 0000000000000000
CapEff: 0000000000000000
hostname: you must be root to change the host name
```

⇒ Mapping to your own UID keeps **no capabilities**, so `CAP_SYS_ADMIN` is unavailable and the
UTS namespace is useless. 🧪 `--map-auto` also fails on this box:
`unshare: failed to execute newuidmap: No such file or directory`.

🧪 Nesting works. Set the hostname as fake root, then map back to the real UID:

```bash
unshare --user --uts --map-root-user bash -c "
  hostname devbox
  exec unshare --user --map-user=$(id -u) --map-group=$(id -g) \
    claude remote-control
"
# → hostname=devbox uid=1001 owner=max.coplan
```

The UTS namespace survives the inner `unshare`; the fake root does not. Without the inner one
the process runs as UID 0 and `stat -c %U ~/.claude/settings.json` reports `root`.

### Reading a 224 MB binary without timing out ⚙️

🧪 `grep -a -o -E '.{600}machineName.{600}'` on this binary exceeds the 120 s Bash-tool timeout.
The working method is two steps:

```sh
timeout 110 grep --byte-offset --only-matching --text 'machineName' 2.1.250
dd if=2.1.250 bs=1 skip=$((OFFSET-500)) count=1000 2>/dev/null
```

⇒ `grep -abo` for the bare literal is fast; the context window comes from `dd`. Bounding the
offsets with `awk -F: '$1>194000000 && $1<195400000'` keeps the hits to one chunk — the bundle
is concatenated modules, so nearby offsets are the same module.

---

## 2.1.251

Recorded **2026-08-28** on the ByteDance work MacBook.

```
Running: native (2.1.251)
Commit:  37534ac596d8
Platform: darwin-arm64
Path:    ~/.local/share/claude/versions/2.1.251
```

The question that produced this section: *which flags and env vars make Claude Code more
powerful?* Everything below is un-minified.

### Settings load order

🔬 The source list is a literal array in the binary:

```js
["userSettings", "projectSettings", "localSettings", "flagSettings", "policySettings"]
```

`--settings <file-or-json>` is `flagSettings`. It sits **after** the three on-disk scopes, so
it merges over `~/.claude/settings.json` and overrides only the keys it names.
`policySettings` still outranks it. A `--settings` JSON string is therefore additive, not a
replacement — worth knowing before telling someone to re-pass their whole config.

### `ultracode` is a settings key, not an `--effort` value

🔬 `--effort` is registered with `(low, medium, high, xhigh, max)`. `ultracode` is not among
them. Its own strings say where it lives:

```
Whether ultracode (xhigh effort plus standing dynamic-workflow orchestration) is active for
the session. Set per session via the `ultracode` settings key (--settings or
apply_flag_settings).

- ultracode: xhigh + dynamic workflow orchestration (this session only)

apply_flag_settings: ultracode is not available for this session (dynamic workflows are off,
or the model / your organization does not allow xhigh effort)
```

So the spelling is `--settings '{"ultracode":true}'`, and it is scoped to one session by
design. 🔬 A sibling string shows Remote Control may change only two effort-related keys:
`cannot be changed over Remote Control (only effortLevel and ultracode can)`.

### `--betas` has a one-entry allowlist

🔬 Un-minified from the binary:

```js
// The beta descriptor factory: every beta is {name, header}.
function beta(name, header) { return Object.freeze({ name, header }) }

const LONG_CONTEXT = beta("long_context", "context-1m-2025-08-07")

// The ENTIRE allowlist for user-supplied betas — one member.
const USER_SETTABLE_BETAS = new Set([LONG_CONTEXT])

// Validates --betas / ANTHROPIC_BETAS.
function validateUserBetas(requested) {                             // was: e
  if (!requested || requested.length === 0) return
  if (isNotApiKeyUser()) {
    console.warn("Warning: Custom betas are only available for API key users. Ignoring provided betas.")
    return
  }
  const { allowed, disallowed } = partition(requested)
  for (const beta of disallowed)
    console.warn(`Warning: Beta header '${beta}' is not allowed. `
               + `Only the following betas are supported: ${[...USER_SETTABLE_BETAS].join(", ")}`)
  return allowed.length > 0 ? allowed : undefined
}
```

Two gates, either of which is fatal for a subscription user: API-key-only, and an allowlist
holding just `context-1m-2025-08-07`. 🔬 The binary contains ~30 other beta header strings
(`effort-2025-11-24`, `advanced-tool-use-2025-11-20`, `structured-outputs-2025-12-15`,
`agent-memory-2026-07-22`, `interleaved-thinking-2025-05-14`, `context-management-2025-06-27`,
`per-turn-control-2026-07-01`, …) but Claude Code selects those per model itself. They cannot
be forced from the command line.

`ANTHROPIC_BETAS` is the env-var form and is appended through the same path.

### IDE auto-connect: `--ide` is usually redundant

🔬 Un-minified:

```js
// Decides whether to attach to an IDE at startup.
function shouldAutoConnectIde(ideFlag = false) {                    // was: e
  // An explicit false env var is an absolute veto.
  if (env.CLAUDE_CODE_AUTO_CONNECT_IDE === false) return false
  return Boolean(
    config().autoConnectIde                 // the /config toggle
    || ideFlag                              // the --ide flag
    || isSupportedIdeTerminal()             // running INSIDE VS Code/JetBrains
    || env.CLAUDE_CODE_SSE_PORT !== undefined
    || env.CLAUDE_CODE_AUTO_CONNECT_IDE === true
  )
}
```

The `isSupportedIdeTerminal()` branch means a session launched from an IDE's integrated
terminal connects with no flag at all. `--ide` only matters from an outside terminal (iTerm,
Ghostty, tmux). 📖 CHANGELOG 5588 added `CLAUDE_CODE_AUTO_CONNECT_IDE=false` as the opt-out,
which confirms auto-connect is the default in that case.

### Bash auto-backgrounding, and the variable that actually caps it

📖 A long-standing entry: *"Auto-background long-running bash commands instead of killing
them. Customize with `BASH_DEFAULT_TIMEOUT_MS`"*. 🔬 The constants:

```js
const DEFAULT_BASH_TIMEOUT_MS = 120_000   // 2 min
const MAX_BASH_TIMEOUT_MS     = 600_000   // 10 min
const MIN_AUTO_BACKGROUND_MS  = 2_000

function defaultBashTimeout(env = process.env) {       // was: aye
  const raw = env.BASH_DEFAULT_TIMEOUT_MS
  if (raw) { const n = parseInt(raw); if (!isNaN(n) && n > 0) return n }
  return DEFAULT_BASH_TIMEOUT_MS
}

function maxBashTimeout(env = process.env) {
  const raw = env.BASH_MAX_TIMEOUT_MS
  if (raw) { const n = parseInt(raw); if (!isNaN(n) && n > 0) return Math.max(n, defaultBashTimeout(env)) }
  return Math.max(MAX_BASH_TIMEOUT_MS, defaultBashTimeout(env))
}
```

⚠️ `BASH_DEFAULT_TIMEOUT_MS` sets only the **default**; the model may still request up to
`maxBashTimeout()` per call. The variable that imposes a ceiling is not in `--help`:

```js
// Clamps a per-call timeout so a stalled command backgrounds sooner.
function effectiveBashTimeout({ requestedTimeoutMs, isMainAgent, canAutoBackground, env = process.env }) {
  // Subagents and non-backgroundable calls are exempt.
  if (!isMainAgent || !canAutoBackground) return requestedTimeoutMs
  const raw = env.CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS
  if (!raw) return requestedTimeoutMs
  const configured = parseInt(raw)
  if (isNaN(configured) || configured <= 0) return requestedTimeoutMs
  // Never below the 2s floor, never above what the caller asked for.
  return Math.min(requestedTimeoutMs, Math.max(configured, MIN_AUTO_BACKGROUND_MS))
}
```

So `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS=45000` forces every foreground Bash call in the
main agent to background after 45 s, overriding a larger `timeout` the model passed. This is
the knob for "let Claude keep thinking while a stalled command runs" — `BASH_DEFAULT_TIMEOUT_MS`
is not, because it is overridable per call.

🔬 Related names, all present in the binary:

| Env var | Effect |
|---|---|
| `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | Hard ceiling on main-agent Bash timeout; floor 2000 ms |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | 📖 Same for MCP tool calls; default 2 min |
| `CLAUDE_AUTO_BACKGROUND_TASKS` | Gates the worker check-in path below |
| `CLAUDE_CODE_AUTO_BACKGROUND_WORKER_CHECKIN_SECONDS` | Check-in cadence; read only when the above is set |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | 📖 Disables auto-backgrounding and Ctrl+B entirely |

🔬 The check-in resolver, showing the dependency:

```js
function workerCheckinMs() {                          // was: oWt
  let seconds
  if (isCoordinator()) seconds = env.CLAUDE_CODE_COORDINATOR_WORKER_CHECKIN_SECONDS
  else if (env.CLAUDE_AUTO_BACKGROUND_TASKS) seconds = env.CLAUDE_CODE_AUTO_BACKGROUND_WORKER_CHECKIN_SECONDS
  return seconds === undefined ? undefined : seconds * 1000
}
```

### Claude in Chrome: the env var outranks the settings key

This extends the 2.1.246 section above, which established the gate order on Linux. 🔬 The
same function in 2.1.251, un-minified:

```js
// Called with the parsed --chrome/--no-chrome value.
function chromeEnabled(chromeFlag) {                  // was: e
  // Hard block: the OAuth token must carry an accepted scope.
  if (!hasAcceptedOAuthScope()) {
    log("[Claude in Chrome] Disabled: OAuth token has no scope accepted by "
      + "/api/oauth/validate (needs user:profile, user:office, or user:ccr_inference; "
      + "env-var and setup-token sessions default to user:inference only)")
    return false
  }
  if (chromeFlag === true)  return true               // --chrome
  if (chromeFlag === false) return false              // --no-chrome
  if (env.CLAUDE_CODE_ENABLE_CFC === true)  return true
  if (env.CLAUDE_CODE_ENABLE_CFC === false) return false
  if (isOtherwiseBlocked()) return false
  const cfg = readConfig()
  if (cfg.claudeInChromeDefaultEnabled !== undefined) return cfg.claudeInChromeDefaultEnabled
  return false                                        // DEFAULT: OFF
}
```

⚠️ The important part is **downstream** of that function. Two later wiring gates read the env
var but not the settings key:

```js
// enterprise policy block
const blockedByEnterprise =
  chromeConfigured && flags.chrome !== true
  && env.CLAUDE_CODE_ENABLE_CFC !== true
  && mcpServerDenied
// → "[Claude in Chrome] Skipping chrome wiring: blocked by enterprise MCP config
//    or managed deniedMcpServers policy"

// safe/restricted mode block
const blockedBySafeMode =
  chromeConfigured && flags.chrome !== true
  && (env.CLAUDE_CODE_ENABLE_CFC !== true && isSafeMode() || isRestricted())
// → "[Claude in Chrome] Skipping chrome wiring: --safe-mode or --restricted"
```

So `CLAUDE_CODE_ENABLE_CFC=1` and `--chrome` can punch through an enterprise
`deniedMcpServers` policy and `--safe-mode`; `claudeInChromeDefaultEnabled: true` cannot.
The two are **not** interchangeable, even though `chromeEnabled()` alone makes them look it.
`--restricted` is absolute — no env var clears it.

🔬 `claudeInChromeDefaultEnabled` is a real config key (it appears in the config key list
beside `inputNeededNotifEnabled` and `agentPushNotifEnabled`) and is surfaced in `/config` as
`"Claude in Chrome enabled by default"`.

### Background-session subcommands

🧪 `--help` for each, quoted exactly — these are newly listed in `claude --help` as of 2.1.251:

```
claude attach <id>   Open the background session in this terminal. ← returns to agent view,
                     Ctrl+Z drops back to your shell. The session keeps running either way.
claude logs <id>     Print the background session's recent terminal output.
claude respawn <id>|--all
                     Restart a background session (or all of them) so it picks up the
                     current Claude binary.
claude stop <id>     Stop a background session. Its conversation is kept; resume it later
                     with `claude attach <id>`.
claude rm <id>       Delete a background session and its worktree. Unlike `stop`, works on
                     already-exited sessions.
```

🔬 `claude agents` accepts `--add-dir`, `--agent`, `--effort`, `--mcp-config`, `--model`,
`--permission-mode`, `--plugin-dir`, `--restricted`, `--setting-sources`, `--settings`,
`--strict-mcp-config`, and `--dangerously-skip-permissions` as **defaults for every session it
dispatches**, plus `--json` to print the list without a TTY.

### Subagent-related env vars

🔬 Present in the binary, all confirmed by name:

| Env var | Effect |
|---|---|
| `CLAUDE_CODE_FORK_SUBAGENT` | 📖 Forked subagents on external builds; works in `-p`/SDK since 2.1.x |
| `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | 📖 Nesting depth; default 3, set 1 to disable nesting |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 📖 As of 2.1.251 this is a *default*, not an override — an agent definition's `model:` and an explicit per-spawn model now win |
| `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` | Session-wide subagent cap |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | 📖 One implicit team per session; spawn teammates via the Agent tool's `name` |

### Effort is stored per model

🔬 `modelSettings` holds a per-model `effortLevel` that overrides the top-level one:

```json
"effortLevel": "high",
"modelSettings": {
  "claude-fable-5": { "effortLevel": "xhigh" },
  "claude-opus-5":  { "effortLevel": "xhigh" }
}
```

📖 2.1.251: *"Changed `/effort` to save your default effort level per model, so each model
keeps its own setting when you switch."* A top-level `effortLevel` alone therefore silently
applies to every model **except** those named in `modelSettings`.

🔬 Also in 2.1.251: *"Fixed Opus 5 requests failing with 'effort … is not supported when
thinking is disabled' when effort was xhigh/max and thinking was turned off; effort is now
sent as `high` in that case."* So `MAX_THINKING_TOKENS=0` quietly downgrades a `max` effort
setting.

### Method note

`strings` on the 197 MB binary is slow to re-run per query. Dump it once, then use `rg` with
`--only-matching` and fixed-width context windows to read around a symbol:

```sh
BIN=~/.local/share/claude/versions/2.1.251
strings -a "$BIN" > /tmp/claude-strings.txt

# read 260 chars before and 400 after a name, to catch the enclosing function
rg --only-matching '.{260}CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS.{400}' /tmp/claude-strings.txt

# the env-var registry is one giant object literal; this enumerates it
rg --only-matching 'CLAUDE_CODE_[A-Z0-9_]+:\(\)=>' /tmp/claude-strings.txt | sort --unique
```

---

## 2.1.252

Recorded **2026-08-31** on the ByteDance work MacBook, running 2.1.252. The question that
produced this section: *how can the "Context is 97% full" suggestions say one tool is using
2.7m tokens — 272% of context?*

### Context suggestions can claim >100% because they count base64 as text 🧪📦🔬

🧪 Observed in a claude-in-chrome-heavy session whose real live context was 966k of 1M
(97% — that number comes from the API's own `usage` block and is exact). The suggestions
panel under the warning showed:

```
mcp__claude-in-chrome__browser_batch using 2.7m tokens (272%) → save ~543k
mcp__claude-in-chrome__computer using 623.1k tokens (62%) → save ~124.6k
```

2.7m ÷ 1M = 272%: the denominator is the raw context window, and the numerator is an
estimate that can exceed it by multiples.

📦 The pipeline, from `src/` (mechanism only; the 🔬 strings below confirm the feature is in
the shipped binary):

- `src/utils/contextSuggestions.ts` — the generic per-tool case fires at ≥20%:
  `` `${toolName} using ${tokenStr} tokens (${percent.toFixed(0)}%)` `` with
  `percent = (tokens / data.rawMaxTokens) * 100` and `savingsTokens = tokens * 0.2`
  (Grep and WebFetch get dedicated cases with 0.3 / 0.4 savings factors).
- The per-tool `tokens` comes from `approximateMessageTokens()` in
  `src/utils/analyzeContext.ts`. It walks the **microcompacted live messages** — so this is
  the live conversation, not a whole-transcript sum — and for every content block does:

  ```ts
  const blockStr = jsonStringify(block)
  const blockTokens = roughTokenCountEstimation(blockStr) // = blockStr.length / 4
  ```

  `tool_result` blocks are attributed to a tool through a `tool_use_id → name` map.
- The failure: a `tool_result` holding a base64 screenshot gets the base64 counted at 4
  bytes/token. A ~1 MB PNG → ~1.37 MB base64 → **~340k estimated tokens** for an image the
  API bills at ~1.5k (vision patch formula; capped at 4,784 even on the high-res tier).
  That is a ~200× overcount per screenshot, so a handful of live screenshots inside
  `browser_batch` results adds up to "2.7m tokens".
- The kicker: the correct estimator already exists in the same codebase.
  `roughTokenCountEstimationForBlock()` in `src/services/tokenEstimation.ts` special-cases
  `image` and `document` blocks at a **flat 2000 tokens**, and its comment describes this
  exact failure: *"base64 PDF in source.data. Must NOT reach the jsonStringify catch-all — a
  1MB PDF is ~1.33M base64 chars → ~325k estimated tokens, vs the ~2000 the API actually
  charges."* The suggestions breakdown does not use it.

🔬 `strings` on `~/.local/share/claude/versions/2.1.252` finds
`This tool is consuming a significant portion of context.`,
`Autocompact will trigger soon, which discards older messages. Use /compact now to control what gets kept.`,
and the identifier `rawMaxTokens`. The feature and its window-relative denominator are in the
shipped binary; the estimation path itself was not decompiled, so the 4-bytes/token mechanism
stays a 📦 claim — the observed 272% is its fingerprint.

📖 Nothing in `CHANGELOG.md` through 2.1.252 mentions fixing suggestion token estimates.

⇒ Practical reading: **trust the top-line context percentage; distrust the per-tool
suggestion numbers whenever a tool returns images**, and discount their "save ~N" the same
way. Reported via `/feedback`, receipt `4980a14a-06df-4796-aa24-88249cb0e032`.

---

## 2.1.259

Recorded **2026-09-03** on the Windows gaming PC (`windows-pc`).

```
Running: native (2.1.259)
Commit:  9b549c8d1c72
Platform: win32-x64
Path:    C:\Users\Max\.local\bin\claude.exe
```

The question that produced this section: *how do I make the `!` prefix run PowerShell instead
of Git Bash on Windows, from a `settings.json` checked into dotfiles shared with a Mac and two
Linux boxes?* Every load-bearing answer turned out to be **binary-only** — this is the clearest
case yet of the snapshot describing a mechanism that has since grown a second half.

### The setting 📦🔬

`defaultShell` is in both, at `src/utils/settings/types.ts:464`. 🔬 Its `describe()` string is
verbatim in the binary:

> Default shell for input-box `!` commands. Defaults to `'bash'` on all platforms (no Windows
> auto-flip).

Enum: `bash | powershell`. It governs the **input box only** — never which shell tool the model
picks. 📦 Two sibling files say so out loud: `frontmatterParser.ts:55` ("Never consults
settings.defaultShell: skills are portable across platforms") and `promptShellExecution.ts:65`.

### Binary-only: `resolveDefaultShell` has grown a self-correcting flip 🔬

📦 The snapshot is one line with no fallback:

```ts
export function resolveDefaultShell(): 'bash' | 'powershell' {
  return getInitialSettings().defaultShell ?? 'bash'
}
```

🔬 2.1.259 is not. *Un-minified.* `Je()` is the settings
getter, `cs()` and `lH()` are covered below.

```js
function resolveDefaultShell() {                      // was: iat
  const setting = getSettings().defaultShell
  if (setting === "bash"       && !bashAvailable())  return "powershell"
  if (setting === "powershell" && !psToolEnabled())  return "bash"
  return setting ?? (bashAvailable() ? "bash" : "powershell")
}
```

<details><summary>Original minified form, as it appears in the binary</summary>

```js
function iat(){let e=Je().defaultShell;if(e==="bash"&&!cs())return"powershell";if(e==="powershell"&&!lH())return"bash";return e??(cs()?"bash":"powershell")}
export{iat};
```

</details>

⇒ **This flip is what makes one checked-in key portable.** Set `"defaultShell": "powershell"` in
a shared dotfile and macOS/Linux revert to `bash` on their own, because the PowerShell gate below
is false there. No per-machine settings file, and none exists at user scope anyway — 📦
`settings.ts:305` resolves `localSettings` to a **project**-relative `.claude/settings.local.json`.

### Binary-only: the PowerShell-tool gate, and a rollout flag named `tengu_cobalt_ridge` 🔬

📦 The snapshot gates on the env var alone, and is unconditionally false off Windows:

```ts
export function isPowerShellToolEnabled(): boolean {
  if (getPlatform() !== 'windows') return false
  return process.env.USER_TYPE === 'ant'
    ? !isEnvDefinedFalsy(process.env.CLAUDE_CODE_USE_POWERSHELL_TOOL)
    : isEnvTruthy(process.env.CLAUDE_CODE_USE_POWERSHELL_TOOL)
}
```

🔬 2.1.259 has replaced the `USER_TYPE` branch with a rollout flag, and — the part that matters —
**no longer returns false off Windows**:

```js
function psToolEnabled() {                            // was: lH
  const envVar = parsedEnv.CLAUDE_CODE_USE_POWERSHELL_TOOL
  if (getPlatform() !== "windows") return envVar === true
  if (envVar !== undefined) return envVar                    // explicit env var wins
  if (findGitBash() === null) return true                    // no bash ⇒ PS tool on
  return featureFlag("tengu_cobalt_ridge", false)            // gradual rollout
}

function bashAvailable() {                            // was: cs
  if (getPlatform() !== "windows") return true
  return findGitBash() !== null
}

function defaultHookShell() {                         // was: OM
  return bashAvailable() ? "bash" : "powershell"
}
```

<details><summary>Original minified form, as it appears in the binary</summary>

```js
function lH(){let e=a.CLAUDE_CODE_USE_POWERSHELL_TOOL;if(D()!=="windows")return e===!0;if(e!==void 0)return e;if(q$()===null)return!0;return P("tengu_cobalt_ridge",!1)}function cs(){if(D()!=="windows")return!0;return q$()!==null}function OM(){return cs()?"bash":"powershell"}
```

</details>

`q$()` is not resolved by name; it is read as "locate Git Bash, or null" from its two uses.

Three things fall out, none of them in the snapshot:

1. 🧪 **`tengu_cobalt_ridge` is why the tool appears with no env var set.** On this machine
   `$env:CLAUDE_CODE_USE_POWERSHELL_TOOL` and `$env:USER_TYPE` are both empty and Git Bash is
   installed, yet the session had the PowerShell tool. Only the flag branch can produce that.
   ⇒ This retro-explains the loose end in an earlier session, which recorded the tool arriving
   "by another route (rollout or settings)". 🔬 The startup tip is still env-var-only —
   `isRelevant: process.env.CLAUDE_CODE_USE_POWERSHELL_TOOL === undefined` — so it keeps firing
   at people who already have the tool.
2. **No Git Bash ⇒ the PowerShell tool turns itself on.** A Windows box without Git for Windows
   needs no configuration at all.
3. ⚠️ **`CLAUDE_CODE_USE_POWERSHELL_TOOL` is now live on macOS and Linux.** The snapshot returns
   `false` there whatever the env var says; the binary returns `envVar === true`. So putting that
   variable in a shared `settings.env` block would make `resolveDefaultShell()` answer
   `"powershell"` on a Mac and send `!` at a `pwsh` that may not exist. **Set `defaultShell` in
   shared dotfiles; never the env var.**

### Binary-only: what `!` actually spawns 🔬

The `!` handler, and the child-process shape. Both callers of `resolveDefaultShell` are here:

```js
async function handleBangCommand(input, …) {
  const usePowerShell = psToolEnabled() && resolveDefaultShell() === "powershell"
  const respond = getSettings().respondToBashCommands ?? true
  logEvent("tengu_input_bash", { powershell: usePowerShell, respond })
  …
}

// the spawn helper
const { file, args } = resolveDefaultShell() === "powershell"
  ? { file: "pwsh", args: ["-NoProfile", "-Command", command] }
  : { file: "/bin/sh", args: [ … ] }
```

<details><summary>Original minified form, as it appears in the binary</summary>

```js
async function F(n,b,e){let u=lH()&&iat()==="powershell",l=Je().respondToBashCommands??!0;s("tengu_input_bash",{powershell:u,respond:l});…
async function b(e){let{command:s}=e,i=e.cwd??ne(),{file:a,args:n}=iat()==="powershell"?{file:"pwsh",args:["-NoProfile","-Command",s]}:{file:"/bin/sh",a…
```

</details>

- 🔬 **`pwsh` is hardcoded** — PowerShell 7. There is no `powershell.exe` 5.1 fallback.
- 🔬 **`-NoProfile`** — the user's PowerShell profile does not load, so profile aliases and
  functions do not exist in `!` commands.
- 🔬 `respondToBashCommands` is **binary-only**: absent from the snapshot, and absent from the
  snapshot's `logEvent`, which sends `{ powershell }` alone. Its schema string reads *"Whether
  Claude responds after an input-box ! bash command runs. Set to false to add the command output
  to context without a response."*
- 🔬 Adjacent, unrelated, and easy to confuse with `defaultShell`: `CLAUDE_CODE_SHELL` (with
  `Using shell override:` and `" is not a valid bash/zsh path, falling back to detection`) and
  `CLAUDE_CODE_SHELL_PREFIX`. Those pick the POSIX login shell, not the `!` interpreter.

### Binary-only: auto and bypass modes inject a *use-Bash* instruction 🔬

Not in the snapshot — `rg 'While auto mode is active' src/` returns nothing. The binary's string
table holds a template whose tool name is interpolated:

```
Do your work through the ⟨tool⟩ tool wherever it can accomplish the job: read files with cat,
head, or sed -n, search with grep and find, and make file changes with sed, heredocs, or short
scripts, rather than using the dedicated ⟨tools⟩. Fall back to a dedicated tool only when
⟨tool⟩ genuinely cannot do the job.
```

🔬 Two sibling headers sit beside it: `While bypass permissions mode is active:` and
`While auto mode is active:`. 🧪 Both render with **Bash**, and the command list is POSIX.

⇒ On Windows this instruction actively pushes the model at Git Bash. A `CLAUDE.md` line telling
Claude to prefer PowerShell is therefore a counterweight to a *harness* instruction, not to a
model habit — and `defaultShell` does nothing to help, because it is never read on the
tool-selection path.

### 📦 Settings are parsed with plain `JSON.parse` — comments void the file

Worth recording because the failure is silent. `parseSettingsFile` → `safeParseJSON`
(`src/utils/json.ts`) → `JSON.parse(stripBOM(json))`, returning **`null`** on any error. One `//`
line therefore discards the entire settings file with no message. `safeParseJSONC` exists in the
same module but is reserved for VS Code keybindings.

The outer settings object is `.passthrough()` (`types.ts:1072`), so an unknown key is preserved
and ignored. ⇒ The only safe way to comment a `settings.json` is a sibling key, e.g.
`"// defaultShell": "…"`.

### Practical summary

| Want | Do |
|---|---|
| `!` runs PowerShell on Windows only | `"defaultShell": "powershell"` — safe in shared dotfiles |
| The same on every OS | also set `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` (and accept `pwsh` must exist) |
| Claude to *choose* PowerShell | a `CLAUDE.md` instruction; no setting does this |
| A comment in `settings.json` | a sibling `"// key"`, never `//` |

### Binary-only: the streaming retry rule — why "Connection lost mid-response" is not retried 🔬🧪

Source of the question: a week of `API Error: Connection lost mid-response` in one session,
with `/debug` on for the last day (write-up in
`~/ai-conversations/claude/stream-reset-after-first-block.md`).

The `/v1/messages` stream consumer keeps three flags and decides on a stream error
(`ECONNRESET`, `EPIPE`, watchdog idle timeout, mid-stream 5xx) with this rule. Un-minified from
the 2.1.259 strings; identifiers are descriptive names I chose, originals in `// was:` comments.

```ts
let yieldedBlocks = []     // was: ma — completed content blocks already handed to the query loop
let sawAnyBlock  = false   // was: af — some non-fallback block has completed
let sawOutput    = false   // was: Gf — a block that is not thinking/redacted_thinking has STARTED
                           //         (set in the content_block_start handler, and again on completion)
let stopReason   = null    // was: kf — filled in by message_delta
let networkRetries = 0     // was: lk — capped at 10 (the "(n/10)" in the log line)
let watchdogRetries = 0    // was: pc

// on a stream error:
if (yieldedBlocks.length === 0 && !sawAnyBlock) {
  // nothing has reached the user — plain replay
  log('Stream connection error (CODE) — retrying streaming (n/10)')          // 🧪 seen in the log
} else if (!sawOutput && stopReason === null && networkRetries < 10) {
  // only thinking has been seen — safe to replay
  log('Stream connection closed (CODE) after thinking-only yield — retrying streaming (n/10)')
  // emits content_block_stop for the open block and message_stop, then `continue`s the request loop
} else {
  // a text or tool_use block has started — replaying could re-run a tool
  stopReason = yieldedBlocks.some(hasToolUse) ? 'tool_use' : 'end_turn'   // stamped on the partials
  log('Stream connection closed (CODE) after N block(s) yielded — finalizing partial response')
  // telemetry: tengu_streaming_partial_finalized {blocks_yielded, has_output, cause, ...}
  error = sawOutput
    ? 'Connection lost mid-response. The response above may be incomplete.'
    : '… before a response was produced. Try again.'
}
```

Details worth having verbatim:

- The `cause` enum is `watchdog` | `server_error` | `stream_suspended` | `network_down` |
  `stale_connection`, and the user-facing text varies with it: `The response stopped arriving`
  (watchdog), `Server error mid-response` (5xx), `Your computer went to sleep mid-response`
  (`StreamSuspended`), else `Connection lost mid-response`.
- The guard just above this rule is the 2.1.222 fix: if `message_delta` already carried a
  `stop_reason`, it logs `Stream … after message_delta (stop_reason=…) — response already
  complete, no truncation` and sends `tengu_streaming_close_after_complete` instead of an error.
- **The block that was in flight is discarded.** Only completed blocks are in `yieldedBlocks`, so
  the transcript's partial assistant message holds a *signed* `thinking` block or a completed
  short `text`, never the half-streamed one.
- Consequence: a reset during thinking is invisible; the same reset two seconds later ends the
  turn. In the observed log 10 resets were retried and 4 finalized.

Two other debug-log subsystems seen in the same dig, useful as `rg` anchors:

- `SSETransport:` — Remote Control's server-sent-events worker stream,
  `Opening https://api.anthropic.com/v1/code/sessions/<cse_…>/worker/events/stream?from_sequence_num=N`.
  Closes log `Stream read error: The socket connection was closed unexpectedly` and reconnect in
  ~1 s (`Reconnecting in 971ms (attempt 1, 0s elapsed)`); `Liveness timeout, reconnecting` is the
  client-side watchdog. The server caps the stream at exactly 3600 s. 🧪
- `CCRClient:` — the same Remote Control's heartbeat/events POST client (`Heartbeat sent`,
  `client events failed: …`, `PUT worker failed`, `initialized, epoch=N`). 🧪
- `1P event logging: N events failed to export (code=…)` — telemetry uploads; the codes seen
  were `ECONNRESET`, `ERR_SOCKET_CLOSED`, `ECONNABORTED, timeout of 10000ms exceeded`, and
  `ECONNREFUSED 2607:6bc0::10:443` (an IPv6 fallback attempt after v4 failed, on a Mac with no
  global v6 address). 🧪
- `[event-loop-stall] blocked for … (wall drift Nms, clock jump Nms …) [likely sleep/wake]` —
  the only record of the laptop sleeping, handy for locating the machine in time. 🧪

### After an API error nothing resumes the session by itself — but any turn-shaped input does 🧪

Checked against sixteen `Connection lost mid-response` drops in one transcript plus two live
debug logs (details in `~/ai-conversations/claude/stream-reset-after-first-block.md`):

- The engine logs the drop as `[engine] turn N end (… stop=stop_sequence resultLen=0)` followed
  by `[engine] turn ended in error: API Error: Connection lost mid-response …`. The turn is
  over; there is no retry from the error state (consistent with the `Stop`-hook skip on
  `isApiErrorMessage` and the `void` `StopFailure` hooks recorded for 2.1.229).
- What *did* restart the session, per the next transcript record: a hand-typed message (13),
  a message the user had **queued during the turn** and which was delivered in the same second
  as the error (2), and a `<task-notification>` from a background Bash command finishing (1).
  So a queued message, a background task, a Monitor event, or a `/loop` wakeup all look like
  "auto-continue" to the user, and the tool itself contributes none of it.
- `[bridge:repl] Injecting inbound user message: …` is logged only for Remote Control input;
  local keyboard input leaves no debug-log line, so use the transcript to see what restarted a
  turn.

### Reproduction harness for stream resets 🧪

`claude -p` nests fine inside a Claude Code Bash tool (a `Warning: no stdin data received in
3s` unless stdin is redirected from `/dev/null`) and honours `--debug-file`, so a loop of
`claude -p "<long answer>" --model haiku --debug-file run-N.txt` is a key-free way to exercise
real Messages streams on the real path. The lines to count per run: `first byte after Nms`,
`retrying streaming`, `finalizing partial`. Script:
`~/ai-conversations/claude/reproduce-stream-reset.sh`.

## 2.1.260

### The cross-session inbox socket: a hook can send its own session a user message 🔬🧪

Source of the question: can anything auto-continue after `Connection lost mid-response`? The
2.1.78 stop-hook skip still means no hook can *reply* to an API error — but the inbox socket
lets a hook *send* one. Write-up:
`~/ai-conversations/claude/stream-reset-after-first-block.md`.

**Protocol** (the binary prints it in the debug log at startup, `[uds-messaging] Inject messages …`):
one JSON line per message over `CLAUDE_CODE_MESSAGING_SOCKET` (`/tmp/cc-socks/<pid>.sock`):

```
{"type":"auth","token":"<CLAUDE_CODE_MESSAGING_TOKEN>"}          # "auth line optional here" was logged in bypass mode
{"type":"user","message":{"role":"user","content":"hello"}}
```

Other accepted fields seen in the handler: `uuid`, `session_id` (dropped on mismatch:
`Dropping user message: session_id mismatch`), `priority` (`now` | `next` | `later`),
`file_attachments`, `msg_id`, `from`. A connection that sends no complete line within 30 s is
closed. `~/.claude/sessions/<pid>.<hash>.key` holds `{peerToken, procStart, pidDomain}` — the
token *peers* authenticate with; the process's own `CLAUDE_CODE_MESSAGING_TOKEN` is different.

**Inbound policy** (un-minified; `[cross-session-inbound]` debug lines name the outcomes):

```ts
function decide(origin) {                              // was: k(e, n)
  const forced = settings.crossSessionInbound          // was: lSe()
  if (forced !== undefined) return forced              // accept | hold | refuse
  if (origin?.selfSent) return 'accept'
  const mode = currentPermissionMode()                 // was: v()
  if (mode === null || !KNOWN.has(mode.mode)) return hold('mode-unknown')     // fail closed
  const mine = isBypass(mode) ? 'bypass' : 'prompting' // plan counts as bypass if bypass is available
  const asserted = origin.authenticated ? origin.fromMode : undefined
  if (asserted !== undefined) return asserted === mine ? 'accept' : hold('mode-mismatch')
  return mine === 'bypass' ? hold('no-mode-asserted') : 'accept'
}
```

A held message shows a dialog — "Held message from another session … Deny / Deliver this
message to Claude" — and the debug log says `held inbound peer message (1 held,
cause=no-mode-asserted)`, then `held peer message APPROVED — released to queue` on approval.
`selfSent` is computed from the connecting peer's verified pid (`await le(verifiedPeerPid, …)`);
a synchronous hook child qualified, a detached `nohup` script that connected after its parent
shell exited did not.

**Envelope** the harness wraps peer messages in (`Iq = "cross-session-message"`):
`<cross-session-message from="…" from-session="…" hop-chain="…" from-name="…" from-mode="…">body</cross-session-message>`.
Delivered to the model as `Another Claude session sent a message:\n<body>\n\nThis came from
another Claude session — not typed by your user, but very likely working on their behalf …`.

**Empirical** 🧪 (throwaway `claude --debug --model haiku`, bypass mode, tmux):

- External script with the peer token → held; approved → the *idle* session woke and replied.
- `Stop` hook posting with the session's own socket/token → accepted immediately, delivered,
  answered; two rounds, ~2 s each.

**`StopFailure` input schema** 🔬: `hook_event_name: "StopFailure"`, `error` (enum),
`error_details?: string` ("Raw API error message — preserves details … that user-facing
content discards"), `last_assistant_message?: string`.

## 2.1.265

🧪 Recorded **2026-09-09** on macOS arm64. `claude doctor` reported native
**2.1.265**, commit **`b08ec8ffb505`**, at
`~/.local/share/claude/versions/2.1.265`.

🔬 The inspected executable was **199,422,144 bytes**, SHA-256
`164b09eb800dedb9bb06304129fbf07743ab9db972ae07333ef4f18cde0cb8d5`.
These findings come from its embedded JavaScript, not the older `src/` snapshot.

### Local `REPL`: JavaScript tool orchestration inside Claude's Bun process 🔬🧪

🔬 This build contains a tool named **`REPL`**, with search hint
`execute JavaScript with programmatic tool access` and `enablesCodeExecution: true`.
This is an agent-callable code-execution tool, distinct from the interactive
terminal session also called a REPL elsewhere in this repository.

🔬 Its input schema is `code: string`, `description?: string`, `timeout?: number`.
The `code` description states `Supports top-level await. State persists across calls.`
The advertised timeout defaults to **30,000 ms** and is capped at **600,000 ms**.
The runtime separately tracks script time, inner tool calls and a hard wall-clock
limit; the timeout field is not simply a shell-command timeout.

🔬 The code can compose Claude tools with JavaScript loops, branches and
`Promise.all`. Tool wrappers include file/shell operations and MCP calls; the prompt
also defines shorthands including `sh`, `cat`, `rg`, `rgf`, `gl` and `put`.
Module loading through `import` or `require` is rejected, directing the code to use
the supplied tool globals.

#### Execution uses the same process, with a separate JavaScript context 🔬

🔬 The execution path creates a `Bun.Transpiler({loader: "js", replMode: true})`,
creates a context through Bun's `vm` API, and evaluates a `vm.Script` in that
context. It runs **inside the same Bun/OS process as Claude**. There is no REPL
helper executable or worker-process dispatch on this path. A shell tool invoked
from the code can still launch its own subprocess.

🔬 Un-minified, condensed execution excerpts follow. These preserve the relevant
calls, with descriptive identifiers; they omit tool-wrapper installation, state
reuse, timeout handling and result serialization. The original identifiers are
recorded in comments to make the mapping checkable.

```js
import * as vm from "vm"; // was: gV for context creation, Fzn for Script

const transpiler = new Bun.Transpiler({ // was: g$e, initialized by r6o
  loader: "js",
  replMode: true,
});

const replContext = vm.createContext( // was: D in Y$e, later je in Gft
  { __proto__: null },
  { codeGeneration: { strings: true, wasm: false } },
);

// Source transformation happens in y$e before Gft evaluates the script.
const transformedCode = transpiler.transformSync(inputCode); // was: r in y$e; input e
const evaluation = new vm.Script(transformedCode, { // was: Dt in Gft; code Tt
  filename: "repl-tool-code.js",
  importModuleDynamically: () => {
    throw new Error("import() is not available in REPL code.");
  },
}).runInContext(replContext, scriptRunOptions); // was: je, HY(N)
```

🔬 A JavaScript context supplies separate globals and variables inside the process;
it does not establish an OS-process boundary. This distinguishes Claude's REPL
from the separately launched `codex-code-mode-host` observed in the accompanying
Codex 0.153.4 investigation.

#### Enable predicate: environment override, then rollout flag 🔬

🔬 Un-minified enable predicate; `environment` represents the normalized environment
accessor, whose name in this source chunk is `a`:

```js
function isReplEnabled() { // was: b_
  if (!isReplBuildEligible()) return false; // was: fH; returns true in this binary
  if (environment.CLAUDE_CODE_REPL === false) return false;
  if (environment.CLAUDE_CODE_REPL === true) return true;
  const entrypoint = environment.CLAUDE_CODE_ENTRYPOINT; // was: e
  if (entrypoint === "cli" || entrypoint === "remote") {
    return readFeatureFlag("tengu_slate_harbor", false); // was: H
  }
  return false;
}
```

🔬 The fallback is **off**, with automatic activation controlled by
`tengu_slate_harbor` for CLI/remote entrypoints. The explicit override is
`CLAUDE_CODE_REPL=1`; explicit false disables it. The gate is not an internal-user-only
check in this binary: its outer eligibility function returns true. The environment
variable is a discovered implementation setting, not an established stable public API.

🧪 A new local `claude mcp serve` process initially omitted `REPL` from `tools/list`.
Starting it with `CLAUDE_CODE_REPL=1` included the tool and allowed direct execution.
This observed MCP result does not establish the rollout state for every interactive
CLI session or account.

🧪 Adding `"CLAUDE_CODE_REPL": "1"` to the existing `env` object in
`~/.claude/settings.json` also enabled it: a fresh server exposed `REPL` with no
shell environment override. The file was a symlink to
`~/code/github.com/vegerot/dotfiles/.claude/settings.json`, and the edit preserved it.

#### Persistent session context, but per-request MCP cleanup 🔬🧪

🔬 Normal execution keeps the REPL context in session tool state, keyed by agent,
and reuses it when the recorded conversation boundary still matches. The source
also contains resume/fork hydration logic. Interactive-session persistence was not
empirically tested in this investigation.

🧪 Two direct MCP calls in one server process did **not** share variables. The first
assigned `var localAuditValue = 41`; the second evaluated
`({persisted: localAuditValue + 1})` and returned
`ReferenceError: localAuditValue is not defined`.

🔬 The MCP request handler constructs new tool state for each request and releases
the main-agent REPL state in `finally`. That accounts for the result: the MCP test
does not exercise the persistent state lifetime of the interactive session.

#### Direct execution results and rediscovery anchors 🔬🧪

🧪 A local JSON-RPC client started `claude mcp serve`, initialized MCP over stdin/stdout,
listed tools and invoked `REPL` without any model inference:

| JavaScript operation | Result |
|---|---|
| Mean of integers 1 through 10 | `5.5` |
| `await sh("uname -s")` | `Darwin` |
| `await cat(...)` on a temporary fixture | `Local Claude REPL file access verified.` |

🔬 Binary byte offsets below identify the inspected copy. Minified identifiers can
repeat across bundled source chunks, so match the surrounding API calls as well
as the function name; offsets will change in another build.

| Anchor | Byte offset | Meaning |
|---|---:|---|
| `fH` returning true | 158158084 | Build eligibility used by the gate |
| `Wi` assigned `REPL` | 160732145 | Tool name |
| `b_`, with `CLAUDE_CODE_REPL` and `tengu_slate_harbor` | 161581258 | Enable predicate |
| `r6o`, with `Bun.Transpiler` | 166020389 | Cached transpiler |
| `gV` imported from `vm` | 166022125 | Context API import |
| `Y$e`, with `gV.createContext` | 166055122 | Context creation and wrappers |
| `Gft`, with session state and script execution | 166071453 | REPL call implementation |
| `new Fzn.Script`, filename `repl-tool-code.js` | 166074103 | Evaluation inside the context |
| Server name `claude/tengu` | 189639779 | MCP server implementation |
| `finally` releasing the main-agent REPL state | 189643748 | Per-request MCP cleanup |

🧪 Full conversation, test outputs and comparison with Codex:
[local-repl-and-codex-code-mode.md](../../vegerot/ai-conversations/claude/local-repl-and-codex-code-mode.md).
The retained evidence is under that conversation's `local-repl-evidence/` directory.

## 2.1.281

### Login precedence: the shared `~/.config/anthropic/` profile wins

🔬 Besides the keychain item `Claude Code-credentials` and `~/.claude.json`, Claude Code reads
the profile directory shared with the `ant` CLI (`ant auth login` writes it). The directory is
`$ANTHROPIC_CONFIG_DIR`, else `$XDG_CONFIG_HOME/anthropic`, else `~/.config/anthropic`. The
profile name is `$ANTHROPIC_PROFILE`, else the contents of `active_config`, else `default`.

A profile counts only if `configs/<profile>.json` has `authentication.type` set to
`user_oauth` or `oidc_federation`. A `user_oauth` profile also needs a credentials file:
`authentication.credentials_path`, else `credentials/<profile>.json`.

Claude Code picks a login source in this order (the labels are the strings the binary uses):

| Condition | Source label |
|---|---|
| `ANTHROPIC_PROFILE` is set and names a valid profile | `profile-explicit` |
| All the federation variables are set (`ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID`, and others) | `env-quad` |
| The default profile (`active_config`) is valid | `profile-implicit` |

`/status` shows either profile source as `credentials-file · <auth type> · profile <name>`.

🧪 On the work Mac, `/status` reported `Profile: credentials-file · user_oauth · profile default`.
Meanwhile the keychain (`subscriptionType: "max"`) and `~/.claude.json` `oauthAccount`
(`organizationType: claude_max`) still held a **cancelled** Max login. Those files were
stale, not in use. The profile's `configs/default.json` has a `workspace_id: wrkspc_…`, which
marks a Console (API-billed) organization. **To find out how a session is billed, run
`/status` first. Don't trust `oauthAccount`.**

🧪 The `ant` profile's OAuth token (`sk-ant-oat01-…`) gets `403 permission_error:
"Authentication method not allowed for this endpoint."` from `/v1/organizations/me` and
`/v1/organizations/cost_report`. The Admin API needs an Admin API key. `ant` 1.29.0 has no
cost or usage report command.

### Statusline `cost` object

📦 `components/StatusLine.tsx` sends `cost.total_cost_usd`, `total_duration_ms`,
`total_api_duration_ms`, `total_lines_added`, and `total_lines_removed`. The cost comes from the
process-global `STATE.totalCostUSD`, so it includes subagents. 📖 `/clear` resets it, and the
`modelPricing` managed setting replaces list prices. 🧪 A captured 2.1.281 input had
`"rate_limits": null` while the session used the API-billed profile.

🧪 Full conversation:
[statusline-session-cost.md](../../vegerot/ai-conversations/claude/statusline-session-cost.md).

## 2.1.282

Commit `88e628ac8735` (`claude doctor`). All 🔬 claims below are from `strings` on
`~/.local/share/claude/versions/2.1.282`, cross-checked against `src/skills/bundled/loop.ts`,
`src/utils/cronScheduler.ts`, `src/utils/cronTasks.ts`, and `src/utils/cronJitterConfig.ts` (📦).

### `/loop`'s dynamic mode does not exist in `src/` — it's a post-snapshot addition

📦 `src/skills/bundled/loop.ts`'s `buildPrompt()` has no dynamic mode at all: a bare `/loop <text>`
with no interval defaults to a fixed 10-minute recurring cron (`DEFAULT_INTERVAL = '10m'`).

📖 `CHANGELOG.md`: "Changed `/loop`: self-paced dynamic mode and the no-prompt autonomous default
are now always available, including on Bedrock/Vertex/Foundry" — this is the addition that makes
`src/`'s version stale.

🔬 The installed binary has the dynamic mode. A bare `/loop <text>` (no interval, no trailing
`every ...`) now runs the prompt immediately, then self-paces by calling `ScheduleWakeup`
repeatedly instead of creating one fixed cron job. Two sentinel strings select which recipe a
wakeup re-enters: `<<autonomous-loop>>` (no-prompt autonomous default, `CronCreate`-based) and
`<<autonomous-loop-dynamic>>` (autonomous default, `ScheduleWakeup`-based) — confirmed present
verbatim in the binary, and `E.isLoopDefaultSentinel(o)` (below) checks a fired prompt against one
of them for telemetry.

### `ScheduleWakeup` is not a separate scheduler — it writes into the same cron store

🔬 `ScheduleWakeup`'s handler (un-minified, original single-letter names kept as `// was:` — the
line is real minified code, not paraphrased):

```js
function scheduleLoopWakeup(requestedDelaySeconds, prompt, opts) {  // was: C(e, o, n)
  const { viaKeepalive, reason } = opts
  if (!viaKeepalive) resetKeepaliveCount(0)                         // was: Y$t(0)
  const supersededCount = cancelPendingLoopWakeups()                // was: f = I()
  const now = Date.now()
  const priorState = getLoopWakeupState(prompt)                     // was: d = cBr(o)
  // A pending wakeup older than the max clamp (b seconds) since its last
  // scheduled fire is treated as abandoned, not as an ongoing loop — this
  // stops a laptop-sleep gap from instantly reading as "aged out".
  const stale = priorState !== undefined && now > priorState.lastScheduledFor + CLAMP_MAX * 1000
  const startedAt = priorState === undefined || stale ? now : priorState.startedAt
  const maxAgeMs = getCronJitterConfig().recurringMaxAgeMs
  if (maxAgeMs > 0 && now - startedAt >= maxAgeMs) {
    // same 7-day recurringMaxAgeMs as CronCreate's recurring jobs, but
    // anchored from the *loop's own* startedAt, not a per-wakeup createdAt.
    if (!priorState?.agedOut) {
      recordLoopWakeupState(prompt, { startedAt, lastScheduledFor: now - (CLAMP_MAX - CLAMP_MIN) * 1000, agedOut: true })
      logEvent('tengu_loop_dynamic_wakeup_aged_out', { loop_age_ms: now - startedAt, max_age_ms: maxAgeMs })
    }
    return null
  }
  const { clamped, wasClamped, targetMs, createdAt, target } = computeWakeupTarget(requestedDelaySeconds) // was: F(e)
  const cron = `${target.getMinutes()} ${target.getHours()} * * *`
  addSessionCronTask({ id: newTaskId(), cron, prompt, createdAt, kind: 'loop', scheduledFor: targetMs, reason, ...(viaKeepalive && { keepalive: true }) })
  recordLoopWakeupState(prompt, { startedAt, lastScheduledFor: targetMs })
  setLoopActive(true)
  if (viaKeepalive) {
    incrementKeepaliveCount()
    logEvent('tengu_loop_keepalive_fired', { clamped_delay_seconds: clamped, prompt_is_sentinel: isLoopDefaultSentinel(prompt) })
    return { scheduledFor: targetMs, clampedDelaySeconds: clamped, wasClamped }
  }
  logEvent('tengu_loop_dynamic_wakeup_scheduled', {
    chosen_delay_seconds: Number.isFinite(requestedDelaySeconds) ? requestedDelaySeconds : 0,
    clamped_delay_seconds: clamped, was_clamped: wasClamped,
    reason_length: reason?.length ?? 0, superseded_count: supersededCount,
  })
  return { scheduledFor: targetMs, clampedDelaySeconds: clamped, wasClamped }
}
```

Confirms, from the binary rather than the tool description:

- **Same store, different tag**: the wakeup is a session cron task (`addSessionCronTask`, the same
  in-memory list `CronCreate`'s session-only jobs live in), just tagged `kind: 'loop'`.
- **Cron shape is a daily minute/hour match**, not a one-shot date — `${minute} ${hour} * * *`, no
  day-of-month/month pinning. In practice it still fires once because the loop either reschedules
  or stops before the next day's match.
- **Supersede, not stack**: `cancelPendingLoopWakeups()` runs at the top of every call, so calling
  `ScheduleWakeup` again while one is pending cancels the old one first. `superseded_count` in the
  `tengu_loop_dynamic_wakeup_scheduled` telemetry is this count, not a coincidence of naming.
- **7-day aging is loop-anchored, not per-wakeup**: `recurringMaxAgeMs` (same GrowthBook-backed
  value as `CronCreate`'s recurring jobs, see below) is compared against the loop's original
  `startedAt`, carried forward call to call — the same 7-day cap applies to dynamic mode, just
  anchored differently than a fixed `CronCreate` job's own `createdAt`.
- **Stale-gap reset**: if more than `CLAMP_MAX` seconds (the upper delay clamp, 3600 per the tool
  description) have passed since the last scheduled fire, `startedAt` resets to now instead of
  accumulating age — a multi-day gap (session left open, laptop asleep) does not itself age out the
  loop the instant it resumes.

### The keepalive safety net, and its budget

🔬 (adjacent in the same minified chunk, un-minified):

```js
function isLoopKeepaliveEnabled() {                                  // was: rzr()
  const envOverride = process.env.CLAUDE_CODE_LOOP_KEEPALIVE
  if (envOverride !== undefined) return envOverride
  return getFeatureValue('tengu_kairos_loop_keepalive', true)
}
function fireKeepaliveWakeup(prompt) {                                // was: szr(e)
  if (getKeepaliveCount() >= KEEPALIVE_BUDGET) {                      // was: Tqn() >= D
    log('[loop] keepalive budget exhausted (model declined to reschedule twice) — ending loop')
    logEvent('model_stopped', { via_keepalive: true })
    return null
  }
  return scheduleLoopWakeup(KEEPALIVE_DEFAULT_DELAY, prompt, { viaKeepalive: true }) // was: C(O, e, ...)
}
```

`KEEPALIVE_BUDGET` (`D`) is **2** — the exact log string says "declined to reschedule twice" — and
`env CLAUDE_CODE_LOOP_KEEPALIVE` / GrowthBook flag `tengu_kairos_loop_keepalive` (default **on**)
is the kill switch. Net effect, not documented in `ScheduleWakeup`'s own tool description: if a
dynamic-mode turn ends without calling `ScheduleWakeup` again, the runtime schedules a fallback
wakeup for you automatically — up to twice — before actually letting the loop die.

### Stopping a dynamic loop is idempotent and scoped to `kind: 'loop'` only

🔬 (same chunk, un-minified):

```js
function stopLoop() {                                                 // was: izr()
  const alreadyEnded = isLoopAlreadyEnded()                            // was: e = dBr()
  const pendingLoopTasks = getSessionCronTasks().filter(t => t.kind === 'loop') // was: o = b_().filter(...)
  const inFlightPrompt = getInFlightTickPrompt()                       // was: n = spt()
  clearKeepaliveState(null)                                            // was: p9e(null)
  resetKeepaliveCount(0)                                               // was: Y$t(0)
  removeSessionCronTasks(pendingLoopTasks.map(t => t.id))              // was: bW(...)
  for (const t of pendingLoopTasks) dequeuePendingPrompt(t.prompt)      // was: K$t(l.prompt)
  if (inFlightPrompt !== null) dequeuePendingPrompt(inFlightPrompt)
  if (alreadyEnded) {
    log('[loop] ScheduleWakeup({stop:true}) after loop already ended — cleanup only, terminal event suppressed')
    return pendingLoopTasks.length
  }
  log(`[loop] model called ScheduleWakeup({stop:true}) — ending loop (${pendingLoopTasks.length} pending wakeup(s) cancelled)`)
  logEvent('model_stopped', { via_keepalive: false })
  return pendingLoopTasks.length
}
```

🧪 Verified live: calling `ScheduleWakeup({stop: true})` with nothing pending (first iteration of a
dynamic loop, no prior wakeup armed) returned a clean, correctly-worded no-op — "there was no
pending wakeup to cancel" — and separately told me it does **not** touch a fixed-interval
`CronCreate` job, matching `filter(t => t.kind === 'loop')` above: a plain recurring cron entry has
no `kind` field, so it is invisible to this cleanup and needs `CronDelete` instead.

### Cron jitter constants drifted from the `src/` snapshot; one field is new

📦 `src/utils/cronJitterConfig.ts`'s `DEFAULT_CRON_JITTER_CONFIG`:

```ts
{ recurringFrac: 0.1, recurringCapMs: 15 * 60_000, oneShotMaxMs: 90_000,
  oneShotFloorMs: 0, oneShotMinuteMod: 30, recurringMaxAgeMs: 7 * 86_400_000 }
```

🔬 The literal object in the installed binary:

```js
var DEFAULT_CRON_JITTER_CONFIG = {                // was: vG
  recurringFrac: 0.5,        // was 0.1 in src/
  recurringCapMs: 1_800_000, // 30 min — was 900_000 (15 min) in src/
  oneShotMaxMs: 90_000,
  oneShotFloorMs: 0,
  oneShotMinuteMod: 30,
  recurringMaxAgeMs: 604_800_000,  // 7 days, unchanged
  cacheLeadMs: 15_000,             // new field, absent from src/ entirely
}
```

Still sourced live from the GrowthBook key `tengu_kairos_cron_config` (same key name as `src/`), so
these are the *current defaults*, not a hard-coded constant — an incident lever can still push a
different config fleet-wide. But the shipped defaults moved: a recurring job's jitter can now push
it up to **30 minutes** late relative to its nominal slot (was documented as 15), and jitter itself
is proportionally larger (`recurringFrac` 0.5 vs 0.1 of the inter-fire gap, capped at the new
30-minute ceiling).

### `cacheLeadMs`: a prompt-cache-TTL optimization, applied in two different places

🔬 The 5-minute prompt-cache window appears as a literal constant, `Xtn = 300_000` (ms), gating both
mechanisms below. A cron pattern regex, `/^\*\/\d+ \* \* \* \*$/` (i.e. "every N minutes"), decides
whether the recurring-reschedule path applies its cache-lead nudge:

**1. Plain recurring `CronCreate` jobs matching `*/N * * * *`** — un-minified:

```js
function jitteredNextCronRunMs(cronExpr, fromMs, taskId, cfg = DEFAULT_CRON_JITTER_CONFIG) { // was: TPt
  const t1 = nextCronRunMs(cronExpr, fromMs)                    // was: kPt(r, s)
  if (t1 === null) return null
  const t2 = nextCronRunMs(cronExpr, t1)
  if (t2 === null) return t1
  const gap = t2 - t1
  // Narrow band: the inter-fire gap is at least the cache TTL, but subtracting
  // cacheLeadMs would still leave it under the TTL — i.e. the job's period is
  // *just barely* over 5 minutes (e.g. "*/6 * * * *"). Firing cacheLeadMs
  // early keeps the fire inside the same 5-minute cache window as the last one.
  if (EVERY_N_MINUTES_PATTERN.test(cronExpr) &&                 // was: A.test(r)
      cfg.cacheLeadMs > 0 && cfg.cacheLeadMs < gap &&
      gap >= CACHE_TTL_MS && gap - cfg.cacheLeadMs < CACHE_TTL_MS) {
    return fromMs + gap - cfg.cacheLeadMs
  }
  const jitter = Math.min(taskIdFraction(taskId) * cfg.recurringFrac * gap, cfg.recurringCapMs)
  return t1 + jitter
}
```

So the cache-lead nudge is **not** dynamic-mode-only — it applies to any plain `*/N * * * *`
recurring `CronCreate` job whose period sits in that narrow just-over-5-minutes band. This isn't
mentioned in `CronCreate`'s own tool description at all; it only showed up by reading the jitter
function's body.

**2. `ScheduleWakeup`'s own target time** (inside `computeWakeupTarget`/`F(e)` above) takes a
coarser approach — it first rounds the target up to the next whole minute (`P(e)`, below), then
walks it backward in whole-minute steps while doing so keeps the gap above `CACHE_TTL_MS -
cacheLeadMs` and doesn't undercut the minimum clamp:

```js
function roundUpToMinute(ms) {                       // was: P(e)
  const d = new Date(ms)
  if (d.getSeconds() > 0 || d.getMilliseconds() > 0) d.setMinutes(d.getMinutes() + 1)
  d.setSeconds(0, 0)
  return d.getTime()
}
```

🔬 This confirms something `ScheduleWakeup`'s tool description doesn't say: **the actual fire time
is always quantized to a whole minute**, even though `delaySeconds` is documented purely as a
`[60, 3600]`-second value. Requesting `delaySeconds: 90` doesn't fire 90 seconds out — it fires at
the next whole-minute boundary at or after that, same minute-granularity floor as fixed-interval
`/loop`.

### `CronCreate`'s `durable` description changes at runtime — caught mid-session, not inferred

🧪 Fetching the `CronCreate` tool schema twice in one conversation returned two different bodies for
the `durable` parameter: first "true = persist to `.claude/scheduled_tasks.json` and survive
restarts...", later "Has no effect — durable persistence is not available. All jobs are
session-only." 📦 `src/tools/ScheduleCronTool/CronCreateTool.ts`'s `description()` calls
`buildCronCreateDescription(isDurableCronEnabled())` — a live gate read on every fetch, by design
(the source comment: "Kill switch forces session-only; schema stays stable so the model sees no
validation errors when the gate flips mid-session"). 🧪 confirms this actually flips within a
single live session, not just in theory.

### `Skill(skill: "loop")` can resolve to a same-named user skill instead of the bundled one

🧪 Calling the `Skill` tool with `{skill: "loop"}` loaded `~/.claude/skills/loop/SKILL.md` — a
user-installed, Codex-oriented skill with unrelated content (`clock.sleep`, `.codex/loop.md`) —
instead of the bundled `/loop` skill (`src/skills/bundled/loop.ts`, `registerBundledSkill({name:
'loop', ...})`). The **slash command** `/loop` still dispatches correctly to the bundled skill in
the same session; only the programmatic `Skill` tool call with a bare name is shadowed by a
same-named project/user skill directory. Not verified against `src/` (skill-resolution precedence
isn't in this repo's snapshot) — flagging as an empirically observed collision, not a documented
contract.

### A fired scheduled prompt is re-classified as a slash command if it looks like one

🧪 A `CronCreate`/`ScheduleWakeup` `prompt` string that itself begins with a registered slash
command name (e.g. a `/loop` job whose own payload starts with `/loop `) does not deliver as inert
text when it fires. It re-enters the same input classifier live-typed input goes through, and
renders with full `<command-message>`/`<command-name>`/`<command-args>` framing plus the target
skill's whole prompt body reprinted — on the surface indistinguishable from the user typing that
command again. 📦 `src/hooks/useScheduledTasks.ts`'s fire path just calls
`enqueuePendingNotification({ value: prompt, mode: 'prompt', priority: 'later', isMeta: true, ... })`
— nothing there special-cases slash-command-shaped text, so the re-classification must happen
downstream, wherever queued prompt text is normally parsed for `/command` syntax before dispatch.
Not fully traced to a specific function in `src/`; recorded as an observed behavior, not a located
mechanism. Practical effect: a self-referential scheduling demo (schedule `/loop`'s own prompt as
its payload) will look, turn by turn, exactly like a human re-issuing the command — the only tell
is that the "new" invocation's argument text is word-for-word the stored payload.

🧪 Full conversation:
[loop-and-cron-scheduler.md](../../vegerot/ai-conversations/claude/loop-and-cron-scheduler.md).

## 2.1.293

### Web search frequency: Claude Code has no "how often to search" rule 🔬

Checked against the installed 2.1.293 binary on 2026-10-07 and compared with `src/tools/WebSearchTool/prompt.ts`.

- **Deferred, not eager.** `WebSearch` and `WebFetch` set `shouldDefer: true` in `src/`. At startup the model sees only their names. Their descriptions load only after a `ToolSearch` call, so nothing in them can push the model toward a search it has not already chosen. Codex's `web.run` works the other way: it is a direct tool, so its "you MUST browse" text is in context from the first turn.
- **Two descriptions, chosen by the lean-prompt check.** Models on the lean prompt (for example Opus 5.5) get a short description: `Search the web. Returns result blocks with titles and URLs. US-only.` plus three bullets (current month, domain filters, `Sources:` list). Other models get the older `src/` text. That text has the closest thing to a trigger: "Use this tool for accessing information beyond Claude's knowledge cutoff". Neither version says how often to search.
- **The `mode` hint is gated by a server flag.** The always-on system-prompt paragraph (`WebSearch takes a \`mode\`. Use "standard" by default … When you plan several searches, send them in the same turn.`) and the `standard`/`extended` parameter exist only when the GrowthBook flag `tengu_sleepy_shore` (or `CLAUDE_CODE_WEB_SEARCH_FAST_ARG`) enables them. The paragraph is added only when `WebSearch` is in the tool list. The flag payload can override `mode_description`, `system_hint`, and `web_search_addendum`, so the server can change the wording without a release. That wording is about cost and mode, not frequency.
- **After a search.** The tool result ends with `REMINDER: You MUST include the sources above in your response to the user using markdown hyperlinks.`
- **Upper bound only.** There is a session-wide cap of 200 searches, set with `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`. It was added in the CHANGELOG "to stop runaway search loops", and it is the only quantitative rule about frequency.

Net effect: any push to search *more* has to come from user instructions (CLAUDE.md, rules), not from the harness.

## 2.1.317

### Messages sent mid-turn: steer by default, no "hold until the turn ends" key 🧪🔬

Question: is there a Claude Code equivalent of Codex's Tab, which queues a message for *after*
the current turn instead of steering it?

**Answer: no.** Checked on 2026-11-02.

🔬 Default `Chat` keybindings in the binary:

| Key | Action | Effect while a turn runs |
|---|---|---|
| `enter` | `chat:submit` | Queues the message, then injects it at the next tool-result boundary (steer) |
| `ctrl+x enter` | `chat:queueSubmit` | Sets `wait: true` on the submission; in normal mode it is still injected mid-turn |
| `ctrl+enter` / `ctrl+x ctrl+s` | `chat:sendNow` | Moves running tools to the background and sends all queued messages right away |

🔬 `wait: true` only matters to the built-in **responsive mode** mod (`cc-plugin-responsive-mode`).
There, plain Enter interrupts the turn and sends (`input_send_now_responsive_enter`), and the hint
reads `enter to interrupt and send · ctrl+x then enter to queue`. That mod is off by default and
gated by the GrowthBook flag `tengu_quiet_ember`. It is not in `CHANGELOG.md`.

🧪 Experiment (Haiku, bypass mode, scratch dir, tmux). Prompt: run `sleep 20 && echo first`,
then `sleep 20 && echo second`, then reply `DONE`. During the first sleep, type `Also say BANANA.`
and press `ctrl+x` then `enter`. Result: one turn, final reply `DONE BANANA`. The transcript JSONL
shows the message as a `queued_command` attachment right after the **first** `tool_result`, and
the queue record says:

```json
{"type":"queue-operation","operation":"remove","content":"Also say BANANA.","reason":"absorbed_mid_turn"}
```

`ctrl+x ctrl+e` (external editor) opened from the same tmux `send-keys` sequence, so the
`ctrl+x` chord prefix did register. The `ctrl+x enter` press really was `chat:queueSubmit`.

📖 **Not a bug: this is the documented design.** The docs
(<https://code.claude.com/docs/en/interactive-mode#when-claude-code-sends-what-you-queued>) say
that a queued *message* reaches Claude "as soon as those tool calls finish, within the same turn".
Only queued *commands* and `!` shell commands are held until the turn ends. In Claude Code, "queue"
means "don't cut the running tool call or reply short", not "hold until the turn ends". The
keybindings page describes `chat:queueSubmit` as "marked to wait its turn … never interrupts the
turn". "Never interrupts" is in contrast with `chat:sendNow` and with Enter in responsive mode, not
with steering. Open feature request for a real end-of-turn queue: anthropics/claude-code#63190
(CLI, `area:tui`, open, no Anthropic reply as of 2026-11-02). Earlier requests (#49373, #48268)
were closed by a bot as duplicates.

Practical workarounds: leave the text unsent in the input box until the turn ends; press `↑` to
pull a queued message back before the next tool result absorbs it; or say "after you finish, …"
in the message so the model defers it itself.

🧪 Full conversation: [queue-vs-steer.md](../../vegerot/ai-conversations/claude/queue-vs-steer.md).

### PTC and the local `REPL` tool: PTC never; `REPL` off in 2.1.317 external builds 🔬🧪

Question: does Claude Code use PTC (the cookbook's `tool_use/programmatic_tool_calling_ptc.ipynb`) or
a REPL / Code-Mode style tool for its own tool calls? Checked 2026-11-02 on 2.1.317 (devbox,
`linux`).

**API PTC: no.** PTC is server-side: a tool opts in with `allowed_callers:
["code_execution_20250825"]`, Claude writes Python in the code-execution container, and `tool_use`
blocks carry a `caller` field. The 2.1.317 binary has no `allowed_callers`, no `code_execution_20…`
request tool and no `programmatic_tool` string. `server_tool_use` / `code_execution_tool_result`
appear only as *response*-block parsing in the bundled SDK. The changelog has no PTC entry.

**Local `REPL` tool: shipped in 2.1.265, switched off in 2.1.317.** See
[Local `REPL`](#local-repl-javascript-tool-orchestration-inside-claudes-bun-process) above for the
2.1.265 mechanism (Bun `vm` context in the same process; opt-in via `CLAUDE_CODE_REPL`).

- 🧪 `claude mcp serve` on 2.1.317 does **not** list `REPL`, with or without `CLAUDE_CODE_REPL=1`
  (2.1.265 listed it once the variable was set). Test script: a stdio `initialize` + `tools/list`.
- 🔬 `CLAUDE_CODE_REPL` appears once in the 2.1.317 binary, in a list of env-var *names*. No
  expression reads it, and `CLAUDE_REPL_MODE` is absent.
- 🔬 `replMode: rj()` is still passed to telemetry, but one `function rj(){return!1}` sits in a run
  of `return!1` stubs — the shape external builds get when an internal-only branch is removed at
  build time. Minified names are reused across modules, so treat this as strong evidence, not proof.
- 🔬 `tengu_slate_harbor_experiment` has been **repurposed**: in 2.1.317 it gates the new `/init`
  prompt (`CLAUDE_CODE_NEW_INIT || flag`), not the REPL. The 2.1.265 note about the flag no longer
  applies to this build.
- 🔬 Only the tool name constants (`"REPL"`) remain. The `vm.createContext` hits in the binary are
  Bun's own `node:vm` internals, not Claude's REPL implementation.
- 🧪 This session's own tool list has `Read`/`Bash`/`Edit` directly visible. REPL mode would hide
  them, so it was not active here.

Not done: bisecting 2.1.266–2.1.316 to find when it was removed; the binary is a Bun *bytecode*
build, so string searches can miss code. The older `src/` snapshot's `REPLTool/constants.ts` gated
it on `USER_TYPE === 'ant'` — that matches 2.1.317 but **not** 2.1.265, where build eligibility
returned true. Do not cite the snapshot for what an external build does.

**Adjacent, not PTC:** the public `Workflow` tool runs a JS script that orchestrates *subagents*; it
does not script ordinary tool calls.

🧪 Full conversation: [ptc-vs-local-repl.md](../../vegerot/ai-conversations/claude/ptc-vs-local-repl.md).

## 2.1.318

Recorded **2026-11-03** while comparing Claude Code memory with Codex memory.

### Memory: the five layers

| Layer | Where | Who writes it | How it reaches the model |
|---|---|---|---|
| Instructions (`CLAUDE.md`, rules) | managed → user → project → local | the human | whole files in the system prompt (see 2.1.234) |
| Auto-memory | `~/.claude/projects/<sanitized-git-root>/memory/` | the main agent, with the Write/Edit tools | `MEMORY.md` index loaded every session; topic files are read on demand or recalled |
| Extract-memories fork | same directory | a background fork at the end of each turn | same as auto-memory |
| Session memory | 📦 `<projectDir>/<sessionId>/session-memory/summary.md` (🔬 that path string is gone from 2.1.318) | a background fork, periodically | 🔬 `current_session_memory` attachment; 📦 feeds compaction |
| Agent memory | `~/.claude/agent-memory/<type>/`, `.claude/agent-memory/<type>/`, `.claude/agent-memory-local/<type>/` | the subagent | the subagent's own `MEMORY.md`, inlined in its system prompt |

📦 `memdir/paths.ts`: the auto-memory directory key is the **canonical git root**, so every
worktree of a repo shares one memory directory. Override order:
`CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` → `autoMemoryDirectory` (policy/flag/local/user settings only;
project settings are excluded so a repo cannot point memory at `~/.ssh`) → default. Off switches:
`CLAUDE_CODE_DISABLE_AUTO_MEMORY`, `--bare`, `autoMemoryEnabled: false`.
⚠️ 📖 The current docs (<https://code.claude.com/docs/en/memory#storage-location>) supersede the
"project settings excluded" part: `autoMemoryDirectory` is read from **every** settings scope, and
a project's `.claude/settings.json` or `.claude/settings.local.json` value is honored "under the same
workspace trust rule as hooks". With `permissions.blockReadsOutsideWorkingDirectories` on, a
directory chosen by a repository's settings is neither loaded nor written. The docs also say:
`CLAUDE_CODE_PROJECT_DIR_NAME` (≥ 2.1.234) overrides the `<project>` key; memory files are exempt
from the `cleanupPeriodDays` sweep; Claude Code stamps a `modified` ISO 8601 frontmatter field on
each memory write; self-hosted environments default auto memory **off**; the `/memory` toggle
cannot turn auto memory back on in a background session or one that Claude itself started.

📦 `memdir/memdir.ts`: `MEMORY.md` is an index, capped at **200 lines and 25,000 bytes**. Past either
cap it is cut and a warning is appended. The prompt fixes a closed four-type taxonomy
(`user`/`feedback`/`project`/`reference`) and forbids saving anything derivable from the code or
git history. 🔬 "is an index, not a memory" and "Only part of it was loaded" are both in the
2.1.318 binary.

📦 `services/extractMemories/extractMemories.ts`: when the model ends a turn with no tool calls, a
forked agent that shares the parent's prompt cache scans the new messages and writes memories.
It can only Write/Edit inside the memory directory. If the main agent already wrote a memory in
that range, the fork skips it, so the two never both write for the same turn. The gate is a
GrowthBook flag. 🔬 `tengu_passport_quail` is in the binary.

📦 `memdir/findRelevantMemories.ts`: **recall** sends the frontmatter headers of the memory files
to Sonnet, which picks up to 5 files relevant to the current query (`MEMORY.md` excluded,
already-surfaced files filtered out). 📖 CHANGELOG lists "memory recall" fixes, so it ships.

📦 `services/autoDream/`: a "dream" consolidation fork runs when ≥ 24 h **and** ≥ 5 sessions have
passed since the last one. 🔬 "You are performing a dream" is in the binary. 📖 Not mentioned in
the public CHANGELOG or the memory docs. The publicly announced "Dreams" (research preview, May
2026) is a separate **Managed Agents API** feature that consolidates memory stores. Web articles
that describe a Claude Code `/dream` command could not be confirmed from an Anthropic source.

🔬 Drift from `src/`: the snapshot's team-memory HTTP sync (`/api/claude_code/team_memory`) and
its "Searching past context" prompt section are **not** in 2.1.318. Team memory prompt text is
still there; sync now goes through a `memory-watcher` configured by `CLAUDE_MEMORY_STORES`
(JSON). 📖 2.1.172: "Fixed memory recall not finding mounted team memory stores".

⚠️ Supersedes the 2.1.234 note "`AGENTS.md` is never auto-loaded". 📖 2.1.277: "in a project
with no CLAUDE.md, Claude Code reads AGENTS.md instead", toggled under "Project instructions" in
`/config`. 🧪 This session in `vegerot/ai-conversations` (no `CLAUDE.md`) received its `AGENTS.md`
as project instructions.

🧪 Full comparison across six coding agents: [memory-across-coding-agents.md](../../vegerot/ai-conversations/claude/memory-across-coding-agents.md).

### `invoked_skills`: how loaded skill text survives compaction and resume

Checked 2026-11-16 against 2.1.326.

- 🗺️ `src/` (`bootstrap/state.ts`, `services/compact/compact.ts`, `utils/conversationRecovery.ts`):
  every skill load (the `Skill` tool or a typed `/name`) stores name, path, full text, time, and
  agent ID in an in-memory map. The key is `<agentId>:<name>`, so a second load of the same skill
  replaces the first. Nothing is written to the transcript at load time.
- At compaction the map becomes one `invoked_skills` attachment in the transcript: newest skill
  first, each skill cut to 5,000 tokens, 25,000 tokens in total, skills over the total dropped.
  Subagent skills stay out of the main session's attachment (📖 "Fixed skills invoked by subagents
  incorrectly appearing in main session context after compaction").
- On `--resume` the map is rebuilt from the `invoked_skills` attachments in the transcript.
- 🧪 Real transcripts in `vegerot/ai-conversations`: attachment shape is
  `{type, skills: [{name, path, content}]}`; `path` looks like `userSettings:sapling`,
  `projectSettings:archive-conversation`, `bundled:claude-api`. `claude-api` was cut to exactly
  20,000 characters and ends with "[... skill content truncated for compaction; use Read on the
  skill path if you need the full text]". The 25,000-token total is not re-checked in 2.1.326.
- 🔬 Drift from `src/`: the reminder text is now "The following skills were invoked EARLIER in this
  session (before the conversation was compacted), not on the current turn. They are shown here
  for context only so you remain aware of their guidelines." (`src/` said "Continue to follow
  these guidelines"). 📖 Matches "Fixed skills invoked before auto-compaction being re-executed
  against the next user message". The binary also builds an optional `mcpSkillEntries` field.
- The terminal shows the attachment as "Skills restored (<names>)".
- ⚠️ Not a usage log: a session that never compacted has no `invoked_skills` attachment. To list
  skill use, read the `Skill` tool calls and `<command-name>` tags instead.

## 2.1.329

### Automatic Git context is not a model tool call 🔬📦📖

Verified 2026-11-19 against the installed 2.1.329 executable and freshly fetched
`claude-code` release notes (`688120e`, 2026-11-20 00:35 UTC). The source snapshot
remains only a map, not proof of historical binary behavior.

- 📦 `src/context.ts:36–148` assembles branch, default branch, status, five recent
  commit subjects, and Git user identity as conversation context. This happens
  outside the model's Read/Bash tool calls.
- 🔬 Current binary confirms the assembly and its stable output labels:
  `Current branch`, `Main branch`, `Git user`, `Status`, `Recent commits`.
  It invokes Git status/log/config and resolves branch information separately.
- 🔬 Current binary directly reads `.git/HEAD` and watches Git config and
  `refs/remotes/origin/HEAD`. It also contains an `info/exclude` read while
  preparing a local Git view. These are local implementation operations, not
  proof of verbatim transmission of those files.
- 📖 Current changelog confirms that Git status is given to Claude at session
  start (including fixes to unavailable status and the first file's staged
  marker), and describes changes to automatic Git-status execution frequency.
- 🔬 The current PostToolUse payload schema includes both `tool_input` and
  `tool_response`, consistent with `src/utils/hooks.ts:3460`. Passing those
  values to a local hook does not prove that the hook uploads or retains them.

Consequence: absence of a Read tool call cannot establish absence of local file
access **or** absence of derived repository information in model context. A local
file-open record does not, conversely, prove that the complete file was sent to
an inference provider. To reconstruct an older incident, establish the deployed
version and examine its actual records rather than attributing today's code to it.
