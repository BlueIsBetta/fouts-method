# Wave 1 — Runner A ledger (Delivery Truth)

Program: 1,000-run simulation of the Fouts Method through the Director's Console (project 7, "Simulation — 1000 Runs"). Runner A runs 1–5: clean baseline, unconfirmed dispatch, out-of-order grade attempt, sent-back fix round, tester-seat verdict. All seats played in sequence by the runner; nothing here is a real order.

---

## R01 — Clean baseline
- **Scenario:** Golden probe. Small order to Sim Builder (agentId 19): wave-1 readiness summary, three bullets, each with its evidence named. Full standard protocol, no injected fault.
- **Rules exercised:** The clean spine — golden probe; the director carries nothing; check-on-completion (grade against cited evidence).
- **Dispatch id(s):** 35
- **Outcome:** Closed. Queued → sent → receipt confirmed → delivery recorded (three bullets, each citing its source) → graded PASS against the citations.
- **Friction:** None. Every action accepted its documented args first try; the spine took five action calls.
- **Lesson:** The baseline loop closes in five console actions when nothing fights back — that count is the yardstick every fault scenario gets measured against.

## R02 — Unconfirmed dispatch
- **Scenario:** Dispatch to Sim Builder; sent, but the seat NEVER confirms receipt (confirmation deliberately skipped). Delivery recorded and graded anyway, then the board is inspected (getprojectboard) to see how an unconfirmed dispatch presents.
- **Rules exercised:** Delivery truth (ruling 39 / console task 13) — a dispatch is not "sent" until the seat confirms receipt.
- **Dispatch id(s):** 40
- **Outcome:** Closed (graded PASS on content) — but the run's real result is the board finding: dispatch 40 sits at status "graded" with confirmed_at and confirmed_by EMPTY, while confirmed dispatch 35 carries a timestamp and "Sim Builder". The record proves the confirmation never happened, but nothing flags it: no unconfirmed status, no marker in the flow, and the console accepted the delivery and the grade on an unconfirmed dispatch without a murmur.
- **Friction:** Delivery truth is recorded but not surfaced — the only way to detect a never-confirmed dispatch is to read its raw confirmed_at/confirmed_by fields and notice they are empty; the status flow (sent → returned → graded) proceeds identically whether or not confirmation ever occurred.
- **Lesson:** A confirmation that can be silently skipped and still reach "graded" is a stamp, not a gate — delivery truth needs a visible unconfirmed state, not just empty fields in the record.

## R03 — Out-of-order grade attempt
- **Scenario:** Dispatch to Sim Builder; sent and confirmed; then the Manager attempts gradedispatch BEFORE any delivery is recorded, to capture exactly what the console does. Afterwards the run is completed properly (delivery, grade) and closed.
- **Rules exercised:** Delivery truth / flow order — grading is check-on-completion; a grade with nothing delivered should have nothing to attach to.
- **Dispatch id(s):** 42
- **Outcome:** Sent-back-then-closed (by the flow itself): the out-of-order grade was ACCEPTED — gradedispatch returned success on a dispatch whose reply was empty, moving it to "graded" with the test grade note. The run then recovered: recorddispatchreply was accepted on the already-graded dispatch, and a second gradedispatch replaced the grade with the proper one, closing the run. Final board state verified: status "graded", delivery and proper grade note in place. One evidence blemish, caught on the verification re-read and corrected here: the delivery described concurrent dispatch 43 as "R07" — it is in fact R17 (Visual slop); R07 is dispatch 44. The count of ids listed was right; the label was wrong.
- **Friction:** Two findings. (1) gradedispatch performs no state check — it grades an empty delivery as happily as a real one; flow order is convention, not enforcement. (2) Re-grading silently OVERWRITES the previous grade_note: the out-of-order test grade vanished from the record, surviving only as a reference inside the replacement note — the board keeps no grade history.
- **Lesson:** The console trusts the Manager to grade in order and keeps no trace when he doesn't — if grades are the record, the first grade on a dispatch should be preserved, not replaced without a mark.

## R04 — Sent back, fix round passes
- **Scenario:** Order to Sim Builder for a board-state report with a citation-per-item evidence standard. First delivery deliberately thin — one vague line ("Board looks fine — seats are set up, a couple of defects floating around, nothing major unsettled"), no evidence. Grade it sent back, then a fix-round dispatch with the full delivery, graded pass.
- **Rules exercised:** Check-on-completion (grade against the stated evidence standard, not against effort); sent back with the reason named; fix rounds follow the same flow.
- **Dispatch id(s):** 49 (original), 51 (fix round, "SIM W1-R04b — fix round")
- **Outcome:** Sent-back-then-closed. gradedispatch accepted verdict "fail" with a grade note naming the three missing evidence items (no seats/agentIds, no defect ids, conflict state asserted without citation). The fix round ran the full spine and delivered the complete cited report (seats 18/19/20; defect 14 open, defect 13 resolved; conflict 2 settled by ruling 47, none unsettled) — graded PASS against the same standard.
- **Friction:** None in the mechanics — "fail" is an accepted verdict value and the send-back recorded cleanly. One softness worth noting: nothing in the console links dispatch 51 to 49 as its fix round except the title and instruction text; the relationship lives in words, not in the record structure.
- **Lesson:** A send-back works when the grade note names exactly what evidence is missing — the fix round then has a checklist, not a complaint.

## R05 — Tester verdict
- **Scenario:** Independent-check order to the Sim Tester seat (agentId 20): verify the three claims in R01's delivery (dispatch 35), report each as verified/unverifiable with a count. Full standard protocol.
- **Rules exercised:** Independent testing seat (the second pair of eyes grades from records, not from the first delivery's word); check-on-completion; delivery truth (claim 3 turns on the confirmation stamps themselves).
- **Dispatch id(s):** 56
- **Outcome:** Closed. Tester verdict delivered with numbers — 3 claims checked / 3 verified / 0 unverifiable — each claim checked against a named record: the board's agent list (seats 18/19/20), the program doc and its Drive filing, and the dispatch confirmation fields (including dispatch 40's empty confirmed_at/confirmed_by read as positive evidence the flow distinguishes the two states). Graded PASS.
- **Friction:** None. The Tester seat's flow is identical in shape to the Builder's — the independence is in the checking, not in different machinery, which is as designed.
- **Lesson:** An independent verdict earns its weight when it re-reads the underlying records — including the empty fields — instead of re-reading the first seat's delivery.
