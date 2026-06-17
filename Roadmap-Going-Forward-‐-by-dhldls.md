# Crimson Desert Modding Infrastructure: Roadmap (2026-06-11 기준)

## Vision in one line
A foundational modding SDK/framework for Crimson Desert (Address Library + Hook + VFS +
Crash Logging), with CDr shipping alongside it as the GUI diagnostic companion that consumes
the framework's output. The framework is the platform. CDr is its face.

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
              │  (current in-flight: CDUMM logical mod-list enrichment in crash read)
              ▼
 NOW  ┌───────────────────────────────────────────────────────────────────────┐
 P1   │ ADDRESS LIBRARY                                                       │
      │  - versioned CD exe offset -> stable ID DB (excludes name-mapping)    │
      │  - Denuvo virtualizes only hot-path (~1%); ~99% plaintext = mappable  │
      │  - FIRST payoff: CDr can begin resolving game-code frames             │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 P2   ┌───────────────────────────────────────────────────────────────────────┐
      │ HOOK  (built on Address Library)                                      │
      │  - stable function hooking keyed off resolved IDs                     │
      └───────────────────────────────────────────────────────────────────────┘
              │
              ▼
 P3   ┌───────────────────────────────────────────────────────────────────────┐
      │ VFS  (built on Hook)                                                  │
      │  - virtual file system: mod load / overlay without touching game files│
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
 END  ┌───────────────────────────────────────────────────────────────────────┐
      │ THE SDK SHIPS. CDr ships WITH it as the GUI companion.                │
      │  - one install: framework (address/hook/vfs/logging) + CDr GUI        │
      │  - CDr consumes framework logs AND uses the Address Library to do     │
      │    game-object introspection = CEILING BROKEN                         │
      │  - CDr is complementary, not standalone: the diagnostic face of a     │
      │    full modding platform                                              │
      └───────────────────────────────────────────────────────────────────────┘

```

---

## WHERE CDr SITS IN THE FINAL PICTURE

- Not the product. The framework/SDK is the product.
- CDr is the bundled GUI layer: it consumes crash logs (CrashLogV1) and runs diagnostics
  (crash verdicts, save recovery, game-update audit, setup snapshot, manager evidence).
- It is producer-agnostic by design, so it survives the probe.asi -> framework-logger swap
  with zero code change.
- The Address Library is what lets CDr graduate from "module+offset" to true game-object
  introspection. The two projects are not separate roadmaps; they are one stack, and they
  meet at the symbol seam.

## STATUS MARKERS
- Shipped: CDr v2.1.0, probe.asi (CrashLogV1 producer)
- In flight: CDUMM logical mod-list enrichment in the crash read (read-only, defensive)
- Next: DMM track (read DMM-user environment state), then framework P1 onward
- Address Library already scoped & WiP