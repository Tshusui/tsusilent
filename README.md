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
