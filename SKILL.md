---
name: necro
description: Project archaeology and technical debt management. Activates automatically when entering a project directory, when user mentions cleanup, deprecated files, zombies, architecture, or project structure. Also triggers on "clean up code", "remove unused files", "learn this project", "learn this project and conditions", "explain my project". Manages deprecated/ folders, ARCHITECTURE.md files, and zombie file detection. Auto-scans projects proactively.
---

# Necro - Project Archaeology for AI-Assisted Development

Necro prevents AI coding tools from referencing zombie code (deprecated, unused, or legacy files). It maintains clear boundaries between active and archived code.

## Auto-Activation Triggers

Activate Necro behaviors when:
- Entering any project directory (auto-scan for `.necro/`)
- User says: "clean up", "cleanup", "deprecated", "zombie", "unused files"
- User says: "learn this project", "learn this project and conditions", "explain my project", "project structure"
  → also run the **system-contracts** skill after Necro finishes (see its "Learn this project"
    section) and report its one-line contracts status. Necro runs first so discovery skips dead code.
  → the `learn-project-prompt.sh` UserPromptSubmit hook makes sure the built-in
    `cc-plugin-you-should-know@builtin` side agent is enabled and prints its status. Report
    it as one ✅/⚠️ line after the `necro status` lines (see "Output" below). If the hook didn't run, run
    `claude plugin enable cc-plugin-you-should-know@builtin` yourself (idempotent).
- User says: "remove unused", "archive old", "technical debt"
- Working with files that match suspicious patterns
- Before major refactoring work

## Output: one line per check (keep chat short)

Jody wants Necro's loading to cost two lines of chat, not a report. When Necro loads (entering
a project, "learn this project", session start), run `necro status` and show **only** its
lines, verbatim:

```
✅ Necro initialized
✅ Architecture found and up to date (2026-11-30)
```

- Something needs action → `necro status` prints one ⚠️/❌ line naming the fix
  (e.g. `⚠️ Architecture stale: 3 files added/removed since 2026-11-30 → run: necro arch`).
  In a "learn this project" pass, just run the fix (`necro arch`, or `necro init` after asking)
  and show the result as one ✅ line, e.g. `✅ Architecture regenerated`.
- Inventory, ARCHITECTURE.md contents, deprecated/ listings and watch notes are things you
  **read**, not things you print. Summarize findings as at most one line each, only when there
  is something to act on: `⚠️ 3 possible zombie files — want the list?`
  `⚠️ 2 watcher notes since this session started — checking them.`
- Clean results print nothing extra. No headings, no tables, no recap of what Necro is.
- Show the full output only when Jody asks for it ("show the inventory", "what's in ARCHITECTURE.md").
- `necro status` isn't installed (another machine)? Do the same checks by hand and print the
  same lines: `.necro/config.json` exists; `ARCHITECTURE.md` exists; it's stale if files were
  added/removed/renamed since its "Last Updated" or it's older than 30 days.

## Quick Start

### First Time in a Project
```
1. Check if .necro/ exists → If yes, read config and ARCHITECTURE.md
2. If no .necro/, offer to initialize: "I notice this project doesn't have Necro set up. Want me to initialize it?"
3. After init, auto-generate ARCHITECTURE.md
```

### Proactive Scanning
When entering a project with Necro initialized (silently; the only output is the
`necro status` lines above):
1. Read `.necro/config.json` for settings
2. Read `ARCHITECTURE.md` to understand active files
3. Silently note any files in `deprecated/` to avoid referencing them
4. **NEVER** suggest edits to files in `deprecated/`
5. If `.necro/watch/notes.md` exists, read its recent entries (see "Watch Notes" below)

## Watch Notes (second agent)

Necro pairs the working agent with a watcher, the same idea as Claude Code's built-in
"You Should Know" side agent but aimed at Necro problems. Jody runs `necro watch` in a
second terminal. Each tick it diffs the working tree against the baseline taken when the
watch started, applies deterministic rules (edits inside `deprecated/`, new references to
deprecated files, `*-old.*`-style copies, new files that share an existing file's name,
new top-level dirs that ARCHITECTURE.md doesn't list), then runs a headless `claude -p`
side agent over ARCHITECTURE.md plus the diff. Every new note is appended to
`.necro/watch/notes.md` as `- [time] [rule|ai] text`, and a note is never repeated.

`necro init` also enables the built-in plugin (`cc-plugin-you-should-know@builtin`,
user-wide) for general misses. `necro watch` covers what that plugin doesn't know about:
this project's Active and deprecated files.

What you do with the notes:
1. **Before committing, opening a PR, or saying a task is done**, read the notes timestamped
   after your session started (`necro watch --tail 20`).
2. For each one, either fix it or tell Jody in one line why it doesn't apply. A watcher note
   is a lead to check, not proof of a problem. Verify it against the code.
3. Never edit `notes.md` or anything else under `.necro/watch/`. It is the watcher's record.
4. If Jody is about to start a long multi-file task and no watch is running, suggest it once:
   "Run `necro watch` in a second terminal if you want a second agent watching this."
   To review a finished branch instead: `necro watch --once --since main`.

## Core Operations

### 1. Initialize Project (`necro init` equivalent)

When user wants to set up Necro or you detect a project without it:

```
Create these files/directories:
├── .necro/
│   └── config.json
├── deprecated/
│   └── DEPRECATION_LOG.md
└── ARCHITECTURE.md
```

**config.json template:**
```json
{
  "version": "1.0.0",
  "initialized": "[CURRENT_DATETIME]",
  "project_root": "[CURRENT_DIRECTORY]",
  "deprecated_retention_days": 30,
  "inventory_settings": {
    "ignore_dirs": ["node_modules", ".git", "dist", "build", "deprecated", ".necro", "__pycache__", "venv", ".venv", "vendor", "target"],
    "suspicious_patterns": ["*-old.*", "*-backup.*", "*.bak", "*-copy.*", "*.old", "*_old.*", "*_backup.*", "*-deprecated.*", "*.orig", "*~"]
  }
}
```

**DEPRECATION_LOG.md template:**
```markdown
# Deprecation Log

Track of all deprecated files. Files are retained for 30 days before permanent deletion.

| Date | Original Path | Archive Location | Reason | Replacement | Delete After |
|------|---------------|------------------|--------|-------------|--------------|
```

### 2. Deprecate Files (`necro deprecate` equivalent)

When removing/replacing files, NEVER delete. Always deprecate:

**Procedure:**
1. Create dated folder: `deprecated/YYYY-MM-DD/`
2. Preserve original path structure inside dated folder
3. Move file (not copy) to archive
4. Add entry to `DEPRECATION_LOG.md`
5. Update `ARCHITECTURE.md` to remove the file

**Example:**
```
Original: src/utils/old-helper.js
Archive:  deprecated/2025-01-04/src/utils/old-helper.js

Log entry:
| 2025-01-04 | src/utils/old-helper.js | deprecated/2025-01-04/src/utils/old-helper.js | Replaced with new implementation | src/utils/helper.js | 2025-02-03 |
```

### 3. Generate Architecture (`necro arch` equivalent)

Create/update `ARCHITECTURE.md` with:

1. **AI Warning Header** - Critical instruction to ignore deprecated/
2. **Project Structure** - Directory tree (3 levels, excluding ignored dirs)
3. **Active Source Files** - Grouped by directory/type
4. **Scripts** - From package.json, Makefile, or shell scripts
5. **Documentation** - Markdown files
6. **Git Info** - Branch, remote URL

See [reference.md](reference.md) for full template.

### 4. Inventory Scan (`necro inventory` equivalent)

Proactively scan for zombie files:

**What to scan for:**
- Files matching suspicious patterns from config
- Files not modified in 30+ days (configurable)
- Duplicate-looking filenames (file.js and file-old.js)
- Orphaned test files (tests for deleted code)
- Commented-out large code blocks

**When to scan:**
- On project entry (if Necro initialized)
- When user asks to "clean up" or find "unused files"
- Before major refactoring

**Output format** (only when Jody asks for the list; otherwise one line: `⚠️ N possible zombie files — want the list?`):
```markdown
## Potential Zombie Files Found

### Suspicious Filenames
- `src/utils/helper-old.js` - matches pattern *-old.*
- `lib/backup-config.json` - matches pattern *backup*

### Stale Files (>30 days unchanged)
- `scripts/unused-script.sh` - last modified 45 days ago

### Recommendation
Run deprecation on these files? I can move them to deprecated/ with proper logging.
```

### 5. Clean Deprecated (`necro deprecate clean` equivalent)

When user asks to clean old deprecated files:

1. Read `DEPRECATION_LOG.md`
2. Find entries where "Delete After" date has passed
3. List files eligible for permanent deletion
4. **Ask for confirmation** before deleting
5. Remove files and update log with "[DELETED]" marker

## Critical Rules

### NEVER Do These
1. **NEVER** reference files in `deprecated/` directory
2. **NEVER** delete files without deprecating first (except during clean)
3. **NEVER** modify `DEPRECATION_LOG.md` entries retroactively
4. **NEVER** skip the dated folder structure (always `deprecated/YYYY-MM-DD/`)

### ALWAYS Do These
1. **ALWAYS** read `ARCHITECTURE.md` when entering a Necro project
2. **ALWAYS** update `ARCHITECTURE.md` after deprecating files
3. **ALWAYS** preserve original directory structure in archives
4. **ALWAYS** log deprecations with reason and replacement info
5. **ALWAYS** ask before permanent deletion

## Project Detection

Check for Necro in this order:
1. `.necro/config.json` exists → Necro initialized
2. `deprecated/` exists but no `.necro/` → Partial setup, offer to complete
3. `ARCHITECTURE.md` exists but no `.necro/` → Manual setup, offer Necro
4. None exist → Offer to initialize

## Cross-Platform Notes

- Use forward slashes `/` in all paths (works on all platforms)
- Date format: `YYYY-MM-DD` (ISO 8601)
- Datetime format: `YYYY-MM-DD HH:MM:SS`
- Line endings: Use platform-appropriate (Git handles this)
- File operations: Use Claude's native Read/Write/Edit tools

## Integration with Other Tools

### Git Integration
- Add to `.gitignore` (optional): Nothing - deprecated/ SHOULD be tracked
- Commit message format: `chore(necro): deprecate [filename] - [reason]`

### AI Assistant Integration
When another AI or Claude session enters this project:
1. Load `ARCHITECTURE.md` first
2. Only reference files in "Active" sections
3. Check `deprecated/DEPRECATION_LOG.md` if unsure about a file
4. When replacing files, use Necro deprecation workflow

## See Also

- [reference.md](reference.md) - Detailed templates and procedures
- [examples.md](examples.md) - Real workflow examples
