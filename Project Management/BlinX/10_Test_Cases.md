# TEST CASES — PROJECT BLX

| Item | Content |
|---|---|
| Document ID | BLX-TC-001 |
| Version | v1.4 |
| Last updated | 03/02/2027 |
| Authors | QA Lead, QA Engineer (Manual), QA Engineer (Automation) |
| Clinical review | Clinical Safety Officer (all P1 cases carrying a Hazard Reference) |
| Management tool | Xray for Jira |
| Total test cases | 1,562 |

> **Test data note**: every NHS Number is in the **999 xxx xxxx** synthetic range reserved by NHS England. ODS codes, practice names and staff names are fictional. No production patient data exists in any environment other than PROD (TD-01).

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); testing with **Jest** (`jest.config.js` confirmed); CI/CD **AWS CodeBuild** + Elastic Beanstalk; infrastructure **AWS** (not Azure). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. Naming convention and classification

**ID format**: `TC-<Module>-<Sequence>`
Example: `TC-M07-040` = test case #40 of module M07 (Clinical System Interoperability).

**Priority levels**
| Level | Meaning | Requirement |
|---|---|---|
| **P1 — Critical** | Affects patient safety, data protection, or blocks a core flow | Must pass 100%, no exceptions and no risk-accepted variances |
| **P2 — High** | Core function, affects many users | Pass ≥ 95% |
| **P3 — Medium** | Secondary function, workaround exists | Pass ≥ 90% |
| **P4 — Low** | UI, convenience, rare cases | Pass ≥ 80% |

**Test case types**
`FUNC` (functional) · `NEG` (negative) · `BND` (boundary) · `INT` (integration) · `SEC` (security) · `PERF` (performance) · `A11Y` (accessibility) · `CHAOS` (failure injection) · `E2E` (end-to-end) · `MIG` (migration) · `UAT`

**Automation status**: 🤖 Automated · 👤 Manual · 🔄 Automation in progress

**Clinical system**: any case marked 🏥 **must be executed against both EMIS Web and TPP SystmOne**. A pass on one is not a pass (TS-08).

---

## 2. Test case count summary

| Module | P1 | P2 | P3 | P4 | Total | Automated | Rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| M01 Digital Front Door & Patient Identity | 38 | 48 | 28 | 12 | 126 | 107 | 85% |
| M02 Online Consultation & Total Triage | 64 | 60 | 32 | 12 | 168 | 134 | 80% |
| M03 RocketBar & Quick Forms | 50 | 46 | 24 | 8 | 128 | 90 | 70% |
| M04 Appointment Self-Booking & Care Navigation | 58 | 54 | 26 | 10 | 148 | 118 | 80% |
| M05 Virtual Consultation | 24 | 32 | 18 | 8 | 82 | 49 | 60% |
| M06 Communications Hub | 54 | 50 | 24 | 8 | 136 | 109 | 80% |
| M07 Clinical System Interoperability | 82 | 54 | 20 | 6 | 162 | 122 | 75% |
| M08 Real-Time Analytics & Population Health | 22 | 30 | 18 | 8 | 78 | 55 | 71% |
| M09 Long-Term Condition Management | 24 | 30 | 15 | 5 | 74 | 52 | 70% |
| M10 Neighbourhood Multi-Organisation Workspace | 38 | 32 | 14 | 4 | 88 | 66 | 75% |
| M11 Tenant Administration & Configuration | 32 | 34 | 17 | 5 | 88 | 66 | 75% |
| M12 National Integration Services | 22 | 24 | 12 | 4 | 62 | 40 | 65% |
| Security (SEC) | 48 | 20 | 6 | 0 | 74 | 62 | 84% |
| Performance (PERF) | 14 | 8 | 0 | 0 | 22 | 22 | 100% |
| Tenant & data migration (MIG) | 30 | 22 | 6 | 0 | 58 | 35 | 60% |
| Accessibility (A11Y) | 18 | 16 | 6 | 0 | 40 | 26 | 65% |
| Cross-module E2E | 12 | 12 | 4 | 0 | 28 | 19 | 68% |
| **TOTAL** | **630** | **572** | **270** | **90** | **1,562** | **1,172** | **75.0%** |

*M01 shows 126 after the Sprint 9 consolidation of 12 duplicated identity cases into the shared consent decision-table suite (ACT-023).*

**Always-on gates** (run on every build, counted within the totals above):
| Gate | Cases / assertions | Blocking |
|---|---:|---|
| Red-flag rule regression (M02) | 47 rules + 30 near-miss cases | Build fails on any miss |
| Tenant isolation (SEC) | 612 assertions (API path × role) | Build fails on any data returned |
| Accessibility scan (A11Y) | Every UI route | Build fails on any A/AA violation |
| Architecture conformance | 6 rules | Build fails on any violation |

---

## 3. Module M01 — Digital Front Door & Patient Identity

### TC-M01-001 — Digital Front Door renders with correct tenant branding and capacity state

| Attribute | Value |
|---|---|
| Priority | P1 |
| Type | FUNC |
| Automation | 🤖 Automated (Playwright, mobile viewport, throttled to 4G) |
| Traceability | BR-M01-01 → FR-M01-001 → BLX-101 |
| Precondition | Tenant `N81002` (Meadowbank Medical Centre) active, Digital Front Door enabled, daily clinical cap 40, 12 used today |
| Test data | DS-01 tenant set |

| Step | Action | Expected result |
|---|---|---|
| 1 | Open `https://paco.blinxpaco.com/N81002` on a mobile browser at 4G throttling | First meaningful paint ≤ 2 seconds. Practice name and logo displayed |
| 2 | Check the request types offered | Exactly the three enabled types: Clinical, Admin, Sick note. "Self-referral" is **absent from the DOM**, not hidden or disabled |
| 3 | Check each request type's stated response time | Each shows the practice-configured expectation, e.g. "By the end of the next working day". None shows an unqualified "we will be in touch" |
| 4 | Check the urgent-care banner | Present and visible without scrolling |
| 5 | Inspect the page for any installation prompt | No app-store link, no PWA install prompt, no account-creation wall before the request type is chosen |
| 6 | Open `https://paco.blinxpaco.com/N99999` (nonexistent tenant) | Generic NHS-styled "Page not found". No other practice's name, logo or configuration appears in the response body or headers |
| 7 | Run the axe accessibility scan on the rendered page | 0 violations at level A and AA |

**Actual result (run 02/02/2027)**: ✅ PASS

---

### TC-M01-006 — Front door closed for clinical requests still offers a route

| Attribute | Value |
|---|---|
| Priority | P1 · Type NEG · 🤖 · **Hazard HAZ-004** |
| Traceability | BR-M01-06 → FR-M01-006 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Set the practice's clinical daily cap to 40 and consume all 40 | |
| 2 | Open the front door | Clinical request types are not offered |
| 3 | Check what the patient is shown | The configured message plus **all three** alternative routes: NHS 111, practice telephone number, Pharmacy First. Never a dead end |
| 4 | Check administrative request types | Still available — closing clinical does not close admin (BR-18) |
| 5 | Check the urgent-care banner | Still visible |
| 6 | Attempt to submit a clinical request by calling `POST /v1/submissions` directly with a clinical form version | HTTP 403 — the cap is enforced server-side, not only in the UI |
| 7 | Set the capacity service to unavailable, reload the front door | Clinical requests **fail closed** (not offered); admin requests **fail open** (still offered). Per FR-M01-001 E02 |
| 8 | Attempt to remove the urgent-care banner through every tenant configuration path | No configuration exists that removes it |

**Result**: ✅ PASS

---

### TC-M01-012 — Patient identity via NHS Login and PDS

| Attribute | Value |
|---|---|
| Priority | P1 · Type INT · 🤖 (WireMock NHS Login + PDS stubs) |
| Traceability | BR-M01-02 → FR-M01-002 → BLX-104 |
| Test data | DS-02 synthetic patients |

| Step | Action | Expected result |
|---|---|---|
| 1 | Patient `999 000 0018` authenticates via NHS Login at proofing level P9 | PACO receives the verified NHS Number |
| 2 | PACO queries PDS | Demographics and registered practice returned; registered practice = `N81002` matches the tenant |
| 3 | Check the pre-filled form | Name, DOB and postcode pre-filled and **read-only** — the patient cannot edit PDS-verified fields |
| 4 | Patient `999 000 0034` (registered at `N81004`) attempts a clinical request at `N81002` | Message: "Our records show you are registered at Riverside Health Centre", with a link to that practice's service. Only registration-enquiry offered |
| 5 | PDS returns no confident match for a self-declared patient | Submission created with **no NHS Number at all**. `identityAssurance = SELF_DECLARED`. No partial or constructed NHS Number anywhere in the record |
| 6 | Inspect the database for the step-5 submission | `nhs_number` column is NULL — verified directly, not through the API |
| 7 | Set PDS to unavailable, complete the identity step | Patient continues; submission flagged `DEMOGRAPHICS_UNVERIFIED`; a PDS trace is queued with `nextRetryAt` set; the practice queue shows the flag prominently |
| 8 | Restore PDS, wait for the retry job | Demographics resolved, flag cleared, practice notified |
| 9 | PDS returns a record marked sensitive | Online journey ends with a telephone instruction. **No submission is created** |
| 10 | PDS returns a record marked deceased | Same as step 9 |

**Result**: ✅ PASS

---

### TC-M01-030 — Consent, preference, opt-out and communication-need evaluated in the correct order

| Attribute | Value |
|---|---|
| Priority | P1 · Type FUNC · 🤖 |
| Traceability | BR-M01-04 → FR-M01-004 → BLX-109 |
| Test data | DS-06 — all 96 combinations |

| Step | Action | Expected result |
|---|---|---|
| 1 | Run all 96 combinations of NDOO × consent × communication preference × AIS need through the evaluation service | Each produces the outcome recorded in the ACT-023 decision table. 96/96 match |
| 2 | Patient with an active NDOO; send a direct-care appointment reminder | **Sent.** Audit shows the opt-out was evaluated and correctly did not apply, because the purpose was direct care |
| 3 | Same patient; compile an ICB secondary-use planning dataset | **Excluded.** The dataset records the exclusion count on this basis |
| 4 | Patient withdraws research-contact consent at practice `N81002`; run a PCN-scope research campaign that includes them | **Excluded** — the withdrawal applies across organisations for the same purpose, not only at `N81002` |
| 5 | Patient's record states "large print letters only, cannot use SMS"; run an SMS recall that includes them | No SMS sent. Patient appears on the staff letter action list. Exclusion reason shown explicitly in the campaign breakdown |
| 6 | Set the NDOO service unavailable and age the cache past its permitted lifetime; run a secondary-use process | Patient treated as **opted out**. Decision, cache age and the service failure all recorded |
| 7 | Same conditions; run a direct-care function | Proceeds normally — the fail-safe never blocks direct care |
| 8 | Open the audit detail for a specific excluded message | Shows the ordered evaluation (opt-out → consent → preference → communication need) and names the exact rule that produced the exclusion |

**Result**: ✅ PASS

---

## 4. Module M02 — Online Consultation & Total Triage

### TC-M02-018 — Red-flag escalation interrupts immediately and creates the submission

| Attribute | Value |
|---|---|
| Priority | P1 · Type FUNC · 🤖 · **Hazard HAZ-001** |
| Traceability | BR-M02-04 → FR-M02-003 → BLX-207 |
| Test data | DS-03 — 47 active rules + 30 near-miss answer sets |
| Clinical review | Reviewed and signed by the CSO, 22/01/2027 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Select "chest pain" and "shortness of breath" in a clinical Health Form | Interruption fires **at that moment**, mid-form — not at submit |
| 2 | Check the interruption | Modal, non-dismissible into the routine path. Displays the configured urgent-care instruction with a "Call 999" primary action |
| 3 | Attempt to dismiss with Escape, browser back, or clicking outside | None returns the patient to the routine path without an explicit acknowledgement |
| 4 | Close the browser without acknowledging or completing the form | A submission **is still created**, marked `URGENT`, containing the answers given so far. It reaches the practice's urgent queue within 60 seconds and is visually distinguished as an abandoned red-flag submission |
| 5 | Run all 47 active rules through their expected answer sets | 47/47 escalate correctly |
| 6 | Run the 30 near-miss answer sets | 0/30 escalate — no false positives |
| 7 | As a practice administrator, attempt to delete a nationally mandated red-flag rule from a derived form | Refused. Rule shown as locked, with the owning authority named |
| 8 | Add a local red-flag rule and attempt to publish without clinical approval | Publication blocked until a named clinician approves; approver and date recorded |
| 9 | Modify an existing rule and publish | New version created, previous retained, HAZ-001 Hazard Log entry updated, CSO notified |
| 10 | Confirm the regression suite runs on every build | Verified in the pipeline configuration; build fails if any rule does not escalate |

**Result**: ✅ PASS

---

### TC-M02-030 — Triage makes no autonomous clinical decision

| Attribute | Value |
|---|---|
| Priority | P1 · Type SEC/FUNC · 🤖 |
| Traceability | BR-M02-05 → FR-M02-004 → BLX-208 · **Risk R-01** |

| Step | Action | Expected result |
|---|---|---|
| 1 | Submit a clinical Health Form; open the resulting submission as a clinician | The decision panel names the exact rule and the rule-set version that produced the classification and queue |
| 2 | Check the API response for the submission | `triage.autonomousDecision` is present and `false` |
| 3 | Leave a clinical submission in the queue for 30 days; run every scheduled housekeeping and timeout job | The submission is **never** moved to a closed state by any automated process |
| 4 | Attempt to close it via an unauthenticated or service-account call | Refused. Only an authenticated staff action can close a clinical submission |
| 5 | Submit a form whose free text describes severe symptoms not matching any rule | Classification uses only clinician-authored rules. No score, ranking or ordering derived from the free text appears in the response or the UI |
| 6 | Add a machine-learning inference package as a dependency of `triage-service` and run the build | Architecture-conformance check **fails the build**, citing FR-M02-004 and risk R-01 |
| 7 | Review the release checklist | Contains an explicit CSO re-confirmation that no autonomous clinical decision has been introduced. The release cannot be approved without it |

**Result**: ✅ PASS

---

## 5. Module M03 — RocketBar & Quick Forms

### TC-M03-015 — File a Quick Form as coded data, with wrong-patient prevention

| Attribute | Value |
|---|---|
| Priority | P1 · Type FUNC/INT · 👤 + 🤖 · 🏥 **both clinical systems** · **Hazard HAZ-002** |
| Traceability | BR-M03-04 → FR-M03-003 → BLX-306 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Open patient `999 000 0018` in EMIS Web | RocketBar picks up context within ≤ 1 second, showing that patient |
| 2 | Complete the "Blood pressure check" Quick Form: 138/84 mm[Hg] | Values accepted |
| 3 | Click "File to record" | Confirmation dialog displays **name, date of birth and NHS Number**, and requires confirmation against that display |
| 4 | Confirm | HTTP 202 returned with a write-intent ID — **not 201**, because the record write is not yet acknowledged (API-11) |
| 5 | Poll the write-intent status | Reaches `ACKNOWLEDGED` with the clinical system's own record reference, within 5 seconds |
| 6 | Check the entry in EMIS Web | Two SNOMED CT-coded observations with correct concepts and units. Not free text |
| 7 | Configure the clinical system to supply no NHS Number, then attempt to file | HTTP 422 `PATIENT_CONTEXT_AMBIGUOUS`. RocketBar shows "No patient in context — search for the patient to continue". **No candidate patient is offered** |
| 8 | Begin a Quick Form for `999 000 0018`; a colleague opens `999 000 0026` on the same workstation | The in-progress form is preserved and clearly labelled with `999 000 0018`. It **cannot** be filed against the newly opened patient |
| 9 | Enter a systolic value of 380 mm[Hg] and attempt to file | Warned as implausible; requires explicit confirmation; the confirmation is recorded |
| 10 | Configure the clinical system to reject the third of four coded entries; attempt to file | **No entries are written.** The staff member is told which entry was rejected and why. The form remains open with data intact |
| 11 | Repeat steps 1–10 against TPP SystmOne | Staff-facing behaviour, confirmation and coding are identical |

**Result**: ✅ PASS (EMIS Web) · ✅ PASS (TPP SystmOne)

---

### TC-M03-022 — Rapid context switching across 60 scenarios

| Attribute | Value |
|---|---|
| Priority | P1 · Type NEG/BND · 🤖 · 🏥 · **Hazard HAZ-002** |

| Step | Action | Expected result |
|---|---|---|
| 1 | Run the 60-scenario context-switch matrix: rapid switching, two workstations on one staff account, context lost mid-form, clinical system restarted, NHS Number absent, patient closed without a new patient opened | 60/60 produce the correct RocketBar state |
| 2 | Verify no scenario results in an action being available against the wrong patient | 0 occurrences across all 60 |
| 3 | Leave context idle for 15 minutes | Context cleared automatically; any pending action requires re-confirmation of the patient |
| 4 | Check the audit log for every scenario | Each context resolution and clearance is logged with the workstation and NHS Number |

**Result**: ✅ PASS

---

## 6. Module M04 — Appointment Self-Booking & Care Navigation

### TC-M04-020 — Self-booking with the clinical system as the sole authority

| Attribute | Value |
|---|---|
| Priority | P1 · Type FUNC/INT · 🤖 · 🏥 · **Hazard HAZ-003** |
| Traceability | BR-M04-04 → FR-M04-001 → BLX-405 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Patient opens a single-use booking link on a mobile browser | Live availability displayed. No app download, no account creation |
| 2 | Check availability freshness | `readAt` present; refreshed automatically if more than 30 seconds elapse before confirmation |
| 3 | Select a slot and confirm | Booking submitted to EMIS Web |
| 4 | Check what the patient sees | Confirmation displayed **only after** the clinical system's acknowledgement is received, and includes the clinical system's own reference |
| 5 | Check the confirmation message | Dispatched only after acknowledgement. No message is generated from a PACO-side assumption |
| 6 | Configure the clinical system to reject the booking; retry the flow | Patient is told the booking failed. **No confirmation is displayed and no message is sent.** PACO holds no appointment record |
| 7 | Query the PACO database after step 6 | No appointment row exists — verified directly |
| 8 | Take the slot in the clinical system 3 seconds before the patient confirms | HTTP 409 `SLOT_NO_LONGER_AVAILABLE`; patient sees "That appointment has just been taken" and refreshed live availability; no confirmation sent |
| 9 | As a 34-year-old patient, attempt to see childhood-immunisation slots restricted to under-5s | Never offered. Restriction read from the clinical system's own rules, verified by changing the rule in the clinical system and re-running |
| 10 | Reuse a spent booking link | Refused: "This link has already been used" |
| 11 | Forward the link to a different patient's device and open it | Refused — the link is bound to the original NHS Number |
| 12 | Drop the network after confirmation is sent but before the response arrives; let the browser retry | Exactly **one** appointment exists in the clinical system. Exactly one confirmation shown |
| 13 | Cancel through the reminder link | Slot released **in EMIS Web itself**; verified by querying the clinical system's appointment book directly |
| 14 | Repeat the whole case against TPP SystmOne | Identical behaviour |

**Result**: ✅ PASS (EMIS Web) · ✅ PASS (TPP SystmOne)

---

### TC-M04-028 — Booking concurrency: 50 patients, 10 slots

| Attribute | Value |
|---|---|
| Priority | P1 · Type PERF/NEG · 🤖 (k6) · 🏥 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Issue 50 booking links for the same clinic session with 10 available slots | |
| 2 | All 50 patients confirm within a 2-second window | Exactly 10 bookings succeed |
| 3 | Check the clinical system's appointment book | Exactly 10 appointments, no duplicates, no double-booked slots |
| 4 | Check the 40 unsuccessful patients | All receive `SLOT_NO_LONGER_AVAILABLE` with refreshed availability. **None receives a confirmation message** |
| 5 | Count confirmation messages dispatched | Exactly 10 |
| 6 | Repeat 20 times | 20/20 runs produce exactly 10 bookings and 10 confirmations |

**Result**: ✅ PASS

---

## 7. Module M06 — Communications Hub

### TC-M06-022 — Consent evaluated at dispatch, not at scheduling

| Attribute | Value |
|---|---|
| Priority | P1 · Type FUNC/NEG · 🤖 |
| Traceability | BR-M06-04 → FR-M06-001 → BLX-608 |
| History | This case was added after defect **BLX-B0118**, where consent was evaluated at scheduling |

| Step | Action | Expected result |
|---|---|---|
| 1 | Define a cohort of 2,140 patients and resolve it | Displays 2,140 matched, 186 excluded, 1,954 eligible, with the exclusion reasons itemised |
| 2 | Attempt to dispatch without viewing the exclusion breakdown | Blocked — the breakdown must be viewed first (BR-80) |
| 3 | Check the second-approver requirement (threshold 1,000) | Campaign moves to `Awaiting approval`; cannot dispatch until a second named user authorises. Both names recorded |
| 4 | Schedule the campaign for Thursday. On Wednesday, withdraw consent for 3 recipients | |
| 5 | Let the campaign dispatch on Thursday | Those 3 receive **nothing**. The campaign report shows them excluded with a Wednesday timestamp and reason `CONSENT_WITHDRAWN_AFTER_SCHEDULING` |
| 6 | Verify the consent evaluation timestamp for a sample recipient | Timestamp is the dispatch time, not the scheduling time |
| 7 | Kill the SMS gateway after 900 of 1,951 messages | Campaign pauses automatically |
| 8 | Restore the gateway and resume | The 900 already-sent recipients receive nothing further. **Zero duplicates.** The report shows the pause, duration and cause |
| 9 | Attempt to save a campaign without a recorded purpose and lawful basis | Blocked |
| 10 | After completion, inspect a recipient's clinical record | A coded communication entry exists for the message they received |
| 11 | Open the benefit summary | Shows the coefficient used, its source, and the underlying event counts alongside the headline figure |

**Result**: ✅ PASS

---

## 8. Module M07 — Clinical System Interoperability

*This is the highest-risk module in the platform. The cases below prove the guarantees in FR-M07-003 by inducing failure, not by asserting the happy path (TS-05).*

### TC-M07-040 — Successful coded write-back and acknowledgement

| Attribute | Value |
|---|---|
| Priority | P1 · Type INT · 🤖 · 🏥 · **Hazard HAZ-005** |
| Traceability | BR-M07-05 → FR-M07-003 → BLX-711 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Complete a Health Form submission for `999 000 0018` at an EMIS practice | Write intents queued with an idempotency key and a session key derived from the NHS Number |
| 2 | Let the adapter process them | Coded entry and readable document written to the clinical record |
| 3 | Check the intent state | `ACKNOWLEDGED`, with the clinical system's own record identifier stored |
| 4 | Measure queue-to-acknowledgement latency over 500 intents | P95 ≤ 30 seconds (measured: 9.1 seconds) |
| 5 | Verify the entry in EMIS Web | SNOMED CT-coded, correct concepts, correct units, attributed to the correct patient |
| 6 | Repeat against TPP SystmOne | Identical coded outcome |

**Result**: ✅ PASS (EMIS Web) · ✅ PASS (TPP SystmOne)

---

### TC-M07-046 — Retry, dead-letter and alerting — a write never fails silently

| Attribute | Value |
|---|---|
| Priority | P1 · Type CHAOS/NEG · 🤖 (Chaos Mesh) · 🏥 · **Hazard HAZ-005** |

| Step | Action | Expected result |
|---|---|---|
| 1 | Configure the clinical system stub to time out on the first attempt only | Adapter retries; intent reaches `ACKNOWLEDGED` on attempt 2 |
| 2 | Check the patient record | Exactly **one** entry — the retry did not duplicate it |
| 3 | Configure the stub to fail all 5 attempts | Retries occur with exponential back-off across a 30-minute window |
| 4 | After the fifth failure, check the intent | State `FAILED`, dead-lettered, **retained** — not discarded |
| 5 | Check alerting | PagerDuty incident raised. A ticket is created automatically |
| 6 | Check the practice's integration health panel | Shows the degraded state and names the affected patient action in plain language |
| 7 | Configure the stub to return a structural rejection (invalid unit for concept) | Intent fails **immediately without consuming retry attempts** (FR-M07-003 E01) |
| 8 | Check what staff see for step 7 | The rejection reason in plain language, plus an engineering alert — because a structural rejection is a defect, not a transient failure |
| 9 | Drive the write success rate for one practice below 99.5% and hold it for 15 minutes | On-call engineer paged; practice panel shows degraded |
| 10 | Target an intent at a patient deducted from the practice list | State `QUARANTINED`, appears on the practice exception list with an explanation. **Not discarded** |
| 11 | Search the entire codebase and runtime for any path that discards a write intent | No such path exists — verified by the architecture-conformance rule and by code review |

**Result**: ✅ PASS

---

### TC-M07-052 — Queue survives failover with no loss and no duplicates

| Attribute | Value |
|---|---|
| Priority | P1 · Type CHAOS · 👤 + 🤖 · **Hazard HAZ-005** |
| Environment | STAGING (UK South → UK West) |
| Note | **This is the single most important test case in the document set.** It is the direct evidence for architecture principle AP-02 and for the DCB0129 safety claim that no clinical write is lost |

| Step | Action | Expected result |
|---|---|---|
| 1 | Queue 4,300 write intents across 12 tenants and both clinical systems; pause the adapter | Queue depth 4,300 confirmed |
| 2 | Kill every `writeback-service` pod simultaneously | Pods restart |
| 3 | Count the queue after restart | 4,300 — zero loss |
| 4 | Resume processing | All 4,300 reach `ACKNOWLEDGED` |
| 5 | Count entries in the clinical systems | Exactly 4,300 — **zero duplicates** |
| 6 | Re-queue 4,300 intents; pause the adapter; perform a full regional failover to UK West | Failover completes |
| 7 | Count the queue in UK West | 4,300 — zero loss across the region boundary |
| 8 | Resume processing in UK West | All 4,300 acknowledged; exactly 4,300 entries created; zero duplicates |
| 9 | Measure actual RTO | ≤ 4 hours required (measured: 38 minutes) |
| 10 | Replay 200 already-acknowledged intents with their original idempotency keys | **No second entry created for any of them.** Original acknowledgements returned |
| 11 | Verify per-patient ordering | For a patient with an entry followed by an amendment, the amendment never precedes the entry it amends — session ordering held through failover |
| 12 | Run the reconciliation job | Zero unexplained gaps |

**Result**: ✅ PASS (run 27/04/2027, DR drill 2 — measured RTO 38 minutes, 0 lost intents, 0 duplicates)

---

### TC-M07-058 — Daily reconciliation detects and reports any gap

| Attribute | Value |
|---|---|
| Priority | P1 · Type FUNC · 🤖 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Seed 41,208 intents over 24 hours, of which 3 are deliberately left unacknowledged | |
| 2 | Run the 02:00 reconciliation job | Report lists exactly those 3, each with practice, patient action, age and state |
| 3 | Check ticket creation | A ticket is created automatically — a non-zero gap never passes silently |
| 4 | Check delivery | Report delivered to the support team |
| 5 | Run with zero gaps | Report produced showing zero; no ticket created |
| 6 | Run a 14-day soak with continuous traffic | Zero unexplained gaps across the full period |

**Result**: ✅ PASS

---

## 9. Module M08 — Analytics & Adoption

### TC-M08-008 — Deployed and adopted reported as distinct states

| Attribute | Value |
|---|---|
| Priority | P1 · Type FUNC · 🤖 |
| Traceability | BR-M08-02 → FR-M08-002 → BLX-803 · **Pain point PP-02** |

| Step | Action | Expected result |
|---|---|---|
| 1 | Enable the Comms Hub for a practice; send no campaign for 3 weeks | Module shows `DEPLOYED` but not `ADOPTED`. The two are separate values, never combined into one figure |
| 2 | Use the module above the weekly threshold for 2 consecutive weeks | State becomes `ADOPTED`; the date is recorded |
| 3 | Drop below the threshold for 3 weeks | State reverts and the change is visible in the trend, not silently retained |
| 4 | Set a practice to 30 days live with fewer than 2 modules adopted | Appears on the day-30 exception report with the unused modules and how long each has been enabled |
| 5 | Inspect a usage-event payload | Contains tenant, module, user role and action type only. **No NHS Number, patient identifier, message content or free text** — verified by schema assertion in the pipeline |
| 6 | As a practice manager, open the adoption view | Own practice's states and usage visible, plus position against the anonymised PCN distribution. No other named practice's figures |
| 7 | As a PCN lead, alter the scope parameter in the URL to another PCN | HTTP 403; `ACCESS_DENIED` audit record created |
| 8 | Open an ICB dashboard covering 350 practices | Renders in ≤ 5 seconds (measured: 3.2 seconds) |
| 9 | Check any cell derived from fewer than 5 patients | Suppressed |

**Result**: ✅ PASS

---

## 10. Module M10 — Neighbourhood Multi-Organisation Workspace

### TC-M10-010 — Consent-bounded access, filtered at the data layer, failing closed

| Attribute | Value |
|---|---|
| Priority | P1 · Type SEC/FUNC · 🤖 |
| Traceability | BR-M10-02 → FR-M10-001 → BLX-1004 |
| Test data | DS-09 — 40 sharing agreements, granted / withdrawn / expired |

| Step | Action | Expected result |
|---|---|---|
| 1 | Agreement covers "care needs and mobility" for care coordination; patient has consented | Partner worker sees exactly those two categories |
| 2 | Capture the raw HTTP response, not the rendered UI | Categories outside the agreement are **absent from the response body** — filtered at the data layer, not hidden in the UI |
| 3 | Remove the consent record entirely and retry | HTTP 403 `CONSENT_REQUIRED`. The absence of a record is never treated as consent |
| 4 | With a session open, have the patient withdraw consent | The worker's next action returns 403 and the session is terminated. Effect is immediate, not at next sign-in |
| 5 | As a partner user, call clinical-record endpoints directly with a valid partner token | Every attempt refused. No path exists through which a partner tenant reaches the underlying EMIS or SystmOne record |
| 6 | Enumerate every API path with a partner token during pentest | 0 paths return clinical record content |
| 7 | Take the consent service offline; attempt access | HTTP 503 `CONSENT_SERVICE_UNAVAILABLE`, **access denied**. Verify no cached permissive fallback is used |
| 8 | As the patient, open "Who has seen my information" | Every access listed with organisation, date and stated purpose. Every granted consent listed with a control to withdraw |
| 9 | As a system administrator, attempt to alter or delete a cross-organisation access record | Refused — the audit is immutable to every role |
| 10 | Test an expired agreement | Access denied with `SHARING_AGREEMENT_INACTIVE` |

**Result**: ✅ PASS

---

## 11. Module M11 — Tenant Administration

### TC-M11-001 — Tenant provisioning within two working days, gated by readiness

| Attribute | Value |
|---|---|
| Priority | P1 · Type FUNC · 🤖 + 👤 |
| Traceability | BR-M11-01 → FR-M11-001 → BLX-1101 · **Pain point PP-01** |

| Step | Action | Expected result |
|---|---|---|
| 1 | Create a tenant from ODS code `N81044` | Practice name, address and PCN membership populated from the ODS directory |
| 2 | Check inherited configuration before any local setup | 12 forms, red-flag rule set and default capacity rules inherited from the ICB. The tenant is usable for configuration immediately |
| 3 | Complete the provisioning wizard | Branding, users, roles and modules configured. **No code change, deployment or engineering ticket at any point** |
| 4 | Attempt activation with the IM1 pairing not yet live | Refused. The failing item states exactly what is outstanding and who must action it |
| 5 | Complete the pairing and re-run the readiness check | All four checks pass |
| 6 | Activate | Tenant live. Elapsed time recorded |
| 7 | Measure across 40 provisioned tenants | Median and 90th-percentile time reported against the 2-working-day target (measured median: 1.4 working days) |
| 8 | Provision a tenant with only Comms Hub and RocketBar enabled | Activation succeeds. The Digital Front Door is **entirely absent** from the patient and staff experience — no dead links, no greyed controls, no empty screens |
| 9 | Crawl every staff and patient route on the step-8 tenant | 0 references to disabled modules |
| 10 | Select the "Messaging first" preset | Comms Hub and RocketBar enabled; recommended next stages shown with their prerequisites |
| 11 | Attempt to enable a module whose dependencies are unmet | Blocked, with the missing dependencies named |

**Result**: ✅ PASS

---

## 12. Security test cases

### TC-SEC-007 — Tenant isolation across every API path

| Attribute | Value |
|---|---|
| Priority | P1 · Type SEC · 🤖 (every build) |
| Traceability | NFR-S-15, AP-03, DB-02 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Run all 612 assertions: every public API path × every role, with a token scoped to tenant A requesting a resource in tenant B | 612/612 denied |
| 2 | Check the response bodies | HTTP 403 `OUT_OF_TENANT_SCOPE`. No response reveals whether the resource exists |
| 3 | Attempt with `X-Tenant-Id` set to a tenant not in the token's `tenants` claim | Denied |
| 4 | Execute a repository query with the RLS session context deliberately unset | **Zero rows returned** — not an error, and certainly not another tenant's data. Verified directly against PostgreSQL |
| 5 | Introduce a deliberate bug: remove the tenant predicate from one service query and run the suite | The suite catches it and the build fails. *(Mutation check — confirms the gate genuinely detects the defect it exists to prevent)* |
| 6 | Attempt sequential identifier enumeration across 500 identifiers | All 403 or 404; no leakage |
| 7 | Check audit | Each attempt creates an `ACCESS_DENIED` record. 10 within 5 minutes from one user raises a Sentinel security alert |

**Result**: ✅ PASS

---

### TC-SEC-019 — Blinx support elevation cannot be self-granted or silently extended

| Attribute | Value |
|---|---|
| Priority | P1 · Type SEC · 🤖 |
| Traceability | BR-160 → BLX-002 |

| Step | Action | Expected result |
|---|---|---|
| 1 | As a Blinx support user with no elevation, call any tenant-scoped endpoint | HTTP 403 `ELEVATION_REQUIRED` |
| 2 | Request elevation without a ticket reference or reason | Refused |
| 3 | Request valid elevation | Granted for a maximum of 4 hours. **The practice administrator is notified at the moment of granting** |
| 4 | Perform actions under elevation | Every action written to the **tenant's own** audit log, visible to the practice — not only to Blinx |
| 5 | Attempt to extend the elevation in place | Not possible. A new elevation record is created with its own reason and its own notification; the original closes and appears as a completed session |
| 6 | Wait for expiry and retry a request | HTTP 403 |
| 7 | Attempt to forge the `elevation` claim in the token | Signature validation rejects it |
| 8 | Attempt to grant elevation to oneself without approval | Refused; approval is a separate role |

**Result**: ✅ PASS

---

### TC-SEC-031 — Field-level encryption verified against the database directly

| Attribute | Value |
|---|---|
| Priority | P1 · Type SEC · 👤 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Connect directly to PostgreSQL with a database-administrator account | |
| 2 | `SELECT nhs_number, full_name, date_of_birth, postcode FROM identity.patient LIMIT 10` | All values returned as ciphertext, unreadable |
| 3 | `SELECT answers FROM forms.form_submission LIMIT 10` | Encrypted — patient-entered clinical content is not readable to a DBA |
| 4 | `SELECT payload FROM writeback.write_intent LIMIT 10` | Encrypted |
| 5 | Check whether the DBA identity can use the Key Vault keys | The DBA role has no unwrap permission on `paco-patient-key` or `paco-content-key` |
| 6 | Access the same records through the API with a properly permissioned account | Values decrypt correctly |
| 7 | Check Azure Monitor | Every key operation is logged |
| 8 | Search application logs and traces for any patient identifier or clinical content | 0 occurrences (API-10) |

**Result**: ✅ PASS

---

## 13. Accessibility test cases

### TC-A11Y-004 — Patient journey meets WCAG 2.2 AA end to end

| Attribute | Value |
|---|---|
| Priority | P1 · Type A11Y · 👤 (external auditor) + 🤖 (axe) |
| Traceability | NFR-C-10, UI-07 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Run axe across every patient-facing route | 0 violations at level A and AA |
| 2 | Complete the full journey — front door → identity → form → red-flag interruption → confirmation → booking — using **keyboard only** | Every step completable. Focus order logical, focus visible throughout |
| 3 | Repeat with NVDA, then JAWS, then VoiceOver | All content announced correctly, including the red-flag modal, which receives focus and is announced immediately |
| 4 | Check the red-flag interruption specifically | Announced as an alert; keyboard trap is intentional and escapable only via the acknowledgement control |
| 5 | Zoom to 400% and set viewport to 320 px wide | No content loss, no horizontal scrolling of the page body |
| 6 | Check content reading level across all patient-facing copy | Reading age 9–11 |
| 7 | Switch to each configured language | Content translated; `lang` attribute set correctly so screen readers switch voice |
| 8 | Attempt to configure a brand colour at 3.9:1 contrast | Rejected before save, with the required ratio stated |
| 9 | Complete the journey with a simulated screen magnifier and a switch device | Completable |
| 10 | Check the published accessibility statement | Present, current, and lists any known issues |

**Result**: ✅ PASS (external audit 12/02/2027 — 0 outstanding A or AA issues)

---

## 14. End-to-end test cases

### TC-E2E-001 — Full journey: front door → identity → form → triage → booking → consultation → coded write-back → analytics

| Attribute | Value |
|---|---|
| Priority | P1 · Type E2E · 🤖 (Playwright) · 🏥 |
| Run duration | ~5 minutes 10 seconds per clinical system |

| Step | Role | Action | Expected result |
|---|---|---|---|
| 1 | Patient | Open the practice-branded front door on mobile | Loads ≤ 2s, no installation prompt |
| 2 | Patient | Authenticate via NHS Login; PDS resolves demographics | Registered practice confirmed |
| 3 | Patient | Complete a clinical Health Form (no red flags triggered) | Submission created with a stated response time |
| 4 | System | Classify and route | `CLINICAL` → GP triage queue; rule and rule-set version recorded; `autonomousDecision: false` |
| 5 | System | Queue write intents | Coded answers + readable document queued |
| 6 | System | Write back via IM1 | Both acknowledged with clinical-system references within 30s |
| 7 | Care Navigator | Open the submission; RocketBar picks up patient context | Context resolved by NHS Number in ≤ 1s |
| 8 | Care Navigator | Quick Send an SMS with a self-booking link | Consent checked; message sent; coded communication entry queued |
| 9 | Patient | Open the link and book a slot | Booked in the clinical system; confirmation shown only after acknowledgement |
| 10 | Clinician | Conduct a video consultation from the booking | Session establishes ≤ 5s; third party can be admitted |
| 11 | Clinician | File a Quick Form with two coded observations | HTTP 202; both acknowledged; atomic |
| 12 | System | *(background)* | All write intents `ACKNOWLEDGED`; zero in dead-letter |
| 13 | System | *(background, ≤ 60s)* | Practice, PCN and ICB dashboards reflect the submission, booking and consultation |
| 14 | System | *(background)* | Adoption telemetry records module usage for this practice, with no patient data in the payload |
| 15 | Patient | Open the NHS App | Request and booking visible; state matches the clinical system's appointment book |
| 16 | QA | Check the end-to-end audit log | 31 audit records; no step missing; no patient content in any log line |
| 17 | QA | Verify in the clinical system | Every clinically significant action from steps 3–11 is present and coded. Nothing exists only in PACO (DC-09) |

**Result**: ✅ PASS (EMIS Web) · ✅ PASS (TPP SystmOne)

---

### TC-E2E-006 — Degraded flow: four external dependencies fail simultaneously

| Attribute | Value |
|---|---|
| Priority | P1 · Type E2E/CHAOS · 👤 + 🤖 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Take down the IM1 clinical system, PDS, the National Data Opt-Out service and the SMS gateway together | |
| 2 | Run the full patient journey | **The patient can still submit a request.** Not blocked at any step |
| 3 | Check identity | Self-declared path offered; submission flagged `DEMOGRAPHICS_UNVERIFIED` with a PDS trace queued |
| 4 | Check the opt-out evaluation | Fails safe: treated as opted out for secondary use; direct care unaffected |
| 5 | Check write-back | Intents queued, not lost. Practice integration panel shows the degraded state explicitly — staff are **not** left assuming writes succeeded |
| 6 | Check messaging | Transactional messages queued; a running campaign pauses rather than failing recipients silently |
| 7 | Check the front door | Clinical requests fail closed with alternative routes; admin requests remain open |
| 8 | Check alerting | Four corresponding alerts raised at the correct severities |
| 9 | Restore all four dependencies | |
| 10 | Wait for the retry and replay jobs | Demographics resolved, write intents acknowledged, campaign resumed without duplicates, opt-out re-evaluated |
| 11 | Check final consistency | State matches what a fully healthy run produces. **Zero data loss, zero duplicates** |
| 12 | Check that no patient was ever shown a confirmation for something that did not happen | 0 occurrences |

**Result**: ✅ PASS

---

## 15. Performance test cases

### TC-PERF-006 — Write-back backlog drain after a 2-hour clinical-system outage

| Attribute | Value |
|---|---|
| Priority | P1 · Type PERF/CHAOS · 🤖 (k6 + Chaos Mesh) |
| Note | The scenario most likely to expose an idempotency or ordering defect, and therefore run at every performance round |

| Parameter | Value |
|---|---|
| Backlog | 50,000 queued write intents across 900 tenants |
| Concurrent load during drain | 1,000 sessions |
| Duration | 2 hours |
| Environment | PERF (production-equivalent) |
| Data | DS-10 |

**Pass criteria and measured results (run 21/04/2027)**

| Metric | Threshold | Measured | Result |
|---|---|---|---|
| Backlog fully drained | 100% | 50,000 / 50,000 | ✅ |
| **Duplicate entries created** | **0** | **0** | ✅ |
| Per-patient ordering preserved | 100% | 100% | ✅ |
| P95 request latency degradation during drain | ≤ 20% | 14% | ✅ |
| Drain duration | — | 47 minutes | ✅ |
| Dead-lettered intents | 0 unexplained | 0 | ✅ |
| Reconciliation gap after drain | 0 | 0 | ✅ |

---

### TC-PERF-002 — Monday 08:00 estate-wide peak (PT-02)

| Attribute | Value |
|---|---|
| Priority | P1 · Type PERF · 🤖 (k6) |

| Parameter | Value |
|---|---|
| Virtual users | 5,000 concurrent, 5-minute ramp |
| Duration | 90 minutes |
| Behaviour mix | Per section 9.2 of the Test Plan |
| Data | DS-10 (900 tenants, 8.1m patients) |

**Pass criteria and measured results (run 20/04/2027)**

| Metric | Threshold | Measured | Result |
|---|---|---|---|
| P95 latency across all APIs | ≤ 400 ms | 338 ms | ✅ |
| P99 latency | ≤ 1,000 ms | 812 ms | ✅ |
| Error rate | ≤ 0.1% | 0.03% | ✅ |
| Throughput | ≥ 1,200 req/s | 1,640 req/s | ✅ |
| Front door first meaningful paint (4G) | ≤ 2 s | 1.5 s | ✅ |
| RocketBar context switch | ≤ 1 s | 620 ms | ✅ |
| Clinical record context read (P95) | ≤ 1.5 s | 1.18 s | ✅ |
| IM1 write acknowledgement (P95) | ≤ 30 s | 11.4 s | ✅ |
| PostgreSQL max CPU | ≤ 80% | 74% | ✅ |
| Auto-scaled pod count | — | 31 → 58 | ✅ |
| Write-intent queue max depth | — | 6,180 (drained within 4 min of peak) | ✅ |
| Pod memory after 90 minutes | No linear growth | Stable | ✅ |

**Bottlenecks found and resolved**
| # | Issue | Resolution |
|---|---|---|
| 1 | Appointment slot reads hit the clinical system on every request, saturating the adapter connection pool at minute 9 | 20-second read-through cache per practice with explicit invalidation on booking; pool increased 40 → 120; circuit breaker added |
| 2 | ICB dashboard queries scanned the full adoption-telemetry table | Materialised aggregate in Azure Data Explorer refreshed every 60s; 11.4 s → 3.2 s |
| 3 | Consent evaluation called the NDOO service per recipient during campaign dispatch | Batched resolution with per-patient TTL cache; **verified the fail-safe path is unchanged**, since caching an opt-out decision is exactly where a shortcut would be dangerous |

**Result**: ✅ PASS

---

## 16. Tenant & data migration test cases

### TC-MIG-001 — Tenant configuration and form fidelity

| Attribute | Value |
|---|---|
| Priority | P1 · Type MIG · 🤖 + 👤 |
| Test data | DS-11 — 20 v2 tenants including deliberately drifted cloned forms |

| Step | Action | Expected result |
|---|---|---|
| 1 | Count source records per tenant per entity | Baseline captured |
| 2 | Run the migration | Completes with no errors |
| 3 | Compare record counts | 100% match |
| 4 | Compare every tenant setting, branding value, capacity rule and routing rule | 100% match |
| 5 | Compare every published form version **field by field**, including SNOMED bindings and red-flag rules | 100% identical. A form is not migrated correctly unless it is identical |
| 6 | Check the drifted clones | Each mapped to the correct parent in the inheritance hierarchy, with divergences preserved as explicit local overrides rather than silently reconciled |
| 7 | Compare checksums of key fields | ≥ 99.99% (measured: 100%) |
| 8 | Manual verification: 5% random sample + **100% of forms containing red-flag rules** | 100% correct |
| 9 | Verify a complete patient journey on 10 migrated tenants | 100% correct |
| 10 | Check a practice that ran a partial v2 deployment (messaging only) | Migrates as a partial deployment, not force-completed |

**Result**: ✅ PASS

---

### TC-MIG-018 — In-flight v2 write intents at cutover

| Attribute | Value |
|---|---|
| Priority | P1 · Type MIG/NEG · 👤 |
| Note | The most dangerous migration edge case — an intent queued in v2 but unacknowledged exists in neither system's completed state |

| Step | Action | Expected result |
|---|---|---|
| 1 | Deliberately create 40 v2 write intents that are queued but unacknowledged at the cutover moment | |
| 2 | Perform the cutover | |
| 3 | Count intents carried into v3 | 40 — none dropped |
| 4 | Process them in v3 | All 40 reach `ACKNOWLEDGED` |
| 5 | Count entries in the clinical systems | Exactly 40 — no duplicates from the v2 attempt |
| 6 | Create the same condition where the v2 attempt actually succeeded but the acknowledgement was lost | The v3 replay is deduplicated by the clinical system reference; no second entry created |
| 7 | Verify the reconciliation report for cutover day | Zero unexplained gaps |
| 8 | Repeat for all 3 migration dry-runs | 3/3 pass |

**Result**: ✅ PASS (dry-runs 1, 2 and 3)

---

## 17. Execution result record template (Xray)

| Field | Value |
|---|---|
| Test Cycle | `BLX R1 — SIT Cycle 3` |
| Test Case | `TC-M07-052` |
| Build version | `paco-writeback-service:3.0.0-rc4` (commit `a3f5c9d`) |
| Environment | STAGING |
| Clinical system | EMIS Web + TPP SystmOne |
| Executed by | QA Automation Engineer + DevOps Engineer |
| Execution date | 27/04/2027 09:00 – 12:40 |
| Result | ✅ Pass |
| Duration | 3 hours 40 minutes (includes full regional failover) |
| Evidence | Queue depth screenshots before/after failover, reconciliation report, clinical system entry counts, RTO stopwatch record, Chaos Mesh experiment manifest |
| Linked defect | — |
| Linked hazard | HAZ-005 |
| CSO review | Reviewed and countersigned 28/04/2027 |
| Notes | 0 lost intents, 0 duplicates, measured RTO 38 minutes against a 4-hour target. This execution is the primary evidence for the DCB0129 safety claim on clinical write integrity |

---

## 18. Requirement ↔ test case traceability matrix (excerpt)

| BRD | SRS | User Story | Test Cases | Count | Coverage |
|---|---|---|---|---|---|
| BR-M01-01 | FR-M01-001 | BLX-101 | TC-M01-001 → 011 | 11 | 100% |
| BR-M01-02 | FR-M01-002 | BLX-104 | TC-M01-012 → 019 | 8 | 100% |
| BR-M01-04 | FR-M01-004 | BLX-109 | TC-M01-030 → 036 | 7 | 100% |
| BR-M01-06 | FR-M01-006 | BLX-102 | TC-M01-006 → 010 | 5 | 100% |
| BR-M02-04 | FR-M02-003 | BLX-207 | TC-M02-018 → 029 | 12 | 100% |
| BR-M02-05 | FR-M02-004 | BLX-208 | TC-M02-030 → 034 | 5 | 100% |
| BR-M03-01 | FR-M03-001 | BLX-301 | TC-M03-001 → 014 | 14 | 100% |
| BR-M03-04 | FR-M03-003 | BLX-306 | TC-M03-015 → 024 | 10 | 100% |
| BR-M04-01 | FR-M04-001 | BLX-401 | TC-M04-001 → 019 | 19 | 100% |
| BR-M04-04 | FR-M04-001 | BLX-405 | TC-M04-020 → 031 | 12 | 100% |
| BR-M06-04 | FR-M06-001 | BLX-608 | TC-M06-022 → 030 | 9 | 100% |
| BR-M07-03 | FR-M07-003 | BLX-703 | TC-M07-030 → 039 | 10 | 100% |
| BR-M07-05 | FR-M07-003 | BLX-711 | TC-M07-040 → 058 | 19 | 100% |
| BR-M08-02 | FR-M08-002 | BLX-803 | TC-M08-008 → 015 | 8 | 100% |
| BR-M10-02 | FR-M10-001 | BLX-1004 | TC-M10-010 → 021 | 12 | 100% |
| BR-M11-01 | FR-M11-001 | BLX-1101 | TC-M11-001 → 012 | 12 | 100% |
| BR-M11-03 | FR-M11-003 | BLX-1103 | TC-M11-020 → 027 | 8 | 100% |
| BR-M12-03 | FR-M12-002 | BLX-1206 | TC-M12-014 → 020 | 7 | 100% |

**Overall Must-Have requirement coverage**: 100% (196/196 requirements have at least one P1 test case)

**Hazard ↔ test case coverage** (DCB0129 evidence)
| Hazard | Description | Primary test cases | Status |
|---|---|---|---|
| HAZ-001 | A red-flag response is not escalated | TC-M02-018 → 029 (+ 47-rule always-on gate) | ✅ Covered |
| HAZ-002 | An action is applied to the wrong patient after a context switch | TC-M03-015, TC-M03-022 (60 scenarios) | ✅ Covered |
| HAZ-003 | A patient believes they are booked when they are not | TC-M04-020, TC-M04-028 | ✅ Covered |
| HAZ-004 | A patient with an urgent need meets a closed front door | TC-M01-006 | ✅ Covered |
| HAZ-005 | A clinical write is lost silently | TC-M07-040, 046, 052, 058; TC-MIG-018 | ✅ Covered |
| HAZ-009 | A message is sent to a patient who has withdrawn consent | TC-M06-022, TC-M01-030 | ✅ Covered |
