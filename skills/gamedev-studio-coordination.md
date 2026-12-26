---
name: gamedev-studio-coordination
description: "Coordinate design, engineering, art, audio, and QA around vertical slices, explicit asset contracts, structured playtests, and deterministic ship gates."
---

# GameDev Studio Coordination

## Gate production around playable evidence
Begin with a greybox that proves the core decision and response loop using temporary assets. Advance to a vertical slice containing one complete polished minute: onboarding, player action, enemy or challenge response, audio, UI, failure and retry. Content production starts only after the slice demonstrates repeatable asset import and acceptable performance. Freeze features before final polish and reserve time for target-device fixes. A beautiful room with no failure or restart path is not a complete vertical slice.

Assign one accountable owner to each deliverable and name the consumer who accepts it. A milestone record contains build ID, target platform, success criteria, observed result and unresolved blockers. Distinguish an estimate from a measured receipt. Do not report an export, playtest or approval as complete merely because a checklist contains its name. When work is split across disciplines, establish integration points before parallel content creation and reserve capacity for conflicts rather than assuming all deliveries fit automatically.

## Make contracts concrete
Agree on scale, up axis, forward axis, origin, pivots, collision ownership and attachment sockets. Specify mesh triangle tiers, material slot limits, texture dimensions, color-space tags, compression, animation sample rate and root-motion policy. Define naming and stable asset IDs without embedding machine-local paths. Audio contracts include sample rate, channel layout, looping requirements, bus routing, license provenance and a measured loudness reference such as -14 LUFS for agreed deliveries. Source art and DAW sessions remain distinct from runtime exports so a build never imports an editor project accidentally.

A contract needs an executable acceptance fixture: import a representative character, prop, environment module and looped effect into a target build. Check pivots and bounds visually, confirm collision scale and inspect memory cost. Reject an asset with a missing dependency before it enters a level. Version contract changes and identify affected consumers; a new skeleton or renamed socket is a migration task, not an informal message. Keep gameplay tuning in a validated data source, with design ownership and engineering checks for ranges and references.

## Use playtests to answer a question
Before each session choose one uncertainty such as first-jump discovery, enemy tell readability or recovery after death. Provide a consistent build and avoid coaching through the first attempt. Record action success, time to comprehension, failure locations and direct observations separately from interpretations. A player saying controls feel slow is evidence of perception; input timestamp and animation capture establish where delay occurs. Test varied experience levels and accessibility settings. Store only the participant data needed for analysis and obtain appropriate consent before recording.

Pair human sessions with automated smoke coverage for boot, enter play, movement, primary interaction, pause, death, restart and quit. Every defect should include build identifier, target device, seed, minimal steps, expected behavior and actual behavior. Attach a trace or screenshot when it materially supports the finding. Classify P0 as crash, data loss or progression blocker; P1 as broken core behavior or severe frame instability; P2 as a bounded presentation issue. Require owner and disposition for each blocker; do not lower severity simply to make a milestone green.

## Integrate with measurable budgets
Publish a budget sheet for frame time, resident memory, draw submission, texture residency, loading latency and audio voices on representative minimum hardware. A 60 FPS target starts with 16.67 ms, but allocate headroom for overlapping systems and compare p95 and p99 rather than averages alone. Run fixed-view visual checks with stable seeds and pinned exposure; review tolerance changes rather than regenerating baselines blindly. Keep a canonical worst-case encounter and a cold-load traversal for consistent performance comparisons. Every high-cost feature needs a fallback quality tier and a measured exit condition.

## Release and recovery gates
Feature freeze admits bug fixes and essential optimization; scope trades require recording what is deferred and who consumes the change. Prefer cutting optional content to weakening save integrity or core responsiveness. Pin toolchain, imports, export presets and content versions. Build from a clean environment, test outside editors and verify case-sensitive dependencies, offline behavior, controller input and supported display sizes. Reproducible configuration does not imply identical signed binaries on every platform; document nondeterministic fields and compare meaningful content artifacts.

Release evidence includes actual smoke results, open defect disposition, performance capture, save migration checks, licensed asset inventory and recovery behavior for failed loads. Stage rollout and rollback procedures according to the product's deployment model, without assuming publishing authority from this skill. Keep the previous known-good build and saves recoverable. End the milestone with exact shipped scope, rejected approaches and remaining risks so the next owner can act without reconstructing the conversation.
