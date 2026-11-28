# Hospital HMS

**Complete Hospital Management System for Windows** — OPD counter, pharmacy point-of-sale, and a combined Doctor + Admin console, all running on one shared SQL Server database. Fully offline; the internet is used only for software updates.

By **Hassan Chand** · **Megainnovixa** · Version **13.0.1**

![Pharmacy POS](screenshots/1-Pharmacy-POS.png)

## The three programs

| Program | What it does |
|---|---|
| **Hospital Counter** | OPD registration with daily token numbers, 80mm token receipts, patient search & records. Print jobs sent by the doctor arrive here automatically. |
| **Hospital Pharmacy** | Standalone pharmacy POS — medicine tiles, fast keyboard billing, stock control, daily sales summary. Its own bill series, no patient link needed. |
| **Hospital Doctor + Admin** | Everything in one window: live token queue, consultations & prescriptions (printed at reception), patients, doctors, medicines & stock, pharmacy sales, users & roles, reports and a full audit log. Connects to the reception PC over your LAN. |

![Doctor + Admin](screenshots/2-DoctorMain.png)
![OPD Counter](screenshots/3-Counter.png)

## Highlights

- **Real database, real security** — SQL Server with stored procedures and parameterized queries only; PBKDF2-hashed passwords, login lockout, forced first-login password change, and an audit log of logins, users, medicines, bills and prescriptions.
- **Two-PC ready** — data lives on the reception PC; the doctor's PC connects over ethernet/LAN.
- **Commercial licensing** — offline activation with Ed25519-signed license keys locked to each PC. 15-day free trial, then Monthly, Yearly or Lifetime plans. If a license expires, **data export (CSV) always stays available** — your data is never held hostage.
- **Auto-update** — the Doctor + Admin app checks this repo's Releases, verifies the download with SHA-256, installs silently and relaunches. Updates never touch your database, license or settings.
- **Clock-rollback protection** and tamper-evident trial records.

## Download & install

1. Download the installer from the [latest Release](https://github.com/megainnovixa/hospital-hms/releases/latest) (or from the `download` folder in this repo) and verify it against the matching `.sha256` file.
2. Run `HospitalHMS-Setup-v13.0.1.exe` (administrator). It installs to Program Files with Desktop + Start Menu shortcuts, and can be removed from **Windows Settings → Apps**.
3. Requirements: Windows 10/11, .NET Framework 4.8, SQL Server 2022 Express. The database setup scripts and a step-by-step setup guide are supplied with the licensed package.

## Licensing

The software starts with a **15-day trial** — no card, no account. To continue, send the Machine Code shown on the activation screen to Megainnovixa and enter the license key you receive. The key works only on that PC.

## Support

**Megainnovixa** — support hours **Mon–Sat, 9am–9pm (PKT)**.

© Megainnovixa. All rights reserved.
