# 🥛 Milk Tracker — दूध का हिसाब

A simple, modern, and **100% offline** Android app to track daily milk deliveries, quantities, and payment records effortlessly.

**Version 1.0.3** *(Android APK · Offline-First · Bilingual EN / हिं)*

<p align="center">
  <a href="https://github.com/FaiizanAly/milk-tracker-android/releases/download/v1.0.3/milk-tracker-v1.0.3.apk">
    <img src="https://img.shields.io/badge/⬇️_Download_APK-v1.0.3-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download Milk Tracker APK v1.0.3" height="48">
  </a>
</p>

<p align="center">
  <a href="https://github.com/FaiizanAly/milk-tracker-android/releases/tag/v1.0.3"><img src="https://img.shields.io/badge/Release-v1.0.3-007AFF?style=for-the-badge&logo=github&logoColor=white" alt="Release v1.0.3"></a>
  <a href="https://github.com/FaiizanAly/milk-tracker-android/releases"><img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform Android"></a>
  <a href="https://github.com/FaiizanAly/milk-tracker-android"><img src="https://img.shields.io/badge/Offline%20First-100%25-34C759?style=for-the-badge&logo=offline&logoColor=white" alt="Offline First"></a>
  <a href="https://github.com/FaiizanAly/milk-tracker-android"><img src="https://img.shields.io/badge/Privacy-100%25%20Local-FF9500?style=for-the-badge&logo=shield&logoColor=white" alt="100% Local Privacy"></a>
</p>

<p align="center">
  <a href="https://github.com/FaiizanAly/milk-tracker-android/releases">View All Releases</a>
</p>

---

## 🆕 What's New in `v1.0.3`

- **Collapsible Date-Wise History:** Shows the top 3 entries by default with **Show All / Show Less** toggles so the home screen stays compact.
- **Missed-Day Status & Amount:** Missed / no-milk days now display **`₹0`** with a red **`Missed`** pill badge alongside yellow (**`Pending`**) and green (**`Paid`**) badges.
- **Clean Date Formatting:** Indian numeric **`DD/MM/YYYY`** in **Add Entry** and clean **`DD Month · Weekday`** (e.g. `14 December · Monday`) in **Date-Wise History**.
- **Adaptive Launcher Icon Fix:** Rebuilt all mipmap densities inside the ~66% adaptive icon safe zone so Samsung One UI and Android launchers never clip the icon edges.
- **Consistent Release Signing:** Signed with a dedicated release keystore (`v1.0.3` / `versionCode 4`) for reliable in-place updates going forward.

---

## 📥 Download & Install (Android)

Get the latest version directly on your Android phone:

> [!TIP]
> **Milk Tracker** is completely free, lightweight, and requires **no account, sign-up, or internet connection**.

### Quick Install Steps

1. ⬇️ Tap **[Download Milk Tracker APK (`v1.0.3`)](https://github.com/FaiizanAly/milk-tracker-android/releases/download/v1.0.3/milk-tracker-v1.0.3.apk)** on your Android phone (or browse [Releases](https://github.com/FaiizanAly/milk-tracker-android/releases)).
2. 📂 Open the downloaded **`milk-tracker-v1.0.3.apk`** file from your notification shade or `Downloads` folder.
3. ⚙️ If Android prompts to allow installs from unknown sources, tap **Settings**, enable it once, and tap **Install**.
4. 🚀 Launch **Milk Tracker** from your home screen and start tracking immediately!

> [!IMPORTANT]
> **Upgrading from `v1.0.0` – `v1.0.2`?**  
> Because `v1.0.3` switches to a persistent release signing key, Android requires a one-time clean install:  
> **Settings → Download JSON Backup (`.json`) → Uninstall old app → Install `v1.0.3` → Restore from Backup**.  
> Future updates from `v1.0.3` onward will install directly in-place without uninstalling.

---

## ✨ Key Features

- 📝 **Fast Daily Tracking:** Log morning/evening milk deliveries with one tap, or mark **No Milk Today** (`₹0` with red `Missed` pill badge). Edit (**✏️**) or delete (**🗑️**) any row anytime.
- 📚 **Compact Collapsible History:** Date-Wise History shows the latest 3 entries by default and expands/collapses smoothly via **Show All** / **Show Less**.
- ➕ **Custom Daily Delivery Count (`+`):** Pick `1` or `2` deliveries per day, or tap `+` for custom counts (`3+`).
- ⚡ **Smart Rate & Payment Ledger:** Update milk rate per Litre/Kg in Settings (applies to future entries only), record partial or full payments, and undo/delete payment records safely.
- 📲 **One-Tap WhatsApp Monthly Summaries:** Share a formatted monthly milk, cost, paid, due, and missed-days summary directly via WhatsApp or Android Share.
- 💾 **Offline `.json` & `.xlsx` Backup / Restore:** Export Excel spreadsheets (`.xlsx`) and lightweight JSON backups (`.json`) directly to your phone's **Downloads** folder, and restore anytime.
- 🔒 **100% Offline & Private:** Zero servers, zero tracking, zero ads. Everything stays locally on your device in `localStorage`.
- 📱 **Polished Android Experience:** Locked WebView font scaling (`setTextZoom(100)`), safe-area insets, iOS-inspired liquid-glass UI, adaptive launcher icon, and full **English & Hindi (हिन्दी)** support.

---

## 📱 Quick Guide

1. **Log Daily Milk:**  
   Pick the date (`DD/MM/YYYY`), select **1**, **2**, or **+** deliveries per day, and tap the quantity (or **No Milk Today**). Totals, monthly calendar, and pending dues update immediately.
2. **Set Your Milk Rate:**  
   Tap **Settings (⚙️)** in the top right, enter your rate per Litre/Kg, and tap **Save**.
3. **Record & Track Payments:**  
   Enter the amount paid in the **Payment** card (or leave blank to settle full dues) and review **Payment History** below.
4. **Back Up or Share:**  
   Tap **Share on WhatsApp** under the monthly calendar for a monthly summary, or open **Settings (⚙️) → Backup & Restore** to export `.xlsx` / `.json` backups.

---

## 👨‍💻 Created With ❤️ by Faizan Ali

- 🐙 **GitHub:** [@FaiizanAly](https://github.com/FaiizanAly)
- 💼 **LinkedIn:** [linkedin.com/in/faiizanaly](https://linkedin.com/in/faiizanaly/)
- 🌐 **Portfolio:** [dev-faizan.vercel.app](https://dev-faizan.vercel.app/)

---

<details>
<summary>🛠️ For Developers (Architecture, Setup & Build)</summary>

<br />

### Technical Overview

This repository contains the single-file web application and the native Android wrapper configured via Capacitor.

#### 1. Architecture & Frontend
- **Single-File Setup:** Application markup, styles, and logic reside in [`index.html`](./index.html) (HTML5, CSS3, vanilla ES6+ JavaScript) and are mirrored to [`www/index.html`](./www/index.html) for Capacitor packaging.
- **UI & Styling:** iOS Light Mode liquid-glass surfaces (`backdrop-filter: blur`), safe-area insets (`viewport-fit=cover`), tabular numerals, and responsive bottom sheets.
- **Local Persistence:** Entries, payments, language, unit, and rate persist in `localStorage` under key `doodhHisabV1`.
- **Spreadsheet Export/Import:** Uses SheetJS (`xlsx.full.min.js`) to generate and restore `.xlsx` workbooks (`Hisab`, `Settings`, and `Payments` sheets).

#### 2. Android & Capacitor Platform
- **Capacitor Configuration:** Defined in [`capacitor.config.json`](./capacitor.config.json) (`appId: "com.faiizanaly.milktracker"`, `appName: "Milk Tracker"`, `webDir: "www"`).
- **Adaptive Launcher Icons:** Sourced from [`app_icon.png`](./app_icon.png) (`1024×1024`) with foreground artwork centered inside the ~66% adaptive safe zone across `mdpi`, `hdpi`, `xhdpi`, `xxhdpi`, and `xxxhdpi` densities.
- **Native WebView & Download Bridge:** Configured in [`MainActivity.java`](./android/app/src/main/java/com/faiizanaly/milktracker/MainActivity.java) with `setTextZoom(100)`, `window.AndroidDownloader.saveBase64File(...)`, and `MediaStore.Downloads` support for Android 10+.

#### 3. Local Development & Build Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/FaiizanAly/milk-tracker-android.git
   cd milk-tracker-android
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Sync web assets to Android:**
   ```bash
   npx cap sync android
   ```

4. **Build the APK:**
   - **Debug APK (Windows PowerShell):**
     ```powershell
     cd android
     .\gradlew.bat assembleDebug
     ```
   - **Signed Release APK (requires `android/keystore.properties`):**
     ```powershell
     cd android
     .\gradlew.bat assembleRelease
     ```

> **Note:** Build outputs (`android/app/build/`, `.gradle/`), `node_modules/`, `android/keystore.properties`, and `*.jks` / `*.apk` files are ignored via [`.gitignore`](./.gitignore).

</details>
