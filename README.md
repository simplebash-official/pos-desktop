<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/hero-dark.svg">
  <img alt="SimpleBash POS Desktop: the whole point-of-sale system in one app for Windows, macOS and Linux" src="docs/readme/hero-light.svg" width="100%">
</picture>

<h1>SimpleBash POS Desktop: free offline POS software for Windows, macOS and Linux</h1>

[![tauri-ci](https://github.com/simplebash-official/pos-desktop/actions/workflows/tauri-ci.yml/badge.svg)](https://github.com/simplebash-official/pos-desktop/actions/workflows/tauri-ci.yml)
[![Latest release](https://img.shields.io/github/v/release/simplebash-official/pos-desktop)](https://github.com/simplebash-official/pos-desktop/releases/latest)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
![Tauri 2](https://img.shields.io/badge/Tauri-2-24c8db?logo=tauri&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078d4?logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-fcc624?logo=linux&logoColor=black)

**[Install](#-install)** ·
**[Your data](#-where-your-data-lives)** ·
**[How it works](#-how-it-works)** ·
**[Develop](#-develop)** ·
**[Releases](#-releases)**

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/desktop-showcase-dark.png">
  <img alt="SimpleBash POS desktop windows showing the dashboard and the billing screen" src="docs/readme/desktop-showcase-light.png" width="100%">
</picture>

**SimpleBash POS** as an installable app for **Windows, macOS and Linux**: a
point-of-sale system for repair and retail shops that runs entirely on the
shop's own computer and keeps working without an internet connection.

SimpleBash POS is free, open-source (AGPL-3.0) POS and billing software with inventory
management, repair job tracking and reports. It is made in Sri Lanka, works in
English and Sinhala, and prices in Sri Lankan rupees (LKR).

It is a [Tauri 2](https://tauri.app) shell that bundles the three SimpleBash
services into one app:

- the [backend](https://github.com/simplebash-official/pos-backend) API and the
  [document-server](https://github.com/simplebash-official/document-server)
  run as background processes, reachable only from the same computer (the
  backend on `127.0.0.1:8080`, document-server on a free loopback port picked
  at start-up);
- the [frontend](https://github.com/simplebash-official/pos-frontend) runs in the app window;
- data is stored in local SQLite databases.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/stats-dark.svg">
  <img alt="3 operating systems, 3 bundled services, 186 shell tests, 100% offline-capable, 1 data folder" src="docs/readme/stats-light.svg" width="100%">
</picture>

## 🧩 The SimpleBash POS family

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/family-dark.svg">
  <img alt="The four SimpleBash POS repositories, with pos-desktop highlighted" src="docs/readme/family-light.svg" width="100%">
</picture>

| Repository | What it is |
| --- | --- |
| [pos-backend](https://github.com/simplebash-official/pos-backend) | REST API: Rust / Axum, SQLite or MongoDB |
| [pos-frontend](https://github.com/simplebash-official/pos-frontend) | The cashier & back-office UI: React / Vite / Mantine |
| [document-server](https://github.com/simplebash-official/document-server) | Renders invoices, receipts, reports and labels to PDF: Rust / Typst |
| **pos-desktop** (this repo) | Windows / macOS / Linux app (Tauri) that bundles all three |

This repo holds only the desktop shell (`src-tauri/`), the build and release
pipeline, and docs. The three services are included as git submodules.

## ✨ What you get

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/features-dark.svg">
  <img alt="Feature overview: works offline, three services in one app, signed in-app updates, one data folder, native printing, optional cloud sync, first-run wizard, activity log, locked down" src="docs/readme/features-light.svg" width="100%">
</picture>

## 📸 A look around

Screenshots from a demo shop with Sri Lankan rupee prices. Each image follows
your GitHub theme (light or dark).

<table>
<tr>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/screenshots/dashboard-dark.png">
  <img alt="Dashboard" src="docs/readme/screenshots/dashboard-light.png">
</picture>
<p align="center"><b>Dashboard</b>: the day at a glance</p>
</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/screenshots/billing-dark.png">
  <img alt="Billing screen" src="docs/readme/screenshots/billing-light.png">
</picture>
<p align="center"><b>Billing</b>: scan, tap, pay, print</p>
</td>
</tr>
<tr>
<td>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/screenshots/jobs-dark.png">
  <img alt="Jobs" src="docs/readme/screenshots/jobs-light.png">
</picture>
<p align="center"><b>Jobs</b>: repairs and print jobs from received to picked up</p>
</td>
<td>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/screenshots/reports-dark.png">
  <img alt="Reports" src="docs/readme/screenshots/reports-light.png">
</picture>
<p align="center"><b>Reports</b>: revenue, profit and payment mix</p>
</td>
</tr>
</table>

## 📦 Install

Download the installer for your system from the
[latest release](https://github.com/simplebash-official/pos-desktop/releases/latest):

| System | File |
| --- | --- |
| Windows (64-bit) | `…-setup.exe` |
| macOS (Apple Silicon) | `.dmg` |
| Linux (x86-64) | `.AppImage` |

The installers are not yet signed by Apple or Microsoft, so the first launch
needs one extra step.

<details open>
<summary><b>macOS: "SimpleBash POS.app" is damaged and can't be opened</b></summary>

<br>

It isn't damaged; the app just isn't notarized by Apple yet, so macOS blocks a
browser-downloaded copy. To allow it:

1. Open the `.dmg` and drag **SimpleBash POS** into **Applications**.
2. Open **Terminal** and run:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/simplebash-official/pos-desktop/main/scripts/macos-allow-app.sh | bash
   ```

   This runs [`scripts/macos-allow-app.sh`](scripts/macos-allow-app.sh), which
   removes the download "quarantine" flag from the app. Prefer to type it
   yourself? The same thing is:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/SimpleBash POS.app"
   ```

3. Open SimpleBash POS from Applications.

You only need this once per installation; in-app updates aren't affected.

</details>

<details open>
<summary><b>Windows: SmartScreen shows "unknown publisher"</b></summary>

<br>

Choose **More info → Run anyway**.

</details>

<table>
<tr>
<td width="55%">
<img alt="The first-run welcome screen" src="docs/readme/screenshots/welcome-light.png">
</td>
<td>

### First launch

A setup wizard creates the shop's admin account and can load sample data to
explore with.

### Updates

**Settings → Updates → Check for updates** downloads, verifies and installs a
new version, then restarts the app. Updates are signed, and the app refuses
any update not signed with the project's key. In-app updates don't need the
first-launch steps above.

</td>
</tr>
</table>

## 💾 Where your data lives

Everything the app writes is kept in one folder, which updates never touch:

| System | Folder |
| --- | --- |
| macOS | `~/Library/Application Support/com.simplebash.pos/` |
| Windows | `%APPDATA%\com.simplebash.pos\` |
| Linux | `~/.local/share/com.simplebash.pos/` |

It holds the databases, generated PDFs, logs and the app's locally generated
secrets. Back up that whole folder, or use **Settings → Backup** inside the app.

### Start fresh (delete all local data)

To wipe this computer's copy and start again from the setup wizard (for
example after testing with sample data), quit SimpleBash POS, then on macOS
or Linux run:

```bash
curl -fsSL https://raw.githubusercontent.com/simplebash-official/pos-desktop/main/scripts/reset-local-data.sh | bash
```

[`scripts/reset-local-data.sh`](scripts/reset-local-data.sh) asks you to type
`delete` before it removes anything, refuses to run while the app is open, and
also signs this computer out of the SimpleBash cloud. Options (add after
`bash -s --` when using the one-liner, e.g. `… | bash -s -- --backup`):

| Option | Effect |
| --- | --- |
| `--backup` | Copy the data to a `com.simplebash.pos.bak-<date>` folder first |
| `--keep-cloud-login` | Keep the cloud sign-in saved in the keychain |
| `--yes` | Skip the confirmation (for scripts) |

> [!WARNING]
> **This permanently deletes every sale, invoice, customer and product on this
> computer.** Data already synced to the SimpleBash cloud is not touched. On
> Windows, quit the app and delete the `%APPDATA%\com.simplebash.pos` folder.

### Optional: cloud account and sync

Builds made with a cloud address (`CLOUD_API_URL`, set at build time) show an
optional step to create or link a SimpleBash account and sync the shop's data
across devices. Builds without it run fully offline and never contact a server.

## 🧠 How it works

### Where the desktop app sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/diagrams/system-map-dark.png">
  <img alt="System map of SimpleBash POS: the desktop app bundles the frontend, backend and document-server, and can sync to the cloud" src="docs/readme/diagrams/system-map-light.png" width="100%">
</picture>

### What happens when you open the app

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/diagrams/process-model-dark.png">
  <img alt="Process model: the Tauri shell's orchestrator starts document-server and the backend as loopback sidecars, waits for both to be healthy, then shows the window" src="docs/readme/diagrams/process-model-light.png" width="100%">
</picture>

The orchestrator (`src-tauri/src/orchestrator.rs`):

1. stops any service left running by a crashed earlier session,
2. loads (or creates, on first run) the app's secrets in the data folder,
3. copies the bundled document templates and fonts into the data folder,
4. starts **document-server** on a free loopback port and waits for `/api/health`,
5. starts the **backend** on `127.0.0.1:8080` and waits until it answers,
6. shows the window. If either service fails to come up, the app says so
   instead of opening a broken window.

The optional sync agent then runs in the background, talking to the local
backend with its own service token and to the cloud with the device's token.

> [!TIP]
> Every diagram here is a real [Excalidraw](https://excalidraw.com) drawing. Open
> any `.excalidraw` file in [`docs/readme/diagrams/`](docs/readme/diagrams) at
> excalidraw.com to edit it.

## 🛠 Develop

### Prerequisites

- [Rust](https://rustup.rs) stable and [Node.js](https://nodejs.org) 22
- Tauri's system dependencies for your OS:
  see [Tauri prerequisites](https://tauri.app/start/prerequisites/)
  (on Linux: `libwebkit2gtk-4.1-dev`, `librsvg2-dev`, `patchelf` and friends)

### Run the app from source

```bash
git clone --recurse-submodules https://github.com/simplebash-official/pos-desktop.git
cd pos-desktop
npm ci                           # Tauri CLI
npm --prefix frontend ci         # frontend dependencies
npm run sidecars                 # build backend + document-server, stage templates/fonts
npm run dev                      # start the app (frontend hot-reloads)
```

`npm run sidecars` compiles the two Rust services in release mode, so the first
run takes a while. Re-run it after changing the backend or document-server.

### Build an installer

```bash
npm run build:desktop            # → src-tauri/target/release/bundle/
bash scripts/build-with-cloud.sh # the same, with cloud sign-in and sync enabled
```

Local builds can't produce the signed update bundle (only CI has the signing
key); you still get a working app and installer.

### Checks

```bash
cargo fmt   --manifest-path src-tauri/Cargo.toml --check
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test  --manifest-path src-tauri/Cargo.toml
```

Changes to the backend, frontend or document-server belong in their own
repositories, not in the submodule folders here.

### Project layout

```
src-tauri/
  src/orchestrator.rs   starts the two services, waits until healthy, shows the window
  src/cloud/            optional cloud account sign-in and device linking
  src/sync/             background sync agent
  src/logging/          unified activity log (Settings → Activity Log)
  src/printer.rs        native PDF printing (macOS print dialog via PDFKit)
  tauri.conf.json       windows, security policy, bundled binaries, updater
backend/ frontend/ document-server/   git submodules
scripts/                build, release and diagnostic scripts
docs/logging.md         activity log format
```

More detail on the shell: [`src-tauri/README.md`](src-tauri/README.md).

## 🚀 Releases

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/diagrams/release-pipeline-dark.png">
  <img alt="Release pipeline: a service repo changes, a bump PR moves the submodule pin, merging to main releases, three OS builds publish a signed release and latest.json, installed apps update" src="docs/readme/diagrams/release-pipeline-light.png" width="100%">
</picture>

Releases are automatic, in two steps:

**1. Submodule pins move by pull request.** When pos-frontend, pos-backend or
document-server change, they notify this repo and
[`bump-submodule.yml`](.github/workflows/bump-submodule.yml) opens (or updates)
a pull request moving that submodule's pin. Nothing ships until that PR is
reviewed and merged. [`submodule-pins.yml`](.github/workflows/submodule-pins.yml)
makes sure a pin only ever moves forward.

**2. Merging to `main` releases.** A [Conventional Commit](https://www.conventionalcommits.org)
on `main` with `feat:` (minor), `fix:` / `perf:` (patch) or a breaking change
runs [`release.yml`](.github/workflows/release.yml), which:

1. works out the next version,
2. bumps `package.json` (the single source of the app version), commits and tags `vX.Y.Z`,
3. calls [`desktop-build.yml`](.github/workflows/desktop-build.yml) to build
   macOS, Windows and Linux, sign the update bundles, and publish a GitHub
   Release with the `latest.json` update manifest that installed apps check.

The release ships the submodule pins as they are on `main`; it does not move
them. `docs:`, `chore:`, `ci:`, `refactor:`, `test:` and `style:` commits release nothing.
Runbook: [`RELEASE.md`](RELEASE.md); one-time setup: [`.github/RELEASING.md`](.github/RELEASING.md).

## ❓ FAQ

### Is SimpleBash POS Desktop free?
Yes. Download the installer from the
[latest release](https://github.com/simplebash-official/pos-desktop/releases/latest).
The source code is free under the AGPL-3.0 licence.

### Does it need the internet?
No. Billing, stock, repair jobs, printing and reports all run on the shop's own
computer. An internet connection is only used for updates and for the optional
cloud sync.

### Which computers does it run on?
Windows (64-bit), macOS (Apple Silicon) and Linux (x86-64, AppImage).

### Where is my shop's data kept?
In one data folder on the computer, in SQLite databases. See
[Where your data lives](#-where-your-data-lives).

### How do I update it?
**Settings → Updates → Check for updates** downloads, verifies and installs
the new version. See [Updates](#updates).

## 🤝 Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Please use Conventional Commit
messages: on this repo they decide whether a merge ships a release.

## 🔒 Security

See [`SECURITY.md`](SECURITY.md). Report vulnerabilities privately through
[GitHub's "Report a vulnerability"](https://github.com/simplebash-official/pos-desktop/security/advisories/new).

## 📄 License

[GNU Affero General Public License v3.0](LICENSE).

<div align="center">
<sub>Made in Sri Lanka for the shops that fix our phones and print our photos.</sub>
</div>
