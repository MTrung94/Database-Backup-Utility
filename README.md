# Database Backup Utility

https://roadmap.sh/projects/database-backup-utility

A command-line interface (CLI) utility built with Node.js to backup and restore multiple databases (**MySQL**, **PostgreSQL**, **MongoDB**, **SQLite**), featuring `.tar.gz` compression, local/cloud storage support, cron scheduling, and activity logging.

## Project Structure

- `bin/db-backup.js` — CLI entry point and command definitions (`backup`, `restore`).
- `src/adapters/` — Database-specific backup and restore adapters (`mysql.js`, `postgres.js`, `mongodb.js`, `sqlite.js`).
- `src/compressor.js` — Archive compression (`.tar.gz`) and extraction utilities.
- `src/storage.js` — Local backup storage and cloud upload hook.
- `src/scheduler.js` — Cron-based automated backup scheduler.
- `src/logger.js` — Activity and error logger (`logs/backup.log`).

## Installation

```bash
npm install
