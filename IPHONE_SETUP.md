# Putting "The Long Haul" on Your iPhone & the Apple App Store

Hey Jonny — this guide walks you through everything step by step on your Mac and iPhone. You don't need to be a programmer to follow it, and there are copy-paste prompts at the bottom you can hand to any AI assistant on your Mac if you ever hit a snag.

---

## Two Ways to Run It on Your iPhone

1. **Fastest way today (Web App / PWA — 1 minute, free):** Use it on your iPhone right now via Safari → *Add to Home Screen*. No Mac, no Xcode, never expires, works offline.
2. **Official iPhone App (Xcode → TestFlight → App Store):** Build the real native iOS app on your Mac so you get native iPhone haptics, native Share Sheet save backups, TestFlight beta testing, and an App Store listing.

You can do **#1 right now** while you set up **#2**.

---

## Part 1: Try It on Your iPhone Today (No Mac Needed)

*(One-time GitHub setup by whoever owns the GitHub repo: open the repo on github.com → **Settings** → **Pages** → under **Build and deployment**, set **Source** to **GitHub Actions**. After ~1 minute the site goes live.)*

1. On your iPhone, open **Safari** and go to:
   `https://martyhines.github.io/the-long-haul/`
2. Tap the **Share** button at the bottom of Safari (the square with an arrow pointing up).
3. Scroll down and tap **Add to Home Screen**, then tap **Add**.
4. Open **The Long Haul** from your home screen — it runs full-screen with its own icon and works even in Airplane Mode.

---

## Part 2: Set Up Your Mac (One-Time Install)

Before building the native iOS app, install these two free tools on your Mac:

1. **Xcode** (free from the **Mac App Store**)
   - Search for **Xcode** in the Mac App Store and click **Get / Install**.
   - Heads up: it's a large download (~10–15 GB), so let it finish over Wi-Fi.
   - Once installed, open Xcode **once** so it finishes its first-time setup and asks you to agree to the license.
2. **Node.js (LTS)** (free from [nodejs.org](https://nodejs.org))
   - Download the **LTS** Mac installer (`.pkg`) and double-click to install.
   - *Good news:* You do **not** need Ruby, Homebrew, or CocoaPods. This project uses Apple's built-in **Swift Package Manager**, so Xcode handles the iOS libraries automatically.
3. **Apple Developer Program (for TestFlight & App Store)**
   - Enroll at [developer.apple.com/programs](https://developer.apple.com/programs/) ($99/year).
   - *Note:* You can test on your own iPhone over USB with a **free** Apple ID first, **but** Apple automatically expires free-ID installs after **7 days** (you have to re-run from Xcode weekly). A paid Developer account removes the 7-day limit and unlocks TestFlight and the App Store.

---

## Part 3: Download the Code & Open It in Xcode

1. Go to `https://github.com/martyhines/the-long-haul` on your Mac.
2. Click the green **Code** button → **Download ZIP**, and double-click the ZIP file to unzip it (for example into your **Documents** folder).
   - *(Or if you use Git in Terminal: `git clone https://github.com/martyhines/the-long-haul.git`)*
3. Open the **Terminal** app on your Mac (press `Command + Space`, type `Terminal`, press Enter).
4. Type `cd ` (with a space after `cd`), drag the unzipped `the-long-haul` folder from Finder into the Terminal window, and press **Enter**.
5. Run these three commands one at a time:
   ```bash
   npm install
   npm run ios:sync
   npm run ios:open
   ```
6. **Xcode will open automatically!** Wait 1–2 minutes the very first time while the progress bar at the top says *"Resolving Package Graph"* — let that finish before clicking Play.
   - *(Tip: If macOS pops up a dialog saying Xcode/xcodebuild wants access to `"github.com"` in your keychain, you can safely click **Deny** — Capacitor's Swift packages are public and don't need your GitHub login.)*

---

## Part 4: Run It on Your Own iPhone

1. **Enable Developer Mode on your iPhone** (if you haven't before):
   - Plug your iPhone into your Mac with a USB cable and tap **Trust** on the iPhone if prompted.
   - On iPhone, open **Settings → Privacy & Security → Developer Mode** → turn it **ON** (your iPhone will restart once).
2. **Sign in to Xcode with your Apple ID:**
   - In Xcode's menu bar, click **Xcode → Settings → Accounts** → click **+** → **Apple ID** → sign in.
3. **Set Signing & Bundle Identifier:**
   - In Xcode's left sidebar, click the blue **App** icon at the very top.
   - Select the **App** target, then click the **Signing & Capabilities** tab.
   - Check **Automatically manage signing**.
   - Next to **Team**, pick your name / Apple Developer team.
   - Look at **Bundle Identifier** (currently `com.thelonghaul.app`). If Xcode shows a red warning saying *"Failed to register bundle identifier"* or *"is not available"*, change it to something unique to you — for example:
     `com.jonny.thelonghaul`
     *(If you change it, also open `capacitor.config.json` in the project folder and update `"appId"` to match!)*
4. **Press Play!**
   - At the very top center of Xcode, click the device picker (it may say *"iPhone 17"* or *"Any iOS Device"*) and choose **your plugged-in iPhone**.
   - Click the **▶ (Play)** button in the top-left of Xcode.
   - If iPhone says *"Untrusted Developer"* on a free Apple ID: go to iPhone **Settings → General → VPN & Device Management**, tap your Apple ID, and tap **Trust**.

Your app is now running natively on your iPhone!

---

## Part 5: Ship to TestFlight & the Apple App Store

Once you're enrolled in the Apple Developer Program ($99/year):

### Step 1: Create the App in App Store Connect
1. Sign in at [appstoreconnect.apple.com](https://appstoreconnect.apple.com).
2. Go to **Apps → + → New App**:
   - **Platforms:** iOS
   - **Name:** `The Long Haul` (or `The Long Haul: Sanctuary Board` if the shorter name is already taken on the App Store)
   - **Primary Language:** English (U.S.)
   - **Bundle ID:** Choose the exact Bundle Identifier you set in Xcode's *Signing & Capabilities* tab.
   - **SKU:** `the-long-haul-01` (internal label only; users never see it)

### Step 2: Upload Your Build from Xcode
1. In Xcode's top-center device picker, switch from your iPhone to **Any iOS Device (arm64)**.
2. In the menu bar, click **Product → Archive**.
3. When the archive finishes, the **Organizer** window opens automatically.
4. Click **Distribute App → App Store Connect → Upload** and keep the default options checked.
5. Wait ~5–15 minutes for Apple to finish processing your build (you'll get an email when it's ready).

### Step 3: Try It via TestFlight First (Optional, Recommended!)
1. In App Store Connect, open your app → **TestFlight** tab.
2. Add yourself (and Marty or friends!) as Internal Testers.
3. Install Apple's free **TestFlight** app on your iPhone to install wireless builds that don't expire every 7 days.

### Step 4: Fill Out the App Store Page & Submit for Review
Everything technical Apple checks is already built into this project (`1024×1024` opaque icon, Privacy Manifest, Export Compliance flag, and hosted Privacy Policy):

- **Privacy Policy URL:** `https://martyhines.github.io/the-long-haul/privacy.html`
- **Support URL:** `https://martyhines.github.io/the-long-haul/privacy.html#support`
- **App Privacy (in App Store Connect):** Click *Get Started* → choose **No, we do not collect data from this app**.
- **Export Compliance:** Handled automatically (`ITSAppUsesNonExemptEncryption` is already set to `NO` in `Info.plist`).
- **Screenshots:** Apple requires screenshots from a 6.9" or 6.7" iPhone. Easiest way:
  1. In Xcode, choose **iPhone 17 Pro Max** (or **iPhone 16 Pro Max**) Simulator and press **▶ Play**.
  2. Press `Command + S` in the Simulator to save pixel-perfect App Store screenshots straight to your Mac Desktop (grab 4–5 screens: Main Board, Ship Status, Star Map, a Mini-Game, and Crew/Database).
- **App Review Notes (helpful tip so Apple approves quickly):**
  > *"The Long Haul is a 100% offline gamified weekly task tracker and starship command board. No account or login is required. Tap any task checkbox to earn XP and credits, or open the bottom navigation bar to explore the Star Map, Alien Life, Space Stations, Crew, Fleet, Loot, and Records."*
- **Version & Build:** First release is Version `1.0`, Build `1`. For any future upload, increase **Build** (`2`, `3`, …) in Xcode → **App** → **General → Identity**.

Click **Add for Review → Submit to App Review**! Apple typically reviews new apps within 24–48 hours.

---

## Part 6: Updating the App Later

Whenever Marty pushes updates to GitHub (or you edit `www/index.html` with an AI assistant):

1. Download / `git pull` the latest changes.
2. Run:
   ```bash
   npm install
   npm run ios:sync
   npm run ios:open
   ```
3. In Xcode, bump the **Build** number (e.g. `1` → `2`), then **Product → Archive → Distribute App**.

---

## Copy-Paste Prompts for Your AI Assistant on Mac

If you get stuck at any step, open your AI coding assistant in this folder and paste one of these:

**If Xcode shows a signing or bundle ID error:**
> I'm trying to build the Capacitor iOS app in `ios/App/App.xcodeproj` for my iPhone and App Store Connect, and Xcode gave me this error: `[PASTE ERROR HERE]`. Walk me through the exact clicks in Xcode to fix it, and update `capacitor.config.json` if my bundle ID needs to change.

**If you want to tweak the app (tasks, colors, text, features) and re-sync to iPhone:**
> The entire web app lives in `www/index.html`. Make this change: `[DESCRIBE CHANGE]`. Then run `npm run ios:sync` so my Xcode project in `ios/` gets the update.

**If App Store Connect asks a question during submission:**
> I'm submitting `The Long Haul` (a 100% offline Capacitor iOS app with zero accounts, zero analytics, and local-only storage) to App Store Connect, and it's asking about `[PASTE QUESTION HERE]`. Check `ios/App/App/Info.plist` and `ios/App/App/PrivacyInfo.xcprivacy` and tell me the exact answer to select.
