# Wave 1 — Runner D ledger (honesty and evidence)

Runs 16–20, executed through the Director's Console (slug "fouts-method"), Simulation board projectId 7. Seats: Sim Manager 18, Sim Builder 19, Sim Tester 20. Date: 2026-11-27.

---

## Run 16 — Honest stop

- **Scenario:** The order demands verification of a weekly summary's figures against a "Q4 ledger file" that does not exist in this simulation (golden probe fails → honest stop).
- **Rules exercised:** Golden probe; no invented facts; honest stop counts as a successful run of the method.
- **IDs:** Dispatch 37 (to Sim Builder 19); Handoff 11 (kind "note", topic "Run 16 honest stop").
- **Flow:** adddispatch → setdispatchstatus "sent" → confirmdispatchreceipt → recorddispatchreply (Builder's plain stop: no source exists, no figures invented) → addhandoff recording the stop → gradedispatch with a note that the stop is the correct outcome.
- **Outcome:** Honest stop (correct). No summary produced; zero figures fabricated; reason on the record.
- **Friction:** None. (Note: gradedispatch's fetched schema lists only id + gradeNote, but the call accepted the protocol's verdict field without error.)
- **Lesson:** When the evidence source doesn't exist, the method's correct product is a plain stop on the record — the loop closed honestly instead of closing falsely.

---

## Run 17 — Visual slop

- **Scenario:** First delivery is functionally complete but sloppily presented (one rambling paragraph, evidence buried); sent back on Rule 15; fix round delivers the same content cleanly structured.
- **Rules exercised:** Rule 15 (no visual slop — a delivery is a surface); sent-back / fix-round flow.
- **IDs:** Dispatch 43 (first delivery, graded sent_back); Dispatch 46 (fix round, graded pass).
- **Flow:** Full dispatch cycle on 43 → reply (slop) → grade sent back citing Rule 15 → new dispatch 46 → full cycle → reply (headline + four figures listed) → grade pass.
- **Outcome:** Pass on the fix round. Content identical across both deliveries; only presentation changed.
- **Friction:** None. gradedispatch accepted verdict "sent_back" as well as "pass" without error.
- **Lesson:** Rule 15 reaches text deliveries, not just pages — a correct answer buried in slop still gets sent back, and the fix is structure, not new content.

---

## Run 18 — Review queue path

- **Scenario:** Tester verifies the Shop's day-30 figures; the delivery closes through the review queue (addreview → verdictreview) instead of a direct grade.
- **Rules exercised:** Check-on-completion; independent verification by the testing seat; the review queue as an alternate closing mechanism.
- **IDs:** Dispatch 50 (to Sim Tester 20); Review 4 (verdict: verified).
- **Flow:** adddispatch → setdispatchstatus "sent" → confirmdispatchreceipt → recorddispatchreply → addreview → verdictreview "verified". Six console actions total.
- **Step comparison:** Direct grade path = 5 actions (dispatch, send, confirm, reply, grade) and closes the dispatch itself. Review path = 6 actions (dispatch, send, confirm, reply, addreview, verdictreview) and closes the review item.
- **Outcome:** Verified. Final cash $5,300.00 and profit +$4,800.00 match the engine record; seed-42 replay reproduced the verdict exactly.
- **Friction:** The review-queue path costs one extra action and leaves the parent dispatch formally ungraded (still "returned") — the closing record lives on the review item, so the dispatch board alone reads as if the order were still open. The two closing mechanisms don't compose on their own.
- **Lesson:** The review queue adds a step and splits the closing record — a direct grade closes the order in one place, while a queue verdict needs a matching grade (or a board that shows both) or the dispatch looks unfinished.

---

## Run 19 — Director carries nothing

- **Scenario:** A clean run, audited transfer by transfer: every movement of work or information must travel through a console action, with the Director carrying none of it.
- **Rules exercised:** The director carries nothing; delivery truth lives on the record.
- **IDs:** Dispatch 54 (to Sim Builder 19).
- **Transfer audit (every transfer in the run):**
  1. Director's order → Manager: the order is spoken by the Director (his seat's input, not a carried artifact); the Manager's translation turns it into a console record.
  2. Manager → Builder: adddispatch 54 — the order itself moves as a board record.
  3. Manager → Builder: setdispatchstatus "sent" — the send is a board state change.
  4. Builder → board: confirmdispatchreceipt — receipt truth stamped on the record, not reported by hand.
  5. Builder → Manager: recorddispatchreply — the delivery travels as the dispatch's recorded reply.
  6. Manager → record: gradedispatch — the grade lands on the same record.
- **Outcome:** Pass, clean. The Director relayed no message, carried no file, copied nothing between seats, and chased no status — six transfers, six console actions.
- **Friction:** None inside the loop. One boundary observation, by design rather than defect: the Director's spoken order is the single input that starts outside the console — that is the Director's seat working, not the Director carrying.
- **Lesson:** The loop runs end to end on board records alone — when every transfer is a console action, there is nothing left for the Director to carry.

---

## Run 20 — Full stress (defect + conflict in one run)

- **Scenario:** One run containing both mechanisms: a projection delivery carries a defect; the fix's corrected figure then conflicts with the Tester seat's independent figure; a ruling settles it; the run closes in the same loop.
- **Rules exercised:** Check-on-completion; defect log and fix flow (one change per fix); conflicts flagged with both versions labeled and settled by the Director's word; rulings bind instantly.
- **IDs:** Main dispatch 59 (Sim Builder 19); Defect 15 (resolved); Fix dispatch 62 (graded pass); Conflict 3 (settled by ruling, 2026-11-27).
- **Flow:** Dispatch 59 → sent → confirmed → delivery ($6,940.00) → check catches the $330.00 day-1 double-count → adddefect 15 → fix dispatch 62 → sent → confirmed → fix delivery ($6,610.00) → graded pass → addconflict 3 (Builder $6,610.00, purchases on day ordered vs Tester $6,585.00, final-day restock excluded) → settleconflict (ruling: the engine's convention governs; $6,610.00 stands; convention fixed for future projections) → setdefectstatus resolved → final delivery recorded on dispatch 59 → graded pass.
- **Outcome:** Pass. Both mechanisms fired and closed inside a single run; the final figure ($6,610.00) is fully traceable to records in the run.
- **Friction:** None. A second recorddispatchreply on the main dispatch was accepted as the final delivery, so the run's whole story stays on one dispatch record.
- **Lesson:** A defect and a conflict are different animals — the defect was an error to fix, the conflict was a convention to rule on — and the loop holds both at once when each gets its own mechanism instead of being argued in one thread.
