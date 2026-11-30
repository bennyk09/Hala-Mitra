# HALA-MITRA

**HALA-MITRA** is a mobile-first Progressive Web App (PWA) for hourly agricultural machinery rental, connecting farmers directly with machinery owners and Custom Hiring Centres (CHCs).

## Features

- **Unified Farmer & Vendor Portal (`index.html`):** Single-page web and installable mobile app with role-based workspaces.
- **Farmer Marketplace:** Filter equipment by agricultural operation (Ploughing, Rotavation, Harvesting, Spraying, Seeding), search by village or mandal, calculate hourly rental estimates in real time, save favourites, and track booking status.
- **Vendor Fleet Workspace:** Publish agricultural machinery with hourly rates, toggle live/paused availability, and accept or reject incoming booking requests.
- **Bilingual Support:** Instant English and Telugu (`తెలుగు`) interface toggle.
- **Offline App-Shell Resilience:** Service worker caching (`sw.js`) and installable home-screen manifest (`manifest.json`) for Android and iOS devices.

## Public Repository Structure

```text
hala-mitra/
├── index.html              # Unified Farmer & Vendor web/mobile application
├── firebase-config.js      # Client Firebase SDK initialization
├── manifest.json           # PWA manifest for mobile installation
├── sw.js                   # Service worker for offline app shell
├── icon.svg                # Application icon
├── 404.html                # GitHub Pages SPA fallback redirect
├── firestore.rules         # Cloud Firestore access control rules
├── robots.txt              # Search crawler directives
├── .env.example            # Environment variable template
├── README.md               # Project documentation
├── SECURITY.md             # Security and data privacy architecture
└── LICENSE                 # MIT License