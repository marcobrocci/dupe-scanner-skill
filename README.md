# dupe-scanner — Claude Code Plugin

A Claude Code slash command that audits Minecraft Paper/Folia plugin source code for item dupe exploits, economy race conditions, GUI bypasses, and destructive vulnerabilities.

## Install

```bash
/plugin add marketplace https://github.com/marcobrocci/dupe-scanner-skill
```

## Usage

Open a terminal in your plugin project (the one that has `src/main/java/`) and run:

```
/dupe-audit
```

Claude will glob every `.java` file, read them all, and produce a structured security report grouped by severity — without touching a single line of code.

## What it finds

| Category | Examples |
|---|---|
| **Item Dupe** | `ItemStack` passed by reference without `.clone()`, real item placed in GUI display slot, async event window before cancel |
| **Economy Dupe** | TOCTOU `economy.has()` → `withdrawPlayer()`, no DB transaction wrapping debit/credit, seller paid directly instead of via collect queue |
| **Race Conditions** | Forbidden `Bukkit.getScheduler()` in Folia, cache reads outside `synchronized`, missing `volatile` on shared fields |
| **GUI Exploits** | `INVENTORY_DRAG` not cancelled, hotbar-swap key not blocked, `COLLECT_TO_CURSOR` not blocked, shift-click bleed-through |
| **Destructive** | SQL injection via player input, DELETE without WHERE guard, no confirmation on irreversible admin commands, integer overflow on price × qty |
| **Collect/Inbox** | Double-collect with no per-player lock, item given before collect row deleted, money deposited before row deleted |

## Report format

```
## Security Audit — YourPlugin

### CRITICAL
- [AuctionHouseGUI.java:142] Item Dupe — real ItemStack placed in display slot, shift-click extracts it — place clone instead

### HIGH
- ...

### MEDIUM
- ...

### LOW / INFO
- ...

### Clean files
- EconomyManager.java — no issues found
```

## Rules

- **Read-only** — the auditor never edits your source files.
- **Evidence-only** — every finding is backed by an actual line of code, no hypotheticals.
- **Stops and waits** — after the report, Claude asks which issues you want fixed before doing anything.

## Requirements

- Claude Code CLI
- A Paper or Folia plugin project with Java source under `src/main/java/`

## Author

Marco Brocci — marco@marcobrocci.it

## License

MIT
