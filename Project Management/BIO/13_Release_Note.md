# RELEASE NOTE — BIO R1.0.0

> **FEV3R Platform — Care Platform Core**
> Released **31/01/2027**

| Item | Detail |
|---|---|
| Document ID | BIO-RN-R1.0.0 |
| Version | R1.0.0 |
| Release type | Major Release — first General Availability (GA) |
| Release date | 31/01/2027, 06:00 (MYT, GMT+8) |
| Deployment scope | Invite-only pilot cohort — early-access B2C patients (Klang Valley) |
| Approved by | Thomas Askew (CTO, Bio Inteltech Sdn. Bhd.), Project Manager (PM, Project BIO) |
| Related documents | BIO-TSR-001 (Test Summary Report), BIO-DC-001 (Deployment Checklist) |

---

## 1. Summary

This is the first official GA release of the FEV3R Platform 2.0, replacing the legacy FEV3R v1 monolith for the invited pilot cohort. The release delivers the complete telemedicine care journey (Care Platform Core, modules M01–M05): from patient onboarding and eKYC identity verification, through 24/7 chat/voice/video teleconsultation, electronic health records, e-prescription, and finally nationwide medication delivery and fulfilment.

**Highlights**
- Electronic Health Records aligned with the MMC Advisory on Virtual Consultation and MOH medical-records guidelines, with doctor e-signature
- Lab results and uploaded medical documents flow automatically into the health record — no manual re-entry
- Online eKYC identity verification (MyKad / passport) at onboarding, straight from the sign-up flow
- Pre-dispatch validation before courier handover, cutting the risk of failed or rejected deliveries
- The full consultation history since 2020 migrated and searchable across the platform

---

## 2. Component Versions

| Component | Version | Image tag | Commit |
|---|---|---|---|
| `bio-service-identity` (onboarding & eKYC — M01) | 1.0.0 | `1.0.0-f8a3c91` | `f8a3c91` |
| `bio-service-patient` (patient profiles & family accounts) | 1.0.0 | `1.0.0-f8a3c91` | `f8a3c91` |
| `bio-service-consult` (teleconsultation — M02) | 1.0.0 | `1.0.0-f8a3c91` | `f8a3c91` |
| `bio-service-ehr` (electronic health records — M03) | 1.0.0 | `1.0.0-f8a3c91` | `f8a3c91` |
| `bio-service-prescription` (e-prescription — M04) | 1.0.0 | `1.0.0-f8a3c91` | `f8a3c91` |
| `bio-service-delivery` (medication delivery — M05) | 1.0.0 | `1.0.0-f8a3c91` | `f8a3c91` |
| `bio-service-integration` (FHIR / courier / payments) | 1.0.0 | `1.0.0-f8a3c91` | `f8a3c91` |
| `bio-web-portal` (web portal + doctor console) | 1.0.0 | `1.0.0-f8a3c91` | `f8a3c91` |
| `bio-infra` (Helm chart) | 1.0.0 | — | `e2b7d44` |
| Database schema | `V1.0.31` | — | Flyway migration |

**Platform**
| Component | Version |
|---|---|
| Amazon EKS | 1.31 |
| Aurora PostgreSQL | 16.4 |
| Amazon MSK (Kafka) | 3.7.0 |
| ElastiCache Redis | 7.1 |
| OpenSearch | 2.15 |
| Keycloak | 26.0 |
| Java Runtime | Amazon Corretto 21 |

---

## 3. New Features

### 3.1. M01 — Patient Onboarding & Identity

| # | Feature | Jira |
|---|---|---|
| ✨ | Create a patient account by scanning MyKad — identity fields auto-filled via eKYC | BIO-101 |
| ✨ | Duplicate-account detection using a similarity-score algorithm, with an absolute block on duplicate IC numbers | BIO-102 |
| ✨ | eKYC identity verification via MyKad or passport for non-Malaysian patients, straight from the sign-up flow | BIO-104 |
| ✨ | Display the patient's consultation history across the entire platform | BIO-105 |
| ✨ | Automatic consultation routing by load, with priority for the elderly, pregnant patients, children and persons with disabilities | BIO-103 |
| ✨ | Fallback mode when the eKYC provider is unavailable — onboarding continues, with automatic re-verification later | BIO-517 |
| ✨ | Family management — add parents and children under one account, with a digital member ID | BIO-107 |

### 3.2. M02 — Teleconsultation

| # | Feature | Jira |
|---|---|---|
| ✨ | Consultation record templates per specialty, aligned with the MMC Advisory on Virtual Consultation | BIO-201 |
| ✨ | Doctor e-signature on the consultation record; once signed the record is locked, and any amendment creates a new version with a reason | BIO-202 |
| ✨ | ICD-10 code search in English, prioritising the codes each doctor uses most | BIO-203 |
| ✨ | Patient summary panel: allergies, chronic conditions, current medications and most recent lab results in a single view | BIO-204 |
| ✨ | Drug-allergy alert by active ingredient when the doctor prescribes | BIO-205 |
| ✨ | Automatic BMI calculation and alerts for abnormal patient-reported vital signs | BIO-206 |
| ✨ | Auto-save of drafts every 30 seconds, with recovery if the browser closes unexpectedly | BIO-207 |

### 3.3. M03 — Electronic Health Records (EHR)

| # | Feature | Jira |
|---|---|---|
| ✨ | Ingest external lab results into the health record over HL7 FHIR R4 | BIO-303 |
| ✨ | Automatically post lab results into the record — eliminating manual entry entirely | BIO-305 |
| ✨ | Critical-value alert to the attending doctor within 5 minutes, auto-escalating to the Medical Director if unacknowledged after 15 minutes | BIO-305 |
| ✨ | Store uploaded documents and images in the cloud and view them directly in the browser, with no software to install | BIO-306 |
| ✨ | Health-record sharing lifecycle with patient consent for connected, shared care | BIO-304 |
| ✨ | Automatic flagging of results outside the reference range | BIO-307 |

### 3.4. M04 — E-Prescription & Pharmacy

| # | Feature | Jira |
|---|---|---|
| ✨ | Electronic prescribing against the MOH-approved medicine catalogue (500+ approved medicines) | BIO-401 |
| ✨ | Drug–drug interaction and contraindication checks by age, sex and pregnancy | BIO-403 |
| ✨ | Formulary and stock-availability check before prescribing, suggesting a same-active-ingredient alternative when out of stock | BIO-404 |
| ✨ | First-Expired-First-Out (FEFO) dispensing at the fulfilment pharmacy, with automatic locking of expired batches | BIO-402 |
| ✨ | Dedicated handling of controlled and psychotropic medicines per the Poisons Act 1952 and regulations, with two-level approval | BIO-405 |
| ✨ | Near-expiry alerts at 90, 60 and 30 days | BIO-406 |

### 3.5. M05 — Medication Delivery & Fulfilment

| # | Feature | Jira |
|---|---|---|
| ✨ | Automatic order creation from the e-prescription, itemised into deliverable line items | BIO-501 |
| ✨ | Nationwide delivery coverage with courier/logistics integration (same-day in the Klang Valley) | BIO-501 |
| ✨ | Free medication delivery for Premium subscribers, with delivery-fee logic applied to other plans | BIO-502 |
| ✨ | Checkout with multiple payment methods — FPX, iPay88, Billplz, cards and Stripe | BIO-503 |
| ✨ | Automatic order-confirmation and e-invoice issuance | BIO-504 |
| ✨ | Generation of the courier handover manifest for dispatch | BIO-512 |
| ✨ | Pre-dispatch validation across 42 rules — checking address, prescription validity and controlled-item rules — pinpointing each order's error before courier handover | BIO-513 |
| ✨ | Import of delivery status and proof-of-delivery, automatically reconciling the order ledger | BIO-514, BIO-515 |

### 3.6. Platform & Security

| # | Feature | Jira |
|---|---|---|
| ✨ | Single Sign-On (SSO) across the whole platform, with two-factor authentication for administrator accounts | BIO-001 |
| ✨ | Role-based access control combining organisation/tenant and functional scope (patient, doctor, pharmacist, admin) | BIO-002 |
| ✨ | Break-the-glass emergency access for urgent clinical situations, always raising an alert to the Medical Director | BIO-002 |
| ✨ | Immutable audit logging of every operation on patient data, retained for 10 years | BIO-005 |
| ✨ | Field-level encryption of sensitive data: IC number, passport number, and sensitive lab results | BIO-006 |

---

## 4. Migrated Data

| Data type | Volume | Period |
|---|---:|---|
| Patient / user accounts | 318,442 | 2020 – 2026 |
| Consultations completed | 342,180 | 2020 – 2026 |
| Consultation records (EHR) | 339,654 | 2020 – 2026 |
| Uploaded lab results & documents | 486,331 | 2020 – 2026 |
| E-prescriptions issued | 214,880 | 2020 – 2026 |
| Medication delivery orders | 168,247 (12.6 TB of attachments) | 2020 – 2026 |
| Subscription & payment transactions | 402,915 | 2020 – 2026 |

Reconciliation match rate: **99.98%**. Total cumulative subscription and payment records reconciled exactly (zero discrepancy).

Anomalous records in the legacy system (duplicate IC numbers, missing mandatory fields, character-encoding errors) were remediated under rules approved by the Business Owner, with a detailed report attached.

---

## 5. Fixed Bugs

| Jira | Severity | Description |
|---|---|---|
| BIO-B0142 | Critical | Incorrect free-delivery entitlement calculation for Premium subscribers (delivery charged in error) |
| BIO-B0155 | Critical | A second consecutive e-signature on a consultation record created a duplicate version entry |
| BIO-B0163 | Major | Concurrent order creation could generate duplicate delivery orders |
| BIO-B0164 | Major | Concurrent payment recording could produce duplicate charges |
| BIO-B0148 | Major | eKYC provider lookups timing out en masse at peak hours |
| BIO-B0151 | Major | Courier manifest file missing the controlled-item classification field |
| BIO-B0159 | Major | Consultation queue counter not resetting correctly at 00:00 MYT |
| BIO-B0161 | Minor | Special characters garbled when exporting reports to Excel |
| BIO-B0165 | Minor | Slow patient search when the search keyword is too short |
| — | — | *(and 122 other bugs — full list in the Jira filter `BIO — Fixed in R1.0.0`)* |

**Two High-severity security findings were remediated following an independent penetration test:**
- Rate limiting could be bypassed by spoofing the `X-Forwarded-For` header
- Refresh tokens were not revoked when a user changed their password

---

## 6. User-Impacting Changes

### 6.1. Workflow Changes

| Role | Change | Note |
|---|---|---|
| **Patients / New users** | No more manual identity entry — MyKad/passport is captured via eKYC at sign-up | A manual-entry button remains for documents that cannot be read |
| **Patients** | Identity is verified automatically via eKYC, with no manual verification call needed | |
| **Doctors** | The consultation record must be e-signed before the consultation is closed | Requires the assigned e-signature token; each doctor has been issued their own |
| **Doctors** | After signing, the record cannot be edited directly — the "Amend" function must be used, with a reason recorded | This is a compliance requirement under the MMC Advisory on Virtual Consultation |
| **Doctors** | The primary diagnosis must carry an ICD-10 code | |
| **Doctors** | Lab results flow into the record automatically — no manual typing | A manual-entry screen remains for exceptional cases |
| **Doctors** | Video and voice consultations require a camera and microphone | |
| **Pharmacists** | The system selects the dispensing batch by expiry (FEFO); no manual selection | |
| **Fulfilment / Logistics** | Order amounts on the manifest cannot be edited | Discounts must go through a configured promotion or subscription plan |
| **Fulfilment / Ops** | Run the pre-dispatch validation before courier handover and fix errors in-system | Replaces dispatching first and dealing with failed deliveries afterwards |

### 6.2. Client (Workstation) Requirements

| Item | Requirement |
|---|---|
| Browser | Latest Chrome or Edge (or the two previous versions) |
| Screen resolution | Minimum 1366 × 768 |
| RAM | Minimum 4 GB (8 GB recommended for video consultations) |
| Connectivity | Minimum 5 Mbps, stable (higher recommended for video consults) |
| Camera & microphone | Required on any workstation used for voice/video consultations |
| Patient app | iOS 13.4+ or Android; language English |
| e-Signature token | Doctors require a digital-signature token registered with the platform |

**Download the FEV3R Doctor Console client**: `https://console.fev3r.com/downloads/fev3r-console-1.0.0.msi`

---

## 7. Known Issues

| Jira | Description | Impact | Workaround | Target fix |
|---|---|---|---|---|
| BIO-B0175 | Certain large uploaded document formats (RAW/TIFF) do not yet render in the browser | Doctors | Download the file to view it; the file is stored intact | R2 (15/03/2027) |
| BIO-B0166 | The waiting-patient (consult queue) list does not auto-refresh when a new patient joins | Doctors | Press F5 or the refresh button | R1.0.1 (03/02/2027) |
| BIO-B0168 | The drug-interaction alert tooltip is clipped on screens narrower than 1400px | Doctors | Scroll horizontally or zoom the browser out | R1.0.1 |
| BIO-B0169 | Sorting the "Consult date" column in reports is incorrect for records with missing data | Managers | Filter out incomplete records before sorting | R1.0.1 |
| BIO-B0171 | Some validation messages on the mobile app are not yet localised (English-only where Malay is expected) | All | No functional impact | R1.0.1 |
| CR-2027-004 | The courier reconciliation report is not yet split per dispatch batch | Fulfilment Ops | Export by monthly period and filter manually | R2 (15/03/2027) |
| — | Biometric (Face ID) login for returning patients | — | Not yet implemented | Phase 2 |

---

## 8. Deployment Window

| Milestone | Time | Detail |
|---|---|---|
| Maintenance notice to users | 27/01/2027 | Email + in-app notification |
| Code Freeze | 28/01/2027 18:00 | No further merges into `release/R1` |
| Legacy system shutdown | 30/01/2027 22:00 | FEV3R v1 switched to read-only mode |
| Data migration start | 30/01/2027 22:30 | |
| Migration & reconciliation complete | 31/01/2027 05:00 | Estimated 6 hours 20 minutes |
| Production application deployment | 31/01/2027 05:00 – 05:40 | |
| Post-deployment checks | 31/01/2027 05:40 – 06:00 | 42-item smoke test |
| **Platform opened to users** | **31/01/2027 06:00** | |
| Maintenance window closed | 31/01/2027 06:00 | Total downtime: **8 hours** (on plan) |

**31/01/2027 falls on a Saturday** — the pilot cohort was opened in the morning at 50% reduced consultation capacity so the support team could shadow closely.

---

## 9. Rollback Plan

If a serious incident cannot be resolved within 2 hours, the deployment team will trigger a rollback per runbook `RB-ROLLBACK-R1`.

| Step | Detail | Estimated time |
|---|---|---|
| 1 | Rollback decision (CTO + PM agreement) | 10 minutes |
| 2 | Notify all users | 5 minutes |
| 3 | Return legacy FEV3R v1 to read/write mode | 15 minutes |
| 4 | Extract data created on FEV3R v2 (if any) and re-import it into the legacy system | 30–60 minutes |
| 5 | Redirect DNS back to the legacy system | 10 minutes |
| 6 | Confirm the legacy system is operating normally | 20 minutes |
| **Total** | | **~2 hours** |

**Rehearsed on 20/01/2027**, with a measured actual time of **28 minutes** (owing to the small volume of data generated during the rehearsal).

**Rollback trigger conditions**
- Onboarding or consultation unavailable for more than 30 continuous minutes
- Discrepancies detected in patient data or amounts
- A serious security incident
- Three or more P1 incidents within the first 2 hours

---

## 10. Post-Release Support

### 10.1. On-Site / Dedicated Support

| Track | Days 1–5 | Days 6–14 | After day 14 |
|---|---|---|---|
| Pilot cohort — Care team | 3 people (1 BA, 1 QA, 1 Dev) | 2 people | 1 person |
| Pilot cohort — Fulfilment | 2 people (1 BA, 1 Dev) | 1 person | Remote support |

### 10.2. Support Channels

| Channel | Details | Hours |
|---|---|---|
| WhatsApp support | **+6011 1198 2760** | 06:00 – 22:00 daily |
| On-call (P1 incidents) | PagerDuty → on-call engineer | 24/7 |
| Slack | `#fev3r-support` | Business hours |
| Email | `enquiries@fev3r.com` | Response within 4 business hours |
| Incident portal | `https://support.fev3r.com` (Jira Service Management) | 24/7 |

### 10.3. Incident Response Commitments

| Level | Definition | Response time | Resolution time |
|---|---|---|---|
| P1 | System down or patient safety affected | 15 minutes | 4 hours |
| P2 | Major function broken, workaround available | 1 hour | 1 business day |
| P3 | Minor function broken | 4 hours | 5 business days |
| P4 | Questions, improvement suggestions | 1 business day | Per release plan |

---

## 11. Accompanying Documentation

| Document | Link |
|---|---|
| User guide — Patient Onboarding & Support | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/onboarding-guide` |
| User guide — Doctors | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/doctor-guide` |
| User guide — Clinical Records | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/ehr-guide` |
| User guide — Pharmacists | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/pharmacy-guide` |
| User guide — Delivery & Fulfilment | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/fulfilment-guide` |
| User guide — Billing & Operations | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/billing-guide` |
| Training videos (12 videos, 3–8 minutes each) | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/videos` |
| API documentation (OpenAPI) | `https://api.fev3r.com/docs` |
| Operations runbook | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/runbook` |
| Frequently asked questions | `https://bio-inteltech.atlassian.net/wiki/spaces/BIO/faq` |

---

## 12. Upcoming Release Roadmap

| Version | Target date | Main content |
|---|---|---|
| **R1.0.1** | 03/02/2027 | Patch for known minor bugs (BIO-B0166, B0168, B0169, B0171) |
| **R1.1.0** | 21/02/2027 | Widen the pilot cohort (Wave 1 — broader B2C early access); add a copy-prescription shortcut |
| **R2.0.0** | 15/03/2027 | Business Platform Core: Subscription/Billing & Payments (M08), Corporate/Employer Management (M09), Employer Health Analytics Dashboard (M10), CRM/Engagement & Notifications (M11) |
| **R2.1.0** | 20/03/2027 | Corporate onboarding automation; Wave 2 employer rollout |
| **R3.0.0** | 10/04/2027 | Doctor/Provider Console (M06), Patient App & Web Portal GA (M07), Analytics & BI Platform (M12); full rollout |

---

## 13. Acknowledgements

This release is the result of five months of work by the project team, together with the direct involvement of 34 colleagues from the clinical, commercial and operations teams during acceptance testing. The feedback from the UAT phase — particularly from the panel of MMC-registered doctors and the fulfilment team — helped surface and correct many issues the engineering team could not have caught on its own.

Thank you to the 15 "champion users" who gave their time outside working hours to test the platform and share their feedback.

---

*For any questions about this release, please contact: Project Manager — Project BIO — `pmo@fev3r.com`*
