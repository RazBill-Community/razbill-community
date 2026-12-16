# Security and Privacy

## Where business data is stored

RazBill Community is self-hosted. In a web installation, business data is stored in the database and upload folders on your hosting account. In the Windows edition, business data is stored locally with the Windows installation.

You are responsible for securing the hosting account or computer, database, user accounts and backup copies.

## Protect installation secrets

The web installer creates a fresh `.env` file containing application configuration, database connection details and an encryption key.

Never publish or share:

- `.env` files or encryption keys
- Database passwords
- MCP tokens
- Database backups
- Session files
- Private logs
- Customer, supplier or business records

Application backups intentionally exclude `.env` and encryption keys. Store them securely and separately.

## User accounts

The first owner account is created during installation. Team members are invited by the owner or an authorized role. Use individual accounts and strong, unique passwords. Do not share the owner login.

Password reset depends on working outgoing email configuration.

## MCP connections

MCP is optional and permission-scoped. Keep tokens private, select the least powerful permission level required, review write actions and revoke unused tokens.

## Web hosting

For an internet-facing web installation:

- Enable HTTPS.
- Keep PHP and the hosting platform supported and patched.
- Protect `.env` from public access.
- Keep `writable` protected from public browsing.
- Restrict write permissions to the application directories that need them.
- Keep backups outside the public website directory where possible.

## Windows

Keep Windows updated, protect the computer with an appropriate user account, and store backup copies separately from the computer running RazBill.

## Reporting a security issue

Do not publish credentials, tokens, exploit details or customer information in a public issue. Use a private contact channel listed on the official RazBill website if available.
