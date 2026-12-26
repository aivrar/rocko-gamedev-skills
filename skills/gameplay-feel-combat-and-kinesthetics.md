---
name: gameplay-feel-combat-and-kinesthetics
description: "Tune responsive movement, combat hitstop, trauma shake, FOV punch, telegraphed enemy AI, encounter pacing, and readable feedback loops across genres."
---

# Gameplay Feel, Combat and Kinesthetics

## Turn intent into measurable response
Begin with a movement sheet: top speed, time to top speed, stopping distance, jump height, apex time and air-control fraction. Acceleration is target speed divided by desired acceleration time. For constant braking, stopping distance is speed squared divided by twice braking acceleration. Change one parameter at a time and capture the same input sequence. Use a fixed simulation step and record input timestamps so a missed action can be distinguished from delayed animation. A responsive action can begin with a visual anticipation frame before gameplay recovery ends, but its damage window must remain explicit.

Buffer jump and attack intent around 100 to 150 ms as an initial range. Coyote time around 80 to 120 ms makes platforming forgiving; invalidate the allowance as soon as a jump is consumed. Use separate press, hold and release state. Never grant an action repeatedly just because its input remains buffered. Test taps shorter than one rendered frame through an event queue. Support remapping, deadzones, variable jump height and independent look sensitivity; distinguish stick acceleration from mouse input so sensitivity does not depend on frame rate.

## Author attacks as timed states
Define anticipation, active, recovery and cancel windows in simulation ticks. A weapon has a hit registry keyed by attack instance and target so overlapping for several ticks deals one intended strike. Sweep fast weapons from previous to current pose instead of relying solely on discrete overlap. Distinguish hurtboxes from collision bodies and interaction volumes. Generous attacks and slightly reduced player hurtboxes can improve fairness, but show debug geometry and check edge cases with both small and large enemies.

Start light hitstop at two simulation ticks and heavy impact at three or four at 60 Hz, then tune by weapon. Keep stop expiry, UI and accessibility controls on a clock that continues during stop. Decide whether the attacker, victim, projectiles and world freeze together; multiplayer cannot pause its shared authoritative simulation for one local hit. Apply local presentation holds instead, while retaining correct remote timing. Limit stacked hitstop so a crowd hit cannot stall the game for a second. Deliver impact sound once on a confirmed hit, with a cancellable predictive cue only if the design tolerates corrections.

## Layer feedback with explicit bounds
Use trauma in the range zero to one and shake amplitude proportional to trauma squared; decay trauma by a fixed amount per second. Drive axes with seeded smooth noise and keep it in a presentation-only random stream. Bound rotation and translation independently, account for camera collision and restore the exact baseline after the effect. A reduced-motion setting sets amplitude to zero without removing hit flashes or sound. FOV punch can begin around 2 to 4 degrees and settle within 120 ms, but provide a zero-punch option and avoid oscillations during repeated fire. Squash and stretch should affect a visual child, never the physical collision volume; preserve an intentional volume approximation rather than shrinking a character into an unreadable speck.

## Make AI fair before making it complex
Give each dangerous move a windup, directional tell, active window and recovery opportunity. A starting heavy windup of 400 ms is a hypothesis to test against view distance, animation speed and input latency. Lock or limit aim tracking late in the windup so dodging is possible. Convey attack identity through silhouette and sound as well as color. Never rely only on red versus green. Coordinate enemies with attack tokens to limit simultaneous unavoidable strikes; reserve space around the player and prevent off-camera attackers from delivering untelegraphed damage. Log state transitions and target changes to diagnose apparently unfair hits.

## Pace encounters and evaluate outcomes
Construct encounters as setup, escalation, peak and release rather than constant maximum pressure. Track concurrent threats, cover access, healing opportunities and enemy arrival directions. Seed spawn schedules so a difficult run can be replayed. Compare time-to-first-threat, damage received before learning a tell, action success rate and deaths caused by camera occlusion. Use novices and experienced players separately: averaging their results hides onboarding failures. In racing, measure steering response and recovery; in tactics, measure command acknowledgement and readable consequence; in platforming, measure jump acceptance at ledge boundaries. Genre changes feedback priorities, not the need for measurable intent and result.

Verify identical travel and attack windows at 30, 60 and 144 rendering rates, pause during recovery, restart during shake, and focus loss while holding attack. Preserve replay seed and build ID with findings. A dramatic video is useful art evidence but does not establish fair hit detection or stable control latency.
