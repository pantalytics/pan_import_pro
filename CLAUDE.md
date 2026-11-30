# Import Pro

AI-powered data migration into Odoo. Two components:

1. **Claude Skill** (`.claude/skills/import-pro/`) — The migration expertise. Tells Claude how to analyze files, map data, and import into Odoo.
2. **Odoo Module** (`pan_import_pro/`) — Companion app in Odoo. Tracks projects, links to Documents and Surveys, manages import plans and logs.

## How It Works

Claude does the work (via Claude Code, Co-work, or claude.ai). The Odoo module is where the client reviews and approves.

```
Claude + Skill          Odoo MCP           Odoo
──────────────          ────────           ────
Reads files        →    Writes via MCP →   Documents (folder)
Creates survey                             Survey (questionnaire)
Proposes plan                              pan.import.plan
Imports records                            pan.import.log
```

## Odoo Module: pan_import_pro

Dependencies: `contacts`, `documents`, `mail`, `survey`

### Models

| Model | Purpose |
|-------|---------|
| `pan.import.project` | Migration project (state, folder, survey, approval) |
| `pan.import.plan` | Import plan per model (what, how many, action) |
| `pan.import.log` | Import results (created, updated, failed) |

Uses standard Odoo models for client interaction:
- `survey.survey` for questionnaires
- `documents.document` for file management

### States

Draft → In Progress → Review → Approved → Done

## Development

Local Odoo runs on `localhost:8069` via Docker.
Module is mounted from this repo into the container.
Customer-specific migration data lives in separate repos (e.g. `odoo-customer-emovr`).

## Upgrades run next to live crons

CloudPepper runs `-u` while the old service and its crons keep running, and
crons cannot be paused (confirmed by CloudPepper, 30-11-2026). Odoo upgrades in
repeatable read, so a cron writing the same rows makes PostgreSQL abort the
upgrade. The host restarts on the new code anyway, over the old schema:
`column ... does not exist` on every request (Juffermans prod, 26-11-2026).

- Bump `version` in `__manifest__.py` on every change to a module. Without a
  higher version no host runs `-u`.
- New stored field with a default on a table a cron writes: create the column
  in a pre-migrate, `ALTER TABLE t ADD COLUMN IF NOT EXISTS c <type> DEFAULT <value>`.
  PostgreSQL does that without touching rows, and Odoo then skips its own fill.
- Rewriting rows of such a table (data migration, rename, new stored compute):
  deactivate the cron first, release, check the installed version, reactivate.
- Keep per-run cron state (last run, cursors) in its own table, not on the
  business table. Make crons idempotent: jobs that came due during the restart
  run once afterwards.
- After a release with a schema change, compare `latest_version` per instance
  with the manifest. A failed upgrade also shows in CloudPepper's notification
  center.

Full rule: vault `💻 Product/Odoo/Technical/Custom module conventies.md`.
