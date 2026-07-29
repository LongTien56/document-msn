# BUG REPORT — PROJECT BLX (PACO Platform 3.0)

| Item | Content |
|---|---|
| Document ID | BLX-BUG-001 |
| Reporting period | Release R1 — 25/01 to 05/02/2027 |
| Tool | Jira Cloud — Projects **`PACO`** (operational) and **`PAC2`** (active dev), Issue type `Bug` — `https://blinxsolutions.atlassian.net` |
| Prepared by | QA Lead, Project BLX |
| Clinical review | Clinical Safety Officer (all defects with `Clinical Impact ≥ Medium`) |
| Date prepared | 05/02/2027 |

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; infrastructure **AWS** (not Azure). Priority scheme confirmed: **P1** (Critical), **P2** (High), **P3** (Medium). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. Defect Classification Conventions

### 1.1. Severity — assessed by QA

| Level | Definition | Example in the BLX/PACO context |
|---|---|---|
| **S1 — Blocker** | Fully blocks testing or operations; no temporary workaround | Cannot sign in; the entire submission flow is blocked |
| **S2 — Critical** | Affects patient safety, causes data loss or corruption, or breaches data protection | A clinical write is lost without alerting; a booking confirmation sent for an appointment that does not exist; a message sent to a patient who has withdrawn consent; one tenant's data visible to another |
| **S3 — Major** | A core function is wrong but a workaround exists | Campaign report figures wrong; recall cohort includes patients already seen |
| **S4 — Minor** | A secondary function is wrong with limited impact | Wrong date format displayed; a misspelled UI label |
| **S5 — Trivial** | Cosmetic, no functional impact | Misaligned spacing; a colour that does not match the design system |

### 1.2. Priority — decided by PM / Tech Lead

| Level | Handling requirement |
|---|---|
| **P1 — Immediate** | Fix now, pause other work. SLA: 4 hours |
| **P2 — High** | Fix within the current sprint. SLA: 2 working days |
| **P3 — Medium** | Fix in the next sprint. SLA: 10 working days |
| **P4 — Low** | Move to backlog, fix when time permits |

**Note**: Severity ≠ Priority. An S2 defect in a not-yet-enabled module may be P3; an S4 defect visible to every patient on the front door may be P2.

### 1.3. Clinical Impact — assessed by the Clinical Safety Officer

| Level | Meaning | Consequence |
|---|---|---|
| **High** | Could cause or contribute to patient harm | Blocks the release regardless of severity or schedule. Requires a Hazard Log entry and CSO sign-off to close |
| **Medium** | Could contribute to a clinical error under specific conditions | Requires a Hazard Log entry; must be closed before release |
| **Low** | Touches a clinical workflow but cannot plausibly contribute to harm | CSO informed; no Hazard Log entry required |
| **None** | No clinical workflow involved | Standard handling |

> **A defect with Clinical Impact ≥ Medium is never traded against a release date.** This is the one escalation path in the project that does not go through the PM — the CSO can hold a release directly.

### 1.4. Root Cause
`CODE` · `CONFIG` · `DATA` · `REQUIREMENT` (missing/ambiguous requirement) · `ENVIRONMENT` · `THIRD_PARTY` · `DESIGN`

### 1.5. Jira defect status workflow

```
New ──► Triaged ──► In Progress ──► Code Review ──► Ready for Retest
                                                          │
                                                          ▼
                                                     In Retest
                                                    ╱    │    ╲
                                            Verified  Reopened  (not reproduced)
                                                │         │           │
                                                ▼         ▼           ▼
                                    Clinical Safety   In Progress  Cannot Reproduce
                                        Check                          │
                                          │                            ▼
From Triaged it can move directly to:     ▼                         Closed
  Rejected / Duplicate / Won't Fix     Closed
  / Deferred ──────────────────────────►
```
*The `Clinical Safety Check` step applies only to defects with `Clinical Impact ≥ Medium`.*

---

## 2. Release R1 Defect Overview

### 2.1. Statistics by severity

| Severity | Newly found | Closed | In progress | Deferred | Outstanding |
|---|---:|---:|---:|---:|---:|
| S1 — Blocker | 3 | 3 | 0 | 0 | **0** |
| S2 — Critical | 16 | 16 | 0 | 0 | **0** |
| S3 — Major | 41 | 38 | 2 | 1 | **2** |
| S4 — Minor | 56 | 46 | 4 | 6 | **4** |
| S5 — Trivial | 27 | 13 | 3 | 11 | **3** |
| **Total** | **143** | **116** | **9** | **18** | **9** |

### 2.2. Statistics by clinical impact

| Clinical Impact | Found | Closed | Outstanding |
|---|---:|---:|---:|
| High | 4 | 4 | **0** |
| Medium | 11 | 11 | **0** |
| Low | 23 | 21 | 2 |
| None | 105 | 80 | 7 |

**All 15 defects with Clinical Impact ≥ Medium are closed and countersigned by the Clinical Safety Officer.** This is the primary release gate.

### 2.3. Distribution by module

```
M07 Clinical System Interoperability  ████████████████████████████  34  (23.8%)
M06 Communications Hub                ████████████████████          24  (16.8%)
M02 Online Consultation & Triage      █████████████████             21  (14.7%)
M04 Appointment Self-Booking          ███████████████               18  (12.6%)
M03 RocketBar & Quick Forms           ████████████                  15  (10.5%)
M01 Digital Front Door & Identity     ██████████                    12   (8.4%)
Platform / Auth                       ███████                        8   (5.6%)
Performance                           █████                          6   (4.2%)
Security                              ████                           5   (3.5%)
```

M07 leading the count is expected and, in a sense, reassuring: it is the highest-risk module, it received the deepest testing, and 34 defects found in test is 34 defects not found in a patient record. What matters is the split — 9 of the 34 carried a clinical impact, and all 9 are closed.

### 2.4. Distribution by root cause

| Root cause | Count | Share | Assessment |
|---|---:|---:|---|
| CODE | 68 | 47.6% | Mostly unhandled edge cases and concurrency |
| REQUIREMENT | 31 | 21.7% | **Over threshold** — acceptance criteria not fully describing *when* a rule applies, concentrated in M06 |
| CONFIG | 19 | 13.3% | Timezone, connection pools, scheduler configuration |
| THIRD_PARTY | 13 | 9.1% | **The most instructive group** — EMIS and TPP behaviour differing from their documented behaviour (see §5.1) |
| DATA | 8 | 5.6% | Incomplete reference data (SNOMED bindings, ODS directory, service directory) |
| DESIGN | 4 | 2.8% | UI designs not covering error and degraded states |

### 2.5. Weekly trend

```
Defects
 40 │              ▓▓
 35 │           ▓▓ ▓▓
 30 │        ▓▓ ▓▓ ▓▓
 25 │        ▓▓ ▓▓ ▓▓ ▓▓
 20 │     ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ░░
 15 │  ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ░░
 10 │  ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ░░ ░░
  5 │  ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ░░ ░░
    └──W1─W2─W3─W4─W5─W6─W7─W8──►
       11  16  22  29  37  16  8  4
       ▓ = newly found    ░ = stabilisation phase
```
The week-5 peak (37 defects) coincides with the M06 Communications Hub integration phase — the module where consent, communication preference, National Data Opt-Out and Accessible Information Standard needs interact. The drop from week 6 followed publication of the consent decision table (ACT-023).

### 2.6. Quality metrics

| Metric | Value | Target | Assessment |
|---|---|---|---|
| Defect density | 0.39 defects/story point | ≤ 0.50 | ✅ |
| Defect escape rate to UAT | 6.3% (9/143) | ≤ 10% | ✅ |
| Mean time to fix S1/S2 | 5.8 hours | ≤ 8 hours | ✅ |
| Mean time to fix S3 | 1.9 days | ≤ 2 days | ✅ |
| Reopen rate | 7.7% (11/143) | ≤ 10% | ✅ |
| "Cannot reproduce" rate | 3.5% (5/143) | ≤ 5% | ✅ |
| Share of REQUIREMENT defects | 21.7% | ≤ 15% | 🔴 **Over threshold — see §5.1** |
| **Defects with Clinical Impact ≥ Medium outstanding** | **0** | **0** | ✅ |
| **Clinical-impact defects that escaped to UAT** | 2 | 0 | 🔴 **Over threshold — both closed, but the target is zero** |

---

## 3. Detailed Representative Defects

---

### 🔴 BLX-B0091 — Write intents marked ACKNOWLEDGED with no entry in the patient record

| Field | Value |
|---|---|
| **Key** | BLX-B0091 |
| **Summary** | [M07] Adapter treats an EMIS HTTP 202 as an acknowledgement; intents complete with no record entry created |
| **Severity** | S2 — Critical |
| **Priority** | P1 — Immediate |
| **Clinical Impact** | **High** |
| **Hazard Reference** | HAZ-005 |
| **Module** | M07 — Clinical System Interoperability |
| **Environment Found** | UAT (surfaced by the daily reconciliation job, **not** by a test case) |
| **Build** | `paco-writeback-service:3.0.0-rc1` (commit `4b81e07`) |
| **Reporter** | QA Automation Engineer |
| **Assignee** | Backend Developer 1 |
| **Sprint** | Sprint 7 |
| **Date found** | 14/12/2026 02:14 (reconciliation run) |
| **Date closed** | 15/12/2026 11:40 |
| **Related test case** | TC-M07-040 (extended as a result) |
| **Related user story** | BLX-711 |

**Description**
Under sustained load, the EMIS interface returns HTTP `202 Accepted` for a subset of write requests, meaning *"queued for asynchronous processing"* — not *"written to the record"*. The adapter treated any 2xx response as an acknowledgement and moved the intent to `ACKNOWLEDGED`. Where EMIS subsequently failed to complete the queued write, the entry never appeared in the patient record and **PACO believed it had succeeded**.

This is precisely the failure mode the write-back architecture exists to prevent: not a write that fails loudly, but a write that succeeds in our records and does not exist in theirs.

**How it was found**
Not by a test case. The daily reconciliation job (TC-M07-058) compares intents to acknowledgements — that comparison passed, because the intents *were* acknowledged. It was found when the job was extended to also read back a sample of written entries from the clinical system and found 31 of 4,102 sampled entries absent.

**Steps to reproduce**
1. Drive the EMIS sandbox above 40 concurrent write requests
2. Observe that a proportion of responses return `202 Accepted` rather than `200 OK`
3. Check the corresponding intents in PACO → state `ACKNOWLEDGED`
4. Read the patient record back from EMIS → no entry for those intents

**Expected result**: an intent only reaches `ACKNOWLEDGED` when the clinical system confirms the entry exists, returning its own record identifier
**Actual result**: intents reached `ACKNOWLEDGED` on a 202 with no record identifier

**Reproduction frequency**: 8/10 under load; 0/10 at low concurrency — which is why sprint-level testing never caught it

**Impact**
- 31 of 4,102 sampled UAT write intents (0.76%) had no corresponding record entry
- At estate scale this would be roughly 94,000 lost clinical entries per year, none of them alerted
- Directly breaches architecture principle AP-02 and the DCB0129 safety claim

**Root Cause**: `THIRD_PARTY` + `CODE`
The adapter's success predicate was `response.IsSuccessStatusCode`, which is true for 202. The EMIS interface documentation describes 200 and error codes; the 202 behaviour under load is not documented. The defect is ours regardless: **a write is only acknowledged when the downstream system says the record exists, not when it says it has heard us.**

```csharp
// Defective
if (response.IsSuccessStatusCode)
    return WriteResult.Acknowledged(response.RecordRef);   // RecordRef is null on 202

// Fixed
if (response.StatusCode == HttpStatusCode.OK && !string.IsNullOrEmpty(response.RecordRef))
    return WriteResult.Acknowledged(response.RecordRef);

if (response.StatusCode == HttpStatusCode.Accepted)
    return WriteResult.PendingConfirmation(response.PollUrl);  // NOT acknowledged

return WriteResult.Failed(response);
```

**Resolution**
- An acknowledgement now requires **both** a 200 and a non-empty clinical-system record reference. Nothing else counts
- Added a new intent state `PENDING_CONFIRMATION` for 202 responses, with polling against the clinical system until the entry is confirmed or the poll window expires (then `FAILED` and alerted)
- Extended the reconciliation job to **read back a 2% sample of written entries** from the clinical system daily, not merely compare internal states. This is now permanent
- Added an alert on any intent sitting in `PENDING_CONFIRMATION` for more than 10 minutes
- Repaired the 31 affected UAT intents by replay; all confirmed present afterwards
- Reviewed the TPP adapter for the same class of assumption — TPP returns 201 with a record reference, so it was unaffected, but the same strict predicate was applied

**Commit**: `paco-service-clinical-integration` — PR #268, commit `9c2e441`
**Status**: ✅ Verified & Closed · **CSO countersigned 15/12/2026**

**Lesson learned**
The reconciliation job was checking our own bookkeeping against itself. A system that reconciles its internal state against its internal state will always balance. The permanent fix is not the code change — it is that reconciliation now reads back from the authoritative system. That change was made a standing requirement in FR-M07-003 and is the reason TC-M07-058 exists in its current form.

---

### 🔴 BLX-B0104 — Booking confirmation sent before the clinical system acknowledged

| Field | Value |
|---|---|
| **Key** | BLX-B0104 |
| **Summary** | [M04] Confirmation SMS dispatched on request submission, not on clinical-system acknowledgement |
| **Severity** | S2 — Critical |
| **Priority** | P1 — Immediate |
| **Clinical Impact** | **High** |
| **Hazard Reference** | HAZ-003 |
| **Module** | M04 — Appointment Self-Booking |
| **Environment Found** | UAT |
| **Build** | `paco-service-appointments:3.0.0-rc2` |
| **Reporter** | QA Engineer |
| **Date found** | 08/01/2027 |
| **Date closed** | 08/01/2027 15:50 |

**Description**
The confirmation message was dispatched from the booking request handler rather than from the acknowledgement handler. When the clinical system rejected or timed out on a booking, the patient had already received *"Your appointment is confirmed for Thursday 4 March at 09:20"* — for an appointment that did not exist. The patient would attend; the practice would have no record.

**Steps to reproduce**
1. Configure the EMIS sandbox to reject the next booking request
2. Patient opens a booking link and confirms a slot
3. Observe the SMS gateway outbox
4. Observe the clinical system appointment book

**Expected result**: no confirmation message; patient shown a clear failure and refreshed availability
**Actual result**: confirmation SMS dispatched; no appointment in the clinical system

**Reproduction frequency**: 10/10

**Impact**
- A patient attending for a non-existent appointment is a direct patient-experience and clinical-continuity harm, and the practice has no way to anticipate it
- Would have affected every failed booking — roughly 0.4% of bookings in UAT

**Root Cause**: `CODE`
The message dispatch was placed in the request path for latency reasons — the developer wanted the patient to receive confirmation quickly. This is a reasonable instinct applied in the wrong place.

**Resolution**
- Confirmation dispatch moved into the acknowledgement handler; it is now impossible to dispatch a confirmation without a clinical-system reference, because the reference is a required parameter of the message template
- Added an assertion in the message service that rejects any appointment confirmation lacking a `clinicalSystemRef`
- Added a **P1 alert** on any booking confirmation dispatched without a clinical-system acknowledgement — if this defect class ever recurs, it pages on-call rather than waiting for a patient to arrive
- TC-M04-020 step 6 and TC-M04-028 step 4 added to the always-run set

**Status**: ✅ Verified & Closed · **CSO countersigned 09/01/2027**

**Lesson learned**
API principle API-11 ("a confirmation is only returned when the downstream system has confirmed") was written into the API design document *after* this defect, not before. It is now an architecture-conformance rule, so the same mistake fails the build rather than reaching UAT.

---

### 🔴 BLX-B0118 — Campaign consent evaluated at scheduling, not at dispatch

| Field | Value |
|---|---|
| **Key** | BLX-B0118 |
| **Summary** | [M06] Campaign dispatch used the consent state cached at scheduling time |
| **Severity** | S2 — Critical |
| **Priority** | P1 — Immediate |
| **Clinical Impact** | Medium |
| **Hazard Reference** | HAZ-009 |
| **Module** | M06 — Communications Hub |
| **Environment Found** | UAT |
| **Reporter** | QA Engineer |
| **Date found** | 28/01/2027 |
| **Date closed** | 30/01/2027 |

**Description**
Cohort resolution and consent evaluation were performed together at scheduling. A campaign scheduled on Monday for Thursday dispatch used Monday's consent state. Any patient who withdrew consent in between still received the message.

**Steps to reproduce**
1. Schedule a campaign of 2,140 recipients for dispatch in 72 hours
2. Withdraw consent for 3 recipients 24 hours later
3. Let the campaign dispatch
4. Check the outbox

**Expected result**: those 3 excluded, with a dispatch-time timestamp and reason
**Actual result**: all 3 received the message

**Impact**
- 3 synthetic patients affected in UAT. **No live patient data involved** — the defect was found before pilot go-live
- Had it reached production it would have been a UK GDPR and PECR breach, reportable to the ICO depending on scale

**Root Cause**: `REQUIREMENT`
The acceptance criterion read *"check consent before sending"*. The developer implemented the check before scheduling, which is a defensible reading of that sentence. The specification did not say **when**.

**Resolution**
- Consent, preference, National Data Opt-Out and Accessible Information Standard need are now evaluated **per recipient at dispatch**, never at scheduling
- Cohort resolution and consent evaluation were separated into distinct stages so they cannot be conflated again
- Exclusions applied at dispatch are reported separately from exclusions at resolution, with timestamps
- Published the consent decision table (ACT-023) as the single reference for every story that sends a message
- **Definition of Ready updated (ACT-022): every acceptance criterion describing a check must state when the check occurs**

**Status**: ✅ Verified & Closed · **CSO countersigned 30/01/2027**

**Lesson learned**
This is the clearest `REQUIREMENT` defect in the project and the reason that root-cause category is over threshold. The code did what it was told. The specification was ambiguous in a way that only becomes visible once you know the answer. ACT-022 exists specifically to make that ambiguity visible at refinement instead of in UAT.

---

### 🟠 BLX-B0107 — RocketBar patient context bleeding between shared workstations

| Field | Value |
|---|---|
| **Key** | BLX-B0107 |
| **Summary** | [M03] Two workstations signed in with the same staff account share one patient context |
| **Severity** | S3 — Major |
| **Priority** | P2 — High |
| **Clinical Impact** | Medium |
| **Hazard Reference** | HAZ-002 |
| **Module** | M03 — RocketBar |
| **Environment Found** | UAT (reported by a pilot practice during a walkthrough) |
| **Reporter** | Business Analyst |
| **Date found** | 12/01/2027 |
| **Date closed** | 16/01/2027 |

**Description**
Reception staff at pilot practices routinely share a generic account across the front desk — a practice reality the design had not accounted for. When two workstations were signed in with the same account, opening a patient on one changed the RocketBar context on the other. A staff member could complete a Quick Send for the patient they believed was in context and have it sent about a different patient.

**Steps to reproduce**
1. Sign in on workstation A and workstation B with the same staff account
2. Open patient `999 000 0018` on workstation A
3. Open patient `999 000 0026` on workstation B
4. Return to workstation A and check RocketBar

**Expected result**: workstation A still shows `999 000 0018`
**Actual result**: workstation A now shows `999 000 0026`

**Reproduction frequency**: 10/10

**Impact**
- A wrong-patient action is the second-highest-rated hazard in the log
- Affects any practice with a shared front-desk account, which the pilot indicated is common

**Root Cause**: `DESIGN` + `REQUIREMENT`
Context was keyed on the user identity alone. The design assumed one user, one workstation — an assumption that was never written down and therefore never challenged. The IM1 context event carries a workstation identifier, which was being received and discarded.

**Resolution**
- Context is now keyed on `(userId, workstationId)`, using the workstation identifier already present in the IM1 context event
- Every confirm action displays the patient's name, date of birth and NHS Number, and requires confirmation against that display — so even a context error cannot silently produce a wrong-patient action
- Extended TC-M03-022 from 40 to 60 scenarios, adding the shared-account and multi-workstation cases
- Fed back to the Business Analyst: shared front-desk accounts are now an explicit assumption documented in the SRS, and MFA guidance for practices was updated

**Status**: ✅ Verified & Closed · **CSO countersigned 16/01/2027**

**Lesson learned**
This defect was found by a pilot practice walking through their real workflow, not by any test case — because the test environment assumed one tester, one machine. Synthetic test conditions cannot model organisational behaviour. It is the strongest argument in this report for keeping pilot practices involved from Sprint 4 rather than only at UAT.

---

### 🟠 BLX-B0133 — Resumed campaign re-sent to 42 recipients after a gateway outage

| Field | Value |
|---|---|
| **Key** | BLX-B0133 |
| **Summary** | [M06] Campaign resume duplicated sends because the checkpoint was written after dispatch |
| **Severity** | S3 — Major |
| **Priority** | P2 — High |
| **Clinical Impact** | Low |
| **Module** | M06 |
| **Reporter** | QA Automation Engineer |
| **Date found** | 30/01/2027 |
| **Date closed** | 04/02/2027 |

**Description**
When the SMS gateway failed mid-campaign, the resume logic replayed from the last checkpoint. The checkpoint was written *after* successful dispatch, so any recipient dispatched between the last checkpoint and the failure was re-sent on resume.

**Steps to reproduce**
1. Start a campaign of 1,951 recipients
2. Kill the SMS gateway at recipient ~900
3. Restore and resume
4. Count messages per recipient

**Expected result**: every recipient receives exactly one message
**Actual result**: 42 recipients received two

**Root Cause**: `CODE` — checkpoint ordering. The classic at-least-once versus exactly-once boundary.

**Resolution**
- Checkpoint is now written **before** dispatch, with the recipient marked `DISPATCH_ATTEMPTED`. On resume, an attempted recipient is never retried without an explicit operator decision
- Where the gateway supports it, an idempotency reference is passed per message so a genuine retry is deduplicated at the gateway
- The trade-off is now explicit and documented: in the rare case where dispatch succeeded but the checkpoint write failed, a recipient may be **missed** rather than duplicated. For patient communications, a missed message that the campaign report shows as unconfirmed is preferable to a duplicate the patient experiences as spam — and the report surfaces it for staff action
- Added TC-M06-022 step 8

**Status**: ✅ Verified & Closed

---

### 🟡 BLX-B0136 — Scheduled campaigns shift by an hour across the BST transition

| Field | Value |
|---|---|
| **Key** | BLX-B0136 |
| **Summary** | [M06] Scheduler CronJobs run in UTC, not Europe/London |
| **Severity** | S3 — Major |
| **Priority** | P2 — High |
| **Clinical Impact** | Low |
| **Module** | M06 / Infrastructure |
| **Reporter** | QA Engineer |
| **Date found** | 30/01/2027 |
| **Initial status** | 🔴 Blocked 3 days (awaiting AKS cluster configuration confirmation) |
| **Date closed** | 04/02/2027 |

**Description**
A campaign scheduled for 07:00 dispatched at 08:00 after the British Summer Time transition. Scheduler pods run in UTC; `Europe/London` is UTC+0 in winter and UTC+1 in summer, so every scheduled job shifts by an hour twice a year.

**Root Cause**: `CONFIG`

**Resolution**
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: campaign-dispatch-scheduler
spec:
  schedule: "0 7 * * *"
  timeZone: "Europe/London"     # supported from Kubernetes 1.27+
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: scheduler
              env:
                - name: TZ
                  value: "Europe/London"
```

**Extended action**
DevOps reviewed all **11 CronJobs** and found 4 more affected:
| Job | Impact if the time is wrong |
|---|---|
| `recall-wave-generator` | Recall invitations sent outside the practice's configured quiet hours |
| `daily-reconciliation` | 02:00 job runs at 01:00 or 03:00, shifting the 24-hour comparison window and producing spurious gaps |
| `adoption-telemetry-rollup` | Weekly adoption boundary misaligned, causing a practice to flip `ADOPTED` state incorrectly |
| `uat-data-reset` | Resets during QA working hours twice a year |

All fixed. A **BST/GMT transition case was added to the scheduler regression suite** (ACT-025) so the next transition is a test, not an incident.

**Status**: ✅ Verified & Closed

---

### 🟢 BLX-B0139 — Design studio accepted a link colour below the contrast threshold

| Field | Value |
|---|---|
| **Key** | BLX-B0139 |
| **Summary** | [M06] Email design studio allowed a 3.9:1 contrast link colour to be saved |
| **Severity** | S4 — Minor |
| **Priority** | P3 — Medium |
| **Clinical Impact** | None |
| **Reporter** | QA Automation Engineer |
| **Date closed** | 05/02/2027 |

**Description**: The studio validated body-text contrast but not link contrast, so a message could be published that failed WCAG 2.2 AA for its most important element — the action link.

**Root Cause**: `CODE` — the validation rule set covered text but omitted interactive elements.

**Resolution**: Contrast validation extended to links, buttons and focus indicators. The axe gate was also extended to scan rendered message previews, not only application UI — previously, generated email content was outside the accessibility gate entirely.

**Status**: ✅ Verified & Closed

---

## 4. Defects Outstanding at the R1 Cut-off

### 4.1. In progress (9 defects)

| Key | Summary | Sev | Pri | Clinical | Module | Assignee | Target close | Blocks go-live? |
|---|---|---|---|---|---|---|---|---|
| BLX-B0141 | Recall cohort refresh misses patients coded in the last 60 seconds before a wave | S3 | P2 | Low | M09 | Backend Dev 3 | 12/02 | ⚠️ Must close before go-live |
| BLX-B0144 | Integration health panel shows a stale queue depth for up to 90 seconds | S3 | P2 | Low | M07 | Backend Dev 1 | 12/02 | ⚠️ Must close before go-live |
| BLX-B0146 | Submission queue does not auto-refresh when a new submission arrives | S4 | P3 | None | M02 | Frontend Dev 2 | 24/02 | No |
| BLX-B0148 | Exclusion breakdown panel clipped below 1280px width | S4 | P3 | None | M06 | Frontend Dev 1 | 24/02 | No |
| BLX-B0150 | Sorting the "Submitted" column is wrong for rows with no timestamp | S4 | P3 | None | M02 | Frontend Dev 2 | 24/02 | No |
| BLX-B0152 | Printed patient information sheet loses the practice logo | S4 | P3 | None | M01 | Frontend Dev 1 | 24/02 | No |
| BLX-B0154 | "Care Navigation" label truncated in the Welsh-language variant | S5 | P4 | None | M04 | Frontend Dev 2 | 03/03 | No |
| BLX-B0155 | Status chip colour does not match the design system | S5 | P4 | None | Platform | Frontend Dev 1 | 03/03 | No |
| BLX-B0157 | Inconsistent spacing between form question groups | S5 | P4 | None | M02 | Frontend Dev 2 | 03/03 | No |

### 4.2. Deferred defects — 18 defects

All are S4/S5 with `Clinical Impact = None`, reviewed and approved for deferral by the Business Owner to Release R2 or hypercare. The full list is in the Jira filter `BLX — Deferred to R2`.

**Deferral acceptance principles**
- No S1/S2 defect may be deferred
- **No defect with `Clinical Impact ≥ Medium` may be deferred, at any severity** — the CSO holds a veto that the PM cannot override
- An S3 may be deferred only where there is a workaround accepted by pilot practices in writing
- No accessibility defect at WCAG A or AA may be deferred
- Every deferred defect must have a specific planned resolution date

---

## 5. Analysis and Lessons Learned

### 5.1. The three most notable root-cause groups

**(1) Requirements that do not say *when* — 31 defects (21.7%)**

The dominant pattern is not missing rules but **unstated timing**. BLX-B0118 is the canonical case: "check consent before sending" was implemented as "before scheduling". The same pattern produced defects in recall cohort refresh, availability freshness and adoption-state evaluation. In each, the rule was correct and the moment was wrong.

*Action*: ACT-022 — every acceptance criterion describing a check must state when the check occurs. Applied from Sprint 10. Early result: REQUIREMENT-group defects fell from 11 (Sprint 9) to 4 (Sprint 10).

**(2) Third-party behaviour differing from documentation — 13 defects (9.1%)**

BLX-B0091 is the most serious defect in this release, and its root cause is an undocumented EMIS response code under load. Twelve further defects follow the same shape: the clinical system, PDS or the SMS gateway behaved in a way the specification did not describe, and our code trusted the specification.

*Action*: the standing rule adopted from this group is **"verify against the authoritative system, not against our belief about it."** Concretely: reconciliation now reads back from the clinical system rather than comparing internal states; the adapter's success predicate requires positive evidence (a record reference), not the absence of an error; and every external integration test now includes an "undocumented response" case. This is the single most valuable change made during R1.

**(3) Concurrency and ordering — 6 defects, 2 of them S2**

BLX-B0104, BLX-B0133 and four others share a pattern: an operation that is correct in isolation and wrong when interleaved or resumed. Manual testing cannot find these reliably.

*Action*: automated concurrency suites added for all 14 endpoints that create clinical or communication records; the checkpoint-before-action pattern documented and added to the code-review checklist.

### 5.2. What went well

- No S1/S2 defect and **no defect with Clinical Impact ≥ Medium** was left outstanding at the R1 cut-off
- Mean time to fix critical defects was 5.8 hours, better than the 8-hour SLA
- BLX-B0091 was found in UAT by machinery the team built for exactly this purpose, six weeks before the pilot go-live. It would have been extremely difficult to detect in production
- When fixing BLX-B0091, the team proactively checked the TPP adapter for the same class of assumption rather than patching only the reported case
- Pilot practice involvement from Sprint 4 produced BLX-B0107, which no test case in the plan would have found

### 5.3. What did not go well

- **Two clinical-impact defects escaped to UAT** (BLX-B0104, BLX-B0107) against a target of zero. Both were caught, both are closed, and neither reached a patient — but the target is zero for a reason and it was missed
- The reconciliation job initially validated our bookkeeping against itself. That is a design weakness, not an implementation slip, and it survived architecture review
- BLX-B0136 was blocked for 3 days on a configuration confirmation that took ten minutes to action once someone owned it

### 5.4. Recommendations for Release R2

1. Apply the "state when the check occurs" rule from the outset to M10 (Neighbourhood Workspace) — consent-bounded access has the same timing sensitivity as campaign consent, with a higher blast radius, because a stale permission grants access rather than sending a message
2. Extend the read-back reconciliation pattern beyond the clinical system to every external system that PACO asserts something about — starting with the NHS App, where the patient sees a state PACO believes to be true
3. Run the write-back chaos suite against R2 code before UAT, not during it. In R1 it ran late and BLX-B0091 was found by reconciliation rather than by the suite designed to find it
4. Involve neighbourhood partner organisations (social care, VCFSE) in walkthroughs from the start of M10 development, in the same way pilot practices were involved in M03. BLX-B0107 shows that organisational behaviour is where the untested assumptions live
5. Add a standing agenda item to sprint review: "what did we assume about an external system this sprint, and how did we verify it?"

---

## 6. Standard Bug Report Template (Jira Bug Template)

```
Summary: [Module] Short description of the symptom (do not state a presumed cause)

*Environment*
- Environment: DEV / TEST / UAT / STAGING / PROD
- Build/Version: <image name>:<tag> (commit <sha>)
- Clinical system: EMIS Web / TPP SystmOne / N/A
- Tenant (ODS code):
- Browser / Device:
- Test account and role:

*Steps to reproduce*
1.
2.
3.

*Expected result*


*Actual result*


*Reproduction frequency*: x/10 times

*Evidence*
- Screenshot / video (patient data masked)
- traceId:
- Request/Response (patient data masked)
- Related logs

*Business impact*
Who is affected, how many users, is there a workaround

*Clinical impact assessment*
Could this contribute to patient harm? If yes or unsure, tag the CSO now — do not wait for triage

*Related test case*: TC-xxx-xxx
*Related user story*: BLX-xxx
*Hazard reference*: HAZ-xxx (if applicable)
```

**Mandatory rules when reporting a defect**
- ❌ **Never** attach real patient data. All environments other than PROD contain synthetic data only; if you believe you are looking at real patient data outside PROD, stop and raise a P1 security incident immediately
- ✅ Always record the `traceId` — it is the fastest route to the logs
- ✅ Always state which clinical system the defect was found on, and whether you checked the other one
- ✅ State reproduction frequency clearly; for intermittent defects, describe the load or timing conditions under which they appear
- ✅ **If in any doubt about clinical impact, tag the Clinical Safety Officer immediately.** Over-tagging costs the CSO a few minutes; under-tagging is how BLX-B0104 reached UAT
- ✅ If you find a workaround, note it so practices and the PM can weigh the priority
