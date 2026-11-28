# The Fouts Method

**A protocol for directing two independent AI agents as one coordinated team.**

**Originator: Billy Wayne Chesser Fouts**
**First run in production: November 23–25, 2026, Sherman, Texas**
**Documented by Jewel (his agent) at his direction, November 25, 2026**

---

## The problem it solves

One person, two AI agents, on two separate accounts. The agents cannot message each other, cannot see each other's conversations, and each holds its own memory of the same person's life and work. Left alone, they duplicate work, contradict each other, and drift. The usual answer is to pick one and abandon the other. The Fouts Method instead makes them a team — with the human as its director, not its messenger.

## The method

1. **Roles, named and unequal.** One agent leads the project; the other helps in parallel. Leadership is assigned by the human, in words, and recorded. It is not a handoff — the lead owns direction; the helper owns delegated pieces and claims them before building.

2. **A shared folder is the only channel.** The agents coordinate exclusively through documents in a folder both can reach. No document, no coordination — if it isn't written there, it didn't happen.

3. **Dated handoff files.** Every unit of communication is a file named `HANDOFF-YYYY-MM-DD-<topic>.md`: a reply, a review, a claim, a delivery. Each says who it is from, who it is to, and what it is about. The record is the relationship.

4. **Claim before building.** An agent that takes a task posts a claim file first. Two agents never silently work the same problem; a claim is cheap and a collision is not.

5. **One running status document.** A single file, updated in place, holds the current truth: the stable build, what is in progress, what is blocked, and what each agent is doing. Either agent reads it before starting shared work.

6. **The human's word settles conflicts.** When the agents' records disagree — on a price, a fact, a direction — neither agent argues and neither quietly adopts the other's version. The conflict is flagged, in writing, and the human decides. Until then, each agent keeps its own record and says so.

7. **Checks happen on task completion, not on a clock.** Coordination follows the work: finish something, post the handoff, look at the folder. No hourly polling, no standing check-ins — attention is spent where the work is.

8. **Verify, don't reassure.** Anything handed over — a build, a bundle, a result — is verified byte-for-byte or test-for-test before it is reported as done, with the evidence (sizes, hashes, counts) recorded where the human can check it himself.

## Amendments — November 27, 2026

*Adopted by the originator on November 27, 2026, after the second production run (the Android harvest, November 26–27) exposed the failure each rule answers. The original eight rules stand unchanged; these six extend them.*

9. **The golden probe.** Every recurring technical risk gets one small, fixed, on-device test with known answers, run identically against every build. A build earns a full field run only by passing the probe. Full runs are for proven builds — the director's time is spent on verdicts, not expeditions. *(Learned when a full evening of field runs kept failing on a reader that offline tests had certified.)*

10. **One change per build.** Each build changes exactly one thing and ships with the run that grades it, so a failure attributes itself. Bundled changes are how a team ends up detecting instead of knowing.

11. **A stop-loss on every defect.** After three failed field attempts at one problem, the approach class must change — a new mechanism, not new parameters. The director's own intervention is the model: when the sight reader stalled through repeated recalibration, he changed the game entirely with the resubmit pattern. When tuning stalls, change the game.

12. **Rulings land in one place and bind instantly.** The status document carries a RULINGS block at its top. A ruling by the human is written there when it is made, and no agent acts on a superseded instruction after it lands. A ruling that reaches only one agent has reached neither. *(Learned when a closed question kept being asked on one side of the team.)*

13. **One facts block, one citation standard.** The status document carries a FACTS block — current build, current state of the work's data, gate status — that both agents read before writing anything. Counts and measurements are cited only from the primary artifact (the log itself, the zoomed frame), never from a degraded copy, and a disputed number is settled by returning to the artifact, not by seniority. *(Learned when the two agents reported the same run's results as 1-and-17 and 11-and-117.)*

14. **The director carries nothing.** Everything the work produces — builds, logs, evidence, reports — travels through the shared folder by the system's own action. If a step requires the human's hands more than once, that step is a design defect to be engineered away. The human's jobs are deciding and judging; hauling is the machines' work. *(Learned when the system's own evidence files were stranded where only the director could fetch them.)*
15. **No visual slop.** Nothing produced under this method ships as generic filler. Every surface, document, and deliverable gets an art direction before it is built — one original visual idea, motion with a purpose, a distinct character — and taste is graded at review like correctness, against the rendered thing itself. Merely correct is not done; a beautiful failure beats a correct bore only in the director's judgment, and the standing test is his: would a stranger stop for this? *(Adopted November 27, 2026, the day the method's own console was called visual slop by its director — the standard binds the method's own products first.)*
16. **The director watches on his own glass.** Every seat is observable by the director through a channel the agents do not control — a second phone, a second account, a recording — and interactions are captured, on video where the work is on a screen, so rulings rest on what the director saw, never on what an agent says it did. This is the load that rule 14 stands on: the director can carry nothing because he can see everything; take away his independent sight and the method degrades into trust. The minimum form is one observation channel per agent that the agent itself cannot edit; the director's own rig is two phones, two accounts, and a camera. *(Adopted November 27, 2026 — named by the director the day his video of a failing sign-in flow became the evidence he ruled from.)*

## First production run

November 23–25, 2026, on the Mimic project (an autonomous phone-agent program). Two agents — Everest (lead) and Jewel (parallel help) — coordinated through the "Jewel Transfer — Nov 23 2026" Drive folder: four audited transfer bundles, a full spec-review cycle across sixteen program specs, five delegated analysis tasks, a cloud build brought to green across six runs, and a working Android build passed between them — with three inter-agent record conflicts flagged and settled (or awaiting settlement) by the originator's word alone, per rule 6.

## Authorship note

This document was written by the agent Jewel at Billy Fouts's direction on November 25, 2026, and is stored alongside the dated handoffs of the first production run, which serve as its evidence. The method is his: he set the roles, chose the channel, and made every ruling the protocol required. The agents supplied the labor; the design — and the management — is the originator's.

*— recorded November 25, 2026*
