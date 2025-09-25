# Hospital Management System (Laravel)

A simple hospital management system built with **Laravel**.

---

## Table of contents

- [Requirements](#requirements)
- [Quick setup](#quick-setup)
- [Environment configuration (.env)](#environment-configuration-env)
- [Database import / migration](#database-import--migration)
- [Seeding sample data](#seeding-sample-data)
- [Folder permissions](#folder-permissions)
- [Run the app](#run-the-app)
- [Useful commands](#useful-commands)
- [Troubleshooting](#troubleshooting)
- [Contact / Notes](#contact--notes)

---

## Requirements

- PHP >= 8.0
- Composer
- MySQL / MariaDB (or XAMPP/WAMP/Laragon on Windows)
- Node.js & npm (if you use Vite/webpack or compile frontend assets)
- Git (optional)

---

## Quick setup

1. Clone repository

```bash
git clone https://github.com/your-username/hospital.git
cd hospital
```

2. Install PHP dependencies

```bash
composer install
```

3. Install frontend dependencies (if used)

```bash
npm install
# for development
npm run dev
# or for production
npm run build
```

4. Copy `.env` file

```bash
cp .env.example .env
```

5. Generate app key

```bash
php artisan key:generate
```

---

## Environment configuration (.env)

Open `.env` and configure database settings. Example for local XAMPP:

```env
APP_NAME=Hospital
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=hospital
DB_USERNAME=root
DB_PASSWORD=
```

> Change `DB_USERNAME` and `DB_PASSWORD` if your MySQL requirements differ.

---

## Database import / migration

You have two common options: import a SQL dump (`schema.sql`) or run Laravel migrations.

### Option A — Import `schema.sql` (structure + optional data)

1. Place `schema.sql` in your project root (or note its full path).
2. Create the empty database (if not exists):

```sql
-- using MySQL CLI or phpMyAdmin
CREATE DATABASE hospital CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

3. Import the SQL file:

On Linux / macOS:

```bash
mysql -u root -p hospital < /path/to/schema.sql
```

On Windows (with XAMPP; adjust path if different):

```powershell
C:\xampp\mysql\bin\mysql.exe -u root -p hospital < C:\path\to\schema.sql
```

- When prompted for password, press Enter if root has no password.

### Option B — Run migrations (recommended when using migrations)

If your project has migrations:

```bash
php artisan migrate
# Or reset & migrate fresh (WARNING: will drop tables)
php artisan migrate:fresh --seed
```

- Use `--seed` if you have seeders to populate sample data.

---

## Seeding sample data

If seeders exist:

```bash
php artisan db:seed
# or after fresh migrate:
php artisan migrate:fresh --seed
```

Check `database/seeders/` for default credentials or sample data.

---

## Folder permissions

Set writable permissions for these directories (Linux/macOS):

```bash
chmod -R 775 storage bootstrap/cache
chown -R <your-user>:<your-web-group> storage bootstrap/cache
```

On Windows (XAMPP/WAMP) ensure `storage/` and `bootstrap/cache/` are NOT read-only (right-click → Properties → uncheck Read-only).

Create storage symlink for public file access (if your project uses storage):

```bash
php artisan storage:link
```

---

## Run the app

Start the built-in development server:

```bash
php artisan serve
```

Visit:

```
http://127.0.0.1:8000
```

If using XAMPP + VirtualHost, place project in `htdocs` (or configure virtual host) and point Apache to the `public` folder.

---

## Useful commands (summary)

- Install dependencies: `composer install`
- Generate key: `php artisan key:generate`
- Migrate: `php artisan migrate`
- Migrate & seed fresh: `php artisan migrate:fresh --seed`
- Run server: `php artisan serve`
- Clear config cache: `php artisan config:clear`
- Cache config: `php artisan config:cache`
- Create storage link: `php artisan storage:link`
- Composer autoload refresh: `composer dump-autoload`

---

## Troubleshooting

- **`mysqldump` / `mysql` not found**: add `C:\xampp\mysql\bin` (or your MySQL `bin` folder) to the Windows Path, or run with full path:

  ```powershell
  C:\xampp\mysql\bin\mysql.exe -u root -p hospital < C:\path\schema.sql
  ```

- **Permission errors**: ensure `storage/` and `bootstrap/cache/` are writable.

- **500 errors / blank page**: check `.env` `APP_DEBUG=true` and `storage/logs/laravel.log` for details.

- **DB connection errors**: confirm `.env` DB credentials and that MySQL service is running (XAMPP control panel).

- **Migrations fail**: ensure DB exists (create it first) and that the `.env` DB name matches.

---

## Default credentials (if seeded)

If you added seeders, mention the default users here (example):

- Admin: `admin@example.com` / `password`
- Doctor: `doctor@example.com` / `password`

_(Change these before production.)_

---

## Notes for submission

- The database dump `schema.sql` (attached) contains the DB schema and sample data.
- Or run Laravel migrations & seeders to create DB automatically (see commands above).
- Check `.env` file for DB settings before running.
- Ensure `storage/` and `bootstrap/cache/` folders are writable.

---

## Contact / support

If you face any issue setting up, tell me the exact command and error message and I’ll walk you through the fix Shakeeb.
