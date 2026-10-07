# TraceVault

TraceVault is a local-first trace platform for AI coding assistant conversations.

It looks for trace files under the home directories of local tools (Claude Code, Codex CLI, Gemini CLI, Kimi Code, Copilot CLI), normalizes them into one schema, and exposes them through:

- CLI
- TUI
- Web UI (full + lite)
- REST API (with Swagger)
- An MCP-style tool server (stdio + HTTP)

> **About this README (reviewed 2026-10-06).** The repository is a single-commit prototype
> (`0.1.0`, about 3,800 lines of TypeScript/TSX across five packages and two React apps). This
> README was checked line by line against the source. Where the original description promised
> more than the code does, the text now says what the code does and points at the file and line.
> Nothing here was built or run for the review: dependencies are not installed in this snapshot.
> The only exception is the redaction table in [Redaction](#redaction), which comes from running
> the regexes from `packages/core/src/redaction.ts` in plain Node. Every other "this will happen"
> statement is a prediction from reading the code. Each one comes with a way to check it.

## Contents

1. [What problem TraceVault solves](#what-problem-tracevault-solves)
2. [Status at a glance](#status-at-a-glance)
3. [Core design goals](#core-design-goals)
4. [Architecture](#architecture)
5. [How the app works, end to end](#how-the-app-works-end-to-end)
6. [Security model](#security-model)
7. [Configuration and runtime files](#configuration-and-runtime-files)
8. [REST API surface](#rest-api-surface)
9. [Repository layout](#repository-layout)
10. [Quick start](#quick-start)
11. [CLI commands](#cli-commands)
12. [Testing coverage](#testing-coverage)
13. [Known issues](#known-issues)
14. [Guided reading path](#guided-reading-path)
15. [Exercises](#exercises)
16. [Roadmap ideas](#roadmap-ideas)
17. [Screenshots](#screenshots)

## What Problem TraceVault Solves

AI coding assistants generate valuable context, but that context is fragmented:

- Every tool stores traces in different directories and formats.
- Teams can't easily search history across assistants and projects.
- Debugging agent failures is hard without a unified session view.
- Exporting traces safely is risky without structured redaction.
- Opening local paths from remote/UI calls can be unsafe if path checks are weak.

TraceVault's answer is a single abstraction over local trace files. One service layer
(`TraceVaultService`) feeds every interface, and one normalized model
(`Source → Project → Session → Turn`) is what the CLI, TUI, REST API, MCP tools and web apps
all see.

## Status at a glance

Read this table before the rest. It separates what is wired end to end from what is only a stub.

| Area | What exists in code | What to know |
|---|---|---|
| Source adapters | Five adapters (`claude`, `kimi`, `gemini`, `copilot`, `codex`) | All five are the **same** generic file walker (`FileSourceAdapter`) with a different display name. None of them knows its tool's real file format. See [Source discovery](#1-source-discovery-and-normalization). |
| Normalized model | `Source`, `Project`, `Session`, `Turn`, `ParseError` in `packages/core/src/types.ts` | Implemented and used everywhere. |
| Service layer | `TraceVaultService` (`packages/core/src/service.ts`) | Implemented. Every call rescans the disk, and there is no cache. |
| DuckDB indexer | `TraceIndexer` (`packages/indexer/src/lib.ts`) | Implemented. Search uses `LIKE`, not the FTS index it creates. Memory fallback only lives inside one process. |
| REST API + Swagger | Fastify app (`packages/server/src/app.ts`) | Implemented. Routes have no JSON schemas, so Swagger lists paths without request or response shapes. |
| MCP | `packages/mcp/src/index.ts` | A **custom** line-delimited JSON protocol that borrows the MCP method names `tools/list` and `tools/call`. It has no JSON-RPC 2.0 envelope, no `initialize` handshake and no tool input schemas, so standard MCP clients should not be expected to connect. The roadmap's "full official MCP SDK wiring" is this gap. |
| CLI | Commander program (`packages/cli/src/index.ts`) | Implemented, with more commands than the original README listed. See [CLI commands](#cli-commands). |
| TUI | blessed 3-pane UI (`packages/cli/src/tui.ts`) | Implemented. |
| Web (full) | React 19 + `HashRouter` (`apps/web/src/App.tsx`) | Dashboard, Explorer, Search, Session detail. The Share page is a placeholder. |
| Web (lite) | `apps/lite/src/LiteApp.tsx` | Health, sources and "open in VS Code / Cursor" buttons. |
| Redaction | `packages/core/src/redaction.ts` | Implemented, with surprising edges. See [Redaction](#redaction). |
| Remote ingest | `POST /api/v1/ingest` + `tracevault agent watch` | The server appends payloads to a JSONL file. Nothing reads that file back. |
| Tests | 4 files, 5 test cases | See [Testing coverage](#testing-coverage). |
| Screenshots | `docs/screenshots/` | Only a `.gitkeep`. No images are committed. |

## Core Design Goals

1. Local-first by default
   - Data lives on your machine. Config, runtime state, index, bundles and ingested payloads all go under `~/.tracevault/`.
   - The server binds `127.0.0.1` by default (`server.host` in the default config).
   - Remote ingestion is opt-in: someone has to run `tracevault agent watch --push …`. The `remote.enabled` config flag exists but no code reads it.

2. Uniform abstraction
   - All sources map into `Source -> Project -> Session -> Turn`.

3. Fast exploration and search
   - DuckDB indexer (`tracevault-indexer`) for sync/search/stats.
   - Fallback paths when the DuckDB native binding is unavailable (in-memory index), and a no-index fallback in the service (`searchFallback`, `usageStats`).

4. Agent-grade interfaces
   - Tool calls with cursor/limit pagination on the high-volume tools (`list_sessions`, `get_session_entries`, `search_sessions`).

5. Security-first path handling
   - Canonicalization plus symlink-aware allowlist checks for `POST /api/v1/open-in`.

6. Safe sharing/export
   - Redaction profiles for secrets, paths and fenced code blocks.

Goals 1, 5 and 6 each have gaps that a reviewer should know about. They are listed in
[Security model](#security-model) and [Known issues](#known-issues).

## Architecture

### Package graph

```
                 ┌──────────────────────────┐
                 │  @tracevault/cli         │  bin: tracevault
                 │  index.ts  tui.ts        │  (TUI when run with no args)
                 │  setup.ts                │
                 └──┬─────────┬─────────┬───┘
                    │         │         │
          ┌─────────▼──┐  ┌───▼─────┐  ┌▼──────────────┐
          │ @tracevault│  │@trace-  │  │ @tracevault/  │
          │ /server    │  │vault/mcp│  │ indexer       │ bin: tracevault-indexer
          │ Fastify    │  │ stdio + │  │ DuckDB or     │
          │ REST+static│  │ HTTP    │  │ memory        │
          └─────┬──────┘  └──┬──────┘  └──────┬────────┘
                │            │                │
                └────────────┼────────────────┘
                             │
                   ┌─────────▼──────────┐
                   │  @tracevault/core  │  no runtime dependencies
                   │  types, config,    │
                   │  adapters, service,│
                   │  security,         │
                   │  redaction, token  │
                   └────────────────────┘

   apps/web  (React 19 + react-router HashRouter)  ─┐ talk to /api/v1/* over HTTP
   apps/lite (React 19, single component)          ─┘ served as static files by the server
```

`server` and `mcp` both depend on `indexer`, and `indexer` depends on `core`. `core` has no
`dependencies` in its `package.json`: it uses only Node built-ins (`fs`, `path`, `os`,
`crypto`). That makes it the easiest package to read and test in isolation.

The workspace is pnpm (`pnpm-workspace.yaml` lists `packages/*` and `apps/*`). The root
`package.json` pins `pnpm@10.6.1` through `packageManager`, which is why every command goes
through `corepack pnpm`.

### Data model

From `packages/core/src/types.ts`:

| Type | Key fields | Notes |
|---|---|---|
| `Source` | `id: SourceId`, `displayName`, `rootPath`, `enabled` | `SourceId` is `'claude' \| 'kimi' \| 'gemini' \| 'copilot' \| 'codex' \| 'custom'`. `custom` has no config entry and no adapter. Only the tests use it. |
| `Project` | `id`, `sourceId`, `path`, `displayPath`, `name`, `lastActivityAt` | `displayPath` replaces your home directory with `~` (`collapseHomePath`). |
| `SessionRef` | `id`, `projectId`, `sourceSessionRef`, `updatedAt` | A cheap pointer to one file. `sourceSessionRef` is the absolute file path. |
| `Session` | `turns`, `errors`, `model`, `metadata`, `filesReferenced`, timestamps | The fully parsed file. |
| `Turn` | `userText`, `assistantText`, `thinkingBlocks[]`, `toolCalls[]`, `toolResults[]`, `tokenUsage?` | One turn per JSON array item or per JSONL line. |
| `ParseError` | `scope: 'project' \| 'session' \| 'turn'`, `message`, `context?` | Parse problems are stored on the session instead of thrown. |

### How IDs are made

IDs are content-free hashes of locations, built by `stableHash` (`packages/core/src/hash.ts`):
the first 20 hex characters of a SHA-256.

- Project ID = `stableHash("<sourceId>:<absolute project dir>")`
- Session ID = `stableHash("<sourceId>:<projectId>:<absolute file path>")`
- Export bundle ID = `stableHash(JSON.stringify({ id, updatedAt, profileName }), 32)`

The consequences:

- IDs are stable across runs and machines as long as the paths are the same.
- Moving a tool's home directory, or changing a source `path` in config, changes every ID under it. Old links and old index rows stop resolving.
- A session ID says nothing about its content. Two copies of the same file in different folders get different IDs.
- Bundle IDs change whenever the file's mtime changes, because `updatedAt` is the mtime.

## How the App Works (End-to-End)

### 1) Source discovery and normalization

`packages/core/src/adapters/` holds the adapters. `buildAdapters(config)` in `adapters/index.ts`
creates five of them, but they share one implementation:

- `ClaudeAdapter` and `CodexAdapter` (`claude.ts`, `codex.ts`) are one-line subclasses of `FileSourceAdapter` that only set the ID and display name.
- `kimi`, `gemini` and `copilot` use `GenericSourceAdapter` (`stub.ts`), which does the same thing from a name table.

So every source is discovered and parsed by the same rules in `fileAdapter.ts`:

**Projects.** Each immediate subdirectory of the source root becomes a "project". If the root
has no subdirectories, the root itself becomes the one project. This is a filesystem idea of a
project, not a code-repository idea. For a tool home like `~/.claude`, every top-level folder in
it becomes a TraceVault project, whatever that folder holds.

**Sessions.** Every file under a project directory, at any depth, with extension `.json`,
`.jsonl`, `.log`, `.md` or `.txt` becomes a session (`SUPPORTED_EXTENSIONS`, line 9). That
includes settings files and notes. They show up as sessions whose single turn is the
serialized file, with a `ParseError` explaining the fallback. Sessions are sorted newest first
by file mtime, and `updatedAt` is that mtime.

**Parsing a file** (`readSession`) tries three strategies in order:

1. **Whole-file JSON.** Three shapes are accepted:
   - an array, where each item is a turn;
   - an object with `turns: []`;
   - an object with `messages: []`.

   For the object shapes, `model` and `startedAt` are read from the top level, and the whole object is kept as `metadata`. Any other JSON (an object without either array, or a scalar) becomes one turn holding the serialized value, plus a `session`-scope `ParseError`.
2. **JSONL.** Each non-empty line is parsed separately. A line that fails to parse becomes a turn holding the raw line in `userText`, plus a `turn`-scope `ParseError` with the first 120 characters.
3. **Raw text.** The whole file becomes one turn's `userText`, plus a `session`-scope `ParseError` saying "Session parsed as raw text fallback".

**Normalizing one turn** (`normalizeTurn`, line 301) reads only these **top-level** keys:

| Input key | Becomes |
|---|---|
| `user` | `userText` (wins over `role`/`content`) |
| `assistant` | `assistantText` (wins over `role`/`content`) |
| `role` + `content` (or `text`) | `userText` if role is `user`, `assistantText` if role is `assistant`, otherwise dropped |
| `thinking` (string or array) | `thinkingBlocks` |
| `tool_calls[].name/args/time` | `toolCalls` (`args` is stringified when it is an object) |
| `tool_results[].output/status` | `toolResults` |
| `token_usage.prompt/completion/thinking` | `tokenUsage` |
| `timestamp` | `timestamp` |

This is the most important thing to understand about TraceVault's parsing. A format that nests
these fields gives turns with empty text, and no `ParseError` is recorded because the line
*was* valid JSON. One example is a line shaped like `{ "type": "user", "message": { "role": …, "content": … } }`,
which is how Claude Code's session JSONL is commonly described. The parser has no knowledge of
any specific tool's format. Before trusting the output for a source, run
`tracevault sessions view <id>` on one of your own files and check that the text came through.

A role other than `user` or `assistant` (for example `system` or `tool`) is dropped. So is
content in any other key.

**File references.** `extractFileRefs` scans the raw file for Windows drive paths
(`C:\…`) and Unix paths under `/Users`, `/home`, `/var` or `/etc`, and stores the unique matches
in `filesReferenced`. Paths elsewhere (`/opt`, `/tmp`, `~/…`) are not collected.

### 2) Service layer

`TraceVaultService` (`packages/core/src/service.ts`) is the one API that the CLI, server, MCP
and indexer call:

- `listSources`, `sourceStatus` (adds `detected`: does the root path exist?)
- `listProjects(filterSourceId?)`: skips disabled sources and sources whose root is missing
- `listSessions(projectId)`, `listAllSessions()`
- `getSession(id)`, `resolveSession(id)`
- `searchFallback(query, limit)`: case-insensitive substring match over user, assistant and thinking text
- `usageStats()`: session/turn totals, prompt/completion token sums, tool-call frequency, sessions per day

Sharing one service keeps the interfaces consistent. Its cost model is the thing to learn:

- **Nothing is cached.** `resolveProjectCache()` builds a fresh `Map` on every call, despite the name.
- `listProjects()` walks and `stat`s every file under every enabled source root, just to compute each project's `lastActivityAt`.
- `getSession(id)` rebuilds the project map, then lists sessions project by project until it finds the ID. A lookup costs a walk of the whole tree.
- `searchFallback` and `usageStats` call `listAllSessions()` and then `getSession()` **for each session**. With N session files that means roughly N full tree walks, plus reading every file.
- `indexer.sync()` follows the same pattern (`listSessions` then `getSession` per ref).

On a small test tree this costs nothing. On a large real `~/.claude` or `~/.codex` it is the
main reason a server start (which syncs first) or a fallback search will be slow. Caching the
project map and keeping a ref-to-adapter index for the duration of one call is the obvious first
optimization (see [Exercises](#exercises)).

Note also that `usageStats().totalSessions` counts refs, not successfully read sessions, and that
thinking tokens are parsed but never summed.

### 3) Indexing and analytics

`packages/indexer/src/lib.ts` implements `TraceIndexer`:

- `init()` tries `await import('duckdb')`. `duckdb` is an `optionalDependency`. If the import or connection fails, the indexer switches to `memory` mode and writes `[tracevault-indexer] DuckDB unavailable, using memory fallback: …` to stderr.
- In DuckDB mode, `setupSchema()` creates seven tables: `projects`, `sessions`, `turns`, `tools`, `thinking_blocks`, `stats_daily` and `parse_errors`. It then tries `INSTALL fts`, `LOAD fts` and `PRAGMA create_fts_index('turns', 'text')`, and ignores any failure.
- `sync(service)` empties the index, then walks projects and sessions through the service and inserts every session, turn, thinking block, tool call, tool result and parse error. It then rebuilds `stats_daily` in one `INSERT … SELECT`. A `tool_result` row goes into the `tools` table with `tool_name = 'tool_result'`.
- `search(query, limit)` runs `WHERE lower(text) LIKE '%query%'`, most recently inserted rows first (`ORDER BY rowid DESC`), with the limit clamped to 1–200 and text cut to 500 characters. The FTS index is never queried. The extension load only affects whether `setupSchema` throws.
- `stats()` aggregates from `turns`, `tools` and `stats_daily`.
- `watch(service, intervalMs = 15000)` is an infinite loop of full re-syncs.

The CLI binary (`bin/tracevault-indexer.js` → `dist/index.js`) exposes:

```bash
tracevault-indexer sync
tracevault-indexer watch --interval 15000
tracevault-indexer search <query> --limit 30
tracevault-indexer stats
```

**What the memory fallback really means.** In memory mode the index is a few arrays inside the
current process. The long-running server and MCP processes sync once at startup, then answer
search and stats from memory, so for them the fallback works. The standalone
`tracevault-indexer search` and `tracevault-indexer stats` commands start a new, empty process
and never sync. In memory mode they will always return `[]` and zero totals. Only DuckDB mode
persists anything to `~/.tracevault/index.duckdb`.

**Freshness.** The server and MCP sync once when they start and never again. `config.index.watch`
is asked about in the setup wizard and saved, but no code reads it. To see new sessions in
`/api/v1/search`, restart the server, or (in DuckDB mode only) run `tracevault-indexer sync` or
`watch` in another process.

SQL is built by string interpolation through a `quote()` helper that doubles single quotes.
The inserted values are local file contents, so this is not a remote injection path. It is,
though, the reason a `turns` row costs one round trip per statement.

### 4) REST + Swagger

`packages/server/src/app.ts` builds a Fastify 5 app:

- `@fastify/swagger` with an OpenAPI `bearerAuth` scheme, and `@fastify/swagger-ui` at `/swagger`.
- A global `preHandler` hook that runs the bearer check only when `request.url` starts with `/api/v1` (line 112). `/swagger`, `/share/:bundleId` and the static apps are therefore public.
- The `/api/v1/*` routes listed in [REST API surface](#rest-api-surface).
- Static hosting. `apps/web/dist` is served at `/` in full mode, and `apps/lite/dist` is served at `/` in lite mode or at `/lite/` in full mode. If the web build is missing, `/` returns a small HTML page that points to `/swagger`.

`packages/server/src/index.ts` (`startServer`) does the following in order:

1. Loads the config.
2. Generates and saves a bearer token if none exists, and **prints it to stdout**.
3. Runs a full index sync if `index.enabled` is set.
4. Listens. `port: 0` means the OS picks a free port.
5. Records `{ name, pid, host, port, url, startedAt }` under `serve` or `serve-lite` in `~/.tracevault/runtime.json`.
6. Opens a browser through `cmd /c start`, `open` or `xdg-open`, unless told not to.

### 5) MCP-style tool server

`packages/mcp/src/index.ts` offers nine tools:

| Tool | Arguments | Returns |
|---|---|---|
| `list_sources` | none | `sourceStatus()` |
| `list_projects` | none | all projects (not paginated) |
| `list_sessions` | `projectId?`, `cursor?`, `limit?` (default 30) | `{ items, nextCursor }` |
| `get_session_metadata` | `sessionId` | summary: counts, model, timestamps |
| `get_session_entries` | `sessionId`, `cursor?`, `limit?` | paginated turns |
| `search_sessions` | `query`, `cursor?`, `limit?` | paginated hits (from up to 500 index or fallback rows) |
| `get_usage_stats` | none | indexer stats or service stats |
| `compare_sessions` | `leftId`, `rightId` | both summaries + turn delta + tools used by only one side |
| `export_session_bundle` | `sessionId`, `profile?` | a bundle ID and a redacted summary. It does **not** write a bundle to disk, unlike `POST /api/v1/export` with `format: "bundle"`. |

Cursors are base64url-encoded integer offsets. `limit` is clamped to 1–200.

**Wire protocol.** Both transports speak a simple request/response shape, not the MCP
specification:

```jsonc
// request (one JSON object per line on stdin, or the POST /mcp body)
{ "id": 1, "method": "tools/call", "params": { "name": "list_sessions", "arguments": { "limit": 5 } } }
// response
{ "id": 1, "result": { "items": [ … ], "nextCursor": "NQ" } }
```

`tools/list` returns `{ tools: ["list_sources", …] }`: names only, with no descriptions or input
schemas. Unknown methods get `{ error: "Unsupported method" }`. There is no `jsonrpc: "2.0"`
field, no `initialize`/`initialized` exchange, and no `content: [...]` wrapping of results.
These are what MCP clients expect, so connecting a real MCP client needs the SDK wiring that
the roadmap mentions. The stdio transport also writes a banner line
(`[tracevault-mcp] stdio transport ready`) and, on first run, the generated token to **stdout**,
which is the protocol channel itself.

HTTP mode listens on `server.host` with its own port, serves only `POST /mcp`, and checks the
same bearer token. Its header check is case-sensitive (`Bearer `), while the REST server accepts
any capitalization of the scheme.

### 6) CLI + TUI

`packages/cli` is the main user entry point. Its `bin` is `tracevault → dist/index.js`. With no
arguments it launches the TUI, and with arguments it runs a Commander program. The full command
list is in [CLI commands](#cli-commands).

TUI (blessed) provides a 3-pane workflow:

- left: project browser
- middle: sessions list (first 10 characters of the ID + updated time)
- right: session viewer

Keybindings:

- `/` filter projects by name or display path
- `s` cycle the source filter: all → claude → kimi → gemini → copilot → codex
- `t` toggle tree view (`source :: ~/path`) and flat view (`name (source)`)
- `e` export the selected session to `./tracevault-export-<id>.md`. This always uses the `safe` profile, and the file holds the plain-text viewer format despite the `.md` name.
- `esc` scroll the viewer back to the top, or if it is already there, move focus to the sessions list
- `q` / `Ctrl-C` quit

### 7) Web apps

- **Full app** (`apps/web/src/App.tsx`): routes `/dashboard` (stats JSON + source list), `/explorer` (projects → sessions → turns; tool calls are not shown here), `/search`, `/session/:id` (raw JSON) and `/share/:bundleId` (placeholder text only). It uses `HashRouter`, so the URLs look like `/#/explorer`. The bearer token is typed into a header input and kept in `localStorage` under `tracevault_token`.
- **Lite app** (`apps/lite/src/LiteApp.tsx`): shows `/api/v1/health` and the sources, and has an "Open-in" box that posts `{ path, app: "code" }` or `{ path, app: "cursor" }` to `/api/v1/open-in`.

Both apps send the token as `Authorization: Bearer <token>` with relative URLs. That means they
only work when the TraceVault server itself serves them. See the `dev` caveat in
[Quick start](#quick-start).

## Security Model

### Bearer auth

- REST `/api/v1/*` and MCP HTTP `POST /mcp` require the bearer token from `config.auth.token`, or from `TRACEVAULT_API_TOKEN`.
- Comparison uses `crypto.timingSafeEqual` (`packages/core/src/token.ts`) after a length check. An empty expected or supplied token always fails, so a server with no token rejects everything rather than accepting everything.
- Unauthorized responses carry `WWW-Authenticate: Bearer realm="tracevault"` (REST) or `realm="tracevault-mcp"` (MCP).
- Tokens come from `generateSecureToken()`: 32 random bytes, base64url-encoded.
- **Not covered by auth:** `/swagger`, the static apps, and `GET /share/:bundleId`. The share route answers "does this bundle exist?" and returns the bundle's absolute directory on disk.
- The token is printed to stdout when it is generated, and the web apps keep it in `localStorage`.

### Path sandboxing and `open-in`

`POST /api/v1/open-in` takes `{ path, app? }`. The allowlist is
`config.security.allowedBaseDirs` (default `~/dev`, `~/work`) **plus every discovered project
directory** (line 254). `assertAllowedPath` (`packages/core/src/security.ts`) then:

1. expands `~` and resolves to an absolute path;
2. if the path exists, resolves symlinks. With `resolveSymlinks: true` it uses `realpath` on the whole path. With `false` it still resolves the path when the *final* component is a symlink;
3. canonicalizes each base directory the same way;
4. requires the target to start with a base plus a trailing separator, compared **case-insensitively** on every OS.

That blocks the classic escape, where `~/dev/link → /etc` is followed by a request for
`~/dev/link/passwd`, as long as the target exists. The test in `security.test.ts` covers this.
Behaviours to be aware of:

- **The `app` field is not checked.** If it is present, the server runs `spawn(body.app, [resolvedPath], { detached: true })` (line 261). The path is sandboxed but the program is not. Any caller holding the token can start any executable on the machine, with an allowed path as its argument. The lite UI only ever sends `code` or `cursor`, but the API accepts anything. Restricting `app` to a fixed allowlist is the most important hardening item in this codebase.
- A path that does not exist is returned unresolved (line 13). A not-yet-existing file under a symlinked directory is therefore checked against its unresolved location.
- Case-insensitive comparison is right on Windows and default macOS, but too loose on case-sensitive Linux filesystems: `/home/me/Dev` passes for a base of `/home/me/dev`.
- A rejected path throws a plain `Error`. Fastify turns that into a **500**, not a 403.

### Redaction

There are two default profiles (`packages/core/src/config.ts`):

- `safe`: `stripPaths`, `stripSecrets`, `stripFileContents` all on
- `internal`: secrets stripped; paths and file contents kept

`redactSession` applies the profile to user, assistant and thinking text, to tool-call
arguments and to tool-result output. Under `stripPaths` it also replaces `sourceSessionRef` and
empties `filesReferenced`. Model, metadata and timestamps pass through untouched. Note that
`metadata` is the **entire** parsed JSON object for whole-file JSON sessions, so it is not
redacted at all.

The rules, in order:

1. **Secrets** (`stripSecrets`):
   - `api_key`/`api-key`/`apikey` followed by `:` or `=` and 12+ characters;
   - `token` followed by `:` or `=` and 12+ characters;
   - `sk-` followed by 16+ alphanumerics;
   - `ghp_` followed by 20+ alphanumerics.

   After that, any whitespace-separated word of 24+ characters with Shannon entropy ≥ 3.7 becomes `[REDACTED_HIGH_ENTROPY]`.
2. **Paths** (`stripPaths`): Windows drive paths and `/Users|home|var|etc/...` become `[REDACTED_PATH]`.
3. **File contents** (`stripFileContents`): fenced ```` ``` ```` blocks become `[REDACTED_FILE_CONTENT]`.

Results of running these exact regexes in Node (reproduced from the source, 2026-10-06):

| Input | `internal` | `safe` |
|---|---|---|
| `edit /home/alice/projects/tracevault/src/auth.ts now` | `edit [REDACTED_HIGH_ENTROPY] now` | same |
| `open ~/dev/tracevault/packages/core/src/security.ts` | `open [REDACTED_HIGH_ENTROPY]` | same |
| `api_key = "abcd1234efgh5678"` | `[REDACTED_SECRET]` | same |
| `ghp_ABCDEFGHIJKLMNOPQRSTUVWX1234` | `[REDACTED_SECRET]` | same |
| `password=hunter2hunter2hunter2` | unchanged | unchanged |
| `see /opt/app/config.yaml` | unchanged | unchanged |
| a message with inline `npm test` and a fenced ` ```ts ` block | unchanged | the fenced block becomes `[REDACTED_FILE_CONTENT]`; the inline code is kept |

Lessons from the table:

- The entropy rule runs before the path rule and catches long paths (entropy ≈ 3.8–3.9). The `internal` profile, which is meant to *keep* paths, therefore still removes most realistic ones.
- Short and unusual paths survive `safe`: `/opt/...`, `/tmp/...` and short `~/...` paths are not path-redacted.
- Passwords and other key names (`secret=`, `password=`, `Authorization: Bearer …` with a short token) are not caught unless the value happens to be 24+ high-entropy characters.
- Only fenced code is treated as file content. Indented code and inline code pass through.

Treat `safe` as a best-effort filter, not a guarantee, and review an export before sharing it.

### Remote agent

`tracevault agent watch --push <url> --token <token>` polls every 20 s by default. It POSTs any
session ID it has not seen before to the ingest URL. Three things to know:

- It sends the **raw** sessions. No redaction profile is applied.
- A session is marked as seen before the POST and whether or not the POST works, so a failed push is never retried. A rejected `fetch` (for example, the server is down) ends the command.
- Sessions that gain new turns are never re-sent, because "seen" is keyed by ID only.

On the receiving side, `POST /api/v1/ingest` appends `{ workspaceFingerprint, workspaceName,
receivedAt, sessions }` as one line to `~/.tracevault/ingest/<hash>.jsonl`. Nothing in the
codebase reads these files back. Ingested sessions do not appear in projects, search or stats.

## Configuration and Runtime Files

### Config

`~/.tracevault/config.json` is created with defaults the first time anything calls
`loadConfig()`. The defaults (`defaultConfig()` in `packages/core/src/config.ts`):

```json
{
  "sources": {
    "claude":  { "enabled": true,  "path": "~/.claude" },
    "kimi":    { "enabled": true,  "path": "~/.kimi" },
    "gemini":  { "enabled": false, "path": "~/.gemini" },
    "copilot": { "enabled": true,  "path": "~/.copilot" },
    "codex":   { "enabled": true,  "path": "~/.codex" }
  },
  "security": { "allowedBaseDirs": ["~/dev", "~/work"], "resolveSymlinks": true },
  "server":   { "host": "127.0.0.1", "port": 0, "openBrowser": true },
  "index":    { "enabled": true, "path": "~/.tracevault/index.duckdb", "watch": true },
  "redaction": {
    "defaultProfile": "safe",
    "profiles": {
      "safe":     { "stripPaths": true,  "stripSecrets": true, "stripFileContents": true },
      "internal": { "stripPaths": false, "stripSecrets": true, "stripFileContents": false }
    }
  },
  "remote": { "enabled": false, "workspaceName": "local-workspace",
              "ingestUrl": "http://127.0.0.1:8784/api/v1/ingest", "token": "" },
  "auth": { "token": "" }
}
```

Gemini is the only source that is off by default.

Loading merges your file over these defaults one level deep: each section is spread separately,
and redaction profiles are merged by name. You can therefore add a custom profile without
restating the built-in ones.

**Environment overrides** (`applyEnvOverrides`), applied after the file is read:

| Variable | Overrides |
|---|---|
| `TRACEVAULT_SERVER_HOST` | `server.host` |
| `TRACEVAULT_SERVER_PORT` | `server.port` |
| `TRACEVAULT_API_TOKEN` | `auth.token` |
| `TRACEVAULT_INDEX_PATH` | `index.path` |

The overrides become part of the in-memory config object. Commands that later call
`saveConfig(config)` write them into `config.json`. Those commands are `token`,
`config security.allowedBaseDirs add`, and a server or MCP start that has to generate a token.
After that, the env value has become a file value.

**Keys that are read nowhere** (as of this snapshot):

- `index.watch`: the setup wizard sets it, but nothing reads it.
- `remote.enabled`, `remote.ingestUrl`, `remote.token`: only `remote.workspaceName` is used, by `agent watch`. The push URL and token come from CLI flags.
- `server.openBrowser` is honoured when `startServer` is called without an explicit value. The CLI `serve` commands always pass one: Commander's `--no-open` makes `open` default to `true`. In practice the browser opens unless you pass `--no-open`, whatever the config says.

`tracevault setup` walks through each source (enable? path?), the allowlist, symlink
resolution, open-browser and watch, then saves.

### Runtime state

`~/.tracevault/runtime.json` maps a service name to `{ name, pid, host, port, url, startedAt }`.
Four service names are written: `serve`, `serve-lite`, `mcp-stdio` and `mcp-http`.
`tracevault status` prints the file. Entries are only ever added or overwritten. The helper
`clearRuntimeService` exists but nothing calls it, so entries outlive the processes they
describe. Check the PID before trusting a URL from this file.

### Other files under `~/.tracevault/`

- `index.duckdb`: DuckDB index (DuckDB mode only)
- `bundles/<bundleId>/session.json` and `session.md`: written by `POST /api/v1/export` with `format: "bundle"`
- `ingest/<workspaceHash>.jsonl`: written by `POST /api/v1/ingest`

## REST API Surface

All `/api/v1/*` routes need `Authorization: Bearer <token>`. None of the routes declare
Fastify schemas.

| Method & path | Body / query | Returns | Notes |
|---|---|---|---|
| `GET /api/v1/health` | none | `{ ok, mode, indexer, dbPath, projectCount, sessionCount }` | Walks every source on each call. |
| `GET /api/v1/sources` | none | `sourceStatus()` | Includes `detected`. |
| `GET /api/v1/projects` | none | `Project[]` | Newest activity first. |
| `GET /api/v1/projects/{id}/sessions` | none | `SessionRef[]` | Unknown ID → `[]` (not 404). |
| `GET /api/v1/sessions/{id}` | none | `Session` | 404 if unknown. |
| `GET /api/v1/search?q=&limit=` | `q`, `limit` (default 30) | `{ mode, results }` | Empty `q` returns a bare `[]`, a different shape. `mode` is `duckdb`, `memory` or `fallback`. |
| `GET /api/v1/stats` | none | indexer stats, or service stats when there is no indexer | |
| `GET /api/v1/indexer/health` | none | `IndexerHealth` | `mode: "none"` when the index is disabled. |
| `POST /api/v1/export` | `{ sessionId, format?: "json" \| "md" \| "bundle", profile? }` | redacted JSON, Markdown string, or bundle info | Unknown profile names fall back to `safe`, but the response still reports the name you sent. |
| `POST /api/v1/open-in` | `{ path, app? }` | `{ ok, resolvedPath, launched }` | See [Path sandboxing](#path-sandboxing-and-open-in). Rejection → 500. |
| `POST /api/v1/ingest` | `{ workspaceFingerprint?, workspaceName?, sessions[] }` | `{ ok, storedAt, count }` | Append-only. Never read back. |
| `GET /share/{bundleId}` | none | bundle path + message | **No auth.** |
| `GET /swagger` | none | Swagger UI | **No auth.** |

Example:

```bash
TOKEN=$(jq -r .auth.token ~/.tracevault/config.json)
URL=$(jq -r .services.serve.url ~/.tracevault/runtime.json)
curl -s -H "Authorization: Bearer $TOKEN" "$URL/api/v1/search?q=middleware&limit=5"
curl -s -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"sessionId":"<id>","format":"md","profile":"safe"}' "$URL/api/v1/export"
```

## Repository Layout

| Path | Lines | Role |
|---|---|---|
| `packages/core/src/types.ts` | 135 | The whole data model and config shape |
| `packages/core/src/config.ts` | 143 | Defaults, merge, env overrides, `~` handling |
| `packages/core/src/adapters/fileAdapter.ts` | 356 | Discovery and parsing: the heart of the product |
| `packages/core/src/service.ts` | 186 | The shared API every interface calls |
| `packages/core/src/security.ts` | 53 | Path canonicalization + allowlist |
| `packages/core/src/redaction.ts` | 77 | Secret/path/code-block redaction |
| `packages/core/src/{hash,token,runtime}.ts` | 5 / 13 / 35 | IDs, bearer tokens, runtime.json |
| `packages/indexer/src/lib.ts` | 483 | `TraceIndexer` (DuckDB + memory) |
| `packages/indexer/src/index.ts` | 54 | `tracevault-indexer` CLI |
| `packages/server/src/app.ts` | 387 | REST routes, Swagger, static hosting |
| `packages/server/src/{auth,index}.ts` | 34 / 94 | Bearer pre-handler; `startServer` |
| `packages/mcp/src/index.ts` | 283 | Toolset + stdio/HTTP transports |
| `packages/cli/src/index.ts` | 372 | Every CLI command |
| `packages/cli/src/tui.ts` | 289 | blessed TUI |
| `packages/cli/src/setup.ts` | 77 | Setup wizard (enquirer) |
| `apps/web/src/App.tsx` | 307 | Full React UI |
| `apps/lite/src/LiteApp.tsx` | 104 | Lite React UI |
| `scripts/tree.mjs` | 19 | `pnpm tree`: prints the repo tree minus build/vendor dirs |

## Quick Start

### Prerequisites

- Node.js 20+ (the agent command uses the global `fetch`)
- Corepack enabled

### Install

```bash
corepack pnpm install
```

`duckdb` is optional. If pnpm blocks its build script, the indexer falls back to memory mode.
To get the native binding in a locked pnpm environment, approve the `duckdb` build script.

### Build and test

```bash
corepack pnpm build
corepack pnpm test
```

Build before testing. `packages/indexer/test/indexer.test.ts` imports `@tracevault/core`
directly, and `packages/server/src/auth.ts` (under test in `auth.test.ts`) imports it too. That
package resolves through its `package.json` `exports` to `dist/index.js`, which only exists after
a build. The two `core` tests import source files and do not need the build.

### Generate token and configure

```bash
corepack pnpm --filter @tracevault/cli exec tracevault token
corepack pnpm --filter @tracevault/cli exec tracevault setup
```

### Run full server

```bash
corepack pnpm --filter @tracevault/cli exec tracevault serve --port 0
```

The chosen URL is printed and recorded in `~/.tracevault/runtime.json`. Paste the token into
the web UI's header field.

### Run lite server

```bash
corepack pnpm --filter @tracevault/cli exec tracevault serve lite --port 0
```

### Run the MCP-style server

```bash
corepack pnpm --filter @tracevault/cli exec tracevault serve mcp --transport stdio
corepack pnpm --filter @tracevault/cli exec tracevault serve mcp --transport http --port 0
```

Try it by hand. In stdio mode, type one JSON object per line:

```json
{"id":1,"method":"tools/list"}
{"id":2,"method":"tools/call","params":{"name":"list_sessions","arguments":{"limit":3}}}
```

### Run indexer manually

```bash
corepack pnpm --filter @tracevault/indexer exec tracevault-indexer sync
corepack pnpm --filter @tracevault/indexer exec tracevault-indexer search auth
corepack pnpm --filter @tracevault/indexer exec tracevault-indexer stats
```

`search` and `stats` only return data in DuckDB mode. See
[the memory fallback note](#3-indexing-and-analytics).

### About `pnpm dev`

The root `dev` script runs the server (`tsx watch`) and the web app's Vite dev server together.
`apps/web/vite.config.ts` has no `server.proxy`, and the app fetches relative `/api/v1/...` URLs.
Those requests go to the Vite dev server, not Fastify, so the dev UI will not reach the API as
configured. Either add a proxy for `/api` to the server's port, or build the web app and use
`tracevault serve`.

## CLI Commands

Primary:

- `tracevault`: launches the TUI (when run with no arguments)
- `tracevault setup`: interactive wizard
- `tracevault token`: generate, save and print a new bearer token. This replaces the old one, so running servers keep the old token until restarted.
- `tracevault status`: print `runtime.json`
- `tracevault doctor`: config/runtime paths, source detection, runtime state

Source/project/session (all print JSON):

- `tracevault sources list|status`
- `tracevault projects list|tree|summary`: `tree` groups display paths by source, and `summary` counts projects per source
- `tracevault sessions list [--project <id>]`
- `tracevault sessions view <id>`: the full normalized session
- `tracevault sessions resolve <id>`: the `SessionRef`, including the source file path

Export:

- `tracevault export session <id> [--format md|json] [--profile <name>] [--out <dir>]`: the format defaults to `md`, the profile to `redaction.defaultProfile`, and the output to the current directory. Writes `tracevault-<id>.md` or `.json`.

Serve:

- `tracevault serve [--port 0] [--host <host>] [--no-open]`
- `tracevault serve lite [--port 0] [--host <host>] [--no-open]`, alias `tracevault serve-lite`
- `tracevault serve mcp [--transport stdio|http] [--port 0]`, alias `tracevault serve-mcp`

Index:

- `tracevault index-sync`: one-shot sync, prints indexer health

Security config helper:

- `tracevault config security.allowedBaseDirs add <dir>`

Remote agent helper:

- `tracevault agent watch --push <url> --token <token> [--interval 20000]`

## Testing Coverage

`vitest.config.ts` runs `packages/**/test/**/*.test.ts` in a Node environment. There are four
files with five test cases:

| File | Cases | What it proves | What it does not |
|---|---|---|---|
| `packages/core/test/security.test.ts` | 2 | A file directly under an allowed base passes, and a junction or symlink pointing outside is rejected | If creating the symlink throws (common on Windows without the right privileges), the second test returns early and **passes without asserting anything** |
| `packages/core/test/adapter.test.ts` | 1 | A `{ model, turns: [...] }` JSON file → one project, one session, two turns with role-mapped text and a tool call | JSONL, the raw-text fallback, parse errors, `messages: []`, nested formats |
| `packages/indexer/test/indexer.test.ts` | 1 | sync → search finds "auth" → stats count 1 session / 1 turn, through a mock adapter | Runs in whichever mode `init()` reaches, so CI may never exercise the DuckDB path. Tool rows, daily stats and resync are untested. |
| `packages/server/test/auth.test.ts` | 1 | `createBearerAuth` gives 401 + `WWW-Authenticate` without a token and 200 with one | The real app's URL-prefix hook, the case-insensitive scheme, and every route |

Untested and worth a test first:

- `redaction.ts`: the table above is effectively a ready-made test suite.
- `config.ts` merge and env overrides.
- `TraceVaultService` lookups.
- Every REST route, through `app.inject`.
- The MCP toolset and `paginate()`.

## Known Issues

These were found by reading the code for this README. Items marked *predicted* follow from
the code but were not executed. Verify them before acting.

1. **Importing the server or MCP package can start it** (*predicted*). `packages/server/src/index.ts:83` and `packages/mcp/src/index.ts:274` decide whether they are "main" with `process.argv[1]?.endsWith('index.js') || …endsWith('index.ts')`. The CLI's own entry is also `dist/index.js` (or `src/index.ts` under `tsx`), and it imports both packages statically. So the check looks true on every CLI invocation. That would start a full server and a stdio MCP loop next to whatever command you ran, including the TUI. *Check:* after a build, run `tracevault sources list` and see whether `[tracevault] serve running at …` or `[tracevault-mcp] stdio transport ready` appears and the process stays alive. *Fix:* compare `import.meta.url` with `pathToFileURL(process.argv[1]).href`, or move the auto-start into separate bin files.
2. **`open-in` launches any program** (`app.ts:261`). See [Path sandboxing](#path-sandboxing-and-open-in). The fix is an allowlist of editor commands.
3. **`/api/v1/stats` fallback never runs** (`app.ts:179`). `return indexer.stats()` inside `try` hands back the promise without awaiting it, so a rejection skips the `catch`. Use `return await`.
4. **A failed sync empties the index** (`lib.ts:89` vs `100`). `clearTables()` runs *before* `BEGIN TRANSACTION`, so `ROLLBACK` cannot bring the old rows back.
5. **Search ignores the FTS index.** `create_fts_index` is attempted, but `search()` uses `LIKE`. On a later `init()` against an existing DB the PRAGMA fails because the index exists, and the failure is silently ignored. Either query it with `match_bm25`, or drop the setup.
6. **Two `@fastify/static` registrations in full mode** (*predicted*, `app.ts:338` and `352`). When both `apps/web/dist` and `apps/lite/dist` exist (after a full `pnpm build`), full mode registers the plugin twice and neither registration sets `decorateReply: false`. `@fastify/static` documents that option as required for the second registration. Expect a decorator-already-added error at startup. *Check:* build both apps and run `tracevault serve`.
7. **The lite app under `/lite/` loads the wrong assets** (*predicted*). Vite's default `base: '/'` produces `/assets/…` URLs, so at `/lite/` the browser asks for root-level assets, which in full mode belong to the web app. Set `base: './'` or `'/lite/'` in `apps/lite/vite.config.ts`.
8. **The memory-mode indexer CLI returns nothing.** See [Indexing and analytics](#3-indexing-and-analytics).
9. **The stdio MCP transport writes non-protocol text to stdout**, and the protocol is not MCP-compliant. See [MCP-style tool server](#5-mcp-style-tool-server).
10. **`agent watch` pushes unredacted sessions and never retries.** See [Remote agent](#remote-agent).
11. **Every lookup rescans the disk.** See [Service layer](#2-service-layer).
12. **`runtime.json` is never cleaned up**, and `config.index.watch` / `remote.*` are dead config. See [Configuration](#configuration-and-runtime-files).
13. **A UTF-8 BOM before the shebang.** `packages/indexer/bin/tracevault-indexer.js` starts with the bytes `EF BB BF` before `#!/usr/bin/env node`. A Unix kernel only honours a shebang when `#!` is the first two bytes, so running the file directly on Linux or macOS is likely to fail. `apps/web/src/App.tsx` and `apps/lite/src/LiteApp.tsx` also begin with a BOM, which is harmless there.

## Guided Reading Path

A suggested order for a new contributor, about two to three hours in total:

1. **`packages/core/src/types.ts`** (10 min). Learn the five types and the config shape. Everything else moves these objects around.
2. **`packages/core/src/adapters/fileAdapter.ts`** (40 min). Read `listProjects`, `listSessions` and `readSession`, then `normalizeTurn`. Write down the accepted input shapes before you look at the table in this README, then compare.
3. **`packages/core/src/service.ts`** (20 min). For each method, count how many directory walks it triggers. This builds the cost intuition from [Service layer](#2-service-layer).
4. **`packages/core/test/adapter.test.ts`** (10 min). See how a temp-dir fixture drives the adapter. You will copy this pattern.
5. **`packages/server/src/app.ts`** (30 min). Read the hook, then each route. Mark which ones are authenticated, which are expensive and which touch the filesystem or spawn processes.
6. **`packages/core/src/security.ts` and `redaction.ts`** (20 min). Compare the design goals with the behaviours listed in [Security model](#security-model).
7. **`packages/indexer/src/lib.ts`** (30 min). Follow `sync()` and note where the transaction starts. Read `search()` and note what it does not use.
8. **`packages/mcp/src/index.ts`** (15 min). Compare its wire format with the MCP specification's `initialize` / `tools/list` / `tools/call` messages.
9. **`packages/cli/src/index.ts`** (15 min). Map each command to the service method it calls. The CLI is a thin shell over the service.

## Exercises

Ordered from easy to hard. Each has a check you can run.

**E1. Pin the parser's input contract (30 min).** Add tests to `adapter.test.ts` for:
- a JSONL file with one valid line and one broken line (expect 2 turns and 1 `turn`-scope error);
- a `{ messages: [...] }` file;
- a plain `.txt` file (expect the raw-text fallback error);
- a nested `{ message: { role, content } }` line (expect empty text and **no** error). That last test documents the current gap.

*Check:* `corepack pnpm test` passes with all four.

**E2. Turn the redaction table into tests (30 min).** Create `packages/core/test/redaction.test.ts` with the seven rows from [Redaction](#redaction) as `it.each` cases against `redactText`. *Check:* they pass on the current code. Then decide which rows are bugs and mark those as `it.fails`, so they flip when someone fixes them.

**E3. Fix the stats fallback (20 min).** Change `return indexer.stats()` to `return await indexer.stats()` in `app.ts`. Prove it with an `app.inject` test that passes a fake indexer whose `stats()` rejects. *Check:* the test gets service stats back, not a 500. Reverting the `await` makes it fail.

**E4. Make sync atomic (45 min).** Move `clearTables()` inside the transaction in `TraceIndexer.sync`. *Check:* write a DuckDB-mode test (skip it when `getMode() !== 'duckdb'`) whose second sync uses an adapter that throws half-way. The rows from the first sync must survive.

**E5. Lock down `open-in` (1 h).** Add `security.allowedApps` (default `["code", "cursor"]`) to the config type and defaults. Reject other `app` values with **403**, and return 403 rather than 500 for paths outside the allowlist. *Check:* `app.inject` tests for an allowed app, a disallowed app, and an outside path.

**E6. Fix the auto-start guard (1 h).** Replace the `endsWith('index.js')` checks in `server/src/index.ts` and `mcp/src/index.ts` with an `import.meta.url` comparison. *Check:* after a build, `tracevault sources list` prints JSON and exits, and starts no server. `node packages/server/dist/index.js --no-open` still starts one.

**E7. Cache per call (2 h).** Give `TraceVaultService` a short-lived cache: the project map plus a `sessionId → { adapter, ref }` map, built once per top-level call or with a few seconds' TTL. *Check:* add a counting fake adapter to a test. `searchFallback` over 50 sessions should call `listProjects` a constant number of times, not about 50.

**E8. Write a real Claude Code adapter (half a day).** Override `readSession` in `ClaudeAdapter` to read entries shaped `{ type, timestamp, message: { role, content } }`, where `content` may be a string or an array of `{ type: 'text' | 'thinking' | 'tool_use' | 'tool_result', … }` blocks. Map those blocks to the normalized fields. Treat `~/.claude/projects/<dir>` as the project. *Check:* fixture-based tests built from a short, hand-written, anonymized sample, never from real transcripts.

**E9. Speak real MCP (half a day).** Replace the hand-rolled transports with the official MCP TypeScript SDK. Register each tool with a JSON-schema `inputSchema`, and move all logging to stderr. *Check:* `tools/list` from an MCP inspector shows nine tools with schemas, and a `tools/call` round-trips.

## Roadmap Ideas

From the original plan, with the related known issue noted:

- Full official MCP SDK wiring + richer protocol negotiation (Known issue 9, E9)
- Optional embedding/vector search mode (do the FTS work first, Known issue 5)
- Additional source-specific parsers and metadata enrichers (E8, since no source-specific parser exists yet)
- Prometheus metrics endpoint
- Bundle sharing UI with explicit share-preview diffs (`/share/:bundleId` is a placeholder on both the server and the web app)

## Screenshots

No screenshots are committed. `docs/screenshots/` holds only a `.gitkeep`. Planned file names:

- `docs/screenshots/tui.png`
- `docs/screenshots/web-dashboard.png`
- `docs/screenshots/web-explorer.png`
- `docs/screenshots/swagger.png`
