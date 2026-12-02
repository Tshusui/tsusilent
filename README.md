[readme_md_tsusilent.md](https://github.com/user-attachments/files/35694794/readme_md_tsusilent.md)
# tsusilent

**A Pure, 100% Offline Hi-Res Audio Player for Android**

*Bypass the Android Audio Mixer. Lock native sample rates up to 384 kHz. Zero telemetry, zero internet permissions, pure sound.*

## Why `tsusilent`?

Most Android music players route audio through the standard Android Audio Mixer, forcing sample rate conversion (SRC) to 48 kHz and degrading Hi-Res tracks. **`tsusilent`** is engineered from the ground up for audiophiles who demand uncompromised playback:

* **Custom Native C++17 / NDK USB Audio Driver:** Communicates directly with Linux `usbdevfs` to claim exclusive control of your USB DAC (UAC 1.0 & UAC 2.0), completely bypassing the Android Audio Mixer and SRC.

* **True Bit-Perfect & 64-bit DSP:** Choose between **Pure Bit-Perfect** integer PCM pass-through or **USB Direct + 32-bit Float PEQ** calculated internally in 64-bit Double precision with TPDF dithering.

* **100% Offline Philosophy:** Zero `INTERNET` permissions. No ads, no analytics, no background tracking—just your local music library.

## Audio Signal Path

View your exact real-time audio chain directly inside the app via the **Audio Signal Path** monitor:

```
[ Pure Bit-Perfect Mode (PEQ Off) ]
  Lossless File (44.1 – 384 kHz) ──► Bypass DSP ──► Custom C++ USB Driver (usbdevfs) ──► USB DAC (Native Rate)

[ Audiophile DSP Mode (PEQ On) ]
  Lossless File (44.1 – 384 kHz) ──► 64-bit Double Biquad PEQ (32-bit Float + TPDF) ──► USB DAC (Native Rate)

[ System Output Mode (Speaker / 3.5mm / Bluetooth) ]
  Audio File ──► Optional 64-bit PEQ ──► Universal 16-bit PCM Output ──► Android AudioTrack

```

## Core Features

### 1. Native USB DAC Engine (C++17 / NDK)

* **USB Exclusive Direct Mode:** Supports UAC 1.0 & UAC 2.0 DACs/dongles, locking native sample rates from **44.1 kHz up to 384 kHz**.

* **Glitch-Free Multitasking:** Powered by a **4 MB Lock-free SPSC Ring Buffer**, real-time thread priority (`PRIO_PROCESS -19`), and a **64 ms Isochronous queue (16 URBs)** to eliminate stuttering even when switching to heavy apps.

* **Clean Clock Switching:** Automatic Zero-Bandwidth (`Alt 0`) reset with PLL/FIFO stabilization and smooth volume ramping when switching sample rates (e.g., `192 kHz ↔ 44.1 kHz`).

* **Independent USB Volume Control:** Hardware-parsed Feature Unit detection for true **Hardware Volume**, **Hybrid Volume**, and smooth **Digital Volume** (`-60 dB` to `0 dB`) with side hardware key support.

### 2. 64-bit Parametric Equalizer (PEQ)

* **1 to 10-Band PEQ:** Supports Low-Shelf, Peak, and High-Shelf filters using Transposed Direct Form II Biquad math in **64-bit Double** precision.

* **Clipping Protection:** Negative Preamp (`-24.0 dB` to `0.0 dB`) with a real-time **Frequency Response Graph**.

* **AutoEQ Compatible:** Import `.txt` profiles directly from **AutoEQ** or **Equalizer APO**, and switch between saved profiles effortlessly.

### 3. Hi-Res Library & CUE Sheet Management

* **Flexible Scanning:** **Full Scan** (with All Files Access) and **Folder Scan** (via SAF).

* **Native CUE Support:** Automatically splits single-file albums from external `.cue` sheets (UTF-8 / UTF-16 / ANSI) and embedded FLAC `CUESHEET` tags.

* **Smart Filtering:** Verifies real DSD binary headers (`DSD ` / `FRM8...DSD `) to ignore non-audio files and system/cache folders.

* **Advanced Sorting & Management:** 8 track sorting modes (Metadata Order, Recently Added, A–Z, Z–A, File Size, Duration), strict `Album → Disc → Track` ordering, **Auto Next Album** (runs reliably in Foreground Service on Android 16 / One UI 8), and 2-level deletion (App-only or Permanent File Deletion).

### 4. Material You 3 UI, Offline Lyrics & Zero-Latency Widgets

* **Dynamic Album Art Theming:** Real-time Material Design 3 color extraction with Light, Dark, and System modes.

* **Full-Screen Offline Lyrics:** Reads `.lrc` synced files (auto-scroll & tap-to-seek) and embedded tags (FLAC Vorbis, MP3 ID3v2 `USLT`, M4A `©lyr`).

* **3 Instant-Response Home Widgets:** Direct `PendingIntent` service binding for near-zero touch latency, dynamic album tinting, and responsive scaling across HyperOS and Samsung One UI 6 / 8:

  * **Cover Card (`2×2`)** • **Compact Pill Bar (`4×1`)** • **Full Deck (`4×2`)**

* **Lock Screen & Notification Controls:** Crisp `ARGB_8888` album art on Samsung One UI 8+ Lock Screen / Now Bar, complete with 5 media controls (`Shuffle`, `Prev`, `Play/Pause`, `Next`, `Repeat`).

* **Exact Session Resume:** Automatically remembers your queue, track, and exact millisecond timestamp across app restarts.

## Supported Formats & Codecs

| Category | Supported Formats | 
| ----- | ----- | 
| **Lossless / Hi-Res** | `FLAC`, `WAV (PCM)`, `ALAC (.alac / .m4a)`, `AIFF (.aiff / .aif)`, `WavPack (.wv)`, `Monkey's Audio (.ape)` | 
| **DSD** | `DSF`, `DFF` *(verified via binary magic header; decoding depends on hardware/renderer)* | 
| **Lossy / Containers** | `MP3`, `AAC`, `OGG (Vorbis)`, `Opus`, `MKA`, `WebM`, `WMA`, `AMR`, `3GP` | 
| **Cue & Lyrics** | `.cue`, embedded FLAC `CUESHEET`, `.lrc`, embedded `LYRICS` / `USLT` / `©lyr` | 
| **EQ Profiles** | `.txt` *(AutoEQ / Equalizer APO format)* | 

## Privacy & Permissions

`tsusilent` strictly adheres to a **100% offline** architecture:

* **No `INTERNET` permission** — the app cannot connect to any server.

* Storage permissions (`READ_MEDIA_AUDIO` / `MANAGE_EXTERNAL_STORAGE` / SAF) are used solely to scan local audio, read `.cue`/`.lrc` files, and perform user-confirmed file deletions.

* USB permissions are requested only when you explicitly enable **USB Exclusive Direct** mode with a connected DAC.

## Credits

* **Presented by:** [Tshusui](https://www.instagram.com/tshusui_/?hl=en) *(Developer)*

* **Software Tester:** MeloBall

tsusilent is the official public release name for the original tsusui**de project.

## Open Source Licenses

**tsusilent** is a closed-source application built using the following open-source libraries, each licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0):

* **AndroidX & Jetpack Compose** (Core KTX, Lifecycle, Material 3, Navigation, Room, DataStore, Palette, DocumentFile) — © The Android Open Source Project
* **Jetpack Media3** (`exoplayer`, `session`, `common`, `ui`) — © The Android Open Source Project
* **Kotlin Standard Library & Kotlinx Coroutines** — © JetBrains s.r.o. and Kotlin Programming Language contributors
* **Coil** (`coil-compose`) — © Coil Contributors
* **Google Guava** — © The Guava Authors
