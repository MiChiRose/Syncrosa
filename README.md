# Syncrosa 🎵🤖 (AI + Media Fixer)

<div align="center">
  <img src="app_logo.png" alt="Syncrosa Logo" width="120" />
  <p><b>The ultimate power-tool for managing and creating Apple Music & iTunes playlists using AI.</b></p>
  <p align="center">
  <img src="https://img.shields.io/badge/Swift-SwiftUI-orange" alt="Swift / SwiftUI" />
  <img src="https://img.shields.io/badge/Objective--C-Legacy%20Pro-blue" alt="Objective-C" />
  <img src="https://img.shields.io/badge/Python-Legacy%20Stable-blue" alt="Python" />
  <img src="https://img.shields.io/badge/macOS-Sonoma%20to%20Mavericks-black" alt="macOS" />
  <img src="https://img.shields.io/badge/AI-Gemini%20%7C%20Groq%20%7C%20OpenRouter-brightgreen" alt="AI providers" />
  <img src="https://img.shields.io/badge/license-MIT-lightgrey" alt="license" />
</p>
</div>

Welcome to the central hub for the **Syncrosa** ecosystem. This repository serves as the landing page and documentation hub for the project.

## What Syncrosa Is For

Syncrosa is a practical toolkit for people who still care about local music libraries, iTunes/Music collections, old iPods, and Macs from more than one era. It started life as **iGeniusAI**, then grew into a broader music-library assistant focused on keeping both modern Apple Silicon Macs and older Intel Macs useful.

In plain language: Syncrosa helps clean up the messy parts of a music library. It can find duplicate tracks, repair metadata, work with album covers, export playlists to USB drives, create playlists, keep recovery backups, and run safer long operations without assuming that every user lives entirely inside streaming services.

The project is intentionally split into separate app tracks because old Macs and new Macs need different engineering choices. The modern SwiftUI build targets current Apple Silicon machines, while the Objective-C/Cocoa build keeps support alive for vintage Intel Macs running OS X Mavericks and iTunes. The Python track remains as the original legacy version, but the main focus is now the SwiftUI and Objective-C apps.

The application is available in **three distinct versions**, tailored for different eras of Apple hardware.

---

## 🚀 The Applications

### 1. [syncrosa-swift](./syncrosa-swift) (Modern Apple Silicon)
A completely rewritten, native **SwiftUI** application designed exclusively for modern macOS (macOS 14 Sonoma and newer) running on Apple Silicon (M1/M2/M3/M4) chips.

- **Deep Music.app Integration:** Seamlessly interacts with the modern macOS Music application.
- **Liquid Glass UI:** A refreshed macOS 14+ interface with glassy controls, system Light/Dark appearance, and a native HUD notification system.
- **Advanced Security:** Uses macOS Keychain to securely store your API keys and employs Hardened Runtime for process safety.
- **Multi-Provider AI:** Supports generating playlists via Gemini, Groq, and OpenRouter (bypassing geo-blocks).
- **USB Export:** Transfer playlists directly to USB drives with format compatibility check and size optimization (.fitAvailable).
- **iPod Converter:** Rebuild ALAC losslessly and create clean M4A/AAC copies from other formats for older iPods without modifying originals.
- **10+ Languages:** Fully localized out of the box.

### 2. [syncrosa-objc](./syncrosa-objc) (Native Legacy Cocoa)
A native, high-performance rewrite of the legacy track, built from the ground up using **Objective-C** and **Cocoa** for vintage Intel Macs running OS X 10.9 Mavericks and newer.

- **Classic iTunes Support:** Interacts directly with the legacy iTunes application.
- **Backwards-Compatible SDK:** Compiled to run natively on classic systems while maintaining modern parity.
- **Secure Keychain Storage:** Separate Keychain item storage for each AI provider.
- **Resilient Network Layer:** Spawns curl subprocesses when system openssl is too old to establish TLS 1.2+ handshakes.
- **Mavericks-Safe Cocoa UI:** AppKit controls are kept compatible with OS X 10.9 and Xcode 6.2-era behavior.
- **USB Export Tab:** Native Cocoa control panel for copying files to USB drives.
- **iPod Converter:** Mavericks-safe CoreAudio repair for long or otherwise incompatible tracks, preserving ALAC without quality loss.

### 3. [syncrosa-python](./syncrosa-python) (Legacy Python Track)
The original stable version designed for vintage Macs running OS X 10.9 Mavericks through 10.13 High Sierra using system Python 2.7.x interpreter.

- **Stable Python Core:** The current stable build ensures 100% compatibility with older OS X versions.
- **Classic iTunes Support:** Interacts directly with the legacy iTunes application.
- **Resilient Network Layer:** Bypasses outdated OpenSSL 0.9.8 limitations on old Macs.

---

## ⚙️ Engineering Highlights
- **Native Performance:** Zero-dependency compilation tracks for both Modern (SwiftUI) and Legacy (Objective-C) builds.
- **Resilient Connectivity:** Custom network layer to bypass expired SSL certificates on vintage macOS.
- **Security-First:** Native Keychain integration and Hardened Runtime for process protection.
- **Zero Bloat:** Native codebases only—no Electron, no web-wrappers, just raw performance.

---

## 📥 How to Download & Run

You can find the compiled release versions in the [Releases](https://github.com/MiChiRose/Syncrosa/releases) section of this repository.

### Release Assets

| Download | Best for | Minimum macOS | Notes |
| --- | --- | --- | --- |
| [`Syncrosa_Cocoa_v3.7.2.dmg`](https://github.com/MiChiRose/Syncrosa/releases/download/v3.7.2/Syncrosa_Cocoa_v3.7.2.dmg) | Vintage Intel Macs, HDD systems, iTunes libraries | OS X 10.9 | Open the disk image and drag Syncrosa to Applications. |
| [`Syncrosa_Cocoa_v3.7.2.zip`](https://github.com/MiChiRose/Syncrosa/releases/download/v3.7.2/Syncrosa_Cocoa_v3.7.2.zip) | Cocoa ZIP download and updates from previous Cocoa versions | OS X 10.9 | Contains the same Cocoa app as the disk image. |
| `Syncrosa_Python_v3.4.8.zip` | Original legacy Python track | OS X 10.9 | Uses the system Python runtime where available; rebuilt as an aligned 3.4.8 maintenance package with the Syncrosa update service. |
| [`Syncrosa_SwiftUI_v3.7.0.zip`](https://github.com/MiChiRose/Syncrosa/releases/download/v3.7.0/Syncrosa_SwiftUI_v3.7.0.zip) | Modern Apple Silicon Macs | macOS 14 | Includes local track title editing with a preview and original file backups. |

Each release includes a `SHA256SUMS.txt` file alongside its packages.

### Latest Cocoa release 3.7.2

- Missing album lookup compares recording duration and album credits, and checks a second Apple storefront when the first yields no reliable match.
- Lyrics requests use the bundled TLS transport on legacy Macs.

Choose **Check for Updates** in the Syncrosa menu. Once the download is ready, choose **Open and Quit**, then drag Syncrosa to Applications in Finder.

### Running the Application (Important)
Because the application is distributed directly without an Apple Developer certificate (it uses ad-hoc signing), macOS Gatekeeper will block the first launch.

**To open the app for the first time:**
1. Open the Cocoa DMG and drag Syncrosa to Applications, or extract the ZIP archive.
2. **Right-click** (or Control-click) the application icon and select **"Open"**.
3. macOS will warn you about an unidentified developer. Click **"Open"** again in the warning dialog.
4. From then on, you can launch the app normally with a double-click!

---

## Correct Track Titles in a Folder

Open **Overview → Correct Track Titles**, choose a folder, then open the title editor. The preview shows the file path, the current title tag, and the draft title. Enter a title manually or use **Use File Names** to take the part after \`Artist - \`. Review the table and apply only when the new titles look right.

The editor works locally with common MP3, M4A, and FLAC tag layouts. It writes the Title tag without renaming the audio file or re-encoding the audio. Syncrosa keeps the original files and their paths in the backup folder. Music or iTunes may continue showing a cached title for a track that is already imported.

Expand **File Names and Other Tools** for file renaming and the other Folder Fixer operations.

## Continue Interrupted USB Exports

USB Export now checks the content of existing files before copying. Repeating an export reuses verified tracks, including compatible exports created by earlier versions, and transfers only new or changed content. Existing final files are preserved; incomplete copies stay separate from finished music files.

If the app closes unexpectedly, a drive disconnects, or you stop an export, open **Recovery Center**, reconnect the same drive, select the unfinished USB task, and choose **Resume**. Select the drive again when prompted. Syncrosa verifies the saved files and continues the remaining work. M3U/M3U8 files contain only verified completed tracks, including when a transfer stops partway through.

Recovery records are kept separately for each operation, so starting another tool does not erase an earlier interrupted task. Other tools retain their backup links and available undo packages. Removing a recovery record removes only that record; source music, completed USB files, and backups remain intact.

## Metadata Repair Safeguards

The native SwiftUI and Cocoa repair tools fill only missing selected fields and preserve existing tags and lyrics. Fields are checked again immediately before writing, so edits made while a lookup is running are retained. Album merging remains an explicit operation; the Cocoa repair flow defaults to keeping existing album names.

Catalog matching compares the full title, artist and known album across multiple results. Live, remix and remaster labels are preserved. Conflicting editions are skipped rather than chosen by search rank. Completion reports distinguish changed tracks, skipped tracks, missing matches and errors; history counts tracks actually changed, including partial failures.

## ✨ Modern SwiftUI App Guide

### Use your own AI assistant with the entire music library

Both native apps can export **every readable library track** as JSON, without the built-in AI playlist sampling limit. This workflow requires **no Syncrosa API key**: use a free assistant or an agent covered by your own subscription. Built-in provider integration remains optional; provider availability, free quotas, and account requirements are set by the provider.

1. Open **iTunes Media Fixer / Media Fixer** and choose **Export Library JSON**. The result reports the number of readable tracks exported; if it is lower than the library count, check Music/iTunes and export again.
2. Give the JSON file to your assistant along with a request such as: “Choose 30 tracks for a relaxed night drive from this whole catalog. Follow `instructions` and return only the `selectionExample` JSON format.”
3. Save the assistant's reply as a separate `.json` file. It should contain a playlist name and the exact IDs in the desired listening order:

```json
{"playlistName":"Night Drive","trackIDs":["A1B2C3D4E5F67890","0123456789ABCDEF"]}
```

4. Choose **Import AI Playlist / Import Playlist JSON**, select the reply, and review the playlist name and replacement confirmation. Syncrosa checks every ID against the current library; malformed or unknown IDs stop the import before replacing a playlist. Duplicate IDs are removed while retaining the assistant's order.

The export contains catalog metadata, not audio files, local file paths, or API keys. The file itself is not uploaded by Syncrosa; you choose whether and where to share it. Import the assistant's selection rather than the original catalog export. If tracks have been removed since export, create a fresh export and ask the assistant to revise its selection.

The SwiftUI build is the modern Syncrosa experience for macOS 14+ on Apple Silicon. Screenshots below use the English interface; you can switch the app language at any time in **Settings**.

<details>
<summary><b>1. Overview & Library Status</b></summary>

Open **Overview** first to check the current Music library state and the safety mode before starting any operation.

1. **Library** shows how many tracks Syncrosa can currently read from Music.app.
2. **Only Local Mode** lets you skip online metadata lookups and work only with local files/library data.
3. **Quick Actions** can refresh Music.app detection, open Library Doctor, or reopen the first-launch setup.
4. **Current Safeguards** summarizes protections such as empty-library blocking and chunked long-running scans.

<img src="readme-assets/swiftui/overview.jpeg" alt="Syncrosa SwiftUI Overview" width="820" />

</details>

<details>
<summary><b>2. Language, API Provider & Safe Defaults</b></summary>

Use **Settings** to choose the interface language, configure an AI provider, and control safer offline behavior.

1. Select your preferred language from **Select Language**.
2. Choose **Gemini**, **Groq**, or **OpenRouter** as the AI provider.
3. Select a model, paste your API key, then click **Validate & Save Key**.
4. Enable **Only Local Mode** when you want Syncrosa to avoid online metadata lookups.
5. Open **Operation History** when you want to review previous operations by feature.

<img src="readme-assets/swiftui/settings.jpeg" alt="Syncrosa SwiftUI Settings" width="820" />

</details>

<details>
<summary><b>3. AI Playlist Access</b></summary>

The **AI Playlist** tab requires a validated API key and a readable Music library. If the app cannot safely start playlist generation yet, it blocks the tab and tells you what to fix first.

1. If you see **API Key Required**, open **Settings** and validate a provider key.
2. If Music.app has no readable tracks, refresh Music from **Overview** or add tracks to the library first.
3. After setup is complete, enter a playlist name, describe the mood, choose the track count, and generate the playlist.

<img src="readme-assets/swiftui/api-key-required.jpeg" alt="Syncrosa SwiftUI API Key Required screen" width="820" />

</details>

<details>
<summary><b>4. Folder Fixer & Filename Cleanup</b></summary>

Use **Folder Fixer** for music files on disk. It works on a selected folder rather than directly inside Music.app.

1. Choose which tags Syncrosa is allowed to update.
2. Click **Select Folder** and pick the folder containing your music files.
3. Use **Fix All Files** to restore selected metadata fields.
4. Use **Clean Filenames** as a separate process when you want filename cleanup, including underscore-to-space normalization.
5. Keep **Download album covers into the folder** enabled when cover files should be saved next to the tracks.

<img src="readme-assets/swiftui/folder-fixer.jpeg" alt="Syncrosa SwiftUI Folder Fixer" width="820" />

</details>

<details>
<summary><b>5. Info Eraser</b></summary>

**Info Eraser** is intentionally separate because it is destructive. It removes embedded song information and artwork from local music files only; it does not operate directly on Music.app or iTunes libraries.

1. Work on a copied folder whenever possible.
2. Click **Select Folder** and review the detected supported files.
3. Click **Backup Original Info** before erasing metadata.
4. Click **Erase Info** only after confirming the warning dialog.
5. Use **Restore Info** if you need to restore metadata from the sidecar backup created by Syncrosa.

<img src="readme-assets/swiftui/info-eraser.jpeg" alt="Syncrosa SwiftUI Info Eraser" width="820" />

</details>

---

## 🌟 Legacy App Features Guide

Below is a detailed guide on how to set up and use the legacy Syncrosa application. 

<details>
<summary><b>1. Initial Setup & AI Configuration (First Launch)</b></summary>

When you open the application for the first time, you will be greeted by the **AI Provider Setup** window. Follow these steps:

1. **Choose your AI Provider:**
 * **OpenRouter (Recommended):** Best for users in regions where direct access to AI models might be restricted. It provides a stable gateway to many free models.
 * **Google Gemini / Groq:** Select these if you already have a direct subscription or API access to these services.
 * <img width="748" height="562" alt="1st" src="https://github.com/user-attachments/assets/135f907b-ed5b-4d17-b12b-c598c816d19b" />


2. **Select an AI Model:**
 * **Author's Recommendation:** I personally suggest finding and selecting **`z-ai/glm-4.5-air:free`** (or its newer versions) in the list.
 * **Can't find the model?** Click the **Sync (🔄)** button to update the list from the server.
 * **Note:** Different models provide different results. Some might be more "creative," while others are more strictly focused on data. If one doesn't work, don't hesitate to try another!
 * <img width="750" height="560" alt="2nd" src="https://github.com/user-attachments/assets/67f51df9-f4e7-41e4-9e3f-0944ddec0226" />


3. **Get your API Key:**
 * Click the **Question Mark (?)** icon in the bottom corner of the setup window. This will open a helpful guide explaining exactly how to obtain your own free API key for each provider.
 * <img width="749" height="560" alt="3rd" src="https://github.com/user-attachments/assets/a4dda3af-2d64-429c-88d9-386396b31153" />



4. **Validate & Save:**
 * Paste your key into the input field and click **"Validate & Save Key"**.
 * **Success:** You will see a *"Success! Welcome"* message, and the window will close.
 * **Error:** If validation fails, double-check your key, ensure the selected model is currently available, and check your internet connection.

5. **Diagnostics:**
 * Normal release builds keep developer diagnostics hidden so users do not get extra log files on the Desktop. When deeper debugging is needed, diagnostics can be enabled explicitly during development.


</details>

<details>
<summary><b>2. Generating Playlists (AI Genius Tab)</b></summary>

Using the application is designed to be simple and intuitive:

1. **Playlist Name:** Enter what you want your new iTunes playlist to be called (e.g., *"My Ultimate Drive"*).
2. **Mood / Vibe:** Describe what kind of music you want to hear. Be as specific as you like (e.g., *"Upbeat energetic 80s synth-pop for a workout"*).
3. **Track Count:** Choose how many songs should be in the playlist (default is 25). 
 * *Note: The AI will try to find as many matches as possible from your local library, but it might return fewer than requested if your library is small.*
4. **Generate:** Click **"GENERATE PLAYLIST"** and wait a moment.
 * <img width="601" height="572" alt="5th" src="https://github.com/user-attachments/assets/fbd8ba59-c213-4c24-8bf4-2645d600193f" />

5. **Troubleshooting:** If the AI finds zero songs, try slightly changing your mood description or switching to a different AI model in the settings.

</details>

<details>
<summary><b>3. Cleaning your Library (Media Fixer Tab)</b></summary>

The **Media Fixer** tab helps keep your library organized:

1. **Start Restoration:** Click this button to begin a two-phase process.
2. **Phase 1 (Smart Merge):** The app looks for albums that were split apart (e.g., *"Artist - Hits"* vs *"Artist: Hits"*) and merges them into one.
3. **Phase 2 (Metadata Fetch):** The app connects to the Apple iTunes API to find and fill in missing Years, Genres, and Track info.
4. **Monitoring:** You can watch the real-time log console to see exactly which tracks are being processed.
 * <img width="602" height="574" alt="6th" src="https://github.com/user-attachments/assets/f5beb973-3e5f-4ebb-a237-e65b58c83c77" />


</details>

---

## 🛠 Under the Hood

*   **The Evolution of Legacy:** Originally prototyped in **Python** for speed, the legacy track is now moving to a **Native Objective-C** core (syncrosa-objc). This transition eliminates the need for an external interpreter and brings true Cocoa-level responsiveness to older OS X platforms.
*   **Modern Architecture:** The modern version leverages **pure SwiftUI**, ensuring the app is power-efficient and fits perfectly into the modern macOS aesthetic while maintaining a lightning-fast compiled binary.
*   **Protocol Bridge:** We use custom automation and AppleScript bridges to ensure that regardless of the version (iTunes or Music.app), the AI-generated playlists are injected accurately and instantly.
*   **Network Resilience:** A custom socket-level wrapper and curl subprocess fallbacks are implemented in the legacy builds to bridge the gap between vintage OpenSSL versions and the strict security requirements of modern AI APIs.

---

## ⚠️ Compatibility & Security

**Supported OS & Hardware:**
- **syncrosa-swift:** Requires **macOS 14 Sonoma or newer** and an Apple Silicon (**M1/M2/M3/M4**) processor.
- **syncrosa-objc:** Designed strictly for **OS X 10.9 Mavericks and newer** on Intel/Apple Silicon Macs (supports modern API Keychain separation and USB export).
- **syncrosa-python:** Designed strictly for **OS X 10.9 Mavericks up to 10.13 High Sierra** on Intel Macs (original stable build).

**Security & Privacy:**
- **Local Storage Only:** Your API keys are stored only locally in `~/.syncrosa.json` (Python Legacy) or securely encrypted in the macOS Keychain (Swift & Obj-C).
- **No Data Collection:** The application does not collect or distribute your private data.

## 💬 Issues & Support

If you encounter any bugs or have suggestions, reach out via:
* **GitHub Issues:** [Issues](../../issues) section.
* **Email:** [yura.menschikov@icloud.com](mailto:yura.menschikov@icloud.com)

---
*Created with ❤️ for both the modern Apple Silicon and retro Mac communities.*
