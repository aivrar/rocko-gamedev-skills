---
name: gamedev-studio-coordination
description: "Coordinate design, engineering, art, audio, and QA around vertical slices, explicit asset contracts, structured playtests, and deterministic ship gates."
---

# GameDev Studio Coordination

Use this procedure when coordinating multi-discipline game production across design, engineering, art, audio, and QA.

## 1. Anchor Every Milestone on a Playable Vertical Slice
- Sequence production in four gated stages: Greybox Prototype (core loop fun with primitive shapes), Vertical Slice (one complete polished minute proving all pipelines), Content Production (repeatable level and asset scaling), and Polish Freeze (bug fixes, balance, optimization only).
- Refuse final art or voice production on any mechanic that has not survived a greybox playtest.

## 2. Publish Explicit Cross-Discipline Contracts
- Maintain a concise Asset Contract table agreed by art, audio, and engineering: metric scale (1 unit equals 1 meter), axis convention, naming pattern, triangle and texture budgets per asset tier, audio loudness target (-14 LUFS integrated), and export file format.
- Define a Single Source of Truth for gameplay tuning (JSON, CSV, or engine Data Assets) so designers iterate without editing code and engineers avoid hardcoded magic numbers.
- Keep art source files (Blender, DAW sessions) separate from runtime-ready exported assets so builds remain lean and deterministic.

## 3. Run Structured Playtest Loops
- Pair every milestone review with two checks: an automated smoke pass (boot, enter play, exercise core loop, pause, restart, verify zero errors) and a timed human playtest focusing on readability, controls, and difficulty spikes.
- Record every bug with a minimal repro recipe: build identifier, RNG seed, level name, exact steps, expected outcome, and observed outcome.
- Triage defects strictly into P0 (crash, data loss, progression blocker), P1 (broken core mechanic or severe frame drop), and P2 (visual or polish issue); block milestone sign-off on any open P0 or P1.

## 4. Guard Scope and Ship Deterministically
- Trade scope before sacrificing frame stability or input responsiveness: cut an extra enemy variant rather than shipping stutter or soft-locks.
- Freeze feature additions ahead of release, pin toolchain and export settings, and verify the clean packaged build on a fresh machine or clean runtime environment before release.
