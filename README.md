# PostgreSQL Daily Backup via GitHub Actions

Automated daily PostgreSQL database backup using GitHub Actions — stores compressed `.sql.gz` dumps directly in this repository.

Use this as a template for your own PostgreSQL backup automation. No external storage (S3, GCS, etc.) required (ideal for small projects or early-stage apps).

---

## Features

* Scheduled daily — runs automatically every night via cron
* Docker-based `pg_dump` — no need to install PostgreSQL client on the runner
* Gzip compressed — keeps backup files small (`.sql.gz`)
* Auto-cleanup — retains only the last 7 backups to prevent repo bloat
* Credential-safe — database URL stored as a GitHub Secret, never hardcoded
* Manual trigger — can be run on-demand via `workflow_dispatch`

---

## Setup

### 1. Fork or use this template

Click "Use this template" or fork this repository to your GitHub account.

### 2. Add your database URL as a GitHub Secret

Navigate to your repo → Settings → Secrets and variables → Actions → New repository secret:

| Secret Name  | Value                                       |
| ------------ | ------------------------------------------- |
| DATABASE_URL | postgresql://user:password@host:port/dbname |

Example:

```
postgresql://postgres:yourpassword@aws-1-ap-south-1.pooler.supabase.com:6543/postgres
```

### 3. Enable workflow write permissions

Go to Settings → Actions → General → Workflow permissions → select Read and write permissions.

### 4. Done

The workflow will run automatically at 02:00 UTC every day, or you can trigger it manually from the Actions tab.

---

## How it works

```
.github/
  workflows/
    backup.yml
backups/
  backup-YYYY-MM-DD.sql.gz
  .gitkeep
```

The workflow:

1. Checks out this repository
2. Runs `pg_dump` inside a `postgres:17-alpine` Docker container
3. Compresses the output with `gzip`
4. Deletes backups older than 7 days
5. Commits and pushes the new backup file

Note: Backups are committed by the workflow. Do not ignore the `backups/` directory if you want backups to be stored in the repository.

---

## Restoring a Backup

```bash
# 1. Download the backup file from the repo, then extract it
gunzip backups/backup-YYYY-MM-DD.sql.gz

# 2. Restore to your target database
psql "postgresql://user:password@host:port/dbname" < backups/backup-YYYY-MM-DD.sql
```

---

## Customization

| What to change         | Where                         |
| ---------------------- | ----------------------------- |
| Backup schedule (cron) | backup.yml → on.schedule      |
| Retention period       | backup.yml → cleanup step     |
| PostgreSQL version     | backup.yml → Docker image tag |

---

## Supabase Notes (Free Plan)

If you are using Supabase Free Plan:

* Use the Session Pooler connection string (port 6543), not the direct database host
* Ensure your password is URL-encoded if it contains special characters (e.g. `@` becomes `%40`)
* This template uses PostgreSQL 17 to match Supabase's current version

Without these, backups may fail with errors such as:

* Network is unreachable
* password authentication failed
* server version mismatch

---

## Important: Keep actual backups private

This repository template is public so it can be used as a starting point. However, your fork that stores real backups should be kept private, since backup files contain your full database contents.

---

## License

MIT — feel free to use and adapt.
