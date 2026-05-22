# Dodo -- Specification

> **Status**: canonical
> **Version**: 0.1
> **Last updated**: 2026-05-22

> **Purpose**: This document is the governing contract for the project. It describes the current system state and planned changes in enough detail that an AI agent or new contributor can understand, extend, or rebuild the system without exploring the codebase first.
>
> **Methodology**: Spec-anchored development. The spec is maintained alongside the code and updated as implementation proceeds. Code must conform to what the spec describes.

---

## 1. Overview

**One-line description**: Keyboard-first todo + time tracker CLI with a built-in four-view TUI, inline notation, cloud sync, and S3 backup.

**Repository**: `~/github/oksure/dodo` (github.com/oksure/dodo)
**Deploy target**: GitHub Releases (cross-platform binaries via CI), GitHub Pages (web viewer)
**License**: MIT

### 1.1 Key Numbers

| Metric | Value |
|--------|-------|
| Source files | 23 Rust (.rs) |
| Lines of Rust | ~17,700 |
| Test count | 223 |
| Dependencies | 20 direct crates |
| Binary size | single static binary |
| Database | SQLite (libsql) at `~/.local/share/dodo/dodo.db` |
| Config | TOML at `~/.config/dodo/config.toml` |
| Supported platforms | Linux x86_64, Linux aarch64, macOS universal, Windows x86_64 |

---

## 2. Architecture

Dodo is a single-binary Rust CLI that operates in two modes: direct CLI subcommands and a built-in ratatui TUI. All data lives in a local SQLite database (via libsql). Optional cloud sync uses a Turso embedded replica for bidirectional merge. Optional S3-compatible backup provides compressed database snapshots.

### 2.1 System Diagram

```
User Input
    │
    ├── CLI commands ─────────> main.rs cmd_*() handlers
    │                                │
    └── No subcommand ────────> TUI (ratatui)
                                     │
                    ┌────────────────┼────────────────┐
                    │                │                │
              Tasks Tab         Report Tab       Settings Tab
           (4 views:            (stats,          (backup list,
            Panes/Daily/        charts)           config editor,
            Weekly/Calendar)                      sync status)
                    │
                    └── Recurring Tab (templates)
                                     │
                    All paths use ───┘
                         │
                    Database (db.rs)
                    ┌────┴────┐
                    │         │
              Local DB    Sync Replica
           (dodo.db)    (dodo-sync.db)
              always       on-demand
              local        background
                    │         │
                    └────┬────┘
                         │
                   Turso Cloud (optional)
                         │
                   S3 Backup (optional)
```

### 2.2 Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| libsql (SQLite fork) for storage | SQLite-compatible with Turso embedded replica support for cloud sync | rusqlite (no sync), sled (no SQL), plain files |
| Lib/bin split (`lib.rs` + `main.rs`) | Library crate exposes modules for integration tests; binary owns TUI (ratatui/crossterm are binary-only deps) | Single binary crate |
| Inline notation (`+proj @ctx ~2h ^fri`) | Quote-free input, muscle-memory friendly, no flags needed for common metadata | Separate flags only, interactive prompts |
| Date-based area grouping | Scheduled date drives TODAY/THIS WEEK/LONG TERM automatically -- no manual categorization | Manual area assignment only |
| Two-DB sync architecture | Main DB always local (zero latency); sync replica opened on-demand in background thread | Single DB with sync (blocks on network), file-based sync |
| ULID task IDs + numeric `num_id` | ULIDs for globally unique sync; numeric IDs for fast CLI selection (`dodo s 3`) | UUID (longer), auto-increment only (collision on sync) |
| ratatui for TUI | Mature, well-documented, testable with `TestBackend` | tui-rs (deprecated), cursive, custom |
| `anyhow` for error handling | Ergonomic `?` chains with `.context()`; no `unwrap()` in production paths | thiserror (more boilerplate), plain `Result<T, Box<dyn Error>>` |

---

## 3. Directory Structure

```
/
├── src/
│   ├── lib.rs              # Library root, re-exports 9 public modules
│   ├── main.rs             # Binary entry, cmd_* dispatch, output formatting (1070 lines)
│   ├── cli.rs              # Clap definitions, Commands enum, all arg structs (438 lines)
│   ├── db.rs               # SQLite via libsql, migrations, all queries, sync (2751 lines)
│   ├── task.rs             # Task struct, Area enum, TaskStatus enum, Display impl (294 lines)
│   ├── session.rs          # Session struct with elapsed/stop/is_running (41 lines)
│   ├── notation.rs         # Inline notation parser, date/duration/recurrence parsing (489 lines)
│   ├── fuzzy.rs            # Fuzzy matching: score(), find_best_match(), rank_matches() (52 lines)
│   ├── config.rs           # Config file parsing, 4 sections, env var fallbacks (248 lines)
│   ├── backup.rs           # S3 backup: create, list, restore, delete, prune, age check (477 lines)
│   ├── email.rs            # Resend API email digest: send_digest, send_test, cron (209 lines)
│   ├── update.rs           # Self-update: fetch GitHub release, download+replace binary (167 lines)
│   └── tui/                # Terminal UI (binary-only, pub(super) visibility)
│       ├── mod.rs          # run_tui() entry, terminal setup/teardown (62 lines)
│       ├── constants.rs    # Color palette (Catppuccin), sort modes, field labels (128 lines)
│       ├── format.rs       # format_dur, format_est, sort_tasks, parse_filter_days (130 lines)
│       ├── state.rs        # App struct, AppMode enum, TuiTab, TasksView, all state (1729 lines)
│       ├── event.rs        # run_app() event loop, all key handlers, periodic sync (1403 lines)
│       ├── draw.rs         # All draw_* rendering functions, styling, animation (3755 lines)
│       └── tests.rs        # 14 TUI tests using ratatui TestBackend (584 lines)
├── tests/
│   ├── fuzzy_test.rs       # 8 fuzzy scoring tests
│   ├── notation_test.rs    # 61 notation/duration/date parsing tests
│   ├── config_test.rs      # 47 config parsing tests
│   └── workflow_test.rs    # 58 integration tests (real-world workflows)
├── web/                    # Read-only web viewer (React/Vite/shadcn, connects to Turso)
│   └── src/                # App.tsx, TaskTable, ConnectionForm, Turso client
├── memory/
│   ├── MEMORY.md           # Project memory (bugs, architecture notes)
│   ├── ROADMAP.md          # Feature roadmap with priority ordering
│   └── UI_UX_PLAN.md       # UI/UX design plan
├── Cargo.toml              # Package config, 20 dependencies
├── Cargo.lock
├── CLAUDE.md               # AI agent instructions (detailed codebase guide)
├── AGENTS.md               # Multi-engine agent guidelines
├── README.md               # User-facing docs, feature list, keybindings
├── USAGE.md                # Real-world workflow examples (GTD, Pomodoro, Eisenhower)
├── install.sh              # curl-pipe installer for GitHub Releases
└── test_ux.sh              # Manual TUI UX testing via tmux
```

---

## 4. Tech Stack

### 4.1 Dependencies

| Crate | Version | Purpose |
|-------|---------|---------|
| `clap` | 4.5 (derive) | CLI argument parsing with subcommands and aliases |
| `libsql` | 0.9 | SQLite-compatible database with Turso sync support |
| `tokio` | 1.40 (rt, macros) | Async runtime required by libsql |
| `ratatui` | 0.30 | Terminal UI framework |
| `crossterm` | 0.29 | Terminal input/output backend for ratatui |
| `anyhow` | 1.0 | Ergonomic error handling |
| `chrono` | 0.4 (serde) | Date/time types and arithmetic |
| `chrono-tz` | 0.10 | IANA timezone support |
| `serde` | 1.0 (derive) | Serialization framework |
| `serde_json` | 1.0 | JSON serialization for API calls and `--json` output |
| `toml` | 1.0 | Config file parsing/writing |
| `dirs` | 6.0 | Platform-specific directory paths |
| `colored` | 3 | CLI colored output |
| `nucleo-matcher` | 0.3 | Fuzzy matching engine (scoring) |
| `ulid` | 1.1 (uuid) | Globally unique task IDs |
| `aws-config` | 1.5 | AWS SDK configuration |
| `aws-sdk-s3` | 1.47 | S3 API client for backups |
| `flate2` | 1.0 | Gzip compression for backups |
| `tar` | 0.4 | Archive extraction for self-update |
| `ureq` | 3 | HTTP client for Resend API and GitHub API |

Dev dependency: `tempfile` 3.12 (test-only).

### 4.2 External Services

| Service | Purpose | Credentials |
|---------|---------|-------------|
| Turso | Cloud sync via embedded replica | `turso_url` + `turso_token` in config.toml or `DODO_TURSO_TOKEN` env var |
| S3-compatible storage | Compressed database backups | `endpoint`, `access_key`, `secret_key` in config.toml or `DODO_S3_ACCESS_KEY`/`DODO_S3_SECRET_KEY` env vars |
| Resend | Daily email digest | `api_key` in config.toml or `DODO_RESEND_API_KEY` env var |
| GitHub Releases | Self-update binary download | None (public API) |

---

## 5. Data Model

### 5.1 Database Tables

SQLite database at `~/.local/share/dodo/dodo.db`. Schema managed by `db.rs::migrate()` using check-then-alter pattern.

**tasks**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | TEXT PRIMARY KEY | yes | ULID string |
| `num_id` | INTEGER UNIQUE | yes | Auto-incrementing numeric ID for CLI use |
| `title` | TEXT | yes | Task title (notation tokens stripped) |
| `area` | TEXT | yes | "Today", "ThisWeek", "LongTerm", "Completed" |
| `project` | TEXT | no | Single project tag (last-wins from `+proj`) |
| `context` | TEXT | no | Comma-separated contexts (from `@ctx`) |
| `status` | TEXT | yes | "Pending", "Running", "Paused", "Done" |
| `created` | TEXT | yes | ISO 8601 timestamp |
| `completed` | TEXT | no | ISO 8601 timestamp when marked done |
| `modified_at` | TEXT | no | Updated on every mutation |
| `estimate_minutes` | INTEGER | no | Default 60 (1 hour) |
| `deadline` | TEXT | no | NaiveDate as YYYY-MM-DD |
| `scheduled` | TEXT | no | NaiveDate as YYYY-MM-DD; drives area grouping |
| `priority` | INTEGER | no | 1-4 (number of `!` marks) |
| `tags` | TEXT | no | Comma-separated tags (from `#tag`) |
| `task_notes` | TEXT | no | Timestamped notes, newline-separated |
| `recurrence` | TEXT | no | Pattern string (e.g., "daily", "3d", "mon,wed,fri") |
| `is_template` | BOOLEAN | no | True for recurring templates |
| `template_id` | TEXT | no | Links instance to its template |
| `elapsed_snapshot` | INTEGER | no | Frozen elapsed seconds at completion (stable history) |

**sessions**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | TEXT PRIMARY KEY | yes | ULID string |
| `task_id` | TEXT | yes | FK to tasks.id |
| `started` | TEXT | yes | ISO 8601 timestamp |
| `ended` | TEXT | no | NULL while running |
| `duration` | INTEGER | yes | Computed on stop |
| `manual_edit` | BOOLEAN | no | True if elapsed was manually adjusted |
| `notes` | TEXT | no | Session-level notes |

**deleted_tasks** (tombstone table)

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | TEXT PRIMARY KEY | yes | Deleted task's ULID |
| `deleted_at` | TEXT | yes | ISO 8601 timestamp |

### 5.2 Key Data Flows

- **Elapsed time**: Live query uses `LEFT JOIN sessions` with `julianday('now')` for running tasks. Done tasks use `elapsed_snapshot` (frozen at completion) so history is stable.
- **Area computation**: `Task::effective_area()` derives area from `scheduled` date only: <=today=Today, <=7days=ThisWeek, >7days=LongTerm. No scheduled date defaults to Today. Done tasks always map to Completed.
- **Recurring lifecycle**: Template (`is_template=1`) generates instances (`template_id` set). Completing an instance auto-generates the next via `next_occurrence()`. Deleting an instance = skip (next generated). Paused templates stop generating.
- **Sync merge**: `modified_at` timestamp wins (newer overwrites). `num_id` conflicts resolved by `created` timestamp (earlier keeps ID, later gets MAX+1). Sessions use `INSERT OR IGNORE` (first-write-wins). Tombstones prevent resurrection.

---

## 6. CLI Interface

Default command (no subcommand) launches the TUI. All commands support quote-free input via `trailing_var_arg`.

### 6.1 Subcommands

| Command | Alias | Description | Key flags |
|---------|-------|-------------|-----------|
| `add` | `a` | Add new task with inline notation | `--area`, `--project`, `--context`, `--estimate`, `--deadline`, `--scheduled`, `--tags`, `--json` |
| `list` | `ls` | List tasks by area with filters | `--sort {created,modified,area,title}`, `--desc`, `--project`, `--json`; positional: area name, `+proj`, `@ctx`, `#tag`, `!!` (priority), `^<3d`, `=<1w` |
| `start` | `s` | Start timer (by ID/fuzzy); no args = pause running | |
| `done` | `d` | Complete task; no args = running task | `--undo` (reopen completed task) |
| `status` | `st` | Show running task + elapsed time | |
| `edit` | `e` | Edit task metadata via notation tokens | `--area` |
| `note` | `n` | Add/view/edit notes on a task | `--show`, `--clear`, `--delete-line N`, `--edit-line N`, `--text "..."` |
| `remove` | `rm` | Delete task by ID or fuzzy match | `--series` (for recurring: truncate instead of skip) |
| `move` | `mv` | Move task between areas | `--to {today,week,long}` (required) |
| `recurring` | `rec` | Manage recurring templates | Subcommands: `add`, `edit`, `delete`, `pause`, `resume`, `generate`, `history` |
| `config` | `cfg` | Show/edit configuration | Subcommands: `show`, `path` |
| `report` | `rp` | Productivity reports | Positional: `{day,week,month,year,all}` (default: month) |
| `sync` | -- | Manage Turso sync | Subcommands: `status`, `enable`, `disable`, `now` |
| `backup` | -- | Manage S3 backups | Subcommands: (none)=create, `list`, `restore [target]`, `delete <name>` |
| `email` | -- | Email digest | Subcommands: `digest`, `test`, `cron` |
| `update` | `up` | Self-update to latest GitHub release | |
| `help` | `h` | Show help | |
| `tui` | `t` | Open TUI explicitly | |

### 6.2 Inline Notation

Parsed by `notation.rs::parse_notation()`. Tokens extracted from anywhere in input; remaining text becomes the title.

| Symbol | Meaning | Example | Cardinality |
|--------|---------|---------|-------------|
| `+word` | Project | `+backend` | Single (last wins) |
| `@word` | Context | `@john @laptop` | Multiple (collected) |
| `#word` | Tag | `#urgent #bug` | Multiple (collected) |
| `~dur` | Estimate | `~2h30m`, `~1d` (8h), `~1w` (40h) | Single (last wins) |
| `^date` | Deadline | `^fri`, `^tmr`, `^3d`, `^0215`, `^2025-06-01` | Single (last wins) |
| `=date` | Scheduled | `=wed`, `=2w` | Single (last wins) |
| `!`--`!!!!` | Priority | `!!!` (level 3) | Single (last wins) |
| `*pattern` | Recurrence | `*daily`, `*2w`, `*mon,wed,fri`, `*day15` | Single (recurring templates only) |

**Date formats**: `today`/`tdy`, `tomorrow`/`tmr`, `yesterday`/`ytd`, day names (`mon`-`sun` = next occurrence), relative (`3d`, `2w`, `1m`, `-3d`), MMDD (`0115`), YYYYMMDD (`20250502`), ISO (`2025-05-02`).

**Duration units**: `m` (minutes), `h` (hours), `d` (8h workday), `w` (40h work week). Composable: `~2d4h`.

### 6.3 Task Resolution

Commands that target a task (`start`, `done`, `edit`, `note`, `remove`, `move`) accept either:
1. **Numeric ID** -- parsed as `i64`, direct lookup by `num_id`
2. **Fuzzy text** -- ranked search: exact (100) > prefix (75) > word-start (60) > substring (50) > word-contains (40)

Handled by `db.rs::resolve_task()`.

---

## 7. Build & Deploy

### 7.1 Commands

| Command | Purpose |
|---------|---------|
| `cargo build` | Debug build |
| `cargo build --release` | Release build |
| `cargo test` | Run all 215 tests |
| `cargo test --test workflow_test` | Run integration tests only |
| `cargo test -- --nocapture` | Tests with stdout visible |
| `cargo install --path .` | Install locally |
| `cargo fmt` | Format code |
| `bash test_ux.sh` | Manual TUI testing via tmux |
| `curl -fsSL https://raw.githubusercontent.com/oksure/dodo/main/install.sh \| sh` | Install from GitHub Releases |

### 7.2 Environment Variables

| Variable | Source | Purpose |
|----------|--------|---------|
| `DODO_TURSO_TOKEN` | User env | Turso auth token fallback (when config field is None) |
| `DODO_S3_ACCESS_KEY` | User env | S3 access key fallback |
| `DODO_S3_SECRET_KEY` | User env | S3 secret key fallback |
| `DODO_RESEND_API_KEY` | User env | Resend email API key fallback |
| `DODO_INSTALL_DIR` | User env | Custom install directory for install.sh (default: `~/.local/bin`) |

---

## 8. Configuration

Config file: `~/.config/dodo/config.toml`. Parsed by `config.rs` with serde. All sections and fields are optional with sensible defaults.

```toml
[sync]
enabled = false                    # Enable Turso cloud sync
turso_url = "libsql://mydb.turso.io"
turso_token = "your-token"
sync_interval = 10                 # Minutes between auto-syncs in TUI (default: 10)

[backup]
enabled = false                    # Enable S3 backup
endpoint = "https://s3.example.com"
bucket = "my-bucket"
prefix = "dodo/"                   # S3 key prefix (default: "dodo/")
access_key = "your-key"
secret_key = "your-secret"
region = "us-east-1"               # Optional (default: "us-east-1")
schedule_days = 7                  # Auto-backup interval (default: 7)
max_backups = 10                   # Prune limit (default: 10)

[preferences]
week_start = "sunday"              # "sunday" or "monday" (default: "sunday")
sound_enabled = true               # Terminal BEL on events (default: true)
timer_sound_interval = 10          # BEL interval in minutes while running (default: 10)
default_view = "panes"             # Initial TUI view: panes/daily/weekly/calendar
last_view = "panes"                # Persisted last-opened view (auto-updated)
default_estimate = 60              # Default estimate in minutes for new tasks (default: 60)
timezone = "Asia/Seoul"            # IANA timezone; falls back to system local if unset

[email]
enabled = false                    # Enable email digest
api_key = "re_xxxxx"               # Resend API key
from = "dodo@example.com"          # Sender address
to = "user@example.com"            # Recipient address
digest_time = "07:00"              # Digest delivery time for cron (default: "07:00")
```

Each section has an `is_ready()` method that checks all required fields are present and `enabled` is true.

---

## 9. Testing

| Test suite | File | Count | Coverage |
|------------|------|-------|----------|
| Notation parsing | `tests/notation_test.rs` | 65 | Duration, dates, token extraction, priority, recurrence, edge cases, unicode safety |
| Workflow integration | `tests/workflow_test.rs` | 64 | GTD, Pomodoro, Eisenhower, multi-project, recurring CRUD, sync merge, tombstones, export/import |
| Config parsing | `tests/config_test.rs` | 47 | TOML deserialization, defaults, is_ready checks, roundtrip, all config sections |
| Backup formatting | `src/backup.rs` (inline) | 25 | format_size, format_age, parse_backup_timestamp |
| TUI rendering | `src/tui/tests.rs` | 16 | Scroll, navigation, rendering across all views, pane nav, view cycling, tombstone, done stats |
| Fuzzy scoring | `tests/fuzzy_test.rs` | 8 | Exact, prefix, substring, word-level, ranking |
| UX (manual) | `test_ux.sh` | -- | Marquee, recurring marks, DONE stats, timer, header, view persistence, view selector |
| **Total** | | **223** | |

All integration tests use `Database::in_memory()` for isolation. TUI tests use ratatui `TestBackend` for buffer assertions.

---

## 10. Non-Goals

- **Multi-user / collaboration**: Dodo is a single-user tool. Turso sync is for the same user across devices, not team sharing.
- **GUI application**: The TUI is the graphical interface. No plans for a native desktop GUI or Electron app.
- **Plugin system**: Extensibility is via config and the planned JSON API (`dodo serve`), not runtime plugins.
- **Kanban / Sprint management**: Dodo manages personal tasks, not team project boards.
- **Calendar integration**: No sync with Google Calendar, iCal, or other calendar systems. The calendar view is task-only.
- **Mobile app**: No iOS/Android client. The web viewer (GitHub Pages) provides read-only mobile access.
- **Natural language task parsing**: Notation is symbolic (`+proj ~2h ^fri`), not NL ("add a 2-hour task for the backend project due Friday").

---

## 11. Implementation Plan

**Phase 1: Core complete** -- DONE
- CLI with all 17 subcommands
- TUI with 4 tabs (Tasks, Recurring, Report, Settings)
- 4 task views (Panes, Daily, Weekly, Calendar)
- Inline notation parser with 8 token types
- Turso cloud sync with bidirectional merge
- S3 backup with auto-prune
- Self-update from GitHub Releases
- Email digest via Resend API
- 225 tests passing

**Phase 2: Near-term polish** -- DONE
- ~~N1~~: Render `#tag` tokens in task rows -- DONE
- ~~N2~~: Toast notification system for task operations -- DONE
- ~~N3~~: Daily view cursor skips date headers -- DONE
- ~~N4~~: Note count badge replacing `*` asterisk -- DONE
- ~~N5~~: Inactive pane cursor dimming -- DONE

**Phase 3: Medium-term features** -- PLANNED
- M1: Calendar view polish (count badges in tiny cells, side panel, focus key fix)
- M2: Recurring tab improvements (~~human-readable patterns~~ DONE, active instance status)
- M3: Report tab scrollable done list
- M4: Footer width adaptability
- M5: Note timestamp visual hierarchy
- M6: Config modal scrollbar

**Phase 4: Feature-level** -- BACKLOG
- L1: Export/import (`dodo export --json/--csv`, `dodo import <file>`)
- L2: Natural language date improvements (`^next fri`, `^3bd` business days)
- L3: Keyboard shortcut customization via `[keybindings]` config section
- L4: `dodo serve` -- lightweight HTTP/JSON API for integrations
- L5: Smart scheduling suggestions based on historical productivity data
- L6: Context/project summary view (aggregated stats with drill-down)

---

## 12. Appendices

### Appendix A: TUI Keyboard Reference

**Global**: `t` Tasks, `c` Recurring, `r` Report, `,` Settings, `Tab` cycle tabs, `y` sync, `?` help, `q` quit.

**Tasks (all views)**: `a` add, `s` start/pause, `d` done/undone, `n` notes, `Enter` edit, `Backspace` delete, `+`/`-` shift date, `v`/`V` cycle view, `/` search.

**Panes view**: `h`/`l` pane nav, `j`/`k` task nav, `G`/`gg` jump, `o` sort, `<`/`>` quick-move, `m` move.

**Daily view**: `j`/`k` nav (skips headers), `t` jump to today, `o` sort.

**Weekly view**: `h`/`l` day tiles, `j`/`k` tasks, `[`/`]` prev/next week, `t` today.

**Calendar view**: `h`/`j`/`k`/`l` nav, `[`/`]` prev/next month, `t` today, `Enter` task list, `Esc` back.

**Recurring tab**: `j`/`k` nav, `a` add, `e`/`Enter` edit, `d` delete, `p` pause/resume, `g` generate, `G`/`gg` jump.

**Report tab**: `h`/`l` change range (Day/Week/Month/Year/All).

**Settings tab**: `j`/`k` nav, `u` upload, `r` restore, `d` delete, `s` sync, `e` config.

### Appendix B: Sync Architecture Detail

Two-DB architecture prevents sync from blocking the UI:

1. **Main DB** (`dodo.db`): Always opened via `Builder::new_local()`. Zero network latency. Used by all CLI commands and TUI rendering.
2. **Sync replica** (`dodo-sync.db`): Opened on-demand via `Builder::new_remote_replica()` with `read_your_writes(false)`. Only exists during background sync operations.
3. **Merge flow** (`do_remote_sync`): Opens both DBs, pulls from Turso, runs `merge_remote_data()` (modified_at wins), pushes back. Spawned in `std::thread` from TUI; `mpsc::Receiver` polled via `try_recv()` (non-blocking).
4. **Tombstone propagation**: `deleted_tasks` table tracks locally deleted task IDs. `merge_remote_data()` skips tombstoned IDs. `propagate_tombstones()` deletes them from sync DB so deletes reach remote.
5. **Conflict resolution**: `num_id` -- earlier `created` timestamp keeps the number, other gets `MAX+1`. Sessions -- `INSERT OR IGNORE` (first-write-wins).

### Appendix C: Agent-Planner Integration

Dodo integrates with the agent-planner pipeline: dodo tasks (via Todoist) flow through Gemini judgment to produce taskq jobs. The `/agent-planner` skill triggers this manually. Dodo's `--json` flag on `add` and `list` commands enables machine-readable I/O for pipeline consumption.

### Appendix D: Technical Debt

| Item | File | Note |
|------|------|------|
| `build_compact_meta` + `build_task_list_item` duplication | `draw.rs` | Should share a helper |
| Neon animation heap pressure | `draw.rs::apply_neon` | Pre-compute color LUT (~6k allocs/s at 60fps) |
| Meta row indent hardcoded 7-space prefix | `draw.rs` | Should compute from `prefix_width` |
| ~~Config section index ranges hardcoded in draw~~ | ~~`draw.rs`~~ | ~~Extract to `constants.rs`~~ DONE |
| ~~`< >` keys missing from footer~~ | ~~`draw.rs`~~ | ~~Quick-move listed in help but not footer~~ DONE |
| Report loading blocks render | `state.rs` | Move to background thread with spinner |
