# Regen Service Report

Inverter service report app for Regen Renewables (Pvt) Ltd. Fill the service checklist on site, read the inverter nameplate from a photo, add photos and signatures, and create the A4 PDF report.

## Files (keep them all in the top level of the repository, no folders)

| File | Purpose |
|---|---|
| index.html | The app |
| sw.js | Offline support (only manages this app's own storage) |
| manifest.webmanifest | Install settings (name, icon) |
| icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon-32.png | App icons (home screen, Android adaptive icon, iPhone, browser tab) |

## Publish on GitHub Pages

1. Create a new repository, for example `Service-Report` (use a new repository, not one that already hosts another app).
2. Upload all files from the zip to the top level of the repository.
3. Settings → Pages → Deploy from branch → `main` / root.
4. Open `https://<your-account>.github.io/Service-Report/` and use "Install app" / "Add to Home screen".

## Nameplate reading

- **On-device (default):** text recognition runs in the browser. It downloads about 10 MB the first time, then works offline. It needs a sharp, well-lit photo taken straight on; frame just the plate.
- **Claude (optional):** add an Anthropic API key under *Nameplate reading settings* on the Reports screen. Claude reads plates with glare, angles and small print far better. The key is stored only in that browser.
- The barcode on the plate is also read for the serial number where the phone supports it.

Values are always shown for checking before they are added to the report.

## Report tabs

Site (plant, customer, contact) · **System** (whole-site visual inspections with grid voltages L1-N, L2-N, L3-N and N-E, service actions Yes / No / N/A, comments, next service date) · Inverters (nameplate, checklist, strings, faults) · Energy · Photos · Sign-off. The System checks print on their own page as "Service & System Summary".

## Customers and Dashboard

The start screen has **Customers** (the service contract list: search, filters, edit, add, service history, Excel and PDF downloads) and **Dashboard** (overdue and due services, contracts ending, reports not sent, services planned by month, phone notifications). Both read and write Regen's Google Sheet through its Apps Script server. Server setup is in SETUP.md, which comes with the server files and is not part of this repository. A service report linked to a customer adds the visit to the sheet automatically when its PDF is created.

## Backup, restore and sharing

- **Backup tab** (on the start screen): *Download full backup* saves every report on the phone in one file; *Share full backup* sends it to WhatsApp, Drive, email and so on. Reports live only in that phone's browser, so keep a recent full backup.
- **Restore from backup** opens a full backup or a single-report backup, including files received on WhatsApp (any file name). Missing reports are added; a report already on the phone is replaced only by a newer copy. Nothing is deleted.
- **Share** button (next to *Create PDF*) opens the phone's share sheet with the PDF report for WhatsApp, email, etc. Each report's Sign-off tab also has *Share backup*.
- Shared backups are sent as `.txt`, because WhatsApp does not accept `.json`; restore reads the contents, not the file name.

## Updating

When you change `index.html`, also change the version number in the `const CACHE` line near the top of `sw.js` (for example `'1.0.0'` → `'1.0.1'`) so phones pick up the new version.
