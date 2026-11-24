# ☪️ Sunnah 24 (`MKRWeb/sunnah-24`) — Documentation Wiki

Welcome to the official Wiki for **Sunnah 24** (`com.mkrweb.sunnah24`), an offline-first 24-hour Prophetic lifestyle planner, habit tracker, digital Tasbih, and Masnoon Adhkar app developed by **MKRWeb**[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span).

---

## 🔗 Quick Links
* **Live Web App (PWA):** [https://mkrweb.github.io/sunnah-24/](https://mkrweb.github.io/sunnah-24/)[span_10](start_span)[span_10](end_span)
* **Latest Releases (APK & AAB):** [https://github.com/MKRWeb/sunnah-24/releases/latest](https://github.com/MKRWeb/sunnah-24/releases/latest)[span_11](start_span)[span_11](end_span)
* **Privacy Policy:** [https://mkrweb.github.io/sunnah-24/privacy.html](https://mkrweb.github.io/sunnah-24/privacy.html)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span)

---

## ✨ Core Features
* **24-Hour Prophetic Routine (32 Habits):** Organized across 7 daily phases (*Tahajjud & Fajr*, *Duha & Work*, *Dhuhr, Qaylulah & Asr*, *Maghrib & Isha*, *Prophetic Sleep*, *Tibb Nabawi & Fitrah*, and *Akhlaq & Sunnah Days*)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span).
* **Seasonal & Regional Prayer Times:** Astronomical solar calculations with regional profiles (Bangladesh/South Asia, Middle East, and Western regions), Asr Madhab selection, prohibited prayer times, and Nafl prayer schedules[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span).
* **Masnoon Adhkar & Digital Tasbih:** Dedicated morning/evening supplications and a circular haptic-enabled Tasbih counter with lifetime Dhikr tracking[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span).
* **Triple-Layer Local Vault & SHA-256 Integrity:** Stores data locally across `localStorage`, `IndexedDB`, and Android internal vault storage with SHA-256 verification and JSON backup/restore[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span).
* **Multilingual Support:** Supports Bangla (`bn`), Arabic (`ar` with RTL), and English (`en`)[span_26](start_span)[span_26](end_span).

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
