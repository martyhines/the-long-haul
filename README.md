# The Long Haul — Sanctuary Operational Matrix

A sci-fi gamified weekly task tracker, starship command board, and mini-game suite built as a single offline-capable web app, packaged for **both**:

1. **iPhone Home Screen Web App (PWA)** via GitHub Pages (free, instant, 100% offline)
2. **Native iOS / App Store App** via Capacitor 8 + Xcode (Swift Package Manager — no CocoaPods required)

---

## Try It on iPhone Right Now (PWA — 60 Seconds)

Once GitHub Pages is enabled for this repository (**Settings → Pages → Build and deployment → Source: GitHub Actions**):

- **App URL:** `https://martyhines.github.io/the-long-haul/`
- **Privacy Policy & Support URL (for App Store Connect):** `https://martyhines.github.io/the-long-haul/privacy.html`

On an iPhone:
1. Open the App URL in **Safari**.
2. Tap the **Share** button (square with up arrow).
3. Tap **Add to Home Screen** → **Add**.

It launches full-screen with its own icon, saves locally, works offline, and automatically updates whenever changes are pushed to `main`.

---

## Build & Submit to the Apple App Store

Follow the plain-English, step-by-step guide written for Mac + iPhone (including copy-paste AI helper prompts):

👉 **[IPHONE_SETUP.md](./IPHONE_SETUP.md)**

---

## What's Pre-Configured for iOS & App Store

- **iPhone-ready UI:** Safe-area insets (notch, Dynamic Island, home indicator), 16px mobile inputs (prevents iOS Safari auto-zoom), touch-action lock on all mini-game canvases, tap-friendly Theme/Ambience panels, and mobile dock access to The Undertow Black Market.
- **Native iOS feel via Capacitor 8 (Swift Package Manager):**
  - Native iOS haptic feedback (`@capacitor/haptics`) on task checks, confirmations, and alerts.
  - Native iOS Share Sheet save export (`@capacitor/filesystem` + `@capacitor/share`) so backups save straight to Apple Files / iCloud Drive / AirDrop.
  - Dark status bar & matching `#0a1118` LaunchScreen storyboard (zero white flash on startup).
  - Clean background save flush and audio pause/resume (`@capacitor/app`).
- **App Store compliance built in:**
  - Opaque `1024×1024` App Store icon (`no alpha channel`).
  - `PrivacyInfo.xcprivacy` Privacy Manifest (zero tracking, zero data collection, standard UserDefaults/FileTimestamp declarations).
  - `ITSAppUsesNonExemptEncryption = false` in `Info.plist` (skips Apple's Export Compliance prompt on uploads).
  - Hosted Privacy Policy & Support page at `www/privacy.html`.

---

## Project Structure & Commands

```text
www/
  index.html            # Single-file web app (source of truth for both PWA and iOS)
  manifest.webmanifest  # PWA manifest for iPhone Add to Home Screen
  sw.js                 # Offline Service Worker (PWA only; skipped inside native iOS)
  privacy.html          # Privacy Policy & Support page for App Store Connect
  icons/                # Opaque PNG icons (180, 192, 512, 1024)
ios/
  App/                  # Xcode project (Swift Package Manager — no CocoaPods needed)
.github/workflows/
  pages.yml             # Automatically publishes www/ to GitHub Pages on push to main
```

### Common Commands

```bash
npm install         # Install Capacitor packages (first time only)
npm run dev         # Run locally in a browser at http://127.0.0.1:8765
npm run ios:sync    # Copy any www/ changes into the iOS Xcode project
npm run ios:open    # Open the project in Xcode
npm run ios:build   # Sync and verify an iOS Simulator compile from the terminal
```
