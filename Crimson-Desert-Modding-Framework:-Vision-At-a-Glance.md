(updated 2026-07-07)

A foundational modding SDK/framework for Crimson Desert (Address Library + Hook + VFS +
Crash Logging), with CDr shipping alongside it as the GUI diagnostic companion that consumes
the framework's output. The framework is the platform. CDr is its consumer. This takes the model
proven by Skyrim's SKSE and Address Library ecosystem and brings it to Crimson Desert, which
has no such foundation yet.

---

## END-STATE ARCHITECTURE

```
                       ┌────────────────────────────────────────────────────┐
                       │              CDr  (Crimson Doctor)                 │
                       │                                                    │
                       │   GUI diagnostic companion. Ships WITH the SDK.    │
                       │   Consumes crash logs, runs its own verdicts +     │
                       │   save / version / setup diagnostics. Producer-    │
                       │   agnostic: it never cares who wrote the log.      │
                       └───────────────▲──────────────────────────┬─────────┘
                                       │                          │
                 symbol / address      │                          │ reads, read-only
                 data (resolves        │                          │ CrashLogV1 JSON
                 game-code frames)     │                          ▼
                                       │            ┌─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
                                       │               PRODUCER-AGNOSTIC SEAM
                                       │            │  CrashLogV1 schema JSON (+dmp) │
                                       │               cdr-crash-{stamp}.json
                                       │            │  -> crash_log_dir              │
                                       │            └─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
                                       │                          ▲
═══════════════════════════════════════╪══════════════════════════╪═══════════════════════════
               THE FRAMEWORK / SDK    (foundational modding platform)
═══════════════════════════════════════╪══════════════════════════╪═══════════════════════════
                                       │                          │ writes
                       ┌───────────────┴──────────────────────────┴──────────────────┐
                       │  CRASH LOGGING        (probe.asi's successor)               │
                       │                       in-process capture, writes CrashLogV1 │
                       ├─────────────────────────────────────────────────────────────┤
                       │  VFS                  virtual file system,                  │
                       │                       mod load / overlay                    │
                       ├─────────────────────────────────────────────────────────────┤
                       │  HOOK                 function hooking                      │
                       ├─────────────────────────────────────────────────────────────┤
                       │  ADDRESS LIBRARY      versioned exe offset ->               │
                       │                       stable ID  (THE FOUNDATION)           │
                       └─────────────────────────────────────────────────────────────┘
                           build order (bottom up): Address Lib -> Hook -> VFS
                           crash logging rides as a core component

```

---

## THE TWO SEAMS THAT MAKE THIS WORK

1. PRODUCER-AGNOSTIC LOG SEAM (down the right side)
   The framework's crash logger writes CrashLogV1 JSON. CDr reads it. That is the entire
   contract. probe.asi writes that schema today but the framework will replace it in future.
   Swapping the producer is a deployment-config change, NOT a CDr code change. CDr generates
   all its artifacts from the JSON, so it never knows or cares which producer ran.

2. SYMBOL FEEDBACK SEAM (up the left side)  <-- this is the ceiling-breaker
   Today CDr shows game-code frames only as module+offset (CrimsonDesert.exe+0x305CBC),
   because there are no CD symbols. The Address Library is exactly that missing symbol
   foundation. Once it exists, CDr feeds offsets through it and game-code frames resolve to
   stable IDs / functions = real game-object introspection. The same path Skyrim took
   (Address Library first, crash-log introspection built on top). Here, one author (me) builds
   both layers.

---

## ROADMAP PROGRESSION

```
 DONE ┌───────────────────────────────────────────────────────────────────────┐
      │ CDr v2.1.0 (shipped) + probe.asi                                      │
      │  - probe writes CrashLogV1 JSON + dmp                                 │
      │  - CDr: crash-read verdicts, save/version/setup diagnostics           │
      │  - manager awareness: detects DMM/CDUMM, reads visible evidence       │
      │  - CEILING: game-code frames capped at module+offset (no CD symbols)  │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 DONE ┌───────────────────────────────────────────────────────────────────────┐
 P1   │ ADDRESS LIBRARY                                                       │
      │  - versioned CD exe offset -> stable ID DB (excludes name-mapping)    │
      │  - real game code (.text) ~100% stably mapped across the build corpus │
      │  - the unresolved tail = Denuvo protector sections (renamed each      │
      │    build, plaintext machinery), excluded by design = not library      │
      │    targets, not a coverage gap                                        │
      │  - versioned id<->rva distribution built (.bin + JSON, incremental    │
      │    update); end-to-end consumption path verified across the corpus    │
      │  - proven on REAL patches: when the game updated (more than once in a │
      │    single day), the library rolled forward incrementally —> matched   │
      │    functions kept their IDs while their addresses shifted, new        │
      │    functions got new IDs, prior tables untouched. patch-survival      │
      │    demonstrated, not just theorized                                   │
      │  - RUNTIME-PROVEN: every mapped game-code address was checked against │
      │    the live running game and resolved to the correct function across  │
      │    the entire game-function set, with zero mismatches, even under     │
      │    the game's Denuvo runtime protection. the map holds in memory, not │
      │    only on disk                                                       │
      │  - FIRST payoff: CDr can resolve game-code frames through this map    │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 DONE ┌───────────────────────────────────────────────────────────────────────┐
 P2   │ HOOK  (built on Address Library)                                      │
      │  - stable function hooking keyed off resolved IDs                     │
      │  - engine: a from-scratch inline-hook engine built for this target,   │
      │    because off-the-shelf engines refused some of the game's function  │
      │    prologues (notably modern AVX prologues). pure-Rust core, with a   │
      │    third-party decoder used only for instruction-length decoding      │
      │  - "hook by stable ID" path working: resolve an ID to its address in  │
      │    the running build, then install the hook there                     │
      │  - live injection validated: the framework module loads into the      │
      │    running game process, reads the real (ASLR) runtime base, game     │
      │    stable —> first code running inside the live game                  │
      │  - runtime address-resolution validated in the live game: every       │
      │    resolved game-code address verified against the running process    │
      │    across the full game-function set, zero mismatches, even under     │
      │    Denuvo's runtime protection                                        │
      │  - HOOK-INSTALL (write path) LIVE-PROVEN: resolved functions were     │
      │    intercepted, held through live use, and cleanly restored in the    │
      │    running game across every relocation class the engine handles,     │
      │    under Denuvo, with clean failure when a case is unsupported (no    │
      │    game bytes touched on abort)                                       │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 NOW  ┌───────────────────────────────────────────────────────────────────────┐
 P3   │ VFS  (built on Hook)                                                  │
      │  - virtual file system: mods load / overlay without touching game     │
      │    files. real files rest outside the game folder; the game sees      │
      │    them virtually in place. game folder stays clean                   │
      │  - covers all mod kinds (data, assets, plugins) under one layer       │
      │  - designed to work alongside existing mod managers rather than       │
      │    replace them —> a shared engine they can sit on top of             │
      │  - CORE DONE: the game's runtime asset-load path is located and       │
      │    hooked live, and the first visible asset overlay has LANDED. a     │
      │    modded asset served at runtime changed what appears on screen in   │
      │    the running game, confirmed against a clean vanilla capture,       │
      │    under Denuvo, with the game folder left untouched                  │
      │  - PRECISION PROVEN: a single named asset can be replaced exactly,    │
      │    by name, without disturbing its same-size siblings, verified down  │
      │    to the byte with self-checking logs, and repeated across multiple  │
      │    targets. this also held across a real game patch (the address      │
      │    layer rolled forward and the same targets still resolved and       │
      │    replaced on the new build)                                         │
      │  - NOW: mapping which asset classes are reflected on screen at a      │
      │    given viewpoint, so a mod can aim a change where it is seen.       │
      │    broader asset-class coverage (audio, meshes, and the rest) rides   │
      │    the same intercept and follows                                     │
      │  - the framework is now a real mod-loading platform                   │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 P4   ┌───────────────────────────────────────────────────────────────────────┐
      │ CRASH LOGGING ABSORBED INTO FRAMEWORK  (probe.asi's successor)        │
      │  - framework logger writes the SAME CrashLogV1 schema                 │
      │  - probe.asi stays live until the framework logger surpasses it       │
      │  - retirement = swap the producer, CDr untouched (producer-agnostic)  │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
═══════════ SDK SURFACE (rides on top of the P1-P4 execution stack) ═══════════
              │
              ▼
 P5   ┌───────────────────────────────────────────────────────────────────────┐
      │ PUBLIC API / ABI  (the stable contract authors call)                  │
      │  - exposes P1-P4 to mods: resolve id->addr, register a hook, etc.     │
      │  - core stays in Rust; exposed through a C ABI so any language        │
      │    (C++ included) can link against it                                 │
      │  - a future symbol/type layer (the CommonLib-equivalent: names and    │
      │    struct/type definitions) can sit on top of this API later          │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 P6   ┌───────────────────────────────────────────────────────────────────────┐
      │ PLUGIN LOADER / RUNTIME                                               │
      │  - discover / load / version-check / order .asi plugins               │
      │  - conflict management across mods                                    |
      │  - the same core role as Skyrim's SKSE, but built on an existing      │
      │    universal ASI loader rather than reinvented                        │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 P7   ┌───────────────────────────────────────────────────────────────────────┐
      │ LOGGING / CONFIG STANDARD                                             │
      │  - shared log channel + config convention (ini/toml) for all mods     │
      │  - generalizes P4's crash schema into everyday runtime logging        │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 P8   ┌───────────────────────────────────────────────────────────────────────┐
      │ RUNTIME PATTERN UTILITIES                                             │
      │  - AOB/signature scan helpers for what P1 can't cover (dynamic        │
      │    addresses, runtime-resolved targets)                               │
      │  - the escape hatch on top of the stable-ID foundation                │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 END  ┌───────────────────────────────────────────────────────────────────────┐
      │ THE SDK SHIPS. CDr ships WITH it as the GUI companion.                │
      │  - one install: framework (address/hook/vfs/logging/api/loader)       │
      │  - CDr consumes framework logs AND uses the Address Library to do     │
      │    game-object introspection = CEILING BROKEN                         │
      └───────────────────────────────────────────────────────────────────────┘

```

---

## WHAT THIS UNLOCKS FOR THE CRIMSON DESERT MODDING SCENE

CDr's crash logger reads game-code frames as raw `CrimsonDesert.exe+0x305CBC`. To turn that
into an actual function it needs a map from address to stable ID, and that map IS the Address
Library. So CDr is already a consumer of this layer. It just happens to be the first one.

Today every tool that touches game code runs its own AOB/signature scan and re-fixes offsets
after every patch. Same reverse-engineering, redone by each author, every update. A shared
versioned Address Library replaces that: an author references a stable ID once, the library is
refreshed once per patch, and everything built on it keeps working.

This is the model that already carries other games' modding scenes. On Skyrim, the Address
Library is a hard requirement listed on hundreds of mod pages: a plugin compiled against one
game version keeps working after an update because it asks for an ID and the library resolves
the current address. Without it, every native plugin breaks on every patch until each author
recompiles. The shared layer is what lets one foundation hold up an entire ecosystem. Crimson
Desert has no such layer yet.

There are existing community tools that extract and repack the game's archives offline, and
they are good work. They run outside the game and rewrite files on disk, which runs into the
game's own integrity checks and a fixed-size constraint on repacked entries. This framework
sits in a different place: it overlays mod files virtually at runtime, in memory, while the
game runs, so it leaves the install untouched and rides on the patch-surviving Address Library
underneath. The location and format knowledge is shared ground for the scene. The runtime
platform on top of it is what this project adds.

What it makes possible here:
- Native `.asi` plugins that survive patches without per-author offset chasing.
- Combat, gameplay, and mechanics overhauls that hook game functions directly.
- Trainers, debug overlays, and analyzers keyed to stable IDs instead of hardcoded offsets.
- The Hook and VFS tiers on top, so authors target a shared platform instead of shipping
  their own injection plumbing.
- Crash and diagnostic introspection for any tool, through the same map CDr uses.

CDr is just the first thing standing on this. The point is the layer underneath, and that it
holds up everything else built on it.

## WHERE CDr SITS IN THE FINAL PICTURE

- Not the product. The framework/SDK is the product.
- CDr is the bundled GUI layer: it consumes crash logs (CrashLogV1) and runs diagnostics.
  CDr is essentially a partial showcase/demo of stuff that you could do with your mod/tool
  using [[my](https://www.nexusmods.com/profile/dhldls/mods)](https://www.nexusmods.com/profile/dhldls/mods) envisioned framework.
- It is producer-agnostic by design, so it survives the probe.asi -> framework-logger swap
  with zero code change.
- The Address Library is what lets CDr graduate from "module+offset" to true game-object
  introspection. The two projects are not separate roadmaps; they are one stack, and they
  meet at the symbol seam.
- Distribution shape (planned): the framework ships from a single page with modular downloads;
  one simple all-in-one for users, separate optional pieces for authors. CDr ships from its
  own page and lists the framework as a required dependency: its first real consumer.

## DISCIPLINE / VALIDATION

Every layer is proven against the live, running game. What's proven ain't theory.

- P1's address map was runtime-checked across the entire game-function set with zero
  mismatches, and held across real patches (including two in one day v1.12.xx, and again on
  the later v1.13.xx patch).
- P2's hook was live-injected, installed, held through gameplay, and cleanly restored across
  every relocation class the engine handles.
- P3's VFS interception, the runtime write path, the first visible overlay, and named
  single-asset precision replacement have all been exercised across 40+ live in-game test
  cycles (more than `two dozen` in P3 VFS alone). Each finding was re-tested against fresh
  runtime data before it was trusted.

Every framework build is independently byte-verified (SHA-256 plus disassembly) before it
touches the game. Implementer output is never taken on self-report; it is checked against the
actual binary.

## STATUS MARKERS

- Shipped: CDr v2.1.0, probe.asi (CrashLogV1 producer)
- In flight: CDUMM logical mod-list enrichment in the crash read (read-only, defensive)
- P1 Address Library: COMPLETE; statically AND at runtime. Real game code (.text) ~100%
  stably mapped across the build corpus; protector sections excluded by design; versioned
  id<->rva distribution built (.bin + JSON, incremental updates) and its end-to-end
  consumption path verified across the corpus. Proven on real game patches (including two in
  one day, and again on the later patch): the library rolled forward incrementally with IDs
  preserved across the address shift. And runtime-proven: every mapped game-code address was
  checked against the live running game and resolved to the correct function across the entire
  game-function set, with zero mismatches, even under Denuvo's runtime protection; the map
  holds in memory, not only on disk.
- P2 Hook: COMPLETE (core). A from-scratch inline-hook engine keyed off resolved IDs, built
  because off-the-shelf engines refused some of the game's function prologues. Live injection
  validated, runtime address-resolution validated in-game, and the hook-install (write path)
  is now live-proven: resolved functions intercepted, held through live use, and cleanly
  restored in the running game across every relocation class the engine handles, under Denuvo,
  with clean no-op failure on unsupported cases. Remaining items are incremental hardening, not
  blockers.
- P3 VFS: CORE DONE, precision proven, visual mapping in progress. The game's runtime
  asset-load path is located and hooked live, and the first visible asset overlay has LANDED:
  a modded asset served at runtime changed what appears on screen in the running game,
  confirmed against a clean vanilla capture, under Denuvo, with the game folder left untouched.
  Precision targeting then followed and is proven repeatedly: a single named asset is replaced
  exactly, by name, without disturbing its same-size siblings, verified down to the byte with
  self-checking logs. This held across a real game patch (the address layer rolled forward and
  the same targets still resolved and replaced on the new build). Current work is mapping which
  asset classes are reflected on screen at a given viewpoint, so a mod can aim a change where
  it will be seen. Broader asset-class coverage (audio, meshes, and the rest) rides the same
  intercept and follows.
- Next: finish the visual-class mapping, then the P5 public API can begin (P1 and P2 already
  form a minimal usable surface, and P3's core is now proven end to end).

---

## A NOTE ON SCOPE

This is independent, read-only diagnostic and modding-infrastructure work. The framework loads
mod files virtually at runtime and writes nothing to the game's own files or install folder. It
does not modify, circumvent, or redistribute game files, and all findings here are [my](https://www.nexusmods.com/profile/dhldls/mods)
own independent research (exception, shoutout to [@AerowynX](https://www.nexusmods.com/profile/AerowynX/mods) for being the data-layer oracle/RE consultant; gave me data-side advice such as known blockers/bugs/traps, provided scope tuning on P3. Consulting with AerowynX on the general direction of the VFS was the best move I could make while designing it from scratch; we discussed towards locking-in a single best direction for the CD scene; unity/stability).