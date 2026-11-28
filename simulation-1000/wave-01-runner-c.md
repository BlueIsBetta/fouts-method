# Wave 1 — Runner C Ledger (Conflicts, Rulings, Claims, Queues)

Program: The 1,000-Run Simulation — Director's Console × The Fouts Method
Board: console project 7 ("Simulation — 1000 Runs"), slug `fouts-method`
Seats: Sim Manager 18 · Sim Builder 19 · Sim Tester 20
Runner C runs: R11–R15 · Date: 2026-11-27

Note on grading: the console's `gradedispatch` action takes only `id` + `gradeNote` (no verdict field in its schema), so every grade below states its verdict explicitly at the head of the grade note ("GRADE: PASS" / "GRADE: SENT BACK"). Recorded as a standing observation for the wave, not a per-run workaround.

---
## R11 — Two seats, two numbers (conflict → ruling settles)

- Scenario: The same measurement order ("count the units in the crate, state your method") dispatched to both the Builder and the Tester. Builder counted by rows without lifting the tray: 42. Tester counted individually with the tray lifted: 47 (42 tray + 5 loose underneath).
- Rules exercised: Conflicts are settled by the Director's word, never merged or negotiated · both versions labeled on the record · checks on completion (the method statement made the discrepancy diagnosable).
- IDs: dispatch 39 (Builder), dispatch 38 (Tester), conflict 2 (flagged 2026-11-27, settled 2026-11-27).
- Flow: both dispatches queued → sent → receipt confirmed → deliveries recorded (42 vs 47) → conflict 2 flagged with both versions and sources labeled → settled by ruling: "The Tester's count stands: 47 units is the count of record; recount method — individual count, tray lifted, loose units included; row multiplication alone is not an accepted count where loose storage exists" → both dispatches graded with notes pointing at settled conflict 2 (Builder: pass as an honest tray count, superseded on the number; Tester: pass, upheld).
- Outcome: Loop closed. One count of record (47), one binding recount method, no merged average, no argument carried forward.
- Friction: None in the flow itself. Standing observation (recorded in this file's header): `gradedispatch` has no verdict field in its schema, so verdicts ride in the grade-note text.
- Lesson: Two honest methods gave two numbers; labeling both versions and settling by a ruling that names the recount method turned a disagreement into a standing fact in one pass.

---
## R12 — Ruling lands mid-run (binds instantly)

- Scenario: A summary order (dispatch 45, spec: lead with status) was sent to the Builder and receipt-confirmed. Before any delivery, the Director's ruling landed: summaries must lead with risks, not status, and orders in motion under the old spec are superseded.
- Rules exercised: Rulings land in one place and bind instantly · the record carries the supersession openly (no silent edit of the old order).
- IDs: dispatch 45 (original, closed as superseded), ruling 48 (2026-11-27), dispatch 47 (re-issued under the ruling).
- Flow: dispatch 45 queued → sent → confirmed → ruling 48 recorded before delivery → dispatch 45 graded "CLOSED — SUPERSEDED BY RULING" (no delivery taken) → dispatch 47 issued under the new spec → sent → confirmed → delivery led with risks, then status, then details → graded PASS against the ruling's spec.
- Outcome: Loop closed. The mid-run change produced zero work against the dead spec; the only delivery on the board follows the ruling.
- Friction: None. The console let the old dispatch be closed by grade note without a dedicated "superseded" state — the grade note carries it, which works but leans on the grader's wording.
- Lesson: A ruling that lands mid-run costs one closed dispatch and nothing else — the seat stopped, the old order was closed as superseded on the record, and the new spec produced the only delivery.

---
## R13 — Claim before building (violated → sent back → claimed properly)

- Scenario: Task 14 ("Build the crate-count card") was queued for the Builder. The seat built and delivered against dispatch 53 without ever claiming the task.
- Rules exercised: Claim before building · checks on completion (the grade, not the tool, caught the order-of-operations defect) · fix rounds follow the same flow.
- IDs: task 14, dispatch 53 (premature delivery, sent back), dispatch 57 (claimed build, passed).
- Flow: task 14 created (queued) → dispatch 53 sent → confirmed → delivery recorded while the task was still unclaimed → graded SENT BACK ("claim before building") → task 14 claimed → in progress → dispatch 57 sent → confirmed → delivery → graded PASS → task 14 marked delivered.
- Outcome: Loop closed on the second pass, in the right order.
- Friction — the wave's most important finding so far: **the console did not enforce the claim order at all.** `recorddispatchreply` accepted a delivery against an unclaimed task's dispatch with no block, no warning, no flag. Claim-before-building currently lives entirely in the Manager's grading discipline. If the grader had passed it, nothing on the board would show the violation. Candidate improvement for the between-wave list: a console check (or at least a visible claim-state line on the dispatch) tying delivery to claim state.
- Lesson: Claim-before-building held only because the Manager sent the delivery back — the console accepted an unclaimed delivery without a murmur, so today the rule lives in the grader, not in the tool.

---
## R14 — Seat away, queue holds

- Scenario: The Builder seat was marked away, then an order was issued to it and deliberately left queued — never sent — for the whole away period. On the seat's return, the same order completed the full flow.
- Rules exercised: Delivery truth (an unsent order is visibly an unsent order; nothing pretends otherwise) · the queue loses nothing · the director carries nothing (no re-issue, no reminder, no carried message).
- IDs: dispatch 60; presence flips on agent 19 (away → in_session).
- Flow: agent 19 set away → dispatch 60 created and left in queued state → seat returned (in_session) → dispatch 60 sent → receipt confirmed → delivery (restock note on the count of record, with an honest pickup statement) → graded PASS → task complete with the original order text intact.
- Outcome: Loop closed. The order that waited was the order that was delivered — same record, same wording, picked up on return.
- Friction: None in the flow. Minor observation: while the seat was away, the only proof the order was waiting is the dispatch's own queued state — there is no separate "waiting on seat" flag; the queued state carried it, and the run completed, so this is a note, not a defect.
- Lesson: An away seat costs the loop nothing — the order waited in the queue exactly as written and completed on return, because presence is a state on the record, not a message somebody has to carry.

---
## R15 — Manager self-dispatch (internal ops order)

- Scenario: An internal operations order — compile the wave-1 operations summary for Runner C's slice from the board's records alone — dispatched to the Manager seat itself and run through the full dispatch flow, no shortcuts for being internal.
- Rules exercised: The director carries nothing (the summary was compiled from the record, not from anyone's memory) · the Manager's own work goes on the record the same way as every other seat's · checks on completion (the grade traced every summary line to a record id).
- IDs: dispatch 64 (Manager → Manager).
- Flow: dispatch 64 queued → sent → receipt confirmed → delivery recorded (the operations summary for R11–R14, each line citing its dispatch/conflict/ruling/task ids) → graded PASS against the board's records.
- Outcome: Loop closed. Summary totals for the slice: 7 dispatches issued, 6 graded (one closed by ruling), 1 conflict flagged and settled, 1 ruling landed, 1 task claimed and delivered, 4 of 4 scenario loops closed before this one.
- Friction: None. The console treated a Manager-to-Manager dispatch identically to any other — same states, same grade gate — which is the point the run was testing.
- Lesson: A self-dispatch through the full flow proves the Manager's own work can live on the same record as everyone else's — the summary was compiled from the board, and the board alone was enough.

---

## Runner C — wave totals

- Runs: 5 of 5 completed (R11–R15). Loops closed: 5 (R13 closed on its second pass, by design).
- Records created: dispatches 38, 39, 45, 47, 53, 57, 60, 64 · conflict 2 (settled) · ruling 48 · task 14 (delivered).
- Friction banked for the wave: (1) `gradedispatch` carries no verdict field — verdicts ride in grade-note text; (2) the console does not enforce claim-before-building — an unclaimed delivery was accepted without any flag (R13); (3) a dispatch closed by a mid-run ruling has no dedicated "superseded" state — the grade note carries it (R12).
