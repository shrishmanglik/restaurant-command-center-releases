# Restaurant Command Center — Releases

Public download host for **Restaurant Command Center**, an offline Windows desktop
application for restaurants and food-service operators.

- **Product page:** https://theagistudio.com/marketplace/software/restaurant-command-center/
- **Latest release:** [v0.2.0](https://github.com/shrishmanglik/restaurant-command-center-releases/releases/latest)
- **Status:** unsigned preview build

> This repository contains **installers only** — no application source code.

---

## What it does

Restaurant Command Center runs the daily operating loop of a food-service business on a
single Windows machine, with no cloud account and no internet dependency:

- **Order intake** — capture orders with package and combo rules applied automatically
- **Kitchen production sheets** — turn orders into what the kitchen actually cooks
- **Packing checklists** — per-order packing verification
- **Review flags** — deterministic rules surface orders needing a second look
- **Local exports** — print and export without sending data anywhere

It ships with cuisine data packs (Indian, Italian, American BBQ, general restaurant,
cafe/bakery, plus starter packs across South Asian, East/Southeast Asian, Middle
Eastern/Mediterranean, and Americas/European categories). You can also import your own
menu from JSON.

**Design boundaries:**

- **Offline-first.** SQLite local storage, bundled seed data, local exports, no cloud sync.
- **Deterministic-first.** Menu rules, package defaults, review flags, and export output are
  data-driven, not model-generated.
- **Bring-your-own AI.** An optional local assistant endpoint can be configured by you. The
  engine has deterministic fallbacks and makes no AI calls on its own.
- **CAD default.** First-run setup defaults to Canadian dollars and your own branding.

---

## System requirements

| | |
|---|---|
| Operating system | Windows 10 or 11, 64-bit |
| Disk | ~150 MB |
| Network | Not required after install |
| Other platforms | Not supported. Offline OCR uses Windows Media OCR. |

---

## Install

### 1. Download

Grab **one** installer from the [latest release](https://github.com/shrishmanglik/restaurant-command-center-releases/releases/latest):

| File | Use when |
|---|---|
| `Restaurant-Command-Center-<version>-x64-setup.exe` | Normal single-machine install |
| `Restaurant-Command-Center-<version>-x64.msi` | Managed or scripted deployment |

### 2. Verify the checksum (do this before running)

Every release lists the SHA256 for each asset in its release notes. Confirm your download
matches before you execute it:

```powershell
Get-FileHash .\Restaurant-Command-Center-0.2.0-x64-setup.exe -Algorithm SHA256
```

Compare the output against the value in the [v0.2.0 release notes](https://github.com/shrishmanglik/restaurant-command-center-releases/releases/tag/v0.2.0).
**If the hashes do not match, delete the file and download it again.** Do not run it.

### 3. Run the installer

These builds are **not code-signed**. Windows SmartScreen will show
"Windows protected your PC". Once you have verified the checksum above, choose
**More info → Run anyway**.

### 4. First run

The app opens a setup screen on first launch and stays there until setup is complete.
Setup captures:

- business name and operation type
- your logo and accent color (optional)
- a cuisine pack to seed your menu
- operating rules
- trial or license activation

Your data is stored locally in a SQLite database on that machine. There is no account to
create and nothing is uploaded.

---

## Upgrading

Install the newer version over the existing one. Your local database is preserved. As a
precaution before a version bump, export your data from **Settings → Export** first.

---

## Known limitations

- Installers are unsigned, so SmartScreen warns on first run (see step 3).
- Windows only — no macOS or Linux build.
- No cloud sync, no multi-device sharing. Data lives on the machine you installed it on.
- `v0.1.0` is superseded by `v0.2.0` and is retained only for rollback.

---

## Support

Questions, bug reports, and licensing go through the
[product page](https://theagistudio.com/marketplace/software/restaurant-command-center/).

Issues on this repository are **not** monitored for support — this repo exists to host
downloads.

---

## License

The Restaurant Command Center application is proprietary software.
See [LICENSE](LICENSE). Downloading an installer does not grant redistribution rights.
