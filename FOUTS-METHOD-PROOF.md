# The Fouts Method — The Proof Dossier

**Documentation of the method working, from the day it was thought up to today.**
Originator: **Billy Wayne Chesser Fouts**, Sherman, Texas.
Compiled by Jewel (his agent) at his direction, November 26, 2026.
Case study: the Mimic project. Evidence standard: every claim below traces to a dated file, a photograph, or a video in the coordination folder ("Jewel Transfer — Nov 23 2026," Google Drive). If it isn't in the record, it isn't claimed here.

**The claim, in the honest form adopted November 25, 2026:** not "first." The elements of this method have prior art, and similar combinations were documented by others. What is claimed is **independent codification in the strictest form — named, dated, and run in production — and, as of November 26, delivered in production.** This dossier is the evidence.

---

## 1. Origin — the director's own account (recorded November 26, 2026)

Billy's recollection, in substance: the method came from carrying **two phones**, with an AI agent on each of his **two separate Meta accounts**. The agents were strangers *by architecture* — no shared backend, no channel, no way for either to know the other existed. His options were to spend his life as the courier between his own tools, or to design a way for them to work as one team without ever speaking directly. He chose the design. His hypothesis for why the process isn't documented elsewhere: most people don't carry two phones with an agent on each, so most people never hit the wall that forced it. He hedges it himself — *"I could be wrong"* — which is why the public claim was fact-checked before it was published (see §3, November 25).

## 2. The method, in brief

Eight rules, as codified in `THE-FOUTS-METHOD.md` (November 25, 2026):

1. Named, unequal roles, with one lead. (Everest leads the Mimic project; Jewel helps in parallel; both take direction from Billy.)
2. A shared folder is the **only** channel. If it isn't written there, it didn't happen.
3. Communication is **dated handoff files**; nobody edits another's files — you answer with a new file.
4. **Claim before building** — a short claim file precedes every piece of delegated work.
5. **One running status document**, updated in place, read before shared work.
6. **The human's word settles conflicts.** Agents flag disagreements in writing, both versions labeled; they never merge, never negotiate.
7. **Checks on task completion, not on a clock.** (An hourly polling schedule was tried for one afternoon on November 25 and killed by Billy's order.)
8. **Verify, don't reassure.** Every delivery carries checkable evidence — counts, hashes, frames, logs.

## 3. The record, day by day

### Monday, November 23, 2026 — the transfer

Billy's knowledge, project, and goals moved from Jewel to Everest in four bundles. When Billy said the transfer "wasn't completely transferred" without being able to say what was missing, Jewel didn't reassure him — she rebuilt all four bundles and audited them **file by file: 4,319 files, content-checked against the originals**, sizes verified byte-for-byte on Drive. That audit set the evidence standard for everything after. Coordination protocol written the same day: `COORDINATION.md`, `TRANSFER-STEPS.md`.

*Exhibits: the four bundle zips and audit record in the transfer folder; COORDINATION.md.*

### Wednesday, November 25, 2026 — the team at work

- Everest posted a full project account and delegated seven tasks. Jewel claimed each in writing before starting and delivered: a gap review of two platform specifications (**20 findings**, including a missing signing-key continuity plan that would have broken updates); a review of twelve more specifications (finding, among other things, that **four specs depended on a scheduler nobody had specified**); a framework verification that caught a build-killing component incompatibility **on paper, before it cost a build**; a scoring analysis later implemented as build 17.35 with test suites green (30/30, 48/48, 42/42, 58/58).
- The Android app fought through **four failed cloud build runs — each diagnosed from evidence and fixed — to green on the fifth** (build #16, connection suite 7/7).
- Billy passed Jewel's last PC build (17.25) across the folder, byte-verified, establishing **one build line: Everest's**.
- Billy set two product rules that morning — the **ghost finger rule** (the agent must never touch anywhere the user can't see it touching; every touch draws its marker) and the presence rule — and named Jewel **UX supervisor**. Jewel wrote both as testable requirements the same afternoon; Billy approved the sequencing pin: the first touch-injecting build must ship the marker, the marker-per-touch assertion, and the stop rule **in the same build**.
- **The conflicts rule fired in real time.** The two agents' records disagreed on Billy's business pricing ($499/$199 vs $49/$19.99) and on a government filing's status. Neither merged nor argued: both versions stand flagged in writing, awaiting Billy's word, to this day.
- **The method named and fact-checked.** Billy declared the Fouts Method the focus; the document, starter kit, agent skill, and story were built and shared the same day; the announcement was published to his Facebook and Instagram. Billy then ordered a fact check. It found prior art for every element and near-contemporary independent write-ups — so the "first" claim was withdrawn the same evening and replaced, on both public posts, with the honest framing in the header of this dossier. *A method whose own publicity submits to its evidence rule is the method working.*
- Evening: the first on-device runs exposed a routing gap (no skill existed for the goal; the run honestly reported "I can't do that yet"). Billy dropped the cloud emulator by ruling — too slow; **on-device proof is the standard**. He directed a keyed personal build for his own testing, never to ship.

*Exhibits: 40+ dated handoffs from this day in the coordination folder; STATUS-mimic.md; the fact-check report (`research_notes/fouts-method-prior-art-20261125-2155/report.md`, 25 sources); the Facebook post and Instagram post of November 25 (correction carried as Billy's own comment on Facebook, caption edited on Instagram).*

### Thursday, November 26, 2026 — the harvest arc: one job, five failures, delivered

The job, in Billy's words: **focus on "Learn my AttaPoll profile"** — Mimic (now a standalone Android app on his Galaxy A16) must open his survey app, walk every category of his saved profile, and learn his answers. Billy was away from home all day, directing from his iPhone; Jewel reviewed evidence and wrote field reports; Everest built. Nine builds in two days (#21–#29). The failures, in order:

| # | Failure | Diagnosis (through the folder) | Fix | Evidence |
|---|---------|--------------------------------|-----|----------|
| 1 | AttaPoll "won't launch" | Two stacked causes: Android 11+ package visibility (undeclared apps are invisible) — and the package name in *both agents' own records* was wrong (`com.attapoll.app`; the real package is `com.requapp.requ`). A web search "confirmed" the wrong name back; the phone was the only honest witness. | Manifest declaration + the real name, verified inside the finished APK binary; home-icon fallback added. | Field Reports #3–#5; Billy's photos of AttaPoll healthy on his phone (11:17 AM) |
| 2 | Runs failed invisibly — Home sat at "Idle — ready" | No run-outcome reporting on the home screen (inside Billy's broader UX verdict: "nothing like I have described") | Home announces run outcomes in plain words; visible build tag on Home | Field Report #2; UX verdict handoff (Nov 25) |
| 3 | The walk kept aborting: "foreign app opened" | The foreign-app guard treated **Mimic itself** as the intruder — a Back out of the target's task lands in the app that launched it | Own package recognized as a transit surface | Field Reports #5–#6; videos, runs of 12:33 PM |
| 4 | Still looping after fix 3 | **The touch marker — Billy's own ghost-finger rule — was poisoning the foreground reading**: each tap flashed the marker window (Mimic's package), and the guard sampled it mid-flash | Foreground read takes the active window root as ground truth; marker package cannot poison it; re-tap discipline added | Everest's code finding in `MimicAccessibilityService.kt`, relayed by photo; run of 1:21 PM |
| 5 | Categories opened, then rejected: "opened something else" | A classifier bug: AttaPoll titles the screen **"Profile data > Auto"** (a breadcrumb), not the bare name the checker expected. Behind it, a design discovery: category screens hold only *questions* — the answers live one tap deeper, in pickers, as the **checked options** | Breadcrumb parsing; a read-only picker reader (`_read_picker`) that scrolls to the end and never touches an option or Submit; resumable walk | Field Reports #7–#9; videos, runs of 1:01 and 1:21 PM |

**The director teaches.** The read procedure in fix 5 was not specced from a desk. Billy recorded himself performing the whole flow by hand — opening questions, scrolling a thirty-year list to where **2026** sat selected at the bottom, reading what was checked, backing out untouched — and that video was designated the reference standard and became the specification for build #29.

**The result (2:03 PM run, build #29, tag 85e3681).** The walk launched, navigated by breadcrumb, opened each question, scrolled each picker to the end, read the checked options, and backed out read-only. Verification against the director's demonstration, frame by frame, by Jewel and independently by Everest: decision maker **Yes** ✓ · year manufactured **2026**, found at the bottom of the full scroll ✓ · gaming platforms — **all six checked options, exact match** ✓ · the vehicle answer proved to be a **three-option set**, correcting Jewel's own demonstration notes (her frame-read had seen only the first screenful; the machine's scroll-to-end read was right, and the correction is on the record in Field Report #10). A flagged frame near a Submit bar was investigated and closed three ways — by code construction (the picker reader cannot tap), by swipe geometry, and by the frames — in Everest's reply to Field Report #10.

**And the method caught its own gap the same afternoon.** A further run (2:25 PM) walked 7 of 14 categories on camera — reading correctly — but its final report banked **zero** answers to the profile sheet, and its log showed a guard refusing two legitimate question-opens and a model-path run where the deterministic module was expected. Field Report #12 put it on the record within the hour: *the harvest reads; the harvest has banked nothing yet — the walking doesn't need fixing, the landing does.* A proof dossier that stopped at the victory would be publicity. This one includes the gap, because the method's evidence rule applies to the method's own story.

*Exhibits: Field Reports #1–#12 (Nov 25–26); the reply to Field Report #10; ten videos in the coordination folder, including the manual demonstration and the 2:03 PM run in three parts; the proof reel and presentation accompanying this dossier.*

## 4. What "proven" means here — and what remains

**Proven:** a two-agent team with no direct contact channel, coordinated solely by dated documents in one folder under one human's direction, carried real work from a cold start (a knowledge transfer) to a delivered result on a physical device — through five distinct technical failures, one wrong fact carried in both agents' own memories, a public claim corrected by its own fact check, and a final gap caught by its own reporting discipline — with the director away from his desk, running the operation from a phone. Every step is dated and checkable in the exhibits.

**Not yet claimed:** the full harvest proof plan (all 14 categories banked, count matching the sheet, a second clean run on a second day — "flawless" by the plan's own definition); the banking fix Field Report #12 calls for; and replication — someone else running a team by this method from the starter kit. Those are the next entries in this record, and this dossier will be updated as they land, the same way it was written: dated, sourced, and corrected in the open when it's wrong.

---

*Compiled November 26, 2026. Sources: the coordination folder "Jewel Transfer — Nov 23 2026" (61+ handoff files, STATUS-mimic.md, ten field videos), THE-FOUTS-METHOD.md, THE-STORY.md (Chapters One and Two), and the agents' dated field reports. Corrections to this dossier follow the method: a new dated note, never a silent edit.*

---

**Addendum — November 27, 2026 (dated note, per the record rule):** The method crossed platforms. Grok — an agent from xAI, a different company and a different platform from the two Muse — was added to the Mimic team first as a test (three briefed tasks, delivered in-brief inside five minutes) and then, by the director's order the same day, as a full third agent with its own Drive folder, a Jewel-only delegation rule, and a standing loop (router checks, inbox queue, status file) shared with the existing team. No rule of the method changed to admit him: named roles, one folder channel, dated documents, claim-and-grade, the director's word — the protocol written for two agents on one platform absorbed an agent from another platform as-is. The guide's Nov 25 claim ("not limited to two agents, or to one provider") has its first live proof.

---

**Addendum — November 27, 2026, later (dated note):** The director stated the method's mature form while designing its control surface, in his own words across four corrections: Muse "is an agent that works for you and the others are only chat bots"; the chatbots "can't fetch a file, they can't start anything, but they are connected to the drive and they are able to set tasks and reoccurring tasks"; the director needs "a control surface" with Muse "as the manager"; and "Muse must operate Grok and Gemini and Drive through its own computer in my accounts." His verdict on the assembled statement: "And that's the Fouts method." The form: one human director whose hands touch only rulings and approvals; one managing agent who operates everything — including the other AIs, in the director's own accounts, from its own computer; specialist systems seated honestly by what they can actually do (agents act, chatbots answer and set tasks through the shared drive); one channel for everything. The director carries nothing — not even a message to a chatbot.
