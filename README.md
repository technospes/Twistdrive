# Twistdrive 🏎️

**A free 3D arcade racing game in Unity where your Android phone IS the steering wheel.**

Scan the in-game QR code and turn your Android phone into a low-latency wireless steering wheel over local Wi-Fi—complete with tilt-to-steer, touch pedals, an H-pattern shifter, and cursor trackpad mode. No extra hardware needed.

🎮 **Download & Play:** [technospes.itch.io/twistdrive](https://technospes.itch.io/twistdrive)  
🎮 **Download & Play:** [technospes.gamejolt.io/twistdrive](https://technospes10.gamejolt.io/twistdrive)  
📦 **Direct APK Downloads:** [Latest GitHub Release (v1.0)](https://github.com/technospes/Twistdrive/releases/latest)

---

## 🎥 Game Trailer

[![Watch the Twistdrive Trailer](https://img.youtube.com/vi/xMUy6sRErZM/maxresdefault.jpg)](https://youtu.be/xMUy6sRErZM)

> Click the thumbnail above to watch the official trailer on YouTube: [https://youtu.be/xMUy6sRErZM](https://youtu.be/xMUy6sRErZM)

---

## 🎮 Game Walkthrough

<video width="480" controls preload="metadata" aria-label="Twistdrive walkthrough video">
  <source src="https://raw.githubusercontent.com/technospes/Twistdrive/main/Twistdrive%20Walkthrough/Twistdrive.mp4" type="video/mp4">
  Your browser does not support embedded video.
</video>

[Download the Twistdrive walkthrough](Twistdrive%20Walkthrough/Twistdrive.mp4)

---

## 📸 Screenshots

<p align="center">
  <img src="screenshots/Twistdrive_Start_Screen.png" alt="Twistdrive Start Screen" width="32%" />
  <img src="screenshots/Twistdrive_Login_Screen.png" alt="Twistdrive Login Screen" width="32%" />
  <img src="screenshots/Twistdrive_CarSelect_Screen.png" alt="Twistdrive Car Select Screen" width="32%" />
</p>
<p align="center">
  <img src="screenshots/Twistdrive_Map_Select_Screen.png" alt="Twistdrive Map Select Screen" width="48%" />
  <img src="screenshots/In_Game_Screen.png" alt="Twistdrive In-Game Screen" width="48%" />
</p>

---

## ✨ Features

- **Wireless Phone Steering Wheel:** Pair any Android phone via QR code over local Wi-Fi (UDP + HMAC-SHA256) with tilt-to-steer, touch pedals, H-pattern shifter, and instant **RECENTER** support.
- **6-Player Online Multiplayer:** Race friends using simple room codes.
- **AI Races & Drift Physics:** Accessible arcade handling with responsive drift feel.
- **Cross-Platform:** Available free on **Windows (64-bit)**, **Linux (64-bit)**, **Android**, and **Android TV**.
- **Full Keyboard Support:** No phone? Play directly with `W/A/S/D` or Arrow keys, `E/Q` to shift, `Space` handbrake, and `R` to respawn.

---

## 📲 Installation

### Windows (64-bit PC)

1. Download the Windows `.zip` archive from [technospes.itch.io/twistdrive](https://technospes.itch.io/twistdrive).
2. Right-click the `.zip` file → **Extract All...** and choose a destination folder (keep the extracted executable and its `*_Data` folder together).
3. Double-click **`Twistdrive.exe`** inside the extracted folder to launch the game.
4. If Windows SmartScreen warns about an unrecognized indie build, click **More info** → **Run anyway**.

### Linux (64-bit)

1. Download the Linux `.zip` archive from [technospes.itch.io/twistdrive](https://technospes.itch.io/twistdrive) and extract all files into a folder (keeping the `.x86_64` binary and `*_Data` folder in the same directory).
2. Open a terminal in that extracted folder and grant execute permissions:

   ```bash
   chmod +x Twistdrive.x86_64
   ```

   (Or right-click `Twistdrive.x86_64` in your file manager → **Properties** → **Permissions** → enable **Allow executing file as program**.)
3. Launch the game from the terminal:

   ```bash
   ./Twistdrive.x86_64
   ```

### Android / Android TV Game

1. Download `Twistdrive_v1.0_Android.apk` from [Releases](https://github.com/technospes/Twistdrive/releases/latest) (or itch.io).
2. Open the APK on your Android phone or Android TV and enable **Install unknown apps** for your browser/file manager if prompted, then tap **Install**.

### Optional: Phone Steering Wheel Controller (Android)

1. Install `Twistdrive_Controller_v1.0.apk` from [Releases](https://github.com/technospes/Twistdrive/releases/latest) on your Android phone (enable **Install unknown apps** if prompted).
2. Connect both your Android phone and your PC / Android TV to the same Wi-Fi network or mobile hotspot.
3. Open the pairing screen in Twistdrive, scan the QR code with the controller app, and tap **RECENTER** once while holding the phone comfortably.

---

Built by [Technospes](https://technospes.vercel.app/) · Official release repository (binaries only; source code is closed).

© 2026 Ayush Shukla. All rights reserved
