<div align="center">

# MERIDIAN FAMILY 4.1.5

### On-Device Android Lab, Sandbox-Verified Fixer, Deterministic Media Engine & Rootless Engineering Workbench

**Five modular Android apps. One on-device engineering core. Built and tested on a phone in Termux. No root. No PC. GPL-3.0-or-later.**

Every week, another local LLM chat wrapper appears. That is not what Meridian is. Meridian turns an Android 11+ phone into an engineering workbench: boot an Alpine Linux VM via AVF, compile APKs and verify 16 KB `.so` alignment in Termux without Debian or the NDK, diagnose and repair code inside a real Termux sandbox, and render deterministic 2D/3D/SVG/WAV assets and source-driven diagrams.

**Current release: 4.1.5** · Android 11 or newer · no root

<a href="https://www.producthunt.com/posts/meridian-family?embed=true&utm_source=badge-featured&utm_medium=badge&utm_campaign=badge-meridian-family" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1373199&theme=dark" alt="Meridian Family on Product Hunt" width="250" height="54" /></a>

<br/>

[**Download All Five Apps**](https://github.com/kukirin-ui/meridian-releases/blob/main/download-all.html) · [Latest release (v4.1.5)](https://github.com/kukirin-ui/meridian-releases/releases/latest) · [What's new](https://kukirin-ui.github.io/meridian-site/whatsnew.html)
[Website](https://kukirin-ui.github.io/meridian-site/) · [Source code](https://github.com/kukirin-ui/Meridian-Code) · [XDA Thread](https://xdaforums.com/t/app-11-gplv3-meridian-family-4-0-5-on-device-android-lab-avf-vm-on-phone-builds-sandbox-fixer-media-engine-rootless-workbench.4813857/) · [Report an issue](https://github.com/kukirin-ui/meridian-releases/issues)

</div>

![Meridian Fixer and Coder](https://raw.githubusercontent.com/kukirin-ui/Meridian-Code/integration-audited/docs/media/01-fixer-and-coder.jpg)

---

## Download the Five APKs (v4.1.5)

| App | Role | Size | Direct APK |
|---|---|---:|---|
| **Meridian Core** | Shared resource governor, sealed Trust Ledger, protected rootless Wireless Debugging helper, persistent Termux job runner, Self-Test | 64.85 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-core.apk) |
| **Meridian Parallel** | Android Lab (AVF Alpine Linux VM, on-phone APK builds, HAL/SELinux/kernel testing, GitHub KVM runner), 12-language sandbox Fixer, fails-first Coder, Forge, deterministic Media Engine | 57.52 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-parallel.apk) |
| **Meridian Chat** | Optional local GGUF models (`llama.cpp`), LiteRT-LM (NPU/GPU/CPU), user-supplied online API keys, 14 Qwen3.5-4B LoRA adapters, Model Lab, Aurora voice router | 56.23 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-chat.apk) |
| **Meridian Gaming** | Live CPU cluster/GPU/battery/thermal telemetry via Core, thermal-cutoff benchmarks, Game Bubble FPS overlay, per-game profiles, safe task killer | 53.89 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-gaming.apk) |
| **Meridian NullCloud** | Local-first Research Studio: public HTTPS and PDF fetching gated by master internet switch, native PDF extraction, Morning Radar, two-source verified knowledge cards | 53.67 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-nullcloud.apk) |

**Install Meridian Core first** to bind all five apps through one governor, trust ledger, and persistent Termux job runner. Each app also works standalone.

---

## New in 4.1.5

<!-- new -->
- **Chat, Parallel and NullCloud open at once.** At every start these three searched the whole library once for each saved news item, twice over, and stood still until the last one was answered. NullCloud now does that once per item, in the background, when it collects the news.
- **Chat's menu no longer stutters.** The same search ran each time the menu opened, a page was chosen or the menu closed. Chat now fills only the drawer that is open.
- **The news list has an end.** It kept 21 days and grew every morning, so each start was slower than the day before. It now keeps seven days, at most 240 items.
- **Core says what is connected.** Security shows the ADB link and Core's helper on separate lines: the helper keeps running after Android closes the link, and only the link shows in Android's Wireless debugging.
- **The release script hears your yes.** A space or a capital from the phone's keyboard no longer stops it.
<!-- /new -->

Full changelog: [GitHub Releases](https://github.com/kukirin-ui/meridian-releases/releases) and [What's new](https://kukirin-ui.github.io/meridian-site/whatsnew.html).

---

## Requirements & One-Tap Termux Setup

1. **Android 11 or newer** (no root required).
2. Download and install **`meridian-core.apk`** first from the [latest release](https://github.com/kukirin-ui/meridian-releases/releases/latest) or the [all-apps download page](https://github.com/kukirin-ui/meridian-releases/blob/main/download-all.html), then install any of the other four apps you need.
3. Open Core's **Setup**: it installs Termux and Termux:API verified against upstream SHA-256 release checksums and connects Termux in one tap.
4. Enable **Wireless Debugging** once during initial pairing if you want rootless shell helper features (Game profiles, AVF permission grants, dumpsys, task controls). Debugging ports close once the local helper is running.
5. Verify each downloaded APK against `SHA256SUMS.txt` below.

Later updates: any Meridian app's drawer flags missing or outdated family apps and updates them in one tap.

---

## What Is Inside

- **Android Lab (Inside Parallel)**: Probes AVF capabilities, downloads a SHA-256-pinned Alpine Linux 3.25.0 aarch64 virt kernel + initramfs, and boots a non-protected Linux guest VM on-device with a 4,000-line background console. Includes an on-phone Android build kit (Termux packages + `android.jar`, no Debian, no NDK, 16 KB `.so` alignment checks), HAL/driver/kernel/SELinux/init testing sessions, Android parts generator & fault drills, and an on-demand GitHub Actions KVM runner for virtual Android device tests and GKI kernel builds.
- **Fixer (Evidence-First Debugging)**: 12-language error parsing, SBFL fault localization, model-free diagnosis first (MBD, hitting sets, Kepner-Tregoe IS / IS NOT), Zeller's `ddmin` delta debugging, read-only Termux analyzers (including ESLint 8 and 9), and real Termux sandbox verification with automatic rollback for unproven patches.
- **Media Engine (Deterministic Outputs)**: Renders exact PNGs, frame sequences, lit 3D solids (`box3d` and meshes), script-free SVGs, and synthesized WAV audio (up to 4 tracks at 22,050 Hz). Inspects local OBJ/WAV/PNG/JPEG/MP4 assets, generates 10 layouts of fact-only technical diagrams from real source code, and exports verified score cards.
- **Coder, Forge & Reverse Engineering**: Fails-first coding agent with explicit approval and full undo, binary and APK/JAR/DEX reverse engineering, staged Forge builds with per-stage evidence, and a live step graph shared across all five apps.
- **Core, Gaming, NullCloud, Chat & Aurora**: Shared resource governor and sealed Trust Ledger (`UNVERIFIED` through `VERIFIED`), SPAKE2-paired rootless Wireless Debugging helper (`com.meridian.permission.ELEVATION`), live hardware telemetry and per-game profiles, master-switch-gated public web/PDF research studio, and optional local GGUF / LiteRT-LM / API AI with Aurora voice routing (prepares requests without auto-executing).

![Five Apps One Core](https://raw.githubusercontent.com/kukirin-ui/Meridian-Code/integration-audited/docs/media/02-five-apps-one-core.jpg)

![Local Models No Cloud](https://raw.githubusercontent.com/kukirin-ui/Meridian-Code/integration-audited/docs/media/03-local-models-no-cloud.jpg)

---

## Signing Certificate & SHA-256 Checksums (v4.1.5)

All five APKs are signed with the same release certificate so they update cleanly and only bind to each other. The private signing key never leaves the maintainer's device.

```text
Certificate SHA-256:
18:58:EA:52:80:F2:7D:41:68:1B:73:DC:32:D7:AF:CD:69:39:21:DE:E2:97:B8:A3:8B:23:98:89:10:95:FA:B7
```

### v4.1.5 APK SHA-256 Checksums (`SHA256SUMS.txt`)

<!-- sums -->
```text
760257cc707cec804cd82b7aad6f0e4a860dc6f014429836f802df340090a6eb  meridian-core.apk
ee0320118abc4424e0e856aceda2e0f38a71db9bc5fde24e73f894d4b5362c7d  meridian-parallel.apk
42dcfbe98e6db6bc70ee24405a20bc3df047db7d610b574770b4ce9a181acc77  meridian-chat.apk
4575434c83d6715cde64a91748e2491a6f22e6af9b364637bce199ce81eb6e0a  meridian-gaming.apk
48d67bacd926379a9ce28cf44226696748d78c135d0dc515bcb71d602b9d15a7  meridian-nullcloud.apk
```
<!-- /sums -->

---

## Repositories & Support

| Repository | Purpose |
|---|---|
| [Meridian-Code](https://github.com/kukirin-ui/Meridian-Code) | Full source code of the five apps (GNU GPL-3.0-or-later) |
| [meridian-releases](https://github.com/kukirin-ui/meridian-releases) | Signed APKs, `SHA256SUMS.txt`, and release notes |
| [meridian-site](https://kukirin-ui.github.io/meridian-site/) | Project website, documentation, and interactive showcase |

- **Bug reports**: Use **Report a problem** inside any app's Settings, open an issue in the [Issue Tracker](https://github.com/kukirin-ui/meridian-releases/issues), or post in the [XDA Thread](https://xdaforums.com/t/app-11-gplv3-meridian-family-4-0-5-on-device-android-lab-avf-vm-on-phone-builds-sandbox-fixer-media-engine-rootless-workbench.4813857/). Never post private tokens, API keys, or passwords in public issues.

---
**Meridian Family © 2026 Alen Požun** · [X / @termuxSolutions](https://x.com/termuxSolutions) · [XDA](https://xdaforums.com/m/termuxsolutions.13482532/)
Free software under the GNU GPL-3.0-or-later ([LICENSE](LICENSE)); full source in [Meridian-Code](https://github.com/kukirin-ui/Meridian-Code).
