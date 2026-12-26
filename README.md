<p align="center">
  <img src="assets/banner.jpg" width="1280" alt="Audio Banana Shelf — Audiobookshelf client for BananaOS. Stream, download, and listen offline.">
</p>

<h1 align="center">Audio Banana Shelf</h1>

<p align="center">Your next chapter awaits.</p>
<p align="center">An audiobook player for BananaOS and the Anbernic RG DS Plus.</p>

<p align="center">
  <a href="https://github.com/LocksmithArmy/AudioBananaShelf-Public/releases/latest">Download</a> ·
  <a href="#installation">Install</a> ·
  <a href="#first-launch">Get started</a> ·
  <a href="#sd-card-folder-structure">SD cards</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#a-tour-of-the-app">App guide</a> ·
  <a href="#downloads-and-offline-listening">Offline listening</a> ·
  <a href="#troubleshooting">Help</a> ·
  <a href="#changelog">What's new</a>
</p>

<p align="center">
  <a href="https://github.com/LocksmithArmy/AudioBananaShelf-Public/releases/latest"><img src="https://img.shields.io/badge/version-1.0.3-F0B429?style=flat-square&amp;labelColor=17161C" alt="Version 1.0.3"></a>
  <img src="https://img.shields.io/badge/handheld-RG_DS_Plus-234346?style=flat-square&amp;labelColor=17161C" alt="RG DS Plus">
  <img src="https://img.shields.io/badge/BananaOS-0.8.1-F1EDE2?style=flat-square&amp;labelColor=17161C" alt="BananaOS 0.8.1 target">
</p>

Audio Banana Shelf brings [Audiobookshelf](https://www.audiobookshelf.org/) to the dual screens of your handheld. Connect to your own server, pick up where you left off, and take your books with you when Wi-Fi isn't available. Don't have a server? Copy your own audiobooks onto an SD card and listen directly from the device.

The upper screen shows artwork, book information and listening progress. The touch screen handles browsing and playback. You can use the physical controls, the touch screen, or a combination of both.

> [!NOTE]
> **Version 1.0.3 — faster streaming and browsing.** Download the compiled ARM64 installer from [GitHub Releases](https://github.com/LocksmithArmy/AudioBananaShelf-Public/releases/latest), or install through the BananaOS App Store if the app is listed for your device. The primary target is the RG DS Plus running [BananaOS](https://github.com/Bananalinux/BananaLinux) 0.8.1, with Audiobookshelf 2.38.0 used during development. The original RG DS and other firmware/server combinations are not yet qualified. See [Status and known limitations](#status-and-known-limitations).

## What it can do

| With an Audiobookshelf server | Without a server |
| --- | --- |
| Browse your libraries, books and series | Scan audiobook folders on either SD card |
| Search, sort and filter a large library | Search local titles, filenames and indexed metadata |
| Open playlists and collections, including your TBR list | Listen to single-file or multi-file books |
| Stream or download books for offline listening | Save playback position and bookmarks on the device |
| Synchronize listening progress with other ABS clients | Resume unfinished local books |

Both modes have chapter navigation, variable playback speed, configurable skip intervals, a sleep timer, embedded or server-supplied cover artwork and the option to keep listening with the lid closed. Recent performance improvements reduce playback startup buffering, speed up repeated library browsing and reduce unnecessary screen redraws. Podcast browsing and playback are also implemented for server libraries, although audiobook support is the main focus.

## Installation

Audio Banana Shelf can be installed through the BananaOS App Store when listed there, or manually as a port. Both methods use the same audiobook player and SD card locations for your books. Choose one installation method; you do not need both.

| | BananaOS App Store | Manual installation (Ports) |
| --- | --- | --- |
| Best for | Everyday installation and updates | Testing new builds or installing before Store availability |
| Install from | Store on the handheld | Compiled ARM64 ZIP on a PC |
| Launch from | Apps shelf | Ports |
| Updates | Store → Apps → Audio Banana Shelf | Replace the program files with the newer installer |

### What you need

- An RG DS Plus with BananaOS installed.
- An SD card with space for the app and, optionally, downloaded or local audiobooks.
- An internet connection for Store installation, or a compiled ARM64 installer for manual installation.
- An Audiobookshelf account and reachable server address **only if you want server features**. Local listening requires neither an account nor an internet connection after installation.

### Option 1: Install from the BananaOS App Store

1. Connect the handheld to Wi-Fi.
2. Open **Store** from the BananaOS menu and select its **Apps** tab.
3. Find **Audio Banana Shelf**, select it, and choose **Install**.
4. Return to the BananaOS **Apps** shelf and launch **Audio Banana Shelf**.
5. Follow the [first-launch instructions](#first-launch).

The Store handles the application files and menu entry automatically. You do not need to extract a ZIP, create a launcher, or put anything in `roms/ports/`. To update, return to the Store and install the available update for Audio Banana Shelf.

> [!NOTE]
> Store installation requires an available catalogue listing for your device. If Audio Banana Shelf is not listed yet, use the manual installation below. Pre-release builds may be available manually before they reach the Store.

### Option 2: Install manually (Ports)

1. Download the compiled `AudioBananaShelf-<version>-aarch64.zip` installer from [GitHub Releases](https://github.com/LocksmithArmy/AudioBananaShelf-Public/releases/latest). You do not need to compile the app or install Docker on your PC.
2. Shut down the handheld and insert SD card 1 into your computer. Open the `BANANA` partition (the one containing `roms`, `bios`, `saves`, etc.).
3. Open `roms/ports/`. Create `ports` inside `roms` if it does not exist.
4. Extract the **installer ZIP** directly into that folder. The launcher `Audio Banana Shelf.sh` and the application directory `AudioBananaShelf` must be side by side. Do not put them inside an extra version-named folder.
5. Safely eject the card, reinsert it, and start BananaOS. Open **Ports**, then select **Audio Banana Shelf**.
6. Follow the [first-launch instructions](#first-launch).

> [!IMPORTANT]
> GitHub's **Code → Download ZIP** gives you the documentation repository, not the playable handheld app. Use the compiled `-aarch64.zip` release installer instead.

### Update an existing installation

- **Store installation:** Exit the app, open the Store, and install the available update. Continue launching from the Apps shelf.
- **Manual installation:** Exit the app and shut down the handheld. Back up the existing `roms/ports/AudioBananaShelf/` program folder and `Audio Banana Shelf.sh` outside Ports, then extract the newer installer into `roms/ports/`. A clean program replacement avoids keeping outdated bundled libraries. Never remove the similarly named download folder at the root of the SD card. Continue launching from Ports.

For either method, keep your `home`, `Audiobooks` and `AudioBananaShelf/downloads` folders at the root of the card. The application files, settings and audio are stored separately so updating the program does not require copying your books again. Avoid running both installations against the same saved state; back up your settings and listening data before switching installation methods.

### Uninstall or switch installation method

- **Store:** Exit the app and use the Store's Remove action. This is intended to remove the program and Apps shelf tile, not the separate listening state or audio folders.
- **Ports:** Exit the app and power off the handheld. Remove only `roms/ports/Audio Banana Shelf.sh`, `roms/ports/AudioBananaShelf/`, and optionally its `media/box/Audio Banana Shelf.png` tile. Do not delete the entire `ports/` or `media/` folder.
- Keep `home/.config/audio-banana-shelf/`, `Audiobooks/` and `AudioBananaShelf/downloads/` to retain settings, progress, and audio. Back up state before uninstalling or switching methods; reconnect and sync pending progress first. The state contains authentication information, so keep the backup private. If you want to free space, delete server downloads through Manage download before removing the program.

The Store lifecycle still needs end-to-end device verification.

## First launch

There are two ways to get started. You can switch between server and local listening later.

### Connect to Audiobookshelf

Make sure Wi-Fi is connected in BananaOS first.

1. Select **Server URL**. Enter the address you normally use to open your Audiobookshelf server, including the port or reverse proxy subpath if applicable. For example, `https://books.example.com` or `http://192.168.1.50:13378`. Do not append `/api`.
2. Leave **Authentication** set to **Username / password**, then enter your Audiobookshelf username and password. Alternatively, change Authentication to **API key** and enter your key.
3. HTTPS is required by default. If your own local server only supports HTTP, enable **Allow unencrypted HTTP**. Only do this on a trusted network: your credentials and audio traffic will not be encrypted.
4. Select **Connect to Audiobookshelf**. Your first accessible library opens to Continue Listening. You can change libraries with L and select a different library.
5. Select an unfinished book and choose **Play / Resume**, or choose **Browse all books** to find something new.

The app saves the authenticated session on the device, not your plaintext password, and tries to reconnect on subsequent launches. Use **Forget saved login** on the connection screen to remove the saved session, or **Disconnect** in the Library section when changing accounts. Downloads and pending listening history are associated with the server and account that created them.

### Use Local Library Only

If you don't have Audiobookshelf, or just want to play files from an SD card:

1. Create an `Audiobooks` folder at the root of either SD card and copy your audiobook files into it (see the [folder examples](#local-audiobooks)).
2. Launch the app and select **Use Local Library Only**. If already signed in, go to **Library → Local library** instead.
3. Choose the folder on SD1 or SD2. If your files live elsewhere, select **Custom folder** and enter its absolute device path.
4. Select a book and press **Play / Resume**. Listening position is saved on the handheld.

### Entering text

The lower screen shows a QWERTY keyboard when you edit a URL, password, search or path. Tap the keys, or move with the D-pad and press A. Use B to delete a character, X to shift, and START to finish. The keyboard also offers numbers and symbols for addresses and passwords. Secrets are masked while entering them.

## SD card folder structure

Audio Banana Shelf keeps its program, server downloads, and your own books in different locations. The following example shows a **manual Ports installation** on SD1 as it appears on a PC. Your drive letter may be different.

```text
BANANA (SD1)
├── banana/                      # BananaOS files; leave alone
├── bios/
├── home/                        # Includes application settings and progress
│   └── .config/
│       └── audio-banana-shelf/  # Created by the app
├── roms/
│   └── ports/
│       ├── Audio Banana Shelf.sh
│       └── AudioBananaShelf/    # Program and bundled libraries
├── saves/
├── states/
├── Audiobooks/                  # Create this for your own books
│   ├── My First Book.m4b
│   └── My Series/
│       ├── Book 01.m4b
│       └── Book 02.m4b
└── AudioBananaShelf/            # Created when downloading from ABS
    └── downloads/
```

For a manual installation, the two folders named `AudioBananaShelf` have different purposes. The one inside `roms/ports/` is the program. The one at the root of the card holds server downloads.

For a **Store installation**, BananaOS manages the program under `store/apps/` and its Apps shelf launcher under `store/tiles/`. You do not need to create either directory or copy program files into Ports. The following shows the Store-managed layout (the proposed catalogue entry installs the package in `store/apps/audiobananashelf/`):

```text
BANANA (SD1)
├── store/
│   ├── apps/
│   │   └── audiobananashelf/    # Proposed Store installation
│   │       ├── Audio Banana Shelf.sh
│   │       └── AudioBananaShelf/
│   └── tiles/                   # Store-managed Apps shelf launchers
├── home/                        # App settings and listening progress
│   └── .config/
│       └── audio-banana-shelf/
├── Audiobooks/                  # Your own books (create if needed)
└── AudioBananaShelf/
    └── downloads/              # Downloaded server audio
```

The `Audiobooks/`, settings and download locations are the same for either installation method. Existing BananaOS folders are omitted from this second example for clarity.

You do not need to create all these folders. BananaOS already creates its system folders, and the app creates its state and download directories when needed. Create `Audiobooks/` yourself if you plan to use local files.

### Using two SD cards

For manual installation, install the program on SD1 for the simplest setup. The Store manages its own installation location. Either card can hold audiobooks; the app lets you choose where downloads go. Here is how the folders you see on a PC correspond to the paths used in the app:

| Location | SD1 | SD2 |
| --- | --- | --- |
| Root of card | `/data` | `/run/sd2` |
| Your own audiobooks | `/data/Audiobooks` | `/run/sd2/Audiobooks` |
| ABS downloads | `/data/AudioBananaShelf/downloads` | `/run/sd2/AudioBananaShelf/downloads` |

For example, if Windows shows your BANANA card as `J:`, the default SD1 download folder appears as `J:\AudioBananaShelf\downloads`. Do not type Windows drive letters into a custom folder field on the handheld.

Changing the download folder does **not** move books already downloaded. If the selected second card is absent, downloads do not silently fall back to SD1. Reinsert the card after shutting down, or choose another valid location in Settings.

## Local audiobooks

### One audio file per book

The simplest setup is an M4B or MP3 file for each audiobook. The app scans subfolders recursively, so you can organize by author, series, genre, or any arrangement you prefer.

```text
Audiobooks/
├── Standalone Book.m4b
├── Fantasy/
│   └── Example Series/
│       ├── Book 01.m4b
│       ├── Book 02.m4b
│       └── Book 03.m4b
└── Non-Fiction/
    └── Another Book.mp3
```

Supported file extensions: `.m4b`, `.mp3`, `.m4a`, `.aac`, `.flac`, `.ogg`, `.opus`, and `.wav`. Files must contain audio that the bundled player can decode; DRM-protected files are not supported.

### A book made of multiple audio files

Put the tracks for **one audiobook** in their own folder and add an empty file named `.abs-book` to tell the scanner that those tracks belong together.

```text
Audiobooks/
└── Example Series/
    ├── Book 01/
    │   ├── .abs-book
    │   ├── Part 01.mp3
    │   ├── Part 02.mp3
    │   └── Part 03.mp3
    └── Book 02/
        ├── .abs-book
        ├── Part 01.mp3
        └── Part 02.mp3
```

On Windows, open the intended book folder in File Explorer, type `powershell` in its address bar and press Enter. Run:

```powershell
New-Item -ItemType File -Name '.abs-book'
```

This creates the empty marker with the correct name. It is not a text document named `.abs-book.txt`. Only the audio files directly inside that marked folder are combined; tracks are played in natural filename order (`Part 2` before `Part 10`). Do not place a marker in a series folder containing multiple separate books.

Without a marker, every audio file is a separate audiobook. An M4B with embedded chapters does not need a marker.

### Local cover art

Embedded JPEG and PNG covers are read automatically in the background and cached for later use. No server connection is needed. Artwork is shown in the local library, book details and player. For grouped audiobooks, tracks are checked in playback order within a bounded scan. Files without supported artwork, or covers larger than 4 MiB, use a placeholder. Refresh the local folder after changing embedded artwork. Original audiobook files are never modified.

### Managing the local library

- **Rescan folder:** refreshes the library after you add or remove audio files on your PC.
- **Index metadata:** reads available title, author, narrator and duration tags in the background. Useful for a large folder; initial scanning can use filenames before indexing finishes.
- **Search local library:** searches filenames, titles and indexed metadata.
- **Continue listening:** opens unfinished books from the current local folder.
- **Custom folder:** remembers additional absolute paths for later use.

Local books keep their own progress and bookmarks. They are not uploaded to Audiobookshelf or matched automatically against a server library. Progress is associated with a file or marked folder's path; moving or renaming it can cause it to appear as a new book.

> [!IMPORTANT]
> Your manually copied audiobooks are never deleted by the app's automatic download cleanup. Keep them separate from the app-managed `downloads/` directory.

## Controls

The touch screen and physical buttons work together. Circular letters on the bottom buttons identify the corresponding physical shortcut. Tap the actual item or button on the lower screen to activate it. The upper screen is for information, not touch input.

| Button | Browsing | Now playing |
| --- | --- | --- |
| **D-pad** | Move selection; left/right pages in list views | Move between playback controls |
| **A** | Open highlighted item or activate a button | Activate highlighted control |
| **B** | Back to the previous page; cancel selection | Return to browsing without stopping audio |
| **L / R** | Previous / next main section | Skip backward / forward (15 / 30 seconds by default) |
| **L2 / R2** | Previous / next page where available | Previous / next chapter |
| **X** | Search in Browse or Series; Settings on Library | Chapters |
| **Y** | Sort / Filter in Browse or Series | Bookmarks |
| **SELECT** | Multi-select in supported Browse/Series views | Return to active player where supported |
| **START** | Return to the active player, if a book is loaded | Browse while listening |
| **Anbernic / F** | Exit the app (tap by itself) | Exit and save listening progress |

A and B retain their usual select/back meaning. You do not need to tap an additional Select button to open a book. The F + volume brightness shortcuts are left to BananaOS.

While entering text, the keyboard controls described in [Entering text](#entering-text) take priority. Some controls have context-specific behavior; follow the prompts on the current screen.

## A tour of the app

### Library → Browse → Series → Playlists → Collections

Use L and R to cycle through the five main sections. All server browsing is scoped to the selected library, so books from different libraries do not get mixed into Continue Listening or search results.

| Section | What you will find |
| --- | --- |
| **Library** | Your available ABS libraries, Refresh libraries, Disconnect, Downloads and Local library. Press X for Settings. |
| **Browse** | Continue Listening and the full book library. Search, sort, filter, and switch between covers and a list. |
| **Series** | Series in the selected library. Open a series to browse its books in reading order. |
| **Playlists** | Your ABS playlists, such as a To Be Read list. Open one to see its contents in playlist order. |
| **Collections** | Collections available to your account in the current library. |

### Continue Listening

After connecting, the app opens directly to Continue Listening under Browse. It remembers the most recently selected library for the same server and account. On the first connection it uses the first accessible library.

Choose an unfinished title to resume it. If the list is empty, select **Browse all books** to see the complete library. Use **Refresh continue listening** to fetch the latest shelf from your server. Returning from the full Browse page with B takes you back to Continue Listening.

### Browse and search

Select **Browse all books** to see a grid of square covers. The default grid displays four columns and two rows. Use the D-pad or tap a cover to open its details. L2/R2 move between pages of the library.

- **X / Search:** searches the entire selected server library, not only the books on the screen. Try a title, series, author or narrator name.
- **Y / Sort / Filter:** change the order, limit results by listening status, change the cover grid to a list, open Settings, or select multiple books for download. Sorting/filtering is also available in the Series section.
- **List:** switch from cover tiles to text rows. Use the view option in Sort / Filter to switch back.

### Book details and related books

Open a book to see its artwork and metadata on the upper screen. The lower screen has actions for playback, completion status and downloads.

| Action | What it does |
| --- | --- |
| Play / Resume | Continue from your saved listening position. |
| Restart | Start from the beginning of the book; this changes your saved position. |
| Series | Open other books in the same series. |
| Author | Open books by the selected author. |
| Narrator | Open books by the selected narrator. |
| Mark finished / unfinished | Update completion status. For server books, this affects the server account. |
| Download / Manage download | Download an offline copy; once a local transfer exists, open its keep/delete menu. Partial transfers can also be paused or resumed here. |

Author and narrator navigation lives inside book details instead of taking up top-level tabs. The related-book links currently require a connected server audiobook library. B takes you back to the original book after exploring related titles.

### Playlists and collections

Create and organize playlists and collections in Audiobookshelf, then browse them using the corresponding tabs on the handheld. Your server-side playlist order is retained, which makes a TBR playlist useful as a reading queue. Open a title just as you would from Browse.

Playlist and collection editing is not yet available from the handheld.

## The player

The player uses both screens for different information. The upper display is your **whole-book** view and the lower display is your **current-chapter** view and control panel.

| Upper screen | Lower screen |
| --- | --- |
| Square cover artwork | Play / Pause |
| Title, author and series | Previous / next chapter |
| Current chapter name | Rewind / fast-forward |
| Total book progress | Playback speed, sleep timer, bookmarks, chapters |
| Elapsed and remaining book time | Elapsed and remaining chapter time, chapter seek bar |

The transport controls are arranged as follows:

```text
  Rewind     Previous       Play /       Next       Forward
    15s       chapter        Pause      chapter       30s

     Speed       Sleep timer       Bookmarks       Chapters

                    Current chapter progress

                            B  Back
```

- **Play / Pause:** pause to take a break, then resume. A server book checks for newer server progress on resume when connected.
- **Rewind / Forward:** skip by the configured number of seconds. These are the same actions as L/R on the player.
- **Previous / Next chapter:** jump between chapter starts. Use X or the Chapters button to open a full list of chapters.
- **Speed:** change the playback rate (0.5×–3.0×).
- **Sleep timer:** pause automatically after 5, 15, 30, 45, 60, 90 or 120 minutes. Select Off to cancel it.
- **Bookmarks:** save the current position, jump back to saved positions, or remove a bookmark. Server audiobook bookmarks require a connection; standalone local bookmarks are stored on the device.
- **Chapter seek bar:** tap along the lower progress bar to seek within the current chapter. The upper bar continues to show progress through the complete book. Books without embedded chapters use available track-based chapter information; single-track files may effectively have one chapter.

Press B, tap Back, or press START to browse while audio continues. Press START again from browsing to return to your player. There is no separate Stop button; pause with the central control, or exit the application to end the session. Starting a different book saves the previous book's progress first.

## Downloads and offline listening

Downloads allow you to take server books on a trip or listen without Wi-Fi. They are different from standalone local audiobooks: a download retains its original server/account identity and can synchronize progress later.

### Automatically download books you listen to

1. Open **Library → Settings** (X).
2. Enable **Download when playing a book**. It is off by default.
3. Choose **Download folder** for SD1 or SD2, or enter a **Custom download folder**. Check the available space.
4. Open any server audiobook and select **Play / Resume**. An eligible book without a complete download begins streaming and downloads in the background, even if it was already started on another device.
5. Open **Library → Downloads** to check its status. Wait until the book is listed as **Available offline** before disconnecting from Wi-Fi.

The app avoids downloading a second copy of an already complete book. If a transfer is running, additional books can wait in the queue. Partial transfers can be resumed. Automatic downloading applies to audiobooks, not podcasts.

While streaming, the app limits background downloads to 256 KiB/s to reduce competition for bandwidth. Transfers return to their normal, unrestricted rate when playback is paused, stopped or uses a local copy. When the currently streaming audiobook finishes downloading, the player automatically switches to the SD card copy at the current listening position, retaining chapter navigation, speed and listening progress. A brief pause may be audible during the switch; if the local copy cannot be opened, the player falls back to streaming. A paused player does not automatically resume.

### Download manually or queue several books

Open a book's details and select **Download** to save it without starting playback. Once a transfer exists, the button becomes **Manage download**. Open it to pause or resume an incomplete download, or delete the local copy. A queued item without local files can be canceled directly.

For several audiobooks or series, open **Y → Sort / Filter** and choose the multi-selection option (or use SELECT in a supported view). Highlight/tap the items you want, open the options again, and choose the queue action. B cancels selection. The queue supports up to 100 entries; large series selections may exceed the available capacity.

### Listen offline

A complete download plays from the SD card rather than streaming when selected in a connected account. If the handheld is offline at startup:

1. On the connection screen, choose **Offline downloads**.
2. Select the stored server/account profile.
3. Choose a downloaded book and press **Play / Resume**.

Incomplete downloads cannot be played offline. The server's full catalog is not available without a connection, but your downloaded books and their saved progress are available locally.

### Automatically remove completed downloads

Enable **Delete local files on completion** in Settings if you want to reclaim space after finishing books. It is off by default. The app removes only its own server audiobook downloads when completion is confirmed. Offline completion is kept locally until synchronization can confirm it with the server. Books marked finished on another client may be cleaned up when your downloads are refreshed or the account reconnects.

This setting never deletes your original media from Audiobookshelf or your manually copied local books. 
### Delete a download manually

1. Open **Library → Downloads**, then select the book you no longer want to keep offline. You can also open its details from Browse or Continue Listening.
2. Select **Manage download**, then confirm **Delete local copy**. Choose **Keep download** or press B to cancel.
3. If the downloaded copy is currently playing, the app saves your listening position and stops playback before deleting it. If the transfer is still running, the first attempt pauses it; open Manage download again after the transfer stops.

This frees space without marking the book finished, removing it from a playlist, or deleting its server audio. You can download it again later. With automatic downloading enabled, starting or resuming it again can download a new copy. Manually imported local audiobooks cannot be removed through this action.

### Managing download files on your PC

Downloaded audio is stored in the selected SD card directory shown in Settings. At present it uses generated identifiers for book folders and `.audio` file extensions rather than human-friendly filenames. The app keeps a separate index of those files and their server metadata.

You can inspect the folders and check storage usage from a PC. Prefer removing downloads through the app; manually renaming, moving or deleting them can break the index. Do not move them into your standalone `Audiobooks/` directory. Shut down the handheld before removing either card.

## Listening progress and synchronization

With a server connection, Audio Banana Shelf reads and writes your listening position and completion status to your Audiobookshelf account. You can pause on the handheld, continue on your phone or browser, then return to the handheld and resume from the updated position. This includes moving backward in the book on another device.

When offline, changes are recorded on the device. Reconnect to the **same server URL and account** to synchronize them. The app queues failed progress uploads and retries them when possible. Keep your handheld's clock correct, and exit normally so your most recent changes are saved. Avoid simultaneously listening to the same book on two devices if you need a predictable resume position.

Local-library progress and bookmarks stay on the handheld. They do not synchronize to the server.

## Settings

Press X from Library or choose Settings on the connection screen or in the Browse/Series options menu.

| Setting | Description | Default |
| --- | --- | --- |
| Download when playing a book | Keep a local copy of server audiobooks you play. | Off |
| Delete local files on completion | Remove confirmed finished server audiobook downloads. | Off |
| Download folder | Cycle between the configured card locations. | SD1 on a fresh handheld install |
| Continue playing with lid closed | Keep audio playing when the handheld is closed. | On |
| Custom download folder | Enter an absolute path instead of using a preset. | Current download location |
| Available space | Shows free space on the selected filesystem; informational only. | — |
| Rewind interval | Change backward skip in five-second steps (5–120 seconds). | 15 s |
| Forward interval | Change forward skip in five-second steps (5–120 seconds). | 30 s |
| Automatically play next book | Continue to the next unambiguous book in a server series. | Off |
| Theme | Choose Dark or Light; takes effect on both screens immediately. | Dark |
| Highlight color | Choose Red, Yellow, Green, Blue or Purple. | Yellow |

Automatic next-book playback requires a connected server, confirmed completion and an unambiguous series order. It does not start while a sleep timer is active. It is not implemented for standalone local series.

### Appearance and volume

Open **Settings → Theme** or **Settings → Highlight color** and choose an option with A or by tapping it. Use B to cancel the picker. You can also use Left/Right on either settings row to cycle the choices. Both preferences are saved across restarts. Dark with Yellow preserves the original look; each of the five highlights works with either theme. Cover artwork is not recolored.

Use the handheld's physical volume buttons normally. BananaOS controls the real mixer; the app reads the system volume notification and briefly displays a vertical percentage bar on the upper screen. It disappears two seconds after the last reported volume adjustment. The Anbernic/F + volume brightness shortcut remains unchanged. The overlay requires BananaOS to expose its `/run/banana/osd` volume notifications; on firmware without them, volume still works but the popup is unavailable.

### Lid, headphones and Bluetooth

Choose your audio output and pair Bluetooth headphones in BananaOS before starting the app. There is no separate output picker inside the player yet. On a detected audio-route change the app pauses so you can manually resume through the intended output.

If **Continue playing with lid closed** is enabled, the app temporarily manages BananaOS's lid-sleep setting while playing, allowing the screens to turn off without stopping the audio. Disable the option if you prefer normal lid sleep. The app restores the original setting on normal exit and attempts recovery on its next launch after an interrupted session. If lid behavior remains unexpected, check the lid-sleep preference in BananaOS itself.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Manually installed app is not listed in Ports | Check that `Audio Banana Shelf.sh` is directly in `roms/ports/`, beside `AudioBananaShelf/`. Use the ARM64 installer, not the source ZIP. |
| Store app is not listed | Check Wi-Fi and the Store catalogue for your device. Once installed, look on the Apps shelf, not in Ports. If it is not yet available in the Store, use manual installation. |
| App opens and immediately closes | Confirm the installed BananaOS version. For a manual installation, check `roms/ports/Audio Banana Shelf.log` for missing files or runtime errors. For a Store installation, report the issue with the installation method and any displayed errors. |
| Cannot connect to server | Check Wi-Fi, URL, port, authentication method and server availability. Use HTTPS if possible. |
| Login fails after previously working | Try reconnecting or Forget saved login and sign in again. Offline downloads remain a separate option. |
| No books in Continue Listening | Choose Browse all books, refresh the shelf, or check that the correct library is selected. |
| Artwork is missing | For server books, check connectivity and server artwork. For local books, make sure there is an embedded JPEG or PNG no larger than 4 MiB and refresh after changing tags. |
| Automatic download does not appear | Confirm the option is on, play/resume a server audiobook and open Library → Downloads. Check free space, the configured path and SD2 mounting. |
| Downloaded book cannot play offline | Ensure the entire download completed and the original card is mounted. Use the matching offline account profile. |
| Local files not showing | Check the folder path, audio extensions and whether the intended card is mounted. Select Rescan folder. |
| Each track appears as a separate book | Add an empty `.abs-book` marker to the folder containing the tracks of that one book, then rescan. |
| Progress isn't matching the server | Reconnect with the same server URL/account, allow sync to complete, check the handheld clock, and refresh the other client. |
| No sound through Bluetooth | Pair and select your output in BananaOS; return to the app and resume playback manually. |
| Streaming starts slowly or buffers | Check Wi-Fi and server responsiveness. Starting a download can provide a local copy for subsequent listening; the app prioritizes streaming over background downloads. Wait for the download to finish before going offline. |
| Recently added books or changed metadata are not visible | Open Library → Refresh libraries. Ordinary unfiltered library pages may be cached for up to two minutes; Continue Listening and progress-based filters still use live server data. |

### Reporting a problem

The Ports launcher retains an error log at `roms/ports/Audio Banana Shelf.log` after a failed run or certain runtime warnings. A normal run may produce no new log; an older log can still be present. Check its date before reporting it.

When [opening an issue](https://github.com/LocksmithArmy/AudioBananaShelf-Public/issues), include the installation method (Store or Ports), app version, BananaOS version, handheld model, Audiobookshelf version (if applicable), steps to reproduce, screenshots and the relevant error message or log. Remove passwords, API keys, authentication tokens and private server addresses. Never share the contents of the app's saved-login or state directories publicly.

## Status and known limitations

- The RG DS Plus has been used for real playback, progress synchronization and UI testing. Compiled releases are distributed through GitHub Releases. Store installation requires a published catalogue entry for your device.
- Standalone local books display embedded JPEG/PNG artwork up to 4 MiB when exposed by the audio container. The local library workflow is simpler than the full server browser.
- Series, playlists and collections are server browsing features. Creating/editing playlists and collections is not supported in the app.
- The full server library cannot be browsed offline. Server bookmarks and related-book links require connectivity.
- Download names are not yet optimized for manual PC management, and the in-memory download queue does not persist across restarts. Partial files can remain resumable.
- Network operations may temporarily hold navigation. Streaming uses authenticated seekable HTTP range requests; there is no transcoding fallback. Actual buffering time depends on the network, server and audio file.
- Unfiltered library pages are cached for up to two minutes. Use **Library → Refresh libraries** to fetch recent changes immediately. Continue Listening, progress-based filters and book progress remain live when connected.
- Text caching and reduced idle redraws lower unnecessary rendering work. Actual battery savings have not been measured.
- Other handheld models, podcast edge cases, suspend/audio-route behavior across firmware versions and storage recovery still need additional real-device testing.

## Built on community work

Audio Banana Shelf is a separate client for BananaOS and Audiobookshelf. It is made possible by the work of the communities behind both projects and the libraries it uses:

- [BananaOS](https://github.com/Bananalinux/BananaLinux) — the dual-screen handheld operating system.
- [Audiobookshelf](https://github.com/advplyr/audiobookshelf) — the self-hosted audiobook and podcast server.
- Banana Player by tonywei92 — reusable native input, file-saving and power-management code. See its [MIT license](licenses/banana-player-MIT.txt).
- [SDL](https://www.libsdl.org/), [mpv](https://mpv.io/), [curl](https://curl.se/) and json-c — rendering, audio playback, network and data handling.
- IBM Plex Sans — see its [font license](licenses/IBMPlexSans-OFL.txt).

## Application and third-party licensing

This is the public documentation and support repository, not the application source repository. The application’s own code is not offered under an open-source license here. Third-party components remain subject to their respective licenses. See the release materials for component notices and any applicable corresponding-source information.

## Changelog

The latest changes are listed here for returning users.

### 1.0.3 — Performance and playback efficiency

- Prioritizes streaming audio by limiting background download bandwidth while listening; normal transfer speeds return when playback pauses or uses local audio.
- Automatically switches a streaming audiobook to its completed SD card download, retaining listening position and playback settings.
- Caches recently browsed, unfiltered library pages for faster repeat navigation, without caching live listening progress.
- Reuses rendered text and skips unnecessary redraws on unchanged screens to reduce processing work.
- Keeps the existing layout, controls, themes and settings unchanged.

### 1.0.2 — Faster streaming and seeking

- Reduces the initial and post-seek HTTP audio range from 512 KiB to 64 KiB, while retaining larger sequential reads.
- Retains four recently accessed audio blocks rather than one, reducing repeat network requests when skipping backward or forward.
- Improves responsiveness without changing the audio quality or requiring new settings.

### 1.0.1 — Local cover art

- Standalone audiobooks display embedded cover artwork without a server.
- Background extraction and caching keep the local library responsive.

### 1.0.0 — First public release

- First public release of Audio Banana Shelf for BananaOS, with server-connected and standalone local listening.
- Includes the dual-screen player, library browsing, downloads, offline progress synchronization, playlists and collections.
- Retains the Dark / Yellow defaults, customizable appearance and volume overlay.
- Uses one release version for both build artifacts and Audiobookshelf client identification.
- Adds runtime component inventory and package verification to the release build.
- Adds separate Store and manual installation, update and uninstall guidance.
- Compiled installers are available through the public GitHub Releases page.

### 0.9.6 — Appearance and volume

- Dark and Light themes, each with Red, Yellow, Green, Blue or Purple highlights.
- Saved appearance preferences; existing installs retain the original Dark / Yellow appearance.
- Temporary system-volume percentage overlay on the upper display, without changing OS mixer behavior.

### 0.9.5 — Manual download removal

- Added a single Download / Manage download action with keep/delete confirmation, including removal of the active downloaded book after saving its progress.
- Kept standalone audiobooks, server files and completion status separate from download removal.

### 0.9.4 — Storage and settings

- Automatic downloads now include books that already have listening progress when played or resumed.
- Duplicate downloads are avoided; partial transfers remain resumable.
- Removed the redundant Back to Home entry from Settings.
- Added download failure diagnostics.

### 0.9.3 — Player refinement

- Upper progress bar shows the whole book; lower progress bar shows the current chapter and allows chapter-relative seeking.
- Removed the redundant Stop button and expanded the Back control.
- Corrected the forward and rewind icon geometry.

### 0.9.2 — Navigation and player

- Start in the selected library's Continue Listening view and remember the last library.
- Open series, authors and narrators directly from book details.
- Refined the four-column cover grid, physical-button prompts and icon-based player.
- Introduced a stable, version-independent hosted build workflow.

### 0.9.1 — UI corrections

- Improved cover requests, decoder initialization, retries and artwork cache handling.
- Restored circular button prompts; added a tappable Back action and evenly spaced footer controls.

### 0.9.0 — Dual-screen interface

- Library, Browse, Series, Playlists and Collections tabs with L/R navigation.
- Square artwork, cover grid/list views, search, sort, filters and multi-selection.
- Redesigned setup, player and book details.

### 0.8.6 — Listening tools

- Sleep timers, bookmarks, configurable skip intervals, background playback, download queues and optional next-book playback.
- Local metadata indexing, search and multiple custom roots.

### 0.8.5 — Standalone library

- Local audiobooks without a server, local progress and explicit multi-track book grouping.

### 0.8 — Handheld support

- ARM64 installation, native input, stacked dual-screen rendering, saved login sessions, QWERTY keyboard, and lid/audio lifecycle support.

### 0.7 / 0.7.1 — Offline listening

- Downloaded media, card selection, resumable transfers, offline profiles and completion cleanup.

### 0.6 / 0.6.1 — Progress synchronization

- Server listening history and progress updates, offline session journal and two-way resume synchronization.

### 0.1–0.5.1 — Foundations

- Initial native client, dual-screen prototype, authenticated library browsing, search, playback and Windows development preview.
