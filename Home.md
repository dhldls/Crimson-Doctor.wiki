# Crimson Doctor (CDr)

A diagnostics and troubleshooting companion for Crimson Desert, vanilla or modded. It reads
crash logs, runs save / version / setup checks, and is aware of mod managers (CDUMM / DMM).

CDr is also the GUI face of something larger: a foundational modding SDK for Crimson Desert
(Address Library, Hook, VFS, crash logging), built bottom-up. The framework is the platform.
CDr is a tool built on that platform.

## Start here

- **[My Vision](https://github.com/dhldls/Crimson-Doctor/wiki/Crimson-Desert-Modding-Framework:-My-Vision-At-a-Glance — the full roadmap: where CDr sits, the SDK layers (Address Library -> Hook -> VFS -> logging -> API -> loader), and what a shared address foundation unlocks for the whole CD modding scene.

## What works today

- CDr v2.1.0 shipped, with probe.asi writing structured crash logs (CrashLogV1).
- Crash-read verdicts, save / version / setup diagnostics, mod-manager awareness.

## What's being built now

- The Address Library: a versioned map of Crimson Desert exe code addresses to stable IDs, so
  tools and mods stop re-scanning offsets every game patch. Real game code is essentially fully
  mapped across builds; now being packaged for distribution.

## A note on scope

This is independent, read-only diagnostic and modding-infrastructure work. It does not modify,
circumvent, or redistribute game files.