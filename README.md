<div align="center">

# MERIDIAN FAMILY 4.1.4

### On-Device Android Lab, Sandbox-Verified Fixer, Deterministic Media Engine & Rootless Engineering Workbench

**Five modular Android apps. One on-device engineering core. Built and tested on a phone in Termux. No root. No PC. GPL-3.0-or-later.**

Every week, another local LLM chat wrapper appears. That is not what Meridian is. Meridian turns an Android 11+ phone into an engineering workbench: boot an Alpine Linux VM via AVF, compile APKs and verify 16 KB `.so` alignment in Termux without Debian or the NDK, diagnose and repair code inside a real Termux sandbox, and render deterministic 2D/3D/SVG/WAV assets and source-driven diagrams.

**Current release: 4.1.4** · Android 11 or newer · no root

<a href="https://www.producthunt.com/posts/meridian-family?embed=true&utm_source=badge-featured&utm_medium=badge&utm_campaign=badge-meridian-family" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1373199&theme=dark" alt="Meridian Family on Product Hunt" width="250" height="54" /></a>

<br/>

[**Download All Five Apps**](https://github.com/kukirin-ui/meridian-releases/blob/main/download-all.html) · [Latest release (v4.1.4)](https://github.com/kukirin-ui/meridian-releases/releases/latest) · [What's new](https://kukirin-ui.github.io/meridian-site/whatsnew.html)
[Website](https://kukirin-ui.github.io/meridian-site/) · [Source code](https://github.com/kukirin-ui/Meridian-Code) · [XDA Thread](https://xdaforums.com/t/app-11-gplv3-meridian-family-4-0-5-on-device-android-lab-avf-vm-on-phone-builds-sandbox-fixer-media-engine-rootless-workbench.4813857/) · [Report an issue](https://github.com/kukirin-ui/meridian-releases/issues)

</div>

![Meridian Fixer and Coder](https://raw.githubusercontent.com/kukirin-ui/Meridian-Code/integration-audited/docs/media/01-fixer-and-coder.jpg)

---

## Download the Five APKs (v4.1.4)

| App | Role | Size | Direct APK |
|---|---|---:|---|
| **Meridian Core** | Shared resource governor, sealed Trust Ledger, protected rootless Wireless Debugging helper, persistent Termux job runner, Self-Test | 64.84 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-core.apk) |
| **Meridian Parallel** | Android Lab (AVF Alpine Linux VM, on-phone APK builds, HAL/SELinux/kernel testing, GitHub KVM runner), 12-language sandbox Fixer, fails-first Coder, Forge, deterministic Media Engine | 57.52 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-parallel.apk) |
| **Meridian Chat** | Optional local GGUF models (`llama.cpp`), LiteRT-LM (NPU/GPU/CPU), user-supplied online API keys, 14 Qwen3.5-4B LoRA adapters, Model Lab, Aurora voice router | 56.22 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-chat.apk) |
| **Meridian Gaming** | Live CPU cluster/GPU/battery/thermal telemetry via Core, thermal-cutoff benchmarks, Game Bubble FPS overlay, per-game profiles, safe task killer | 53.89 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-gaming.apk) |
| **Meridian NullCloud** | Local-first Research Studio: public HTTPS and PDF fetching gated by master internet switch, native PDF extraction, Morning Radar, two-source verified knowledge cards | 53.67 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-nullcloud.apk) |

**Install Meridian Core first** to bind all five apps through one governor, trust ledger, and persistent Termux job runner. Each app also works standalone.

---

## New in 4.1.4

<!-- new -->
- **The apps open without standing still.** A page that opened asked Core for up to 190 readings one after another and stood until each was answered. They are now fetched together in the background while the page is being read, so a slow Core no longer freezes a half-drawn screen.
- **No more storage notice at every start.** Chat, Gaming and NullCloud lacked one file for their one-time storage move, waited 30 seconds for nothing and began again at the next start. The move now finishes in a moment, once.
- **One look in all five apps.** Chat, Gaming, Parallel and NullCloud have Core's calm background and the same single window frame, each in its own colour. The old pictures and their 3D scene are gone from them, about 1 MB less in each of three apps.
- **An app opens alone.** Without Core, opening one app waited until up to four others had started. It now waits a fifth of a second at most.
- **Setup goes on.** One model server that does not build no longer stops the whole setup: it is named, and the rest is installed.
- **Clear and Solid work again.** The Window slider in Settings changes the window, and the sidebar shows every app's icon and whether it is installed.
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

## Signing Certificate & SHA-256 Checksums (v4.1.4)

All five APKs are signed with the same release certificate so they update cleanly and only bind to each other. The private signing key never leaves the maintainer's device.

```text
Certificate SHA-256:
18:58:EA:52:80:F2:7D:41:68:1B:73:DC:32:D7:AF:CD:69:39:21:DE:E2:97:B8:A3:8B:23:98:89:10:95:FA:B7
```

### v4.1.4 APK SHA-256 Checksums (`SHA256SUMS.txt`)

<!-- sums -->
```text
0716a32fc7812da327860deca9df022fdebe5a4532b739b2c8d6d16f1d6147a8  meridian-core.apk
217393a6b910e50f0e35badd3b77d2cfe8789aeb97027f4eb1ce01d77bca6215  meridian-parallel.apk
33c7f1d320a9f1c1339a13ca0f5ec289841bbb2ef863805327f8a972e690ff21  meridian-chat.apk
14e6f01a7eb53d502506067a719261748284d4b20e4e4bfd363ceb92f6c6a1c7  meridian-gaming.apk
b388221af68abddd547e02af2208a540fa54fb131b4f430c1f3daefbd9dfda7c  meridian-nullcloud.apk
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
