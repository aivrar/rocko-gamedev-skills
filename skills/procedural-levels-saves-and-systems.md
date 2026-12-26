---
name: procedural-levels-saves-and-systems
description: "Build deterministic seeded procedural worlds with reachability guarantees, data-driven loot and economy tables, and versioned checksummed save schemas."
---

# Procedural Levels, Saves and Systems

## Define the reproducibility envelope
Persist the world seed, generator version, content-table version and per-system PRNG state. Fix both algorithm and integer semantics; a seed alone cannot reproduce a world if iteration order or generator code changes. Derive independent named streams for topology, decoration, loot and combat so adding grass does not reroll treasure. Sort candidate collections before random selection and record bounded retry counts. Keep a compact failing-seed corpus and replay it after every generator change. Floating-point physics across platforms is a separate problem from seeded generation; do not claim both from one deterministic RNG.

## Generate topology with an explicit witness
For BSP rooms, repeatedly split rectangles only when both children satisfy minimum dimensions and aspect limits. Place rooms inside leaves with a margin. Connect sibling subtrees with corridors, retaining the resulting room graph as a connectivity witness. Add selected extra edges for loops after a spanning tree guarantees basic connectivity. Carve corridor width to accommodate the actual actor radius; a connected one-cell map can still be untraversable by a wide character.

After rasterization, inflate obstacles by the player's collision radius and flood-fill from spawn over the resulting navigable cells. Require every mandatory objective and exit to appear in the visited set. For keys and locks, explore states containing location and acquired key bits; geometric connectivity alone cannot prove progression solvability. Test one-way drops, jump height and movement abilities in a traversal graph. A finite flood-fill proves reachability only for that declared discretized movement model, so perform in-engine traversal tests for slopes and physics contacts.

## Bound WFC and placement work
Wave Function Collapse maintains candidate tile domains and propagates adjacency constraints after choosing the lowest-entropy unresolved cell. Save a decision stack and reversible domain changes. On contradiction restore the previous state and try another candidate; bound the number of decisions and restarts. Use a proven fallback room layout after exhausting the budget rather than hanging a loading screen. Validate socket compatibility and rotation mappings before generation. WFC enforces local adjacency; it does not automatically enforce a globally reachable exit, so run the reachability pass afterward.

For Poisson-disc placement, use a grid cell size no greater than minimum spacing divided by square root of dimension. Sample candidates in the surrounding annulus and check neighboring cells for spacing violations. Reject points in blocked or reserved navigation zones. Cap attempts per active point and preserve deterministic active-list order. Use density masks for art direction and inspect silhouettes at gameplay camera distance. Keep decorative collision from closing the verified route.

## Tables and economic invariants
Store loot weights, item IDs, rarity and eligibility conditions in versioned data. Reject negative weights, missing references and zero-total eligible pools. Draw an integer uniformly below the total weight with an unbiased bounded RNG, then select by cumulative sums. Test observed frequencies over a large fixed sample with a declared tolerance; do not assume a tiny run should match exact percentages. Separate economy sources and sinks, cap integer currency ranges and prevent duplicate reward claims through transaction IDs. Simulate progression curves for unlucky as well as average players and report inventory constraints that invalidate nominal rewards.

## Save safely and migrate deliberately
Use an envelope containing schema_version, generator_version, sequence, payload length, payload and a checksum of canonical payload bytes. Define encoding, key order and number format before checksumming. A checksum detects accidental corruption; it is not authentication or proof against deliberate modification. Do not write account secrets into saves. Parse with bounded sizes, validate types and ranges, and reject unknown future schemas without overwriting the file.

Write a temporary save, flush it according to the platform's durability facilities, verify it can be parsed, then atomically replace the primary file where supported. Keep a known-good backup and test the real target's storage semantics; browser storage and console saves require their own commit API. Use pure sequential migrations from each supported version to the next, preserving a backup before conversion. Never silently reset a failed save to empty progress. Offer recovery with a clear error and preserve the original for diagnosis.

Exercise interrupted writes, truncated payloads, invalid checksums, missing item IDs, old schemas, full storage and retry after load failure. Compare normalized world state after save and load, not only whether JSON parses. Every failing seed or corrupted fixture should yield a reproducible diagnostic and bounded recovery rather than an infinite regeneration loop.
