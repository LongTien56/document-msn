# RELEASE NOTE — BLX R1.0.0

> **PACO Platform 3.0 — Access & Communications Core**
> Released **20/02/2027**

| Item | Detail |
|---|---|
| Document ID | BLX-RN-R1.0.0 |
| Version | R1.0.0 |
| Release type | Major Release — first pilot General Availability |
| Release date | 20/02/2027, 07:00 (GMT) |
| Deployment scope | 12 pilot practices, NHS Cheshire & Merseyside (6 EMIS Web, 6 TPP SystmOne) |
| Approved by | Chief Technology Officer, Blinx Solutions Ltd; Clinical Safety Officer (DCB0129); Project Manager (PM, Project BLX) |
| Related documents | BLX-TSR-001 (Test Summary Report), BLX-DC-001 (Deployment Checklist), BLX-CSCR-R1 (Clinical Safety Case Report) |

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; databases **RDS MySQL + PostgreSQL + Amazon Redshift**; branch model `development` → `pre-prod` → `uat` → `master`; infrastructure **AWS** (not Azure). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. Summary

This is the first pilot release of PACO Platform 3.0, the multi-tenant rebuild of the Blinx Healthcare Patient And Care Optimiser. It replaces PACO v2 for 12 pilot practices and delivers the complete patient-access journey (M01–M04, M06, M07): from the practice-branded Digital Front Door, through Health Form capture and total triage, into the RocketBar staff toolbar, patient self-booking against the live appointment book, and the Communications Hub — with every clinically significant action written back to EMIS Web or TPP SystmOne as SNOMED CT-coded data.

**Highlights**
- **A clinical write is never lost.** Every write to the patient record is queued, acknowledged, retried, reconciled and read back. An unconfirmed write raises an alert to Blinx and a visible warning to the practice — it is never silently dropped. Proven under pod failure and full regional failover with zero loss and zero duplicates
- **Deep integration with both EMIS Web and TPP SystmOne** via NHS Digital IM1 — reading the record, interrogating and booking the appointment book, and filing coded data, with identical staff-facing behaviour on both
- **No app download for patients.** Every patient journey works from a link in a mobile browser
- **Configure once, inherit everywhere.** Forms, red-flag rules and templates are authored at national, ICB or PCN level and inherited by practices — replacing the per-practice cloning that produced hundreds of drifting copies in v2
- **Consent evaluated at the moment of sending**, per recipient, across every organisation — with the exclusion breakdown shown before any campaign can be dispatched
- **WCAG 2.2 AA throughout**, independently audited, with multi-language translation and an urgent-care route that cannot be configured off

---

## 2. Component Versions

| Component | Version | Image tag | Commit |
|---|---|---|---|
| `paco-service-identity` (staff & patient auth — M01) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-frontdoor` (Digital Front Door — M01) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-consent` (consent, preference, NDOO — M01) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-forms` (Health Forms & Quick Forms — M02, M03) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-triage` (total triage & red-flag engine — M02) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-appointments` (self-booking — M04) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-navigation` (Care Navigation & Connect — M04) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-comms` (Communications Hub — M06) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-clinical-integration` (IM1 / GP Connect — M07) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-writeback` (write-intent queue — M07) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-terminology` (SNOMED CT UK Edition) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-audit` | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-service-notification` | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-web-staff` (staff application + RocketBar) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-web-patient` (patient PWA) | 3.0.0 | `3.0.0-f8a3c91` | `f8a3c91` |
| `paco-infra` (Helm chart) | 3.0.0 | — | `e2b7d44` |
| Database schema | `V3.0.28` | — | EF Core migration |

**Platform**
| Component | Version |
|---|---|
| Azure Kubernetes Service | 1.31 |
| Azure Database for PostgreSQL Flexible Server | 16.4 |
| Azure Event Hubs | Premium (Kafka 3.7 protocol) |
| Azure Service Bus | Premium |
| Azure Cache for Redis | 7.2 |
| Azure Data Explorer | Current |
| .NET Runtime | .NET 8 (LTS) |
| SNOMED CT UK Edition | 2027 January release |

---

## 3. New Features

### 3.1. M01 — Digital Front Door & Patient Identity

| # | Feature | Jira |
|---|---|---|
| ✨ | Practice-branded Digital Front Door, embeddable in the practice website, reachable by link or QR, with no app download | BLX-101 |
| ✨ | Patient identity via NHS Login with demographics and registered practice resolved from PDS | BLX-104 |
| ✨ | Self-declared identity path for patients without NHS Login, clearly flagged for staff verification and never written to the record until matched | BLX-105 |
| ✨ | One consent, preference and National Data Opt-Out state per patient, enforced across every organisation and channel | BLX-109 |
| ✨ | Practice capacity rules — daily caps, cut-off times, holiday closure, manual switch-off and PCN overflow — always presenting an alternative route, never a dead end | BLX-102 |
| ✨ | WCAG 2.2 AA throughout, with on-page translation into the languages each practice configures | BLX-103 |
| ✨ | Cross-organisation duplicate identity detection using NHS Number and weighted demographic matching | BLX-106 |
| ✨ | Degraded mode: patients can still submit when PDS, NHS Login or the opt-out service is unavailable | BLX-108 |

### 3.2. M02 — Online Consultation & Total Triage

| # | Feature | Jira |
|---|---|---|
| ✨ | Health Forms capturing structured, SNOMED CT-bound answers rather than free text alone | BLX-201 |
| ✨ | Total triage: every request classified as clinical, administrative or urgent and routed to the correct practice queue, with the deciding rule recorded | BLX-205 |
| ✨ | **Red-flag escalation** — the journey is interrupted at the moment a concerning answer is given, presenting the urgent-care instruction. The submission is created even if the patient abandons the form | BLX-207 |
| ✨ | Nationally mandated red-flag rules are locked and cannot be removed by a practice; local rules require named clinical approval | BLX-207 |
| ✨ | **No autonomous clinical decision** — all triage logic is clinician-authored, every routed request remains subject to clinician review, and no clinical request can be closed by an automated process | BLX-208 |
| ✨ | Inherited form library (National → ICB → PCN → Practice) with controlled local override, version control and change propagation | BLX-206 |
| ✨ | Save and resume a partially completed form via a one-time link | BLX-209 |
| ✨ | Every completed form filed to the clinical record as coded data plus a readable document | BLX-203 |

### 3.3. M03 — RocketBar & Quick Forms

| # | Feature | Jira |
|---|---|---|
| ✨ | **RocketBar** — a persistent staff toolbar over EMIS Web and TPP SystmOne that follows the patient currently open, so staff never re-select the patient | BLX-301 |
| ✨ | **Quick Send** — SMS or email to the patient in three clicks, optionally with a single-use, patient-bound self-booking link | BLX-302 |
| ✨ | **Quick Forms** — structured capture filed to the record as SNOMED CT-coded data, atomically | BLX-306 |
| ✨ | Review submitted health forms and uploaded documents without leaving the clinical system | BLX-303 |
| ✨ | Every message sent from the toolbar recorded in the patient's record as a coded communication entry | BLX-304 |
| ✨ | Patient name, date of birth and NHS Number displayed on every confirm action | BLX-307 |
| ✨ | Identical staff-facing behaviour on both clinical systems; unsupported capabilities are hidden, never shown and failing | BLX-305 |

### 3.4. M04 — Appointment Self-Booking & Care Navigation

| # | Feature | Jira |
|---|---|---|
| ✨ | Patient self-booking directly into the practice appointment book from a link, with no app download | BLX-405 |
| ✨ | **The clinical system is the sole authority** — a confirmation is only shown after the clinical system acknowledges the booking. PACO never holds an appointment that does not exist there | BLX-405 |
| ✨ | Patient self-cancel and self-reschedule, releasing the slot in the clinical system immediately | BLX-402 |
| ✨ | Intelligent reminders with one-tap confirm, cancel or rebook, targeting a 20% DNA reduction | BLX-401 |
| ✨ | Slot eligibility read and enforced from the clinical system's own rules — a patient is never offered a slot they cannot have | BLX-405 |
| ✨ | Waiting list: a released slot is automatically offered to the next eligible patient | BLX-403 |
| ✨ | **Care Navigation and Connect** — route a patient to the right service across the practice, PCN, community provider or VCFSE sector, with the destination coded into the record | BLX-406 |
| ✨ | PCN-level pooled booking where locally configured | BLX-404 |

### 3.5. M06 — Communications Hub

| # | Feature | Jira |
|---|---|---|
| ✨ | Cohort campaigns by SMS and email at practice, PCN, Place or ICB scope | BLX-601 |
| ✨ | **Consent, preference, opt-out and communication needs evaluated per recipient at the moment of dispatch** — not at scheduling | BLX-608 |
| ✨ | Itemised exclusion breakdown, which must be viewed before a campaign can be dispatched | BLX-608 |
| ✨ | Second-approver authorisation for campaigns above a practice-configured threshold | BLX-608 |
| ✨ | Email design studio for non-technical staff, with accessibility validation that blocks publication on any WCAG failure | BLX-602 |
| ✨ | **Call and recall** with automatic cohort refresh before each wave, removing patients already seen and coded | BLX-605 |
| ✨ | Resumable dispatch: a gateway failure pauses the campaign and resume does not duplicate sends | BLX-606 |
| ✨ | Multi-language message variants selected from the patient's recorded language preference | BLX-610 |
| ✨ | Benefit measurement showing staff time saved, with the coefficient, its source and the underlying event counts | BLX-609 |

### 3.6. M07 — Clinical System Interoperability

| # | Feature | Jira |
|---|---|---|
| ✨ | NHS Digital **IM1** integration with EMIS Web and TPP SystmOne — record read, appointment book read/write, coded write-back | BLX-701, BLX-713 |
| ✨ | **Guaranteed coded write-back**: every intent is queued durably, retried with back-off, dead-lettered and alerted on failure, and reconciled daily against the clinical system itself | BLX-711 |
| ✨ | Idempotent replay — a retry or a replay after failover can never duplicate an entry in a patient's record | BLX-711 |
| ✨ | Per-patient ordering, so an amendment can never overtake the entry it amends | BLX-711 |
| ✨ | Practice-visible integration health: queue depth, last successful write, failure rate | BLX-712 |
| ✨ | Structural rejections fail immediately with a plain-language reason, rather than consuming retries | BLX-711 |
| ✨ | All clinical-system access behind a single adapter, so a supplier interface change is contained to one component | BLX-702 |
| ✨ | GP Connect fallback for cross-organisation access where IM1 is not available | BLX-714 |

### 3.7. Platform & Security

| # | Feature | Jira |
|---|---|---|
| ✨ | Federated identity — Microsoft Entra ID and NHS CIS2 for staff, NHS Login for patients. **MFA mandatory for every staff account with no exemption path** | BLX-001 |
| ✨ | Tenant isolation enforced at the database layer by row-level security — a missing filter returns nothing, never another practice's data | BLX-002 |
| ✨ | Blinx support access requires a time-boxed, audited elevation naming a ticket reference; the practice is notified at the moment it is granted and sees every action in its own audit log | BLX-002 |
| ✨ | Immutable audit of every access to and change of patient data, including the lawful basis | BLX-005 |
| ✨ | Field-level encryption of NHS Number, demographics, form answers and write-intent payloads — unreadable to a database administrator | BLX-006 |
| ✨ | All data resident in the UK: Azure UK South, with UK West for disaster recovery | — |

---

## 4. Migrated Data

R1 covers the 12 pilot practices. Wave 1 migration of the remaining 168 v2 practices follows from 13/03/2027 in batches of 30.

| Data type | Volume | Period |
|---|---:|---|
| Practice tenants | 12 | — |
| Patient records (PACO references) | 108,412 | 2022 – 2027 |
| Published form definitions and versions | 384 | 2022 – 2027 |
| Form submissions | 291,847 | 2022 – 2027 |
| Messages and campaign recipient records | 1,842,206 | 2022 – 2027 |
| Consent records | 126,033 | 2022 – 2027 |
| Configuration items (branding, capacity, routing, templates) | 4,118 | — |
| Audit records | 8,942,551 | 2022 – 2027 |
| **In-flight write intents carried across the cutover** | **31** | — |

Reconciliation match rate: **100%**. Every published form was compared field by field, including SNOMED bindings and red-flag rules, and every one is identical.

The 31 in-flight write intents deserve a note. These were queued in v2 but unacknowledged at the cutover moment — they existed in neither system's completed state. All 31 were carried into v3, processed, and confirmed present in the clinical record. None was duplicated from the original v2 attempt. This is the migration edge case the team considered most dangerous, and it was rehearsed in all three dry-runs before the real cutover.

Drifted cloned forms from v2 were mapped to their correct parent in the new inheritance hierarchy, with divergences preserved as explicit local overrides rather than silently reconciled. Practices can now see what they have overridden and why.

---

## 5. Fixed Bugs

| Jira | Severity | Clinical | Description |
|---|---|---|---|
| BLX-B0091 | Critical | High | Write intents were marked as acknowledged on an EMIS `202 Accepted` response, so a proportion of clinical entries were never written while PACO believed they had succeeded |
| BLX-B0104 | Critical | High | Booking confirmation was dispatched on request submission rather than on clinical-system acknowledgement, so patients could be told an appointment existed when it did not |
| BLX-B0118 | Critical | Medium | Campaign dispatch used the consent state cached at scheduling, so a patient who withdrew consent in between still received the message |
| BLX-B0107 | Major | Medium | RocketBar patient context bled between workstations sharing a staff account, a common front-desk arrangement |
| BLX-B0129 | Major | Medium | Coded communication write-back was raised for SMS but not for email, so the record showed no evidence the patient had been contacted |
| BLX-B0133 | Major | Low | Resuming a campaign after a gateway outage re-sent to recipients dispatched since the last checkpoint |
| BLX-B0136 | Major | Low | Scheduler jobs ran in UTC, shifting every scheduled campaign and recall wave by an hour across the BST transition |
| BLX-B0124 | Major | None | Campaign exclusion breakdown under-counted recipients excluded for letter-only communication needs |
| BLX-B0139 | Minor | None | Email design studio accepted a link colour below the WCAG contrast threshold |
| — | — | — | *(and 107 further defects — full list in the Jira filter `BLX — Fixed in R1.0.0`)* |

**Two High-severity security findings were remediated following the CHECK-scheme penetration test:**
- Rate limiting could be bypassed by manipulating the `X-Forwarded-For` header
- An expired support elevation was still accepted for up to 90 seconds because of a cached authorisation decision

**Ten accessibility findings were remediated following the independent WCAG 2.2 AA audit**, including one on the red-flag interruption modal, which did not receive screen-reader focus on open. That finding sat on a safety control, and is treated in the Clinical Safety Case Report as a safety finding rather than only an accessibility one.

---

## 6. User-Impacting Changes

### 6.1. Workflow Changes

| Role | Change | Note |
|---|---|---|
| **Patients** | Requests go through the practice's Digital Front Door rather than by telephone for routine matters | The telephone route remains and is always offered. Nothing forces a patient online |
| **Patients** | Sign in with NHS Login where they have it; otherwise the practice will confirm identity before acting | Both paths are supported; the self-declared path is clearly flagged to staff |
| **Patients** | Book, cancel and reschedule appointments themselves from a link | No app to install, no account to create |
| **Reception / Care Navigators** | RocketBar follows the patient open in the clinical system — no re-selection | The single biggest workflow change; also the most-praised feature in UAT |
| **Reception / Care Navigators** | Quick Send replaces the call-back for routine appointment offers | Measured in UAT: 4 min 10 s → 1 min 05 s per routine request |
| **Reception / Care Navigators** | Every confirm action shows the patient's name, date of birth and NHS Number and must be confirmed against it | An extra click, deliberately. It is the mitigation for wrong-patient actions |
| **GPs / ANPs** | PACO activity appears in the record as coded data, not as an attached document | Findable later; contributes to QOF and cohorting |
| **GPs / ANPs** | Quick Forms file coded observations without leaving the clinical system | Filing is atomic — either all entries reach the record or none do, and you are told which |
| **Practice Managers** | Forms, red-flag rules and templates are inherited, not cloned. A national change arrives automatically | Local override remains available except where a setting is locked for clinical safety |
| **Practice Managers** | Campaign exclusions must be reviewed before dispatch | Cannot be skipped. Campaigns above the configured threshold need a second approver |
| **All staff** | MFA is required on every account, with no exemption | Including shared front-desk accounts. Individual accounts are strongly recommended |
| **All staff** | The practice can see its own integration health and its own audit log, including any Blinx support access | Support access always notifies the practice at the moment it is granted |

### 6.2. Client (Workstation) Requirements

| Item | Requirement |
|---|---|
| Browser | Latest Chrome, Edge, Firefox or Safari (or the two previous versions) |
| Screen resolution | Minimum 1366 × 768; RocketBar remains usable at 1280 × 720 alongside the clinical system |
| Clinical system | EMIS Web or TPP SystmOne, on a supported version, with IM1 pairing live |
| Connectivity | Minimum 5 Mbps, stable |
| Authentication | Microsoft Entra ID account or NHS CIS2 smartcard; MFA enrolled |
| Patient device | Any mobile or desktop browser, iOS 15+ / Android 10+. **No installation required** |

**RocketBar desktop host download**: `https://app.blinxpaco.com/downloads/paco-rocketbar-3.0.0.msi`

---

## 7. Known Issues

| Jira | Description | Impact | Workaround | Target fix |
|---|---|---|---|---|
| BLX-B0146 | The submission queue does not auto-refresh when a new submission arrives | Reception, GPs | Refresh the queue, or rely on the RocketBar badge count which does update | R1.0.1 (24/02/2027) |
| BLX-B0148 | The exclusion breakdown panel is clipped below 1280px width | Practice Managers | Scroll horizontally or reduce browser zoom | R1.0.1 |
| BLX-B0150 | Sorting the "Submitted" column is incorrect for rows with no timestamp | All staff | Filter out incomplete rows before sorting | R1.0.1 |
| BLX-B0152 | The printed patient information sheet loses the practice logo | Reception | Content is correct; only the logo is missing | R1.0.1 |
| BLX-B0154 | The "Care Navigation" label is truncated in the Welsh-language variant | Patients | No functional impact | R1.0.1 |
| RR-02 | RocketBar context switch is measurably slower on TPP SystmOne (780 ms) than on EMIS Web (540 ms) | TPP practices | Within the 1-second SLA; no action needed by practices. Measured weekly during hypercare | Under investigation |
| CR-2027-011 | No at-a-glance indicator of whether a submission has already been actioned by reception | GPs | Open the submission to see its status | R2 (10/04/2027) |
| — | Module adoption telemetry | Blinx, ICB | Adoption is measured manually per pilot practice during R1 | R2 (10/04/2027) |
| — | Self-service tenant provisioning | Implementation team | R1 tenants are provisioned by the implementation team | R2 (10/04/2027) |
| — | NHS App integration | Patients | Requests and bookings are visible in PACO but not yet in the NHS App | R3 (15/05/2027) |

---

## 8. Deployment Window

| Milestone | Time | Detail |
|---|---|---|
| Notice to pilot practices | 13/02/2027 | Email + implementation contact call |
| Code Freeze | 17/02/2027 18:00 | No further merges into `release/R1` |
| Clinical Safety Case Report signed | 18/02/2027 | Prerequisite for deployment — without it the release does not proceed |
| PACO v2 switched to read-only | 19/02/2027 20:00 | Friday evening, outside core NHS hours |
| Tenant migration start | 19/02/2027 20:30 | 12 pilot tenants |
| Migration & reconciliation complete | 20/02/2027 02:40 | Estimated 6 hours 10 minutes |
| **In-flight write-intent carry-over verified** | 20/02/2027 03:10 | 31 intents confirmed carried and processed |
| Production application deployment | 20/02/2027 03:10 – 03:50 | |
| Post-deployment checks | 20/02/2027 03:50 – 07:00 | 48-item smoke test, including a live coded write to each clinical system |
| **Platform opened to practices** | **20/02/2027 07:00** | |
| Maintenance window closed | 20/02/2027 07:00 | Total downtime: **11 hours**, entirely outside core NHS hours |

**20/02/2027 falls on a Saturday.** Pilot practices open the Digital Front Door on Monday 22/02 at 07:00, giving the support team a full weekend of live-but-quiet operation and Monday morning coverage at the estate's busiest hour.

---

## 9. Rollback Plan

If a serious incident cannot be resolved within 2 hours, the deployment team will trigger a rollback per runbook `RB-ROLLBACK-R1`.

| Step | Detail | Estimated time |
|---|---|---|
| 1 | Rollback decision (CTO + PM + **CSO** agreement) | 10 minutes |
| 2 | Notify all pilot practices and the ICB | 5 minutes |
| 3 | **Drain the write-intent queue** — process or safely quarantine every queued intent before switching back | 15–30 minutes |
| 4 | Return PACO v2 to read/write mode | 15 minutes |
| 5 | Extract data created on v3 and re-import into v2 | 20–40 minutes |
| 6 | Redirect DNS back to v2 | 10 minutes |
| 7 | Confirm v2 operating normally; verify no clinical write was lost in either direction | 25 minutes |
| **Total** | | **~2 hours** |

**Step 3 is not optional and cannot be shortened.** Rolling back with intents still queued would strand clinical writes between two systems — the exact failure the architecture exists to prevent. If the queue cannot be drained, the rollback pauses until it can.

**Per-tenant rollback** is also available and takes approximately 6 minutes. This is what Wave 1 depends on: a single practice can be returned to v2 without affecting the others.

**Rehearsed on 03/02/2027** — whole release 31 minutes, single tenant 6 minutes, both with a non-empty write-intent queue and zero loss.

**Rollback trigger conditions**
- The Digital Front Door or submission flow unavailable for more than 30 continuous minutes during core NHS hours
- **Any evidence of a clinical write being lost without alerting** — this triggers rollback immediately, without waiting for the 2-hour window
- Any evidence of cross-tenant data exposure
- A red-flag escalation failing to fire
- Three or more P1 incidents within the first 4 hours
- A serious security incident

---

## 10. Post-Release Support

### 10.1. Dedicated Support

| Track | Days 1–10 | Days 11–30 | After day 30 |
|---|---|---|---|
| Per pilot practice | 2 named implementation contacts | 1 named contact | Shared implementation team |
| Clinical Safety Officer | On call for any clinical-impact incident | On call | Weekly review |
| Engineering on-call | 24/7 | 24/7 | 24/7 |
| ICB reporting | Daily | Twice weekly | Weekly to the Deployment Board |

### 10.2. Support Channels

| Channel | Details | Hours |
|---|---|---|
| Named implementation contact | Direct line and email per practice | 08:00 – 18:30, Mon–Fri |
| Support portal | `https://support.blinxpaco.com` | 24/7 |
| On-call (P1 incidents) | PagerDuty → on-call engineer | 24/7 |
| Teams channel | `Blinx PACO — Cheshire & Merseyside Pilot` | Business hours |
| Email | `support@blinxhealthcare.com` | Response within 4 business hours |
| **Clinical safety concerns** | `clinicalsafety@blinxhealthcare.com` — routed directly to the CSO, not through the support queue | 24/7 |

### 10.3. Incident Response Commitments

| Level | Definition | Response time | Resolution time |
|---|---|---|---|
| P1 | Platform down, patient safety affected, or a clinical write lost | 15 minutes | 4 hours |
| P2 | Major function broken, workaround available | 1 hour | 1 business day |
| P3 | Minor function broken | 4 hours | 5 business days |
| P4 | Questions, improvement suggestions | 1 business day | Per release plan |

**Any incident with a possible clinical impact is a P1 regardless of how many users it affects.** A single patient is enough.

---

## 11. Accompanying Documentation

| Document | Link |
|---|---|
| Getting started — Reception & Care Navigators | `https://blinx.atlassian.net/wiki/spaces/BLX/reception-guide` |
| Getting started — GPs & ANPs | `https://blinx.atlassian.net/wiki/spaces/BLX/clinician-guide` |
| Getting started — Practice Managers | `https://blinx.atlassian.net/wiki/spaces/BLX/practice-manager-guide` |
| RocketBar quick-reference card (printable, one page) | `https://blinx.atlassian.net/wiki/spaces/BLX/rocketbar-card` |
| Configuring capacity rules and the Digital Front Door | `https://blinx.atlassian.net/wiki/spaces/BLX/frontdoor-config` |
| Running a campaign safely — consent, exclusions and approval | `https://blinx.atlassian.net/wiki/spaces/BLX/campaign-guide` |
| Understanding integration health | `https://blinx.atlassian.net/wiki/spaces/BLX/integration-health` |
| Patient-facing help pages | `https://blinxpaco.com/help` |
| Accessibility statement | `https://blinxpaco.com/accessibility` |
| Training videos (14 videos, 2–6 minutes each) | `https://blinx.atlassian.net/wiki/spaces/BLX/videos` |
| API documentation (OpenAPI) | `https://api.blinxpaco.com/docs` |
| Operations runbooks | `https://blinx.atlassian.net/wiki/spaces/BLX/runbooks` |
| **DCB0160 evidence pack for deploying organisations** | Provided to each practice and the ICB on request |

---

## 12. Upcoming Release Roadmap

| Version | Target date | Main content |
|---|---|---|
| **R1.0.1** | 24/02/2027 | Patch for known minor issues (BLX-B0146, B0148, B0150, B0152, B0154) |
| **R1.1.0** | 13/03/2027 | Wave 1 — migration of the remaining 168 PACO v2 practices in batches of 30; assisted-completion mode for reception; submission-actioned indicator |
| **R2.0.0** | 10/04/2027 | Virtual Consultation (M05), Real-Time Analytics & Population Health incl. **module adoption telemetry** (M08), Neighbourhood Multi-Organisation Workspace (M10), self-service Tenant Administration (M11) |
| **R2.1.0** | 01/05/2027 | Wave 3 — neighbourhood partner organisations (social care, local authority, VCFSE) |
| **R3.0.0** | 15/05/2027 | Long-Term Condition & Chronic Disease Management (M09), National Integration Services incl. **NHS App**, e-RS self-referral and MESH (M12); rollout to 900 practices |

---

## 13. Acknowledgements

This release is the result of six months of work by the project team, together with the direct involvement of 47 people across 12 pilot practices during acceptance testing. The feedback from UAT — particularly from reception staff and care navigators, who use the tool most and had the sharpest observations about where it got in the way — surfaced problems the engineering team could not have found. BLX-B0107, a wrong-patient risk arising from shared front-desk accounts, was found by a practice manager walking us through how the front desk actually works. No test case in the plan would have caught it.

Thank you also to the Patient Participation Group members who gave their time to test the patient journey, including one participant who completed the full journey using a screen reader and told us plainly what did not work.

And to the NHS Cheshire & Merseyside ICB digital primary care team, for sponsoring the pilot and for holding us to the adoption question rather than the deployment count.

---

*For any questions about this release, please contact: Project Manager — Project BLX — `pmo@blinxhealthcare.com`*
*For clinical safety concerns: `clinicalsafety@blinxhealthcare.com`*
