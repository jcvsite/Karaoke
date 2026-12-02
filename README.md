<p align="center">
  <img src="screenshots/app-icon.png" alt="JCV Karaoke Pro" width="120"/>
</p>

<h1 align="center">JCV Karaoke Pro</h1>

<p align="center">
  A karaoke player for <strong>Android phones, tablets and Android TV</strong>.<br/>
  Song-number keypad, classic lyric wipe, guests reserve from their phones, and a TV app that mirrors the Stage.
</p>

<p align="center">
  <a href="https://github.com/jcvsite/Karaoke/releases/latest"><img src="https://img.shields.io/github/v/release/jcvsite/Karaoke?label=Download&color=C5A059" alt="Download"></a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 7.0+">
  <img src="https://img.shields.io/badge/Use-personal%2C%20non--commercial-555" alt="Personal, non-commercial">
</p>

<p align="center">
  <img src="screenshots/00-overview.jpg" alt="Host phone, TV Viewer and a guest phone in one karaoke room" width="900"/>
</p>

> **Android only for now.** This release runs on Android phones, tablets and Android TV / Google TV. It does **not** run on Samsung (Tizen), LG (webOS), Hisense / Toshiba (VIDAA), Roku or Apple TV. **Windows, iPhone / iPad and Mac versions are in testing**, and a **TV Viewer for Samsung (Tizen) and LG (webOS) TVs is in the works**. Neither is part of this release yet. See [Will it work on my TV?](#-will-it-work-on-my-tv)

---

## 🏠 How a karaoke room works

```mermaid
flowchart LR
    subgraph wifi["Same Wi-Fi"]
        host["🎤 <b>JCV Karaoke Pro</b><br/>Host phone, tablet or TV box<br/><i>songs · sound · mic score</i>"]
        tv["📺 <b>JCV Karaoke Viewer</b><br/>Android TV box or stick<br/><i>lyrics · background · sound</i>"]
        guest["📱 Guest phones<br/><i>browser, nothing to install</i>"]
        ctrl["🎮 Remote / Karaoke Pad<br/><i>Room API, ESP32</i>"]
    end
    host -- "Stage: lyrics, sound, background" --> tv
    guest -- "reserve songs" --> host
    ctrl -- "keys, playback" --> host
    host -. "first start: song library" .-> cloud[("☁️ Karaoke Cloud")]
```

- The **Host** plays the songs. Everything else connects to it.
- The **TV** only shows the Host's Stage, so an old, cheap TV stick is enough.
- **Guests** scan the room QR code and reserve from their browser.
- Only the Host needs internet, for the first download and updates. The room itself runs on the local Wi-Fi.

---

## 📦 Which file do I download?

Open **[Releases → Latest](https://github.com/jcvsite/Karaoke/releases/latest)** and pick **one** file under *Assets*.

There are two apps:

| App | What it does | Install it on |
|---|---|---|
| 🎤 **JCV Karaoke Pro** (`jcv-karaoke-…apk`) | The whole karaoke system: songs, instruments, mic score, equalizer, and the room that phones and TVs join. | Your phone or tablet, or a newer Android TV box (2 GB RAM or more) |
| 📺 **JCV Karaoke Viewer** (`jcv-karaoke-viewer-…apk`) | Shows the Host's Stage on a TV: the number being keyed in, the lyrics, the room's sound and background. It plays nothing by itself. | Any Android TV box or stick, even an old one with 1 GB RAM |

Each app comes in three builds. Pick the one for your device:

| File ends in | For |
|---|---|
| `-arm64-v8a.apk` | **Most phones and tablets** (2017 and newer), newer Android TV boxes |
| `-armeabi-v7a.apk` | **Most TV boxes and sticks** (Mi Box, Mi TV Stick and similar), older 32-bit phones. Works on 64-bit devices too. |
| `-x86_64.apk` | Emulators and some Chromebooks |

Not sure? Phone → `arm64-v8a`. TV box or stick → `armeabi-v7a`.

```mermaid
flowchart TD
    start{"What are you installing on?"}
    start -->|"Phone or tablet"| p["<b>JCV Karaoke Pro</b><br/>jcv-karaoke-…-arm64-v8a.apk"]
    start -->|"TV showing a Host phone's Stage"| v["<b>JCV Karaoke Viewer</b><br/>jcv-karaoke-viewer-…-armeabi-v7a.apk"]
    start -->|"TV box running everything<br/>(2 GB RAM or more)"| h["<b>JCV Karaoke Pro</b><br/>jcv-karaoke-…-arm64-v8a.apk<br/>(armeabi-v7a if it won't install)"]
    start -->|"Samsung / LG TV"| n["Not yet: plug in an<br/>Android TV stick, then the Viewer"]
```

---

## 📱 Install on an Android phone or tablet

1. On the phone, open **[Releases → Latest](https://github.com/jcvsite/Karaoke/releases/latest)** and tap `jcv-karaoke-<version>-arm64-v8a.apk` under *Assets*.
2. When the download finishes, tap it (or open it from **Files › Downloads**).
3. If Android says the browser or Files app **isn't allowed to install apps**, tap **Settings**, turn on **Allow from this source**, then go back.
4. Tap **Install**.
5. If **Google Play Protect** warns about an unknown app, tap **More details › Install anyway**. The app is not on the Play Store, so Play Protect doesn't know it yet.
6. Open **JCV Karaoke Pro** and allow the permissions it asks for (storage for your songs, microphone for the score and "Hear my voice").

To update later: install the newer file the same way. Your songs and settings stay.

---

## 📺 Install on an Android TV, Google TV box or stick

The TV needs **Android TV or Google TV** (check: **Settings › Device Preferences › About** shows an Android version). Install **JCV Karaoke Viewer** to use the TV as the Stage screen of a Host phone, or **JCV Karaoke Pro** to run the whole karaoke on a newer box.

### Option A: with the Downloader app (no computer needed)

1. On the TV, open the **Google Play Store**, search for **Downloader** (by AFTVnews) and install it.
2. Allow it to install apps: **Settings › Device Preferences › Security & restrictions › Unknown sources** → turn on **Downloader**. (On Google TV: **Settings › System › About**, click **Android TV OS build** seven times to turn on developer options, then **Settings › Apps › Security & restrictions › Unknown sources**.)
3. Open **Downloader**, type `https://github.com/jcvsite/Karaoke/releases/latest` and press **Go**.
4. Scroll to *Assets* and click `jcv-karaoke-viewer-<version>-armeabi-v7a.apk`.
5. When it finishes, click **Install**, then **Done**. Downloader offers to delete the APK file afterwards. That's fine.

### Option B: with a USB stick

1. On a computer, download the APK file from **[Releases → Latest](https://github.com/jcvsite/Karaoke/releases/latest)** and copy it to a USB stick.
2. Plug the stick into the TV box.
3. Open it with a file manager on the TV (for example **File Commander** or **X-plore** from the Play Store), click the APK and **Install**. Allow the file manager under **Unknown sources** if asked (see Option A, step 2).

### Updates on the TV

You don't have to repeat this. The Viewer checks for a newer version itself and asks to install it **between songs**. The Host can also push it: **Settings › Room — phones and TVs › Who's connected › Send update to TV**.

---

## 🎤 First start

**On the Host (JCV Karaoke Pro):**

1. Open the app. The first start downloads the song library and sounds. Use **Wi-Fi**: the first part is ready in a few minutes and the rest keeps downloading in the background (a progress chip shows on Home).
2. Key in a song number, or search by title or singer, and press **Play**.

**Adding a TV (JCV Karaoke Viewer):**

1. Put the Host and the TV on the **same Wi-Fi**.
2. On the Host, turn on **Let phones and TVs join** (**Controls**, or **Settings › Room — phones and TVs**).
3. Open **JCV Karaoke Viewer** on the TV. It finds the Host by itself (or type the Host's address and room code), and the Host approves the TV once.
4. The TV now shows what the Host sings: the number being keyed in, the lyrics in time, the background and, if you turn it on, the room's sound.

**Guests:** they scan the room QR code on the Host with their phone camera to reserve songs from the browser. Nothing to install.

---

## ❓ Will it work on my TV?

| Your TV / device | Works? | What to do |
|---|---|---|
| **Android TV / Google TV** (Sony, TCL, Xiaomi, Philips, Hisense Android models…) | ✅ Yes | Install the Viewer (or the full app on a box with 2 GB+ RAM) |
| **Android TV box or stick** (Mi Box, Mi TV Stick, Chromecast with Google TV, Nvidia Shield…) | ✅ Yes | `armeabi-v7a` Viewer works on all of them |
| Amazon **Fire TV** (Fire OS) | ⚠️ Not tested | Fire OS is based on Android, so sideloading may work, but it isn't supported |
| **Samsung** smart TV (Tizen) | 🛠 Viewer in the works | For now, plug in an Android TV stick or box via HDMI |
| **LG** smart TV (webOS) | 🛠 Viewer in the works | For now, plug in an Android TV stick or box via HDMI |
| Hisense / Toshiba **VIDAA**, **Roku**, **Apple TV** | ❌ No | Plug in an Android TV stick or box via HDMI |
| Android **5 or 6** TV boxes | ❌ No | Too old for the app (Android 7.0 or newer is needed) |
| iPhone, iPad, Windows, Mac | 🧪 In testing | Not in this release yet; use an Android phone or tablet for now |

A low-cost Android TV stick (1 GB RAM is enough for the Viewer) turns any HDMI TV into the karaoke screen.

---

## ✅ Requirements

| | JCV Karaoke Pro (Host) | JCV Karaoke Viewer (TV) |
|---|---|---|
| Android | 7.0 or newer | 7.0 or newer |
| Devices | Phones, tablets, newer Android TV boxes | Any Android TV box, stick or Google TV |
| RAM | 2 GB or more recommended on TV boxes | 1 GB is enough |
| Storage | 1 GB+ for the song library | ~20 MB |
| Network | Wi-Fi for the first download and for TVs / guests | Same Wi-Fi as the Host |
| App size | ~45–48 MB | ~18–20 MB |

---

## ✨ Highlights

- **🔢 Song-number Find:** karaoke-bar keypad, title / singer search, genre, language, decade and country filters
- **📜 Stage lyrics:** left-to-right wipe in 12 colours (solid gold by default, or a gradient), an outline that turns white as the words fill, lyric flow effects (spark, shooting light, laser, fire), count-in and interlude cards
- **🎵 Sound:** melody guide, 10-band equalizer, reverb / echo, SoundFonts (.sf2 / .sf3) for MIDI songs, mic score
- **📡 Room:** guests reserve from their phone browser; a remote phone or tablet can run the Host
- **📺 TV Viewer:** mirrors the Stage, the room's sound and background; follows the Host's lyric size or uses its own; smooth on slow boxes, even over a moving background video; updates itself
- **🌏 Languages:** English, Filipino, Cebuano, Ilokano, Hiligaynon
- **🎨 Themes & effects:** themes, visualizers, title card, background photos and videos

<table>
  <tr>
    <td align="center" width="33%"><img src="screenshots/01-find-home.png" alt="Find: song-number keypad" width="250"/><br/><b>Find</b></td>
    <td align="center" width="33%"><img src="screenshots/02-stage-lyrics.png" alt="Stage lyrics" width="250"/><br/><b>Stage</b></td>
    <td align="center" width="33%"><img src="screenshots/09-guest-keypad.png" alt="Guest phone reserving a song" width="250"/><br/><b>Guest phone</b></td>
  </tr>
</table>

<p align="center">
  <img src="screenshots/11-viewer-idle.png" alt="TV Viewer" width="720"/><br/>
  <sub>JCV Karaoke Viewer on an Android TV box</sub>
</p>

More: **[www.jcvsite.com/app/kar](https://www.jcvsite.com/app/kar/)**

---

## 🎮 Build your own controller

Every Host has an open API on the room's Wi-Fi: join the room, search songs, reserve, control playback and follow the lyrics. Use it for a tablet dashboard, a Home Assistant button or a hardware keypad.

- **Room API:** [www.jcvsite.com/app/kar/api.html](https://www.jcvsite.com/app/kar/api.html)
- **Karaoke Pad (ESP32, Bluetooth or Wi-Fi):** [www.jcvsite.com/app/kar/esp32.html](https://www.jcvsite.com/app/kar/esp32.html) · firmware: [jcvsite/Karaoke_ESP32_Controller](https://github.com/jcvsite/Karaoke_ESP32_Controller)

---

## 🛠 Troubleshooting

- **"App not installed"**: you picked the wrong build for the device. Try `armeabi-v7a`, which works almost everywhere. If an older version is installed from another source, uninstall it first.
- **The TV doesn't find the Host**: both must be on the same Wi-Fi (not a guest network), and **Let phones and TVs join** must be on. You can also type the Host's address and room code on the TV.
- **No sound on the TV**: the room's sound plays from the Host by default. Turn on **Sound on this TV** in the Viewer if the speakers are on the TV.
- **Choppy lyrics on an old TV box**: set the Viewer's effects to **Light** (the Auto setting does this on slow boxes by itself). Light also leaves the visualizer off, which helps the most. Still choppy? In the Viewer's **Effect details**, turn off **Beat pulse** and **Background motion**. Running JCV Karaoke Pro itself on a TV box: **Settings › Stage › Visualizer › On this screen** (Auto) leaves it off there, and the TVs still get it.

Please report problems in **[Issues](https://github.com/jcvsite/Karaoke/issues)** with your device model, Android version and what you did.

---

## ⚖️ Legal

Free for **personal, non-commercial** use. No ads, no sales. Song lyrics and music belong to their owners. Audio engine: **BASS / BASSMIDI / BASS_FX** © Un4seen Developments Ltd, used under its non-commercial licence.

## ❤️ Support

Made by **JC Villalon** ([@jcvsite](https://github.com/jcvsite)). Provided "as is". If you enjoy it: [Buy Me a Coffee](https://coff.ee/jcvsite) · [PayPal](https://paypal.me/jcvsite)
