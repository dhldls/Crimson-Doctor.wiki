(updated 2026-06-19)

# Crimson Desert Modding Framework: My Vision At A Glance

A foundational modding SDK/framework for Crimson Desert (Address Library + Hook + VFS +
Crash Logging), with CDr shipping alongside it as the GUI diagnostic companion that consumes
the framework's output. The framework is the platform. CDr is its face; a demo of how this
framework could be used to make tools/plugins/mods for Crimson Desert. This takes the model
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
   contract. probe.asi writes that schema today; the framework logger writes it tomorrow.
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

<!--
  Suggested wiki page title: "Crimson Desert Modding Framework: Roadmap"
  (renamed from "...Modding Infrastructure: Roadmap" — "Infrastructure" was vague;
   "Framework" matches the identity now locked in.)
-->

(updated 2026-06-20)

# My Vision At A Glance

A foundational modding SDK/framework for Crimson Desert (Address Library + Hook + VFS +
Crash Logging), with CDr shipping alongside it as the GUI diagnostic companion that consumes
the framework's output. The framework is the platform. CDr is its face. This takes the model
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
   contract. probe.asi writes that schema today; the framework logger writes it tomorrow.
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
      │  - manager awareness: detects CDUMM/DMM, reads visible evidence       │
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
      │  - proven on a REAL patch: when the game updated, the library rolled   │
      │    forward incrementally — matched functions kept their IDs while      │
      │    their addresses shifted, new functions got new IDs, prior tables    │
      │    untouched. patch-survival demonstrated, not just theorized          │
      │  - FIRST payoff: CDr can resolve game-code frames through this map    │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 NOW  ┌───────────────────────────────────────────────────────────────────────┐
 P2   │ HOOK  (built on Address Library)                                      │
      │  - stable function hooking keyed off resolved IDs                     │
      │  - engine: integrates a vetted inline-hook library (not reinvented)   │
      │  - "hook by stable ID" path working: resolve an ID to its address in  │
      │    the running build, then install the hook there                     │
      │  - live injection validated: the framework module loads into the      │
      │    running game process, reads the real (ASLR) runtime base, game     │
      │    stable — first code running inside the live game                   │
      │  - remaining: runtime address-resolution + hook validation in-game    │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 P3   ┌───────────────────────────────────────────────────────────────────────┐
      │ VFS  (built on Hook)                                                  │
      │  - virtual file system: mods load / overlay without touching game     │
      │    files. real files rest outside the game folder; the game sees      │
      │    them virtually in place. game folder stays clean                   │
      │  - covers all mod kinds (data, assets, plugins) under one layer       │
      │  - designed to work alongside existing mod managers rather than       │
      │    replace them — a shared engine they can sit on top of              │
      │  - the framework becomes a real mod-loading platform                  │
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
      │  - can start right after P2 (P1+P2 already make a minimal API);       │
      │    grows as each layer lands. a living layer, not a final one         │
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
      │  - one install: framework (address/hook/vfs/logging/api/loader) + CDr │
      │  - CDr consumes framework logs AND uses the Address Library to do     │
      │    game-object introspection = CEILING BROKEN                         │
      │  - CDr is complementary, not standalone: the diagnostic face of a     │
      │    full modding platform                                              │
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
  using my envisioned framework.
- It is producer-agnostic by design, so it survives the probe.asi -> framework-logger swap
  with zero code change.
- The Address Library is what lets CDr graduate from "module+offset" to true game-object
  introspection. The two projects are not separate roadmaps; they are one stack, and they
  meet at the symbol seam.
- Distribution shape (planned): the framework ships from a single page with modular downloads
  — one simple all-in-one for users, separate optional pieces for authors. CDr ships from its
  own page and lists the framework as a required dependency: its first real consumer.

## STATUS MARKERS

- Shipped: CDr v2.1.0, probe.asi (CrashLogV1 producer)
- In flight: CDUMM logical mod-list enrichment in the crash read (read-only, defensive)
- P1 Address Library: COMPLETE. Real game code (.text) ~100% stably mapped across the build
  corpus; protector sections excluded by design; versioned id<->rva distribution built
  (.bin + JSON, incremental updates) and its end-to-end consumption path verified across
  the corpus. Proven on a real game patch: the library rolled forward incrementally with
  IDs preserved across the address shift (patch-survival demonstrated).
- P2 Hook: IN PROGRESS. Inline-hook engine integrated; "hook by stable ID" working
  (resolve an ID to its current-build address, then install the hook there). Live injection
  into the running game validated (module loads, reads the real runtime base, game stable).
  Remaining: runtime address-resolution and hook validation in-game.
- Next: complete P2 live validation, then P5 public API can begin (P1+P2 already form a
  minimal usable surface).