# AudiShare: design (phase 1 of 4)

Date: 2026-12-14
Status: approved by owner (2026-12-14)
Repository: https://github.com/frisrsyd/AudiShare

## Intent

Let the owner's devices (Windows PCs, iPhone, Android) send audio to each other at high quality, for casual personal use on a home setup. The long-term goal covers all six directions between Windows, iPhone and Android. It is built in four phases (see "Roadmap"); this document designs **phase 1** in full and only shapes it so the later phases fit.

Phase 1 turns any of the owner's Windows PCs into a high-quality speaker for a phone. When the iPhone and a PC are on the same network, the PC simply shows up as a speaker on the iPhone, with no app on the phone and no setup each time.

This is a personal tool. It will not be distributed, sold, or branded.

## Roadmap (agreed order)

1. **Phase 1 (this document): Windows tray app.** iPhone to Windows over AirPlay; iPhone or Android to Windows over Bluetooth.
2. **Phase 2: own Wi-Fi audio protocol, Windows sender, Android app.** Windows to Android, Android to Windows over Wi-Fi. Windows captures its audio with WASAPI loopback; Android captures with the Android 10+ audio playback capture API (some apps, such as DRM apps, block capture; Android asks for consent each session).
3. **Phase 3: iPhone receiver app.** Windows to iPhone, Android to iPhone, using the phase 2 protocol. The owner has no Mac; the plan is to build with xtool (open-source Xcode replacement, builds SwiftPM apps on Linux/WSL and signs with an Apple ID). Free Apple ID signing expires every 7 days; a paid account ($99/year) lasts a year. Verify xtool fits (background audio, device install from WSL) at the start of phase 3.
4. **Phase 4: AirPlay receiver inside the Android app.** iPhone to Android. iOS does not let apps capture other apps' audio, so the iPhone can only send via AirPlay; the Android app needs a port of our UxPlay fork.

Each later phase gets its own design document.

## Goals (phase 1)

1. **AirPlay receiver, always available.** The PC appears as an AirPlay speaker on the iPhone (Control Center, Music, Spotify speaker picker) whenever both are on the same Wi-Fi. Audio is lossless ALAC 44.1 kHz / 16-bit.
2. **Bluetooth fallback.** When there is no shared network, a phone (iPhone or Android) can play to the PC over Bluetooth (A2DP), using the Windows `AudioPlaybackConnection` API. Lower quality is accepted here.
3. **One tray app.** A single Windows tray icon that starts with Windows, runs the AirPlay receiver in the background, keeps Bluetooth ready, shows the pairing PIN, and shows what is playing (track title/artist; for Bluetooth see "Bluetooth fallback").
4. **Owned AirPlay code.** The AirPlay receiver is our own fork of UxPlay, built from source, so the owner can patch it later.
5. **Portable, multi-PC.** The whole app is one folder that can be copied to any of the owner's Windows PCs and run without installing anything (owner's decision). Each PC appears as its own speaker with its own name (default: the PC's hostname).

### Availability (builder's call)

- Works while the owner is logged in and the PC is awake. A locked screen is fine, because the user session keeps running.
- Not supported: before login (would need a Windows service, which makes audio output and WinRT Bluetooth much harder), lid closed, or sleep. These follow the PC's normal power settings.

## Non-goals (phase 1)

- Cable (wired) input.
- Video or screen mirroring.
- Several PCs playing the same audio in sync (multi-room).
- Sending audio from Windows, and Wi-Fi from Android: phase 2.
- Any phone app: phases 2 to 4.
- Mac or Linux versions (all the owner's PCs are Windows).
- An installer, auto-update, or code signing.

## Anti-goals

The project fails, even if it technically works, if:

- Phase 1 needs an app installed on the iPhone.
- The AirPlay path is lossy or audibly worse than the spike.
- Using it needs a terminal, manual commands, or manual start after each boot.

## Evidence from the spike (2026-12-14)

A throwaway spike in `C:\Users\Administrator\Documents\Faris\spike-uxplay` proved the core path on this laptop:

- UxPlay 1.74 (upstream `FDH2/UxPlay`, commit `5f22d59`) builds cleanly with MSYS2 UCRT64 (gcc, cmake, ninja) against GStreamer 1.28.10, libplist and OpenSSL.
- UxPlay 1.74 ships its own mDNS responder. The Apple Bonjour SDK is not needed.
- Command used: `uxplay.exe -n PC-Speaker -nh -vs 0 -async`
- The iPhone discovered "AudiShare" and played to it. Log confirmed `start audio connection, format ALAC 44100/16/2`. The owner judged the sound "good and clear enough".
- The log prints track metadata (Title, Artist, Album) and `audio progress` lines, which the tray app can parse.
- UxPlay logged that Wi-Fi adapter kernel timestamps are disabled and suggested enabling "Software Timestamp". Not needed so far; revisit only if drift or stutter appears.
- Bluetooth was not tested in the spike. The "Bluetooth Audio Receiver" Store app (which uses the same Windows API) is installed for a later comparison.

## Approaches considered

1. **Existing apps, no code** (UxPlay or AirServer, plus the Bluetooth Audio Receiver Store app). Works today and needs no maintenance, but leaves two separate apps started by hand and nowhere to add future receivers.
2. **Own tray app wrapping a forked UxPlay (chosen).** A small C#/.NET tray app runs our self-built `uxplay.exe` as a child process and handles Bluetooth itself. One icon, autostart, room for future receivers. Costs a few hundred lines of C# plus owning a C fork.
3. **Own AirPlay receiver from scratch.** Full control, but weeks of RTSP, crypto and ALAC work, and fragile against iOS updates. Only worth it as a learning project.

Ruled out: shairport-sync under WSL2, because mDNS and audio do not pass reliably through WSL networking.

**Chosen: approach 2.** The owner also chose to fork UxPlay rather than use upstream binaries, so improvements can be made in-house.

## Decided by the owner

- Tray app, not separate existing apps.
- AirPlay via a fork of UxPlay, built from source.
- Personal use only; no polish for distribution.
- Long-term: all six directions between Windows, iPhone and Android, in the four-phase order in "Roadmap".
- The UxPlay fork is a public fork on the owner's GitHub account.
- Pairing needs a PIN; anyone on the network can see the receiver but cannot use it without the PIN.
- Bluetooth playback should show the track, if technically possible.
- Portable folder, runnable on any of the owner's Windows PCs.
- iPhone app (phase 3) to be built with xtool, since there is no Mac.

## Design

### Repository layout

```
AudiShare/
  vendor/uxplay/          git submodule: our fork of FDH2/UxPlay
  scripts/build-uxplay.sh build script run inside MSYS2 UCRT64
  src/AudiShare/          C# tray app
  docs/superpowers/specs/ this document
```

### AirPlay receiver (forked UxPlay)

- Fork `FDH2/UxPlay` as a **public fork on the owner's GitHub account** (owner's decision). Upstream fixes are pulled with GitHub's "Sync fork" or `git fetch upstream`. Fork URL: https://github.com/frisrsyd/UxPlay
- Add the fork as a submodule at `vendor/uxplay`, pinned to a known-good commit (start from `5f22d59`, v1.74).
- `scripts/build-uxplay.sh` runs cmake + ninja in MSYS2 UCRT64 and outputs `uxplay.exe`.
- Our patches stay small and isolated so upstream fixes (often needed after iOS updates) can be merged.
- Launch arguments: `-n <name> -nh -vs 0 -async`. Add `-ca <file>` if cover art is shown.

### Tray app

- C# on .NET (current LTS SDK, not yet installed on this laptop), WinForms `NotifyIcon`. Target framework must be a Windows 10 19041+ TFM so the WinRT `AudioPlaybackConnection` API is available.
- Starts with Windows (per-user autostart).
- On start, launches `uxplay.exe` as a hidden child process, reads its stdout, and restarts it if it exits unexpectedly.
- Parses UxPlay output for: connection start/stop, track metadata, and errors.
- Tray menu: current status and track; Bluetooth: list paired devices and connect/disconnect; restart AirPlay receiver; open log; quit.
- Tray tooltip/icon reflects state: idle, playing via AirPlay, playing via Bluetooth.

### Bluetooth fallback

- Uses `Windows.Media.Audio.AudioPlaybackConnection`: enumerate devices with `AudioPlaybackConnection.GetDeviceSelector()`, then `TryCreateFromId`, `StartAsync`, `OpenAsync`. The connection object must be kept alive while playing.
- **Always ready (builder's call, from the "no setup each time" intent):** at startup, and whenever a paired device appears (`DeviceWatcher`), the app creates a connection and calls `StartAsync` for each paired audio-source device, then keeps those objects alive. The owner then only picks the laptop in the iPhone's Bluetooth menu; no click on the laptop is needed. The tray menu also offers manual connect/disconnect as a backup.
- Pairing itself is done once in Windows Bluetooth settings; the app only connects already-paired phones.
- **Track title/artist for Bluetooth (owner wants it).** `AudioPlaybackConnection` itself does not expose metadata. Two paths, tried in order:
  1. **Windows media session (cheap, unverified).** Windows may expose the phone's AVRCP track info as a media session. If the phone's track appears in the Windows quick-settings media flyout during Bluetooth playback, the app reads it via `GlobalSystemMediaTransportControlsSessionManager`. Verify with a short test first.
  2. **Apple Media Service (AMS) over Bluetooth LE (fallback, more work).** iPhone publishes track title/artist/album to paired BLE devices through Apple's documented AMS GATT service (the same way smartwatches get it). The app connects as a BLE GATT client and subscribes. iPhone only; Android would need a different route later.
  - If neither works, the tray falls back to "Bluetooth: <device name>".

### Portable package and runtime dependencies

- Output is one folder, e.g. `dist/AudiShare/`, containing:
  - the tray app, published self-contained (no .NET install needed on the target PC);
  - `uxplay.exe` plus the MSYS2 UCRT64 DLLs it depends on;
  - the GStreamer plugins it needs at runtime (at least core, base, good, bad, libav as used in the spike), with the tray app setting `GST_PLUGIN_PATH` (and disabling the system plugin registry lookup) when it launches `uxplay.exe`.
- A packaging script collects the DLLs (for example by walking `ldd`/`ntldd` output in MSYS2) so the list does not have to be kept by hand. The package must run on a PC with no MSYS2 installed; test that on a second PC or a clean user profile.
- Per-PC state (UxPlay `-key` server key, `-reg` register, settings, logs) lives in `%LOCALAPPDATA%\AudiShare`, **not** in the folder (builder's call). Reason: if the key were copied with the folder, two PCs would share the same AirPlay identity and conflict.
- Receiver name defaults to the PC's hostname, changeable in the tray menu, so several PCs are told apart in the iPhone's list.
- Windows Firewall must allow `uxplay.exe` on private networks. Windows prompts on first run on each PC; the tray app explains this if discovery fails.

### Networks and access

- AirPlay works on networks Windows marks as Private (home Wi-Fi) only (builder's call). Public networks such as a hotspot or office Wi-Fi are blocked by the firewall rule; Bluetooth covers those cases.
- **PIN required (owner's decision).** No device may play without a PIN. UxPlay options: `-pin` (random 4-digit PIN per pairing), `-reg` (remember devices that already entered the PIN, so the owner's own iPhone pairs once), `-key` (persistent server key, so registrations survive restarts).
- How it looks: the iPhone picks the PC's speaker name and iOS asks for a code. The tray app reads the PIN from UxPlay's output and shows it in a toast/small window on the laptop. The person types it on the iPhone.
- The receiver is still *visible* in the AirPlay list to anyone on the same network, because iOS needs discovery to show it. It cannot be *used* without the PIN. Fully hiding it is not possible with AirPlay.
- QR code: not possible for AirPlay pairing. iOS only accepts the code typed into its own AirPlay prompt; scanning a QR cannot fill it in.
- The tray menu lists registered devices and can remove one (edits the `-reg` register file and restarts UxPlay).

## Fitting the later phases (phase 1 constraints only)

Phase 1 does not build any of phase 2 to 4, but it must not block them:

- Keep each receiver (AirPlay, Bluetooth) as a self-contained part of the tray app, so phase 2 can add an own-protocol receiver and a sender without reworking them. No plugin system.
- Keep the tray state model about "sources" (which device is playing, via which transport), not about AirPlay specifically, so a Wi-Fi source from Android fits in phase 2.
- Only one source plays at a time in phase 1 (builder decides what happens when a second one starts: the newest wins is a sensible default).
- Possible later extra: BLE beacon discovery (UxPlay 1.73+ `-ble`) as an alternative to mDNS.

## Left to the builder

- Exact tray icon art and menu wording.
- Log file location and rotation.
- How UxPlay stdout lines map to states (based on the spike log format).
- Choice of autostart mechanism (Startup folder shortcut or `HKCU\...\Run`).
