# Troubleshooting

## Web installation

**PHP version is too old:** Ask your hosting provider to select PHP 8.2 or later for the domain.

**A PHP requirement is missing:** Share the requirement name shown by the installer with your hosting provider. The installer checks PHP 8.2+, PDO MySQL, OpenSSL, JSON, project-folder write access and the schema file. The application also uses MySQLi and mbstring.

**Database connection fails:** Check the database host, name, username, password and privileges in your hosting control panel. Some providers do not use `localhost` as the database host.

**Database already contains tables:** Stop. The fresh installer will not overwrite tables. Create a separate empty database for a new installation. Do not delete existing tables to force the installer to continue.

**Existing `.env` or installation lock found:** The installer intentionally stops. Do not remove these protections on an existing installation. Use a separate upgrade procedure when available.

**Project folder is not writable:** The installer must be able to create `.env`; the application also needs write access to `writable`. Ask your host to correct ownership and permissions. Do not make the entire website world-writable.

**Password reset email does not arrive:** Confirm outgoing email settings with your hosting provider and check spam/junk folders.

## Windows

**RazBill does not open:** Use the tray menu's Start Services, then Open RazBill. If needed, choose Restart Services.

**The browser was closed:** The local services may still be running. Reopen RazBill from the tray menu or desktop shortcut.

**Tray icon is hidden:** Open the Windows hidden-icons area near the clock.

**A runtime component is missing:** Install or repair the Microsoft Visual C++ 2015–2022 Redistributable (x64) from Microsoft's official website, then restart RazBill.

**Services will not start:** Restart Windows and try again. Another local program may be using a required port. Do not edit bundled runtime configuration or database files unless instructed by official support.

## Backup problems

Check PHP ZipArchive, free disk space, database access and write access to `writable/backups`. For web installations, check the application log for the detailed error. Never post logs, database archives, `.env` contents or tokens publicly.

## When contacting support

Include the RazBill Community version, installation type (web or Windows), operating system or hosting environment, the action you took and the exact error message.

Do not include passwords, `.env`, database files, MCP tokens, customer data or private backups.
