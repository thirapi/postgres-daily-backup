# 🗄️ PostgreSQL Daily Backup via GitHub Actions

Automated daily PostgreSQL database backup using GitHub Actions — stores compressed `.sql.gz` dumps directly in this repository.

> **Use this as a template** for your own PostgreSQL backup automation. No external storage (S3, GCS, etc.) required.

---

## ✨ Features

- ⏰ **Scheduled daily** — runs automatically every night via cron
- 🐳 **Docker-based `pg_dump`** — no need to install PostgreSQL client on the runner
- 🗜️ **Gzip compressed** — keeps backup files small (`.sql.gz`)
- 🧹 **Auto-cleanup** — retains only the **last 7 backups** to prevent repo bloat
- 🔒 **Credential-safe** — database URL stored as a GitHub Secret, never hardcoded
- ▶️ **Manual trigger** — can be run on-demand via `workflow_dispatch`

---

## 🚀 Setup

### 1. Fork or use this template

Click **"Use this template"** or fork this repository to your GitHub account.

### 2. Add your database URL as a GitHub Secret

Navigate to your repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:

| Secret Name    | Value                                         |
|----------------|-----------------------------------------------|
| `DATABASE_URL` | `postgres://user:password@host:port/dbname`   |

> Compatible with Supabase, Railway, Neon, and any standard PostgreSQL connection string.

### 3. Enable workflow write permissions

Go to **Settings** → **Actions** → **General** → **Workflow permissions** → select **Read and write permissions**.

### 4. Done!

The workflow will run automatically at **02:00 UTC** every day, or you can trigger it manually from the **Actions** tab.

---

## 📂 How it works

```
.github/
  workflows/
    backup.yml        ← GitHub Actions workflow
backups/
  backup-YYYY-MM-DD.sql.gz   ← Daily backup files (auto-generated, gitignored)
  .gitkeep
.gitignore            ← Prevents backup files from being tracked
```

The workflow:
1. Checks out this repository
2. Runs `pg_dump` inside a `postgres:17-alpine` Docker container
3. Compresses the output with `gzip`
4. Deletes backups older than 7 days
5. Commits and pushes the new backup file

---

## 🔁 Restoring a Backup

```bash
# 1. Download the backup file from the repo, then extract it
gunzip backups/backup-YYYY-MM-DD.sql.gz

# 2. Restore to your target database
psql "postgres://user:password@host:port/dbname" < backups/backup-YYYY-MM-DD.sql
```

---

## ⚙️ Customization

| What to change          | Where                          |
|-------------------------|--------------------------------|
| Backup schedule (cron)  | `backup.yml` → `on.schedule`   |
| Retention period        | `backup.yml` → cleanup step (`head -n -7`) |
| PostgreSQL version      | `backup.yml` → Docker image tag (`postgres:17-alpine`) |

---

## ⚠️ Important: Keep actual backups private

This repo template is **public** so you can use it as a starting point. However, **your fork that stores real backups should be kept private**, since backup files contain your full database contents.

The `.gitignore` in this template already prevents `*.sql.gz` files from being accidentally committed.

---

## License

MIT — feel free to use and adapt.
