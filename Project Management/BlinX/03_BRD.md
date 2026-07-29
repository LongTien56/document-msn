# BUSINESS REQUIREMENTS DOCUMENT (BRD) — PROJECT BLX

| Item | Content |
|---|---|
| Document ID | BLX-BRD-001 |
| Version | v1.0 |
| Issue date | 16/10/2026 |
| Author | Business Analyst (Clinical / Primary Care), Business Analyst (Platform / Commercial) |
| Reviewer | Project Manager (PM, Project BLX), Chief Technology Officer, Clinical Safety Officer |
| Approver | Michaela Jones (Healthcare Product Lead), Gareth Bartlett (CEO) |

### Version history
| Version | Date | Editor | Change description |
|---|---|---|---|
| v0.5 | 25/09/2026 | Business Analyst (Clinical / Primary Care) | Draft of the Practice & Patient Access Platform section |
| v0.8 | 09/10/2026 | Business Analyst (Platform / Commercial) | Added the Neighbourhood & System Platform section |
| v1.0 | 16/10/2026 | Both Business Analysts | Finalized after the review workshop with pilot practices and the ICB; Requirement Freeze locked |

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; databases **RDS MySQL + PostgreSQL + Amazon Redshift**; branch model `development` → `pre-prod` → `uat` → `master`; infrastructure **AWS** (not Azure). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. Executive Summary

Blinx Solutions Ltd (trading as **Blinx Healthcare**) operates **PACO — Patient And Care Optimiser**, a cloud SaaS platform for NHS primary care in England, launched in October 2022. PACO does not replace the clinical system of record; it *wraps around* **EMIS Web** and **TPP SystmOne** through **NHS Digital IM1** integration, reading from and writing to the clinical record, interrogating and booking appointment books, posting consultation notes and filing **SNOMED CT**-coded data. It brings Analytics, Digital Communications, Health Forms, Digital Front Door, Patient Self-Booking and virtual/mobile consultation together behind a single staff toolbar, **RocketBar**.

PACO is live across an NHS Primary Care Pilot led by **NHS Cheshire and Merseyside ICB** and independently evaluated by **Health Innovation North West Coast**. Published outcomes include **26,000+ minutes of staff time saved** since February 2023, **100+ days of administration time saved** from a single health-form campaign, **1,500+ fewer inbound calls in one month across one PCN**, a **15% reduction in DNA rates** (up to **80%** where intelligent reminders and self-rescheduling are fully adopted), and a **5% average increase in appointment utilisation**.

The current platform (PACO v2) was architected around the **individual GP practice**. Scaling to ICB and neighbourhood level has exposed three structural limits: tenant provisioning is largely manual and cannot absorb hundreds of practices; the platform has no module-level adoption telemetry, so the "steady but uneven" adoption identified by the independent evaluation cannot be measured or targeted; and integration stops at the practice boundary, so shared working across health, social care, local government and VCFSE organisations is not supported.

Project BLX delivers **PACO Platform 3.0** — a multi-tenant, cloud-native rebuild on **Microsoft Azure (UK South / UK West)** that combines the **Practice & Patient Access Platform** (Digital Front Door, Online Consultation & Total Triage, RocketBar, Self-Booking & Care Navigation, Virtual Consultation, Comms Hub, Clinical System Interoperability) with the **Neighbourhood & System Platform** (Real-Time Analytics & Population Health, Long-Term Condition Management, Neighbourhood Multi-Organisation Workspace, Tenant Administration, National Integration Services). A patient request flows from the practice-branded front door through triage, appointment, consultation and coded write-back to the clinical record in one continuous data flow, while the same events populate practice, PCN, Place and ICB analytics in real time.

**Expected commercial value to Blinx over 3 years:**
| Value source | Estimate (GBP/year) |
|---|---:|
| Subscription revenue growth (180 → 900 practices live) | 1,450,000 |
| Reduced cost to implement a practice (self-service tenant provisioning: ~10 days → ~2 days) | 180,000 |
| Reduced infrastructure TCO (per-practice deployment → shared multi-tenant estate) | 130,000 |
| Reduced support cost (self-service configuration + adoption telemetry targeting) | 95,000 |
| Neighbourhood partner organisations (social care / local authority / VCFSE) | 120,000 |
| Avoided repeat assurance cost per ICB deployment (single versioned DTAC/DSPT/DCB0129 evidence base) | 60,000 |
| **Total benefit/year** | **2,035,000** |

*Investment of GBP 1,850,000 + operating cost of ~GBP 150,000/year (post-go-live Azure run ~GBP 12,500/month) → ROI reaches break-even in the 14th month after go-live.*

**Expected value to the NHS (the commissioning case)** — modelled per practice per year, at 900 practices:
| Benefit | Per practice / year | Estate (900 practices) |
|---|---:|---:|
| Administrative staff time released (≥ 600 minutes/week) | ~520 hours | ~468,000 hours |
| Inbound calls avoided (≥ 25% reduction) | ~18,000 calls | ~16.2m calls |
| Appointments recovered through DNA reduction (≥ 20%) | ~640 slots | ~576,000 slots |

## 2. Current-State Analysis (As-Is)

### 2.1. Current System Map

| System | Technology | Scope | Problem |
|---|---|---|---|
| PACO v2 application | Practice-scoped web application, per-tenant database, single-region hosting | All PACO modules | Designed around one practice; onboarding an ICB requires manual provisioning per practice; no PCN/Place/ICB aggregation layer |
| IM1 integration layer | Per-practice pairing, synchronous calls to EMIS Web / TPP SystmOne | Clinical record read/write | Failures are only visible in application logs; no queue, retry or replay; a failed write can be silently lost |
| Health Forms & templates | Configuration stored per practice, cloned by hand when a new practice starts | M02, M03 | No shared form library; the same form is maintained hundreds of times over |
| Comms & campaigns | Per-practice campaign store, third-party SMS gateway | M06 | No cross-practice campaign; consent and opt-out state is not centrally reconciled against the National Data Opt-Out |
| Reporting | Batch reports generated from the tenant database | M08 | Descriptive only; no cohorting, no at-risk identification, no adoption telemetry |
| Assurance evidence | Documents assembled manually per ICB procurement | DTAC / DSPT / DCB0129 | Re-created for each deployment; not versioned against releases; slows ICB onboarding by weeks |

### 2.2. Pain Points

| ID | Pain point | Affected function | Severity |
|---|---|---|---|
| PP-01 | Provisioning a new practice tenant takes ~10 working days of manual configuration; an ICB of 350 practices cannot be onboarded within a commissioning year | Implementation, Commercial | Very high |
| PP-02 | Adoption is "steady but uneven" (independent evaluation) — practices deploy but do not use the platform, and Blinx cannot see which modules are unused at which practice | Implementation, Product | Very high |
| PP-03 | IM1 writes to the clinical record can fail silently; there is no queue, retry, replay or reconciliation, so a consultation note may not reach EMIS/SystmOne | Clinical safety, Practice | Very high |
| PP-04 | Health Forms and templates are cloned per practice; a national template change must be applied by hand hundreds of times, with drift between copies | Product, Support | High |
| PP-05 | No PCN / Place / ICB aggregated view; system-level commissioners cannot see access, utilisation or demand across their footprint | ICB, PCN | Very high |
| PP-06 | Analytics are descriptive only — no cohorting or at-risk identification, so proactive long-term condition management is not possible | Clinical, ICB | High |
| PP-07 | Practices operating a phased rollout (messaging or call-and-recall first, Digital Front Door later) are not supported by configuration; staged adoption is a manual workaround | Implementation | High |
| PP-08 | Integration stops at the practice boundary — social care, local authority and VCFSE partners cannot be given a bounded, consented view or receive onward referrals | Neighbourhood partners | High |
| PP-09 | Consent, communication preference and National Data Opt-Out state are held per practice, not reconciled centrally; a patient registered at two organisations may receive contradictory handling | IG, Legal | Very high |
| PP-10 | DTAC / DSPT / DCB0129 evidence is re-assembled for every ICB procurement and is not versioned to a release, adding weeks to each deployment | Assurance, Commercial | High |
| PP-11 | Patients cannot see their PACO requests or bookings in the NHS App, so the practice still fields "did you get my form?" calls | Patients, Reception | Medium |
| PP-12 | No cross-practice cover model — a PCN cannot pool care-navigation or triage capacity at the neighbourhood level during surges | PCN, Practice | Medium |

## 3. Target Business Model (To-Be)

### 3.1. Patient Access & Triage Flow (To-Be)

```
[1] Patient enters the practice-branded Digital Front Door
    (practice website / QR / SMS link / NHS App — no app download required)
        ↓
[2] Identity: NHS Login → PDS demographics match → registered practice resolved
        ↓ (National Data Opt-Out and consent state checked centrally)
[3] Patient completes a Health Form — clinical request, admin request, or self-referral
        ↓
[4] Total Triage: request classified (clinical / administrative / urgent),
    practice capacity rules applied (switch-off / overflow to PCN cover)
        ↓
   ┌────────────┬───────────────┬───────────────┐
   ↓            ↓               ↓               ↓
[5a] Route to  [5b] Offer      [5c] Care       [5d] Signpost
     clinician      self-book        Navigation      to VCFSE /
     workflow       appointment      & Connect       community
                    (no app)         → PCN/community  service
        ↓                ↓                ↓               ↓
[6] Clinician opens RocketBar over EMIS / SystmOne — form, documents and
    history in one toolbar; Quick Send SMS/email; Quick Forms capture
        ↓
[7] Consultation: in-person, telephone, video or web chat
        ↓
[8] AUTOMATIC (background): consultation note + SNOMED CT codes written back
    to the clinical record via IM1; documents filed; appointment status updated;
    every write acknowledged, retried on failure, and reconciled
        ↓
[9] Patient notified of outcome (SMS / email / NHS App); booking and request
    visible to the patient without calling the practice
        ↓
[10] Events stream to analytics → practice / PCN / Place / ICB dashboards
     refresh in real time; module adoption telemetry updated
        ↓
[11] Population health: at-risk cohorts recalculated → LTC recall campaigns
     and waiting lists generated automatically for the next cycle
```

### 3.2. Business Design Principles

| # | Principle | Meaning |
|---|---|---|
| BP-01 | **The clinical system of record stays authoritative** | PACO wraps EMIS Web / TPP SystmOne; it never becomes a parallel patient record. Every clinically meaningful action is written back and coded |
| BP-02 | **No write is ever lost** | Every IM1 write is queued, acknowledged, retried and reconciled. An unconfirmed write raises an operational alert, never a silent failure |
| BP-03 | **No app download** | Every patient journey must work in a mobile browser from a link, with no installation, account creation barrier or store dependency |
| BP-04 | **Configure once, inherit everywhere** | Forms, templates and campaigns are authored at national/ICB/PCN level and inherited by practices, with local override — never cloned |
| BP-05 | **Adoption is measured, not assumed** | Every module emits usage telemetry per practice; "deployed" and "adopted" are distinct, separately reported states |
| BP-06 | **Consent and opt-out are resolved centrally** | Consent, communication preference and National Data Opt-Out are held once per patient and enforced at every channel and organisation |
| BP-07 | **Accessible by default** | WCAG 2.2 AA, plain English, and multi-language translation on every patient-facing journey — health inequality is a design constraint, not a feature |
| BP-08 | **Never block access for technical reasons** | If a downstream dependency (IM1, PDS, SMS gateway) is unavailable, the patient can still submit a request; it is queued and processed when the dependency returns |
| BP-09 | **Staged adoption is a supported configuration** | A practice may enable modules in any order (messaging → call and recall → Digital Front Door); the platform supports partial deployment as a first-class state |

## 4. Business Requirements

*MoSCoW priority notation: **M**=Must Have, **S**=Should Have, **C**=Could Have, **W**=Won't Have (this phase)*

### 4.1. M01 — Digital Front Door & Patient Identity

| ID | Requirement | Priority | Source | Related Pain Point |
|---|---|---|---|---|
| BR-M01-01 | The system must present a practice-branded digital front door, embeddable in the practice website and reachable by direct link or QR, requiring no app download | M | Healthcare Product Lead | PP-11 |
| BR-M01-02 | The system must authenticate patients via **NHS Login** and resolve demographics and registered practice via **PDS** | M | CTO | PP-09 |
| BR-M01-03 | The system must allow a patient with no NHS Login to submit a request using verified identity fields (name, DOB, postcode, NHS number where known), flagged for staff verification | M | Practice Manager | PP-11 |
| BR-M01-04 | The system must check and enforce the **National Data Opt-Out** and the patient's communication consent before any processing or contact | M | IG Lead | PP-09 |
| BR-M01-05 | The system must meet **WCAG 2.2 AA** and offer on-page translation into the languages configured by the practice | M | Healthcare Product Lead | PP-11 |
| BR-M01-06 | The system must allow a practice to switch the front door off, restrict it to administrative requests, or overflow it to PCN cover, on a schedule or on demand | M | Practice Manager | PP-07, PP-12 |
| BR-M01-07 | The system must detect duplicate patient identities across organisations using NHS number, and where absent, name + DOB + postcode, and warn before creating a record | M | IG Lead | PP-09 |
| BR-M01-08 | The system should allow a patient to act on behalf of a dependant (child or cared-for adult) under a proxy-access model | S | Practice Manager | — |
| BR-M01-09 | The system could offer a low-bandwidth / text-only mode for patients on constrained connections | C | Product | PP-11 |

### 4.2. M02 — Online Consultation & Total Triage

| ID | Requirement | Priority | Source |
|---|---|---|---|
| BR-M02-01 | The system must allow patients to submit clinical and administrative requests via **Health Forms**, capturing structured, codeable answers rather than free text alone | M | Healthcare Product Lead |
| BR-M02-02 | The system must classify every submitted request as clinical, administrative or urgent, and route it to the correct practice workflow queue | M | Practice Manager |
| BR-M02-03 | The system must apply practice-configured capacity rules (daily caps, cut-off times, holiday closure, overflow to PCN) and tell the patient clearly what will happen next | M | Practice Manager |
| BR-M02-04 | The system must escalate any response matching a practice-configured red-flag rule, presenting the patient with the appropriate urgent-care instruction (999 / 111 / contact practice now) | M | Clinical Safety Officer |
| BR-M02-05 | The system must **not** make an autonomous clinical decision; all triage rules are clinician-configured, and every routed request remains subject to clinician review | M | Clinical Safety Officer |
| BR-M02-06 | The system must provide a shared national/ICB form library that practices inherit and may locally override, with version control and change propagation | M | Product | 
| BR-M02-07 | The system must file the completed form into the patient's clinical record as a coded entry plus a readable document, via IM1 | M | Clinical Safety Officer |
| BR-M02-08 | The system should allow a patient to save and resume a partially completed form | S | Product |
| BR-M02-09 | The system should support photo upload against a request (e.g. a skin lesion), with retention and consent rules applied | S | GP representative |

### 4.3. M03 — RocketBar & Quick Forms

| ID | Requirement | Priority | Source |
|---|---|---|---|
| BR-M03-01 | The system must provide a persistent staff toolbar (**RocketBar**) that sits over EMIS Web / TPP SystmOne and follows the patient currently open in the clinical system | M | Healthcare Product Lead |
| BR-M03-02 | The toolbar must allow staff to send an SMS or email to the patient (**Quick Send**), optionally containing a self-booking link, in under 3 clicks | M | Care Navigator |
| BR-M03-03 | The toolbar must allow staff to review the patient's submitted health forms and uploaded documents without leaving the clinical system | M | GP representative |
| BR-M03-04 | The toolbar must allow staff to record structured information via **Quick Forms** and file it to the record as SNOMED CT-coded data | M | Clinical Safety Officer |
| BR-M03-05 | Every message sent from the toolbar must be written into the patient's record as a coded communication entry | M | Clinical Safety Officer |
| BR-M03-06 | The toolbar must operate on both EMIS Web and TPP SystmOne with identical staff-facing behaviour | M | Product |
| BR-M03-07 | The toolbar should support message templates maintained at practice and PCN level | S | Practice Manager |
| BR-M03-08 | The toolbar could support a mobile (tablet/phone) mode for clinicians consulting away from the desk | C | GP representative |

### 4.4. M04 — Appointment Self-Booking & Care Navigation

| ID | Requirement | Priority | Source |
|---|---|---|---|
| BR-M04-01 | The system must allow a patient to book an appointment into the practice appointment book from a link, with no app download and no account setup barrier | M | Healthcare Product Lead |
| BR-M04-02 | The system must allow a patient to cancel or reschedule their own appointment, releasing the slot back to the book immediately | M | Practice Manager |
| BR-M04-03 | The system must send intelligent appointment reminders (configurable channel and timing) with one-tap confirm / cancel / rebook, targeting a ≥ 20% DNA reduction | M | Practice Manager |
| BR-M04-04 | The system must respect slot type, clinician, duration and booking-rule restrictions defined in EMIS/SystmOne — a patient must never be able to book a slot they are not eligible for | M | Clinical Safety Officer |
| BR-M04-05 | The system must provide **Care Navigation and Connect**, allowing staff to route a patient to the appropriate service across the practice, PCN, community provider or VCFSE sector, and record the onward destination in the record | M | Care Navigator |
| BR-M04-06 | The system must support PCN-level pooled booking, so a patient may be offered capacity at another practice in the neighbourhood where locally configured | M | PCN Digital Lead |
| BR-M04-07 | The system should support waiting-list management — automatically offering a released slot to the next eligible patient | S | Practice Manager |
| BR-M04-08 | The system should report DNA rate and appointment utilisation per practice, clinician and slot type | S | Practice Manager |

### 4.5. M05 — Virtual Consultation

| ID | Requirement | Priority | Source |
|---|---|---|---|
| BR-M05-01 | The system must support browser-based video consultation for the patient, with no download, launched from a link | M | Healthcare Product Lead |
| BR-M05-02 | The system must support text-based web chat between patient and practice, with the transcript filed to the record | M | Product |
| BR-M05-03 | The system must code every virtual consultation into the clinical record with the correct consultation-type SNOMED code | M | Clinical Safety Officer |
| BR-M05-04 | The system must allow the clinician to invite a third party (interpreter, carer, another clinician) into a video consultation | M | GP representative |
| BR-M05-05 | The system must degrade gracefully to audio-only when bandwidth is insufficient, and offer a telephone fallback | M | Clinical Safety Officer |
| BR-M05-06 | The system must not record or store video or audio content by default; where a practice enables recording it must be explicitly consented and retention-bounded | M | IG Lead |
| BR-M05-07 | The system should support sending a document or image to the patient mid-consultation | S | GP representative |

### 4.6. M06 — Communications Hub

| ID | Requirement | Priority |
|---|---|---|
| BR-M06-01 | The system must send SMS and email to patient cohorts, at practice, PCN, Place or ICB scope | M |
| BR-M06-02 | The system must provide an email design studio allowing non-technical staff to build branded, accessible messages without HTML | M |
| BR-M06-03 | The system must support **call and recall** campaigns driven by a cohort definition, with automatic exclusion of patients already actioned | M |
| BR-M06-04 | The system must check consent, communication preference and National Data Opt-Out before every send, and honour opt-out immediately across all organisations | M |
| BR-M06-05 | The system must write every outbound communication into the patient's clinical record as a coded entry | M |
| BR-M06-06 | The system must comply with **PECR** for electronic marketing and provide a documented lawful basis for each campaign type | M |
| BR-M06-07 | The system must report campaign delivery, open, click and action rates, and the staff time saved versus a telephone equivalent | M |
| BR-M06-08 | The system should support scheduled and recurring campaigns (e.g. seasonal vaccination) with automatic cohort refresh | S |
| BR-M06-09 | The system should support multi-language message variants selected by the patient's recorded language preference | S |

### 4.7. M07 — Clinical System Interoperability

| ID | Requirement | Priority |
|---|---|---|
| BR-M07-01 | The system must integrate with **EMIS Web** and **TPP SystmOne** via **NHS Digital IM1 pairing**, covering the Bulk, Transactional and Patient Facing Services interfaces as applicable | M |
| BR-M07-02 | The system must read the patient record (problems, medications, allergies, recent consultations, test results) to present context to staff | M |
| BR-M07-03 | The system must write consultation notes, documents and **SNOMED CT**-coded data back to the record | M |
| BR-M07-04 | The system must interrogate and book into practice appointment books, honouring all slot and booking rules | M |
| BR-M07-05 | Every write must be queued, acknowledged and retried on failure, with a reconciliation report and an operational alert for any write unconfirmed after a defined threshold — no write may fail silently | M |
| BR-M07-06 | The system must abstract all clinical-system access behind a single internal adapter, so a change by EMIS or TPP is contained to one component | M |
| BR-M07-07 | The system must support **GP Connect** (Access Record: Structured / HTML, and Appointment Management) for cross-organisation access where IM1 is not available | M |
| BR-M07-08 | The system must operate correctly for patients registered at practices using either clinical system, and support neighbourhoods that mix both | M |
| BR-M07-09 | The system should surface integration health per practice (last successful read/write, queue depth, failure rate) to the support team | S |

### 4.8. M08 — Real-Time Analytics & Population Health

| ID | Requirement | Priority |
|---|---|---|
| BR-M08-01 | The system must provide real-time dashboards at practice, PCN, Place and ICB scope: demand, access, appointment utilisation, DNA, response times, channel mix | M |
| BR-M08-02 | The system must report **module adoption telemetry per practice** — which modules are in use, how often, by how many staff — and flag practices below an adoption threshold | M |
| BR-M08-03 | The system must support cohort definition against coded clinical data to identify at-risk patients and patients with unmanaged long-term conditions | M |
| BR-M08-04 | The system must enforce small-number suppression and role-based scoping so that no user sees patient-identifiable data outside their legitimate relationship | M |
| BR-M08-05 | The system must quantify realised benefit — staff minutes saved, calls avoided, appointments recovered — using a consistent, documented methodology | M |
| BR-M08-06 | The system must allow an ICB to compare practices and neighbourhoods on access and utilisation, with a documented and consistently applied normalisation for list size and deprivation | M |
| BR-M08-07 | The system should allow non-technical users to build and save their own reports without developer involvement | S |
| BR-M08-08 | The system should export scheduled reports automatically to named recipients | S |

### 4.9. M09 — Long-Term Condition & Chronic Disease Management

| ID | Requirement | Priority |
|---|---|---|
| BR-M09-01 | The system must generate recall cohorts for long-term conditions from coded clinical data, aligned to **QOF** and PCN DES requirements | M |
| BR-M09-02 | The system must run structured review pathways (invite → form → measurements → clinician review → coded outcome) with each step coded into the record | M |
| BR-M09-03 | The system must automatically remove a patient from an active recall once the review has been completed and coded, without staff intervention | M |
| BR-M09-04 | The system must manage waiting lists for reviews, prioritising by clinical risk and time since last review | M |
| BR-M09-05 | The system must support multi-condition patients with a single combined invitation rather than one invitation per condition | M |
| BR-M09-06 | The system should report recall performance (invited / responded / completed / coded) per condition, practice and PCN | S |
| BR-M09-07 | The system could support patient-entered home readings (BP, blood glucose) filed as coded observations | C |

### 4.10. M10 — Neighbourhood Multi-Organisation Workspace

| ID | Requirement | Priority |
|---|---|---|
| BR-M10-01 | The system must support non-GP organisations — social care, local authority, community providers and VCFSE — as first-class tenants with their own users and roles | M |
| BR-M10-02 | The system must enforce a consent-bounded sharing model: a partner organisation sees only the information the patient has consented to share with that organisation, for the purpose recorded | M |
| BR-M10-03 | The system must support onward referral from a practice into a non-clinical or community service, with the referral and its outcome recorded in the patient's clinical record | M |
| BR-M10-04 | The system must maintain an immutable audit of every cross-organisation access, showing who accessed what, when, and under which lawful basis | M |
| BR-M10-05 | The system must support neighbourhood-level shared task and case coordination across organisations for a defined patient cohort | M |
| BR-M10-06 | The system must allow a patient to see and withdraw the sharing consents they have granted | M |
| BR-M10-07 | The system should provide a neighbourhood directory of services (health, community, VCFSE) maintained by the ICB and consumed by Care Navigation | S |

### 4.11. M11 — Tenant Administration & Configuration

| ID | Requirement | Priority |
|---|---|---|
| BR-M11-01 | The system must allow a new practice tenant to be provisioned in ≤ 2 working days, largely self-service, including branding, users, roles and module enablement | M |
| BR-M11-02 | The system must support a configuration hierarchy — National → ICB → PCN → Practice — where lower levels inherit and may override, with change propagation | M |
| BR-M11-03 | The system must support **partial deployment as a first-class state**: a practice may enable modules in any order and run with only some modules live | M |
| BR-M11-04 | The system must provide a no-code form builder for Health Forms and Quick Forms, with versioning, preview and controlled publication | M |
| BR-M11-05 | The system must manage users, roles and permissions per organisation, integrating with **NHS CIS2** for clinician authentication where the organisation requires it | M |
| BR-M11-06 | The system must allow rota, capacity and booking rules to be configured per practice and per PCN | M |
| BR-M11-07 | The system must maintain a full configuration change audit — who changed which setting, when, and the previous value | M |
| BR-M11-08 | The system should provide a sandbox mode where a practice can trial configuration changes against synthetic data before publishing | S |

### 4.12. M12 — National Integration Services

| ID | Requirement | Priority |
|---|---|---|
| BR-M12-01 | The system must integrate with the **NHS App** so patients can see and act on their PACO requests, bookings and messages | M |
| BR-M12-02 | The system must use **NHS Login** for patient identity and **PDS** for demographics, keeping the patient's registered practice current | M |
| BR-M12-03 | The system must enforce the **National Data Opt-Out** centrally, at every channel and organisation | M |
| BR-M12-04 | The system must support **e-RS** self-referral where the ICB has commissioned self-referral pathways | M |
| BR-M12-05 | The system must exchange documents via **MESH** where a partner organisation cannot receive them by API | M |
| BR-M12-06 | The system must use the **SNOMED CT UK Edition** terminology service as the single source of coded concepts, with a documented update cadence | M |
| BR-M12-07 | The system should support the **Accessible Information Standard (DCB1605)** by recording and honouring each patient's communication needs | S |

## 5. Non-Functional Requirements (business level)

| ID | Requirement | Acceptance threshold |
|---|---|---|
| BNF-01 | Availability | 99.9% during core NHS hours (08:00–18:30 Mon–Fri); 99.5% out of hours |
| BNF-02 | Performance | Digital Front Door first paint ≤ 2 seconds on 4G; RocketBar patient context switch ≤ 1 second; API P95 ≤ 400 ms |
| BNF-03 | Scale | 900 practice tenants, 120 neighbourhood partner organisations, 5,000 concurrent staff and patient sessions |
| BNF-04 | Security | UK GDPR / DPA 2018 compliant; DSP Toolkit "Standards Met"; Cyber Essentials Plus; ISO/IEC 27001:2022 certified; encryption at rest and in transit; MFA on all staff accounts |
| BNF-05 | Clinical safety | DCB0129 compliant with a named Clinical Safety Officer, maintained Hazard Log and a signed Clinical Safety Case Report per release |
| BNF-06 | Data residency | All patient data resident in the UK (Azure UK South primary, UK West DR); no processing outside the UK |
| BNF-07 | Retention | Records retained per the NHS Records Management Code of Practice 2021; audit records immutable and retained for the full statutory period |
| BNF-08 | Disaster recovery | RPO ≤ 15 minutes, RTO ≤ 4 hours |
| BNF-09 | Accessibility | WCAG 2.2 AA on all patient-facing journeys; plain-English content; multi-language translation |
| BNF-10 | Usability | A care navigator is proficient in the core reception workflow after ≤ 4 hours of training |
| BNF-11 | Auditability | Every access to and edit of patient data logged immutably, including cross-organisation access and the lawful basis |
| BNF-12 | Compatibility | Chrome/Edge/Safari/Firefox latest and 2 previous versions; patient journeys work on iOS 15+ and Android 10+ mobile browsers with no installation |
| BNF-13 | Degraded mode | If IM1, PDS or the SMS gateway is unavailable, patients can still submit requests; work is queued, replayed and reconciled on recovery |
| BNF-14 | Tenant isolation | No tenant may read another tenant's data under any application path; enforced at the data layer and verified by automated test each build |

## 6. Stakeholder Matrix

| Stakeholder | Primary concern | Influence | Engagement strategy |
|---|---|---|---|
| Board / Steering Committee (CEO, Chair) | ROI, estate growth, investor reporting | Very high | Monthly Steering meeting |
| Clinical Safety Officer | Patient safety, DCB0129 compliance | Very high | Sprint-end Hazard Log review; release veto |
| GPs & Advanced Nurse Practitioners | Not adding clicks to a 10-minute appointment | Very high | Dedicated workshop; 6 GP champions join UAT |
| Practice Managers | Reduced call volume, staff time, ease of configuration | Very high | Pilot-practice representative attends every sprint review |
| Reception staff / Care Navigators | Minimal clicks, clear routing, confidence | High | Short remote training blocks, visual guides, digital champions |
| Patients & carers | Access without phoning at 08:00; no app to install | Very high | Patient Participation Group review; accessibility user testing |
| NHS Cheshire & Merseyside ICB | Access improvement, equity, value for money, assurance | Very high | Monthly ICB Deployment Board |
| PCN Digital & Transformation Leads | Neighbourhood working, pooled capacity | High | Workshop per PCN before their wave |
| Neighbourhood partners (social care, local authority, VCFSE) | Bounded, lawful access; referrals that arrive | Medium | Onboarded in Wave 3; consent model reviewed with each partner |
| EMIS / TPP (clinical system suppliers) | Interface conformance, partner terms | High | IM1 pairing engagement from Sprint 0; monitor partner bulletins monthly |
| NHS England / NHS Digital | DTAC, DSPT, national integration conformance | High | Assurance workstream tracked from Sprint 0 |
| Blinx Support & Implementation team | Operable and supportable after handover | High | Involved from Sprint 4; 24 hours hands-on |
| Internal IT / DevOps | Operable after handover | High | Involved from Sprint 4; 40 hours hands-on |

## 7. Legal & Compliance Constraints

| # | Regulation / standard | Applicable content |
|---|---|---|
| L-01 | **UK GDPR** and the **Data Protection Act 2018** | Lawful basis, DPIA, data subject rights, processor obligations, UK data residency |
| L-02 | **NHS Digital Technology Assessment Criteria (DTAC)** | National assurance framework for digital health products — clinical safety, data protection, technical security, interoperability, usability & accessibility |
| L-03 | **NHS Data Security and Protection Toolkit (DSPT)** | Annual self-assessment; must reach "Standards Met" |
| L-04 | **DCB0129** (manufacturer) and **DCB0160** (deploying organisation) | Clinical risk management — named Clinical Safety Officer, Hazard Log, Clinical Safety Case Report |
| L-05 | **Common Law Duty of Confidentiality** & the **Caldicott Principles** | Justified purpose, minimum necessary, need-to-know for all cross-organisation sharing |
| L-06 | **National Data Opt-Out** (NHS England operational policy) | Must be checked and enforced before any secondary use of confidential patient information |
| L-07 | **Records Management Code of Practice 2021** | Retention and disposal schedules for health and care records |
| L-08 | **UK Medical Devices Regulations 2002** and **MHRA guidance on Software as a Medical Device** | Determines whether triage/prioritisation features require UKCA conformity assessment — see risk R-01 |
| L-09 | **Public Sector Bodies (Websites and Mobile Applications) Accessibility Regulations 2018** / **WCAG 2.2 AA** | Accessibility of all patient-facing services; published accessibility statement |
| L-10 | **NHS Digital IM1 Pairing** (Bulk, Transactional, Patient Facing Services) | Terms and technical conformance for integration with EMIS Web and TPP SystmOne |
| L-11 | **Privacy and Electronic Communications Regulations (PECR)** | Consent and opt-out for electronic messaging campaigns |
| L-12 | **SNOMED CT UK Edition** and the **NHS Data Dictionary** | Mandated clinical terminology and data definitions |
| L-13 | **ISO/IEC 27001:2022** (ISMS) and **ISO 9001:2015** (QMS) | Information security and quality management certification |
| L-14 | **Cyber Essentials Plus** / **NHS Cyber Assessment Framework (CAF)** | Baseline technical security controls required of NHS suppliers |
| L-15 | **Accessible Information Standard (DCB1605)** | Identifying, recording and meeting patients' communication needs |
| L-16 | **Equality Act 2010** | Reasonable adjustments; avoiding digital exclusion of protected groups |
| L-17 | **GP Contract / PCN DES and QOF** | Requirements shaping long-term condition recall and reporting |

## 8. Requirements Traceability Matrix (RTM) — excerpt

| BRD ID | SRS ID | Epic (Jira) | User Story | Test Case | Status |
|---|---|---|---|---|---|
| BR-M01-02 | FR-M01-004 | BLX-E01 | BLX-104 | TC-M01-012 → 019 | Approved |
| BR-M01-04 | FR-M01-009 | BLX-E01 | BLX-109 | TC-M01-030 → 036 | Approved |
| BR-M02-04 | FR-M02-007 | BLX-E02 | BLX-207 | TC-M02-018 → 029 | Approved |
| BR-M02-05 | FR-M02-008 | BLX-E02 | BLX-208 | TC-M02-030 → 034 | Approved |
| BR-M03-04 | FR-M03-006 | BLX-E03 | BLX-306 | TC-M03-015 → 024 | Approved |
| BR-M04-04 | FR-M04-005 | BLX-E04 | BLX-405 | TC-M04-020 → 031 | Approved |
| BR-M06-04 | FR-M06-008 | BLX-E06 | BLX-608 | TC-M06-022 → 030 | Approved |
| BR-M07-05 | FR-M07-011 | BLX-E07 | BLX-711 | TC-M07-040 → 058 | Approved |
| BR-M08-02 | FR-M08-003 | BLX-E08 | BLX-803 | TC-M08-008 → 015 | Approved |
| BR-M10-02 | FR-M10-004 | BLX-E10 | BLX-1004 | TC-M10-010 → 021 | Approved |
| BR-M11-01 | FR-M11-001 | BLX-E11 | BLX-1101 | TC-M11-001 → 012 | Approved |
| BR-M12-03 | FR-M12-006 | BLX-E12 | BLX-1206 | TC-M12-014 → 020 | Approved |

*(The full RTM is maintained in Confluence and synchronized with Jira via the Epic Link, and cross-referenced from the DCB0129 Hazard Log for every requirement with a clinical impact.)*

## 9. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Business Owner — Product / Clinical | Michaela Jones (Healthcare Product Lead) | __________ | ___/___/2026 |
| Clinical Safety Officer | Appointed CSO (DCB0129) | __________ | ___/___/2026 |
| CTO | Chief Technology Officer | __________ | ___/___/2026 |
| Project Sponsor | Gareth Bartlett (Co-Founder & CEO) | __________ | ___/___/2026 |
| Project Manager | PM, Project BLX | __________ | ___/___/2026 |
