<div align="center">

# MERIDIAN FAMILY

### Five Android apps. One mind. Built and run on a phone.

**Local AI · Termux engineering · device intelligence · shared knowledge that learns from its own work**

Meridian turns an Android phone into an AI workstation. Core is the family's mind: one memory for all five apps, trust that only evidence raises, and the one app that always runs, opening each of the others when there is work for it. Every verified result is shared, and every model, local or online, learns from it.

**Current release: 3.0.39** · Android 11 or newer · no root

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

## New in 3.0.39

- versionCode 163 (bug-fix build; the name stays 3.0.39)
- Chat 3.0.39 fix: one Termux slot, each job read and stopped only by its caller
- Chat 3.0.39: a model starts detached from its port's start.sh, and its window shows the log live
- Chat 3.0.38: a still, empty background and shortcuts instead of the welcome
- Chat 3.0.37: search by meaning as one system, llama.cpp options merged, the Framework
- Core tests: Chat's ports now include the semantic pair (8089, 8090) declared in docs/ports.json
- Chat 3.0.36: the reranker (8089) and embedding (8090) ports. Each is a port of its own (ADR-0017): a file of its kind, only its kind's settings (no chat template, thinking or adapters), its own build, its own pod and log, and a test that reads the server's answer (a known pair must rank right; one text must become a vector). Embedding and reranker files are kept out of the chat models and offered to these ports. Both are declared in docs/ports.json (servers and organism nodes); every app is pinned to the new table
- Chat 3.0.35: Tweaks in five places, each on one screen. Ports (port tiles, the models on the phone), llama.cpp (one port at a time: Run, Build, Drivers, Presets; every other option as a fast pick), Auto-tweak (with the thread sweep), Pipeline (ladder and MoE master) and Guard (heat, resuming, a quiet phone). CPU, Memory and Phone are gone (a port's state is in its window), Search model is port 8085. Every option has one sentence or only its name, a short glowing line at its start and shows when it is saved; titles sit in an outline; the speed-test window and Fit check take the same look
- Chat 3.0.34: ports in their own windows. Tweaks opens on Ports: one card per port with its model, state, build, Load, Stop and Open; a tap opens that port's window (moves, resizes, shrinks to a chip, several at once) with the port's live llama-server log and a shell in its folder, and Model, Build, Test and State pages behind a back arrow. New port adds a port with its own role, build and log; loading on 8080 no longer stops the other ports; extra flags keep the letter n
- Chat 3.0.33: clean port builds. Presets static and not native (armv8.6-a+fp16; clang 21 crashes on SME), a pod drops every other library path, a build that is not static or does not start is not taken, and a model whose architecture the llama-server does not know is not started and says which build to use
- system: MiniCPM5-15B-A2.5B is public; only its API key must be kept
- system: reinstalling Termux, what comes back by itself and what must be kept
- system: MiniCPM5 MoE runs on 8080; static build needed (the package's shared libraries were loaded)
- system: MiniCPM5 MoE listening on 8080 (owner's run)
- system: the build flags that get past clang 21's crash on the S26
- system: MiniCPM5 MoE needs the build that knows minicpm5_moe; the working and the failing recipe from the owner's logs
- system: what goes with Termux if it is removed, and what to copy out first
- system: idea, Aurora recycles sleeping problems with a level up
- system: ideas, the mill and a second phone over Bluetooth
- system: model sizes from the owner's listing; all 14 LoRA loaded at once as an idea; ~/pack holds the 4B in parts
- system: the phone's old scripts copied into system/legacy/<node>/src (records only, nothing runs them); 4 of 14 LoRA at a time by design
- system: question about the unknown folders answered
- system: ~/pack is the model pack (4B in parts, 14 LoRA, embedding, SHA-256); keep until uploaded
- system: cleanup plan from the trace (keep, move into the repository, broken, may go); T6 matches by name and folder, ships only code
- system: ADR-0019 the city, two two-way rings around Core (proposed, from the owner's drawing)
- system: features snapshot of all five apps (web + native), ADR-0017 who sits on which endpoint, ADR-0018 sandbox circles (proposed), the core table as a Core system
- scan: the trace follows only code and configuration (history, logs, data, the repository and shared storage are reached, never followed)
- system: embedding 8089 talks to the reranker (closed relationship name)
- system: ADR-0015 embedding 8089, reranker 8090, spare endpoints off; ADR-0016 what Meridian needs ships in the repository; trace compares reached files with the repository
- system: ideas for the fix chain without seats, port on/off/add/remove, the reranker choice
- system: scan --trace and --copy (read-only chains from what runs, starts and the apps use; copies only), reranker and Honor 70 plan
- system: the old system on the phone mapped as legacy (records only), the 8084 semantic plan, scan fixes
- system: ADR-0014, model endpoints 8080 to 8084 (supersedes ADR-0006)
- system: knowledge inventory (read-only), Gaming stays, one embedding service apart from the fixer, scan evidence
- system: one scan instead of two, fast on a full phone
- system: the owner's connections report and a read-only phone scan, in the inventory node
- system: ADR-0002, 0003 and 0004 accepted by the owner
- system: decision records, lifecycle words, unknown and deprecated areas, the open questions
- system: the atlas, 8 maps generated from the manifests
- system: the real components from the source (typed ports, model endpoints, Mirror, Elevation, build pipeline)
- system: node manifest v2 (status apart from evidence, APK apart from owner, closed lists, repository paths)
- system: the Termux agent skeleton (no functions) and the ideas for later
- system: the pool keeper (75 GB pool and its 8 parcels), by hand only
- system: the BIOS POST and the Phase 0 inventory live in their nodes
- system: the 100 skeleton parts as ICM nodes, each with where it lives today
- system: the skeleton (areas, node-manifest schema, map tool), nothing connected
- chat: a MoE keeps 256 MB of prompt cache in RAM unless the owner set one
- chat: the corner marker is the port I work in, switched only by hand
- chat: the port Chat talks to, small in the top bar's corner
- ports: each port builds its own llama.cpp from its build preset, on load
- tests: Core's model table with Seat 2 as the worker and Seat 1's backup
- ports: role presets per seat (8080 cores 6-9, 8081 cores 2-5, 8082 cores 0-1)
- models: Seat 2 (8081) is the worker and Seat 1's backup
- search: Core's starter uses the search model's own pod (Chat › Tweaks › Ports › 8085) when it has one
- chat: Tweaks › Ports, each model port its own pod (own llama.cpp, own driver, live memory and page reads)
- core: the page of 3.0.31 again (menu and blocks), with the family status and the Termux windows switch
- chat: a MoE model maps its file (-lm mmap) unless the owner chose otherwise; llama.cpp 1.1.x on Android otherwise loads it all into RAM and Termux is killed
- live window: Stop ends a test and everything it started; a crash line ends it at once and says why; Auto-tweak stops with it
- manual: Smoothness in Core's Settings
- core: Settings › Smoothness measures the page on the phone for 20 s (frames, late frames, long frames and the scripts behind them, GPU, drawing size)
- core page: the hole opens the inside as its own page, the Knowledge tree with Core's learning systems as particles; closing flies back out
- deck: the Knowledge tree can open as Core's inside page (systems, open and close hooks, zoom-in entry)
- core page: names never cut, portals under the settings button, the hint inside the hole, the status dot in the header
- watch: a page can dock the status dot in its header
- core page: even frame pacing, dynamic resolution, a quiet 6-second look, cards moved only on change, Motion off draws still frames
- ports: the Sandbox runner under the Doctor node
- index: always the Meridian Sandbox, Chat installs run.sh itself and says so; project: missing languages offered for install
- shared: meridian-sandbox-run.js (the Sandbox's run.sh for every app)
- tests: twelve Tweaks sections; the background test without Core
- manual: Termux windows; themetest: Core has no background engine since the cleanup
- ports: the Watch node
- gaming, nullcloud: pin meridian-watch.js
- chat: MoE models and the Master (fit by what stays in real RAM, 50/20 GB tiers, line 1 when the Master is off); Auto-tweak places experts
- project: rules shown, loops and missing languages block Write, links can be dropped, Drop asks twice
- index: programs in Parallel's Sandbox (or a wiped, limited folder); Meridian full with the helper and judge seats and a debugger view
- chat: Tweaks › Search model (Core's embedding model: settings, Auto-tweak, On/Off); core: honours Off
- autotune: More options stage; each test's command in the live window's terminal
- parallel: steps 1-4 say what they do; a live terminal for the current case
- live: clusters from core 0 up with core numbers
- watch: touch-sized tab
- tests: watchtest
- watch: show base64-wrapped scripts readable
- watch: Termux windows switch in Core Settings; model and line status from Chat and Parallel
- watch: a window with no answer closes after 10 minutes
- watch: chain the route wrappers like mshell
- shared: meridian-watch.js (Termux windows and the family status)
- Core: one page only (no four-portal WebGL menu, no blocks page, no living background: one WebGL context instead of three); Priority moved to the Posture part; setup and playbook readers slow down when idle
- Parallel: a model line starts when background apps can move to RAM Plus (the model stays in real RAM); the reason says all three numbers
- Release RAM never ends the Meridian apps, Termux or the keyboard (no more am kill-all); Parallel's audit chain stays within the page's storage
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
- Perl and PHP packs (strict checks with warnings as errors, edge tests, Sandbox probes, one-tap install), tested on the real interpreters; contract and docs updated
- docs/NEXT.md: what is left after 3.0.20, the owner's rules, the order and the gate of each step
- Java and Kotlin, the Language Capability Contract, no size cap in Code on request, notes and architecture map for the 3.0.20 engine
- Code engine: repository map (definitions and uses with strings and comments removed, PageRank toward the focus), used for programs in parts and big programs
- Code engine: drafts ranked by mandatory tests, then strict checks, then the spec's examples as extra checks, agreement only to break a tie
- Code engine: mutation testing (one Sandbox run, killed/survived/invalid, equivalent only when proven by -O2 machine code, unreachable code left out, 80% overall and 60% per file from 5 valid mutants)
- One Fixer entry point for every caller (route trace to Core, locked tests, helper switch), Code on request through it and without a model (spec examples as tests, Core reuse only after the new tests pass), Labs results into Core, the architecture map checked in CI
- Shared: the one port-role map (MeridianAdapters.ROLES, portFor): 8080 Chat, 8081 classify/helper, 8082 format/judge, 8083 reserve
- Code on request: the Code Engine (spec, tests first, 3 drafts, strict checks with sanitizers, edge cases, 80% coverage, fuzzing), its own card again; programs in parts pass their first part
- Chat: local first, a new install starts on Local (the Termux mesh); online stays opt-in and saved choices are kept
- No Google: Chat drops the Gemini provider and Google search, NullCloud its Google button, the chip presets Tensor; Labs uses the AOSP GitHub mirrors
- Labs runner: the app-start check tries up to three times (the first start right after boot can lose to the launcher)
- Labs runner: the emulator's pid reaches the script through a file (boot runs in a subshell)
- Labs runner: create the AVD where the emulator looks (ANDROID_USER_HOME, explicit path), checked before booting
- Labs runner: the emulator starts with -no-metrics and the SDK paths set; a runner that cannot start it is BLOCKED, not FAIL
- 3.0.18 notes: no Google name
- Labs: no Google name in its text; the runner's emulator wait is bounded and explains itself
- Tests: a request still in flight when the browser closes no longer crashes the run
- Labs runner: wait for udev before using /dev/kvm (chmod when the rule lags); every result is printed in the job log
- 3.0.18: knowledge tree, runner, GKI/AVF checks, SELinux tools and the hardware layer in the notes
- Labs: the knowledge tree, our own runner (virtual phone, kernel build), GKI and AVF checks, SELinux tools, hardware layer
- 3.0.18: Labs › Build, the Android map and GitHub sources in the notes
- Labs › Build: Android parts made, repaired and built the Fixer's way; the whole phone mapped; sources from GitHub
- Android Lab: a VINTF fragment is known by its content; AIDL instances may contain a slash
- 3.0.18: notes, highlights and history
- Labs: the test engine (Test tab) and the Android Auto feed
- Parallel: one Fixer; the Generator's options are back on the Fixer page, Labs opens the Fixer when it needs a repair

The complete list is in the [3.0.39 release notes](https://github.com/kukirin-ui/meridian-releases/releases/tag/v3.0.39).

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
