# tsusilent

**A Pure, 100% Offline Hi-Res Audio Player & Portable Audiophile Lab for Android (`v5.0.16`)**

*Clean-Room C++17 NDK Audio Engine (`Mysivate Engine v5` — 0% Media3, 0% ExoPlayer, 0% FFmpeg). Native DVD-Audio (`.ISO` / `.AOB` / `.MLP`), WavPack 32-bit/384 kHz, DSD64–DSD512, Direct Linux `usbdevfs` USB DAC Exclusive, ARMv8 NEON TT DR14 Meter, and 64-bit `double` DSP. Zero internet permissions, zero telemetry, pure sound.*

---

## Why `tsusilent`?

Most Android music players rely on Android's system audio stack or third-party wrapper libraries that route audio through the OS mixer, forcing sample rate conversion (SRC) to 48 kHz and limiting support for true audiophile disc formats. **`tsusilent` v5.0.16** replaces the entire playback stack with **`Mysivate Engine v5`** — a self-contained, clean-room **C++17 / ARMv8 NEON** engine built from scratch for bit-exact offline playback and mastering analysis:

- **100% Clean-Room C++17 Engine (0% Media3 / 0% FFmpeg / 0% Guava):** Powered by `MysivateTransportEngine` (3-thread lock-free pipeline: `Decode Producer` → `64-bit Double DSP & Resampler` → `262,144-float Output Ring` → `AAudio / Linux usbdevfs`), verified by 73 native C++17 unit tests.
- **Native DVD-Audio (`.ISO` / `.AOB` / `.MLP`) & 21+ Audio Formats:** Opens 4.7–8.5 GB DVD-Audio disc images directly via a zero-`mmap` 64 KB sliding-window `PagedFdReader` with bit-exact Meridian Lossless Packing (`.MLP` 5.1 24/96 & 2.0 24/192) decoding, multi-PGC `IFO` parsing, and CPPM copy-protection blocking.
- **Direct USB DAC Exclusive (`usbdevfs`) & Dual-Stage Hearing Protection:** Communicates directly with UAC 1.0 & UAC 2.0 USB DACs via Linux `usbdevfs` with hardware `GET_RANGE` / `GET_CUR` / `CS_CLOCK_VALID` verification, Explicit Async Feedback clock telemetry, and dual-stage `< 150 ms` `SafetyAutoKill` protection.
- **100% Offline Architecture:** Declares **zero `INTERNET` permissions**. No cloud accounts, no trackers, no ads — all scanning, DR14 metering, ABX caching, and `.tsubak` backups stay strictly on your device.

---

## Audio Signal Path

Inspect your live bit-depth, sample rate, clock drift, and active DSP stages in real time via the **Audio Signal Path** monitor:

```text
[ Native DSD Mode (1-bit Bit-Perfect — Hardware Verified) ]
  DSF / DFF (DSD64–512) ──► Bypass All DSP ──► C++ usbdevfs Driver (UAC2 RAW_DATA, 0x69 silence) ──► USB DAC (Native 1-bit)

[ Pure Bit-Perfect PCM Mode (DSP Off) ]
  Lossless / DVD-A / WV ──► Bypass DSP ──► C++ usbdevfs Driver (UAC1/UAC2 Locked Clock) ──► USB DAC (Native Rate)

[ Audiophile 64-bit Double (FP64) DSP Mode (DSP On) ]
  21+ Codecs / DSD 64fp ──► HDCD / De-Emphasis (64fp) ──► UPOLS FIR Convolver (NEON)
                        ──► 10-Band PEQ (64fp) ──► Drasula Spatial / Downmix (64fp)
                        ──► Pre-Gain SafetyAutoKill ──► USB DAC (usbdevfs) / AAudio Low-Latency
```

---

## Core Architecture & Features (`v5.0.16`)

### 1. `Mysivate Engine v5` — Clean-Room C++17 Playback & Zero-`mmap` DVD-Audio

- **Three-Thread Lock-Free Transport (`MysivateTransportEngine`):**
  - *Producer Thread:* Decodes audio chunks (`256` frames) into a lock-free `RawPcmChunk` ring buffer with sample-accurate `.CUE` slicing, zero-gap (`0 ms`) track preloading, and decode-error halt protection (never auto-skips endlessly on corrupt files).
  - *DSP & Resampler Thread:* Processes all audio in **64-bit IEEE `double` (`FP64`)** precision with anti-aliased Catmull-Rom fractional rate conversion when hardware rate adaptation is required.
  - *Output Thread:* Feeds a **262,144-float lock-free ring buffer** (`~371 ms` at `352.8 kHz`) to either `UsbDevFsBackend` or `AAudioBackend` (`LOW_LATENCY`, instant `< 1 ms` software ring flush on seek).
- **Native DVD-Audio Disc & Stream Engine (`DvdaDecoder` + `MlpDecoder`):**
  - Parses **UDF 1.02 / ISO-9660** `.ISO` disc images (`AMG_TT_SRPT`, `ATS_01_0.IFO` multi-PGC tables, `AUDIO_PP.IFO` `SAMG` fallback) without `mmap()` so full dual-layer DVD-Audio images open instantaneously with minimal RAM.
  - Bit-exact **Meridian Lossless Packing (`.MLP`)** decoder supporting 1- and 2-substream 5.1 (`24-bit/96 kHz`) and 2.0 (`24-bit/192 kHz`) streams, dynamic FIR/IIR prediction, channel rematrixing, CRC-8 validation, and uncompressed `.AOB` LPCM (`16/20/24-bit`).
  - Automatic **CPPM encryption guard** blocks encrypted commercial DVD-Audio titles cleanly (`-10`) before any audio reaches the output.
- **FP64 DVD-Audio / 5.1 Multichannel Downmix (4 Modes):**
  - **BS.775 Strict (Default):** ITU-R BS.775-3 (`-7.66 dB` headroom, zero clipping, zero limiter, preserves true DR14).
  - **BS.775 + LFE:** Adds the `.1` subwoofer channel (`-6 dB` via 4th-order Linkwitz-Riley low-pass at `120 Hz`).
  - **Disc SMART:** Uses the mastering engineer's `ATS_DMX_COEFF` downmix matrix embedded inside the DVD-Audio `.IFO`.
  - **6ch / Drasula:** Routes discrete 6-channel `[L, R, C, LFE, Ls, Rs]` directly into **Drasula 5.1** binaural rendering on headphones.
- **Album RAM Lock:** Optionally locks an entire album's raw audio files into RAM (`128 MB – 1024 MB` budget) for **0 Flash I/O** during playback.

### 2. Direct Linux `usbdevfs` USB DAC Engine & Dual-Stage Hearing Protection

- **Strict UAC 1.0 & UAC 2.0 Hardware Handshake (`UsbDevFsBackend`):**
  - Detaches Android's kernel `snd-usb-audio` driver cleanly, mutes the Playback `Feature Unit` (strictly separated from microphone/capture units), drops the interface to Zero-Bandwidth `Alt 0` to flush DAC PLL/FIFO buffers, configures UAC2 `Clock Selector` pins, queries hardware-supported sample rates via UAC2 `GET_RANGE (0x02)`, and verifies `SET_CUR` + `GET_CUR` readback + `CS_CLOCK_VALID (0x0200)` before streaming.
  - Real-time **USB Hardware Telemetry** black-box readout: DAC feedback clock (`Hz` & `ppm` drift), wire bit-depth/subslot bytes, `EP OUT` / `FB IN` addresses, and live Isochronous URB / underrun counters.
- **Hardware-Verified Native DSD & `DSD to PCM` (44.1 – 352.8 kHz):**
  - Detects hardware UAC2 `RAW_DATA` (`bmFormats` bit 31 / `bFormatType = 0x04`) for **Native 1-bit DSD** (`DSD64 – DSD512`) with DSD silence byte `0x69` and automatic DSP bypass.
  - For PCM DACs, `DSD to PCM` uses a **Multistage 64-bit `double` decimator** (128-tap symmetric Byte-LUT `120.8 dB` alias rejection + 31-tap & 111-tap `> 107.4 dB` Half-Band brickwall filters) with selectable `44.1 / 88.2 / 176.4 / 352.8 kHz` output (`44.1 kHz` default; rates unsupported by the attached DAC are hardware-locked in Settings).
- **Dual-Stage Hearing Safety Auto-Kill (`SafetyAutoKill`):**
  - Inspects audio **before** digital volume attenuation inside `DspPipeline64` and again immediately **before** USB wire serialization inside `UsbDevFsBackend`. Automatically mutes and halts playback in **`< 150 ms`** if dangerous DC offset (`>= 0.65`) or uncorrelated full-scale white-noise bursts occur — even when digital volume is lowered to `-20 dB`.

### 3. ARMv8 NEON TT DR14 Dynamic Range Meter (`tsu-NEON`)

- **Official TT DR14 Algorithm + 4x Oversampled True Peak:** Computes exact RMS, peak, Crest Factor, and official **DR14** scores (`DR1` – `DR20+`) accelerated with **ARMv8 NEON SIMD** intrinsics.
- **Flexible Measurement:** Measure single tracks, full albums, `.CUE` tracks, or multi-group DVD-Audio `.ISO` titles from the Library, or **hold the Play button for 4 seconds** on Now Playing for an instant live DR14 diagnostic report.

### 4. 64-bit `double` DSP Suite: FIR Convolver, 10-Band PEQ, HDCD & Drasula Spatial

- **UPOLS Partitioned FFT FIR Convolver (`ARM NEON`):** Zero-allocation Uniformly Partitioned Overlap-Save convolution (`B = 512`, `FFT = 1024`, up to `65,536 taps/ch`) supporting Mono, Stereo, and 4-channel True-Stereo BRIR (`.wav`, `RF64`, `.irs` from AutoEq, Viper4Android, JamesDSP, HeSuVi / Impulcifer) with 64-tap Kaiser-Sinc auto-resampling (`44.1 – 384 kHz`), FFT Auto-Headroom, and phase-aligned Wet/Dry mix.
- **64-bit 10-Band Parametric EQ:** Transposed Direct Form II Biquad filters (Low-Shelf, Peak, High-Shelf), Negative Preamp (`-24.0` to `0.0 dB`), interactive **Frequency Response Graph**, and direct **AutoEQ / Equalizer APO** `.txt` import.
- **Front-End Restoration (`64fp`):** Real-time **HDCD Decoder (16 → 20-bit)** with dual-packet Type A/B sync verification (`Peak Extension +6 dB` & `Low-Level Gain`) and **Auto De-Emphasis (IEC 60908 — 50µs / 15µs)** triggered automatically by `.CUE` `FLAGS PRE` or FLAC/ID3 tags.
- **Drasula Spatial Engine & Hardware Output Guard:** 64-bit spatial processing (**3D Studio**, **Drasula 3D**, **Drasula 5.1**, **Drasula 8D**) with an automatic **Hardware Output Guard** that enforces Bit-Perfect Bypass on a phone's single mono speaker and unlocks binaural spatialization on headphones or USB DACs.
- **Headphone Auto Volume (RAM-Only Privacy):** Optional voice-band (`300 – 3400 Hz`) ambient speech detector when wearing headphones — processes microphone spectral energy transiently in RAM with **zero audio recording or disk writes**.

### 5. ABX Mastering Arena & Audio X-Ray (`Phase Null Test: A − B`)

- **Direct `Mysivate Core 64fp` Dual-Deck Comparison:** Compare any two masters side-by-side across different sample rates and formats — including **DVD-Audio (`.ISO`/`.AOB`/`.MLP`)**, **WavPack 32-bit/384 kHz**, **DSD64–512**, **FLAC/WAV**, and **`.CUE` tracks**.
- **Sub-Sample Auto Alignment & EBU R128 Matching:** 2-anchor FFT Cross-Correlation + Parabolic Interpolation (`< 0.05 ms` precision), automatic 180° polarity detection, analog tape speed drift compensation, and **ITU-R BS.1770-4 / EBU R128** loudness matching.
- **Audio X-Ray ($A - B$) & Blind ABX:** Real-time **Null Depth (dB)** meter, difference gain boost (`0 / +6 / +12 / +18 dB`), micro-offset nudging (`±0.1 / ±0.5 ms`), and 10- or 16-trial randomized blind ABX testing with exact binomial $p$-value statistics.

### 6. Immersive UI, Spotify-Style Landscape Split Lyrics & 12 Home Screen Widgets

- **Edge-to-Edge Immersive UI & Landscape Split-View:** Hides system status bar clock/battery for distraction-free listening; rotating to landscape switches automatically to a 2-pane console with a **Spotify-Windows-style right-side live synced Lyrics split panel** (tap any lyric line to seek).
- **Library, Wrapped & Offline Backup:** Full Scan & Folder Scan (SAF), `.CUE` & embedded FLAC `CUESHEET` splitting, Lock Screen Player, Sleep Timer, **Weekly Top 20 Wrapped** card export, and **`SaveYourself` (`.tsubak`)** encrypted/offline library & DSP backup.
- **12 Instant-Response Home Screen Widgets (6 Classic + 6 Real-Physics Liquid Glass):**
  - *6 Classic Widgets:* `Cover Card (2×2)`, `Cover Only (2×2)`, `Compact Pill Bar (4×1)`, `Live Lyrics Bar (4×1)`, `Full Deck (4×2)`, and `Wave Seek Deck (4×2)` (30 FPS vector wave + 16-zone touch-to-seek).
  - *6 Liquid Glass Widgets:* `Liquid Glass Card (2×2)`, `Liquid Glass Cover (2×2)`, `Liquid Glass Pill (4×1)`, `Liquid Glass Lyrics (4×1)`, `Liquid Glass Full Deck (4×2)`, and `Liquid Glass Wave Deck (4×2)` rendered with physical Snell RGB chromatic dispersion and Fresnel bevel highlights.

---

## Supported Formats & Codecs (21+)

| Category | Supported Formats & Specifications |
| :--- | :--- |
| **DVD-Audio Native** | `.ISO` *(UDF 1.02 / ISO-9660 via zero-mmap `PagedFdReader`)*, `.AOB` *(LPCM 16/20/24-bit & MLP)*, `.MLP` *(Meridian Lossless Packing 5.1 24/96 & 2.0 24/192 bit-exact)* |
| **DSD Hi-Res** | `.DSF`, `.DFF` *(DSD64 – DSD512, `2.82 – 22.58 MHz` — Hardware UAC2 Native 1-bit & Multistage 64fp PCM)* |
| **Lossless PCM** | `FLAC`, `Ogg FLAC`, `WavPack (.wv 8–32-bit / 384 kHz + .wvc + wvx)`, `ALAC (.alac / .m4a)`, `Monkey's Audio (.ape)`, `True Audio (.tta)`, `Shorten (.shn)`, `WAV` *(PCM / Float / ADPCM)*, `RF64`, `AIFF / AIFC`, `Apple CAF (.caf)`, `Sun/NeXT AU (.au)`, `QOA (.qoa)` |
| **Containers & Lossy** | `Matroska (.mka / .webm)` *(custom EBML demuxer)*, `MP3`, `AAC`, `Ogg Vorbis`, `Ogg Opus` *(via Android system `libmediandk`)* |
| **Cue Sheets & Lyrics** | External `.cue` *(UTF-8 / UTF-16 / ANSI, `FLAGS PRE`, `REM HDCD`)*, embedded FLAC `CUESHEET`, `.lrc`, embedded `LYRICS` / `USLT` / `©lyr`, `ID3v1/v2`, `VorbisComment`, `APEv2` |
| **DSP & Calibration** | `.txt` *(AutoEQ / Equalizer APO PEQ)*, `.wav` / `RF64` / `.irs` *(Mono, Stereo, 4ch True-Stereo BRIR)* |

---

## Privacy & Permissions

`tsusilent` strictly enforces a **100% offline** design:

- **No `INTERNET` permission** — the application cannot open network sockets or transmit telemetry.
- **Storage / SAF (`READ_MEDIA_AUDIO` / `MANAGE_EXTERNAL_STORAGE`):** Used solely to scan local audio files, read `.cue`/`.lrc`/`.wav`/`.irs` files, and export/import `.tsubak` backups.
- **USB Host (`usbdevfs`, optional):** Activated only when you connect a USB DAC and enable **USB Exclusive Direct** mode.
- **Microphone (`RECORD_AUDIO`, optional):** Requested only if you enable **Headphone Auto Volume**; performs transient `300 – 3400 Hz` speech detection in RAM with zero recording.
- **Lock Screen / Overlay (`USE_FULL_SCREEN_INTENT` / `SYSTEM_ALERT_WINDOW`, optional):** Used only when you enable the **Lock Screen Player** in Settings.

---

## Credits

- **Presented by:** [Tshusui](https://www.instagram.com/tshusui_/?hl=en) *(Developer — Mysivate by Tshusui)*
- **Software Tester:** MeloBall

*`tsusilent` is the official public release name for the original `tsusui**de` project.*

---

## Open Source Licenses

**tsusilent** is a closed-source application built using the following open-source libraries, each licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0):

- **AndroidX & Jetpack Compose** (Core KTX, Lifecycle, Material 3, Navigation, Room, DataStore, Palette, DocumentFile) — © The Android Open Source Project
- **Kotlin Standard Library & Kotlinx Coroutines** — © JetBrains s.r.o. and Kotlin Programming Language contributors
- **Coil** (`coil-compose`) — © Coil Contributors
- **Android System `libmediandk`** — Used dynamically at runtime for MP3, AAC, and Opus decoding
