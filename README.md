# WordPress 7.2

Official WordPress core, version **7.2** (released 8 December 2026), imported from
the upstream GitHub repository [`WordPress/WordPress`](https://github.com/WordPress/WordPress)
at tag [`7.2`](https://github.com/WordPress/WordPress/tree/7.2)
(commit `911ec97ba04253128a0d7c90a0dad65341a33ca4`).

## What's in here

- `wp-admin/` — admin dashboard
- `wp-includes/` — core libraries, block editor, REST API
- `wp-content/` — themes and plugins (bundled default themes + Hello Dolly)
- root PHP entry points (`index.php`, `wp-load.php`, `wp-login.php`, …)

## Quick start

1. Create a database for WordPress (MySQL 5.7+ / MariaDB 10.4+).
2. Copy the sample config and fill in your DB credentials:

   ```bash
   cp wp-config-sample.php wp-config.php
   ```

3. Open the site in a browser and follow the installer at `/wp-admin/install.php`.

Alternatively, upload the contents of this repository to your web host's public
directory (e.g. `public_html/`) and run the installer.

## Notes

- `wp-config.php` is **not** included — generate it from `wp-config-sample.php`
  so your database credentials are never committed.
- Update the bundled themes and plugins from **Dashboard → Updates** after install.
- Requires PHP 7.4+ (PHP 8.1+ recommended) and MySQL 5.7+ / MariaDB 10.4+.

## Upstream source

<https://github.com/WordPress/WordPress/tree/7.2>
