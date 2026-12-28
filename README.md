<div align="center">

![Kuro Banner](docs/assets/banner.jpg)

# Kuro Releases

Signed APK builds and checksums for Kuro.

[![Latest Release](https://img.shields.io/github/v/release/tekocheng/kuro-releases?style=flat-square&color=d8b4a0&labelColor=17181e)](https://github.com/tekocheng/kuro-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%20--%2016%2B%20(16KB%20ELF)-86efac?style=flat-square&labelColor=17181e)](#download-and-verify)
[![Kernel](https://img.shields.io/badge/Kernel-5.10%20--%206.6%20GKI-a8c7fa?style=flat-square&labelColor=17181e)](#what-works-in-each-mode)

</div>

This repository publishes signed APKs and `SHA256SUMS.txt` manifests for Kuro (`id.tekocheng.kuro`), built with Kotlin, Material 3 Compose, and Rust (16 KB ELF aligned). The source code is private.

## Download and verify

1. Open [Latest Release](https://github.com/tekocheng/kuro-releases/releases/latest) and download `Kuro-vX.Y.Z.apk` along with `SHA256SUMS.txt`.
2. Run `sha256sum -c SHA256SUMS.txt` and check that it prints `OK`.
3. Install on Android 8.0 or newer. Official releases share one signing key, so uninstall any older debug or unsigned build once before installing.
4. For future updates, use Settings -> Check Update in the app, which checks SHA-256 before installing.

## What works in each mode

| Mode | Requirements | Available features |
| :--- | :--- | :--- |
| Root | KernelSU, KSU-Next, SukiSU, APatch, or Magisk | A/B flasher and backup, CPU/GPU/ZRAM/VM/I/O/TCP tuner, Smart Charge and Bypass (Pro), wakelocks, `fas-rs`/`AsoulOpt`, HyperOS Suite (Pro), SurfaceFlinger (Pro), and Kuro Smart Engine (Pro). |
| Shizuku | Shizuku v13+ (Wireless ADB) | App Freezer, Standby Buckets, AppOps, Hz lock, ART Dexopt, cache wipe, `logcat`, Running Services, FPS Recorder (Pro), and MSA ad blocking. |
| Basic | Standard Android | Release browser and compare view, Boot/VBMeta inspector, telemetry, Floating HUD, Battery Monitor with Target % and Full alerts, and Rust benchmarks. |

## Free and Pro

Home/Monitor, Releases, A/B Flasher and Backup, basic tuning with the 15s Bootloop Guard, Hz and KCAL, Apps Control, Dexopt, logs, the Floating HUD, alerts, `fas-rs`/`AsoulOpt` integration, MSA ad blocking, and Circle to Search stay free.

Kuro Pro adds Smart Charge Limit and Bypass, FPS/jank and charging curve recorders with comparison, extended per-app automation, Qualcomm bus/OPP/FEAS controls, SurfaceFlinger `1015`/`1022`/`1035` modes, ZRAM writeback/swapfile/compaction, thread affinity, the HyperOS Power Suite, Auto Adaptive mode, and Kuro Smart Engine.

Licensing runs offline via Rust Ed25519 verification. Copy your Device ID in Settings -> Kuro Pro, contact Admin (`617373686f6c65`) for a `KURO-XXXX-XXXX-XXXX-XXXX` key or `KURO1...` offline token, paste it in, and tap Activate.

## Safety and disclaimer

Boot apply runs behind a 15s Bootloop Guard, flashing validates magic headers and read-back SHA-256 digests, and Settings -> Reset All Tweaks (Pre-Uninstall) clears applied changes. Kuro ships as-is. Root tuning and partition flashing can cause bootloops, overheating, battery wear, or data loss, so back up `boot` or `init_boot` first.

## Links and credits

- Web hub: [tekocheng.github.io/kernel-builder](https://tekocheng.github.io/kernel-builder/)
- Kernel builds for `marble`: [`tekocheng/kernel-builder`](https://github.com/tekocheng/kernel-builder)

Credits: Jetpack Compose, AndroidX, and Shizuku API (Apache-2.0); Rust `serde`, `serde_json`, `sha2`, `zip`, and `jni` (MIT/Apache-2.0); `ed25519-dalek` (BSD-3-Clause).
