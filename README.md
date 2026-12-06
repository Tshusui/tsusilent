[tsusilent_v3_0_0_readme.md](https://github.com/user-attachments/files/35941860/tsusilent_v3_0_0_readme.md)
# tsusilent

**A Pure, 100% Offline Hi-Res Audio Player & Portable Audiophile Lab for Android**

*5 Custom C++17 NDK Engines. Bypass the Android Audio Mixer. Native PCM up to 384 kHz & Native 1-bit DSD up to DSD512. Zero telemetry, zero internet permissions, pure sound.*

---

## Why `tsusilent`?

Most Android music players route audio through the standard Android Audio Mixer, forcing sample rate conversion (SRC) to 48 kHz and degrading Hi-Res tracks. **`tsusilent` v3.0.0** is engineered from the ground up as an offline Hi-Res playback and mastering workbench for audiophiles who demand uncompromised fidelity:

- **5 Custom C++17 / NDK Engines (ARM NEON):** Powered by dedicated native engines for **USB Exclusive Audio**, **HDCD & Auto De-Emphasis**, **UPOLS Partitioned FFT FIR Convolver**, **DSD64–DSD512 Multistage 64fp**, and **ABX Mastering Arena / Phase Null Test**.
- **True Bit-Perfect PCM & Hardware-Locked Native DSD:** Communicates directly with Linux `usbdevfs` to claim exclusive control of your USB DAC (UAC 1.0 & UAC 2.0), supporting Bit-Perfect PCM up to **384 kHz** and hardware-verified **Native 1-bit DSD** up to **DSD512**.
- **Minimalist 5-Tab Liquid Glass UI:** All studio-grade DSP and analysis tools are integrated cleanly into a distraction-free 5-tab interface with AGSL optical refraction and Material You 3 dynamic theming.
- **100% Offline Philosophy:** Zero `INTERNET` permissions. No ads, no analytics, no cloud accounts—just your local music library.

---

## Audio Signal Path

Inspect your exact real-time audio chain directly inside the app via the **Audio Signal Path** monitor:

```text
[ Native DSD Mode (1-bit Bit-Perfect — Hardware Verified) ]
  DSF / DFF (DSD64–512) ──► Bypass All DSP ──► C++ USB Driver (UAC2 RAW_DATA, 0x69 silence) ──► USB DAC (Native 1-bit)

[ Pure Bit-Perfect PCM Mode (DSP Off) ]
  Lossless File (44.1 – 384 kHz) ──► Bypass DSP ──► Custom C++ USB Driver (usbdevfs) ──► USB DAC (Native Rate)

[ Audiophile 64-bit / 32-bit Float DSP Mode (DSP On) ]
  PCM / DSD64–512 (Multistage 64fp) ──► HDCD / De-Emphasis (64fp) ──► UPOLS FIR Convolver (NEON)
                                    ──► 10-Band PEQ (64fp) ──► Surround DSP ──► TPDF Dither ──► USB DAC / AudioTrack
```

---

## Core Features

### 1. Native USB DAC Engine & Hardware-Locked Native DSD (`C++17 / NDK`)

- **USB Exclusive Direct Mode:** Supports UAC 1.0 & UAC 2.0 DACs/dongles, locking native PCM sample rates from **44.1 kHz to 384 kHz** and UAC2 clocks up to **705.6 / 768 kHz**.
- **Hardware-Verified Native DSD (1-bit Bit-Perfect):** Parses UAC2 `RAW_DATA` descriptors (`bmFormats` bit 31 / `bFormatType = 0x04`) to detect real hardware Native DSD capability. The toggle stays hardware-locked if the connected DAC does not support Native DSD. When active, all DSP and software volume are bypassed, and DSD silence byte `0x69` is used during 32 ms PLL lock and pause to eliminate pops.
- **Glitch-Free Multitasking:** Powered by a **4 MB Lock-free SPSC Ring Buffer**, real-time thread priority (`PRIO_PROCESS -19`), and a **64 ms Isochronous queue (16 URBs)**.
- **Clean Clock Switching & Independent USB Volume:** Automatic Zero-Bandwidth (`Alt 0`) reset with PLL/FIFO stabilization, plus hardware-parsed Feature Unit detection for **Hardware**, **Hybrid**, and **Digital** (`-60 dB` to `0 dB`) volume control.

### 2. DSD64 – DSD512 Multistage 64fp Engine (`C++17 / NDK`)

- **Native Media3 Extractor:** Direct `.dsf` and `.dff` playback with accurate seeking (`DsdSeekMap`), gapless support, and proper Sony DSF header parsing (`DSD64 / 128 / 256 / 512`, `2.82 – 22.58 MHz`).
- **Multistage 64-bit `double` Decimation:** Stage 1 uses an 8x symmetric 128-tap Byte-LUT (`120.8 dB` alias rejection), followed by 2x Half-Band stages (31-tap intermediate `> 96 dB`, 111-tap final `> 107.4 dB`).
- **Flexible PCM Output (44.1 – 384 kHz):** Direct power-of-two bypass for the 44.1 kHz family (`44.1 / 88.2 / 176.4 / 352.8 kHz`) and 32-tap 64fp Kaiser-Sinc resampling for the 48 kHz family (`48 / 96 / 192 / 384 kHz`), with `+3.0 dB` SACD level compensation and soft peak limiting.

### 3. Front-End DSP: HDCD Decoder & Auto De-Emphasis (`C++17 / NDK`)

- **Real-Time HDCD Decoder (16 → 20-bit):** Scans LSB sync packets (Type A/B with dual-packet verification) and `REM HDCD` / tag metadata to decode **Peak Extension (+6 dB)** and **Low-Level Gain** in 64-bit `double` precision.
- **Auto De-Emphasis (IEC 60908 — 50µs / 15µs):** 64-bit `double` Biquad filter (`< 0.05 dB` accuracy across 20 Hz – 20 kHz) with 15 ms click-free crossfade, automatically triggered by CUE `FLAGS PRE` or FLAC/ID3 `PRE_EMPHASIS` tags.
- **Bit-Perfect Safe:** Standard PCM tracks without HDCD or Pre-Emphasis flags pass through untouched.

### 4. UPOLS Partitioned FFT FIR Convolver & 64-bit 10-Band PEQ (`ARM NEON`)

- **Zero-Allocation FIR Convolver:** Uniformly Partitioned Overlap-Save FFT (`B = 512`, `FFT = 1024`, up to `65,536 taps/ch`) accelerated with **ARM NEON SIMD** and lock-free static ring buffers.
- **Mono, Stereo & True-Stereo 4ch BRIR:** Supports `.wav` / RF64 / `.irs` impulse responses (AutoEq, Viper4Android, JamesDSP, HeSuVi / Impulcifer `LL, LR, RL, RR`), with 64-tap Kaiser-Sinc auto-resampling (44.1 – 384 kHz), FFT Auto-Headroom (up to `-18 dB`), phase-aligned Wet/Dry Mix, and a built-in BRIR sample generator.
- **64-bit Parametric EQ (1–10 Bands):** Transposed Direct Form II Biquad filters (Low-Shelf, Peak, High-Shelf), Negative Preamp (`-24.0` to `0.0 dB`), real-time **Frequency Response Graph**, and direct **AutoEQ / Equalizer APO** `.txt` import.

### 5. ABX Mastering Arena & Audio X-Ray (`Phase Null Test: A − B`)

- **Dual-Deck `mmap` Engine:** Compares two masters side-by-side without Java heap overhead—supporting cross-sample-rate and cross-format comparisons, including **DSD (`.dsf`/`.dff`) vs. FLAC/WAV** and `.CUE` tracks.
- **Sub-Sample Auto Alignment & EBU R128 Matching:** 2-anchor FFT Cross-Correlation + Parabolic Interpolation (`< 0.05 ms` precision within `±6s`), automatic 180° polarity detection, **Analog Tape Speed Drift** compensation, and **ITU-R BS.1770-4 / EBU R128** loudness matching (attenuates the louder track only).
- **Audio X-Ray ($A - B$):** Listen exclusively to the phase-inverted difference between two masters with a real-time **Null Depth (dB)** meter, difference gain boost (`0 / +6 / +12 / +18 dB`), micro-offset tuning (`±0.1 / ±0.5 ms`), and polarity flip.
- **Blind ABX Test:** 10 or 16 randomized trials (`SecureRandom`), seamless A-B Loop, 10 ms Equal-Power crossfade, and exact binomial $p$-value statistics.

### 6. Hi-Res Library, Liquid Glass UI, Wrapped & Widgets

- **Flexible Scanning & CUE Sheets:** **Full Scan** and **Folder Scan (SAF)** with native external `.cue` (UTF-8 / UTF-16 / ANSI, `FLAGS PRE`, `REM HDCD`) and embedded FLAC `CUESHEET` splitting.
- **AGSL Liquid Glass & Material You 3:** Dynamic album art color extraction (Light, Dark, System), full-screen offline synced `.lrc` & embedded lyrics, Lock Screen Player, Sleep Timer, **Weekly Wrapped** stats with shareable card export, and **`SaveYourself`** offline `.tsubak` backup/restore.
- **Instant-Response Home Widgets:** Direct `PendingIntent` service binding across HyperOS and Samsung One UI (`Cover Card`, `Cover Overlay`, `Glass Cover Card`, `Compact Pill Bar`, `Lyrics Bar`, `Full Deck`, and `Wave Deck`).

---

## Supported Formats & Codecs

| Category | Supported Formats |
| :--- | :--- |
| **Lossless / Hi-Res PCM** | `FLAC`, `WAV (PCM)`, `ALAC (.alac / .m4a)`, `AIFF (.aiff / .aif)`, `WavPack (.wv)`, `Monkey's Audio (.ape)` |
| **DSD (Native & 64fp PCM)** | `DSF`, `DFF` *(DSD64 – DSD512, built-in C++17 Multistage 64fp & UAC2 Native DSD)* |
| **Lossy / Containers** | `MP3`, `AAC`, `OGG (Vorbis)`, `Opus`, `MKA`, `WebM`, `WMA`, `AMR`, `3GP` |
| **Cue & Lyrics** | `.cue` *(with `FLAGS PRE` & `REM HDCD`)*, embedded FLAC `CUESHEET`, `.lrc`, embedded `LYRICS` / `USLT` / `©lyr` |
| **DSP & Convolution** | `.txt` *(AutoEQ / Equalizer APO PEQ)*, `.wav` / `RF64` / `.irs` *(Mono, Stereo, 4ch True-Stereo BRIR)* |

---

## Privacy & Permissions

`tsusilent` strictly adheres to a **100% offline** architecture:

- **No `INTERNET` permission** — the app cannot connect to any server.
- Storage permissions (`READ_MEDIA_AUDIO` / `MANAGE_EXTERNAL_STORAGE` / SAF) are used solely to scan local audio, read `.cue`/`.lrc`/`.wav`/`.irs` files, and perform user-confirmed file deletions.
- USB permissions are requested only when you explicitly enable **USB Exclusive Direct** mode with a connected DAC.

---

## Credits

- **Presented by:** [Tshusui](https://www.instagram.com/tshusui_/?hl=en) *(Developer)*
- **Software Tester:** MeloBall

*`tsusilent` is the official public release name for the original `tsusui**de` project.*

---

## Open Source Licenses

**tsusilent** is a closed-source application built using the following open-source libraries, each licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0):

- **AndroidX & Jetpack Compose** (Core KTX, Lifecycle, Material 3, Navigation, Room, DataStore, Palette, DocumentFile) — © The Android Open Source Project
- **Jetpack Media3** (`exoplayer`, `session`, `common`, `ui`) — © The Android Open Source Project
- **Kotlin Standard Library & Kotlinx Coroutines** — © JetBrains s.r.o. and Kotlin Programming Language contributors
- **Coil** (`coil-compose`) — © Coil Contributors
- **Google Guava** — © The Guava Authors
