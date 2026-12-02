<div align="center">

# MERIDIAN FAMILY

### Five Android apps. One mind. Built and run on a phone.

**Local AI · Termux engineering · device intelligence · shared knowledge that learns from its own work**

Meridian turns an Android phone into an AI workstation. Core is the family's mind: one memory for all five apps, trust that only evidence raises, and the one app that always runs, opening each of the others when there is work for it. Every verified result is shared, and every model, local or online, learns from it.

**Current release: 3.0.30** · Android 11 or newer · no root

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

## New in 3.0.30

- **Core routes every model job.** One table says which model server does what: 8080 Chat's main model, 8081 helper, 8082 judge (any model size now, the 1.5B limit is gone), 8083 NullCloud's own. Apps ask Core for a job, never a port, and Core picks the server and records why.
- **The Fixer keeps its models.** The Fixer's lines, the Forge and Recipes keep their own server as before. Reading, writing and Aurora's answers take the first free server in order 8080, 8081, 8082, 8083; a failed one is skipped for a minute, and with none left the work goes on without a model.
- **NullCloud works without a model.** It reads a page without a model (the page's key sentences) and sends Core a card of 3 to 5 questions and answers with its source and how it was made. Core keeps a card only when every answer is in its source. Its own model server moved to 8083.
- **NullCloud's Studio understands a sentence.** Type "learn about solar panels", "write a blog about Termux" or "scrape a link 2 levels deep" and tap Go: it picks the function by your words, no model needed, and says which part needs one.
- **Online models are off for now.** Chat's online answers and teacher, and every other app's online requests, stop with one clear line. Your keys and provider settings are kept.
- **No part of an app can be silently off.** The build stops when a script ships that nothing loads. Every page notes any script that did not start, and Core's app list shows that app with the part named.
- **Fixes.** The Debugger no longer stops a new session when a killed one ends late. Aurora's card no longer covers the orb over the Command deck. The Command deck shows the morning brief fresh. The dock's tab is easier to touch. Chat no longer loads an image projector it never used. Gaming no longer asks for Termux's permission.

The complete list is in the [3.0.30 release notes](https://github.com/kukirin-ui/meridian-releases/releases/tag/v3.0.30).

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
