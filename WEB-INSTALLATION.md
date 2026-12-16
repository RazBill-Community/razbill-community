# Web Installation — RazBill Community Edition

This guide explains how to install the Source ZIP on your own web hosting.

## Before you begin

You need:

- A domain or subdomain connected to your hosting account.
- PHP 8.2 or later.
- A MySQL-compatible database supported by the application.
- PHP extensions required by CodeIgniter and this application, including PDO MySQL, MySQLi, OpenSSL, JSON and mbstring.
- Permission for the application to create its `.env` file and write to its `writable` directory.
- A database host, database name, database username and database password.

The installer performs checks for PHP 8.2+, PDO MySQL, OpenSSL, JSON, a writable project folder and the included schema file. Some application features also rely on other standard PHP extensions. If your host reports a missing requirement, ask its support team to enable it.

Use HTTPS before entering owner credentials on a public website.

## 1. Create a new empty database

In your hosting control panel:

1. Open the MySQL/database section.
2. Create a new database.
3. Create or select a database user.
4. Grant that user permission to create and manage tables in the new database.
5. Note the database host, name, username and password.

**The installer does not create the database itself.** You must create it first.

Do not select a database used by another website or an existing RazBill installation.

## 2. Upload and extract the Source ZIP

1. Download the official RazBill Community Source ZIP.
2. Open your hosting File Manager.
3. Open the document root for the domain or subdomain.
4. Upload and extract the ZIP.
5. Confirm that `install.php`, `index.php`, `app`, `public`, `system`, `writable` and `install` are in the intended application root.

Do not leave the application unintentionally nested inside an extra folder.

## 3. Open the installer

Open this address in your browser:

`https://your-domain.example/install.php`

Replace the example domain with your own website address. Choose English or Hindi in the installer.

## 4. Enter website and database details

The first installer step asks for:

- Website address, including `https://`
- Database host
- Database name
- Database username
- Database password

Use the exact details supplied by your hosting provider. Some providers use a database host other than `localhost`.

## 5. Enter business and owner details

The next step asks for:

- Business name
- Application language (English or Hindi)
- Owner name
- Owner email
- Owner password (at least 10 characters)

The installer creates the first business and its owner account. Public self-registration is not part of the normal Community Edition sign-up flow; the owner can invite team members after signing in.

## 6. Finish installation

RazBill checks the database and confirms that it contains no existing tables. It then creates the Community Edition tables, creates the owner and business records, writes a fresh `.env` configuration with a new encryption key, and creates an installation lock.

When the installer reports success, choose **Open RazBill** and sign in with the owner email and password you created.

### Installer safety rules

- If the database contains one or more tables, the installer stops without changing them.
- If a `.env` file already exists, the installer stops and does not overwrite it.
- If the installation lock already exists, the installer reports that RazBill is already installed.
- Do not remove these protections to force a fresh installation over existing data.

For an existing installation, do not use the fresh installer. Back up the installation and wait for or follow a separate upgrade procedure.

## 7. After installation

- Confirm the website works over HTTPS.
- Sign in and check the business details.
- Keep `.env` private. It contains database connection details and the encryption key.
- Keep a secure copy of `.env` and the encryption key separately.
- Ensure `writable` is writable by PHP but protected from public browsing.
- Store backups outside the public website folder where possible.
- Remove temporary copies of the Source ZIP from public folders.

## Email and password reset

Password reset uses email. Configure a working outgoing email service for your hosting environment before relying on password reset messages. Email configuration details are specific to your hosting provider; keep SMTP credentials private.

## Backups

See [Backups and Updates](BACKUPS-AND-UPDATES.md). Manual backup is available in the application. Optional scheduled backups are run by a cron job configured in your hosting control panel.
