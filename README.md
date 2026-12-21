[README.md](https://github.com/user-attachments/files/36627435/README.md)
# TN MEDI CONNECT

**Every Medicine. Every Pharmacy. Every Citizen. Connected.**

> **Disclaimer:** TN MEDI CONNECT is an independent educational prototype. It is **not** a Government of India or Government of Tamil Nadu service. Demo inventory, search statistics, and AI demand predictions use fictional sample data. Hospital phone numbers come from published lists (Dr. M.G.R. Medical University 2026–27 & Tamil Nadu Tourism medical travel brochure) and were not test-called. Always consult a qualified pharmacist or doctor for medicine decisions.
>
> **In an emergency:** Call **108** (Ambulance), **104** (Tamil Nadu Health Helpline), or **112** (National Emergency).

---

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Quick Start (Website)](#quick-start-website)
4. [Demo Accounts & Roles](#demo-accounts--roles)
5. [Website Features (A to Z)](#website-features-a-to-z)
   - [Login Gate](#1-login-gate)
   - [Home (`#/`)](#2-home-)
   - [Citizen Portal (`#/citizen`)](#3-citizen-portal-citizen)
   - [Pharmacy Portal (`#/pharmacy`)](#4-pharmacy-portal-pharmacy)
   - [Hospital Portal (`#/hospital`)](#5-hospital-portal-hospital)
   - [Administration Portal (`#/admin`)](#6-administration-portal-admin)
   - [AI Analytics (`#/ai`)](#7-ai-analytics-ai)
   - [Map (`#/map`)](#8-map-map)
   - [Contact & Support (`#/contact`)](#9-contact--support-contact)
   - [Admin User Logs & Password Manager (`#/logs`)](#10-admin-user-logs--password-manager-logs)
6. [Data, Deduplication & Browser Storage](#data-deduplication--browser-storage)
7. [Adding New Hospitals & Pharmacies](#adding-new-hospitals--pharmacies)
8. [Mobile App & Backend (`mobile-app/`)](#mobile-app--backend-mobile-app)
9. [Before a Public Launch](#before-a-public-launch)

---

## Overview

TN MEDI CONNECT is a healthcare supply-visibility and pharmacy/hospital directory platform built for Tamil Nadu (with multi-state demo support). It includes:

- **Main Web Application (`website/index.html`)** — A zero-build, single-file SPA featuring role-based portals for Citizens, Pharmacies, Hospitals, and Administrators.
- **59 Tamil Nadu Hospitals** — 37 Government Medical Colleges & Hospitals + 22 Major Private & Trust Hospitals, searchable by name, address, speciality, district, and category.
- **17 Pharmacy Entries + 5 Low-Cost / Retail Networks** — Including 10 Chennai pharmacy listings and 5 statewide pharmacy networks (*Mudhalvar Marundhagam*, *Jan Aushadhi / Makkal Marunthagam*, *Amma Marunthagam*, *Apollo Pharmacy*, *MedPlus*).
- **38 Tamil Nadu Districts** — District headquarters, revenue divisions, and taluk directories.
- **Bilingual & Theme Support** — Instant **English / தமிழ் (Tamil)** toggle and automatic/manual **Light / Dark** theme switching.
- **Mobile PWA + FastAPI Backend (`mobile-app/`)** — Installable mobile web app backed by FastAPI + Supabase (PostgreSQL) or local SQLite for testing, plus a standalone preview in `mobile-app-preview/`.

---

## Project Structure

```text
tn-medi-connect-project/
├── package.json                  # Defines `npm run dev` script
├── dev-server.mjs                # Zero-dependency Node.js local static dev server (port 5173)
├── README.md                     # Project documentation
├── website/
│   └── index.html                # Full single-file web application (HTML + CSS + JS)
├── docs/
│   ├── WEBSITE_DEMO_LOGINS.txt   # Demo credentials for all 4 roles
│   └── NEW_PLACES_EXAMPLE.pdf    # Printable template & code schema for adding new places
├── mobile-app-preview/
│   └── index.html                # No-server preview of the mobile app UI
└── mobile-app/
    ├── README.md                 # Setup, Supabase & deployment guide for the mobile backend
    └── backend/
        ├── main.py               # FastAPI server (/api/register, /login, /logout, /me, /me/state, /api/health)
        ├── auth_core.py          # scrypt password hashing, signed session cookies, rate limiting
        ├── supabase_schema.sql   # PostgreSQL schema + Row-Level Security setup
        ├── requirements.txt      # fastapi, uvicorn[standard], psycopg[binary]
        ├── Dockerfile            # Container deployment config
        ├── tests/
        │   └── test_core.py      # 8 core auth tests (standard library only)
        └── static/               # Installable PWA (index.html, manifest.webmanifest, sw.js, icons)
```

---

## Quick Start (Website)

### Prerequisites
- **Node.js** (tested with Node v26 / npm 11; any modern Node 18+ with ESM works)
- No `npm install` is required — `dev-server.mjs` uses only Node's built-in `node:http`, `node:fs`, and `node:path` modules.

### Run Locally

1. Clone or extract the repository and move into the project folder:
   ```bash
   cd tn-medi-connect-project
   ```
2. Start the dev server:
   - **Command Prompt / macOS / Linux:**
     ```bash
     npm run dev
     ```
   - **Windows PowerShell** (if script execution policy blocks `npm.ps1`):
     ```powershell
     npm.cmd run dev
     ```
   - Or run directly with Node:
     ```bash
     node dev-server.mjs
     ```
3. Open in your browser:
   - **Main Website:** `http://localhost:5173/`
   - **Mobile App Preview:** `http://localhost:5173/mobile-app-preview/`
   - You can also change the port via `PORT=3000 node dev-server.mjs` (or open `website/index.html` directly in a browser).

---

## Demo Accounts & Roles

All four built-in demo accounts use the default password **`Demo@1234`** (also listed in `docs/WEBSITE_DEMO_LOGINS.txt`):

| Role | Email | Default Password |
|---|---|---|
| **Citizen** | `citizen@demo.test` | `Demo@1234` |
| **Pharmacy** | `pharmacy@demo.test` | `Demo@1234` |
| **Hospital** | `hospital@demo.test` | `Demo@1234` |
| **Administrator** | `admin@demo.test` | `Demo@1234` |

- You can also sign up as a new citizen from the **New citizen? Create an account** section on the login gate.
- Administrators can view and change any user's password in `#/logs` → **Log-in** (and reset demo passwords back to `Demo@1234` anytime).

---

## Website Features (A to Z)

### 1. Login Gate
- Split-panel sign-in view displaying live network counts (`59` TN Hospitals, `10` Chennai Pharmacies, `38` TN Districts, `5` Pharmacy Networks).
- Email & password login with a **Show / Hide** password toggle.
- 1-click quick demo login buttons (**Citizen**, **Pharmacy**, **Hospital**, **Administrator**).
- Self-registration form for new Citizen accounts (validates full name, email format, and 8+ character password).

### 2. Home (`#/`)
- **Medicine Search Card:** Search by medicine name (with live autocomplete suggestions from 200+ medicine names in `CAT`), category (`Tablets`, `Injections`, `Syrups`, `Blood pressure medicines`, `Heart medicines`, `Fever medicines`, `Ointments and creams`, `Eye and ear drops`), and state (`Tamil Nadu`, `Kerala`, `Karnataka`, `Andhra Pradesh`).
- **Quick-Search Chips:** Instant 1-click search for `Paracetamol`, `Amoxicillin`, `Metformin`, `Amlodipine`, `Cetirizine`, and `ORS Sachet`.
- **National Snapshot:** Live stat cards for demo pharmacies, Tamil Nadu hospitals, demo medicines, and verified in-stock listings.
- **Live Network Pulse:** Table summarizing tracked medicines, batch counts, and availability status.

### 3. Citizen Portal (`#/citizen`)
- **Dashboard Metrics:** Saved pharmacies, search count, active medicine alerts, and hospitals in your selected district.
- **Patient Profile (Private):** Optional personal and hospital-visit details stored only in page memory (never exposed to administrators or user logs), with edit and delete controls.
- **Medicine Finder & Category Browser:** Search and save pharmacies from results.
- **Pharmacies & Hospitals Near You:** District selector across all 38 Tamil Nadu districts showing both pharmacies and hospitals in that district with phone links and Google Maps links, plus optional browser geolocation distance estimates.
- **Medicine Availability Alerts & Search History:** Set alerts for specific medicines and replay or clear recent searches.

### 4. Pharmacy Portal (`#/pharmacy`)
- **Inventory Metrics:** Total batches, available listings, low stock alerts, and expiry alerts.
- **Batch Management:**
  - Filter inventory by category tabs (`All`, `Tablets`, `Injections`, etc.), text search (`Filter inventory`), and status (`Available`, `Low stock`, `Expiring soon`, `Expired`, `Out of stock`).
  - Update batch quantities or manually override stock status (expired batches cannot be marked available).
  - **Export Inventory CSV** (`tn-medi-connect-pharmacy-inventory.csv`).
- **Add / Update Batch Form:** Select from 200+ medicines, auto-fill from **Commonly stocked medicines (30)** chips or the **Common conditions and medicines** stock reference table.
- **Chennai Pharmacies Directory (10):** Filterable by area, name, or PIN code, with Google Maps links.
- **Tamil Nadu Pharmacy Networks & Low-Cost Outlets (5):** *Mudhalvar Marundhagam*, *Jan Aushadhi (Makkal Marunthagam)*, *Amma Marunthagam*, *Apollo Pharmacy*, and *MedPlus*.

### 5. Hospital Portal (`#/hospital`)
- **Emergency Quick Actions:** Direct call buttons for **108** (Ambulance) and **104** (Health Helpline).
- **Hospital Metrics:** `59` hospitals listed, `37` government medical colleges, `22` private/trust hospitals, and `33` districts covered.
- **Department Stock Monitor:** Track department-level stock (`Emergency`, `Paediatrics`, `Cardiology`, `General Ward`) and trigger **Request transfer** actions for shortage-risk items.
- **Tamil Nadu Hospitals Directory (59):** Search by hospital name, address, or speciality; filter by **Quick district chips**, District dropdown, or Category (`Government Medical College` / `Private / Trust`); open any hospital in Google Maps.

### 6. Administration Portal (`#/admin`)
- **Supply Oversight:** View aggregated district supply health (`National`, `State`, `District`, `Institution` scopes) showing pharmacy counts, hospital counts, available listings, low/out counts, and calculated shortage risk (`Low`, `Medium`, `High`).
- **District Search & CSV Export:** Filter the supply table and export `tn-medi-connect-supply-report.csv`.
- **Verification Approvals:** Approve or reject pending pharmacy verification requests (`PEND`).
- **Shortcut to User Logs:** Direct button to open `#/logs` when signed in as Administrator.

### 7. AI Analytics (`#/ai`)
- **Demand Forecast Chart:** Custom SVG chart comparing sample actual demand vs. simulated predictions across **Daily**, **Weekly**, and **Monthly** views, complete with gridlines, axis ticks, gradient area fill, and hover tooltips on data points.
- **Risk & Recommendations:** High-demand medicines, shortage-risk report, expiry wastage alert (`Amlodipine 5 mg` batch `AL-12`), and a **Simulated supply recommendations** table.

### 8. Map (`#/map`)
- **Pharmacy & Hospital Map:** Embedded Google Map view with state/UT selector (`Tamil Nadu`, `Kerala`, `Karnataka`, `Andhra Pradesh`, plus all other Indian states and UTs).
- **PIN Code & Geolocation Lookup:** Filter pharmacies by 6-digit PIN code prefix or center Google Maps near your current browser coordinates.
- **Interactive Directory Tables:** Click any pharmacy or hospital row in the map tables to focus it on the embedded Google Map.

### 9. Contact & Support (`#/contact`)
- **Topic Quick-Select Chips:** `Pharmacy / Hospital Onboarding`, `Report Incorrect Listing`, `Medicine Availability Issue`, `Technical Feedback`, `General Inquiry`.
- **Support Form:** Pre-fills signed-in user name & email, validates optional 10-digit Indian mobile numbers, includes all 38 TN districts, priority selector (`Normal` / `Urgent`), and a 500-character message textarea with live counter.
- **Ticket Confirmation & History:** Generates demo ticket IDs (e.g., `TMC-1001`) and displays submitted tickets in **Sent messages** (`localStorage`).
- **Emergency & Health Helplines + Onboarding Guide + Quick FAQ:** Quick-call buttons for `108`, `104`, `112`, `040 6700 6700`, and *Mudhalvar Marundhagam*.

### 10. Admin User Logs & Password Manager (`#/logs`)
> **Access Control:** The **Logs** link in the top navigation bar is visible **only when signed in as Administrator**. Direct visits to `#/logs` by other roles display an access-restricted notice.

- **User Logs Tab:**
  - Live summary stats: total users, active sessions, total sign-ins, and logged events.
  - **Website Users Table:** Lists every demo and newly registered account with role badge, account type (`Demo` / `Registered`), current status (`Active` / `Signed out`), sign-in count, action count, last visited page, and last seen timestamp — filterable by search, role, and status.
  - **Activity Log Table:** Tracks sign-ins, registrations, page visits, medicine searches, saved pharmacies, stock updates, transfer requests, admin approvals/rejections, contact messages, password changes, and sign-outs, with search, role filter, **Export CSV** (`tn-medi-connect-user-logs.csv`), and **Clear log**.
- **Log-in Tab (Account & Password Management):**
  - Lists all accounts (`ACCTS`) with search and role filters.
  - Passwords are masked (`••••••••`) by default with per-row **Show / Hide** buttons and a **Show all passwords** toggle.
  - Administrators can set a new 8+ character password for any user (**Update**) or restore defaults via **Reset demo passwords**.

---

## Data, Deduplication & Browser Storage

- **Deduplication (`normPlace`, `addUnique`):** Prevents adding duplicate pharmacy or hospital records with the same normalized name and district.
- **Browser `localStorage` Keys:**
  - `tnmc_user_logs_v1` — User activity summary map and last 300 event logs.
  - `tnmc_demo_accts_v1` — Demo/registered account credentials and admin password updates.
  - `tnmc_contact_msgs_v1` — Submitted Contact & Support messages (last 30).
- **Privacy boundary:** Citizen patient profile medical fields (`profCard`) are kept strictly in runtime memory and are never written to `localStorage` or user logs.

---

## Adding New Hospitals & Pharmacies

See [`docs/NEW_PLACES_EXAMPLE.pdf`](docs/NEW_PLACES_EXAMPLE.pdf) for the fill-in table, printable blank form, and ready-to-paste `PH` / `HOSP` schemas.

In `website/index.html`, new local pharmacy entries go into `PH` (with `addr` set so they appear in search, map, and directory views), and new hospital entries go into the `addUnique(HOSP, ...)` list using valid `DIST['Tamil Nadu']` district names (for example, `Kanniyakumari` and `Viluppuram`). `addUnique` automatically skips any entry with a duplicate normalized name and district.

---

## Mobile App & Backend (`mobile-app/`)

The `mobile-app/` directory contains an installable Progressive Web App (PWA) and a Python FastAPI sign-in server:

- **API Endpoints (`mobile-app/backend/main.py`):** `/api/register`, `/login`, `/logout`, `/me`, `/me/state`, `DELETE /me`, and `/api/health`.
- **Security (`mobile-app/backend/auth_core.py`):** `scrypt` password hashing, signed HTTP-only session cookies, and rate limiting.
- **Database:** Uses Supabase PostgreSQL via `DATABASE_URL` (`mobile-app/backend/supabase_schema.sql`) or falls back to local SQLite for quick testing.
- **Tests:** Run `python3 backend/tests/test_core.py` inside `mobile-app/` (8 unit tests using only Python's standard library).

See [`mobile-app/README.md`](mobile-app/README.md) for full Supabase and Docker deployment instructions.

---

## Before a Public Launch

1. Replace every `[bracketed placeholder]` in the Privacy Policy and Terms inside `mobile-app/backend/static/index.html` and have them reviewed by a legal professional.
2. Confirm all pharmacy and hospital addresses, phone numbers, and verification statuses directly with their owners/administrators.
3. Connect the website panels (`website/index.html`) to a real backend database with server-side authentication, email verification, and role authorization before storing real user or inventory data.
