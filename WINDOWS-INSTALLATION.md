# Windows Installation — RazBill Community Edition

This guide is for the standalone RazBill Community Setup EXE. It is separate from the web-hosting Source ZIP.

## What the Windows package does

The Windows installer is designed to install RazBill locally with bundled PHP and MariaDB services and a system-tray manager. You do not need to separately install Laragon or XAMPP for the RazBill installation.

## Requirements

- Windows 10 or later, 64-bit.
- Permission to install software on the computer.
- Free disk space for the application, local database, uploaded files and backups.
- Microsoft Visual C++ 2015–2022 Redistributable (x64), if it is not already installed.
- A supported web browser.

Use only the official RazBill Community Setup EXE. Do not replace the bundled PHP or MariaDB files with files from another local development stack.

## Install

1. Download the official RazBill Community Setup EXE.
2. Run the installer and approve the Windows permission prompt if shown.
3. Follow the setup wizard and choose the installation location.
4. Complete setup.
5. Start RazBill from the desktop or Start Menu shortcut.

## First launch

On first launch, the Windows package prepares its local services and opens the browser-based first-run setup.

Enter the business name, owner name, owner email, owner password and preferred language. The Windows package prepares its local database automatically; you should not need to create a database or enter database credentials.

After setup completes, sign in using the owner email and password you created.

## Open RazBill again

Use the desktop shortcut, Start Menu shortcut, or the tray menu's **Open RazBill** command.

Closing the browser does not stop the local RazBill services. The tray manager can remain active so you can reopen the application later.

## System-tray menu

Find the RazBill icon near the Windows clock. If it is not visible, open the hidden-icons area.

The menu provides:

- **Open RazBill** — opens RazBill in your browser.
- **Start Services** — starts the local services.
- **Stop Services** — stops the local services.
- **Restart Services** — restarts the local services.
- **Open Data Folder** — opens the folder containing local business data.
- **Exit** — closes the tray manager. If asked, choose whether to stop the services or leave them running.

## Protect your local data

- Do not delete the RazBill data folder while you still need your business records.
- Do not manually edit or move database files while services are running.
- Keep Windows and your user account secure.
- Create regular backups and keep a copy on another drive or secure location.

## Uninstall

Uninstall RazBill through Windows Settings → Apps or Control Panel → Programs and Features.

The installer is designed to preserve the business data folder during uninstall. This is intentional. Back up your data before uninstalling, and do not delete the preserved data folder unless you have decided to permanently remove the business records.

## Troubleshooting

**RazBill does not open:** Use the tray menu's Start Services, then Open RazBill. If needed, choose Restart Services.

**The browser was closed:** This does not necessarily stop RazBill. Open it again from the tray menu or shortcut.

**The tray icon is hidden:** Open the Windows hidden-icons area near the clock.

**A runtime component is missing:** Install or repair the Microsoft Visual C++ 2015–2022 Redistributable (x64) from Microsoft's official website, then restart RazBill.

**Services will not start:** Restart Windows and try again. Another local program may be using a required port. Do not change bundled runtime configuration or database files unless instructed by official support.

This guide will be checked against the final Setup EXE before release.
