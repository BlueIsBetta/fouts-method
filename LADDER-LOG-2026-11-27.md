# The Ladder — Run Log, November 27, 2026

Documentation of the Fouts Method in production: a Director giving plain orders, his Muse agents building real software through the Director's Console, Grok and Gemini used as tools, and an independent tester on a second account grading what the team ships. Every number below comes from a test that was actually run; every verdict is on the record.

## The method, in the Director's words

> "You work for me. I gave control of Everest [to you]. And you both can use Grok and Gemini as tools. You, Jewel (Muse agent), get orders from me and say what I don't know how to say to Everest to build a working software dev architecture and team. My permission to use Everest (other Muse agent). That's the method."

And: "The method is the console." The console is not a board about the method — running it is doing the method.

## Rung 1 — Calculator

**Director's order:** "Run it — build a calculator with it." Corrected the same evening: "I want to use the Director's Console and the team we've built to build the calculator app — not Everest build it."

**Run:** The Manager translated the order into a build brief recorded on the console board (Dispatch 21). The Build Crew built a standard calculator as a single self-contained HTML file — digits, + − × ÷, decimal, equals, Clear, backspace, percent, sign toggle; chained operations; divide-by-zero shows Error and Clear recovers; keyboard input; phone-first, dark console styling. Filed to Drive as CALCULATOR-2026-11-27.html before grading.

**Results:**
- Manager grade: PASS — 7/7 acceptance checks run against the shipped file's own code (2+3=5 · 12.5×4=50 · 7÷0 → Error, C recovers, then 2+2=4 · 2+3+4=9 · backspace · 50% → 0.5 · sign toggle), plus 0.1+0.2=0.3.
- Independent test (Everest, second account): 7/7 PASS, filed as HANDOFF-2026-11-27-calculator-test-verdict.md.
- Third verification (router, re-running the filed file): 12/12 assertions pass.

Everest had begun building his own calculator when the original brief reached him; on the Director's correction he stopped his build immediately and took his standing seat — independent tester.

## Rung 4 — Bouncing World

**Director's order:** "Build something harder with the Fouts method in the console to prove it's learning and working." (Rungs 2–3 remain queued; the Director jumped the ladder to a true simulation.)

**Run:** A physics simulation in one self-contained HTML file (Dispatch 24): balls fall and bounce in a box, colliding with walls and each other; live gravity (0–2×) and bounce (0.1–0.99) sliders; Add Ball, Pause, Reset; ball-count and FPS readouts. Physics is a pure testable core, substepped so nothing tunnels. Filed to Drive as BOUNCING-WORLD-2026-11-27.html before grading.

**Results (Manager grade: PASS, measured against the shipped file's core):**
- Gravity: a ball dropped from rest for 0.5 s reaches 465.0 px/s at 1× and 930.0 px/s at 2× — exactly double; distance 120.6 px vs 241.2 px.
- Containment: 50 balls with collisions, 60 simulated seconds (3,600 steps) — 0 violations, maximum excursion beyond the walls 0.000 px.
- Bounce: impact at 300 px/s rebounds at −269.8 px/s with restitution 0.9 vs −88.7 px/s at 0.3.
- Spawn: ball count goes 1 → 50 exactly. Pause: positions and velocities bit-identical after 120 steps.
- Performance: 0.072 ms of physics per frame step at 50 balls — roughly 200× headroom.

**Director's verdict, on his own phone:** "The bouncing world worked great but looked terrible visually. We have to stop producing basic UI and integrate some design skills."

**What changed because of it (the learning, on the record):** design now comes FIRST in the pipeline. No build starts without Grok's design spec; the Build Crew builds to that spec; Grok grades the built surface against his own spec before the Manager grades function. A working build with a basic look is a failed build. Bouncing World v2's visual redesign was dispatched to Grok the same evening (Dispatch 25); the physics core is untouched.

## What else the record shows tonight

- **A delivery failure, caught and confessed:** the Manager's browser channel to the second agent broke mid-queue; six messages silently never arrived, and a run was reported live that had not landed. The Director named it an edge case the console itself must fix: a dispatch is not sent until the seat confirms receipt; unconfirmed deliveries surface as blockers; the queue persists and re-sends. Logged as a console defect and a build task.
- **Independent verification works:** Everest's claim-by-claim audit of the public proof pack found 47 of 52 claims verified, 4 unverifiable, 1 wrong — the wrong and soft claims were fixed in the build before publication.
- **All three Stripe checkouts verified live** ($29 / $79 / $199), each naming all sixteen rules; the GitHub README corrected to sixteen rules (commit 30a1b47) after the wizard file replacement (commit e2b95ef).

## Independent verdicts (Everest, second account — all received Nov 27)

- **Calculator: PASS, 7/7** (21 assertions, run both by simulated clicks and keyboard) — HANDOFF-2026-11-27-calculator-test-verdict.md.
- **Bouncing World: PASS, 5/5** (32 assertions; gravity exactly 2× the speed at 2×, 0 containment violations including stress settings, pause exact) — HANDOFF-2026-11-27-bouncing-world-test-verdict.md.
- **The Shop engine: PASS, 6/6** (32 assertions; five pricing plans reconciled to the cent — $5,300 / −$100 / $486 / $10,550 / $2,300; a 10,000-unit buy request with $500 cash clamps to exactly 125 units) — HANDOFF-2026-11-27-shop-engine-test-verdict.md.

Each independent PASS agrees with the Manager's grade. (Correction note: the first push of this log listed the Bouncing World verdict as still in flight; it had in fact been filed minutes before the log was written. Everest flagged the stale line; this section replaces it.)

## Still in flight

- Grok's v2 design spec for Bouncing World and his design spec for The Shop; Gemini's edge-case test drafts (Tasks G2–G4); the playable Shop build on Grok's design; the sales page, proof pack, and wizard publish on the Director's word, with Everest's retest to follow.

*The ladder continues: rung 2 (calculator with a memory), rung 3 (task board), rung 5 (the shop — a 30-day business simulation), rung 6 (the team, simulated). Each rung harder than the last, each built with the tools the earlier rungs proved.*
