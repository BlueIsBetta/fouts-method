# The Simulation Ladder — Director's order, Nov 27, 2026

The Director's words: the calculator run "is only for documentation. I want more detailed, intricate simulation, building harder and harder applications — using the tools we've built."

Every rung runs the same way, through our own tools:
- The Director gives one plain order.
- The Manager (Jewel) translates it into a build brief and records it as a dispatch on the console board.
- Everest builds it. Grok designs the look, Gemini drafts test cases — as tools, when useful.
- The source is filed to Drive. The Manager grades against written tests.
- The whole run is documented: order → translation → build → tests → grade.

## Rung 1 — Calculator (RUNNING)
A normal calculator. Phone-first, dark, big buttons. Divide by zero says Error, never breaks.
Grade tests: 2+3=5 · 12.5×4=50 · 7÷0 → Error, C recovers · 2+3+4=9 · backspace · 50% → 0.5 · sign toggle.

## Rung 2 — Calculator with a memory
The same calculator, grown up: a history tape of every calculation, memory keys (M+, M−, MR, MC), and results that stay saved when the page closes.
Grade tests: history records each result in order · memory survives a reload · clearing history works · rung-1 tests still pass.

## Rung 3 — Task board
A working board like the console's own: add tasks, give them owners, move them from queued to done, and everything stays saved.
Grade tests: add/edit/complete persist across reload · counts are true · nothing from another test project leaks in.

## Rung 4 — Bouncing world (first true simulation)
A physics simulation: balls fall and bounce under gravity. Sliders for gravity and bounce; a button adds balls; balls collide with walls and each other.
Grade tests: gravity slider visibly changes fall speed · balls never leave the box · adding balls works at 1 and at 50 · it runs smooth on a phone.

## Rung 5 — The shop (intricate simulation)
Run a tiny shop for 30 days. Buy stock, set prices, customers come or stay away depending on price and stock, money rises or falls. Day 30 gives a verdict: profit or loss, and why.
Grade tests: a full 30-day run completes · the money math is exact at every step · prices change customer flow in the stated direction · the day-30 report matches the ledger.

## Rung 6 — The team, simulated
A simulation of the dev team itself: orders arrive, the manager queues them, builders work at set speeds, queues back up or clear. The Director changes one rule — a speed, a queue limit — and watches the team speed up or jam.
Grade tests: the simulation's numbers match a hand-checked run · changing one rule changes the outcome in the stated direction · it never invents work that wasn't ordered.

## The point
Each rung is harder than the last, and each one is built with the tools the last rungs proved. The documentation is the product's evidence: a director who gives plain orders, a team that builds real software, and a record that shows every step.
