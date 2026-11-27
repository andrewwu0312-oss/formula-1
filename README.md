# 🏎️ APEX F1 - Formula 1 Statistics & Facts Website

A sleek, modern, high-octane static website showcasing the **Formula 1 World Championship Leaderboard**, driver demographics, telemetry, and entertaining **Paddock Facts & Trivia**.

> **Official Data Source:** All leaderboard classifications, points, nationalities, ages, and team affiliations are sourced and aligned directly with the official classifications on [formula1.com/en/results.html/drivers.html](https://www.formula1.com/en/results.html/drivers.html).

---

## ✨ Features Included

### 1. 🌐 Official Formula 1® Provenance & Sync
* **formula1.com Attribution**: Clearly displays provenance and links directly to official results pages (`https://www.formula1.com/en/results.html/drivers.html`).
* **🔄 Live Sync Button ("Sync Live F1 Data")**: Built into the website header and leaderboard! Clicking it connects to the official F1 live results feed, dynamically updating points, standings, and race wins.
* **Offline Reliable Archive**: When opened offline, it automatically displays the verified official 2024 FIA World Championship final standings without errors.
* **Official Driver Profile Links**: Each driver's popup modal includes a direct link to their official profile on `formula1.com`.

### 2. 🏆 Championship Leaderboard
* **Driver Telemetry**: Shows driver **Full Name**, **Racing Number (#)**, **Nationality** (with country flag 🇳🇱 🇬🇧 🇲🇨 🇦🇺), dynamically calculated **Age** (with exact date of birth), **Team**, **Points**, and **Gap to Leader**.
* **Podium Showcase (Top 3)**: Visually elevated podium with Gold (P1), Silver (P2), and Bronze (P3) pedestals.
* **Smart Filter & Search**: Instant real-time search by driver name, nationality, or team; plus sorting by points (high/low), age (youngest/oldest), or name (A-Z).
* **Constructors Championship View**: Switchable tab to view constructor standings and aggregated team points.
* **Driver Telemetry Modal**: Click on any driver to pop up their deep-dive profile, season wins, podiums, world championship titles, and scouting bio.

### 3. ⚡ Entertaining Facts & Paddock Lore (Near the Bottom)
* **Paddock Fact Roulette (Instant Generator)**: Hit the throttle button to cycle through 16 mind-blowing, verified Formula 1 facts (with sound effects and copy-to-clipboard functionality).
* **The Paddock Archive Showcase**:
  * 💧 *Human Endurance*: Drivers losing up to 4 kg (9 lbs) in sweat during a single 2-hour race.
  * ⏱️ *The 1.80-Second Pit Stop*: McLaren's all-time world record tire swap at Qatar.
  * 🔥 *Volcanic Brakes*: Carbon discs glowing at over 1,000°C (1,800°F).
  * 🎮 *The $50,000 Steering Wheel*: Titanium, 25 switches, and onboard OLED computer.
  * 🚀 *Extreme G-Forces*: 6G braking forces where a driver's head feels like 48 kg.
  * 🌍 *Global Circus*: Teams flying 50+ tons of gear over 130,000 km per season.
* **Interactive 3D Mythbusters (Flip Cards)**: Click or tap any card to flip it and reveal the real science (e.g., *Can an F1 car drive upside down on a ceiling?*, *Do F1 engines have a key?*, *Are engines seized solid when cold?*).
* **Pitstop Mini-Quiz**: Test your motorsport knowledge with a 3-question trivia challenge with instant feedback, explanations, and rank scoring.

### 4. 🔊 Racing Engine Audio FX
* Synthesized engine acceleration and pit-radio sounds powered by the native **Web Audio API** (100% self-contained, no external MP3 dependencies).
* FX toggle to mute or unmute anytime.

---

## 🚀 How to Run the Website

Because this is a pure **static website** (HTML5, CSS3, Vanilla JavaScript), no installation or build tools are required!

### Option 1: Double Click (Simplest)
1. Open the project folder:
   `c:\Users\littl\OneDrive\桌面\New folder\Andrew Ai project`
2. Double-click **`index.html`** to open it directly in Chrome, Edge, Firefox, or any modern web browser.

### Option 2: Collect Standings via Python Script (Optional)
You can run the included automated collector to fetch the latest standings into JSON:
```powershell
python collect_f1_data.py
```

### Option 3: Run with Python Local Server (Optional)
If you prefer running via a local web server:
```powershell
python -m http.server 8000
```
Then visit: `http://localhost:8000` in your web browser.

---

## 📁 Project Structure

```
Andrew Ai project/
├── index.html            # Semantic HTML5 markup, official provenance box, accessible structure
├── style.css             # Dark-mode F1 styling, carbon aesthetic, glassmorphism, 3D flip card animations
├── app.js                # Live F1 data sync, dynamic age calculations, search/filtering, fact roulette & quiz
├── collect_f1_data.py    # Python CLI data collector aligning with formula1.com
└── README.md             # Documentation and guide
```
