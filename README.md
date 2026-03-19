# Resilience Architect — Batch Order Engine PWA

A free, offline-capable Progressive Web App for managing product batch orders.
Built for Kenyan market operators. No backend, no subscription, no server costs.

## 🚀 Deploy to GitHub Pages (Free) — 5 Steps

### Step 1: Create a GitHub account
Go to [github.com](https://github.com) and sign up for free.

### Step 2: Create a new repository
1. Click the **+** button → **New repository**
2. Name it: `resilience-architect` (or anything you like)
3. Set to **Public**
4. Click **Create repository**

### Step 3: Upload the files
1. Click **uploading an existing file** (or drag and drop)
2. Upload these 3 files from this folder:
   - `index.html`
   - `sw.js`
   - `manifest.json`
3. Click **Commit changes**

### Step 4: Enable GitHub Pages
1. Go to your repository → **Settings** → **Pages** (left sidebar)
2. Under **Source**: select **Deploy from a branch**
3. Branch: **main** → Folder: **/ (root)**
4. Click **Save**

### Step 5: Your app is live!
Wait 1–2 minutes, then visit:
```
https://YOUR-GITHUB-USERNAME.github.io/resilience-architect/
```

That's your permanent, free URL. Share it with your team.

---

## 📱 Install as an App (No App Store Needed)

### Android (Chrome):
1. Open the URL in Chrome
2. Tap **⋮** (menu) → **Add to Home Screen**
3. Tap **Install**
4. App icon appears on your home screen

### iPhone (Safari):
1. Open the URL in Safari (must be Safari, not Chrome)
2. Tap the **Share** button (box with arrow)
3. Tap **Add to Home Screen**
4. Tap **Add**

---

## ✅ Features

- **Dashboard** — live KPIs, escrow balance, fraud flags, batch progress
- **Order Tracker** — auto Order ID, referral calc, auto risk detection
- **New Order Form** — fast entry with fraud pre-checks
- **Receipt Generator** — tap any order → instant receipt → share via WhatsApp
- **Settings** — product, price, deposit %, referral rules, milestones
- **Export/Import** — CSV export for Excel backup anytime
- **Works offline** — once loaded, works without internet
- **Installable** — runs like a native app on Android and iPhone

## 🔐 Data & Privacy

All data is stored locally on your device using `localStorage`.
**Nothing is sent to any server.** The app works entirely offline after first load.

To back up: use Export CSV regularly and keep the file safe.
To move to a new device: export CSV → transfer file → import on new device.

## 🛠 Customise Settings

Open the app → Settings tab → update:
- Product name, batch label, MOQ
- Base price, deposit %
- Referral floor, %, cap
- Supplier milestones
- Business name & contact

---

## 🧰 Tech Stack

- Pure HTML / CSS / JavaScript — zero dependencies, zero frameworks
- localStorage for persistence
- Service Worker for offline capability
- Web App Manifest for installability
- Hosted free on GitHub Pages

---

*Built by BellTower Digital, Nairobi — Resilience Architect v7.0*
