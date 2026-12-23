<div align="center">

# MERIDIAN FAMILY 4.1.0

### On-Device Android Lab, Sandbox-Verified Fixer, Deterministic Media Engine & Rootless Engineering Workbench

**Five modular Android apps. One on-device engineering core. Built and tested on a phone in Termux. No root. No PC. GPL-3.0-or-later.**

Every week, another local LLM chat wrapper appears. That is not what Meridian is. Meridian turns an Android 11+ phone into an engineering workbench: boot an Alpine Linux VM via AVF, compile APKs and verify 16 KB `.so` alignment in Termux without Debian or the NDK, diagnose and repair code inside a real Termux sandbox, and render deterministic 2D/3D/SVG/WAV assets and source-driven diagrams.

**Current release: 4.1.0** · Android 11 or newer · no root

<a href="https://www.producthunt.com/posts/meridian-family?embed=true&utm_source=badge-featured&utm_medium=badge&utm_campaign=badge-meridian-family" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1373199&theme=dark" alt="Meridian Family on Product Hunt" width="250" height="54" /></a>

<br/>

[**Download All Five Apps**](https://github.com/kukirin-ui/meridian-releases/blob/main/download-all.html) · [Latest release (v4.1.0)](https://github.com/kukirin-ui/meridian-releases/releases/latest) · [What's new](https://kukirin-ui.github.io/meridian-site/whatsnew.html)
[Website](https://kukirin-ui.github.io/meridian-site/) · [Source code](https://github.com/kukirin-ui/Meridian-Code) · [XDA Thread](https://xdaforums.com/t/app-11-gplv3-meridian-family-4-0-5-on-device-android-lab-avf-vm-on-phone-builds-sandbox-fixer-media-engine-rootless-workbench.4813857/) · [Report an issue](https://github.com/kukirin-ui/meridian-releases/issues)

</div>

![Meridian Fixer and Coder](https://raw.githubusercontent.com/kukirin-ui/Meridian-Code/integration-audited/docs/media/01-fixer-and-coder.jpg)

---

## Download the Five APKs (v4.1.0)

| App | Role | Size | Direct APK |
|---|---|---:|---|
| **Meridian Core** | Shared resource governor, sealed Trust Ledger, protected rootless Wireless Debugging helper, persistent Termux job runner, Self-Test | 64.72 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-core.apk) |
| **Meridian Parallel** | Android Lab (AVF Alpine Linux VM, on-phone APK builds, HAL/SELinux/kernel testing, GitHub KVM runner), 12-language sandbox Fixer, fails-first Coder, Forge, deterministic Media Engine | 58.52 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-parallel.apk) |
| **Meridian Chat** | Optional local GGUF models (`llama.cpp`), LiteRT-LM (NPU/GPU/CPU), user-supplied online API keys, 14 Qwen3.5-4B LoRA adapters, Model Lab, Aurora voice router | 56.16 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-chat.apk) |
| **Meridian Gaming** | Live CPU cluster/GPU/battery/thermal telemetry via Core, thermal-cutoff benchmarks, Game Bubble FPS overlay, per-game profiles, safe task killer | 55.05 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-gaming.apk) |
| **Meridian NullCloud** | Local-first Research Studio: public HTTPS and PDF fetching gated by master internet switch, native PDF extraction, Morning Radar, two-source verified knowledge cards | 54.62 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-nullcloud.apk) |

**Install Meridian Core first** to bind all five apps through one governor, trust ledger, and persistent Termux job runner. Each app also works standalone.

---

## New in 4.1.0

<!-- new -->
- **Let an online agent use your phone's tools.** Core has a new page, System > Online. While it is on, Claude, ChatGPT or another agent that speaks MCP can use Meridian: search your library, read a project, do exact sums, run and repair code. It is off until you switch it on, and it shuts by itself after the hours you chose.
- **You stay in charge.** Each agent comes in only after you compare a number and tap Allow. Reading is free; anything that runs or changes something shows you exactly what was sent and waits for your tap, every time. One switch sends everybody out.
- **It works with Parallel closed.** The tools answer from the background, and a long job goes on while the agent waits.
- **Programs start faster.** Small programs run on your phone's fast cores with fewer steps around them, and questions about a project are answered from one quick reading.
- **The Fixer knows Java.** It repairs unknown names, missing imports and missing marks, and it reads Bash errors better. It also catches common slips such as `json.load` for `json.loads`, the end of a list, or `sort()` used as a value.
- **Diagrams from text work in Parallel too**, not only in Chat.
- **Safer pictures.** Code a model writes for Media runs behind a barrier, without your files, commands or the network.
- **Models you pick yourself are checked.** A download from Hugging Face is compared with the checksum it states.
- **Trust is earned.** What another app says about a piece of knowledge no longer counts as seen on your phone unless something really ran.
- **Self-Test knocks on the new door.** It checks that a stranger cannot get in.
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

## Signing Certificate & SHA-256 Checksums (v4.1.0)

All five APKs are signed with the same release certificate so they update cleanly and only bind to each other. The private signing key never leaves the maintainer's device.

```text
Certificate SHA-256:
18:58:EA:52:80:F2:7D:41:68:1B:73:DC:32:D7:AF:CD:69:39:21:DE:E2:97:B8:A3:8B:23:98:89:10:95:FA:B7
```

### v4.1.0 APK SHA-256 Checksums (`SHA256SUMS.txt`)

<!-- sums -->
```text
dabfd1e2d2be7a81b8fbe1b5cdf0543a24f067d57ffa121a63caf497fcfcba82  meridian-core.apk
044ad82fb9a707c4d4684b0451fbb218a31f925953231a9df5cad0811590d903  meridian-parallel.apk
8f89b57649146bba71353acc707c7fdcc2fbd97efa76ce5da2f55d6e9c815d3a  meridian-chat.apk
52722562b6cd9e74568fad15c357ad4c3839ecc8434858438a32843cc0df89d0  meridian-gaming.apk
2755f6cb2e8d8fb833266547a09ed49777be3bf71af0d930f23f5a7308e59638  meridian-nullcloud.apk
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
