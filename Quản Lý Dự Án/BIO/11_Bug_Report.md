# BUG REPORT — PROJECT BIO (FEV3R Platform 2.0)

| Item | Content |
|---|---|
| Document ID | BIO-BUG-001 |
| Reporting period | Release R1 — 12/01 to 23/01/2027 |
| Tool | Jira Cloud — Project `BIO`, Issue type `Bug` |
| Prepared by | QA Lead, Project BIO |
| Date prepared | 23/01/2027 |

---

## 1. Defect Classification Conventions

### 1.1. Severity — assessed by QA

| Level | Definition | Example in the BIO/FEV3R context |
|---|---|---|
| **S1 — Blocker** | Fully blocks testing or operations; no temporary workaround | Cannot log in; the entire teleconsultation flow is blocked |
| **S2 — Critical** | Impacts patient safety, data loss/corruption, wrong money, or data leakage | Drug-interaction/allergy alert fails to fire; member double-charged; a patient's health record is visible to an unauthorized user |
| **S3 — Major** | A core function is wrong but a workaround exists | Cannot export an Excel report; consult queue served in the wrong order |
| **S4 — Minor** | A secondary function is wrong with limited impact | Wrong displayed date format; a misspelled UI label |
| **S5 — Trivial** | Cosmetic, no functional impact | Misaligned margins; a button color that does not match the design system |

### 1.2. Priority — decided by PM / Tech Lead

| Level | Handling requirement |
|---|---|
| **P1 — Immediate** | Fix now, pause other work. SLA: 4 hours |
| **P2 — High** | Fix within the current sprint. SLA: 2 working days |
| **P3 — Medium** | Fix in the next sprint. SLA: 10 working days |
| **P4 — Low** | Move to backlog, fix when time permits |

**Note**: Severity ≠ Priority. An S2 defect in a not-yet-live feature may be P3; an S4 defect visible to every user on a common screen may be P2.

### 1.3. Root Cause
`CODE` · `CONFIG` · `DATA` · `REQUIREMENT` (missing/ambiguous requirement) · `ENVIRONMENT` · `THIRD_PARTY` · `DESIGN`

### 1.4. Jira defect status workflow

```
New ──► Triaged ──► In Progress ──► Code Review ──► Ready for Retest
                                                          │
                                                          ▼
                                                     In Retest
                                                    ╱    │    ╲
                                            Verified  Reopened  (not reproduced)
                                                │         │           │
                                                ▼         ▼           ▼
                                             Closed  In Progress   Cannot Reproduce
                                                                        │
From Triaged it can move directly to:                                  ▼
  Rejected / Duplicate / Won't Fix / Deferred ─────────────────────► Closed
```

---

## 2. Release R1 Defect Overview

### 2.1. Statistics by severity

| Severity | Newly found | Closed | In progress | Deferred | Outstanding |
|---|---:|---:|---:|---:|---:|
| S1 — Blocker | 4 | 4 | 0 | 0 | **0** |
| S2 — Critical | 18 | 18 | 0 | 0 | **0** |
| S3 — Major | 47 | 44 | 2 | 1 | **2** |
| S4 — Minor | 63 | 51 | 5 | 7 | **5** |
| S5 — Trivial | 29 | 14 | 3 | 12 | **3** |
| **Total** | **161** | **131** | **10** | **20** | **10** |

### 2.2. Distribution by module

```
M05 Medication Delivery & Fulfilment  ████████████████████████████  38  (23.6%)
M02 Teleconsultation                  ███████████████████           26  (16.1%)
M03 Electronic Health Records (EHR)   ██████████████████            24  (14.9%)
M01 Onboarding & Identity             ██████████████                19  (11.8%)
M04 E-Prescription & Pharmacy         ████████████                  17  (10.6%)
Integration                           ██████████                    14   (8.7%)
Platform / Auth                       ████████                      11   (6.8%)
Performance                           ██████                         8   (5.0%)
Security                              ███                            4   (2.5%)
```

### 2.3. Distribution by root cause

| Root cause | Count | Share | Assessment |
|---|---:|---:|---|
| CODE | 78 | 48.4% | Mostly unhandled edge cases |
| REQUIREMENT | 34 | 21.1% | **Notable** — ACs do not fully describe the business rules, especially in M05 |
| CONFIG | 21 | 13.0% | Environment config, timezone, connection pool |
| DATA | 15 | 9.3% | Incomplete reference/catalog data (ICD-10, medicine catalog & pricing, drug-interaction data) |
| THIRD_PARTY | 9 | 5.6% | Behavior of the eKYC, pharmacy-partner and payment gateways differs from their documentation |
| DESIGN | 4 | 2.5% | UI designs did not cover error states |

### 2.4. Weekly trend

```
Defects
 45 │              ▓▓
 40 │           ▓▓ ▓▓
 35 │           ▓▓ ▓▓ ▓▓
 30 │        ▓▓ ▓▓ ▓▓ ▓▓
 25 │        ▓▓ ▓▓ ▓▓ ▓▓ ░░
 20 │     ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ░░
 15 │  ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ░░ ░░
 10 │  ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ░░ ░░
  5 │  ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ▓▓ ░░ ░░
    └──W1─W2─W3─W4─W5─W6─W7─W8──►
       12  18  22  31  42  28  14  8
       ▓ = newly found    ░ = stabilization phase
```
The week-5 peak (42 defects) coincides with the M05 integration-testing phase — the module with the most business rules. The clear downtrend from week 6 followed the adoption of ACT-018 (BA adds a decision table for stories with many rules).

### 2.5. Quality metrics

| Metric | Value | Target | Assessment |
|---|---|---|---|
| Defect density | 0.42 defects/story point | ≤ 0.50 | ✅ |
| Defect escape rate to UAT | 6.2% (10/161) | ≤ 10% | ✅ |
| Mean time to fix S1/S2 | 6.4 hours | ≤ 8 hours | ✅ |
| Mean time to fix S3 | 2.1 days | ≤ 2 days | 🟡 Near threshold |
| Reopen rate | 8.1% (13/161) | ≤ 10% | ✅ |
| "Cannot reproduce" rate | 3.7% (6/161) | ≤ 5% | ✅ |
| Share of REQUIREMENT defects | 21.1% | ≤ 15% | 🔴 **Over threshold — needs improvement** |

---

## 3. Detailed Representative Defects

---

### 🔴 BIO-B0142 — Incorrect co-pay charged for members with 100% medication coverage

| Field | Value |
|---|---|
| **Key** | BIO-B0142 |
| **Summary** | [M05] Incorrect co-pay for members whose plan covers medication 100% (coverage tier 2) |
| **Severity** | S2 — Critical |
| **Priority** | P1 — Immediate |
| **Module** | M05 — Medication Delivery & Fulfilment |
| **Environment Found** | UAT |
| **Build** | `bio-service-billing:1.0.0-rc2` (commit `7d2f8a1`) |
| **Reporter** | QA Engineer |
| **Assignee** | Backend Developer |
| **Sprint** | Sprint 9 |
| **Date found** | 13/01/2027 09:42 |
| **Date closed** | 13/01/2027 16:10 |
| **Related test case** | TC-M05-008 |
| **Related user story** | BIO-501 |

**Description**
For members whose plan fully covers the cost of delivered medication (corporate/employer-sponsored members and certain covered cohorts — coverage tier `2` on the member entitlement), the system still applies a 20% member co-pay, overcharging members who should pay nothing.

**Steps to reproduce**
1. Onboard a member with entitlement `FVR-MBR-0102345` (coverage tier `2`, coverage rate `100%`), in-plan
2. Doctor completes the consult and e-prescribes `Amoxicillin 500 mg × 21` (RM 18.90) and `Loratadine 10 mg × 10` (RM 44.10)
3. The order proceeds to the fulfilment/checkout screen
4. Observe the "Member co-pay" line

**Expected result**
| Total medication cost | RM 63.00 |
| Plan covers (100%) | RM 63.00 |
| Member co-pay | **RM 0.00** |
| Amount payable | **RM 0.00** |

**Actual result**
| Total medication cost | RM 63.00 |
| Plan covers | RM 50.40 |
| Member co-pay | **RM 12.60** ❌ |
| Amount payable | **RM 12.60** ❌ |

**Evidence**
- Checkout screenshot: `BIO-B0142-screenshot-01.png`
- API response `GET /v1/orders/BIO-ORD-2027-0044891/charges`: `BIO-B0142-api-response.json`
- Application log: `traceId = 8f14e45fceea467a`

**Impact**
- Overcharges the most sensitive member cohort (corporate-sponsored and fully-covered members)
- Serious legal and reputational risk
- Estimated to affect ~8% of all covered-medication orders

**Root Cause**: `CODE`
In `MedicationCoverageCalculator.calculate()`, `coverageRate` is read from the default plan-tier config instead of the `coverageRate` returned by the member-entitlement lookup. For every in-plan member, the system hardcodes `0.8`.

```java
// Defective code
BigDecimal rate = planConfig.getDefaultCoverageRate(planTier); // always returns 0.8

// Fixed code
BigDecimal rate = memberEntitlement.getCoverageRate()
    .orElseThrow(() -> new MissingCoverageRateException(memberId));
```

**Resolution**
- Read `coverageRate` directly from the member-entitlement lookup result
- Throw an explicit error when `coverageRate` is missing instead of silently using a default
- Add 6 unit tests for coverage rates 80%, 95%, 100% × in-plan/out-of-plan
- Add TC-M05-008 → TC-M05-013 to the automated regression suite

**Commit**: `bio-service-billing` — PR #279, commit `c4a9e12`
**Status**: ✅ Verified & Closed (retest 13/01/2027 16:10 by QA Engineer)

**Lesson learned**
The AC for BIO-501 described only the 80% coverage case. This is a textbook example of the `REQUIREMENT` defect class. Action ACT-018 (decision table for multi-rule stories) was raised directly from this class of defect.

---

### 🔴 BIO-B0155 — Signing a consultation note twice creates two records with the same version

| Field | Value |
|---|---|
| **Key** | BIO-B0155 |
| **Summary** | [M02] Clicking "Sign & Complete" twice in a row creates 2 records both with version = 1 |
| **Severity** | S2 — Critical |
| **Priority** | P1 — Immediate |
| **Module** | M02 — Teleconsultation |
| **Environment Found** | UAT |
| **Build** | `bio-service-clinical:1.0.0-rc3` |
| **Reporter** | QA Lead |
| **Assignee** | Backend Developer |
| **Date found** | 19/01/2027 11:15 |
| **Date closed** | 21/01/2027 10:30 |

**Description**
When a doctor clicks "Sign & Complete" twice quickly (because of a slow response, the user assumes the action was not registered), the system creates two `clinical_note` records both with `version = 1` for the same `consult_id`. Consequence: the consultation-note view is non-deterministic (depending on DB return order), and downstream artifacts (e-prescription generation and the FHIR export) may reference the wrong record.

**Steps to reproduce**
1. The doctor completes a full consultation note for a consult
2. Click "Sign & Complete" and enter the signing PIN / 2FA
3. While the system is processing (~2 seconds), click the button a second time
4. Query: `SELECT id, version FROM clinical.clinical_note WHERE consult_id = 'BIO-CST-2027-0045890'`

**Expected result**: 1 record, `version = 1`
**Actual result**: 2 records, both `version = 1`, different `id`

**Reproduction frequency**: 7/10 times (easy to reproduce when the network is slow or the DB is under load)

**Root Cause**: `CODE`
Two overlapping issues:
1. The submit button is not disabled after the first click (frontend)
2. There is no unique constraint on `(consult_id, version)` and no optimistic locking (backend) — two transactions both read `MAX(version) = 0` and then both write `version = 1`

**Resolution**
- **Backend**: add a DB-level `UNIQUE (consult_id, version)` constraint; add a `@Version` column for optimistic locking; handle `OptimisticLockException` with a bounded retry
- **Frontend**: disable the button and show a spinner immediately on click, re-enable only on response
- **API**: require an `Idempotency-Key` header on the signing endpoint
- Data-cleanup migration: found 3 duplicate records on UAT; kept the one with a valid signature and removed the other (with a record of the action)

```sql
-- V1.0.24__add_unique_constraint_clinical_note_version.sql
ALTER TABLE clinical.clinical_note
  ADD CONSTRAINT uq_clinical_note_consult_version UNIQUE (consult_id, version);
```

**Commit**: PR #291 (`bio-service-clinical`), PR #292 (`bio-web-portal`)
**Status**: ✅ Verified & Closed

**Additional checks after the fix**
- Ran 200 concurrent signing requests for the same consult → only 1 record was created, 199 requests received HTTP 409 with a clear message
- Reviewed all other endpoints that create financial/legal data for the same weakness → found 2 more, raised BIO-B0163 and BIO-B0164

---

### 🟠 BIO-B0148 — eKYC identity-verification timeouts at peak hours

| Field | Value |
|---|---|
| **Key** | BIO-B0148 |
| **Summary** | [M01] Mass eKYC verification timeouts when calling the identity provider during 8:00–9:00 |
| **Severity** | S3 — Major |
| **Priority** | P2 — High |
| **Module** | M01 / Integration |
| **Environment Found** | PERF |
| **Reporter** | DevOps/Cloud Engineer |
| **Assignee** | DevOps/Cloud Engineer |
| **Date found** | 09/01/2027 (during the PT-02 run) |
| **Date closed** | 15/01/2027 |

**Description**
In the PT-02 peak-load scenario, from minute 22 onward the timeout rate on calls to the eKYC identity provider spiked to 34%. Members were moved en masse to the `KYC_PENDING` state, creating a downstream identity-verification reconciliation backlog.

**Evidence**
- k6 report: `PT-02-run-20270109.html`
- Grafana panel "eKYC Adapter — Connection Pool": pool reached 100% from minute 22
- Log: `HikariPool-ekyc — Connection is not available, request timed out after 10000ms` (appeared 4,281 times)

**Root Cause**: `CONFIG`
The connection pool for the HTTP client calling the eKYC provider was left at the default of 20 connections. With 3,000 CCU and a 5% registration rate, the number of concurrent requests far exceeded 20. There was also no circuit breaker, so requests queued and timed out together.

**Resolution**
```yaml
ekyc:
  client:
    max-connections: 80          # from 20
    max-connections-per-route: 80
    connect-timeout: 3s
    read-timeout: 8s             # from 10s
resilience4j:
  circuitbreaker:
    instances:
      ekycGateway:
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        sliding-window-size: 20
  bulkhead:
    instances:
      ekycGateway:
        max-concurrent-calls: 60
```
- Increased the connection pool to 80
- Added a circuit breaker: when the error rate exceeds 50%, open the circuit for 30 seconds and fall straight through to degraded mode instead of making users wait 10 seconds
- Increased the TTL of the verification-result cache from 6 hours to 24 hours (a member re-registering the same day does not need a fresh call)
- Added an asynchronous processing queue for non-urgent verifications

**Results after the fix** (PT-02 re-run on 16/01)
| Metric | Before | After |
|---|---|---|
| Timeout rate | 34% | 0.8% |
| Wait time when the gateway fails | 10s | 0.2s (circuit breaker open) |
| Cache hit rate | 41% | 78% |

**Status**: ✅ Verified & Closed

---

### 🟠 BIO-B0151 — Dispensing manifest missing the poison-schedule field for scheduled medicines

| Field | Value |
|---|---|
| **Key** | BIO-B0151 |
| **Summary** | [M05] The pharmacy dispensing manifest omits the `poison_schedule` field for scheduled-poison medicines |
| **Severity** | S3 — Major |
| **Priority** | P2 — High |
| **Module** | M05 |
| **Reporter** | QA Lead |
| **Assignee** | Backend Developer |
| **Date found** | 17/01/2027 |
| **Date closed** | 21/01/2027 |

**Description**
When an order contains a medicine classified as a scheduled poison under the Poisons Act 1952, the generated dispensing manifest sent to the fulfilling pharmacy partner omits the `poison_schedule` field (the controlled-drug classification required by the dispensing partner). The pharmacy partner rejects these dispensing requests.

**Steps to reproduce**
1. Create an order containing a scheduled medicine, e.g. `Codeine 30 mg (Group C poison)`
2. Run the dispensing-manifest generation
3. Open the manifest payload and locate the element for that medicine

**Expected result**: element `<poison_schedule>C</poison_schedule>` is present
**Actual result**: the element does not exist

**Root Cause**: `REQUIREMENT` + `DATA`
- The SRS listed only the manifest fields for regular medicines and did not specify the extra fields required for scheduled poisons
- The system's medicine catalog had no classification column for the poison schedule (Group A/B/C/D)

**Resolution**
- BA added specification FR-M05-002 with all 4 fields required for scheduled poisons
- Added a `poison_schedule` column to `medicine_catalog` and populated the data for 187 medicines classified as scheduled poisons (supplied and signed off by the Pharmacy/Regulatory team)
- Updated the manifest generator
- Added a pre-validation rule: `RULE_POISON_SCHEDULE_MISSING` — blocks an order containing a scheduled medicine that lacks a classification

**Status**: ✅ Verified & Closed
A test manifest was submitted to the pharmacy partner's test environment on 22/01 and was accepted.

---

### 🟡 BIO-B0159 — Daily consult queue number does not reset at 00:00

| Field | Value |
|---|---|
| **Key** | BIO-B0159 |
| **Summary** | [M01] The queue-number reset CronJob runs on UTC instead of Malaysia time |
| **Severity** | S3 — Major |
| **Priority** | P2 — High |
| **Module** | M01 / Infrastructure |
| **Reporter** | QA Engineer |
| **Assignee** | DevOps/Cloud Engineer |
| **Date found** | 18/01/2027 |
| **Initial status** | 🔴 Blocked 2 days (awaiting EKS cluster config confirmation) |
| **Date closed** | 22/01/2027 |

**Description**
The daily consult queue reference number does not reset to 1 at 00:00 Malaysia time; it resets at 08:00 in the morning — exactly when members start their morning consults — causing duplicate queue numbers.

**Root Cause**: `CONFIG`
The CronJob on EKS runs on UTC. The expression `0 0 * * *` corresponds to 08:00 Malaysia time (UTC+8).

**Resolution**
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: reset-queue-number
spec:
  schedule: "0 0 * * *"
  timeZone: "Asia/Kuala_Lumpur"   # supported from Kubernetes 1.27+
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: reset-job
              env:
                - name: TZ
                  value: "Asia/Kuala_Lumpur"
```

**Extended action**
DevOps reviewed all **14 CronJobs** in the system and found 5 more affected the same way:
| Job | Impact if the time is wrong |
|---|---|
| `daily-revenue-snapshot` | Revenue closed on the wrong day |
| `subscription-expiry-alert` | Expiry reminders sent at the wrong time |
| `payment-retry-job` | No serious impact |
| `uat-data-reset` | Resets data during QA working hours |
| `audit-log-archival` | Archives with the wrong date boundary |

All were fixed and added to the manifest-review checklist.

**Status**: ✅ Verified & Closed

---

### 🟢 BIO-B0161 — Garbled characters when exporting to Excel

| Field | Value |
|---|---|
| **Key** | BIO-B0161 |
| **Summary** | [M12] The revenue report export to Excel garbles non-ASCII characters |
| **Severity** | S4 — Minor |
| **Priority** | P3 — Medium |
| **Reporter** | Business Analyst |
| **Assignee** | Frontend Developer |
| **Date closed** | 22/01/2027 |

**Description**: Doctor names and plan/medicine names containing non-ASCII characters (Malay, Chinese and Tamil names) display as garbled characters when the exported Excel file is opened.

**Root Cause**: `CODE` — the CSV export library does not write a UTF-8 BOM, and Excel defaults to reading it as ANSI.

**Resolution**: Switched to a true `.xlsx` export (using Apache POI) instead of a renamed CSV; for endpoints that still need CSV, prepend the UTF-8 BOM `﻿` at the start of the file.

**Status**: ✅ Verified & Closed

---

## 4. Defects Outstanding at the R1 Cut-off

### 4.1. In progress (10 defects)

| Key | Summary | Sev | Pri | Module | Assignee | Target close | Blocks go-live? |
|---|---|---|---|---|---|---|---|
| BIO-B0163 | Race condition when creating delivery orders concurrently | S3 | P2 | M05 | Backend Developer | 26/01 | ⚠️ Must close before go-live |
| BIO-B0164 | Race condition when recording duplicate payments | S3 | P2 | M05 | Backend Developer | 26/01 | ⚠️ Must close before go-live |
| BIO-B0166 | Consult queue does not auto-refresh when a new patient joins | S4 | P3 | M02 | Frontend Developer | 03/02 | No |
| BIO-B0168 | Drug-interaction warning tooltip clipped on screens < 1400px | S4 | P3 | M04 | Frontend Developer | 03/02 | No |
| BIO-B0169 | Sorting the "Consult Date" column in reports is wrong with null values | S4 | P3 | M12 | Frontend Developer | 03/02 | No |
| BIO-B0171 | Print error surfaces a raw technical message instead of a friendly one | S4 | P3 | M01 | Frontend Developer | 03/02 | No |
| BIO-B0172 | "Order Reference" label misspelled on the delivery note printout | S5 | P4 | M05 | Frontend Developer | 10/02 | No |
| BIO-B0173 | Status icon does not match the design system | S5 | P4 | Platform | Frontend Developer | 10/02 | No |
| BIO-B0174 | Uneven spacing between field groups | S5 | P4 | M02 | Frontend Developer | 10/02 | No |
| BIO-B0165 | Member search is slow when the search term is ≤ 2 characters | S3 | P3 | M01 | Backend Developer | 03/02 | No (a minimum 3-character debounce is in place as a workaround) |

### 4.2. Deferred defects — 20 defects

All are S4/S5, reviewed and approved for deferral by the Business Owner to Release R2 or the hypercare phase. The full list is in the Jira filter `BIO — Deferred to R2`.

**Deferral acceptance principles**
- No S1/S2 defect may be deferred
- An S3 may be deferred only when there is a workaround accepted by users in writing
- Every deferred defect must have a specific planned resolution date

---

## 5. Analysis and Lessons Learned

### 5.1. The three most notable root-cause groups

**(1) Requirements that do not cover all cases — 34 defects (21.1%)**

This is the group most in need of improvement. Most are concentrated in M05 (medication delivery, coverage & fulfilment) — where many business rules interleave: plan tier × employer entitlement × medicine schedule × coverage/co-pay threshold. ACs written in Gherkin for individual scenarios do not cover every combination.

*Action*: from Sprint 9, every story with ≥ 3 business rules must include a decision table listing all combinations, reviewed jointly by BA and QA before the story enters Ready for Dev (ACT-018). Early result: REQUIREMENT-group defects fell from 12 (Sprint 8) to 4 (Sprint 9).

**(2) Concurrency — 5 defects, of which 3 are S2**

BIO-B0155, BIO-B0163 and BIO-B0164 are all the same pattern: missing unique constraints and optimistic locking on critical data-creation operations. This class of defect is hard to catch with manual testing.

*Action*: added a "concurrency control" item to the code-review checklist; QA Automation built a test suite that fires concurrent requests at all 18 endpoints that create financial/legal data.

**(3) Environment configuration — 21 defects (13%)**

Mostly timezone and connection-pool issues. Common trait: they only surface on a PROD-like environment or under high load.

*Action*: made early performance testing (from Sprint 8) standard practice; added a timezone-check step to the Kubernetes manifest-review checklist.

### 5.2. What went well

- No S1/S2 defect was left outstanding at the R1 cut-off
- Mean time to fix critical defects was 6.4 hours, better than the 8-hour SLA
- Running performance tests from Sprint 8 rather than at the end of the project surfaced BIO-B0148 before it could become a real incident on go-live day
- When fixing BIO-B0155, the team proactively reviewed similar spots and found 2 more defects of the same class — the right approach, not just a point fix

### 5.3. Recommendations for Release R2

1. Apply decision tables from the outset for the Business Platform modules — subscription/billing (M08) has more complex rules than delivery coverage (proration, 7-day-trial conversion, refunds)
2. Run performance tests for the Business Platform flows (especially the employer analytics dashboard that aggregates across many corporate accounts and employees) from Sprint 11, not waiting until Sprint 15
3. Raise the automation coverage of M08 to at least 85% before UAT — manual billing reconciliation is very time-consuming
4. Have the finance lead review the ACs of stories that generate ledger entries, in the same way the Medical Director / clinical pharmacist reviewed the ACs for drug interactions and e-prescription

---

## 6. Standard Bug Report Template (Jira Bug Template)

```
Summary: [Module] Short description of the symptom (do not state a presumed cause)

*Environment*
- Environment: DEV / UAT / STAGING / PROD
- Build/Version: <image name>:<tag> (commit <sha>)
- Browser / Device:
- Test account and role:
- Corporate account / tenant (if applicable):

*Steps to reproduce*
1.
2.
3.

*Expected result*


*Actual result*


*Reproduction frequency*: x/10 times

*Evidence*
- Screenshot / video
- traceId:
- Request/Response (with patient data masked)
- Related logs

*Business impact*
Who is affected, how many users, is there a workaround

*Related test case*: TC-xxx-xxx
*Related user story*: BIO-xxx
```

**Mandatory rules when reporting a defect**
- ❌ **Do not** attach real patient data. Screenshots must mask full name, IC/passport number, member ID and phone number (PDPA 2010)
- ✅ Always record the `traceId` — it is the fastest way for a developer to find the logs
- ✅ State the reproduction frequency clearly; for intermittent defects, describe the conditions under which they appear
- ✅ If you find a workaround, note it so users and the PM can weigh the priority
