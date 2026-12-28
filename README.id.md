<div align="center">

![Banner Kuro](docs/assets/banner.jpg)

# Kuro Releases

**Hub Distribusi Publik Resmi untuk Kuro**

[![Rilis Terbaru](https://img.shields.io/github/v/release/tekocheng/kuro-releases?style=flat-square&color=d8b4a0&labelColor=17181e)](https://github.com/tekocheng/kuro-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%20--%2016%2B%20(16KB%20ELF)-86efac?style=flat-square&labelColor=17181e)](#unduh--verifikasi)
[![Kernel](https://img.shields.io/badge/Kernel-5.10%20--%206.6%20GKI-a8c7fa?style=flat-square&labelColor=17181e)](#mode-akses)

[English](README.md) | **Bahasa Indonesia**

</div>

Rilis APK signed resmi dan manifest `SHA256SUMS.txt` untuk **Kuro** (`id.tekocheng.kuro`), dibangun dengan Kotlin/Jetpack Compose (Material 3) dan Rust (16 KB ELF). Source dikelola di repo privat.

## Unduh & Verifikasi

1. Buka [**Latest Release**](https://github.com/tekocheng/kuro-releases/releases/latest), unduh `Kuro-vX.Y.Z.apk` dan `SHA256SUMS.txt`.
2. Verifikasi checksum: `sha256sum -c SHA256SUMS.txt` (harus `OK`).
3. Install di **Android 8.0+**. Uninstall APK debug/unsigned lama sekali; rilis resmi memakai satu kunci signing.
4. Update dalam aplikasi via **Settings -> Check Update** (verifikasi SHA-256 otomatis).

## Mode Akses

| Mode | Syarat | Fitur Utama |
| :--- | :--- | :--- |
| **Root** | KernelSU, KSU-Next, SukiSU, APatch, atau Magisk | Flasher/backup A/B, tuner CPU/GPU/ZRAM/VM/I/O/TCP, Smart Charge & Bypass (Pro), wakelock, `fas-rs`/`AsoulOpt`, HyperOS Suite (Pro), SurfaceFlinger (Pro), Smart Engine (Pro). |
| **Shizuku** | Shizuku v13+ (Wireless ADB) | App Freezer, Standby Buckets, AppOps, kunci Hz, ART Dexopt, bersihkan cache, `logcat`, Running Services, FPS Recorder (Pro), blokir iklan MSA. |
| **Basic** | Android standar | Browser/compare rilis, inspektor Boot/VBMeta, telemetri, Floating HUD, Monitor Baterai & alert Target %/Penuh, benchmark Rust. |

## Gratis vs Kuro Pro

**Gratis:** Home/Monitor, Rilis, Flasher/Backup A/B, tuner dasar (Bootloop Guard 15 detik), Hz/KCAL, Apps Control, Dexopt, log, HUD, alert, `fas-rs`/`AsoulOpt`, blokir iklan MSA, Circle to Search.

**Pro (Ed25519 offline):** Smart Charge Limit & Bypass, perekam/compare FPS & kurva charging, otomasi Per-App lanjutan, bus/OPP/FEAS Qualcomm, SurfaceFlinger `1015`/`1022`/`1035`, ZRAM writeback/swapfile/compaction, affinity thread + HyperOS Power Suite, mode Auto Adaptive, dan Kuro Smart Engine.

Aktivasi: salin Device ID di **Settings -> Kuro Pro**, hubungi Admin (`617373686f6c65`) untuk key `KURO-XXXX-XXXX-XXXX-XXXX` atau token offline `KURO1...`, tempel, lalu ketuk **Activate**.

## Keamanan & Penafian

- Bootloop Guard 15 detik, cek magic-header & read-back SHA-256 saat flash, dan **Settings -> Reset All Tweaks (Pre-Uninstall)**.
- Disediakan **apa adanya (AS-IS)**. Tuning root dan flash partisi berisiko bootloop/kerusakan/kehilangan data; selalu backup `boot` / `init_boot` dulu.

## Tautan & Kredit

- Web Hub: [tekocheng.github.io/kernel-builder](https://tekocheng.github.io/kernel-builder/) | Kernel (`marble`): [`tekocheng/kernel-builder`](https://github.com/tekocheng/kernel-builder)
- Kredit: Jetpack Compose, AndroidX, Shizuku API (Apache-2.0); Rust `serde`, `serde_json`, `sha2`, `zip`, `jni` (MIT/Apache-2.0); `ed25519-dalek` (BSD-3-Clause).
