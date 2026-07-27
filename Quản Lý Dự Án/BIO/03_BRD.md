# BUSINESS REQUIREMENTS DOCUMENT (BRD) — PROJECT BIO

| Item | Content |
|---|---|
| Document ID | BIO-BRD-001 |
| Version | v1.0 |
| Issue date | 10/10/2026 |
| Author | Business Analyst (Care/Clinical), Business Analyst (Commercial) |
| Reviewer | Project Manager (PM, Project BIO), Thomas Askew (CTO) |
| Approver | Dr. Sashidharan Janisein (Medical Director), VP Commercial |

### Version history
| Version | Date | Editor | Change description |
|---|---|---|---|
| v0.5 | 26/09/2026 | Business Analyst (Care/Clinical) | Draft of the Care Platform section |
| v0.8 | 03/10/2026 | Business Analyst (Commercial) | Added the Business & Corporate Platform section |
| v1.0 | 10/10/2026 | Both Business Analysts | Finalized after the review workshop; Requirement Freeze locked |

---

## 1. Executive Summary

Bio Inteltech Sdn. Bhd. operates **FEV3R**, a Malaysian digital healthcare / telemedicine **Healthcare-as-a-Service (HaaS)** subscription platform delivering 24/7 access to MOH-certified, MMC-registered doctors via chat, voice and video. To date the platform has served **300,000+ registered users**, completed **300,000+ consultations**, and holds a **4.9/5** patient rating. The legacy FEV3R v1 platform is a single monolithic application whose separate data stores for consults, prescriptions, delivery and subscriptions are not integrated, resulting in duplicated data, inconsistent figures and an inability to satisfy the ISO 27001 / PDPA compliance posture the business now requires.

Project BIO delivers **FEV3R Platform 2.0** — a unified, cloud-native rebuild that combines the **Care Platform (Teleconsultation, EHR, e-prescription, medication delivery)** and the **Business & Corporate Platform (subscription/billing, corporate management, analytics, CRM)** on AWS microservices. It allows a single patient to move from onboarding through consult, e-prescription, delivery and payment in one continuous data flow, while automatically generating accounting entries, updating fulfilment status and recognizing revenue in real time.

**Expected value over 3 years:**
| Value source | Estimate (USD/year) |
|---|---:|
| Reduced manual operations cost (automated corporate onboarding & reporting, ~18 FTE equivalent) | 250,000 |
| Reduced medication fulfilment loss (expiry, failed/returned deliveries) | 180,000 |
| Reduced revenue leakage from claims/reconciliation errors and subscription churn | 350,000 |
| Increased subscription revenue (B2C growth 300k → 500k users + B2B corporate) | 1,600,000 |
| Reduced infrastructure TCO (legacy hosting → cloud-native, ≥35% reduction) | 220,000 |
| **Total benefit/year** | **2,600,000** |

*Investment of USD 2,600,000 + operating cost of ~USD 216,000/year (post-go-live AWS run ~USD 18,000/month) → ROI reaches break-even in the 13th month after go-live.*

## 2. Current-State Analysis (As-Is)

### 2.1. Current System Map

| System | Technology | Scope | Problem |
|---|---|---|---|
| FEV3R v1 monolith | PHP/Laravel monolith, single MySQL, single-AZ hosting | Consults, subscriptions, prescriptions | Cannot scale to 300k+ users / spiky 24/7 consult load; no API-first design; tightly coupled; vendor lock-in on legacy hosting |
| Subscription & payment records | Payment gateway exports, siloed store | Billing | Not consolidated; reconciliation performed manually in spreadsheets |
| Health records / consult store | Separate database, no unified index | EHR / consult history | Fragmented; no single unified patient record across consult, prescription and delivery |
| Medication delivery tracking | Manual spreadsheet + third-party courier email | Fulfilment | No integration; delivery status keyed by hand, no order tracking |
| Employer / HR reporting | Manual Excel / ad-hoc BI exports | Corporate analytics | Corporate utilization reporting takes days; no self-service |

### 2.2. Pain Points

| ID | Pain point | Affected function | Severity |
|---|---|---|---|
| PP-01 | Consult wait times spike under 24/7 load; the monolith cannot elastically scale, degrading time-to-doctor | Patients, Care Ops | High |
| PP-02 | Lab / document results are re-keyed by hand into the record from external sources → ~1.3% error rate | Care Ops, Doctors | Very high |
| PP-03 | No unified patient record; a doctor cannot see a patient's full consult history across channels | Doctors | High |
| PP-04 | Corporate / insurer claims rejected at ~6.2% due to missing codes or incomplete supporting data | Finance, Corporate | Very high |
| PP-05 | Financial close takes 7–10 days because billing, subscription and payment data live in separate stores merged manually | Finance | High |
| PP-06 | Near-expiry medicines in the delivery catalog are not detected in time; ~3.8% of dispensable stock value written off | Pharmacy, Fulfilment | High |
| PP-07 | No visibility of profitability by subscription plan / service line / corporate account | Executive | High |
| PP-08 | Corporate employee enrolment and eligibility are processed manually, ~15 errors/month | Corporate Ops | Medium |
| PP-09 | No self-service employer onboarding; corporate deals are lost to competitors due to slow B2B growth | Commercial | High |
| PP-10 | ~14 hours/year of downtime on legacy hosting; no multi-AZ HA / DR | Whole platform | High |
| PP-11 | E-prescriptions are not standardized and do not interoperate with partner pharmacies / health systems | Pharmacy, Doctors | High |
| PP-12 | Cannot determine who accessed which patient record (no immutable audit trail) → PDPA / ISO 27001 compliance gap | Legal, IT | Very high |

## 3. Target Business Model (To-Be)

### 3.1. Outpatient Teleconsultation Flow (To-Be)

```
[1] Patient requests / books a consult (App / Web)
        ↓
[2] eKYC identity check at onboarding → scan MyKad / passport
        ↓ (auto-verify subscription plan entitlement & coverage)
[3] Triage → system assigns patient to the doctor queue with the lowest load in the matching specialty
        ↓
[4] Doctor teleconsult (chat / voice / video) → electronic clinical notes → ICD-10 diagnosis
        ↓
   ┌────┴────┬──────────┐
   ↓         ↓          ↓
[5a] Order   [5b] E-       [5c] Close
     lab /       prescribe      consult
     upload      medicine       (issue e-MC)
   ↓ (HL7 FHIR) ↓ (check catalog availability + drug interactions)
[6] Lab / document results returned automatically into the EHR
   ↓
[7] Doctor reviews results → conclusion
   ↓
[8] Auto-calc entitlement (subscription-covered portion + patient co-pay)
   ↓
[9] Payment (Stripe / FPX / iPay88 / Billplz)
   ↓
[10] AUTOMATIC (background): create medication delivery order → dispatch courier
     → generate accounting entry → recognize revenue → push data to the Data Warehouse
   ↓
[11] Monthly: auto-refresh the Employer Health Analytics Dashboard (corporate utilization reporting)
```

### 3.2. Business Design Principles

| # | Principle | Meaning |
|---|---|---|
| BP-01 | **Enter once, use everywhere** | No data is ever re-entered manually into a second module |
| BP-02 | **Business events generate accounting entries automatically** | Every subscription payment and delivery fulfilment must auto-generate its accounting entry — never keyed by hand |
| BP-03 | **One single patient record platform-wide** | Identified by a unique BIO-PID, shared across all channels (app, web, doctor console) |
| BP-04 | **Every access to patient data is logged** | Immutable audit trail, retained per PDPA 2010 and MOH record-retention requirements |
| BP-05 | **Open standards first** | HL7 FHIR R4 / ICD-10 rather than proprietary formats (no DICOM — FEV3R has no imaging) |
| BP-06 | **Never block a consult for technical reasons** | Degraded/offline mode for the consult path when a downstream dependency is unavailable |

## 4. Business Requirements

*MoSCoW priority notation: **M**=Must Have, **S**=Should Have, **C**=Could Have, **W**=Won't Have (this phase)*

### 4.1. M01 — Patient Onboarding & Identity

| ID | Requirement | Priority | Source | Related Pain Point |
|---|---|---|---|---|
| BR-M01-01 | The system must allow creating a new patient record via eKYC — scanning a MyKad chip or passport — auto-filling identity details | M | Head of Care Ops | PP-01 |
| BR-M01-02 | The system must automatically verify the patient's subscription plan entitlement and coverage at onboarding/check-in | M | Finance | PP-04 |
| BR-M01-03 | The system must detect duplicate patients based on a combination of IC/passport / phone / name + DOB and warn before creating a new record | M | Head of Care Ops | PP-03 |
| BR-M01-04 | The system must issue a queue token and automatically route the patient to the doctor with the lowest load within the matching specialty | M | Lead Care Coordinator | PP-01 |
| BR-M01-05 | The system must allow pre-booking consults via App/Web and check-in with a QR/token, with no need to queue for registration | M | VP Commercial | PP-09 |
| BR-M01-06 | The system must display the patient's consult history across all channels directly on the onboarding screen | M | Doctor | PP-03 |
| BR-M01-07 | The system should support self-service onboarding so patients can complete their own registration | S | Head of Operations | PP-01 |
| BR-M01-08 | The system should send a WhatsApp/push reminder 24 hours before a scheduled consult | S | Commercial | PP-09 |
| BR-M01-09 | The system could support facial recognition for returning patients | C | IT | — |

### 4.2. M02 — Teleconsultation

| ID | Requirement | Priority | Source |
|---|---|---|---|
| BR-M02-01 | The system must allow doctors to document electronic clinical notes conforming to the MMC Advisory on Virtual Consultation, with the doctor's digital signature | M | Medical Director |
| BR-M02-02 | The system must provide the ICD-10 code set with smart search (partial / fuzzy input still returns results) | M | Doctor |
| BR-M02-03 | The system must allow configurable consult templates per specialty | M | Specialty Lead |
| BR-M02-04 | The system must display a patient history summary (history, allergies, current medications, most recent results) in a single screen | M | Doctor |
| BR-M02-05 | The system must alert on any recorded drug allergy when the doctor prescribes | M | Clinical Pharmacist |
| BR-M02-06 | The system must lock the consult record after digital signature; any subsequent edit must create a new version with the edit reason and editor | M | Legal |
| BR-M02-07 | The system should support voice input for the clinical narrative | S | Doctor |
| BR-M02-08 | The system should allow annotating/drawing on a body diagram | S | Doctor |

### 4.3. M03 — Electronic Health Records (EHR)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| BR-M03-01 | The system must exchange health records with partner labs/providers via HL7 FHIR R4 (send order, receive result automatically) | M | Head of Clinical Data |
| BR-M03-02 | The system must store uploaded documents/lab results on S3 and allow doctors to view them through the browser (web document/PDF viewer) | M | Head of Clinical Data |
| BR-M03-03 | The system must automatically flag abnormal results (outside reference range) with color and notify the ordering doctor | M | Doctor |
| BR-M03-04 | The system must manage the lifecycle of an uploaded result: requested → received → analyzed → returned, with barcode/reference tracking | M | Care Ops |
| BR-M03-05 | The system must alert on a critical value via WhatsApp/SMS to the doctor within 5 minutes | M | Medical Director |
| BR-M03-06 | The system should support sharing EHR results with the patient via the App | S | Commercial |

### 4.4. M04 — E-Prescription & Pharmacy

| ID | Requirement | Priority | Source |
|---|---|---|---|
| BR-M04-01 | The system must allow e-prescribing that complies with the Poisons Act 1952 and the MOH-approved medicine list | M | Head of Pharmacy |
| BR-M04-02 | The system must check drug–drug and drug–allergy interactions and warn at 3 levels (severe/moderate/mild) | M | Clinical Pharmacist |
| BR-M04-03 | The system must check availability against the 500+ approved-medicine catalog before allowing a prescription, suggesting a same-active-ingredient alternative if unavailable | M | Pharmacist |
| BR-M04-04 | The system must manage medicines by batch and expiry and dispense on a FEFO (first-expired-first-out) basis | M | Pharmacy Warehouse |
| BR-M04-05 | The system must separately manage controlled and psychotropic medicines per the Poisons Act 1952 (dedicated register, two-level approval) | M | Head of Pharmacy |
| BR-M04-06 | The system must alert on near-expiry medicines 90/60/30 days in advance | M | Pharmacy Warehouse |
| BR-M04-07 | The system must apply pricing per subscription plan and distinguish subscription-covered vs pay-per-use dispensing | M | Finance |

### 4.5. M05 — Medication Delivery & Fulfilment

| ID | Requirement | Priority | Source |
|---|---|---|---|
| BR-M05-01 | The system must support free nationwide medication delivery with an SLA (≥95% within 24h; Klang Valley same-day), auto-creating a delivery order from the e-prescription | M | Fulfilment Lead |
| BR-M05-02 | The system must integrate with courier/logistics partners and support multiple delivery methods and pickup options | M | Fulfilment Lead |
| BR-M05-03 | The system must generate dispensing/delivery documentation and e-labels compliant with Poisons Act 1952 dispensing-record requirements | M | Head of Pharmacy |
| BR-M05-04 | The system must generate structured fulfilment data for corporate/insurer claims in the required exchange format | M | Finance |
| BR-M05-05 | The system must pre-validate delivery orders before dispatch and flag common failure reasons (missing/invalid address, out-of-zone, prescription mismatch) | M | Fulfilment Lead |
| BR-M05-06 | The system must support order tracking, partial/split shipments, and returns/refunds for deliveries | M | Fulfilment Lead |
| BR-M05-07 | The system should manage delivery service packages, priority delivery, and promotions | S | Commercial |

### 4.6. M06 — Doctor / Provider Console

| ID | Requirement | Priority |
|---|---|---|
| BR-M06-01 | The system must manage a visual doctor availability/roster board by specialty, showing status (available / in-consult / offline) | M |
| BR-M06-02 | The system must support electronic clinical orders and a doctor/nurse task-tracking board (follow-ups, pending actions) | M |
| BR-M06-03 | The system must manage consult notes and a time-stamped vital-signs / patient-reported tracking board | M |
| BR-M06-04 | The system must automatically calculate doctor consult fees/earnings by session and consult type | M |
| BR-M06-05 | The system must support consult handover/referral with a recorded reason | M |
| BR-M06-06 | The system should support e-MC (medical certificate) issuance and doctor schedule management | S |

### 4.7. M07 — Patient App & Web Portal

| ID | Requirement | Priority |
|---|---|---|
| BR-M07-01 | The patient must be able to book a consult, select a doctor and time slot via App/Web | M |
| BR-M07-02 | The patient must be able to view lab results, health records and e-prescriptions | M |
| BR-M07-03 | The patient must be able to pay/subscribe via the App | M |
| BR-M07-04 | The App should provide medication reminders based on the prescription | S |
| BR-M07-05 | The system should support family management — adding parents and children under one account | S |
| BR-M07-06 | The App could integrate health data from Apple Health / Google Fit | C |

### 4.8. M08 — Subscription, Billing & Payments

| ID | Requirement | Priority |
|---|---|---|
| BR-M08-01 | The system must automatically generate accounting entries from business events (subscription payment, delivery fulfilment, procurement, payroll) per a configurable posting-rule table | M |
| BR-M08-02 | The system must apply a chart of accounts compliant with Malaysian Financial Reporting Standards (MFRS) | M |
| BR-M08-03 | The system must consolidate the financial reports of the group entities (Bio Inteltech Sdn. Bhd. / FEV3R Sdn. Bhd.), eliminating intercompany transactions | M |
| BR-M08-04 | The system must manage accounts receivable (patients, corporate clients, insurers) and payable (suppliers, couriers) with aging reports | M |
| BR-M08-05 | The system must manage fixed assets and automatically compute monthly depreciation | M |
| BR-M08-06 | The system must support management accounting: revenue, cost and profit by subscription plan and by service line | M |
| BR-M08-07 | The system must support accounting-period close/lock, preventing edits to documents in a locked period | M |
| BR-M08-08 | The system must export tax reports (SST, corporate tax) in the formats required by the Malaysian tax authority | M |

### 4.9. M09 — Corporate / Employer Management

| ID | Requirement | Priority |
|---|---|---|
| BR-M09-01 | The system must support the corporate onboarding workflow: lead → contract approval → account setup → employee enrolment (with eligibility verification) | M |
| BR-M09-02 | The system must support configurable multi-level approval by contract value/tier | M |
| BR-M09-03 | The system must manage corporate client profiles, master/framework contracts and negotiated plan pricing | M |
| BR-M09-04 | The system should automatically generate enrolment/renewal reminders when a contract nears renewal or a headcount threshold is reached | S |
| BR-M09-05 | The system could provide an employer self-service portal for HR to manage employee eligibility/enrolment | C |

### 4.10. M10 — Employer Health Analytics Dashboard

| ID | Requirement | Priority |
|---|---|---|
| BR-M10-01 | The system must manage multiple corporate accounts/cohorts and support cross-cohort aggregation | M |
| BR-M10-02 | The system must track utilization by employee cohort / department / plan | M |
| BR-M10-03 | The system must support scheduled/periodic workforce health-trend reporting and anomaly flagging | M |
| BR-M10-04 | The system must support cohort drill-down — identifying the employee cohort affected by a health campaign or advisory — while enforcing privacy/anonymization thresholds | M |
| BR-M10-05 | The system must compute aggregate health metrics (utilization rate, top conditions) using a consistent, weighted methodology | M |
| BR-M10-06 | The system should manage third-party/partner-provided wellness program data | S |

### 4.11. M11 — CRM, Engagement & Notifications

| ID | Requirement | Priority |
|---|---|---|
| BR-M11-01 | The system must manage patient/customer contact profiles, consent and communication preferences, and alert on expiring consents | M |
| BR-M11-02 | The system must schedule and send multi-channel campaigns (WhatsApp/push/email), integrating the WhatsApp Business API | M |
| BR-M11-03 | The system must support segmented/triggered messaging: reminders, follow-ups, refill/renewal prompts and re-engagement | M |
| BR-M11-04 | The system must comply with PDPA 2010 consent and opt-out requirements for all communications | M |
| BR-M11-05 | The system must provide a self-service help center / support portal for patients and corporate users | M |
| BR-M11-06 | The system should support periodic campaign-performance / CSAT review | S |

### 4.12. M12 — Analytics & BI

| ID | Requirement | Priority |
|---|---|---|
| BR-M12-01 | The system must provide a real-time executive dashboard: consults, revenue, doctor utilization, wait time | M |
| BR-M12-02 | The system must export mandatory regulatory/operational reports (MOH data-sharing, Private Healthcare Facilities and Services Act 1998 reporting) | M |
| BR-M12-03 | The system should allow business users to build their own reports (self-service report builder) without IT | S |
| BR-M12-04 | The system must provide profitability analysis by plan / service / doctor | M |
| BR-M12-05 | The system should send scheduled reports automatically via email | S |

## 5. Non-Functional Requirements (business level)

| ID | Requirement | Acceptance threshold |
|---|---|---|
| BNF-01 | Availability | 99.9% (≤ 8.76 hours downtime/year); peak consult windows must reach 99.95% |
| BNF-02 | Performance | Consult screen loads ≤ 2 seconds; patient lookup ≤ 1 second; API P95 ≤ 500 ms |
| BNF-03 | Scale | Support 3,000 concurrent users, scaling the subscriber base from 300,000 to 500,000 users |
| BNF-04 | Security | Comply with PDPA 2010; encrypt data at-rest & in-transit; MFA for admin accounts; ISO/IEC 27001:2022-aligned |
| BNF-05 | Retention | Clinical/consult records retained per MOH guidelines and Act 586 (minimum required); immutable audit records retained long-term |
| BNF-06 | Disaster recovery | RPO ≤ 15 minutes, RTO ≤ 4 hours |
| BNF-07 | Usability | A new staff member is proficient in the onboarding workflow after ≤ 2 hours of training |
| BNF-08 | Auditability | Log every access/edit to patient data; log is immutable and retained |
| BNF-09 | Compatibility | Chrome/Edge latest version and the 2 previous; App supports iOS 13.4+ and Android 10+ |
| BNF-10 | Degraded mode | When a dependency (payment gateway / insurer) is unavailable, the system still allows the consult and processes settlement later |

## 6. Stakeholder Matrix

| Stakeholder | Primary concern | Influence | Engagement strategy |
|---|---|---|---|
| Board / Steering Committee (CEO) | ROI, executive reporting | Very high | Monthly Steering meeting |
| Doctors (MMC-registered) | Documentation speed, not slowing the consult | Very high | Dedicated workshop; 5 doctor champions join UAT |
| Care coordinators / triage | Ease of use, minimal clicks | High | Shift-based training, visual guides |
| Finance | Data accuracy, MFRS compliance | Very high | Parallel reconciliation for 2 months |
| Pharmacists | Catalog control, drug interactions | High | Review each sprint demo |
| Delivery / logistics partners | Fast, accurate fulfilment | Medium | Hands-on training; SLA clauses |
| Marketing / CRM team | Correct, compliant campaigns | Medium | Run 2 parallel campaign cycles |
| Internal IT / DevOps | Operable after handover | High | Involved from Sprint 4; 40 hours hands-on |
| Patients | Short wait, convenient access | High | CSAT survey after go-live |
| Corporate clients / insurers | Correct claim data format | High | Send test files 30 days ahead |
| Integration partners (labs, couriers) | HL7 FHIR / API integration | Medium | SLA terms in contract |

## 7. Legal & Compliance Constraints

| # | Regulation / standard | Applicable content |
|---|---|---|
| L-01 | Telemedicine Act 1997 | Regulates the provision of telemedicine / virtual consultation |
| L-02 | MMC Advisory on Virtual Consultation | Standards for conducting and documenting virtual consultations |
| L-03 | Private Healthcare Facilities and Services Act 1998 (Act 586) | Healthcare facility and medical-record standards; MOH medical-records guidelines |
| L-04 | Personal Data Protection Act 2010 (PDPA), Malaysia | Personal data protection; cross-border transfer only with consent |
| L-05 | ISO/IEC 27001:2022 (ISMS) | Information security management posture for the platform |
| L-06 | Malaysian Financial Reporting Standards (MFRS) / IFRS | Financial accounting and reporting |
| L-07 | Poisons Act 1952 & regulations | Prescribing/dispensing controls; controlled & psychotropic medicines |
| L-08 | MOH-approved medicine list; Pharmacy (Registration) rules | Approved medicine catalog and dispensing eligibility |
| L-09 | HL7 FHIR R4 & ICD-10 (HIPAA-aligned best practice) | Health-data interoperability and coding |

## 8. Requirements Traceability Matrix (RTM) — excerpt

| BRD ID | SRS ID | Epic (Jira) | User Story | Test Case | Status |
|---|---|---|---|---|---|
| BR-M01-01 | FR-M01-001 | BIO-E01 | BIO-101 | TC-M01-001 → 006 | Approved |
| BR-M01-02 | FR-M01-004 | BIO-E01 | BIO-104 | TC-M01-012 → 018 | Approved |
| BR-M02-01 | FR-M02-001 | BIO-E02 | BIO-201 | TC-M02-001 → 015 | Approved |
| BR-M03-01 | FR-M03-002 | BIO-E03 | BIO-303 | TC-M03-004 → 011 | Approved |
| BR-M04-02 | FR-M04-005 | BIO-E04 | BIO-405 | TC-M04-020 → 027 | Approved |
| BR-M05-04 | FR-M05-011 | BIO-E05 | BIO-512 | TC-M05-045 → 060 | Approved |
| BR-M08-01 | FR-M08-001 | BIO-E08 | BIO-801 | TC-M08-001 → 022 | Approved |
| BR-M10-04 | FR-M10-009 | BIO-E10 | BIO-1009 | TC-M10-030 → 034 | Approved |

*(The full RTM is maintained in Confluence and synchronized with Jira via the Epic Link.)*

## 9. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Business Owner — Care/Clinical | Dr. Sashidharan Janisein (Medical Director) | __________ | ___/___/2026 |
| Business Owner — Commercial | VP, Commercial | __________ | ___/___/2026 |
| CTO | Thomas Askew | __________ | ___/___/2026 |
| Project Manager | PM, Project BIO | __________ | ___/___/2026 |
