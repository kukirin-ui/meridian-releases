<div align="center">

# MERIDIAN FAMILY 4.0.8

### On-Device Android Lab, Sandbox-Verified Fixer, Deterministic Media Engine & Rootless Engineering Workbench

**Five modular Android apps. One on-device engineering core. Built and tested on a phone in Termux. No root. No PC. GPL-3.0-or-later.**

Every week, another local LLM chat wrapper appears. That is not what Meridian is. Meridian turns an Android 11+ phone into an engineering workbench: boot an Alpine Linux VM via AVF, compile APKs and verify 16 KB `.so` alignment in Termux without Debian or the NDK, diagnose and repair code inside a real Termux sandbox, and render deterministic 2D/3D/SVG/WAV assets and source-driven diagrams.

**Current release: 4.0.8** · Android 11 or newer · no root

<a href="https://www.producthunt.com/posts/meridian-family?embed=true&utm_source=badge-featured&utm_medium=badge&utm_campaign=badge-meridian-family" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1373199&theme=dark" alt="Meridian Family on Product Hunt" width="250" height="54" /></a>

<br/>

[**Download All Five Apps**](https://github.com/kukirin-ui/meridian-releases/blob/main/download-all.html) · [Latest release (v4.0.8)](https://github.com/kukirin-ui/meridian-releases/releases/latest) · [What's new](https://kukirin-ui.github.io/meridian-site/whatsnew.html)
[Website](https://kukirin-ui.github.io/meridian-site/) · [Source code](https://github.com/kukirin-ui/Meridian-Code) · [XDA Thread](https://xdaforums.com/t/app-11-gplv3-meridian-family-4-0-5-on-device-android-lab-avf-vm-on-phone-builds-sandbox-fixer-media-engine-rootless-workbench.4813857/) · [Report an issue](https://github.com/kukirin-ui/meridian-releases/issues)

</div>

![Meridian Fixer and Coder](https://raw.githubusercontent.com/kukirin-ui/Meridian-Code/integration-audited/docs/media/01-fixer-and-coder.jpg)

---

## Download the Five APKs (v4.0.8)

| App | Role | Size | Direct APK |
|---|---|---:|---|
| **Meridian Core** | Shared resource governor, sealed Trust Ledger, protected rootless Wireless Debugging helper, persistent Termux job runner, Self-Test | 61.77 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-core.apk) |
| **Meridian Parallel** | Android Lab (AVF Alpine Linux VM, on-phone APK builds, HAL/SELinux/kernel testing, GitHub KVM runner), 12-language sandbox Fixer, fails-first Coder, Forge, deterministic Media Engine | 57.66 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-parallel.apk) |
| **Meridian Chat** | Optional local GGUF models (`llama.cpp`), LiteRT-LM (NPU/GPU/CPU), user-supplied online API keys, 14 Qwen3.5-4B LoRA adapters, Model Lab, Aurora voice router | 55.39 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-chat.apk) |
| **Meridian Gaming** | Live CPU cluster/GPU/battery/thermal telemetry via Core, thermal-cutoff benchmarks, Game Bubble FPS overlay, per-game profiles, safe task killer | 54.31 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-gaming.apk) |
| **Meridian NullCloud** | Local-first Research Studio: public HTTPS and PDF fetching gated by master internet switch, native PDF extraction, Morning Radar, two-source verified knowledge cards | 53.87 MB | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-nullcloud.apk) |

**Install Meridian Core first** to bind all five apps through one governor, trust ledger, and persistent Termux job runner. Each app also works standalone.

---

## New in 4.0.8

<!-- new -->
- **One search for the whole family.** Chat, Aurora, the Coder, Media and NullCloud now ask the same library the same way, in English or Croatian; the Coder, Media and Aurora in Parallel and Core search by meaning too.
- **The search tunes itself.** While the phone charges and rests, Core asks its own search 174 known questions and sets how strict it is for the models you use. Self-Test shows the result.
- **The Fixer and the Coder learn your models.** They learn from what passed in the Sandbox how each model should be asked: how daring, and with the failed tries shown or from a clean start.
- **A faster search by meaning.** Cards are compared in two passes, and the reranker reads only as many as fit the time an answer has.
- **One theme everywhere.** A theme chosen in Core now changes the background, the windows and the text of all five apps; before, many looks left the old picture behind them.
- **Aurora leads the work.** Ask for several things at once, typed or spoken: she plans the steps across Meridian's engines, asks before anything that changes the phone, and says what was checked and what was not.
- **See the work as a diagram, in every app.** Every run is drawn live: what was tried, what was put back, what the Sandbox said and which patch won. The System map shows all eleven engines and what runs now.
- **The better proven model gets the job.** Among the models that are running, Core gives a job to the one whose results were better on this phone.
- **Loading another model really loads it.** A port that already answered used to keep its old model.
- **The glass is back.** One missing bracket had switched off most of the design since 4.0.6: menus were see-through and words lay on words. Menus, sheets and cards have their ground again in all five apps.
- **Self-Test taps everything.** Full now taps every button, box and list of the five apps once, in a practice mode where nothing is real, and names each one that does nothing, breaks or is covered. It also asks 16 of the engines' 22 functions something real.
- **Back closes what is open.** The phone's Back now works in Core too, and closes Aurora, Licenses, the Recipe library and every other window before it leaves a page.
- **Models make room politely.** When a model needs memory, Core stops others one at a time and only as many as needed, never one that is answering. Why a model did not start is remembered, also after a restart.
- **Buttons that did nothing work again.** Connect Termux, Start, Stop and Build index of the search, Fetch into the sandbox in Labs, and Live log.
- **A light look you can read.** Light and System no longer mix dark plates with dark text, in any app.
- **Text from outside gives no orders.** After a web page, a file or a picture came into a chat, a command the model writes waits for your tap, also in Me mode.
- **Long texts do not stop the page.** A long pasted log no longer freezes Aurora, and a reply full of blank lines no longer freezes Chat.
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

## Signing Certificate & SHA-256 Checksums (v4.0.8)

All five APKs are signed with the same release certificate so they update cleanly and only bind to each other. The private signing key never leaves the maintainer's device.

```text
Certificate SHA-256:
18:58:EA:52:80:F2:7D:41:68:1B:73:DC:32:D7:AF:CD:69:39:21:DE:E2:97:B8:A3:8B:23:98:89:10:95:FA:B7
```

### v4.0.8 APK SHA-256 Checksums (`SHA256SUMS.txt`)

<!-- sums -->
```text
90a71800dbbc8ef5c5a25a4681dc6eb285c6c3b29cb7c587a53947a8e1dfe38a  meridian-core.apk
3b4decba888962259987cec5cd56fe53ee031f170e1fbf08605c5dad8de0c285  meridian-parallel.apk
0164a2f57c178b0dde0de2bb1b79691b362b6c06b028bbb345fd33f7ca29caba  meridian-chat.apk
f62d9acfca3e2a373f381dc0618dc872d5ded451b2752d09bf1f68ef1c73ccbb  meridian-gaming.apk
3da951fbcdccd4990599d350874a041b8ed0a27c5a99f0cc482f49d45258c9c9  meridian-nullcloud.apk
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
