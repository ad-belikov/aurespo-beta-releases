# Aurespo — Offline BLE Cardio Computer & Analytics

**Turn your rowing machine, indoor bike, treadmill, or stepper into a smart training station via Bluetooth Low Energy (BLE) — 100% offline, no accounts, no cloud tracking.**

[![Download APK](https://shields.io)](https://github.com<YOUR_GITHUB_USERNAME>/aurespo/releases/latest)
[![Platform](https://shields.io)](https://github.com<YOUR_GITHUB_USERNAME>/aurespo/releases)
[![Privacy](https://shields.io)](#privacy--data-export)

---

## Screenshots

<!--
Upload your screenshots to a `screenshots/` folder in this repository and uncomment the table below:

| Connection Hub | Live Cinema HUD | Post-Workout Analytics | Personal Records & Heatmap |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/01_hub.png" width="210"/> | <img src="screenshots/02_hud.png" width="210"/> | <img src="screenshots/03_analytics.png" width="210"/> | <img src="screenshots/04_progress.png" width="210"/> |
-->

> **Try without equipment:** Launch the built-in **Demo Mode** from the home screen to simulate all 4 cardio machines and explore the live HUD and analytics right away.

---

## Supported Equipment & Protocols

Aurespo connects directly to cardio machines and heart rate monitors over **Bluetooth Low Energy (BLE)** with Dual-GATT support (machine + external HR strap simultaneously).

| Discipline | Protocol & Hardware Support | Key Live & Post-Workout Metrics |
| :--- | :--- | :--- |
| **Rowing Machines** | Bluetooth **FTMS** (`0x1826` / `0x2AD1`) + built-in calibrated profiles for non-standard boards (e.g., **FS- / ClearFit** series) with stroke smoothing | Pace (`/500m`), Power (`W`), Stroke Rate (`SPM`), Stroke Count, Distance (`m`), Calories, HR Zones |
| **Indoor Bikes & Spinners** | Standard **FTMS Indoor Bike** (`0x2AD2`) & compatible BLE trainers | Power (`W`), Cadence (`RPM`), Speed (`km/h`), Distance (`km`), Resistance, Coggan Power Zones (`W1–W7`), TSS |
| **Treadmills** | Standard **FTMS Treadmill** (`0x2ACD`) | Pace (`/km`), Speed (`km/h`), Incline (`%`), Elevation Gain (`m`), Step Rate (`SPM`), Distance (`km`) |
| **Steppers & Cross-Trainers** | Standard **FTMS Step Climber / Cross Trainer** (`0x2AD0`, `0x2ACF`, `0x2ACE`) | Floors Climbed, Climb Rate (`fl/min`), Step Rate, Power (`W`), Resistance, Distance |
| **Heart Rate Monitors** | Any standard **BLE Heart Rate** chest strap or optical armband (`0x180D`) | Real-time BPM with HRV artifact filtering, Karvonen Zones (`Z1–Z5`), 1-min Heart Rate Recovery (`HRR`) |

---

## Key Features

### Smart Workout HUD & Cinema Mode
* **Customizable Cockpit:** Choose and arrange primary metrics on your screen (Pace, Watts, BPM, Cadence/SPM, Distance, Calories, Resistance, Incline).
* **Video Background ("Cinema Mode"):** Train over local video files from your device or open YouTube route videos, or use dynamic training-zone color backdrops. *(Note: video files are not bundled in the app).*
* **Structured Workouts & Intervals:** Free Ride, Countdown Timer, Target Distance (auto-scaled to your machine type), and built-in interval protocols (**Tabata**, **Norwegian 4×4 VO2max**, **20m FTP Test**) plus a custom interval builder.

### Sports Science & Analytics
* **Physiological Zones:** Automatic calculation of **5 Karvonen Heart Rate Zones (`Z1–Z5`)** and **7 Coggan Power Zones (`W1–W7`)** tailored to your age, weight, gender, Max HR, Resting HR, and FTP.
* **Algorithmic Coach Digest:** Automated post-workout summary evaluating session archetype, 30-day peak 5-min effort comparison, cardiac drift (`%`), late cadence fade, 1-minute Heart Rate Recovery (`HRR`), and Training Stress Score (`TSS`).
* **Progress & Records:** Activity heatmap calendar, streak tracking, automatic Personal Records per discipline, and year-over-year volume/power comparison.

### Privacy & Data Export
* **100% Local & Offline:** No sign-up, no accounts, no analytics trackers, and no cloud servers. Your workout database stays strictly on your phone.
* **Pro File Export & Backups:** Export single workouts to **FIT** (compatible with Garmin Connect, Strava, Intervals.icu, TrainingPeaks), **TCX**, **CSV**, and **JSON**, or create compressed full-history backups (`.json.gz`).

---

## Installation (Open Beta)

1. Open the **[Latest Release](https://github.com<YOUR_GITHUB_USERNAME>/aurespo/releases/latest)** page.
2. Under **Assets**, download the **`.apk`** file (e.g., `aurespo-v1.0.0-beta.1.apk`).
3. Open the downloaded file on your Android device (Android 7.0+) and allow installation from unknown sources if prompted.
4. Grant **Bluetooth** and **Location** permissions on first launch *(required by Android OS to scan for nearby BLE devices)*.

---

## Frequently Asked Questions (FAQ)

<details>
<summary><b>1. Which cardio machines and sensors does Aurespo support?</b></summary>
<br>
Aurespo supports rowing machines, indoor bikes, treadmills, and steppers over Bluetooth Low Energy (standard <b>FTMS</b> as well as built-in calibrated profiles for <b>FS- / ClearFit</b> and similar boards). It also works with any standard <b>BLE Heart Rate</b> chest strap or optical armband.
</details>

<details>
<summary><b>2. Why does the app ask for Location permission on Android?</b></summary>
<br>
Android OS binds Bluetooth Low Energy (BLE) scanning to Location permissions. Aurespo <b>never</b> tracks your GPS coordinates or sends location data anywhere — the permission is strictly used by the OS to discover nearby fitness equipment.
</details>

<details>
<summary><b>3. How do I connect my Heart Rate monitor alongside my machine?</b></summary>
<br>
Tap the heart icon in the top-right corner of the home screen, locate your sensor in the scan list, and tap the star icon to add it to <b>Favorites</b>. Once favorited, Aurespo will automatically connect to your HR monitor in parallel with your cardio machine.
</details>

<details>
<summary><b>4. What if my machine connects, but pace or power readings look inaccurate?</b></summary>
<br>
Open the parser profile selector directly on the workout screen (or via <i>Compatible Equipment</i>) to switch to a matching calibrated profile on the fly without disconnecting. You can also export a <b>BLE HEX Dump</b> in one tap and send it to us so we can add a dedicated profile for your board.
</details>

<details>
<summary><b>5. Does Aurespo require an internet connection?</b></summary>
<br>
No. Aurespo works <b>100% offline</b> with zero cloud dependencies. Internet access is only used if you choose to stream a YouTube video as your workout background or share exported workout files.
</details>

<details>
<summary><b>6. Where is my workout data stored, and can I transfer it to a new phone?</b></summary>
<br>
All sessions and second-by-second telemetry tracks are stored locally in an encrypted-safe SQLite database on your device. You can export individual workouts in <b>FIT, TCX, CSV, or JSON</b> formats, or generate a compressed full backup archive and restore it on another device at any time.
</details>

<details>
<summary><b>7. Are background route videos included in the app?</b></summary>
<br>
No. Aurespo does not bundle or distribute copyrighted video files. It acts as a background video player layer during your workout — you can pick any local video stored on your device or paste a public YouTube link.
</details>

<details>
<summary><b>8. Can I test the app before going to the gym or buying a machine?</b></summary>
<br>
Yes. Use <b>Demo Mode</b> on the main hub screen to run realistic telemetry simulations for all 4 machine types (Rower, Bike, Treadmill, Stepper), customize HUD tiles, and explore post-workout charts without physical hardware.
</details>

<details>
<summary><b>9. How are calories and training zones calculated?</b></summary>
<br>
Aurespo uses a 3-tier physiological model: direct mechanical power (Watts) + Basal Metabolic Rate (BMR) when power is available; the Keytel heart-rate equation when a HR monitor is connected; and ACSM metabolic equivalents (speed, incline, step rate) otherwise. Fill in your height, weight, age, gender, Max HR, and FTP under <b>Athlete Profile</b> for best accuracy.
</details>

<details>
<summary><b>10. What is free vs. Premium (and what is unlocked in Open Beta)?</b></summary>
<br>
In the standard Free tier, you can connect machines and 1 favorite HR sensor, train on the core HUD, and keep the last <b>90 days</b> of workout history. <b>Aurespo Premium</b> unlocks unlimited history retention, Cinema/Video HUD mode, full post-workout charts & Coach Digest, up to <b>3 favorite HR sensors</b>, and <b>FIT/TCX/CSV/JSON</b> export & backups. <i>During the Open Beta release, all Premium features are unlocked for testing.</i>
</details>

---

## Feedback & Device Profile Requests

* **Bug Reports & Feature Requests:** Open an issue in the [Issues](https://github.com<YOUR_GITHUB_USERNAME>/aurespo/issues) tab.
* **Submit a Machine HEX Dump:** Go to **Settings → Diagnostics** (or the parser menu during a session) and email your report to `incoming.aurespo@gmail.com`.
