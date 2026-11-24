# ☪️ Sunnah 24 (`MKRWeb/sunnah-24`) — Documentation Wiki

Welcome to the official Wiki for **Sunnah 24** (`com.mkrweb.sunnah24`), an offline-first 24-hour Prophetic lifestyle planner, habit tracker, digital Tasbih, and Masnoon Adhkar app developed by **MKRWeb**.

---

## 🔗 Quick Links
* **Live Web App (PWA):** [https://mkrweb.github.io/sunnah-24/](https://mkrweb.github.io/sunnah-24/)
* **Latest Releases (APK & AAB):** [https://github.com/MKRWeb/sunnah-24/releases/latest](https://github.com/MKRWeb/sunnah-24/releases/latest)
* **Privacy Policy:** [https://mkrweb.github.io/sunnah-24/privacy.html](https://mkrweb.github.io/sunnah-24/privacy.html)

---

## ✨ Core Features
* **24-Hour Prophetic Routine (32 Habits):** Organized across 7 daily phases (*Tahajjud & Fajr*, *Duha & Work*, *Dhuhr, Qaylulah & Asr*, *Maghrib & Isha*, *Prophetic Sleep*, *Tibb Nabawi & Fitrah*, and *Akhlaq & Sunnah Days*).
* **Seasonal & Regional Prayer Times:** Astronomical solar calculations with regional profiles (Bangladesh/South Asia, Middle East, and Western regions), Asr Madhab selection, prohibited prayer times, and Nafl prayer schedules.
* **Masnoon Adhkar & Digital Tasbih:** Dedicated morning/evening supplications and a circular haptic-enabled Tasbih counter with lifetime Dhikr tracking.
* **Triple-Layer Local Vault & SHA-256 Integrity:** Stores data locally across `localStorage`, `IndexedDB`, and Android internal vault storage with SHA-256 verification and JSON backup/restore.
* **Multilingual Support:** Supports Bangla (`bn`), Arabic (`ar` with RTL), and English (`en`).

---

## 🏗️ Project Structure
```text
sunnah-24/
├── www/
│   ├── index.html
│   ├── style.css
│   ├── sw.js
│   ├── manifest.json
│   ├── icon.svg
│   ├── privacy.html
│   ├── astronomy.js
│   ├── storage.js
│   ├── ui.js
│   ├── s24_apk_ota_manager.js
│   └── data/
│       ├── i18n-data.js
│       ├── habits-duas-data.js
│       └── locations-data.js
├── capacitor.config.json
├── package.json
└── .github/workflows/sunnah-24-pipeline.yml
