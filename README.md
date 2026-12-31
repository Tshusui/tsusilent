# tsusilent

**A Flagship Hi-Res Audio Player & Portable Audiophile Lab for Android (`v5.2.0`)**
## Interface

### Material You 3
![tsusilent Material You 3](assets/ui-material-you-3.jpg)

### Liquid Glass
![tsusilent Liquid Glass](assets/ui-liquid-glass.png)

*Built around **`Mysivate Engine v5`** — a 100% Clean-Room C++17 / ARMv8 NEON Audio Engine (0% Media3, 0% ExoPlayer, 0% FFmpeg, 0% Guava), verified by 78 native C++17 unit tests. Native DVD-Audio (`.ISO` / `.AOB` / `.MLP`), WavPack 32-bit/384 kHz, DSD64–DSD512, Direct Linux `usbdevfs` USB DAC Exclusive, 64-bit `double` DSP, ARMv8 NEON TT DR14 Meter, Offline Sonic Canvas Galaxy, Real-Time Visualizers, and 120fps Physical Liquid Glass Pro.*

---

## Two Editions — One Uncompromised Hi-Res Core

> **Core Philosophy:** Whether you choose the **Pure Offline** or **Streaming** build, **`tsusilent` is first and foremost an uncompromised local Hi-Res audio player and portable mastering lab.** In the Streaming Edition, online search, playback, downloading, and Live Radio are strictly **secondary convenience utilities** routed through the exact same `Mysivate` 64-bit DSP & USB DAC pipeline — never a compromise on bit-exact offline engineering.

| Specification | Pure Offline Edition (`v5.2.0-offline`) | Streaming Edition (`v5.2.0-streaming`) |
| :--- | :--- | :--- |
| **Primary Focus** | **100% Pure Offline Hi-Res Playback & Audiophile Lab** | **Hi-Res Local Core** + Optional Streaming / Live Radio |
| **Audio Engine & DSP** | Full `Mysivate Engine v5` C++17 (21+ formats, DVD-A, DSD512, USB DAC Exclusive, 64-bit DSP, DR14, ABX, Visualizers, Sonic Canvas) | Identical `Mysivate Engine v5` C++17 Core |
| **Network Permissions** | **Zero** (`0` `INTERNET`, `0` `ACCESS_NETWORK_STATE`, `0` bytes network I/O) | `INTERNET` & `ACCESS_NETWORK_STATE` *(used strictly on explicit user action)* |
| **APK Footprint & Stack** | Ultra-clean, lightweight — **no `yt-dlp`, no `libpython.zip.so`** | Includes YouTube InnerTube/WebView V8, SoundCloud API v2, embedded `yt-dlp` fallback & `ntfy.sh` Live Radio |
| **5-Tab Navigation Layout** | `Albums & Playlists` · `Tracks` · **`Wrapped` (Center)** · `PEQ` · `Settings` | `Albums & Playlists` · `Tracks` · `Streaming` · `PEQ` · `Settings` |
| **UI & Visuals** | **Physical Liquid Glass Pro (120fps)** + Android 17 Deep Color + **Live 3-Mode Language Switcher** *(Default EN/VI · Pure English · Pure Vietnamese)* | **Physical Liquid Glass Pro (120fps)** + Android 17 Deep Color |
| **Telemetry / Ads / Accounts** | **0% — Zero trackers, zero ads, zero accounts** | **0% — Zero trackers, zero ads, zero accounts** |

---

## Why `tsusilent`?

Most Android music players wrap Android's OS media stack or FFmpeg, routing audio through the system mixer (forcing 48 kHz SRC) while ignoring true optical disc masters and objective acoustic tooling. **`tsusilent` v5.2.0** replaces the entire stack from file descriptor to USB isochronous packet with five purpose-built C++17 engines:

1. **`MysivateTransportEngine` (3-Thread Lock-Free C++17 Core — 78/78 Unit Tests):** Decodes 21+ Hi-Res formats including **native 4.7–8.5 GB DVD-Audio `.ISO` / `.AOB` / Meridian `.MLP`** via a zero-`mmap` `2 MB` LRU `PagedFdReader`, **WavPack 32-bit/384 kHz**, and **DSD64–DSD512** with gapless `0 ms` transitions.
2. **`UsbDevFsBackend` & Dual-Stage `SafetyAutoKill`:** Speaks directly to UAC 1.0 / 2.0 USB DACs over Linux `usbdevfs` with hardware clock verification, Async Feedback telemetry (`Hz` / `ppm` / URB), hardware Native 1-bit DSD, and `< 150 ms` DC/noise hearing protection.
3. **`DspPipeline64` (Pure IEEE `double` FP64 DSP):** Real-time HDCD (16 → 20-bit), Auto De-Emphasis, **`tsu-limiter`** smart headroom booster, **UPOLS Partitioned FFT FIR Convolver (NEON)**, **64-bit 10-Band PEQ**, and **Drasula Spatial (3D / 5.1 / 8D)**.
4. **Portable Mastering & Analysis Lab (`tsu-NEON` DR14 + `ABX Arena` + `RealtimeAudioAnalyzer`):** Instant 0.7-second Play-hold TT DR14 + 4× True Peak (`dBTP`), Dual-Deck sub-sample aligned ABX & Phase Null X-Ray ($A - B$), plus IEC 60268-17 Dual VU Meters, 192 kHz Ultrasonic Spectrum, and foobar2000-style Dual Spectrogram.
5. **`SonicFingerprinter` (100% Offline Audio Galaxy & 3-Layer Discovery):** Clean-room C++17 FFT acoustic vector extraction (32-float timbre/rhythm/chroma signature) powering an interactive **Sonic Canvas** star-map with Lasso playlist creation, Sonic Path mood trajectories, and Forgotten Gems discovery — zero cloud, zero external AI APIs.

---

## Live Audio Signal Path

Inspect every stage from source bit-depth and sample rate to DAC clock drift and active DSP in real time via the **Audio Signal Path** monitor:

~~~text
[ Native DSD — 1-bit Bit-Perfect (Hardware Verified) ]
  DSF / DFF (DSD64–512)
    ├─► Bypass All DSP
    ├─► C++ usbdevfs (UAC2 RAW_DATA, 0x69 silence)
    └─► USB DAC (Native 1-bit)

[ Pure Bit-Perfect PCM (DSP Off) ]
  Lossless / DVD-A / WV
    ├─► Bypass DSP
    ├─► C++ usbdevfs (UAC1/UAC2 Locked Clock)
    └─► USB DAC (Native Sample Rate)

[ Audiophile 64-bit Double (FP64) DSP (DSP On) ]
  21+ Codecs / DSD 64fp
    ├─► HDCD / De-Emphasis ──► UPOLS FIR (NEON)
    ├─► 10-Band PEQ ──► tsu-limiter ──► Drasula / Downmix
    ├─► Pre-Gain SafetyAutoKill ──► USB DAC / AAudio
    └─► RealtimeAudioAnalyzer (Zero Bit-Perfect Impact)
~~~

---

## Complete Engine & Feature Architecture (`v5.2.0`)

### 1. `Mysivate Engine v5` — Clean-Room C++17 Playback, DVD-Audio & WavPack 384 kHz

- **Three-Thread Lock-Free Transport (`MysivateTransportEngine`):**
  - *Decode Producer Thread:* Streams `256`-frame blocks into a lock-free `RawPcmChunk` ring with sample-accurate `.CUE` slicing, zero-gap (`0 ms`) track preloading, and decode-error halt safety (never auto-skips endlessly through broken files).
  - *FP64 DSP & Resampler Thread:* Runs the entire signal chain in **64-bit IEEE `double`** precision with automatic anti-aliased Catmull-Rom fractional resampling only when hardware limits require rate adaptation.
  - *Output Thread:* Feeds a **262,144-float lock-free ring buffer** (`~371 ms` at `352.8 kHz`) to `UsbDevFsBackend` or `AAudioBackend` (`LOW_LATENCY`, `< 1 ms` software ring flush on seek, automatic output recovery after headphone unplug).
- **Native DVD-Audio Disc & Stream Engine (`DvdaDecoder` + `MlpDecoder`):**
  - Reads **UDF 1.02 / ISO-9660** `.ISO` disc images (`AMG_TT_SRPT`, multi-PGC `ATS_01_0.IFO`, `AUDIO_PP.IFO` `SAMG` fallback) through a zero-`mmap` `2 MB` LRU `PagedFdReader` — dual-layer `8.5 GB` images open instantaneously without exhausting RAM.
  - Bit-exact **Meridian Lossless Packing (`.MLP`)** decoding for 1- and 2-substream 5.1 (`24-bit/96 kHz`) and 2.0 (`24-bit/192 kHz`) streams with dynamic FIR/IIR prediction, channel rematrixing, CRC-8 & **`lossless_check_data` verification**, uncompressed `.AOB` LPCM (`16/20/24-bit`), and automatic **CPPM encryption blocking (`-10`)**.
  - **4 FP64 Multichannel Downmix Modes:** `BS.775 Strict` (`-7.66 dB` headroom, zero clipping, preserves DR14), `BS.775 + LFE` (`-6 dB` via 4th-order Linkwitz-Riley `120 Hz` LPF), `Disc SMART` (disc-authored `ATS_DMX_COEFF` matrix from `.IFO`), and `6ch → Drasula 5.1` discrete binaural routing.
- **WavPack (`.WV`) v4/v5 Lazy Streaming:** Full 8–32-bit integer (`ID_WVX_BITSTREAM 0x0C` + `wvxCRC`) and 32-bit float decoding up to **`384 kHz`** (`ID_SAMPLE_RATE 0x27`), APEv2 tags, and `< 1 ms` opening/seeking on `800+ MB` single-file rips.
- **DSD64–DSD512 Engine:** 16 isolated dynamic handles supporting UAC2 Native 1-bit DSD, DoP 1.1, and a **Multistage 64-bit `double` FIR Decimator** (`128-tap` symmetric Byte-LUT `> 121 dB` alias rejection + `31-tap` & `111-tap` Half-Band brickwall filters) targeting `44.1 – 352.8 kHz`.
- **Album RAM Lock (`AlbumRamCache`):** One-tap preload of an entire album into native C++17 RAM (`128 MB – 1024 MB` budget) for **0 Flash I/O** during playback.

### 2. Direct Linux `usbdevfs` USB DAC Exclusive & Hearing Safety

- **Strict UAC 1.0 & UAC 2.0 Handshake (`UsbDevFsBackend`):** Detaches Android's kernel `snd-usb-audio` driver, isolates Playback vs. Capture `Feature Units`, parks the interface at Zero-Bandwidth `Alt 0` to flush DAC PLL/FIFO buffers, configures UAC2 `Clock Selector` pins, queries hardware rates via `GET_RANGE (0x02)`, and confirms `SET_CUR` + `GET_CUR` readback + `CS_CLOCK_VALID (0x0200)`.
- **USB Hardware Black-Box Telemetry:** Live display of DAC Explicit Async Feedback frequency (`16.16` / `10.14` fixed-point `Hz` & `ppm` drift), wire bit-depth/subslot bytes, `EP OUT` / `FB IN` endpoints, and Isochronous URB / underrun counters.
- **Dual-Stage Hearing Protection (`SafetyAutoKill`):** Monitors audio pre-volume inside `DspPipeline64` and again immediately pre-USB-wire inside `UsbDevFsBackend`, muting and halting in **`< 150 ms`** upon dangerous DC offset (`>= 0.65`) or uncorrelated full-scale noise bursts.

### 3. 64-bit `double` (`FP64`) DSP Suite

- **Front-End Restoration:** Real-time **HDCD Decoder (16 → 20-bit)** with Type A/B packet verification (`Peak Extension +6 dB` & `Low-Level Gain`) and **Auto De-Emphasis (IEC 60908 — 50µs / 15µs)** from `.CUE` `FLAGS PRE` or audio tags.
- **`tsu-limiter` (FP64 Smart Headroom Booster & True-Peak Brickwall):** Intelligently lifts quiet, wide-dynamic-range recordings (up to `+12 dB` headroom makeup) while staying completely transparent (`0 dB` boost) on hot masters, capped by a `-0.3 dBFS` brickwall true-peak ceiling.
- **UPOLS Partitioned FFT FIR Convolver (`ARM NEON`):** Zero-allocation convolution (`B = 512`, `FFT = 1024`, up to `65,536 taps/ch`) for Mono, Stereo, and 4-channel True-Stereo BRIR (`.wav`, `RF64`, `.irs` from AutoEq, JamesDSP, Viper4Android, HeSuVi/Impulcifer) with 64-tap Kaiser-Sinc auto-resampling, FFT Auto-Headroom, and phase-aligned Wet/Dry mix.
- **64-bit 10-Band Parametric EQ:** Direct Form II Transposed Biquads (`LS`, `PK`, `HS`, `LP`, `HP`), compact `5×2` band grid, live **Frequency Response Graph**, Auto-Preamp anti-clipping (`-24.0` to `0.0 dB`), and **Equalizer APO / AutoEQ `.txt`** import & export.
- **Drasula Spatial Engine (`DrasulaEngine`):** 4 FP64 spatial modes (**3D Studio**, **Drasula 3D**, **Drasula 5.1**, **Drasula 8D**) with live Intensity, Room Size, Bass Lock (`< 120 Hz`), and 8D Orbit Speed controls — protected by **Hardware Output Guard** (hard-locks Bit-Perfect Bypass on a single mono phone speaker).
- **Headphone Auto Volume (RAM-Only Privacy):** Optional voice-band (`300 – 3400 Hz`) ambient speech detection while wearing headphones, processed exclusively in RAM with zero audio recording or disk writes.

### 4. Portable Mastering Lab: `tsu-NEON` DR14, ABX Arena & `RealtimeAudioAnalyzer`

- **ARMv8 NEON TT DR14 Meter (`tsu-NEON`):** Exact Pleasurize Music / AES17 3.0-second block DR analysis + **4× Oversampled Inter-Sample True Peak (`dBTP`)**, supporting individual tracks, albums, `.CUE` splits, and DVD-Audio `.ISO` titles, with **foobar2000-style DR log export** and an instant **0.7-second Play-button hold** trigger right from Now Playing.
- **ABX Mastering Arena & Audio X-Ray ($A - B$):**
  - Smart title normalization (strips disc prefixes like `A1`/`01-` and remaster suffixes) to auto-group *"Same Track, Different Mastering"* candidates for instant A/B selection.
  - Dual-Deck C++17 `mmap` playback across mismatched formats/sample rates (`.ISO`, `.WV`, `.DSF`, `.FLAC`, `.CUE`), 2-anchor FFT cross-correlation sub-sample alignment (`< 0.05 ms`), 180° polarity & tape speed drift compensation, **EBU R128** loudness matching, side-by-side DR14/True-Peak comparison, real-time **Null Depth (dB)** X-Ray ($A - B$), and 10/16-trial blind ABX with exact binomial $p$-value statistics.
- **Real-Time Audio Visualizers (`RealtimeAudioAnalyzer` C++17 — 0% Bit-Perfect Impact):**
  - **Dual VU Meter:** Calibrated to **IEC 60268-17 (`300 ms` ballistics)** with 3 themes (*Classic Amber*, *Dynamic Theme*, *Digital LED*), adjustable reference calibration (`-24` to `-6 dB`), and an OLED-safe **Hi-Fi Desk** fullscreen mode.
  - **48-Band Nyquist Spectrum Analyzer:** True logarithmic scaling all the way up to **`192 kHz` ultrasonic** playback.
  - **Dual L/R foobar2000 Spectrogram:** 5 built-in palettes (*Classic foobar2000*, *Thermal*, *Emerald Cyan*, *Monochrome*, *Dynamic Theme*) plus a **5-stop Custom Color Picker**.

### 5. `SonicFingerprinter` C++17 — Offline Sonic Canvas & 3-Layer Discovery

- **Zero-Cloud Acoustic Indexing:** Samples `3 × 4s` slices (`25% / 50% / 75%`) directly through `AudioSession` (works on FLAC, WavPack, DSD, `.CUE`, DVD-A `.ISO`), downsamples to `22.05 kHz` mono, and extracts a **32-float acoustic fingerprint** (*Energy RMS, Dynamic Range, Onset Density, BPM, Spectral Centroid, Spectral Rolloff, 13 MFCCs, 12-semitone Chroma*) stored locally in Room DB v7.
- **Sonic Canvas (Interactive Audio Galaxy):** Maps your entire offline library as a navigable constellation by Energy & Brightness:
  - **Lasso Selection:** Draw a freeform loop around any cluster of stars to instantly play or save as a custom Playlist.
  - **Sonic Path:** Draw a continuous path across the galaxy to queue a smooth emotional transition from calm to energetic (or vice versa).
  - **Album Mood Arc:** Visualize the acoustic trajectory of any album across the star-map.
- **3-Layer Offline Recommendations:** Track Radio, **Forgotten Gems** (weighted by play history, skip counts, and listening hour), Local Mood Mixes, and **Smart Auto-Queue**.

### 6. Physical Liquid Glass Pro (120fps) & Android 17 Experience

- **Zero-Lag Localized 3-Tap AGSL Optics (Android 13–17):** Instead of running heavy full-screen offscreen shaders that tank frame rates, `NavHost` records once into a Compose `GraphicsLayer` while only the compact **`MiniPlayerBar` (~64dp)** and **`Floating Tab Bar` (58dp)** run a hardware-blurred **3-tap AGSL Edge Refraction + RGB Chromatic Dispersion + Vibrancy (`+18%`)** pass — cutting GPU fill cost by **> 90%** for locked 120fps scrolling.
- **Movable Convex Tab Droplet Lens:** Holding and gliding the elastic velocity-stretched glass pill across the 5 bottom tabs dynamically bends and disperses scrolling album artwork directly beneath the droplet at 120Hz with feather-light hardware haptic ticks.
- **Physical `NowPlayingScreen` Optics:**
  - **`AmbientLivingBackdrop`:** Generates a vibrant pre-blurred `48×48` mesh once per track change (`< 1 ms` CPU) and drifts two counter-rotating GPU layers at 0 recompositions/frame behind airy floating controls.
  - **`LiquidGlassSlider` (Magnifying Droplet):** Compact glass capsule at rest; expands via spring physics on touch into a transparent magnifying droplet (`1.62×` track magnification inside the lens, velocity squash-and-stretch, Cyan/Pink prismatic rim dispersion).
  - **`TouchReactiveGlassButton` & Seamless 360° Fresnel Rims:** Radiates an optical caustic glow from the exact fingertip contact point with spring compression, paired with unbroken 360° Fresnel borders across all cards and circular controls.
  - **Instant Live Toggle:** Switch between **Liquid Glass Pro** and **Pure Material You 3** in Settings with zero restart.
- **Android 17 Deep Color Tuning & Live 3-Mode Language:**
  - 4 Material You tonal intensities (*Natural / Soft / Bright / Bold*) + continuous **Hue Shift (`-180°` to `+180°`)** synchronized across the UI and exported **Wrapped PNG** cards.
  - **Live 3-Mode Language Switcher (Offline Edition):** Keep the signature **`Default (EN/VI)`** hybrid style, or switch live to **Pure English** or **Pure Vietnamese** without restarting.
- **11 Real-Time No-Delay Home Screen Widgets, Quick Tiles & Ecosystem:**
  - **11 Home Screen Widgets:** `Cover Card`, `Cover Overlay`, `Glass Cover Card`, `Pill Bar`, `Lyrics Bar`, `Lyrics Deck (4×2)`, `Full Deck (4×2)`, `Wave Seek Deck (4×2)` (30 FPS vector wave + 16-zone touch-to-seek), `Mini DAP (with scrollable Queue)`, `Vinyl Reel (4×2)`, and `Vinyl Reel (2×2)`.
  - **2 Android Quick Settings Tiles:** Instant `Play / Pause` and `DAC - Exclusive` toggles from the notification shade.
  - **Complete Offline Utilities:** Spotify-Windows-style **Landscape Split Lyrics**, **Lock Screen Player** with live synced lyrics (One UI 8+ optimized), **Weekly Top 20 & All-Time Wrapped** card exporter (Song / Album / Artist), Sleep Timer with smooth fade-out, and **`SaveYourself` (`.tsubak`)** complete offline backup & restore.

### 7. Secondary Convenience Utilities *(Streaming Edition Only)*

*Strictly optional add-ons in `v5.2.0-streaming` — audio streams still route straight through `Mysivate Engine v5` 64-bit DSP, PEQ, Drasula, Visualizers, and USB DAC Exclusive:*

- **YouTube & SoundCloud Streaming + Local Save:** Native Kotlin YouTube InnerTube + WebView V8 and SoundCloud API v2 clients with embedded `yt-dlp` fallback (plus in-app updater), search/watch history, channel browsing, and direct stream download into your chosen SAF folder.
- **One-Link Live Radio (`ntfy.sh` / Cloudflare Worker):** Zero-config synchronized listening rooms (`tsusuicide://live/<slug>`) compatible across Android and Web PWA — featuring 3-tier smart track matching (plays your local lossless file first when available, falls back to streaming sync), HTTP server-clock calibration + manual `±0.5s` nudge, **Pass the Aux** shared queue, timestamped **Moment Notes**, and one-tap **10-Band PEQ Profile Sharing**.

---

## Supported Formats & Codecs (21+)

| Category | Supported Formats & Specifications |
| :--- | :--- |
| **DVD-Audio Native** | `.ISO` *(UDF 1.02 / ISO-9660 via zero-mmap `2 MB` LRU `PagedFdReader`)*, `.AOB` *(LPCM 16/20/24-bit & MLP)*, `.MLP` *(Meridian Lossless Packing 5.1 24/96 & 2.0 24/192 bit-exact + `lossless_check_data`)* |
| **DSD Hi-Res** | `.DSF`, `.DFF` *(DSD64 – DSD512, `2.82 – 22.58 MHz` — Hardware UAC2 Native 1-bit, DoP 1.1 & Multistage 64fp FIR PCM)* |
| **Lossless PCM** | `FLAC`, `Ogg FLAC`, `WavPack (.wv v4/v5 8–32-bit Int & 32-bit Float up to 384 kHz + .wvc + wvx)`, `ALAC (.alac / .m4a)`, `Monkey's Audio (.ape)`, `True Audio (.tta)`, `Shorten (.shn)`, `WAV` *(PCM / Float / ADPCM)*, `RF64`, `AIFF / AIFC`, `Apple CAF (.caf)`, `Sun/NeXT AU (.au)`, `QOA (.qoa)` |
| **Containers & Lossy** | `Matroska (.mka / .webm)` *(custom EBML demuxer)*, `MP3`, `AAC`, `Ogg Vorbis`, `Ogg Opus` *(via Android system `libmediandk`)* |
| **Cue Sheets & Lyrics** | External `.cue` *(UTF-8 / UTF-16 / ANSI, `FLAGS PRE`, `REM HDCD`)*, embedded FLAC `CUESHEET`, `.lrc`, embedded `LYRICS` / `USLT` / `©lyr`, `ID3v1/v2`, `VorbisComment`, `APEv2` |
| **DSP & Calibration** | `.txt` *(AutoEQ / Equalizer APO PEQ)*, `.wav` / `RF64` / `.irs` *(Mono, Stereo, 4ch True-Stereo BRIR)* |

---

## Privacy & Permissions

`tsusilent` follows a strict **Zero Developer Data Collection** policy — zero analytics, zero crash reporters, zero ads, and zero developer servers:

- **Network (`INTERNET` / `ACCESS_NETWORK_STATE`):**
  - **Pure Offline Edition (`v5.2.0-offline`):** **Completely absent from `AndroidManifest.xml`** — the OS physically prevents any network socket creation.
  - **Streaming Edition (`v5.2.0-streaming`):** Used solely when you explicitly search/play/download via YouTube/SoundCloud, join/host a Live Radio room, or tap *Update yt-dlp*. All local playback, DSP, USB DAC, DR14, ABX, Sonic Canvas, Visualizers, Wrapped, and `.tsubak` backups run 100% offline.
- **Storage / SAF (`READ_MEDIA_AUDIO` / `MANAGE_EXTERNAL_STORAGE`):** Scans local audio, reads `.cue`/`.lrc`/`.wav`/`.irs` files, exports Wrapped PNG cards, and manages `.tsubak` backups.
- **USB Host (`usbdevfs`, optional):** Activated only when a USB DAC is attached and **USB Exclusive Direct** is enabled.
- **Microphone (`RECORD_AUDIO`, optional):** Requested only if you enable **Headphone Auto Volume**; performs transient `300 – 3400 Hz` speech detection strictly in RAM with zero recording.
- **Notifications, Quick Tiles & Lock Screen (`POST_NOTIFICATIONS` / `USE_FULL_SCREEN_INTENT` / `SYSTEM_ALERT_WINDOW`, optional):** Powers background playback controls, 11 home screen widgets, 2 Quick Settings Tiles, Weekly Wrapped summaries, and the optional Lock Screen Player.

---

## Credits

- *
