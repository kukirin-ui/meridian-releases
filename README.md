<div align="center">

# MERIDIAN FAMILY

### Five Android apps. One mind. Built and run on a phone.

**Local AI · Termux engineering · device intelligence · shared knowledge that learns from its own work**

Meridian turns an Android phone into an AI workstation. Core is the family's mind: one memory for all five apps, trust that only evidence raises, and the one app that always runs, opening each of the others when there is work for it. Every verified result is shared, and every model, local or online, learns from it.

**Current release: 3.0.32** · Android 11 or newer · no root

<br/>

[**⬇ DOWNLOAD ALL FIVE APPS**](https://github.com/kukirin-ui/meridian-releases/blob/main/download-all.html) · [Latest release](https://github.com/kukirin-ui/meridian-releases/releases/latest) · [What's new](https://kukirin-ui.github.io/meridian-site/whatsnew.html)
[Website](https://kukirin-ui.github.io/meridian-site/) · [Feature showcase](https://github.com/kukirin-ui/meridian-showcase) · [Architecture](https://github.com/kukirin-ui/meridian-showcase/blob/main/docs/ARCHITECTURE.md) · [Report an issue](https://github.com/kukirin-ui/meridian-releases/issues)

</div>

---

## The suite

| **CORE** | **CHAT** | **GAMING** | **PARALLEL** | **NULLCLOUD** |
|:---:|:---:|:---:|:---:|:---:|
| The family's mind | Local AI | Device performance | Termux workstation | Research & reading |
| Memory, trust, upkeep | 14 job adapters | Smart gaming | Programs, written and tested | Studio |

| App | What it is for | Latest APK |
|---|---|---|
| **Meridian Core** | One library and memory for the family, the Trust Ledger, the Caretaker, the Translator, the Memory Governor, and the ADB helper that changes system settings without root | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-core.apk) |
| **Meridian Chat** | Models on the phone with llama.cpp, or your own provider key; job adapters, Me mode, Teacher mode, Model Lab and Storage | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-chat.apk) |
| **Meridian Gaming** | Live clocks and hardware readings, Clock profiles, heat guard, and Smart gaming: the least power that still holds the game | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-gaming.apk) |
| **Meridian Parallel** | Termux console and files, the Fixer, Forge, programs written with their tests and proven in the Sandbox, the Recipe Compiler, and Labs: Repro Lab, the Android Engineering Engine, the Generator, your own material in a sandbox, and a Library of sources | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-parallel.apk) |
| **NullCloud** | Read links, PDFs and text; Studio learns topics, scrapes sites and writes from sources only | [Download](https://github.com/kukirin-ui/meridian-releases/releases/latest/download/meridian-nullcloud.apk) |

**Install Core first** for the connected family. Each of the other four also works on its own; some features need Core, Termux, Termux:API, Wireless debugging pairing, device permissions or a configured model.

---

## New in 3.0.32

- CI: always run Search by meaning (searchup.sh) even if earlier lab steps fail
- Chat: drawer groups touch-sized, no model names in a comment; brandtest waits for the intro instead of sleeping
- Parallel: live code screen while the model writes (streamed), and projects of several programs: plan, confirm, write one by one, run together
- Chat: no typeof guards for functions that are always there
- Chat: llama.cpp settings in drawers, models as tiles with a full card on tap, drawer groups that fold with Models first
- Chat: RADV for Xclipse as a Vulkan driver choice (matrix cores), built by a hand-started workflow from a pinned commit
- Core: translator pack tries GitHub LFS, media.githubusercontent.com and a mirror, and says in words why a source failed
- Chat: CPU+GPU uses the owner's layer count and says where layers run; GPU+CPU modes with feed-forward or attention on the CPU (-ot)
- Chat: Meridian Index v1 (Math, more cases, cost per answer, leaderboard, Index vs size or speed, JSON/Markdown/picture export)
- Chat: live benchmark window (clusters, GPU, heat, memory, each test as it finishes) for Auto-tweak, Speed test, Model Lab and the Index
- Chat: per-model llama.cpp choice, Auto-tweak offers its setups to pick from, CPU/GPU label on models
- Chat Model Lab: the Meridian Index: the same five code-checked tests alone and with Meridian (the tools that fit, a fix round, a JSON schema, the rule checked and named, search instead of the whole text), one score and a report to copy
- Chat Tweaks › Build: keep the build only where it is faster (the owner's llama-max.sh): CPU and GPU bench against Termux's package, empty chat and 2K, the model's own cores and threads; a model start uses the build only where it won
- Chat Auto-tweak measures every setup with an empty chat and with 2048 tokens in it, so flash attention that slows long chats on the S26 is not picked
- Chat: the owner's measured S26 set: on Xclipse flash attention starts off and KV stays f16 (10x prompt reading at 4K), 'Alen S26 (measured)' preset with his armv8.6-a+fp16 Vulkan build; GPU layers, threads and cores stay his
- docs/plans/living-meridian.md: status after Core's one page, the intro and Aurora's window
- Code field reads the committed code (pins rule) and leaves family ids out; the old scene keeps no screen-sized buffers; tests: a tap beside Aurora's taller window, the teacher test's commands are reads (Me mode allowlist)
- bustest: note every plan Parallel opens, so the check sees it even when the Doctor clears it between two looks (the CI flake)
- Aurora's window in the owner's design: pearl glass, gold rim, lotus, her orb beside her words, icons on her three questions, minimize and taller; same behaviour
- Core: the intro film in place of the logo reveal: fitted whole, music with a sound button, Skip once the page is ready (2 s at the least), every cold start
- Core one page: the background is Meridian's own code, a district for each part between its card and the hole, lit when it beats
- Core one page: two worlds and a fibre black hole (hub-hole.js); the stable map of the owner's sketch outside, learning and the Knowledge Tree inside, two fingers fly you in; horizon of light gaps; Aurora's face off the page
- Core one page in depth: ray-traced black hole with Aurora inside, floating glass parts in rings, living threads whose sparks the hole eats; tests follow the one page
- Core: one page, the living system graph (black hole with Aurora, breathing rim, every organism part with its pulse)
- docs/plans/living-meridian.md: status, steps 1-2 green, step 3 started
- Aurora answers about any part of Meridian from the organism and its pulse, and speaks in every app
- Health: the Caretaker's repair has its text, so a late Caretaker gets its Repair button (BeatTest caught it in CI)
- CI saves Actions minutes: a push touching only plans or handoffs builds nothing, and a newer push cancels the run before it
- docs/plans/living-meridian.md: status after step 2
- Health: the repairs' real score from the Trust Ledger, a later confirmation for UNRESOLVED, and the pulse in its state
- Parallel's Fixer and mined templates beat (organism nodes parallel.fixer and parallel.mining)
- The pulse: Core's parts beat, Health judges every node against its cadence
- The organism: one table of every part of the family (docs/ports.json "organism"), checked against the code
- docs/plans/living-meridian.md: step 2 design (organism table in docs/ports.json, completeness check, tlm.beat and its judge)
- docs/plans/living-meridian.md: the owner's decisions for Core's one page (graph, three layers, Aurora's faces, tap check, intro video)
- Core's Activity log shows the newest 100 entries, not 40 (the store keeps 500)
- Core's page without WebGL2 or after a lost graphics context: a plain menu instead of a blank screen
- Fortify3032Test: Health's per-error seen time, the Caretaker's REMOVED count, source hosts with spaces and bars
- CoreLearnGate: read a source's host by hand, not with URI.create
- Health: a repair marks only its own error as seen
- Caretaker: jobs persisted and scheduled on boot and update; session clean-up verified by Termux's own count; Allow once no longer undoes Always allow
- Chat Me mode: only commands that read run by themselves (allowlist), everything else waits for a tap
- docs/plans/living-meridian.md: the audit of 3.0.31 and the plan agreed with the owner (pulse, Aurora's voice, dreaming; Fix and Risk, rules that die, the cold critical tier, the Detector's control measurements, the denominator)

The complete list is in the [3.0.32 release notes](https://github.com/kukirin-ui/meridian-releases/releases/tag/v3.0.32).

---

## Quick install

1. Open the [latest release](https://github.com/kukirin-ui/meridian-releases/releases/latest) or the [all-apps download page](https://github.com/kukirin-ui/meridian-releases/blob/main/download-all.html).
2. Install **Meridian Core** first, then Chat, Gaming, Parallel and NullCloud as you need them.
3. In Core, follow the Wireless debugging pairing guide for system-level features.
4. In Parallel, connect Termux for the console, files, packages and builds.
5. Check each APK against the release's `SHA256SUMS.txt`.

Later updates: any Meridian app's drawer shows what is missing or behind and updates it in one tap.

---

## What is inside

### Core · the family's mind
- One library for the family: documents, recipe cards, proven fixes, lessons, learned cards and the shared record of verified work, searched and ranked by evidence.
- Learning Kernel: results from every app teach which answers, fixes and models work on this phone.
- Trust Ledger: every change of trust in a verifiable hash chain; trust remembers the phone and Android version it was earned on.
- A read-only shared view of Core's knowledge for every app, checked before it is trusted.
- Opens the app a piece of work belongs to and closes it again, so only Core and the app on screen use memory.
- Caretaker: upkeep while charging and idle; file clean-up always asked first.
- Constitution, Proof Engine (a proof before consequential actions, verified after) and Survival Mode.
- Core · Translator: Croatian and English on the phone, on Mozilla's engine.
- Wireless debugging pairing and an ADB shell-user helper on loopback, protected by a one-time token. Shell-user access, not root.
- The family's internet master switch, Theme Studio, the Reasoner, and settings shared by all five apps.

### Chat · models on the phone
- Local GGUF models through llama.cpp in Termux; CPU, Vulkan GPU or split; every llama-server option, llama.cpp built from source, Vulkan drivers and presets.
- 14 LoRA adapters, trained exclusively on Qwen3.5-4B and loaded only with it (any quant; Q4_K_M recommended): Python, C/C++, shell, web, JVM, Rust/Go, a Termux fixer and worker, a judge, recipe cards, Android, local models, networking and conversation.
- Me mode: commands run at once, files are checked in a sandbox and backed up first, destructive actions wait for a tap.
- Teacher mode: an online model fixes what a local model could not, and the fix trains the local adapter.
- Tools for local models that the Model Lab measured as reliable with tools.
- Model Lab: live speed test and tests checked by code; the Store for GGUF models with this phone's measurements.
- Optional online providers with your own keys; Chat holds the keys for the whole family.
- Projects, memory, instructions, prompts, attachments, Storage, web search with citations, and training data exported per adapter.

### Gaming · device performance
- Live clocks for every CPU cluster and the GPU, battery, memory and hardware views, shareable reports.
- Clock profiles, heat guard, Release RAM and task isolation, every value read back.
- Smart gaming: per-game posture, the Sweet Spot Finder, the chip's efficiency fingerprint, a throttle forecast, a frame-time recorder and an exact restore.

### Parallel · the Termux workstation
- Console with sessions, files, plans and build recipes for Python, Node, Rust, Go, C/C++, Java, Ruby, PHP, Lua and shell.
- Forge: from an idea to a proven product, with an architecture review, a security review of every line, README, FORGE.json and checksums.
- Programs on request from any app and any model: written with their tests, proven in the Sandbox, repaired, saved in Termux.
- Doctor, Diagnose (the cause by method, one verified fix at a time), the Debugger, the Recipe Compiler and the Repro Lab.
- Debian and Ubuntu through proot-distro, SSH and local llama-server tooling.

### NullCloud · research and reading
- Links, PDFs and pasted text: summaries, steps, facts, claim checks, translation and follow-up questions; no size caps.
- Studio: learn a topic from ranked sources into Core's library, scrape a page or a site with robots.txt respected, and write from sources only.
- Reads only the public web, checked on every redirect.

---

## Privacy, signing and integrity

- Models run on the phone by default. Online providers are optional, use your own key and are switched on by you.
- The internet switch: one per app and a master switch in Core; Hard offline drops all internet traffic of the Meridian apps and Termux.
- Each app's page runs only its own scripts; Core's own screen cannot be opened by other apps.
- All five APKs in a release are signed with the same certificate, verified against the pinned fingerprint before publication, and every release includes `SHA256SUMS.txt`.
- The private signing key and its password stay with the owner and are never uploaded.
- Public issues are visible to everyone: never include passwords, API keys, tokens or private logs.

### Family certificate fingerprint
```
SHA-256 18:58:EA:52:80:F2:7D:41:68:1B:73:DC:32:D7:AF:CD:69:39:21:DE:E2:97:B8:A3:8B:23:98:89:10:95:FA:B7
```

---

## Documentation and support

- [Feature catalog](https://github.com/kukirin-ui/meridian-showcase/blob/main/docs/FEATURE-CATALOG.md)
- [Architecture](https://github.com/kukirin-ui/meridian-showcase/blob/main/docs/ARCHITECTURE.md)
- [Benchmarks and device measurements](https://github.com/kukirin-ui/meridian-showcase/blob/main/docs/BENCHMARKS.md)
- [Install and release procedure](https://github.com/kukirin-ui/meridian-showcase/blob/main/docs/INSTALL-AND-RELEASE.md)
- [Validation and boundaries](https://github.com/kukirin-ui/meridian-showcase/blob/main/docs/VALIDATION-AND-BOUNDARIES.md)
- [Website](https://kukirin-ui.github.io/meridian-site/) · [What's new](https://kukirin-ui.github.io/meridian-site/whatsnew.html)
- [Report a problem](https://github.com/kukirin-ui/meridian-releases/issues), or use **Report a problem** in any app's Settings to prepare a report you review before sending.

## Repositories

| Repository | Purpose |
|---|---|
| [meridian-releases](https://github.com/kukirin-ui/meridian-releases) | Signed APKs, checksums and release notes |
| [meridian-showcase](https://github.com/kukirin-ui/meridian-showcase) | Product overview, architecture, feature catalog and benchmarks |
| [meridian-site](https://kukirin-ui.github.io/meridian-site/) | The website |
| Clean-Meridian (private) | Source, tests and build and release tooling |

---
**Meridian Family © 2026 Alen Požun** · [X / @termuxSolutions](https://x.com/termuxSolutions) · [XDA](https://xdaforums.com/m/termuxsolutions.13482532/)
Component licences and notices are in the apps.
