<p align="center">
  <img src="assets/logo.png" alt="PulseHub logo" width="88" height="88" />
</p>

# RoomOps Checklists

**Open-Source Standards by [PulseHub](https://www.yourpulse.io)**

A free, interactive **HMO, Hostel & Student Housing Move-In & Operations Checklist** for property managers, dormitory operators, and co-living landlords. Check off tasks, filter by property type, and print or export a clean resident onboarding checklist — no sign-up, no backend, no tracking.

🔗 **Live site:** https://yourpulse-io.github.io/pulse-free-tools/
🚀 **Automate it:** [PulseHub](https://www.yourpulse.io) — accommodation management software that turns manual checklists into automated workflows. 14-day free trial, no card required.

---

## What it does

- ✅ **Interactive checklist** across four operational phases (pre-arrival → monthly operations)
- 🏠 **Filter by property type** — All Properties, HMO / Shared House, Student Housing / Dormitory, Hostel / Co-Living
- 📊 **Live progress bar** showing % completed
- 💾 **Auto-save** — progress is stored in your browser's `localStorage` (survives refreshes, stays on your device)
- 🖨️ **Print / Save as PDF** with a clean, print-optimized stylesheet
- 🔄 **One-click reset**

## The checklist

1. **Phase 1 — Pre-Arrival & Verification:** ID/enrollment checks, deposit, signed agreement, room & bed assignment
2. **Phase 2 — Room Inspection & Inventory:** move-in photos, locks & access, furniture/HVAC, meter readings
3. **Phase 3 — Day-One Resident Onboarding:** Wi-Fi & emergency contacts, rent & payment policy, shared-space schedules
4. **Phase 4 — Ongoing Monthly Operations:** rent reminders, reconciliation, utility bill allocation

## Tech stack

Pure static front-end — **zero server-side dependencies** and **zero build steps**.

- **HTML5** with semantic markup and SEO metadata (OpenGraph, Twitter cards, JSON-LD `WebApplication` + `ItemList`)
- **Tailwind CSS** via CDN
- **Vanilla JavaScript** (no framework, no bundler)
- **`localStorage`** for state persistence

> Note: Google deprecated `HowTo` structured data in 2023, so this page uses the current, valid `WebApplication` + `ItemList` schema instead.

## File structure

```
.
├── index.html        # The entire single-page app
├── assets/
│   └── logo.png      # PulseHub brand mark
├── favicon.ico       # Browser tab icon
├── apple-icon.png    # Apple touch icon
└── README.md         # This file
```

## Deploy to GitHub Pages

This repo is GitHub Pages ready — it works out of the box with no configuration.

1. Push to the `main` branch.
2. In your repository, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then **Save**.
5. Leave the **Custom domain** field empty (don't set the apex `yourpulse.io` here — that's the Vercel marketing site; use a subdomain like `checklists.yourpulse.io` if you ever want a branded URL).
6. The site goes live at **https://yourpulse-io.github.io/pulse-free-tools/**.

The canonical, OpenGraph, and schema `url` values in `index.html` are already set to that live address. If the repo is renamed or a custom domain is added, update them to match.

## Local preview

No build needed — open `index.html` directly in a browser, or serve it:

```bash
# Python 3
python3 -m http.server 8000
# then visit http://localhost:8000
```

## License

Released as a free community resource for room-based operators by **PulseHub**. Use it, fork it, print it.

---

Built by [PulseHub](https://www.yourpulse.io) — accommodation management software for [HMO & shared housing](https://www.yourpulse.io/uk-hmo-management-software), [hostels](https://www.yourpulse.io/hostel-management-software), [student accommodation](https://www.yourpulse.io/student-accommodation-management-software), and [co-living](https://www.yourpulse.io/co-living-management-software).
