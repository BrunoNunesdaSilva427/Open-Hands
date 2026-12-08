# Open Hands

**Free, privacy-first management for NGOs, churches and cultural groups. It runs entirely in the browser, with no server and no account.**

Open Hands is a single-page web app built with plain HTML, CSS and JavaScript. Each organization registers with its own password and manages only its own data. The data is encrypted in the browser, so nothing is ever sent to a server.

**Live demo:** https://brunonunesdasilva427.github.io/Open-Hands/

## Who it is for

Open Hands adapts its labels and modules to the type of organization you choose at registration.

| Type | Focus |
| --- | --- |
| **NGO** | Families assisted, donations, deliveries, stock, volunteers and an events agenda |
| **Catholic church** | Everything in the NGO profile, plus members, tithes and offerings, Mass intentions, sacraments register, groups and pastorals, and assets |
| **Evangelical church** | Everything in the NGO profile, plus members, tithes and offerings, prayer requests, baptisms and weddings register, ministries, and assets |
| **Cultural group, venue or organization** | Cultural programming, artists, collections, workshops, audience and tickets, space bookings, finances, projects and grants |

## Features

### Shared by all organization types
- Multi-organization: several organizations can live in the same browser, each isolated and protected by its own password.
- Agenda with status tracking (scheduled, done, cancelled), team assignment, a "next appointments" panel and a ready-to-share text for each event.
- Volunteers register, with labels that change to fit the organization type.
- Date-range reports ready to print, with CSV export.
- Encrypted backup and restore, per organization or for all organizations at once, with a reminder when the last backup is more than 15 days old.
- Password change and organization deletion.

### NGOs and churches
- Registration of assisted families with a duplicate warning, priority level, history and inactivation.
- Items, donations (with expiry dates and receipts) and deliveries.
- Automatic stock balance, minimum-stock alerts, expiry alerts, and blocking of deliveries that exceed the available stock.
- Warning when a family has already received a delivery in the same month.
- Dashboard with indicator tiles, top donors, and a donations vs. deliveries chart.
- Church modules: members with a birthdays panel, tithes and offerings with receipts and a monthly balance, intentions or prayer requests linked to services, sacraments register, groups and pastorals, and assets.

### Cultural groups and venues
- **Cultural programming:** capacity, entry type (free, paid, voluntary contribution, registration required), ticket price and age rating. It warns about a clash of venue, date and time.
- **Artists and members:** artistic discipline, group and consent for the use of image in promotion.
- **Collection:** works and objects with an automatic registry number, conservation state and status (in collection, exhibited, on loan, in restoration).
- **Workshops and enrolments:** seat control, a required guardian for minors and a duplicate warning.
- **Audience and tickets:** full, half-price, free and complimentary tickets, with the price calculated automatically and a venue capacity limit.
- **Space bookings:** overlapping bookings for the same space are rejected.
- **Finances:** sponsorships, grants, craft sales, space rental, fees, artist payments and production costs, with receipts for income.
- **Projects and grants:** status tracking and an alert when a submission deadline is near.
- **Promotion tools:** a share-ready text for WhatsApp and a printable poster for each event.
- **Dashboard and report:** venue occupancy, deadlines, upcoming bookings, monthly finances, audience per month, and an accountability report with CSV export.

## Privacy and security

- **Local storage only.** Data lives in the browser's `localStorage`. There is no backend, database or analytics.
- **Encryption.** Each organization's data is encrypted with AES-256-GCM. The key is derived from the organization's password with PBKDF2 (SHA-256, 250,000 iterations) and a random salt, using the browser's Web Crypto API.
- **No password recovery.** The password is never stored. If it is lost, the data cannot be recovered, so regular backups matter.
- **LGPD-oriented design.** Registration forms require explicit consent. Personal records can be anonymized. The app avoids sensitive data, so it does not ask for the religion or beliefs of the people assisted. Only the minimum data needed should be recorded.
- **Safe imports and exports.** Backup files are validated before import, all rendered content is escaped, and CSV cells that start with formula characters are neutralized.

## Getting started

Open Hands is a static page, so there is nothing to install or build.

1. Clone the repository or download `index.html`.
2. Open `index.html` in any modern browser, or publish it with GitHub Pages.
3. Choose **Register organization**, pick the type, and set a password of at least 6 characters.
4. Enter the organization and start registering data.
5. Export a backup regularly from **Settings**.

### Publishing with GitHub Pages

1. Push `index.html` to the root of the repository.
2. In **Settings → Pages**, select the `main` branch and the `/ (root)` folder.
3. The app is served at `https://<user>.github.io/<repository>/`.

## Tech stack

- HTML5, CSS3 and vanilla JavaScript, in a single file with no dependencies and no build step
- Web Crypto API (`SubtleCrypto`) for AES-GCM and PBKDF2
- `localStorage` for persistence
- Inline SVG for charts
- Responsive layout with a Metro UI visual style, keyboard focus states and reduced-motion support

## Browser support

Any current browser with Web Crypto and `<dialog>` support: Chrome, Edge, Firefox, Safari and their mobile versions. The Web Crypto API requires a secure context (HTTPS or `localhost`), which GitHub Pages provides.

## Known limitations

- Data is stored per browser and per device. There is no synchronization between devices, so backups are the way to move or share data.
- Each organization has a single password and no separate user roles.
- CSV exports and printed reports are not encrypted. Handle them with care.
- CSV export from each list includes all records and ignores the current search and date filter.
- Anonymizing an assisted family keeps the delivery history, including the "received by" field.
- Priority levels for assisted families are recorded but do not reorder the list or raise alerts.

## Roadmap

- Online database with multi-device synchronization
- Access profiles for different users
- Offline use as a Progressive Web App
- Filtered CSV exports and encrypted exports

## Author

Created by **Bruno Nunes da Silva**.
