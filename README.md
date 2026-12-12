# IHCT-Time-Tracking

# TimeSync for ServiceNow (AV Classroom Support & Integration)

A standalone, zero-dependency time tracking web application built for Audiovisual (AV) classroom support and integration teams. It runs locally on a Windows PC or as a hosted web app across phones, work computers, and home computers, with built-in ServiceNow REST API synchronization and multi-sheet Excel exports.

---

## Features

- **Single-File Architecture:** Self-contained HTML, CSS, and vanilla JavaScript (`servicenow-time-tracker.html`). No Node.js, build steps, or backend servers required.
- **Live Stopwatch & Manual Entry:**
  - Persistent `localStorage` timer (`HH:MM:SS` and decimal hours) that survives accidental browser refreshes.
  - Quick manual entry accepting both decimal hours (e.g., `1.5`) and `HH:MM` format (e.g., `01:30`).
- **AV Classroom Support & Integration Categories:** Pre-configured with 9 industry-specific work categories and an in-app category manager to add, remove, or reset custom categories:
  - `Classroom Support / Break-Fix`
  - `AV System Integration & Install`
  - `Preventive Maintenance & Room Checks`
  - `DSP / Control System Programming`
  - `Equipment Repair & RMA`
  - `Live Event & Lecture Capture Support`
  - `System Design & Site Surveys`
  - `Inventory & Asset Management`
  - `Documentation, Training & Admin`
- **Room & Building Tracking:** Optional location field (e.g., `SCI-204`, `Lecture Hall A`) with autocomplete based on previously logged spaces.
- **Multi-Sheet Excel & CSV Exports:**
  - **Excel (`.xlsx`):** Generates `AV_Time_Logs_YYYY-MM-DD.xlsx` with three formatted worksheets: **Time Entries**, **Summary by Category**, and **Summary by Technician** (includes an automatic offline `.xls` fallback when working without internet access).
  - **CSV (`.csv`):** Formatted for ServiceNow Import Sets.
  - **JSON Backup/Restore:** Export or import raw log backups between devices.
- **ServiceNow REST API Integration:**
  - Supports `task_time_worked`, `time_card`, or custom target tables.
  - Supports **Basic Auth** and **OAuth Bearer Token** authentication.
  - Includes a live **Test Connection** tool, a **REST Payload Inspector**, bulk sync controls, and a **Demo Simulation Mode** for testing without live credentials.

---

## Quick Start

### Option A: Run Locally on a Windows PC
1. Download or save `servicenow-time-tracker.html` anywhere on your computer (or click **Download App (.html)** in the top-right header).
2. Double-click the file to open it in Microsoft Edge, Google Chrome, or Firefox.
3. Bookmark the page for daily access. All logs and settings are saved automatically in your browser's `localStorage`.

### Option B: Host for Multi-Device Team Access (Phones, Work PCs & Home PCs)
1. Rename `servicenow-time-tracker.html` to `index.html`.
2. Deploy the single file to a static web host:
   - **Cloudflare Pages / Netlify / GitHub Pages:** Drag and drop the folder containing `index.html` to get an instant HTTPS URL. *(Recommended: enable **Cloudflare Access** in front of the URL to require work email login/SSO.)*
   - **Inside ServiceNow (Enterprise):** Have a ServiceNow administrator paste the code into a **UI Page** (`System UI > UI Pages`) or **Service Portal Widget** so technicians authenticate via existing institutional SSO with zero CORS configuration.
   - **Internal Web Server (IIS / Apache):** Place `index.html` on an internal department server (off-campus phones and home PCs will typically require VPN access).
3. **Install on Mobile Devices:** Open the hosted URL on iOS Safari (**Share > Add to Home Screen**) or Android Chrome (**Menu > Install / Add to Home Screen**) to run it full-screen like a native mobile app between classroom calls.

---

## ServiceNow API Setup

1. Open the **ServiceNow API Settings** tab inside the app.
2. Enter your **ServiceNow Instance URL** (e.g., `https://yourorganization.service-now.com`).
3. Select your **Target Table** (`task_time_worked` for incident/task time entries, `time_card` for weekly time sheets, or a custom table).
4. Enter your **Authentication** credentials (`Basic Auth` username/password or `OAuth Bearer Token`) and default **ServiceNow User ID / Sys ID**.
5. Click **Test Connection** to verify connectivity.

### CORS Configuration (Required for External Hosting)
If you host the app outside of ServiceNow (local file, Cloudflare Pages, Netlify, or internal IIS/Apache), a ServiceNow administrator must allow cross-origin requests from your app's origin:
1. In ServiceNow, navigate to **System Web Services > REST > CORS Rules**.
2. Click **New** and configure:
   - **Name:** `AV TimeSync Web App`
   - **REST API:** `Table API (now/table)`
   - **Domain:** Your exact hosted URL (e.g., `https://av-team-tracker.pages.dev`) or `*` for local file testing.
   - **HTTP Methods:** `GET`, `POST`
3. Submit the rule and re-run **Test Connection** in the app.

### Default Field Mapping
When syncing entries via the ServiceNow Table API, the app sends the following JSON structure (customizable in the source script if your instance uses different custom field names):

| App Field | ServiceNow Field | Example Value |
| :--- | :--- | :--- |
| Task / Ticket Number | `task` | `INC0010422` |
| Duration | `time_worked` | `01:30:00` |
| Work Category | `u_work_category` | `Classroom Support / Break-Fix` |
| Room / Building | `u_room_location` | `SCI-204` |
| Technician | `user` | `jsmith` or `<user_sys_id>` |
| Work Date | `work_date` | `2026-12-12` |
| Notes & Metadata | `comments` | `[Classroom Support / Break-Fix] [Room: SCI-204] Replaced faulty HDMI matrix switcher` |

---

## Data Storage & Security Notes

- **Per-Browser Storage:** Time entries and settings are stored locally in the active browser's `localStorage`. Entries logged on a technician's phone will not appear on their desktop browser until synced to ServiceNow or transferred via JSON backup.
- **Shared Lab / Classroom Computers:** Avoid saving ServiceNow API passwords or tokens in the **Settings** tab on shared workstations, as `localStorage` remains accessible to anyone using that browser profile until browser site data is cleared.
- **Regular Backups:** Before clearing browser cache/history on a workstation, export pending entries to Excel (`.xlsx`) or JSON backup from the **Team Logs & Export** tab.
