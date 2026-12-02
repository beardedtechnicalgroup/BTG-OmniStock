# BTG OmniStock

<p align="center">
  <strong>Universal Offline-First Business Inventory Manager for Windows PC &amp; Android</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.2-2f8262?style=for-the-badge" alt="Version 1.0.2" />
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20%2B%20Android-0f172a?style=for-the-badge&logo=windows" alt="Platform Windows + Android" />
  <img src="https://img.shields.io/badge/PC-Electron%20%7C%20React%20%7C%20SQLite-2563eb?style=for-the-badge&logo=electron" alt="Electron React SQLite" />
  <img src="https://img.shields.io/badge/Mobile-Kotlin%20%7C%20Jetpack%20Compose-7c3aed?style=for-the-badge&logo=android" alt="Kotlin Jetpack Compose" />
  <img src="https://img.shields.io/badge/sync-Local%20Wi--Fi%20Delta%20Sync-0891b2?style=for-the-badge" alt="Local Wi-Fi Delta Sync" />
  <img src="https://img.shields.io/badge/license-BTG%20Ed25519%20Licensed-d97706?style=for-the-badge" alt="BTG Ed25519 Licensed" />
</p>

---

## Overview

**BTG OmniStock** is a zero-cloud, offline-first inventory management suite pairing a **Windows Desktop application** (Electron + React + TypeScript + Tailwind CSS + embedded SQLite) with a **native Android companion app** (Kotlin + Jetpack Compose + CameraX + ML Kit Barcode/QR Scanner).

Designed to adapt to **any business type** in under two minutes, OmniStock pairs a **Simple Big-Button Daily Mode** for non-technical shop, barn, or floor staff with a **Full Manager Mode** for setup, analytics, printable QR bin labels, CSV import/export, and multi-device LAN synchronization—all running 100% locally with **no monthly SaaS fees** and **no internet required** for daily operations.

---

## Screenshot Gallery

| First-Run Setup: Industry Templates | First-Run Setup: Categories, Bins & Fields |
| :---: | :---: |
| ![Business Setup Wizard — Industry Templates](screenshots/omnistock-01.png) | ![Business Setup Wizard — Categories & Locations](screenshots/omnistock-02.png) |
| *Choose from 8 ready-made industry templates or build a 100% custom schema.* | *Tailor business terminology, units, categories, and nested storage trees.* |

| Simple Big-Button Daily Mode | Simple Mode: One-Tap Stock Checkout |
| :---: | :---: |
| ![Simple Big-Button Daily Mode](screenshots/omnistock-03.png) | ![Simple Mode Take Out Stock](screenshots/omnistock-04.png) |
| *Large touch-friendly actions and low-stock alerts for everyday shop staff.* | *Category-filtered grid with instant `-1` deductions and exact bin paths.* |

| Full Manager Dashboard | Searchable Inventory Table & +/- Steppers |
| :---: | :---: |
| ![Manager Dashboard](screenshots/omnistock-05.png) | ![Inventory Table](screenshots/omnistock-06.png) |
| *Live KPI cards, low-stock restock queue, category bars, and PC/Mobile activity.* | *Filter by category, location, or stock level with instant inline adjustments.* |

| Item Editor & Custom Industry Fields | Nested Storage Hierarchy (Barns & Bins) |
| :---: | :---: |
| ![Item Editor Modal](screenshots/omnistock-07.png) | ![Nested Storage Tree](screenshots/omnistock-08.png) |
| *Photos, SKUs, barcodes, multi-location stock, suppliers, and custom fields.* | *Unlimited parent-child locations with scannable QR codes and item counts.* |

| Printable QR Shelf & Bin Labels | Android Phone Pairing & Offline Wi-Fi Sync |
| :---: | :---: |
| ![Printable QR Labels](screenshots/omnistock-09.png) | ![Android Pairing Modal](screenshots/omnistock-10.png) |
| *Batch-print scannable QR stickers for items, tool drawers, and bolt bins.* | *Scan-to-pair QR code or 6-digit LAN code for offline-first mobile sync.* |

---

## Key Highlights

- **Dual-Mode Interface (Simple vs. Manager):**
  - **Simple Big-Button Mode** gives shop, barn, and floor staff oversized buttons (*Take Out Stock*, *Add / Put Back Stock*, *Find Where Something Is*, *Shopping List*) and instant barcode search.
  - **Full Manager Mode** unlocks KPI dashboards, multi-location inventory tables, nested storage trees, printable QR labels, CSV spreadsheet import/export, activity audit logs, and business configuration—optionally protected by an **Employee Setup PIN**.
- **8 Industry Templates + 100% Custom Builder:**
  - Pre-configured templates for **Farm & Ranch** (with 28 realistic starter items), **Retail Store**, **Bar & Taproom**, **Auto Repair Shop**, **Restaurant & Kitchen**, **Warehouse & Logistics**, **Construction & Contracting**, and **Medical & Veterinary Clinic**—plus a custom builder for any niche.
  - Every template customizes storage terminology (e.g., *Barns & Bins*, *Walk-Ins & Pantries*, *Zones & Bays*), item terminology, measurement units, categories, and custom item fields.
- **Offline-First Local Wi-Fi Delta Sync:**
  - The PC app embeds an Express + SQLite LAN Sync Server (default port `47821`) with Server-Sent Events (SSE) for real-time desktop updates.
  - Paired Android phones keep a full local SQLite mirror and queue stock adjustments as **idempotent delta operations**—so staff can scan barcodes, deduct stock, snap part photos, and add items in barns, basements, or fields with zero signal, then sync safely back over shop Wi-Fi without overwriting edits from other devices.
- **Printable QR Labels & Native Camera Scanning:**
  - Generate and batch-print QR stickers for both items and storage bins directly from the PC app.
  - Scan item barcodes or bin QR labels using the Android app's CameraX + ML Kit scanner to jump straight to stock adjustments or bin contents.
- **Smart Reorder & Purchase Sources:**
  - Automatic low-stock alerts, printable shopping lists with estimated order costs, one-click restock actions, and per-item **Local Store** (address, phone, account notes) and **Online Supplier** links.

> For a complete breakdown of every PC and Android capability, see **[FEATURES.md](FEATURES.md)**.

---

## Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                     Windows PC App (Electron 33)                        │
│  ┌──────────────────────────────┐   ┌────────────────────────────────┐  │
│  │  React 18 + TypeScript UI    │   │  Embedded Node/Express Server  │  │
│  │  • Simple Big-Button Mode    │◄─►│  • Port 47821 (Local LAN)      │  │
│  │  • Full Manager Mode         │SSE│  • sql.js Embedded SQLite DB   │  │
│  │  • QR Label Generator        │   │  • Multer Photo Storage        │  │
│  │  • CSV Import / Export       │   │  • BTG Ed25519 License Guard   │  │
│  └──────────────────────────────┘   └───────────────┬────────────────┘  │
└─────────────────────────────────────────────────────┼───────────────────┘
                                                      │ Local Wi-Fi (REST + Bearer Token)
                                                      │ Idempotent Delta Sync + Photo Upload
┌─────────────────────────────────────────────────────▼───────────────────┐
│              Native Android Companion App (Kotlin / Compose)            │
│  • Offline SQLite Mirror & Pending Delta Queue                          │
│  • CameraX + Google ML Kit Barcode / QR Scanner                         │
│  • Photo Capture (FileProvider) & Local/Online Supplier Actions         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Repository Layout

| Path | Description |
| :--- | :--- |
| `pc-app/` | Electron + React + Vite + Tailwind CSS desktop app, embedded SQLite database (`sql.js`), local LAN Sync Server, CSV service, license manager, and auto-updater. |
| `android-app/` | Native Kotlin + Jetpack Compose + Material 3 Android companion app with offline SQLite, CameraX + ML Kit scanning, and automatic background delta sync. |
| `screenshots/` | Official UI screenshots (`omnistock-01.png` – `omnistock-10.png`). |

---

## BTG Licensing & Auto-Updates

- **Cryptographic Ed25519 Hardware-Bound Licensing (`btg-omnistock`):**
  - Activates online against `https://license.beardedtechnicalgroup.ca/api/activate` with hardware fingerprint (HWID) binding and verifies signed Ed25519 license payloads offline using an embedded public key.
  - Supports offline lease continuity and clean machine deactivation/transfer directly from **Business Setup**.
- **Seamless IIS Auto-Updates:**
  - Powered by `electron-updater` pointed at the BTG IIS release feed (`https://beardedtechnicalgroup.ca/downloads/OmniStock/`), automatically checking for signed NSIS releases and installing updates cleanly on quit or on demand.

---

## Building from Source

### Prerequisites
- **Windows 10/11** with **Node.js 20+** and **npm**
- **Android Studio** (or JDK 17 + Android SDK) to build the Android APK

### 1. PC Desktop App (`pc-app/`)

```powershell
cd E:\OmniStock\pc-app
npm install

# Run in Electron desktop mode
npm run start:electron

# Run automated sync server & delta conflict tests
npm run test:server

# Build the Windows NSIS installer (outputs to pc-app/release/)
npm run dist:win
```

### 2. Android Companion App (`android-app/`)

```powershell
cd E:\OmniStock\android-app
.\gradlew.bat assembleDebug
```

The built APK is generated at `android-app\app\build\outputs\apk\debug\app-debug.apk` (and bundled for distribution in `pc-app\assets\OmniStock-Android.apk`).

> **Windows Firewall Note:** On first launch, allow `OmniStock` on **Private networks** when Windows Defender Firewall prompts for local sync port `47821`.

---

<p align="center">
  <strong>Built by Bearded Technical Group (BTG)</strong><br />
  <a href="https://beardedtechnicalgroup.ca">beardedtechnicalgroup.ca</a>
</p>
