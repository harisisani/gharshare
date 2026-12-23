# GharShare — Haris Setup

**GharShare** is Haris's fork of [LocalSend](https://github.com/localsend/localsend)
(repo name: `gharshare`). Upstream code is unchanged for now — no rename or code
edits yet. LocalSend is licensed under Apache-2.0; keep the `LICENSE` file and
upstream credit in the repo at all times.

> **Later:** a video on GharShare will be made for Haris's AI-tech channel
> (Aira will post it). Hook idea: **"Ghar ke andar file share, bina internet!"**.

## Purpose

- 2 phones + 2 laptops, all on the **same local network** (home Wi-Fi).
- Share **images, videos, files, folders and text** between the 4 devices.
- **Local-only and secure:** transfers go directly device-to-device over the
  LAN with HTTPS encryption. No internet, no cloud, no account, nothing
  uploaded to any server. Works even if the internet connection is down, as
  long as the router/Wi-Fi is on.

## Secure defaults checklist (apply on every device)

- [ ] **Encryption ON** — never turn it off for speed.
- [ ] **PIN set on every device** — nobody on the network can send to a
      device without the PIN.
- [ ] **Auto-accept / Quick Save OFF**, or enabled for **favorites only**
      (add only Haris's own 4 devices as favorites). Every other transfer
      needs manual approval.
- [ ] **Windows firewall: Private network only** — allow the app on Private,
      never on Public. Set the home Wi-Fi network profile to "Private" in
      Windows. (LocalSend uses TCP/UDP port 53317.)
- [ ] **No port forwarding on the router** — never expose port 53317 (or any
      GharShare port) to the internet. This keeps sharing inside the home LAN.
- [ ] **AP Isolation / Client Isolation OFF** on the router, otherwise
      devices cannot see each other.
- [ ] **Private Wi-Fi only** — all 4 devices on the home (private) Wi-Fi,
      never the guest network. Strong Wi-Fi password (WPA2/WPA3).
- [ ] Give each device a clear name: `Haris-Laptop-1`, `Haris-Laptop-2`,
      `Haris-Phone-1`, `Haris-Phone-2`.
- [ ] If a VPN is running and devices don't appear, allow LAN/local traffic
      in the VPN or pause it during transfer.

## Install steps (until GharShare builds are ready, use official LocalSend)

### Windows laptops (Windows 10+)

```powershell
winget install LocalSend.LocalSend
```

Or download the installer/ZIP from the LocalSend GitHub releases page.
On first launch, allow firewall access on **Private** networks only, then
apply the secure checklist above.

### Android phones (Android 7+)

Install **LocalSend** from Google Play or F-Droid. Apply the secure
checklist above (encryption on, PIN, quick-save off/favorites only).

### iPhone (iOS 13+, if either phone is an iPhone)

Install **LocalSend** from the App Store. Allow the **Local Network**
permission when asked, then apply the secure checklist above.

### Daily use

1. All devices on the same private Wi-Fi, app open on sender and receiver.
2. Sender: pick file / folder / text → choose the target device.
3. Receiver: enter PIN if asked → accept. Done — nothing leaves the LAN.

## Roadmap — customizations for later (not done yet)

1. **Own name & branding** — rename app to GharShare everywhere (app name, icon,
   package IDs, store listings), keeping Apache-2.0 license + upstream credit.
2. **PIN-by-default** — first-run setup forces setting a PIN; encryption
   locked ON with no off switch.
3. **Device whitelist** — only Haris's approved devices (by fingerprint)
   can send/receive; unknown devices on the network are invisible/blocked.
4. Urdu/Roman Urdu UI strings and a simpler home screen for family use.
5. Signed Windows + Android builds from this repo, with a simple update path.
6. AI-tech channel video: "Ghar ke andar file share, bina internet!" — demo with
   internet unplugged, file still transfers between phone and laptop.

## Build notes (for when we start customizing)

- Flutter app lives in `app/` (version 1.19.2+67 at clone time).
  Platforms: Android, iOS, Windows, macOS, Linux, web.
- Pinned Flutter version: **3.41.9** (`.fvmrc`, use FVM). Dart SDK `^3.11.0`.
- Rust core in `packages/core`, CLI in `cli/`, signaling server in `server/`
  (not needed for LAN-only use). Pinned Rust toolchain: **1.97.1**.
- First run (from `app/`): `flutter pub get`, then
  `dart run build_runner build -d`, then `flutter run`.
- Windows build (on a Windows machine with Flutter + Visual Studio C++
  workload): `flutter build windows` from `app/`
  (see `support/scripts/compile_windows_zip.ps1`).
- Android build (Flutter + Android SDK/JDK 21): `flutter build apk` from
  `app/` (see `support/scripts/compile_android_apk.sh`); `flutter build
  appbundle` for Play Store.
