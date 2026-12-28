<div align="center">

![Kuro Banner](docs/assets/banner.jpg)

# Kuro Releases

**Official Public Distribution Hub for Kuro**

[![Latest Release](https://img.shields.io/github/v/release/tekocheng/kuro-releases?style=flat-square&color=d8b4a0&labelColor=17181e)](https://github.com/tekocheng/kuro-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%20--%2016%2B%20(16KB%20ELF)-86efac?style=flat-square&labelColor=17181e)](#download--verify)
[![Kernel](https://img.shields.io/badge/Kernel-5.10%20--%206.6%20GKI-a8c7fa?style=flat-square&labelColor=17181e)](#modes)

**English** | [Bahasa Indonesia](README.id.md)

</div>

Signed APK releases and `SHA256SUMS.txt` manifests for **Kuro** (`id.tekocheng.kuro`), built with Kotlin/Jetpack Compose (Material 3) and Rust (16 KB ELF aligned). Source is maintained in a private repo.

## Download & Verify

1. Open [**Latest Release**](https://github.com/tekocheng/kuro-releases/releases/latest) and download `Kuro-vX.Y.Z.apk` and `SHA256SUMS.txt`.
2. Verify checksum: `sha256sum -c SHA256SUMS.txt` (expect `OK`).
3. Install on **Android 8.0+**. Uninstall old debug/unsigned builds once; official releases share one signing key.
4. Update in-app via **Settings -> Check Update** (verifies SHA-256 automatically).

## Modes

| Mode | Requirements | Highlights |
| :--- | :--- | :--- |
| **Root** | KernelSU, KSU-Next, SukiSU, APatch, or Magisk | Flasher/backup A/B, CPU/GPU/ZRAM/VM/I/O/TCP tuner, Smart Charge & Bypass (Pro), wakelocks, `fas-rs`/`AsoulOpt`, HyperOS Suite (Pro), SurfaceFlinger (Pro), Smart Engine (Pro). |
| **Shizuku** | Shizuku v13+ (Wireless ADB) | App Freezer, Standby Buckets, AppOps, Hz lock, ART Dexopt, cache wipe, `logcat`, Running Services, FPS Recorder (Pro), MSA ad block. |
| **Basic** | Standard Android | Releases browser/compare, Boot/VBMeta inspector, telemetry, Floating HUD, Battery Monitor & Target %/Full alerts, Rust benchmarks. |

## Free vs Kuro Pro

**Free:** Home/Monitor, Releases, A/B Flasher/Backup, basic tuner (15s Bootloop Guard), Hz/KCAL, Apps Control, Dexopt, logs, HUD, alerts, `fas-rs`/`AsoulOpt`, MSA ad block, Circle to Search.

**Pro (offline Rust Ed25519):** Smart Charge Limit & Bypass, FPS/Jank & Charging Curve recorders/compare, extended Per-App automation, Qualcomm bus/OPP/FEAS, SurfaceFlinger `1015`/`1022`/`1035`, ZRAM writeback/swapfile/compaction, thread affinity + HyperOS Power Suite, Auto Adaptive mode, and Kuro Smart Engine.

To activate: copy Device ID in **Settings -> Kuro Pro**, contact Admin (`617373686f6c65`) for a `KURO-XXXX-XXXX-XXXX-XXXX` key or `KURO1...` offline token, paste, and tap **Activate**.

## Safety & Disclaimer

- 15s Bootloop Guard, flash magic-header & read-back SHA-256 checks, and **Settings -> Reset All Tweaks (Pre-Uninstall)**.
- Provided **AS-IS**. Root tuning and partition flashing carry bootloop/hardware/data risks; always back up `boot` / `init_boot` first.

## Links & Credits

- Web Hub: [tekocheng.github.io/kernel-builder](https://tekocheng.github.io/kernel-builder/) | Kernel (`marble`): [`tekocheng/kernel-builder`](https://github.com/tekocheng/kernel-builder)
- Credits: Jetpack Compose, AndroidX, Shizuku API (Apache-2.0); Rust `serde`, `serde_json`, `sha2`, `zip`, `jni` (MIT/Apache-2.0); `ed25519-dalek` (BSD-3-Clause).
