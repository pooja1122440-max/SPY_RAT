WhaleRAT (Modified README)

<div align="center">
  <img src="images/logo.png" alt="WhaleRAT Logo" width="600">

  <h1>WhaleRAT</h1>
  <h3>Telegram & Web-Based Android Remote Administration Tool</h3>

  <a href="https://t.me/FIREBASE_KING">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Support" height="50" width="200">
  </a>
</div>

<p align="center">
<a href="https://github.com/BBRAAZZIL/WhaleRAT/stargazers"><img src="https://img.shields.io/github/stars/BBRAAZZIL/WhaleRAT?style=for-the-badge&logo=github&color=yellow" alt="Stars"/></a> <a href="https://github.com/BBRAAZZIL/WhaleRAT/forks"><img src="https://img.shields.io/github/forks/BBRAAZZIL/WhaleRAT?style=for-the-badge&logo=github&color=blue" alt="Forks"/></a>
<img src="https://komarev.com/ghpvc/?username=BBRAAZZIL&repo=WhaleRAT&style=for-the-badge&color=brightgreen&label=VIEWS" alt="Views"/>
</p>
</div>

---

🐋 What is WhaleRAT?

WhaleRAT is a A powerful Android RAT developed for defensive security testing and no port forwarding. Developed by <a href="https://github.com/BBRAAZZIL">@BBRAAZZIL</a>

1. Telegram Bot — issue commands, receive data, and get real-time alerts directly inside Telegram.
2. Web Dashboard — a full-featured browser-based UI for managing multiple devices simultaneously, viewing live feeds, logs, galleries, and more.

---

✨ Features

Category Capability
📡 Connectivity WebSocket-based persistent device connection; auto-reconnect
📲 Telegram Control Full bot interface — send commands, receive files, media, and alerts
🖥️ Web C2 Panel Real-time dashboard with device list, log viewer, gallery, maps
📸 Camera Capture selfie / back-camera frames on demand
🎥 Screen Live screen streaming and screen recording (front/back)
🎙️ Audio Record microphone audio for a specified duration
📍 GPS Retrieve device GPS coordinates with Google Maps link
📨 SMS Dump all SMS, intercept new incoming messages
📞 Call Logs Full call history with caller name, number, duration, type
👤 Contacts Export full contacts list
📋 Clipboard Read clipboard content
📁 File Manager Browse, download, and manage on-device files
🖼️ Gallery Grab Auto-grab DCIM / gallery images
📱 Installed Apps List all installed applications
⌨️ Keylogger Toggle on/off key-event capture
🔒 Lock Screen Lock device remotely
📳 Vibrate Trigger device vibration
🔔 Notifications Clear all notifications remotely
🗑️ Wipe Factory-reset the device (requires confirmation)
🔑 WebAuthn Auth Passkey-based login for the web panel
🏷️ Device Tags Nickname and tag devices for easy identification
📊 Persistent Logs JSONL log file with 7-day retention, deduplication, auto-compact
🌗 Light/Dark UI Web panel supports both themes

---

<br>

🚀 Installation

1. Fork the Repository

1. Click the Fork button at the top-right of BBRAAZZIL/WhaleRAT to create a copy of this repository in your own GitHub account.
2. Open your forked repository on GitHub.

2. ⚙️ Configuration

In your forked repository, open config.json (click the pencil/edit icon) and update the values before deploying:

```json
{
  "BOT_TOKEN":      "YOUR_TELEGRAM_BOT_TOKEN",
  "ADMIN_ID":       "YOUR_TELEGRAM_USER_ID",
  "PORT":           8080,
  "ADMIN_CODE":     "your_panel_login_code",
  "ADMIN_USERNAME": "your_panel_username"
}
```

Field Description
BOT_TOKEN Create a bot with @BotFather and paste the token here
ADMIN_ID Your Telegram user ID (get it from @userinfobot) — only this ID can issue bot commands
PORT HTTP port the server listens on (Railway injects PORT env var automatically — see below)
ADMIN_CODE Password for the web panel login
ADMIN_USERNAME Username for the web panel login

---

🚂 Deploy to Railway

Railway is the easiest way to get WhaleRAT running on a public URL — no server setup, no port forwarding.

Step 1 — Create a Railway account

Go to railway.app and sign up (GitHub login recommended).

Step 2 — New Project from GitHub

1. Click New Project → Deploy from GitHub repo
2. Connect your GitHub account and select your fork of this repo
3. Railway auto-detects Node.js and uses npm start (from package.json)

Step 3 — Generate a Public Domain

Go to your service → Settings → Networking → Generate Domain.
You'll get a URL like https://your-app.up.railway.app.

Step 4 — Set the Server URL in the APK

The APK needs to point to your Railway URL before you install it on a device. Go to MT Manager on APKMirror and download the APK — this will be our free APK editor to configure the server URL.

[!NOTE]
MT Manager runs on Android. Do this step on an Android phone or emulator.

How to edit the APK with MT Manager:

1. Go to MT Manager on APKMirror, download the APK, and install it on your Android device
2. Download prebuild-drop.apk from the v1.0.0 release and copy it to your Android device
3. Open MT Manager → navigate to prebuild-drop.apk → tap it → choose "View"
4. Inside the APK, find and open the file assets/config.json
5. You'll see this:
   ```json
   {
     "server_url": "Your-Server-URL-From-RAILWAY.COM",
     "webview_url": "https://google.com/"
   }
   ```
6. Edit both values:
   · server_url → your Railway URL (e.g. https://your-app.up.railway.app/)
   · webview_url → the page shown inside the app as a decoy (can be any website, e.g. https://google.com/)
7. Save the file — MT Manager will ask to auto-sign the APK → tap Yes
8. Install the modified APK on your target test device

[!TIP]
Want to build your own APK? The full Android app source code is available at APP Source. You can open it in Android Studio, update app/src/main/assets/config.json, and build a custom APK directly.

---

Step 6 — Verify deployment

Visit https://your-app.up.railway.app — you should see the WhaleRAT login page.
Send /start to your Telegram bot to verify it's polling correctly.

[!NOTE]
Railway's free tier (Hobby plan) provides 500 execution hours/month. For persistent 24/7 uptime, upgrade to the Pro plan or use a paid tier.

---

<details>
<summary>🤖 Telegram Bot Commands</summary>

<br>

Once the bot is running, message it from your authorised Telegram account:

Command Description
/start Show welcome message and bot status
/devices List all connected/known devices
(device selected) Interactive menu per device
📸 Screenshot Capture screen
📍 GPS Get live location
📨 SMS Dump SMS inbox
📞 Calls Get call log
👤 Contacts Export contacts
🎥 Rec Video Record video (front/back, N seconds)
🎙️ Rec Audio Record microphone audio
🖥️ Screen Rec Record screen
📋 Clipboard Read clipboard
📁 Files Browse file system
🖼️ Gallery Grab DCIM photos
📱 Apps List installed apps
⌨️ Keylog ON/OFF Toggle keystroke capture
🔒 Lock Lock the device screen
📳 Vibrate Trigger vibration
🔔 Clear Notifs Clear all notifications
🏷️ Nickname Assign a name to a device
🗑️ Wipe Data Factory reset (requires confirmation)

</details>

[!WARNING]
The bot only responds to messages from the ADMIN_ID configured in config.json. All other users are silently ignored.

---

🌐 Web Dashboard

The web panel is accessible at https://your-domain/ after logging in at /login.

Sections:

· Device List (Sidebar) — shows all devices with online/offline status, battery, model
· Log Viewer — real-time scrolling log per device
· Gallery — received images and camera frames
· Screenshot Gallery — screenshots organized by device
· Screen Recording — recorded video files
· Audio Files — microphone recordings
· File Browser — (/files) browse and download device filesystem
· Maps — GPS location rendered on Leaflet map
· Admin Panel — (/admin) settings, log management, WebAuthn passkey registration

Authentication:

· Session-based login with ADMIN_USERNAME + ADMIN_CODE
· Optional WebAuthn passkey (biometric / hardware key) via @simplewebauthn/server

---

🐋 WhaleRAT Pro

The free build in this repo is the limited functional core. WhaleRAT Pro is for people who need the parts that actually matter in the field:

· Stealthier persistence — survives reboots, uninstallation
· Antivirus bypass surface — reduced foreground footprint, quieter permission prompts, hide from launcher/app list
· Tighter C2 hygiene — more heavy UI Controls
· Custom modules on request — tell me what you need and we scope it

No pressure either way — using this repo for free forever is completely fine. Pro just exists because people asked.

---

📡 Support, Guides & WhaleRAT Pro

Channel Where
✈️ Telegram @FIREBASE_KING — fastest, DM open
🌐 Website t.me/FIREBASE_KING — contact via Telegram

---

🛑 Disclaimer & Legal Warning

[!CAUTION]
Whale RAT is intended exclusively for authorized security research, academic studies, and defensive engineering.

Using this software against targets without explicit, prior, written consent is strictly illegal and subject to severe criminal liability under applicable law (CFAA, Computer Misuse Act, IT Act, etc.). The developers assume zero responsibility for misuse, damage, or malicious actions executed via this codebase. You are solely responsible for how you use it.

---

📄 License

This project is open-source and distributed under the MIT License.

---

<div align="center">

Made with ❤️ by <a href="https://github.com/BBRAAZZIL">@BBRAAZZIL</a>

</div>

---

hide from launcher/app list
- **Tighter C2 hygiene** — more heavy UI Controls
- **Custom modules on request** — tell me what you need and we scope it

**No pressure either way — using this repo for free forever is completely fine. Pro just exists because people asked.**

---

### 📡 Support, Guides & WhaleRAT Pro

| Channel | Where |
|---|---|
| ✈️ **Telegram** | [@zidhuxd](https://t.me/zidhuxd) — fastest, DM open |
| 🌐 **Website** | [zidhuxd.com/contact](https://zidhuxd.com/contact) — form, if Telegram isn't your thing |

---

## 🛑 Disclaimer & Legal Warning

> [!CAUTION]
> **Whale RAT is intended exclusively for authorized security research, academic studies, and defensive engineering.**
>
> Using this software against targets without explicit, prior, written consent is **strictly illegal** and subject to severe criminal liability under applicable law (CFAA, Computer Misuse Act, IT Act, etc.). The developers assume **zero responsibility** for misuse, damage, or malicious actions executed via this codebase. **You are solely responsible for how you use it.**

---

## 📄 License

This project is open-source and distributed under the [MIT License](LICENSE).

---

<div align="center">

Made with ❤️ by <a href="https://github.com/zidhuxdev">Sidharth S ( @zidhuxd )</a>

</div>
