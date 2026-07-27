# SPRINT BOARD — PROJECT BIO

| Item | Content |
|---|---|
| Document ID | BIO-SPB-001 |
| Current sprint | **Sprint 9** (12/01 – 23/01/2027) |
| Sprint Goal | Complete the Medication Delivery & Fulfilment module and courier dispatch generation, and move Release R1 to a go-live-ready state |
| Tool | Jira Cloud — Board `BIO Scrum Board` |
| Scrum Master | Scrum Master / Project Manager, Project BIO |
| Report cut-off date | 23/01/2027 |

---

## 1. Jira Board Configuration

### 1.1. Columns and WIP Limits

| Column | Jira status | WIP Limit | Definition |
|---|---|---|---|
| **Backlog** | `Backlog` | — | Not yet pulled into a sprint |
| **Ready for Dev** | `Ready for Dev` | 15 | Meets Definition of Ready, estimated |
| **In Progress** | `In Progress` | 8 | In development — max 1 primary story per developer |
| **Code Review** | `Code Review` | 6 | PR opened on Bitbucket, awaiting 2 approvals |
| **Ready for QA** | `Ready for QA` | 10 | Merged to `develop`, deployed to DEV |
| **In QA** | `In QA` | 6 | QA testing on UAT |
| **Done** | `Done` | — | All acceptance criteria pass, meets Definition of Done |
| **Blocked** | `Blocked` (dedicated swimlane) | — | Impediment present, with a linked blocker ticket |

> Board type: **Scrum**, 2-week sprints. Jira project key **BIO**.

### 1.2. Swimlanes
1. 🔴 **Blocked** — displayed at the top, reviewed at the start of every standup
2. 🟠 **Bugs (Critical/High)** — prioritized above stories
3. 🔵 **Stories** — grouped by Epic
4. ⚪ **Technical tasks & Spikes**

### 1.3. Quick Filters
`Only mine` · `Has high-risk label` · `Carry-over from previous sprint` · `Awaiting business input` · `Needs Tech Lead review`

---

## 2. Sprint 9 — Sprint Backlog

### Sprint Goal
> Complete generation and validation of the nationwide medication delivery dispatch batches to courier partners, close all Critical/High defects for R1, and reach Release Candidate status for the go-live on 31/01/2027.

**Sprint Capacity**
| Role | People | Working days | Less leave/meetings | Effective capacity (hrs) |
|---|---|---|---|---|
| Backend | 4 | 10 | −1.5/person | 272 |
| Frontend | 3 | 10 | −1.5/person | 204 |
| QA | 3 | 10 | −1/person | 216 |
| DevOps | 1 | 10 | −2 | 64 |
| BA | 1 | 10 | −3 | 56 |
| **Total** | **12** | | | **812 hrs** |

**Committed**: 91 Story Points | **Velocity of last 3 sprints**: 88, 95, 102 → average 95

---

### 2.1. Sprint 9 Work Board

| Key | Type | Summary | SP | Assignee | Status | Notes |
|---|---|---|---|---|---|---|
| **BIO-512** | Story | [M05] Generate nationwide medication delivery dispatch batches for courier partners | 21 | Backend Developer 1 (BE) | 🔵 In QA | Sub-tasks 5/6 done |
| BIO-512-1 | Sub-task | Build delivery-order generation engine from courier template | 5 | Backend Developer 1 | ✅ Done | |
| BIO-512-2 | Sub-task | Map delivery payload fields — order & recipient (set 1) | 5 | Backend Developer 1 | ✅ Done | |
| BIO-512-3 | Sub-task | Map delivery payload fields — items, prescription & tracking (set 2) | 5 | Backend Developer 2 (BE) | ✅ Done | |
| BIO-512-4 | Sub-task | Digitally sign the dispatch manifest with the facility certificate | 3 | Backend Developer 2 | ✅ Done | |
| BIO-512-5 | Sub-task | Batch job processing 60,000 delivery orders | 3 | Backend Developer 1 | ✅ Done | Measured at 22 minutes |
| BIO-512-6 | Sub-task | UI to create & download a dispatch batch | 3 | Frontend Developer 1 (FE) | 🟡 In Progress | |
| **BIO-513** | Story | [M05] Pre-validation of 42 rules before dispatch to the courier | 13 | Backend Developer 2 (BE) | 🟢 Code Review | PR #284, 1/2 approvals |
| BIO-513-1 | Sub-task | Configurable rule engine | 5 | Backend Developer 2 | ✅ Done | |
| BIO-513-2 | Sub-task | Implement the 42 validation rules | 5 | Backend Developer 2 | ✅ Done | |
| BIO-513-3 | Sub-task | Error-list screen + link to open the order | 3 | Frontend Developer 2 (FE) | 🟢 Code Review | PR #287 |
| **BIO-514** | Story | [M05] Import and process delivery-status responses from the courier | 8 | Backend Developer 1 (BE) | 🟡 In Progress | |
| **BIO-515** | Story | [M05] Generate a return/refund adjustment when the courier rejects or returns an order | 5 | Backend Developer 3 (BE) | ⚪ Ready for Dev | Depends on BIO-514 |
| **BIO-516** | Story | [M05] Periodic delivery reconciliation report against courier settlement | 8 | Frontend Developer 1 (FE) | ⚪ Ready for Dev | |
| **BIO-517** | Story | [M01] Degraded mode when the eKYC / identity provider is unavailable | 5 | Backend Developer 3 (BE) | ✅ Done | |
| **BIO-518** | Task | Configure CloudWatch alarms for the medication delivery flow | 3 | DevOps Engineer (DevOps) | ✅ Done | |
| **BIO-519** | Task | Rehearse Release R1 rollback on the UAT environment | 5 | DevOps Engineer (DevOps) | 🟡 In Progress | Scheduled: 20/01 |
| **BIO-520** | Spike | Investigate the new courier API format expected to take effect Q3/2027 | 3 | Business Analyst (BA) | ✅ Done | Conclusion: only 3 new fields; the current engine already supports them |
| **BIO-B0142** | 🐛 Bug | [Critical] Delivery fee wrongly charged to Premium subscribers (delivery should be included/free) | 5 | Backend Developer 3 (BE) | ✅ Done | Fixed in PR #279 |
| **BIO-B0148** | 🐛 Bug | [High] Timeout on courier serviceability/rate lookup during the 8:00–9:00 peak | 3 | DevOps Engineer (DevOps) | ✅ Done | Increased connection pool + circuit breaker |
| **BIO-B0151** | 🐛 Bug | [High] Dispatch manifest missing the cold-chain flag for temperature-sensitive medicines | 3 | Backend Developer 2 (BE) | 🔵 In QA | |
| **BIO-B0155** | 🐛 Bug | [High] Confirming a delivery order twice creates two duplicate order-version records | 5 | Backend Developer 4 (BE) | 🟡 In Progress | Root cause: missing optimistic lock |
| **BIO-B0159** | 🐛 Bug | [Medium] Daily delivery-order sequence does not reset at 00:00 for the East Malaysia (Kuching) hub | 2 | Backend Developer 3 (BE) | 🔴 Blocked | Cron job timezone — awaiting config confirmation from DevOps |
| **BIO-B0161** | 🐛 Bug | [Medium] Excel export of the revenue report renders special characters incorrectly (font/encoding) | 2 | Frontend Developer 2 (FE) | ⚪ Ready for Dev | |

**Total committed SP**: 91 | **Done**: 47 | **In progress**: 36 | **Not started**: 8

---

### 2.2. Board Status as of 20/01/2027 (day 7/10)

```
┌─────────────┬──────────────┬──────────────┬──────────────┬─────────────┬──────────┬──────────┐
│  BACKLOG    │ READY FOR DEV│ IN PROGRESS  │ CODE REVIEW  │ READY FOR QA│  IN QA   │   DONE   │
│             │   (WIP 15)   │   (WIP 8)    │   (WIP 6)    │  (WIP 10)   │ (WIP 6)  │          │
├─────────────┼──────────────┼──────────────┼──────────────┼─────────────┼──────────┼──────────┤
│ BIO-521     │ BIO-515  [5] │ BIO-514  [8] │ BIO-513 [13] │             │BIO-512   │BIO-517[5]│
│ BIO-522     │ BIO-516  [8] │ BIO-519  [5] │ BIO-513-3[3] │             │    [21]  │BIO-518[3]│
│ BIO-523     │ BIO-B0161[2] │ BIO-B0155[5] │              │             │BIO-B0151 │BIO-520[3]│
│ ...(47 items)│             │ BIO-512-6[3] │              │             │    [3]   │BIO-B0142 │
│             │              │              │              │             │          │    [5]   │
│             │              │              │              │             │          │BIO-B0148 │
│             │              │              │              │             │          │    [3]   │
├─────────────┴──────────────┴──────────────┴──────────────┴─────────────┴──────────┴──────────┤
│ 🔴 BLOCKED SWIMLANE                                                                            │
│ BIO-B0159 [2] — Awaiting DevOps confirmation of the CronJob timezone config on the EKS cluster │
│               (since 18/01, 2 days)                                                            │
└──────────────────────────────────────────────────────────────────────────────────────────────┘

Current WIP: In Progress 4/8 ✅ · Code Review 2/6 ✅ · In QA 2/6 ✅
```

---

### 2.3. Burndown Chart — Sprint 9

```
SP remaining
 100 │●
     │ ╲
  90 │  ●╲ ─ ─ ─ ─ ideal line
     │   ╲ ╲
  80 │    ● ╲
     │     ╲ ╲
  70 │      ●─╲
     │       ╲ ╲
  60 │        ●╲╲
     │          ╲╲
  50 │           ●╲
     │            ╲╲
  44 │             ●━━ actual (currently: 44 SP remaining)
     │              ╲╲
  30 │               ╲╲
     │                ╲╲
  20 │                 ╲╲
     │                  ╲╲
  10 │                   ╲╲
     │                    ╲╲
   0 └──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──►
      D1 D2 D3 D4 D5 D6 D7 D8 D9 D10

Assessment: closely tracking the ideal line, slightly behind by ~4 SP.
Main risks: BIO-516 (8 SP) not yet started, and BIO-B0155 is more complex than estimated.
```

---

## 3. Sprint History & Velocity

| Sprint | Committed (SP) | Completed (SP) | Carry-over | Completion rate | Bugs raised | Notes |
|---|---:|---:|---:|---:|---:|---|
| S4 | 55 | 47 | 8 | 85% | 12 | First sprint, team still ramping up |
| S5 | 60 | 52 | 8 | 87% | 18 | Courier/logistics integration harder than expected |
| S6 | 62 | 55 | 7 | 89% | 15 | |
| S7 | 95 | 89 | 6 | 94% | 27 | Team at full size, HL7 FHIR complex |
| S8 | 88 | 82 | 6 | 93% | 31 | Performance test round 1 surfaced many bugs |
| S9 | 91 | *(in progress)* | — | — | 24 (through D7) | |

**Average velocity of last 3 sprints**: 95 SP
**Trend**: stable since S7 after the team reached full staffing and became familiar with the domain

```
Velocity
 100 │                    ▓▓▓
  90 │                 ▓▓▓▓▓▓ ▓▓▓
  80 │                 ▓▓▓▓▓▓ ▓▓▓ ▓▓▓
  70 │                 ▓▓▓▓▓▓ ▓▓▓ ▓▓▓
  60 │ ▓▓▓ ▓▓▓ ▓▓▓     ▓▓▓▓▓▓ ▓▓▓ ▓▓▓
  50 │ ▓▓▓ ▓▓▓ ▓▓▓     ▓▓▓▓▓▓ ▓▓▓ ▓▓▓
  40 │ ▓▓▓ ▓▓▓ ▓▓▓     ▓▓▓▓▓▓ ▓▓▓ ▓▓▓
     └──S4──S5──S6──────S7───S8───S9(projected)
        47  52  55      89   82   ~85
```

---

## 4. Daily Standup — Notes for 20/01/2027

| Member | Yesterday | Today | Impediment |
|---|---|---|---|
| Backend Developer 1 (BE) | Completed the XML/delivery batch job, ran a test over 60k orders in 22 minutes | Started BIO-514 importing courier responses | No real sample response file yet from the courier — BA is sourcing one |
| Backend Developer 2 (BE) | Finished the 42 pre-validation rules, opened PR #284 | Fixing BIO-B0151 (missing cold-chain flag) | Awaiting Tech Lead review of PR #284 |
| Backend Developer 3 (BE) | Finished fixing BIO-B0142, deployed to UAT | Waiting on BIO-514 to start BIO-515 | BIO-B0159 blocked on timezone |
| Backend Developer 4 (BE) | Investigated BIO-B0155, confirmed missing optimistic lock | Implementing version column + retry logic | None |
| Frontend Developer 1 (FE) | Laid out the dispatch-batch creation screen | Finishing BIO-512-6, starting BIO-516 | Needs updated Figma for the reconciliation screen |
| Frontend Developer 2 (FE) | Built the validation error-list screen, opened PR #287 | Fixing BIO-B0161 Excel font issue | None |
| DevOps Engineer (DevOps) | Finished CloudWatch alarms for the delivery flow | Preparing the rollback rehearsal runbook | Needs a 2-hour window on UAT — scheduled for 14:00 today |
| QA Engineer 1 (QA) | Tested BIO-512, found 2 minor bugs | Continuing dispatch testing with 200 varied orders | Needs test data covering cold-chain / controlled-medicine cases |
| QA Engineer 2 (QA) | R1 regression round 1: 412/430 pass | Retesting BIO-B0151, running regression round 2 | None |
| QA Automation Engineer (QA) | Added 34 automated test cases for the delivery flow | Running nightly, analyzing results | Nightly suite now takes 48 minutes, needs optimization |
| Business Analyst (BA) | Completed spike BIO-520 | Sourcing a sample courier response file, preparing UAT scripts | Courier partner integration contact has not responded — escalated to PM |

> Detailed technical discussions are deferred to after standup; blockers and open items are tracked in `#fev3r-dev` and alerts in `#fev3r-alerts` on Slack.

---

## 5. Open Impediments & Risks Being Tracked

| ID | Description | Impact | Opened | Owner | Action | Due |
|---|---|---|---|---|---|---|
| IMP-021 | No sample delivery-status response file yet from the courier partner | Blocks BIO-514, BIO-515 (13 SP) | 18/01 | PM | PM contacting the courier partner directly; in parallel, generating a sample file from the API spec | 21/01 |
| IMP-022 | CronJobs on EKS run in UTC, not Asia/Kuala_Lumpur | BIO-B0159, affects all end-of-day jobs | 18/01 | DevOps | Set the `TZ` variable in the pod spec, review all 14 CronJobs | 21/01 |
| IMP-023 | Nightly automation suite runs 48 minutes, progressively slower | Slow feedback loop | 15/01 | QA Automation | Parallelize by module, use 3 runners | 27/01 |
| RSK-014 | Only 6 working days before Release R1 with 3 High bugs remaining | Possible go-live slip | 20/01 | PM | Absolute priority on High bugs; if not resolved by 26/01 → trigger the 1-week deferral plan | 26/01 |
| RSK-015 | Rollback not yet rehearsed on a PROD-like environment | Risk at go-live | 12/01 | DevOps | BIO-519, executed 20/01 | 20/01 |

---

## 6. Sprint 8 — Retrospective (held 09/01/2027)

### 6.1. What went well (Keep)
- Pair programming on the HL7 FHIR integration noticeably reduced the bug count versus Sprint 7.
- Running performance tests early in Sprint 8 (instead of at the end of the project) caught the connection-pool issue before it became a real incident.
- Daily standup stayed within 15 minutes after adopting the "detailed issues discussed after standup" rule.

### 6.2. What did not go well (Problem)
| Problem | Impact | Root cause |
|---|---|---|
| 31 bugs raised in the sprint — the highest ever | QA overloaded, 6 SP had to carry over | The subscription/billing stories had many business rules whose edge cases were not fully described in the acceptance criteria |
| PRs stalled an average of 1.8 days awaiting review | Extended lead time | The Tech Lead was a bottleneck; every PR waited on a single reviewer |
| The UAT environment became "dirty" with data after each test run | QA lost time cleaning up | No automated data-reset mechanism yet |

### 6.3. Improvement Actions (Action Items)

| ID | Action | Owner | Due | Status |
|---|---|---|---|---|
| ACT-018 | BA to add a "decision table" for every story with ≥ 3 business rules, reviewed with QA before moving to Ready for Dev | Business Analyst | Sprint 9 | ✅ Applied since BIO-512 |
| ACT-019 | Grant PR-review rights to 2 senior developers instead of only the Tech Lead; Tech Lead review mandatory only for PRs touching security/architecture | Solution Architect / Tech Lead | 13/01 | ✅ Configured in Bitbucket |
| ACT-020 | Build an automated UAT data-reset job running daily at 22:00, restoring from a standard snapshot | DevOps Engineer | Sprint 9 | 🟡 In progress, expected 22/01 |
| ACT-021 | Add a "3 amigos" step (BA + Dev + QA) during refinement for stories ≥ 13 SP | Scrum Master | Sprint 9 | ✅ Applied |

### 6.4. Follow-up on Action Items from Previous Sprints
| ID | From sprint | Action | Status |
|---|---|---|---|
| ACT-012 | S6 | Write a standard PR-review checklist | ✅ Done, added to the Bitbucket PR template |
| ACT-014 | S7 | Automate smoke tests after each DEV deploy | ✅ Done |
| ACT-015 | S7 | Reduce build-pipeline time from 14 minutes to < 8 minutes | ✅ Done (7 min 20 sec) via Gradle build cache |
| ACT-016 | S7 | Set up a dedicated test environment for the HL7 FHIR integration | 🟡 Not finished, moved to S9 |

---

## 7. Product Backlog — Top Priorities After Sprint 9

| Key | Summary | Epic | SP | Priority | Release |
|---|---|---|---|---|---|
| BIO-801 | [M08] Auto-generate revenue-recognition entries from subscription transactions | BIO-E08 | 21 | Highest | R2 |
| BIO-802 | [M08] General ledger & subsidiary account ledgers | BIO-E08 | 13 | Highest | R2 |
| BIO-803 | [M08] Period-end accounting close | BIO-E08 | 8 | Highest | R2 |
| BIO-804 | [M08] Consolidated MFRS financial reporting across entities & regions | BIO-E08 | 21 | High | R2 |
| BIO-805 | [M08] Fixed-asset management & depreciation | BIO-E08 | 13 | High | R2 |
| BIO-901 | [M09] Corporate onboarding: contract → employee enrolment → eligibility workflow | BIO-E09 | 21 | High | R2 |
| BIO-902 | [M09] Multi-level approval for corporate contracts by value threshold | BIO-E09 | 13 | High | R2 |
| BIO-1001 | [M10] Multi-tenant employer analytics workspace & data segregation | BIO-E10 | 13 | High | R2 |
| BIO-1002 | [M10] Utilization drill-down & export (CSV/PDF) | BIO-E10 | 13 | Medium | R2 |
| BIO-1009 | [M10] Aggregate, de-identified health-risk cohort reporting for HR | BIO-E10 | 13 | High | R2 |

---

## 8. Tracking Metrics (Sprint Metrics)

| Metric | S7 | S8 | S9 (through D7) | Target |
|---|---:|---:|---:|---|
| Velocity (SP) | 89 | 82 | 47 (projected 85) | ≥ 90 |
| Commitment completion rate | 94% | 93% | — | ≥ 90% |
| Bugs raised in sprint | 27 | 31 | 24 | ≤ 20 |
| Bugs escaped to UAT | 5 | 7 | 3 | ≤ 3 |
| Average lead time (Ready→Done) | 5.2 days | 5.8 days | 4.6 days | ≤ 5 days |
| PR wait-for-review time | 1.4 days | 1.8 days | 0.7 days | ≤ 1 day |
| Unit test coverage | 78% | 81% | 83% | ≥ 80% |
| Pipeline build time | 9.5 min | 7.3 min | 7.2 min | ≤ 8 min |
| DEV deploys per sprint | 34 | 41 | 29 | — |
| Pipeline failure rate | 12% | 8% | 6% | ≤ 10% |
