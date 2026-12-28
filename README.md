**English** | [Português (Brasil)](README.pt-BR.md)

# Balburdia for Android

Official public distribution repository for the **Balburdia** Android client (`.apk`).

This repository is dedicated exclusively to **releases, installation guides, and built-in app updates**. No source code is stored here.

- **Download Latest Release:** [github.com/balburdia-project/balburdia-apk-release/releases/latest](https://github.com/balburdia-project/balburdia-apk-release/releases/latest)
- **Package ID:** `br.com.tsnunes.balburdia`
- **Minimum Requirement:** Android 8.0 (API 26) or newer
- **Compatibility:** Official Balburdia server (`https://balburdia.tsnunes.com.br`) and any self-hosted Balburdia instance

---

## Important Installation Warning

> [!WARNING]
> **Security alerts during installation are normal.**
> Because the Balburdia APK is distributed directly through GitHub Releases rather than the Google Play Store, Android, your browser, or built-in scanners (such as **Google Play Protect**, Samsung, Xiaomi/HyperOS, or Motorola security checks) may display warnings like *"File might be harmful"*, *"Unknown app"*, *"Unrecognized developer"*, or *"Install unknown apps"*.
>
> This happens automatically for apps installed outside the Play Store and does not indicate a problem with the file. Always make sure you downloaded the `.apk` strictly from this official repository: [balburdia-project/balburdia-apk-release](https://github.com/balburdia-project/balburdia-apk-release/releases).

To proceed with installation when prompted:

1. Allow your browser or file manager under **Install unknown apps** when Android asks.
2. If **Google Play Protect** shows a warning card, tap **More details** and then **Install anyway**.

---

## Key Features

- **Collapsible Native Top Bar:** keeps the interface full-screen with a discreet pull-down tab centered at the top edge. Tap it to expand quick controls for switching servers, toggling call audio output, reloading, enabling Keep-Alive, checking permissions, and updating the app.
- **Speakerphone & Earpiece Switch:** 1-tap audio output toggle right inside the collapsible top bar to switch between **Speakerphone** and **Earpiece** during voice calls. Automatically respects connected Bluetooth or wired headsets and plays join/leave sound cues cleanly even when the phone is on silent or vibrate.
- **Multi-Server Support:** add, switch, and remove as many Balburdia servers as you want (`https://`, local/LAN `http://`, or bare domains). **Any server — including the default official server — can be removed** with a confirmation dialog. Sessions, cookies, and data remain isolated per server, and if no server is configured, a clean setup screen lets you add one directly.
- **Rich Android Notifications (`MessagingStyle`):**
  - Conversation-style grouped alerts (up to 6 messages per DM, group DM, or channel) instead of loose stacked lines.
  - Displays circular sender avatar, native timestamp, server name, and DM / Group / `#channel` context.
  - Dedicated high-priority incoming call channel with Balburdia's own call ringtone, vibration, and automatic cancellation when answered, declined, or ended.
  - Tapping a notification opens the corresponding conversation or channel directly.
- **View-Once Privacy & Screenshot Blocking:** native `FLAG_SECURE` protection automatically blocks screenshots, screen recordings, and Recents app thumbnails while any View-Once message (text, photo, video, audio, or document) is open, and turns off automatically when closed.
- **Native Camera & Clipboard Image Paste:** capture photos directly from the chat bar with a preview before sending (runtime camera permission requested only when used) and paste images directly from Android keyboards such as Gboard, Samsung Keyboard, and HyperOS.
- **Background Keep-Alive & Fast Reconnection:**
  - Optional manual **Keep-Alive** foreground service (persisted across restarts) plus automatic foreground service during active voice calls so connections stay alive with the screen locked.
  - Built-in shortcuts to grant notification permission and set battery usage to **Unrestricted**.
  - Instant resume reconnection when returning from the background or switching between Wi-Fi, mobile data, and VPN.
- **Smooth Keyboard & Fullscreen Playback:** filtered keyboard inset handling prevents suggestion/autofill bars from flickering or shifting the chat layout while typing, and fullscreen videos/streams support automatic rotation with hidden system bars.
- **Live Bilingual Sync:** automatically follows the language selected inside Balburdia (`en-US` or `pt-BR`) for native menus, dialogs, and notification channels.
- **Built-in GitHub Releases Auto-Updater:** checks this repository automatically when the app opens, shows an update badge inside the top bar when a newer release is available, downloads the `.apk` with progress tracking, and opens the Android installer directly.

> [!NOTE]
> Native Android screen sharing (`MediaProjection`) is not yet included because Android WebView does not expose `getDisplayMedia()`. It is planned for a future release.

---

## How to Install and Use

### 1. Download and Install
1. Open the [Latest Release](https://github.com/balburdia-project/balburdia-apk-release/releases/latest) page on your Android phone.
2. Under **Assets**, download the `.apk` file.
3. Open the downloaded file and approve the prompt for **Install unknown apps** (and **More details -> Install anyway** if Play Protect prompts).
4. Launch **Balburdia** from your home screen.

### 2. Using the Collapsible Top Bar
- When opened, the app runs full-screen with a small discreet tab at the top center.
- Tap the tab to reveal the native top bar, where you can:
  - **Switch or manage servers** (add custom/self-hosted servers or remove existing ones, including the official default server).
  - **Toggle Speaker / Earpiece** during voice calls with one tap.
  - **Enable or disable Keep-Alive** to maintain background connectivity when the screen is off.
  - **Open notification and battery optimization settings** quickly.
  - **Reload** the active server view or **check for app updates**.
- Tap the collapse control to tuck the bar back into the top tab for maximum screen space.

### 3. Adding or Removing Servers
1. Expand the top bar and open the **Servers** selector.
2. Tap to add a server by entering a friendly name and address (for example `chat.yourdomain.com`, `https://chat.yourdomain.com`, or `http://192.168.0.10:8080`).
3. To remove any saved server (including the default official server), tap the remove option and confirm.

### 4. Recommended Settings (Notifications & Calls)
For reliable background notifications and uninterrupted voice calls on Android:
1. Allow **Notifications** when prompted (or via the shortcut inside the top bar).
2. Set Balburdia battery usage to **Unrestricted** (no battery optimization) so the OS does not kill background connections or calls.

### 5. Updating the App
- Whenever a new version is published in this repository, an update indicator appears on the top bar tab.
- Open the top bar, tap **Updates**, download the new `.apk`, and confirm installation. Keep installing updates from this same repository so your saved servers and sessions are preserved seamlessly.

---

## Ecosystem Links

| Component | Description | Link |
| :--- | :--- | :--- |
| **Balburdia Server** | Signaling, rooms, and media backend | Private |
| **Balburdia HA** | High availability proxy, failover, sync, and Docker/Portainer updater | [balburdia-HA](https://github.com/balburdia-project/balburdia-HA) |
| **Balburdia Desktop** | Native Windows and Linux client installers | [balburdia-releases](https://github.com/balburdia-project/balburdia-releases) |
| **Balburdia Mobile** | Android APK releases and auto-updater | [balburdia-apk-release](https://github.com/balburdia-project/balburdia-apk-release) |
| **Plugins** | Official plugins and Marketplace catalog | [balburdia-plugins](https://github.com/balburdia-project/balburdia-plugins) |
| **Documentation** | Guides, architecture, and setup tutorials | [balburdia-docs](https://github.com/balburdia-project/balburdia-docs) |
