# Mattress Scout

An offline-first Progressive Web App (PWA) for evaluating, photographing, scoring, and ranking mattresses across showroom visits. Built with vanilla HTML, CSS, and JavaScript, it stores all records, compressed photos, and video clips locally in IndexedDB with zero backend dependencies.

## Features

* **Store-First Showroom Route:** Preloaded with the North Hills, Wexford, and Ross Park Mall stops (plus online luxury backups) and each store's trial/return policy callout. Add custom showrooms or unlisted floor models at any time.
* **Multi-Photo & Video Capture:** Uses standard HTML Media Capture (`capture="environment"`) to launch the native rear camera on Android and iOS. Photos are automatically downscaled to `1280px` JPEG (\~250 KB) alongside a `200px` thumbnail for fast list rendering; short bounce-test videos are stored as raw blobs with a zoomable lightbox viewer.
* **Sleep-Proof 10-Minute Dwell Timer:** Timestamp-driven countdown (`endTimeMs - Date.now()`) paired with the Screen Wake Lock API, Web Audio chime, and haptic vibration (`navigator.vibrate`) so locking the phone never drifts the timer.
* **Scroll-Safe Weighted Scoring:** Touch-friendly range sliders use thumb-only drag (`pointer-events: none` on the track) flanked by `−` / `+` 0.5-step buttons to prevent accidental rating changes while scrolling.
* **Expandable Ranking Leaderboard:** Sort rated mattresses by **Top Score**, **Cold-Safe**, or **Lowest Price**. Tap any row to expand the 4-metric breakdown, trial/fee risk, notes, media thumbnails, and Edit/Remove actions.
* **2-Step Delete with Seed Tombstones:** Deleting a bed requires confirmation in a modal showing its name and thumbnail. Deleted preloaded beds are recorded in `deletedSeedIds` so future app updates never restore them.
* **Zero-Dependency ZIP Backup & Drive Share:** Exports a standard `.zip` archive (`STORE` method 0 + IEEE CRC-32) containing `manifest.json`, `data.json`, and raw media files. On Android Chrome, **Share .ZIP to Google Drive** invokes the native Web Share sheet (`navigator.share`) without OAuth setup. Supports **Merge** (newest `updatedAt` wins) or **Replace All** on import.
* **Printable PDF Comparison Report:** Dedicated `@media print` layout formats ranked contenders, sub-scores, trial policies, quotes, notes, and photo thumbnails for desktop printing or Android's built-in **Save as PDF**.

---

## Scoring Rubric

Mattresses are rated from `1.0` to `5.0` in `0.5` increments across four weighted criteria tailored for a lightweight side sleeper in a cool (low-60s °F) bedroom:

| Criterion | Weight | What to Check |
| :--- | :---: | :--- |
| **Shoulder & Hip Relief** | **35%** | Zero sharp pressure points after 10 minutes on her side |
| **Plushness / Initial Sink** | **25%** | Enveloping surface feel suitable for a lighter frame |
| **Motion Isolation** | **25%** | Partner sits and rolls over while she lies still with eyes closed |
| **Spinal Alignment & Edge** | **15%** | Straight spine posture and stable perimeter support |

*If only a subset of criteria is rated, the weighted score normalizes across the rated fields.*

### Showroom 4-Point Testing Protocol

1. **Pillow Alignment:** Bring her actual pillow (or match its loft in-store) before judging shoulder/hip pressure.
2. **10-Minute Side Dwell:** Start the dwell timer and lie in her normal side-sleeping posture so comfort layers settle.
3. **Partner Bounce Test:** Keep eyes closed while partner sits and rolls on the opposite side of the mattress.
4. **Cold-Room Material Check:** Flag beds with thick visco-elastic memory foam as **Caution** (it firms up in low-60s rooms) and favor latex, micro-coils, or GelFlex grids (**Cold-Safe**).

---

## Architecture & Data Persistence

### IndexedDB Schema (`mattress_scout_db`, v1)

All user data lives in IndexedDB (with `navigator.storage.persist()` requested on boot and an automatic in-memory fallback for restricted preview sandboxes):

* **`meta`** (`keyPath: "key"`): Stores `seedVersion`, `deletedSeedIds` (tombstones), and `activeTimer`.
* **`stores`** (`keyPath: "id"`): Showroom name, stop order, address, and trial/return policy notes.
* **`beds`** (`keyPath: "id"`, index: `storeId`): Model details, `coldRoomSafe` flag, `scores`, price/fee quotes, `dwellCompleted`, `primaryPhotoId`, `mediaIds[]`, and timestamps.
* **`media`** (`keyPath: "id"`, index: `bedId`): Full compressed photo or raw video `blob`, `thumbBlob`, `mimeType`, `kind`, and `sizeBytes`.

### Android Reliability Safeguards

* **Camera Tab-Reload Recovery:** Android Chrome can reclaim background tabs while the native Camera app is open. Every route change, form edit, and media capture synchronously mirrors the active draft to `localStorage` (`mattress_scout_nav_draft`) so reloading lands directly back on the bed being evaluated.
* **Version-Safe Upgrades:** Service Worker updates replace cached static assets only and never touch IndexedDB. Future schema changes use additive `onupgradeneeded` migrations.

### ZIP Backup Format (`mattress-scout-backup-YYYY-MM-DD.zip`)

```text
mattress-scout-backup-YYYY-MM-DD.zip
├── manifest.json          # appVersion, schemaVersion, exportedAt, item counts
├── data.json              # meta, stores, beds, and mediaIndex metadata
└── media/
    ├── media-<id>.jpg     # 1280px compressed JPEG photos
    └── media-<id>.mp4     # Raw video clips (mp4 or webm)
```

---

## Deploying to GitHub Pages & Installing on Android

### 1. Host on GitHub Pages

1. Create a GitHub repository and push `index.html` (and, for the full standalone PWA bundle, `manifest.json`, `sw.js`, and `icons/icon-192.png` + `icons/icon-512.png`).
2. In GitHub, open **Settings → Pages**, set the source to your `main` branch (root `/`), and save.
3. Wait 1–2 minutes for your HTTPS URL (`https://<username>.github.io/<repo>/`) to go live.

> **Prototype Note:** The single-file Canvas prototype (`index.html`) loads Tailwind CSS and Inter via CDN for quick iteration. Before final offline showroom use, bundle `manifest.json`, a cache-first `sw.js`, and local PNG icons (and optionally inline or self-host styles) so Android Chrome shows the native **Install app** prompt and works with zero cell reception.

### 2. Install on Android Chrome

1. Open your GitHub Pages URL in **Google Chrome** on Android.
2. Tap the **⋮** menu in the top-right corner and select **Install app** (or **Add to Home screen**).
3. Launch **Mattress Scout** from the home screen icon.

### 3. Backing Up to Google Drive

1. Tap the **Download / Backup** icon in the top-right header.
2. Tap **Share .ZIP to Google Drive / Partner** and choose **Drive** from the Android share sheet (or **Download Full .ZIP Backup** to save locally).