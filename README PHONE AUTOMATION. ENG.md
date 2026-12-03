# 🔋 Samsung Galaxy S22 — Battery, Shift & Smart Connectivity Automations

This repository documents a comprehensive set of **Samsung Modes and Routines** and system optimizations configured on a **Samsung Galaxy S22**. It is specifically tailored for a night-shift work schedule, daytime sleep, gym workouts, and uninterrupted reachability during commutes while maximizing battery life.

---

## 🎯 Core Objectives
* **Maximum Battery Efficiency:** Automatically turn off mobile data when connected to Wi-Fi, and activate it outside only when internet-dependent apps are opened or during specific commute windows.
* **Long-Term Battery Health:** Disable fast charging and enable full power-saving measures during daytime sleep hours.
* **Uninterrupted Reachability:** Keep mobile data active during work-to-home commutes and weekend gym trips so WhatsApp calls and messages always come through.
* **Zero Routine Conflicts:** Eliminate overlapping Wi-Fi strength, location (GPS), and app-trigger loops.

---

## ⚙️ Active Routines (Modes and Routines)

### 1. Network & Mobile Data Management

#### 🏠 Home Wi-Fi Connection (`Home Wi-Fi Connected Mobile Off`)
* **If:** Wi-Fi network → *Home Wi-Fi (Connected)*
* **Then:** Mobile data → *Off*

#### 🏢 Work Wi-Fi Connection (`Work Wi-Fi On Data Off`)
* **If:** Wi-Fi network → *Admin / Work Wi-Fi (Connected)*
* **Then:** Mobile data → *Off*

#### 📱 App-Based Smart Mobile Data (`Apps Opened Data On Vice Versa`)
* **Logic:** *When all conditions below are met* (AND logic).
* **If:**
  * App opened → *Internet-dependent apps (WhatsApp, Spotify, Maps, Chrome, etc. — excluding offline apps like Samsung Notes)*
  * Wi-Fi network → *Disconnected*
* **Then:** Mobile data → *On*
* **When routine ends:** Mobile data → *Off* (Reverts when the app is closed)

---

### 2. Commute & Reachability Routines (Emergency & WhatsApp Calls)

#### 🛣️ Weekday Commute — Sunday to Wednesday
* **If:**
  * Wi-Fi network → *Admin (Disconnected)*
  * Time period → *21:30 - 22:50 (Sunday, Monday, Tuesday, Wednesday)*
* **Then:** Mobile data → *On*

#### 🛣️ Weekday Commute — Thursday & Friday
* **If:**
  * Wi-Fi network → *Admin (Disconnected)*
  * Time period → *17:30 - 18:50 (Thursday, Friday)*
* **Then:** Mobile data → *On*

#### 🏋️ Weekend Gym Commute — Saturday
* **If:**
  * Wi-Fi network → *Home Wi-Fi (Disconnected)*
  * Time period → *13:00 - 19:00 (Saturday)*
* **Then:** Mobile data → *On*

---

### 3. Sleep, Charging & Battery Protection

#### 😴 Daytime Sleep & Slow Charging (`Uyurken Fast Charging Yapma`)
* **If:**
  * Charging status → *Charging*
  * Time period → *Daytime sleep schedule*
* **Then:**
  * Fast charging → *Off*
  * Power saving → *On*
  * Always On Display → *Off*
  * Adaptive brightness → *Off* & Brightness → *5%*
  * Sound mode and volume → *Mute*
  * Auto sync → *Off*
  * Mobile data → *Off*

#### 🪫 Critical Battery Protection (`Battery Level Under 35% Save Power`)
* **If:** Battery level → *Below 35%*
* **Then:** Power saving → *On*

---

### 4. Gym & Daily Utilities

#### 🚪 Gym Access Gate (`MAC+ Opened Bluetooth Off`)
* **If:** App opened → *MAC+*
* **Then:** Bluetooth → *Off*

#### 🗑️ Gallery Trash Cleanup Reminder
* **If:** Time period → *Scheduled day and time*
* **Then:** Show custom notification → *"Empty Gallery Trash"*

---

## 🛠️ System & App-Level Optimizations

* **Spotify Background Execution:** `Settings > Apps > Spotify > Battery > Unrestricted` (Prevents audio dropouts when the screen is locked).
* **WhatsApp Auto-Download Disabled:** Disabled automatic downloads for photos and videos across *Mobile data*, *Wi-Fi*, and *Roaming* under `WhatsApp > Settings > Storage and data > Media auto-download`.
* **Automatic Screenshot Cleanup:**
  * System setting: `Settings > Advanced features > Screenshots and screen recorder > Delete after sharing (On)`.
  * **MacroDroid Macro:** *Trigger:* `Screen Off` → *Action:* `File Operation > Delete (DCIM/Screenshots/*)`.
