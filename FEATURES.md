# BTG OmniStock — Complete Feature List

> **Version:** `1.0.2` · **Platforms:** Windows 10/11 Desktop (Electron + React + SQLite) & Native Android (Kotlin + Jetpack Compose)

---

## 1. Business Onboarding & Industry Templates

- **8 Ready-Made Industry Templates** with tailored categories, storage hierarchies, units, and custom fields:
  - **Farm & Ranch** — Includes 8 categories, 14 nested barn/toolbox/bin locations, and **28 realistic starter items** (tools, tractor & implement parts, pumps, vehicle parts, bolts/washers/screws, metal scrap, fluids, fencing).
  - **Retail Store** — Aisles & Shelves, variants, pricing, suppliers, and backroom stock.
  - **Bar & Taproom** — Coolers & Racks, liquor bottles, draft kegs, canned beer, mixers, glassware, and par levels.
  - **Auto Repair Shop** — Bays & Parts Bins, brakes, filters, fluids, shop hardware, diagnostic tools, and OEM parts.
  - **Restaurant & Kitchen** — Walk-Ins & Pantries, ingredients, dry goods, proteins, packaging, expiration dates, and prep supplies.
  - **Warehouse & Logistics** — Zones & Bays, pallets, SKUs, lot numbers, and shipping supplies.
  - **Construction & Contracting** — Yards & Trailers, lumber, electrical, plumbing, fasteners, jobsite tools, and safety gear.
  - **Medical & Veterinary Clinic** — Rooms & Cabinets, medications, sterile supplies, PPE, instruments, lot numbers, and expirations.
- **100% Custom Business Builder:** Define custom business names, storage area terminology (e.g., *Barns & Bins*, *Bays*, *Aisles*), item terminology, custom measurement units, color-coded categories, and custom metadata fields (`text`, `number`, `date`, `select`).
- **Re-runnable Setup Wizard:** Update business profile settings or re-run onboarding anytime from **Business Setup**.

---

## 2. Dual-Mode Desktop Interface (PC App)

- **Simple Big-Button Daily Mode:**
  - Designed for non-technical daily staff in shops, barns, kitchens, or warehouses.
  - Instant top search bar accepting part names, bolt sizes, equipment models, or USB barcode scanner input.
  - Four oversized action tiles: **Take Out Stock (-)**, **Add / Put Back Stock (+)**, **Find Where Something Is**, and **Shopping List** (with live low-stock badge).
  - One-tap `-1` / `+1` category-filtered item cards displaying exact nested location paths and photos.
  - Live low-stock alert banner summarizing items running low before heading into town.
- **Full Manager Mode:**
  - **Optional Employee Setup PIN** to guard switching from Simple Mode into Manager/Setup views.
  - **Executive Dashboard:** KPI summary cards (Tracked Items & total units, Low / Out of Stock count, Estimated Inventory Value, Paired Android Devices & Sync Server status), one-click **Needs Attention — Low Stock** restock queue, category distribution progress bars, and real-time PC + Mobile activity feed.
  - **Inventory Catalog:** Toggle between **Table View** and **Card Grid View**; filter by search query, category, storage location, or stock status (*All*, *Low Stock*, *Out of Stock*); inline `-` / `+` stock steppers.
  - **Item Modal:** Add/edit items with photo upload, auto-generated SKU, barcode/QR code, category, primary location + **multi-location quantity breakdown**, unit of measure, low-stock alert threshold, unit cost, industry-specific custom fields, primary supplier, multiple **Local Store & Online Purchase Sources**, and freeform notes.

---

## 3. Nested Storage Locations & Printable QR Labels

- **Unlimited Nested Storage Tree:** Organize inventory into parent-child hierarchies (e.g., `Main Shop / Barn → Red Rolling Toolbox → Top Drawer (Sockets & Ratchets)`).
- **Auto-Generated Location Codes:** Every building, shelf, drawer, or bin receives a unique scannable code (e.g., `LOC-BIN-BOLTS`) with live item counts.
- **Printable QR Shelf & Bin Label Studio:**
  - Switch between **Item Labels** and **Storage Location Labels**.
  - Select All / Clear Selection or cherry-pick individual labels.
  - Clean live print preview formatted for sticker sheets and direct browser/OS printing.

---

## 4. Reorder Shopping List, Suppliers & Activity Audit Log

- **Automated Reorder & Shopping List:**
  - Automatically surfaces every item at or below its `minQuantity` threshold, sorted by supplier.
  - Calculates suggested restock quantities (`2× min − on hand`) and total estimated order cost.
  - Displays configured **Local Purchase Options** (store name, address, phone, account notes) and clickable **Online Purchase URLs** opened safely in the system browser.
  - One-click **Restock** button and print-ready shopping list formatting.
- **Full Activity Audit Log:**
  - Records every stock adjustment, item creation, edit, restock, and mobile sync event with timestamps, quantity deltas, reasons, and originating device (PC Desktop vs. specific paired Android phone).

---

## 5. CSV Import/Export & Local SQLite Persistence

- **Embedded Zero-Config SQLite (`sql.js`):** All business profiles, categories, nested locations, multi-location stock records, custom fields, paired devices, and activity logs persist locally to `omnistock.db` with local photo storage in `uploads/`.
- **Full-Fidelity CSV Export:** Exports all items including hierarchical location paths, multi-location breakdowns, local/online purchase sources, and all custom industry fields with proper RFC-4180 escaping.
- **CSV Import:** Bulk-import spreadsheets directly into OmniStock with automatic category/location resolution and custom field mapping.

---

## 6. Local Wi-Fi Sync Server & Real-Time Events

- **Embedded Express LAN Sync Server (Default Port `47821`):**
  - Automatically detects physical LAN IPv4 addresses (filtering out virtual Docker/WSL/Hyper-V/VMware adapters).
  - Generates a **Scan-to-Pair QR Code** plus a **6-digit rotating pairing code** for manual entry.
  - Issues per-device Bearer tokens with device listing and one-click revocation.
  - **Server-Sent Events (`/api/events`):** Pushes real-time stock changes and pairing events straight to the PC desktop UI without manual page refreshes.
  - **Idempotent Delta Sync Engine:** Applies queued mobile deltas safely so concurrent edits on the PC and multiple phones never overwrite each other's stock counts.

---

## 7. Native Android Companion App (Kotlin + Jetpack Compose)

- **Scan-to-Pair & Manual LAN Pairing:**
  - Pair in seconds by scanning the PC's QR code with the phone camera or typing the PC IP address and 6-digit code.
  - Supports multi-host fallback across multiple PC network interfaces.
- **100% Offline-First Operation:**
  - Mirrors the entire business profile, categories, nested locations, and inventory into a local Android SQLite database (`OmniStockLocalDb`).
  - Works in barns, fields, basements, and job sites with zero Wi-Fi or cellular signal.
  - Queues stock adjustments, item creations, renames, and captured part photos locally and syncs automatically when back on shop Wi-Fi (or on demand via the **Sync** banner).
- **CameraX + Google ML Kit Barcode & QR Scanner:**
  - Scan product barcodes (`UPC`, `EAN`, `Code 128`, etc.) or printed OmniStock QR stickers to open the item immediately.
  - Scan a printed **Bin / Drawer QR Label** to filter and view every item stored in that exact location.
- **Field-Ready Item Detail & Stock Adjustments:**
  - Quick-adjust stock (`-1`, `-5`, `-10`, `+1`, `+5`, `+10`, or custom amount) per storage location.
  - Snap and attach high-resolution part photos directly from the phone camera (via `FileProvider`), automatically uploaded to the PC on next sync.
  - Rename items, change categories, add brand-new items from the field, view custom industry fields, dial local suppliers, or open online reorder links directly from the phone.
  - Dedicated **Reorder / Shopping List** screen on mobile for taking into town.

---

## 8. BTG Licensing, Security & Auto-Updates

- **BTG Ed25519 Hardware-Bound Licensing (`btg-omnistock`):**
  - Hardware fingerprint (HWID) binding via Windows MachineGuid, HardwareConfig, baseboard, and CPU identifiers.
  - Online activation/deactivation via `https://license.beardedtechnicalgroup.ca/api/activate` and `/api/deactivate`.
  - Offline cryptographic verification using an embedded sharded/masked Ed25519 public key with offline lease tracking.
- **Automated IIS Software Updates:**
  - Integrated `electron-updater` checking `https://beardedtechnicalgroup.ca/downloads/OmniStock/` for new signed NSIS releases with live download progress and one-click restart-to-install in **Business Setup**.
