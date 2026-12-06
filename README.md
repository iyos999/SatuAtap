# SatuAtap

**SatuAtap** adalah aplikasi pengelola banyak akun asisten AI dalam satu tempat — semua akun AI dalam satu atap. Dibangun dengan Tauri 2 (Rust + TypeScript/Vite) untuk Android, macOS, Windows, dan iOS, dengan isolasi sesi penuh, perpindahan akun cepat, pemantauan kuota real-time, grup kolaborasi multi-AI, dan proxy per-akun. Antarmuka tersedia dalam Bahasa Indonesia (bawaan), English, dan 简体中文.

> **Perubahan utama SatuAtap dibanding upstream:** penyimpanan lokal (`accounts.json`) **terenkripsi at-rest** dengan kata sandi (AES-256-GCM + PBKDF2 120.000 iterasi) — token, API key, dan kata sandi proxy tidak lagi tersimpan plaintext di perangkat. Saat pertama membuka aplikasi, kamu diminta membuat kata sandi penyimpanan; setiap cold start berikutnya diminta membukanya. **Lupa kata sandi tidak bisa dipulihkan** — hanya bisa pulih dari cadangan `.maam`, jadi buat cadangan dulu sebelum mengaktifkan enkripsi.

## Fitur utama

- **Multi-provider:** Muse (Meta, protokol native Noise/Protobuf), Hark (PKCE + limit harian/bulanan), Cue (`cue.im`, RPC + Socket.IO, Agent & role kustom), ChatGPT · Dot (OAuth PKCE, protokol `aeon`, limit 5 jam/mingguan + Credits), Xiaodou (HP/kode verifikasi, QR, atau Cookie), API eksternal / situs kustom (OpenAI-compatible).
- **Grup kolaborasi multi-AI:** gabungkan beberapa akun/provider dalam satu obrolan — mode Paralel, Tinjauan Beruntun, dan Estafet A2A; `@anggota`, `@semua`, konteks bersama, ekspor Markdown.
- **Proxy per-akun:** HTTP / SOCKS5 per akun, proxy pool (subscription Clash/Base64, vmess/vless/ss/trojan/hysteria2/tuic, uji kecepatan, failover), dan proxy global dua lapis (front relay).
- **Enkripsi ujung-ke-ujung:** sync bundle `.maam` (AES-256-GCM + PBKDF2), LAN sync via QR (kunci 256-bit sekali pakai), relay Cloudflare blind-store (server hanya menyimpan ciphertext), dan cloud sync (WebDAV / GitHub Gist privat / Cloudflare Worker / HTTP kustom).
- **In-app updater:** cek rilis terbaru dari GitHub Releases dengan verifikasi SHA-256.

## Unduh

Pergi ke [GitHub Releases](https://github.com/Iyos999/SatuAtap/releases) dan unduh sesuai platform:

| Platform | File | Syarat |
| --- | --- | --- |
| Android | `satuatap-android-arm64-release.apk` | Android 10+ (ARM64) |
| macOS | `account-manager-macos-universal.dmg` | macOS 14.0+ |
| Windows | `account-manager-windows-x64-setup.exe` | Windows 10/11 |
| iOS | `account-manager-ios-unsigned.ipa` | iOS 17.0+, perlu self-sign |

> Catatan Android: izinkan "instal dari sumber tidak dikenal" saat pertama memasang APK dan saat update lewat aplikasi. Semua data tersimpan di penyimpanan internal aplikasi; cadangan `.maam` terenkripsi bisa dibuat dari menu sinkronisasi.

## Build APK Android (ARM64) via GitHub Actions

Kompilasi Android memakai Tauri 2 + Rust NDK + Android SDK; cara termudah adalah lewat GitHub Actions di repo ini:

1. Buka tab **Actions** di repo `Iyos999/SatuAtap`.
2. Pilih workflow **Build Android ARM64 APK** (`.github/workflows/release.yml`), lalu klik **Run workflow**.
3. Pilih `android_variant`: `debug` (uji coba, tanpa keystore) atau `release` (butuh Secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`).
4. Unduh `.apk` dari halaman **Releases** (`debug-latest` atau tag `v*`).

### Build frontend lokal (verifikasi TypeScript & Vite)

```bash
npm ci
npm run build
```

Lingkungan: Node.js 22+, Rust 1.85+; build Android butuh Android SDK + NDK 26+; build iOS butuh macOS + Xcode.

## Lisensi & atribusi

SatuAtap memakai lisensi **Apache License 2.0** (lihat [LICENSE](LICENSE)). Proyek ini diadaptasi dari [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager) (Apache-2.0); terima kasih kepada penulis upstream dan para kontributornya. Perubahan SatuAtap: enkripsi at-rest penyimpanan lokal, antarmuka Bahasa Indonesia, rebrand, dan updater/komunitas diarahkan ke repo ini.
