# Backups and Updates

## Manual backup

1. Sign in to RazBill.
2. Open **About, Updates & Backups**.
3. Choose **Create and download backup now**.
4. Save the downloaded archive somewhere secure, preferably outside the computer or hosting account that runs RazBill.

The backup includes a database export and files found in the application's upload directories. It also includes a recovery note. The `.env` file and encryption key are intentionally excluded.

Keep a secure copy of the matching `.env` file and encryption key separately. A database and uploads archive alone may not be sufficient to restore every installation setting or encrypted value.

Backups contain business information. Protect them from public access.

## Scheduled backups on web hosting

Scheduled backups are optional and are configured by you in your hosting control panel's cron section. RazBill does not schedule cron jobs itself.

The command is:

```cron
0 2 * * * cd /absolute/path/to/razbill && php spark razbill:backup
```

This example runs daily at 02:00. Adjust the absolute application path, PHP CLI path and schedule to match your hosting provider.

Requirements include PHP CLI, the PHP ZipArchive extension, a writable backup directory and a working application database connection. The backup uses the configured CodeIgniter database connection; `mysqldump` is not required.

Each successful automatic run retains the newest three automatic backup archives. Manual backups are retained separately.

## Restore

The backup archive contains a SQL database export and uploaded files. The included recovery note explains the archive contents and reminds you to restore the matching `.env` separately.

The application does not provide a one-click restore workflow in this release. Test restoration on a separate test installation before relying on a backup for disaster recovery. Never test a restore over your live business database.

## Version checks and updates

The installed version is shown in **About, Updates & Backups**.

RazBill checks the configured HTTPS update manifest when you open that page, at most once every 24 hours. You can also request a manual check. The check retrieves release information; it does not install an update.

If a newer version is available, review its release notes and use the provided download link. Updates currently require manual installation. There is no one-click automatic updater.

Before updating:

1. Confirm that the release is intended for your installation type (web or Windows).
2. Read the release notes.
3. Create a fresh backup.
4. Keep a secure copy of `.env` and the encryption key.
5. Follow the instructions for that specific release.
6. Check that you can sign in and that invoices, products and reports work.

Do not use the fresh-install wizard to upgrade an existing database. It intentionally refuses databases that already contain tables.

## Backup troubleshooting

If backup creation fails, check PHP ZipArchive, available disk space, database access permissions and write access to `writable/backups`. On web hosting, check the application log for the detailed error. Do not post logs or backup archives publicly.
