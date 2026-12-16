<div align="center">

# RazBill Community Edition

### Free and open-source GST billing and business management software for Indian businesses.

Manage invoices, products, customers, suppliers, stock, purchases, payments and business records from your own hosting or Windows computer.

[**Download RazBill**](https://github.com/RazBill-Community/razbill-community/releases/latest) · [**Official Website**](https://razbill.com) · [**Documentation**](docs/USER-GUIDE.md) · [**Report a Bug**](https://github.com/RazBill-Community/razbill-community/issues)

</div>

---

## Choose your download

Get the latest Community Edition from the GitHub Releases page.

| Package | Intended for | Download |
|---|---|---|
| **Community Source ZIP** | Install RazBill on compatible PHP/MySQL web hosting | [Download latest release](https://github.com/RazBill-Community/razbill-community/releases/latest) |
| **Windows Setup EXE** | Install the standalone app on a 64-bit Windows PC | [Download latest release](https://github.com/RazBill-Community/razbill-community/releases/latest) |

Open the latest release and choose the appropriate file under **Assets**.

## What you can do with RazBill

- **Billing:** Create GST and non-GST invoices, print invoices and generate PDFs.
- **Products and services:** Maintain your item and service catalogue.
- **Customers and suppliers:** Keep business contact records organised.
- **Inventory:** Track stock and related movements.
- **Purchases and returns:** Record purchases and manage purchase returns.
- **Sales returns:** Record and manage returned sales.
- **Payments and dues:** Track received payments and outstanding balances.
- **Expenses:** Record day-to-day business expenses.
- **Reports:** Review business and GST-related reports and export supported data to CSV.
- **Team access:** Invite team members and assign business roles.
- **Backups:** Use the available backup and restore procedures.
- **Languages:** English and Hindi interface support.
- **Optional MCP integration:** Connect supported AI tools to approved business operations, subject to the configured permissions and confirmations.

## Installation

### Web hosting

1. Check that your hosting meets the requirements in the [Web Installation Guide](docs/WEB-INSTALLATION.md).
2. Create a **new, empty MySQL/MariaDB database** and keep its connection details ready.
3. Download the **Community Source ZIP** from the [latest release](https://github.com/RazBill-Community/razbill-community/releases/latest).
4. Upload and extract the source files into the intended website folder.
5. Open your website in a browser and follow the RazBill setup wizard.
6. Create the first business and owner account.

**Important:** The installer will not install into a database that already contains tables. It also will not overwrite an existing `.env` configuration or an installation lock. Do not use an existing business database for a fresh installation.

Read the full [Web Installation Guide](docs/WEB-INSTALLATION.md) before starting.

### Windows

1. Download the **Windows Setup EXE** from the [latest release](https://github.com/RazBill-Community/razbill-community/releases/latest).
2. Run the installer on a 64-bit Windows 10 or later computer.
3. Follow the setup prompts.
4. Start RazBill and complete the first-time business and owner setup.

See the [Windows Installation Guide](docs/WINDOWS-INSTALLATION.md) for details and troubleshooting.

## Documentation

| Guide | What it covers |
|---|---|
| [User Guide](docs/USER-GUIDE.md) | Using RazBill's business and billing features |
| [Web Installation](docs/WEB-INSTALLATION.md) | Hosting requirements and web setup |
| [Windows Installation](docs/WINDOWS-INSTALLATION.md) | Windows setup and first run |
| [Backups and Updates](docs/BACKUPS-AND-UPDATES.md) | Protecting data, backups and manual updates |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Common installation and usage problems |
| [Security](docs/SECURITY.md) | Security responsibilities and recommended practices |
| [MCP Setup](docs/MCP-SETUP.md) | Optional MCP integration and permissions |
| [Legal Notices](docs/LEGAL-NOTICES.md) | Licence, warranty and important notices |

## System requirements

### Web hosting

- PHP **8.2 or later**
- MySQL or MariaDB database
- PHP extensions and writable folder permissions as listed in the [Web Installation Guide](docs/WEB-INSTALLATION.md)
- A new, empty database for a fresh installation

### Windows

- Windows 10 or later, 64-bit
- The Windows Setup EXE includes the application runtimes used by the standalone package.
- See the [Windows Installation Guide](docs/WINDOWS-INSTALLATION.md) for additional details.

## Important information

- **Self-hosted software:** Your RazBill installation and its business database run on your own hosting or Windows computer. RazBill does not host or operate your installation or business data on RazBill servers.
- **You control your data:** You are responsible for access permissions, passwords, security, backups, updates and the computer or hosting environment where RazBill runs.
- **GST and tax compliance:** RazBill is a business tool, not tax or legal advice. Check invoice details, tax treatment, GST returns and statutory obligations with an appropriately qualified professional where needed.
- **Manual GSTIN entry:** GSTIN details are entered by the user. Online GST portal verification is not included in the Community Edition.
- **Email and hosting services:** Any third-party hosting, domain, email or internet services are provided under the terms of their respective providers.
- **Backups matter:** Keep regular backups and store a separate copy securely. Test that backups can be restored.

Read [Legal Notices](docs/LEGAL-NOTICES.md) and [Security](docs/SECURITY.md) before using the software for live business records.

## Licence

RazBill Community Edition is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. You may use, study, modify and redistribute it under the terms of that licence. GPL-3.0 also permits commercial use; redistribution of covered modified versions must comply with its source and licence requirements.

See the [LICENSE](LICENSE) file for the complete licence.

RazBill Community Edition is separate from RazBill Commercial Edition. This repository contains the Community Edition only.

## Contributing and feedback

Bug reports, suggestions and code contributions are welcome.

- [Report a bug or request a feature](https://github.com/RazBill-Community/razbill-community/issues)
- Read [Contributing Guidelines](CONTRIBUTING.md)
- Read the [Security Policy](SECURITY.md) before reporting a security issue

Please do not include passwords, database credentials, private customer information or other sensitive business data in public issues.

---

<div align="center">

**RazBill Community Edition**  
Website: [razbill.com](https://razbill.com)  
Source code and releases: [GitHub Repository](https://github.com/RazBill-Community/razbill-community)

</div>
