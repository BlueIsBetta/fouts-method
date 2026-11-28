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

## Later that night — publication, and the Grok correction

**Published (Director's order, ~11:00 PM).** The sales page, wizard, and proof pack went live at their existing URLs carrying two more of the Director's rulings: the byline **"The Fouts Method by Billy Wayne Chesser Fouts"** ("sold under my name so I have legal right to sell this product") and the bundle repriced to **$108** — his arithmetic: the parts added, $29 + $79, stated as "$5 + $10 = $15." Stripe executed the same evening (new $108 price and link; the $199 link deactivated). Everest's publication retest passed across the board: Stripe amounts exact, byline present on all three pages, wizard dates local, proof pack re-verified at 50 claims — 45 verified, 5 unverifiable, **0 wrong**.

**The Grok correction (Director, ~11:08 PM).** "Take out the Grok rule — he's a tool you and Everest use, not a worker." The design-first gate adopted after Bouncing World was removed the same night it was created: Grok's free-tier limit had cut in at 10:35 PM and his design specs never arrived, and the line had idled behind a tool. What the record shows instead: the Build Crew carried the design itself — the playable Shop (gold money accent, story-card ledger, verdict panel) on a byte-identical proven engine, and Bouncing World v2 (shaded spheres, pre-rendered stage, custom controls) on a byte-identical physics core. Grok's one delivery of the night, his calculator design review, was used the way a tool's output should be: four named token fixes, applied by the Crew as a polish round — diff-proven to exactly four CSS lines, script byte-identical, 13/13 checks green (CALCULATOR-V2-2026-11-27.html).

**The console improved itself.** Task 12 rebuilt the console's Dispatch Center as the team chat window the Director ordered — dispatches as conversation under each seat's avatar — built to the tool's earlier graded spec and verified against the live board. Task 13 (delivery confirmation, born from the night's lost-window failure) is next.

**The conversation became an exhibit.** At 11:04 PM the Director authorized the conversation itself as proof. The exhibit (CONVERSATION-AS-PROOF-2026-11-27.md) was pushed to GitHub (commit c32c21d), then checked by Everest, who flagged four items: two were corrected (a quote's gloss; a rule's status), one is a record-scope difference now sourced openly, and one — whose test mis-flagged the Shop engine — is carried in the exhibit as an open flag with the evidence on both sides. The checking is part of the exhibit.

**Standing order (~11:02 PM).** All development from here runs through the Director's Console under the Fouts Method, documented along the way, each run harder or better than the last.

**Independent verdicts (~11:18 PM).** Everest tested both filed copies: Bouncing World v2 **PASS 5/5** (32 assertions; core byte-identical by SHA; numbers match v1 on every row) and the playable Shop **PASS** (58 assertions; engine byte-identical; full 30-day playthrough through the surface; clamp honored; verdict $5,300/+$4,800 matching the engine; seed-42 replay exact). **Rung 5 is complete — both grades, both seats.** The only open item on either build is the Director's look verdict on his phone; defect 12 closes on his word.

## Still in flight

- The Director's look verdicts on the Shop and Bouncing World v2 (defect 12 closes on his word); console task 13 (delivery confirmation); Gemini's test drafts (Tasks G3–G4) and AppSumo audit (G1) in his Drive inbox; the corrected exhibit's and this log's follow-up GitHub push.

**Calculator retired (Director, ~11:29 PM).** "Drop the calculator." Rung 1 is closed and out of the active program: no further rounds, and the pending independent spot-check of the polish diff is cancelled. The build, its tests, and this log's record of them stay in the archive as the proof the rung happened — dropping the work, not the record.

*The ladder continues: rung 2 (calculator with a memory), rung 3 (task board), rung 5 (the shop — a 30-day business simulation), rung 6 (the team, simulated). Each rung harder than the last, each built with the tools the earlier rungs proved.*
