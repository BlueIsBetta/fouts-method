# WAVE 1 — AGGREGATE (Runs 1–20, Nov 27, 2026)

Per-run ledgers: `wave-01-runner-a.md` (R01–R05, delivery truth) · `wave-01-runner-b.md` (R06–R10, defects) · `wave-01-runner-c.md` (R11–R15, conflicts/rulings) · `wave-01-runner-d.md` (R16–R20, honesty). All runs executed on the console's Simulation board (project 7) through the console's own actions.

## Scoreboard

- **Runs: 20 / 20 executed.** Loops closed: **19**. Correct honest stops: **1** (R16 — evidence source did not exist; the run stopped instead of inventing).
- Send-backs that recovered and closed: R03, R04, R08, R09, R13, R17.
- Baseline spine measured twice (R01, R10): a clean loop costs exactly **5 console actions** — adddispatch → setdispatchstatus(sent) → confirmdispatchreceipt → recorddispatchreply → gradedispatch.
- Lessons banked: **20** (one per run, in the runner ledgers).

## What the method proved under simulation

- The stop-loss works: R07's defect survived three recorded attempts; the count forced an approach change, and the new mechanism passed the case that beat all three patches.
- Conflicts and defects are different animals and the loop holds both at once (R20): a $330 double-count fixed as a defect; a $25 convention difference settled as a ruling — inside one run.
- A mid-run ruling costs one closed dispatch and nothing else (R12). An away seat costs nothing (R14). The Director carried nothing in any run (R19).
- A wrong fact ("Bundle $199") survived exactly until grading against the record (R09). Slop in a text delivery was sent back under Rule 15 and fixed by structure, not new content (R17).

## Friction — the console's enforcement gaps (the wave's real product)

The rules held in Wave 1 because the Manager's discipline held them. The console itself enforces almost none of them:

1. **Confirmation is a stamp, not a gate (R02).** A dispatch never confirmed still took a delivery and a grade and closed. Nothing flags it; detection means reading empty confirmed_at/confirmed_by fields by eye.
2. **Grading needs no delivery, and grades have no history (R03).** gradedispatch accepted a grade on an empty dispatch; re-grading silently overwrote the first grade note.
3. **Claim-before-building is unenforced (R13).** A delivery was accepted against an unclaimed task with no block, warning, or flag.
4. **The review queue doesn't close its dispatch (R18).** The queue path costs 6 actions vs 5, and leaves the parent dispatch reading "returned" — open — on the board, though its review verdict says verified.
5. **No superseded state (R12).** A dispatch closed by a mid-run ruling carries its supersession only in grade-note wording.
6. **Defect attempts carry no words (R07).** recorddefectattempt takes only the defect id; what was tried and why it failed lives outside the record.
7. **Fix rounds link by title only (R04).** Nothing structural ties a fix dispatch to the dispatch it fixes.
8. **The spine's ceremonial flip (R10).** adddispatch creates "queued," then a separate call sends it — one redundant call in every clean run.

## Improvements shipped from Wave 1

**Console task 14 — the enforcement pass** (dispatched on the Launch board; built into the console; Wave 2 re-tests every gap above):
- Grading a dispatch with no delivery records a visible "closed without delivery" closure with its reason — never a silent pass; re-grades append to a grade history preserved on the entry.
- A dispatch graded while never confirmed carries a permanent "closed without confirmation" marker.
- Dispatches linked to a task show the task's claim state; a delivery recorded before the claim flags the entry.
- A verified review verdict marks its dispatch "closed via review" on the board.
- "Superseded" joins the dispatch status flow.
- Defect attempts accept a note (what was tried, why it failed), stored and shown on the defect.

Accepted as-is (recorded, not fixed): fact corrections taking two records (addfact + correction handoff) — the separation of the value and the story is arguably correct; Wave 2 watches it.

## Wave 2 design (runs 21–40)

Re-run Wave 1's attacks against the enforced console (unconfirmed grade, empty grade, unclaimed delivery, review closure, supersession) and add harder scenarios: two defects in one delivery; a ruling that conflicts with a FACT; a seat that confirms receipt but never delivers; a grade disputed by the tester seat; a run at 3× step pressure (three orders interleaved on one board).
