# WSA-Reborn — Android 14–17 for Windows Subsystem for Android™

WSA-Reborn replaces the Android 13 guest of Windows Subsystem for Android™ (WSA, last build `2407.40000.4.0`) with Android 14, 15, 16 or 17 built from AOSP or LineageOS sources — keeping Microsoft's host, kernel and frozen `vendor` image untouched.

> **Not affiliated with Microsoft or Google.** Windows and Windows Subsystem for Android are trademarks of Microsoft Corporation. Android is a trademark of Google LLC. This project ships **no Microsoft binaries**: you bring your own WSA installation.

> **Early preview, published as is.** Everything here has been tested on the author's machine only. A proper run on a clean Windows installation has not happened: I don't have time for it now and can't say when I will, so I'm publishing it as is rather than holding it back. Expect rough edges and please report what breaks.

## Status

| system image | base | security patch | state |
| --- | --- | --- | --- |
| Android 13 | AOSP `android-13.0.0_r84` | 2023-08 | boots and works; full checklist not yet run |
| Android 13 | LineageOS 20 (UNOFFICIAL) | 2026-02 | boots and works; full checklist not yet run |
| Android 14 | AOSP `android-14.0.0_r75` | 2024-08 | works |
| Android 14 | LineageOS 21 (UNOFFICIAL) | 2026-09 | works, daily driver |
| Android 15 | LineageOS 22.2 (UNOFFICIAL) | 2026-09 | boots and works; full checklist not yet run |
| Android 16 | LineageOS 23.2 (UNOFFICIAL) | 2026-09 | boots and works; full checklist not yet run |
| Android 17 | LineageOS 24.0 (UNOFFICIAL) | 2026-10 | boots and works; full checklist not yet run |
| Android 15 | AOSP `android15-security-release` | 2024-09 (+ASB up to 2026-04) | works |
| Android 16 | AOSP `android16-security-release` | 2025-08 | works |
| Android 17 | AOSP `android17-security-release` | 2026-05 | works |

Tested on every Win11 x64 asset of WSABuilds LTS #8 (plain, Magisk, Magisk + GApps; with and without Amazon) — see [docs/variants.md](docs/variants.md). The original WSA checklist (MustardChef/WSABuilds#700) passes on all versions; Vulkan and ANGLE work once WSA's own "Vulkan driver" setting is set (`bin/wsa-vulkan-driver.sh system`: the host GPU driver, Vulkan 1.3, ANGLE gives OpenGL ES 3.2); it is unset by default, which is why stock WSA shows no Vulkan device.

## What works

- app windows in Windows (resize, maximize, F11 fullscreen, PiP), mouse, keyboard, launching by `wsa://`
- clipboard both ways (text, HTML, images, files); Android notifications in the Windows action center (incl. inline reply), `Toast`s
- Android apps in the Start menu and in WSA Settings; install / update / uninstall
- shared Windows user folder at `/sdcard/Windows`, files to Windows `Downloads`, share from Windows
- Windows text services (IME, emoji panel), Windows media flyout, Windows voices as the Android TTS engine
- Subsystem Screen Reader: TalkBack (built from the open-source code) speaking with Windows voices
- network, GPS, camera, sound, OpenGL ES 3.0, ARM translation (`libhoudini`, BYOB), VPN, Google sign-in with the usual GApps Magisk module
- an Android `Geocoder` backed by OpenStreetMap (the stock one is dead: its Azure Maps key was revoked)

## Known limitations

This is a working project, not a finished product. Before you start:

- **No prebuilt images (yet).** You build the system image yourself: a full AOSP/LineageOS tree build (Android 17 wants a machine with ≥ 64 GB RAM), or path A from Google's GSI, which still needs SurfaceFlinger and first-stage `init` from your own build of the same branch. Images without Microsoft, Google and Intel parts plus a script that adds them from your install are planned.
- **Not walked through on a clean Windows.** The install guide has been followed on the development machine only; a run on a fresh Windows has no date yet. Expect gaps in [docs/install.md](docs/install.md) and please report them.
- **The newest fixes are verified in binary form.** Patches `0032`–`0036` (ARM translation on Android 15–17, React Native libraries, a taskbar input crash on Android 16) were verified live by equivalent binary edits of the slots; the diffs have not yet been through a full tree build ([docs/patches.md](docs/patches.md#00320036--added-in-november-2026)).
- **Not every combination is fully checked.** See the table above: on several bases the #700 checklist has not been run end to end.
- **App compatibility is not complete.** Some ARM-only apps still crash in the ARM translator (machine-code issues outside the platform); the usual GApps Magisk module ships an old Google Play services that cannot update itself (Android 16+ needs a newer GApps set, GSF 16).
- **The own host is experimental** ([docs/own-host.md](docs/own-host.md)): Android 16 and 17, rough edges, not a replacement for WSA yet.
- More, with workarounds: [docs/architecture.md](docs/architecture.md#known-limitations).

## How it works

WSA's host (`WsaClient.exe`, `WsaService`) talks to the guest over ~26 protobuf "RCM" channels on vsock. On Android 13 the guest side lives in Microsoft's `SystemUIApp`/`UserApp`, which do not run on 14+. WSA-Reborn provides:

- **a guest bridge** (`WsaShellBridge`) — a clean-room re-implementation of the guest side of these channels;
- **platform patches** for AOSP 14–17 (SCSI addressing in `fs_mgr`, SurfaceFlinger layer metadata, compatibility fixes for Microsoft's `SystemApp`, first-stage init on 17, …), each documented with why it is needed and on which versions;
- **a device tree** (`device/microsoft/wsa_x86_64`) building against Microsoft's VNDK-33 `vendor`;
- **scripts** to assemble images from your build tree plus components taken from **your own** WSA install, switch between system images ("slots") and `/data` pools, and diagnose boots from host-side logs.
- **an own host (experimental)** — `host/`, a replacement for `WsaService`/`WsaClient` built from source: the VM through HCS, a window per Android task, input, notifications, clipboard, files, the resources modes of WSA's settings; software rendering, or the host GPU through gfxstream as an experiment ([docs/own-host.md](docs/own-host.md));
- **path A without a full image build** (Android 15–17): `bin/build-gsi-slot.sh` turns Google's prebuilt GSI into a slot — the Java fixes as bytecode patches (`bin/dexpatch/`), the two native ones (SurfaceFlinger, first-stage `init`) from your build of the same branch ([docs/build.md](docs/build.md#path-a-a-ready-google-gsi-android-1517));

## Requirements

- Windows 11 x64 with a WSA `2407.40000.4.0` install registered from a folder (e.g. a WSABuilds release)
- WSL2 (Ubuntu) for the scripts
- a Linux build machine for AOSP (≥ 64 GB RAM recommended for Android 17; ~150 GB disk per tree)

## Getting started

See [docs/build.md](docs/build.md) (build a system image), [docs/install.md](docs/install.md) (put it into your WSA), [docs/architecture.md](docs/architecture.md) (how it works), [docs/protocol.md](docs/protocol.md) (host channels) and [docs/patches.md](docs/patches.md) (every platform patch and why); the experimental own host — [docs/own-host.md](docs/own-host.md).

## Related projects

Newer Android on Microsoft's WSA host — unlike this project, these ship prebuilt images:

- [wesmar/wsa-next](https://github.com/wesmar/wsa-next) — Android 15 built from AOSP, Google Play, a Linux 6.18 kernel and an installer; Windows 10 and ARM64 builds too.
- [Ognisty321/WSA-AOSP](https://github.com/Ognisty321/WSA-AOSP) — Android 17 built from AOSP, a Linux 6.18 kernel and graphics libraries rebuilt from source.
- [JasonHuang79/WSA-AOSP16](https://github.com/JasonHuang79/WSA-AOSP16) — Android 16 made by binary-patching prebuilt images, with GApps 16.

Android apps on the desktop without Microsoft's host:

- [thisisthepy/desktop-subsystem-for-android](https://github.com/thisisthepy/desktop-subsystem-for-android) — an open-source host and VM for Windows.
- [SrLeCuack/SurfaceDual](https://github.com/SrLeCuack/SurfaceDual) — Android 17 in Hyper-V on Snapdragon X tablets.
- [RoutineMiku/apkstart](https://github.com/RoutineMiku/apkstart) — APKs as Windows apps on top of the Android Emulator.
- [harkhowalia-1/MacSubsystemForAndroid](https://github.com/harkhowalia-1/MacSubsystemForAndroid) — the same idea for Apple silicon Macs.

Stock WSA (Android 13) builds and tools:

- [MustardChef/WSABuilds](https://github.com/MustardChef/WSABuilds) — prebuilt WSA with Magisk and GApps; the installs this project is tested on.
- [LSPosed/MagiskOnWSALocal](https://github.com/LSPosed/MagiskOnWSALocal) — build WSA with Magisk and GApps yourself.
- [MustardChef/WSAPackages](https://github.com/MustardChef/WSAPackages) — archive of Microsoft's WSA packages.
- [wesmar/WSAPatch](https://github.com/wesmar/WSAPatch) — fixes `WsaClient` crashing on Windows 11 26H1.
- [cinit/WSAPatch](https://github.com/cinit/WSAPatch) — WSA on Windows 10.
- [WSA-Community/WSA-Linux-Kernel](https://github.com/WSA-Community/WSA-Linux-Kernel) — WSA kernel sources.
- [Will0wn/WSALoader](https://github.com/Will0wn/WSALoader) — mod loader for `WsaClient`.

## Legal

- Our code is licensed under the Apache License 2.0 (see [LICENSE](LICENSE)). AOSP/LineageOS patches follow the license of the patched project.
- No Microsoft, Intel or Google binaries are in this repository. Microsoft components the images need (`SystemApp`, the ARM translator, etc.) are copied by the scripts from **your own** WSA install at build time.
- The bridge's protocol schemas (`device/microsoft/wsa_x86_64/WsaShellBridge/proto/`) are our own interoperability descriptions of the host's channels: field numbers and types follow what the host expects on the wire.
- This is an independent interoperability project for a product Microsoft no longer supports.
