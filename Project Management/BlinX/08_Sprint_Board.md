# SPRINT BOARD — PROJECT BLX

| Item | Content |
|---|---|
| Document ID | BLX-SPB-001 |
| Current sprint | **Sprint 10** (25/01 – 05/02/2027) |
| Sprint Goal | Complete the Communications Hub, close all Critical/High defects for R1, and move Release R1 to a go-live-ready state |
| Tool | Jira Cloud — Board `PACO Scrum Board` — `https://blinxsolutions.atlassian.net` — Project keys: **`PACO`** (operational) / **`PAC2`** (active dev — One PACO) |
| Scrum Master | Scrum Master / Project Manager, Project BLX |
| Report cut-off date | 05/02/2027 |

---

## 1. Jira Board Configuration

### 1.1. Columns and WIP Limits

| Column | Jira status | WIP Limit | Definition |
|---|---|---|---|
| **Backlog** | `Backlog` | — | Not yet pulled into a sprint |
| **Ready for Dev** | `Ready for Dev` | 14 | Meets Definition of Ready, estimated, clinical-safety screened |
| **In Progress** | `In Progress` | 7 | In development — max 1 primary story per developer |
| **Code Review** | `Code Review` | 6 | PR opened on GitHub, awaiting 2 approvals |
| **Ready for QA** | `Ready for QA` | 10 | Merged to `develop`, deployed to DEV |
| **In QA** | `In QA` | 5 | QA testing on UAT |
| **Clinical Safety Check** | `Clinical Safety Check` | 4 | QA passed; awaiting Clinical Safety Officer sign-off (stories with `Clinical Impact ≥ Medium` only) |
| **Done** | `Done` | — | All acceptance criteria pass, meets Definition of Done |
| **Blocked** | `Blocked` (dedicated swimlane) | — | Impediment present, with a linked blocker ticket |

> Board type: **Scrum**, 2-week sprints. Jira project keys **`PACO`** (operational) and **`PAC2`** (active dev — One PACO; GitHub branches `PAC2-XXXX`) at `blinxsolutions.atlassian.net`.
> The `Clinical Safety Check` column is skipped automatically for stories with `Clinical Impact = None`. It is deliberately given a low WIP limit — the CSO is a 0.4 FTE role and a queue there is an early warning that the sprint has front-loaded too much clinical work.

### 1.2. Swimlanes
1. 🔴 **Blocked** — displayed at the top, reviewed at the start of every standup
2. 🟣 **Clinical safety** — any story or bug carrying a `Hazard Reference`, prioritized above everything else
3. 🟠 **Bugs (Critical/High)** — prioritized above stories
4. 🔵 **Stories** — grouped by Epic
5. ⚪ **Technical tasks & Spikes**

### 1.3. Quick Filters
`Only mine` · `Has clinical-impact label` · `Has high-risk label` · `Carry-over from previous sprint` · `Awaiting practice input` · `Awaiting clinical system supplier` · `Needs Tech Lead review`

---

## 2. Sprint 10 — Sprint Backlog

### Sprint Goal
> Complete the Communications Hub — campaigns, call and recall, and dispatch-time consent evaluation — close all Critical/High defects for R1, and reach Release Candidate status for the pilot go-live on 20/02/2027.

**Sprint Capacity**
| Role | People | Working days | Less leave/meetings | Effective capacity (hrs) |
|---|---|---|---|---|
| Backend (.NET) | 3 | 10 | −1.5/person | 204 |
| Frontend (React) | 3 | 10 | −1.5/person | 204 |
| QA | 2 | 10 | −1/person | 144 |
| DevOps | 1 | 10 | −2 | 64 |
| BA | 1 | 10 | −3 | 56 |
| Clinical Safety Officer | 0.4 | 10 | — | 30 |
| **Total** | **10.4** | | | **702 hrs** |

**Committed**: 90 Story Points | **Velocity of last 3 sprints**: 92, 87, 90 → average 90

---

### 2.1. Sprint 10 Work Board

| Key | Type | Summary | SP | Assignee | Status | Notes |
|---|---|---|---|---|---|---|
| **BLX-608** | Story | [M06] Cohort campaign with dispatch-time consent evaluation | 21 | Backend Developer 1 (BE) | 🔵 In QA | Sub-tasks 6/7 done |
| BLX-608-1 | Sub-task | Cohort resolution engine against coded criteria | 5 | Backend Developer 1 | ✅ Done | |
| BLX-608-2 | Sub-task | Per-recipient consent / preference / NDOO evaluation at dispatch | 8 | Backend Developer 1 | ✅ Done | Evaluated at dispatch, not scheduling — BR-79 |
| BLX-608-3 | Sub-task | Exclusion breakdown with itemised reasons | 3 | Backend Developer 2 (BE) | ✅ Done | |
| BLX-608-4 | Sub-task | Second-approver workflow above the tenant threshold | 3 | Backend Developer 2 | ✅ Done | |
| BLX-608-5 | Sub-task | Resumable dispatch with no duplicate sends on gateway failure | 5 | Backend Developer 1 | ✅ Done | Tested by killing the gateway mid-run at 900/2,140 |
| BLX-608-6 | Sub-task | Coded communication write-back per recipient | 3 | Backend Developer 3 (BE) | ✅ Done | |
| BLX-608-7 | Sub-task | Campaign build & exclusion-preview UI | 5 | Frontend Developer 1 (FE) | 🟡 In Progress | |
| **BLX-605** | Story | [M06] Call and recall with automatic cohort refresh before each wave | 13 | Backend Developer 3 (BE) | 🟢 Code Review | PR #312, 1/2 approvals |
| BLX-605-1 | Sub-task | Cohort re-resolution before each wave | 5 | Backend Developer 3 | ✅ Done | Removes patients already seen and coded |
| BLX-605-2 | Sub-task | Channel escalation with a max-contact cap per campaign | 5 | Backend Developer 3 | ✅ Done | |
| BLX-605-3 | Sub-task | Recall performance reporting UI | 3 | Frontend Developer 2 (FE) | 🟢 Code Review | PR #315 |
| **BLX-602** | Story | [M06] Email design studio with enforced accessibility validation | 13 | Frontend Developer 1 (FE) | 🟡 In Progress | Blocks publication on any A/AA failure |
| **BLX-403** | Story | [M04] Waiting list — offer a released slot to the next eligible patient | 8 | Backend Developer 2 (BE) | ⚪ Ready for Dev | Depends on BLX-605 cohort engine |
| **BLX-609** | Story | [M06] Benefit measurement — time saved traceable to event counts | 5 | Frontend Developer 2 (FE) | ⚪ Ready for Dev | |
| **BLX-610** | Story | [M06] Multi-language message variants from recorded language preference | 5 | Backend Developer 2 (BE) | ✅ Done | |
| **BLX-611** | Task | Configure Azure Monitor alerts for the campaign dispatch pipeline | 3 | DevOps Engineer (DevOps) | ✅ Done | |
| **BLX-612** | Task | Rehearse Release R1 rollback and per-tenant rollback on UAT | 5 | DevOps Engineer (DevOps) | 🟡 In Progress | Scheduled: 03/02 |
| **BLX-613** | Spike | Assess the impact of the SNOMED CT UK Edition April 2027 release on published forms | 3 | Business Analyst (BA) | ✅ Done | Conclusion: 4 concepts inactivated, 2 affect published forms — remap tickets raised |
| **BLX-B0118** | 🐛 Bug | [Critical] 🟣 Campaign dispatch used the consent state cached at scheduling, not at dispatch | 8 | Backend Developer 1 (BE) | ✅ Done | HAZ-009. Fixed in PR #305; 3 patients affected in UAT only, no live data |
| **BLX-B0124** | 🐛 Bug | [High] Exclusion breakdown under-counted `AIS_LETTER_ONLY` recipients | 3 | Backend Developer 2 (BE) | ✅ Done | |
| **BLX-B0129** | 🐛 Bug | [High] 🟣 Coded communication write-back not raised for email, only SMS | 5 | Backend Developer 3 (BE) | 🔵 In QA | HAZ-005 related — the record showed no evidence the patient had been contacted |
| **BLX-B0133** | 🐛 Bug | [High] Resumed campaign re-sent to 42 recipients after a simulated gateway outage | 5 | Backend Developer 1 (BE) | 🟡 In Progress | Root cause: checkpoint written after dispatch instead of before |
| **BLX-B0136** | 🐛 Bug | [Medium] Campaign scheduled for 07:00 dispatched at 08:00 after the BST transition | 3 | Backend Developer 2 (BE) | 🔴 Blocked | Scheduler running in UTC — awaiting DevOps confirmation of the timezone config |
| **BLX-B0139** | 🐛 Bug | [Medium] Design studio allowed a 3.9:1 contrast link colour to be saved | 2 | Frontend Developer 2 (FE) | ⚪ Ready for Dev | |

**Total committed SP**: 90 | **Done**: 48 | **In progress**: 34 | **Not started**: 8

---

### 2.2. Board Status as of 02/02/2027 (day 7/10)

```
┌───────────┬─────────────┬─────────────┬─────────────┬────────────┬─────────┬──────────┬─────────┐
│  BACKLOG  │READY FOR DEV│ IN PROGRESS │ CODE REVIEW │READY FOR QA│  IN QA  │ CLINICAL │  DONE   │
│           │  (WIP 14)   │   (WIP 7)   │   (WIP 6)   │  (WIP 10)  │ (WIP 5) │  SAFETY  │         │
│           │             │             │             │            │         │ (WIP 4)  │         │
├───────────┼─────────────┼─────────────┼─────────────┼────────────┼─────────┼──────────┼─────────┤
│ BLX-614   │BLX-403  [8] │BLX-602 [13] │BLX-605 [13] │            │BLX-608  │BLX-B0129 │BLX-610  │
│ BLX-615   │BLX-609  [5] │BLX-612  [5] │BLX-605-3[3] │            │   [21]  │    [5]   │    [5]  │
│ BLX-616   │BLX-B0139[2] │BLX-B0133[5] │             │            │         │          │BLX-611  │
│ ...(52)   │             │BLX-608-7[5] │             │            │         │          │    [3]  │
│           │             │             │             │            │         │          │BLX-613  │
│           │             │             │             │            │         │          │    [3]  │
│           │             │             │             │            │         │          │BLX-B0118│
│           │             │             │             │            │         │          │    [8]  │
│           │             │             │             │            │         │          │BLX-B0124│
│           │             │             │             │            │         │          │    [3]  │
├───────────┴─────────────┴─────────────┴─────────────┴────────────┴─────────┴──────────┴─────────┤
│ 🔴 BLOCKED SWIMLANE                                                                              │
│ BLX-B0136 [3] — Scheduler pods run in UTC; the BST transition shifted every scheduled campaign   │
│                 by an hour. Awaiting DevOps confirmation of the AKS CronJob timezone config      │
│                 (since 30/01, 3 days)                                                            │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘

Current WIP: In Progress 4/7 ✅ · Code Review 2/6 ✅ · In QA 1/5 ✅ · Clinical Safety 1/4 ✅
```

---

### 2.3. Burndown Chart — Sprint 10

```
SP remaining
  90 │●
     │ ╲
  80 │  ●╲ ─ ─ ─ ─ ideal line
     │   ╲ ╲
  70 │    ● ╲
     │     ╲ ╲
  60 │      ●─╲
     │       ╲ ╲
  50 │        ●╲╲
     │          ╲╲
  42 │           ●━━ actual (currently: 42 SP remaining)
     │            ╲╲
  30 │             ╲╲
     │              ╲╲
  20 │               ╲╲
     │                ╲╲
  10 │                 ╲╲
     │                  ╲╲
   0 └──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──►
      D1 D2 D3 D4 D5 D6 D7 D8 D9 D10

Assessment: tracking the ideal line, behind by ~5 SP.
Main risks: BLX-403 (8 SP) not yet started and depends on BLX-605 clearing review;
BLX-B0133 (duplicate sends on resume) is a release blocker and is proving harder
than the 5 SP estimate — the checkpoint ordering touches the dispatch state machine.
```

---

## 3. Sprint History & Velocity

| Sprint | Committed (SP) | Completed (SP) | Carry-over | Completion rate | Bugs raised | Notes |
|---|---:|---:|---:|---:|---:|---|
| S4 | 49 | 44 | 5 | 90% | 14 | First build sprint, team ramping up |
| S5 | 88 | 79 | 9 | 90% | 22 | NHS Login / PDS integration slower than estimated |
| S6 | 94 | 84 | 10 | 89% | 29 | **IM1 write-back significantly harder than estimated** — the queue, retry and reconciliation machinery was under-sized at planning |
| S7 | 97 | 92 | 5 | 95% | 26 | Team settled; the second clinical-system adapter (TPP) was much faster than the first |
| S8 | 92 | 87 | 5 | 95% | 31 | Performance test round 1 surfaced many defects |
| S9 | 96 | 90 | 6 | 94% | 24 | |
| S10 | 90 | *(in progress)* | — | — | 21 (through D7) | |

**Average velocity of last 3 sprints**: 90 SP
**Trend**: stable since S7. The S6 dip is the single most instructive data point in the project — see the Sprint 6 retrospective note below.

```
Velocity
 100 │                    ▓▓▓
  90 │              ▓▓▓   ▓▓▓ ▓▓▓ ▓▓▓
  80 │        ▓▓▓   ▓▓▓   ▓▓▓ ▓▓▓ ▓▓▓
  70 │        ▓▓▓   ▓▓▓   ▓▓▓ ▓▓▓ ▓▓▓
  60 │        ▓▓▓   ▓▓▓   ▓▓▓ ▓▓▓ ▓▓▓
  50 │  ▓▓▓   ▓▓▓   ▓▓▓   ▓▓▓ ▓▓▓ ▓▓▓
  40 │  ▓▓▓   ▓▓▓   ▓▓▓   ▓▓▓ ▓▓▓ ▓▓▓
     └───S4────S5────S6────S7──S8──S9───S10(projected)
        44    79    84    92  87  90    ~85
```

> **Sprint 6 note, carried forward deliberately.** BLX-711 (guaranteed coded write-back) was estimated at 34 SP and consumed closer to 45. The estimate covered "call IM1 and handle errors"; the actual work was the durable queue, session ordering, idempotent replay, dead-lettering, reconciliation and the failover proof. The team's conclusion — recorded in ACT-014 below — was that any story whose acceptance criteria include a *guarantee* rather than a *behaviour* should be split, because guarantees are where the hidden work lives. This has held for every subsequent sprint.

---

## 4. Daily Standup — Notes for 02/02/2027

| Member | Yesterday | Today | Impediment |
|---|---|---|---|
| Backend Developer 1 (BE) | Closed BLX-B0118 (consent cached at scheduling), deployed to UAT | BLX-B0133 — moving the dispatch checkpoint to write before send | The state machine has 3 resume paths; needs a design review with the Tech Lead |
| Backend Developer 2 (BE) | Finished BLX-610 language variants, fixed BLX-B0124 | Waiting on BLX-605 review to start BLX-403 | BLX-B0136 blocked on scheduler timezone |
| Backend Developer 3 (BE) | Opened PR #312 for BLX-605 | Fixing BLX-B0129 (email write-back missing) | Awaiting second approval on PR #312 |
| Frontend Developer 1 (FE) | Built the exclusion-preview panel | Finishing BLX-608-7, then BLX-602 studio validation | Needs the final Figma for the exclusion breakdown |
| Frontend Developer 2 (FE) | Opened PR #315 for recall reporting | Fixing BLX-B0139 contrast validation | None |
| DevOps Engineer (DevOps) | Finished Azure Monitor alerts for campaign dispatch | Preparing the rollback rehearsal runbook | Needs a 2-hour UAT window — scheduled 14:00 today |
| QA Engineer 1 (QA) | Tested BLX-608, raised 2 defects | Continuing campaign testing across 6 exclusion scenarios | Needs test data for patients with Accessible Information Standard needs |
| QA Automation Engineer (QA) | Added 28 automated cases for the campaign pipeline | Running the nightly suite, analysing results | Nightly suite now 41 minutes — needs parallelising |
| Business Analyst (BA) | Completed spike BLX-613 (SNOMED April release) | Raising remap tickets, preparing pilot UAT scripts | Two pilot practices have not confirmed their UAT slots — escalated to PM |
| Clinical Safety Officer (CSO) | Reviewed and closed HAZ-009 following the BLX-B0118 fix | Reviewing BLX-B0129 — the record showing no contact evidence is a genuine safety concern, not just a data gap | None |

> Detailed technical discussions are deferred to after standup; blockers and open items are tracked in the `Project BLX` Teams channel, and alerts in `#blx-alerts`.

---

## 5. Open Impediments & Risks Being Tracked

| ID | Description | Impact | Opened | Owner | Action | Due |
|---|---|---|---|---|---|---|
| IMP-030 | AKS CronJob pods run in UTC; the BST transition shifts every scheduled campaign by an hour | BLX-B0136; affects all scheduled campaigns and recall waves twice a year | 30/01 | DevOps | Set `TZ=Europe/London` in the pod spec and review all 11 CronJobs; add a BST-transition test to the regression suite | 04/02 |
| IMP-031 | Two of the twelve pilot practices have not confirmed UAT participation slots | Risk to the R1 UAT sample being representative — both are TPP/SystmOne sites and the pilot would otherwise be EMIS-heavy | 29/01 | PM | PM escalating via the ICB Deployment Board; identifying two reserve TPP practices in parallel | 06/02 |
| IMP-032 | Nightly automation suite runs 41 minutes and is lengthening each sprint | Slow feedback loop | 27/01 | QA Automation | Parallelise by module across 3 runners; split the red-flag regression into its own always-on job | 12/02 |
| IMP-033 | No production-representative volume of Accessible Information Standard test data | BLX-608 exclusion paths are under-tested for the group most at risk of exclusion | 01/02 | BA | Generate synthetic AIS profiles covering large print, easy read, BSL and letter-only | 05/02 |
| RSK-018 | 11 working days to the pilot go-live with 2 High bugs remaining, one of them a duplicate-send defect | Possible pilot slip | 02/02 | PM | Absolute priority on BLX-B0133 and BLX-B0129; if unresolved by 12/02 → trigger the 1-week deferral plan | 12/02 |
| RSK-019 | Per-tenant rollback not yet rehearsed — only whole-release rollback | Batched practice migration in Wave 1 depends on being able to roll back one practice | 22/01 | DevOps | BLX-612, extended to cover single-tenant rollback | 03/02 |

---

## 6. Sprint 9 — Retrospective (held 22/01/2027)

### 6.1. What went well (Keep)
- Building the second clinical-system adapter (TPP SystmOne) took 40% of the effort of the first (EMIS), because the adapter abstraction from ADR-003 held. The architecture decision paid for itself within two sprints.
- Running the red-flag regression suite on every build — rather than as a release activity — caught two rule-evaluation defects the same day they were introduced.
- The Clinical Safety Officer joining sprint review rather than only the release gate meant three hazards were identified during the demo, not during UAT.

### 6.2. What did not go well (Problem)
| Problem | Impact | Root cause |
|---|---|---|
| BLX-B0118 (consent evaluated at scheduling, not dispatch) reached UAT | A Critical defect on a consent path — the exact class of defect that must not escape | The acceptance criteria said "check consent before sending" without specifying *when*. The developer read it as "before scheduling", which is a reasonable reading of an ambiguous sentence |
| 24 bugs raised in the sprint, 8 of them on consent and exclusion logic | QA overloaded; 6 SP carried over | Consent, communication preference, National Data Opt-Out and Accessible Information Standard interact in ways no single story described end to end |
| Two stories reached `Clinical Safety Check` on the last day of the sprint | The CSO could not review both; one carried over despite the code being complete | Clinical work was scheduled without regard to the CSO's 0.4 FTE availability |

### 6.3. Improvement Actions (Action Items)

| ID | Action | Owner | Due | Status |
|---|---|---|---|---|
| ACT-022 | Every acceptance criterion describing a check must state **when** the check occurs, not only that it occurs. Added to the Definition of Ready checklist | Business Analyst | Sprint 10 | ✅ Applied from BLX-608 |
| ACT-023 | Produce one decision table covering the full consent → preference → NDOO → communication-need evaluation order, referenced by every story that sends a message | BA + CSO | Sprint 10 | ✅ Published to Confluence, now the single source for all comms stories |
| ACT-024 | Schedule clinical-impact stories so that no more than 2 reach `Clinical Safety Check` in the final 3 days of a sprint; enforced by the WIP limit of 4 on that column | Scrum Master | Sprint 10 | ✅ Applied |
| ACT-025 | Add a BST/GMT transition case to the scheduler regression suite | QA Automation | Sprint 11 | 🟡 In progress, expected 12/02 |

### 6.4. Follow-up on Action Items from Previous Sprints
| ID | From sprint | Action | Status |
|---|---|---|---|
| ACT-014 | S6 | Split any story whose acceptance criteria contain a *guarantee* rather than a *behaviour* | ✅ Done, added to the Definition of Ready |
| ACT-016 | S7 | Grant PR-review rights to 2 senior developers instead of only the Tech Lead | ✅ Configured in GitHub |
| ACT-017 | S7 | Reduce pipeline time from 16 minutes to < 10 minutes | ✅ Done (8 min 40 sec) via .NET build caching and parallel test shards |
| ACT-019 | S8 | Automated UAT data-reset job restoring a synthetic snapshot nightly | ✅ Done |
| ACT-020 | S8 | Dedicated IM1 sandbox environment per clinical system | 🟡 EMIS done; TPP sandbox access still pending with the supplier — moved to S11 |

---

## 7. Product Backlog — Top Priorities After Sprint 10

| Key | Summary | Epic | SP | Priority | Release |
|---|---|---|---|---|---|
| BLX-501 | [M05] Browser-based video consultation with automatic degradation to audio | BLX-E05 | 21 | Highest | R2 |
| BLX-502 | [M05] Web chat with bounded conversation lifecycle and transcript filing | BLX-E05 | 13 | Highest | R2 |
| BLX-503 | [M05] Consultation-type SNOMED coding and recording policy enforcement | BLX-E05 | 8 | Highest | R2 |
| BLX-801 | [M08] Multi-scope dashboards (practice / PCN / Place / ICB) with suppression | BLX-E08 | 21 | Highest | R2 |
| BLX-803 | [M08] Module adoption telemetry — deployed vs adopted, day-30 exceptions | BLX-E08 | 13 | **Highest** | R2 |
| BLX-1101 | [M11] Self-service tenant provisioning with a gating readiness check | BLX-E11 | 21 | Highest | R2 |
| BLX-1102 | [M11] Configuration inheritance National → ICB → PCN → Practice, with locked settings | BLX-E11 | 13 | Highest | R2 |
| BLX-1103 | [M11] Partial deployment as a first-class state, with staged-adoption presets | BLX-E11 | 13 | High | R2 |
| BLX-1004 | [M10] Consent-bounded cross-organisation access, failing closed | BLX-E10 | 21 | Highest | R2 |
| BLX-1001 | [M10] Partner organisations as first-class tenants | BLX-E10 | 13 | High | R2 |

---

## 8. Tracking Metrics (Sprint Metrics)

| Metric | S8 | S9 | S10 (through D7) | Target |
|---|---:|---:|---:|---|
| Velocity (SP) | 87 | 90 | 48 (projected 85) | ≥ 88 |
| Commitment completion rate | 95% | 94% | — | ≥ 90% |
| Bugs raised in sprint | 31 | 24 | 21 | ≤ 20 |
| Bugs escaped to UAT | 6 | 4 | 2 | ≤ 3 |
| **Defects with a clinical impact** | 3 | 2 | 2 | **0** |
| **Open hazards rated Unacceptable** | 0 | 0 | 0 | **0** |
| Average lead time (Ready→Done) | 5.6 days | 4.9 days | 4.4 days | ≤ 5 days |
| PR wait-for-review time | 1.6 days | 0.9 days | 0.8 days | ≤ 1 day |
| Unit test coverage | 79% | 82% | 84% | ≥ 80% |
| **IM1 write success rate (UAT)** | 99.1% | 99.6% | 99.7% | **≥ 99.5%** |
| Accessibility violations at build | 4 | 1 | 0 | 0 |
| Pipeline build time | 11.2 min | 8.9 min | 8.7 min | ≤ 10 min |
| DEV deploys per sprint | 38 | 44 | 31 | — |
| Pipeline failure rate | 11% | 7% | 6% | ≤ 10% |

> **The two metrics the Steering Committee reads first** are *defects with a clinical impact* (target 0, currently 2) and *IM1 write success rate* (target ≥ 99.5%, currently 99.7%). Velocity is reported but is not a release gate; neither of those two is negotiable.
