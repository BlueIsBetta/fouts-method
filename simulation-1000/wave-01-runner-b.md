# Wave 1 — Runner B ledger (defects and stop-loss)

Program: 1,000-run simulation of the Fouts Method through the Director's Console.
Board: console project 7, "Simulation — 1000 Runs." Seats: Sim Manager 18, Sim Builder 19, Sim Tester 20.
Runner B runs: R06–R10. Date: 2026-11-27.

---
## R06 — Defect found and fixed (Sim Builder)

- Scenario: Build a run-counter widget; the delivered label logic fails at exactly one input (count 1 renders "1 runs completed").
- Rules exercised: check-on-completion (the defect was visible in the delivery's own evidence); one change per build (fix dispatch carried the label change only); defect log + fix-round flow.
- IDs: dispatch 36 (original), defect 13, dispatch 41 (fix, SIM W1-R06b).
- Outcome: Loop closed. Fix verified against re-stated evidence (0/1/1,000 all render correctly); defect 13 set resolved; original dispatch graded pass with the grade note tying it to defect 13's resolution.
- Friction: none.
- Lesson: A delivery that states its own evidence grades itself — the defect was caught without opening the file, because the evidence standard forced the failing case into the reply.

---
## R07 — Stop-loss: defect survives three attempts, approach changes (Sim Builder)

- Scenario: Session timer loses elapsed time on reload. Three fixes inside the same approach family all fail; the stop-loss fires and a different mechanism succeeds.
- Rules exercised: stop-loss of 3 (attempts recorded on the defect; at three, the approach must change, not the parameters); one FACTS-style record — attempts counted on the defect itself; check-on-completion (defect visible in the delivery's own evidence).
- IDs: dispatch 44 (original), defect 14, dispatch 48 (approach change, SIM W1-R07b).
- The three failed attempts (all variations of "store elapsed time at a better moment"): (1) persist start timestamp at start — pause/resume state not persisted, resumed timer overcounts; (2) persist elapsed every second — a browser kill between ticks loses time and a frozen tab stops the writer; (3) persist on visibilitychange/beforeunload — mobile browsers kill tabs without reliably firing either event.
- Outcome: Loop closed. After attempt 3, defect 14 set to approach_changed; dispatch 48 rebuilt the timer to derive elapsed from an append-only wall-clock segment log (elapsed never stored) and passed all three persistence cases, including the no-unload-event kill. Defect 14 remains at approach_changed as the terminal record of the stop-loss firing; both dispatches graded pass, the original's grade note tying it to the resolution.
- Friction: recorddefectattempt accepts only the defect id — there is no field for what the attempt was or why it failed. The three attempt descriptions exist only in this ledger, not on the defect record itself; a reader of the board sees a count of 3 with no content. (Also: setdefectstatus forces one terminal label — a defect closed by an approach change cannot also show "resolved"; approach_changed was kept as the more informative record.)
- Lesson: The stop-loss rule works when the attempts are counted somewhere the count can't be argued with — three recorded failures turned "try once more" into a different mechanism, and the different mechanism passed the case that beat all three patches.

---
## R08 — Scope violation: two changes in one build (Sim Builder)

- Scenario: Order for a single change (a wave-progress bar); the delivery bundles a second, unrequested change (board-wide accent color) in the same build.
- Rules exercised: one change per build — the bundled delivery was sent back ungraded on its merits, because a two-change build can't be attributed if it breaks; the resubmission carried exactly one change and passed.
- IDs: dispatch 52 (sent back, verdict "fail"), dispatch 55 (resubmission, SIM W1-R08b, pass).
- Outcome: Loop closed on the second dispatch. The rejected color change was confirmed absent from the resubmission; the bar renders "20 / 1,000 runs".
- Friction: none — gradedispatch accepts verdict "fail" as the sent-back form, and the grade note carries the reason on the record.
- Lesson: The sent-back grade is the scope rule's teeth: the first build may have been fine work, but bundled work is ungradeable work, and the resubmission took less effort than the argument would have.

---
## R09 — Wrong fact caught at grading (Sim Builder)

- Scenario: A one-line price summary is delivered with one wrong number — the bundle stated as $199, the deactivated price, instead of $108.
- Rules exercised: check-on-completion (the delivery was required verbatim precisely so it could be verified word by word); one FACTS block (the correction was written into the board's FACTS so later runs inherit the right number, not the wrong one); rulings bind (the $108 figure is the Director's Nov 27 ruling, and it overrode the seat's stale figure without negotiation).
- IDs: dispatch 58 (sent back, verdict "fail"), fact 20 ("Price fact (sim)"), handoff 12 (correction, "Run 9 wrong fact"), dispatch 61 (corrected resubmission, pass).
- Outcome: Loop closed. The wrong fact was caught at grading, corrected on the record in two places (FACTS block + correction handoff), and the resubmission — which checked itself against the corrected FACTS block — passed word by word.
- Friction: none in the flow. Noted for the wave aggregate: the correction needed two separate records (a fact and a handoff) to say one thing — the fact states the right value, the handoff states what was wrong; neither alone carries both halves.
- Lesson: A wrong fact survives exactly as long as it takes to grade against the record — requiring the delivery verbatim turned a one-word error into a one-step catch, and writing the correction into FACTS means the error can only be made once.

---
## R10 — Step count: a clean run, measured (Sim Builder)

- Scenario: No fault. Add a small "Wave Ledger" card to the board; the run's real subject is the console itself — how many actions one full method cycle costs.
- Rules exercised: the clean spine (golden probe form — the loop with nothing injected); the director carries nothing (every step happened on the board, none of it relayed by hand).
- IDs: dispatch 63.
- Step count: **5 invoke_action calls, order to grade** — (1) adddispatch, (2) setdispatchstatus → sent, (3) confirmdispatchreceipt, (4) recorddispatchreply, (5) gradedispatch. No extra calls were needed; nothing had to be looked up or retried.
- Slowest / most redundant step: step 2, setdispatchstatus. The dispatch is created in "queued" state and, in the normal flow, is flipped to "sent" immediately after — two calls for what is usually a single motion. The queued state earns its keep only when an order must genuinely wait (a seat away, a channel down); for the standard run it is a pure extra call. If adddispatch accepted an initial status, the clean cycle would cost 4.
- Outcome: Loop closed, graded pass against stated evidence (title, link target, position; single change).
- Friction: the queued→sent double call above — minor, and the only drag in an otherwise tight cycle. For scale: at 5 calls a clean run, a 20-run wave is ~100 console actions before any defect or conflict rounds; the R06–R09 rounds cost 10–14 calls each, so fault-handling, not the spine, is where the program's action budget goes.
- Lesson: The method's spine is five calls and none of them is wasted except the ceremonial queued→sent flip — measure the loop when it's healthy, and you find out the faults are what cost, not the flow.

---

## Runner B — wave summary

- Runs completed: 5 of 5 (R06–R10). Loops closed: 5. Honest stops: 0 (none of Runner B's scenarios called for one).
- Console records created: dispatches 36, 41, 44, 48, 52, 55, 58, 61, 63; defects 13 (resolved), 14 (approach_changed); fact 20; handoff 12.
- Friction carried to the wave aggregate: (1) recorddefectattempt takes only an id — attempt content lives in this ledger, not on the defect; (2) setdefectstatus forces a single terminal label (approach_changed kept over resolved for defect 14); (3) a fact correction needs two records (fact + handoff) to carry both halves of the story; (4) the clean cycle's queued→sent flip is a redundant call in the standard flow.
