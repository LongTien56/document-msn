# SOFTWARE REQUIREMENTS SPECIFICATION (SRS) — PROJECT BIO

| Item | Content |
|---|---|
| Document ID | BIO-SRS-001 |
| Version | v1.0 |
| Issue date | 24/10/2026 |
| Reference standard | IEEE 830-1998 (adapted) |
| Authors | Business Analysts (Care/Clinical & Commercial) — Solution Architect |

---

## 1. Introduction

### 1.1. Purpose
This document specifies in detail the functional and non-functional requirements of the FEV3R platform, serving as the basis for design, development, testing, and acceptance. It is intended for: the development team, QA, architects, and business representatives at acceptance sign-off.

### 1.2. Product scope
The FEV3R platform (Project BIO — *FEV3R Platform 2.0*) comprises 12 functional modules (M01–M12) deployed as microservices on AWS, delivering a cloud-native telemedicine Healthcare-as-a-Service (HaaS) platform for Bio Inteltech Sdn. Bhd. It supports 300,000+ registered patients, a nationwide network of MOH-certified / MMC-registered Malaysian doctors, and B2B corporate/employer accounts, with a target of scaling to 500,000 subscribers.

### 1.3. Definitions & Abbreviations

| Term | Explanation |
|---|---|
| PID | Patient Identifier — unique system-wide patient identifier (format `BIO-PxxxxxxxxxD`) |
| EHR | Electronic Health Record |
| HaaS | Healthcare-as-a-Service |
| eKYC | Electronic Know-Your-Customer identity verification |
| HL7 | Health Level Seven — healthcare data exchange standard |
| FHIR | Fast Healthcare Interoperability Resources (version R4) |
| WebRTC | Web Real-Time Communication (browser/app chat, voice, video) |
| SFU | Selective Forwarding Unit — media server for real-time consults |
| ICD-10 | International Classification of Diseases, 10th revision |
| PHI | Protected Health Information |
| e-MC | Electronic Medical Certificate |
| PDPA | Personal Data Protection Act 2010 (Malaysia) |
| MMC | Malaysian Medical Council |
| MOH | Ministry of Health, Malaysia |
| IC | Identity Card (MyKad) |
| RBAC / ABAC | Role-Based / Attribute-Based Access Control |
| RPO / RTO | Recovery Point Objective / Recovery Time Objective |
| CCU | Concurrent Users |

### 1.4. Reference documents
- BIO-CHR-001 — Project Charter v1.0
- BIO-BRD-001 — Business Requirements Document v1.0
- BIO-ARC-001 — Architecture Design Document v1.0
- BIO-API-001 — API Design Specification v1.0
- HL7 FHIR R4 Specification
- Personal Data Protection Act 2010 (PDPA); Telemedicine Act 1997; MMC Advisory on Virtual Consultation

## 2. Overall description

### 2.1. System context

```
                       ┌──────────────────────────────┐
   Patient ───────────►│                              │◄──── WhatsApp Business API
   (iOS/Android/Web)   │                              │◄──── Courier / logistics
                       │                              │
   Doctor ───────────►│      FEV3R PLATFORM          │◄──── Stripe / FPX / iPay88 / Billplz
   (Doctor Console)    │  (AWS ap-southeast-5, MY)    │
                       │                              │◄──► WebRTC media (SFU)
   Employer / HR ─────►│                              │◄──► Insurer / employer claims
   (Analytics Portal)  │                              │
   Administrator ─────►│                              │◄──── Keycloak (OIDC)
                       └──────────────────────────────┘◄──── eKYC (MyKad / passport)
                                     │
                                     ▼
                          Legacy FEV3R v1 (read-only, 12 months)
```

### 2.2. User classes

| Role | Count | IT proficiency | Usage frequency | Primary modules |
|---|---|---|---|---|
| Patient (B2C) | ~300,000 | Very diverse | Occasional | M07, M01, M02 |
| Doctor (MMC-registered) | 180 | Basic–Intermediate | 4–6h/day | M02, M03, M04, M06 |
| Triage / Care coordinator | 95 | Basic | Continuous 8h/day | M01, M02 |
| Nurse / Clinical support | 320 | Basic | Continuous | M02, M06 |
| Pharmacist / Fulfilment | 60 | Intermediate | 6h/day | M04, M05 |
| Delivery / Logistics ops | 40 | Intermediate | 4h/day | M05 |
| Billing / Finance | 45 | Intermediate–High | 8h/day | M08 |
| Corporate / Employer admin | 20 | Intermediate | 4h/day | M09, M10 |
| CRM / Engagement | 20 | Intermediate | 4h/day | M11 |
| Management / Executives | 35 | Basic | 1h/day | M12 |
| System administrator | 15 | High | On demand | All + configuration |

### 2.3. Design constraints
| ID | Constraint |
|---|---|
| DC-01 | The backend must use Java 21 + Spring Boot 3.3.x to align with the internal engineering team's capability |
| DC-02 | All AWS resources must be provisioned via Terraform; manual creation via the Console is prohibited in PROD |
| DC-03 | Patient data (PHI) may only be stored in region `ap-southeast-5` (Malaysia); the DR copy resides in `ap-southeast-1` (Singapore) |
| DC-04 | PROD data must not be used in DEV/UAT environments unless it has been anonymized |
| DC-05 | All public APIs must pass through the API Gateway + WAF; services must not be exposed directly |
| DC-06 | The web console interfaces (doctor, employer, admin) must support a minimum resolution of 1366×768; the patient app is mobile-first (iOS 13.4+ / Android) |
| DC-07 | All DB schema changes must go through Flyway migration; no manual edits |

## 3. Detailed functional requirements

### 3.1. Module M01 — Patient Onboarding & Identity

#### FR-M01-001 — Create patient account via eKYC (MyKad/passport)
| Attribute | Content |
|---|---|
| **Description** | The system reads identity data from the patient's MyKad (or passport) during eKYC and automatically creates a patient account |
| **Actor** | Patient (self-service in app), Care coordinator (assisted) |
| **Preconditions** | The user is authenticated with a role holding the `PATIENT_CREATE` privilege; the eKYC/document-capture flow is available |
| **Main flow** | 1. The patient starts "New registration" in the app or web portal<br>2. The patient captures the MyKad/passport (photo/NFC) and a liveness selfie<br>3. The system extracts and verifies data (IC/passport no., full name, date of birth, gender, nationality, address)<br>4. The system checks for duplicates per FR-M01-003<br>5. If no duplicate → display the pre-filled form<br>6. The patient completes contact number, email, and emergency contact<br>7. The patient taps "Save"<br>8. The system generates a PID, saves the account, and displays a success message |
| **Alternative flow** | 4a. If a potential duplicate is detected → display the list of suspected duplicate accounts, allowing "Use existing account" or "Create new anyway (with reason)"<br>3a. If the document cannot be read → allow manual data entry |
| **Postconditions** | A patient account exists with a unique PID; an audit record is created |
| **Business rules** | BR-01: PID format is `BIO-P` + 9 digits + 1 check character (Luhn mod 36)<br>BR-02: A contact number is mandatory if the patient is ≥ 16 years old<br>BR-03: A dependant under 6 years old must have guardian information (family account) |
| **Exception handling** | E01: Document damaged/unreadable → message "The document could not be read, please enter your details manually"<br>E02: Duplicate IC/passport number in the DB → block new creation, require use of the existing account |
| **Priority** | Must Have |
| **Traceability** | BR-M01-01 → BIO-101 → TC-M01-001…006 |

#### FR-M01-002 — Family account & dependant management
| Attribute | Content |
|---|---|
| **Description** | An account holder adds parents and children as dependants under one FEV3R account and manages their access |
| **Actor** | Patient (account holder), Care coordinator (assisted) |
| **Main flow** | 1. The account holder opens "Family management"<br>2. Selects "Add family member" and chooses the relationship (parent/child/spouse)<br>3. Provides the dependant's identity data (eKYC for adults; guardian-declared details for minors)<br>4. The system creates a linked dependant profile with its own PID<br>5. The system displays the linked family members and the holder's management rights over each<br>6. Consultations, prescriptions, and records for a dependant are booked and viewed by the account holder |
| **Business rules** | BR-04: A dependant aged ≥ 18 may be granted self-managed access; the holder's access can be revoked with the dependant's consent<br>BR-05: A minor (< 18) is always managed by the guardian; medical actions require guardian consent |
| **Exception handling** | E01: The dependant's IC/passport already belongs to another account holder → require consent transfer before linking<br>E02: The subscription plan does not cover additional family members → prompt for a plan upgrade |
| **Priority** | Must Have |

#### FR-M01-003 — Detect duplicate patient accounts
| Attribute | Content |
|---|---|
| **Description** | The system computes a similarity score and warns when a patient account is likely to be a duplicate |
| **Algorithm** | Similarity score = weighted sum:<br>• IC/passport number match: 100 points (certain duplicate)<br>• Email match: 60 points<br>• Contact number match: 40 points<br>• Full name (Levenshtein normalized ≥ 0.9) + date of birth match: 45 points<br>• Gender match: 5 points |
| **Rules** | ≥ 90 points → block new creation<br>50–89 points → warn, allow override with a reason<br>< 50 points → allow normal creation |
| **Performance** | Results returned within ≤ 800ms against 300,000 accounts (using an OpenSearch index) |
| **Priority** | Must Have |

#### FR-M01-004 — Consent capture & management
| Attribute | Content |
|---|---|
| **Description** | The system captures, versions, and enforces patient consent for data processing, cross-border transfer, and data sharing, in line with PDPA 2010 |
| **Algorithm** | 1. On onboarding, present the applicable consent notices (privacy notice, telemedicine consent, marketing opt-in)<br>2. Record each consent decision with `consent_type`, `version`, `granted_at`, and channel<br>3. Gate data-sharing and cross-border transfer flows on the corresponding active consent<br>4. If a consent is withdrawn, immediately revoke the associated processing and log the event |
| **Business rules** | BR-06: Cross-border transfer (e.g., DR to Singapore) is only permitted where valid cross-border consent exists per PDPA<br>BR-07: The patient may view, export, and request correction of their personal data; withdrawal of consent is honored without blocking access to safety-critical care |
| **Priority** | Must Have |

#### FR-M01-005 — Subscription onboarding & 7-day trial activation
| **Description** | A new patient selects a plan and activates access, including the 7-day free trial for Premium |
| **Business rules** | BR-08: A new Premium subscriber is eligible for a one-time 7-day free trial per identity<br>BR-09: Plan options at onboarding are Premium (RM24/month or RM240/year), Value (RM72 one-time 3-month pass), and Access (free, consultations only, no medication)<br>BR-10: A payment method is required to start the Premium trial; the first charge occurs on day 8 unless cancelled during the trial<br>BR-11: Plan eligibility, entitlements, and family coverage are resolved through M08 (Subscription, Billing & Payments) |
| **Priority** | Must Have |

### 3.2. Module M02 — Teleconsultation

#### FR-M02-001 — Record teleconsultation encounter
| Attribute | Content |
|---|---|
| **Description** | The doctor records the consultation using the prescribed teleconsultation encounter template during a chat/voice/video consult |
| **Mandatory data structure** | Administrative (inherited from the patient account) · Reason for consult · Presenting history · Personal/family/allergy history · Clinical assessment · Vital signs where self-reported (pulse, temperature, blood pressure, respiratory rate, SpO2, weight, height) · Provisional assessment · Investigations requested · Confirmed diagnosis (primary + secondary ICD-10) · Management plan · E-prescription · Advice · Follow-up appointment |
| **Business rules** | BR-12: The primary diagnosis must carry a valid ICD-10 code before the consult can be closed<br>BR-13: Maximum 1 primary diagnosis, maximum 10 secondary diagnoses<br>BR-14: BMI is calculated automatically from weight/height, with a warning if BMI falls outside [10, 60]<br>BR-15: The encounter note must be electronically signed by the doctor before completion<br>BR-16: Once signed, the note enters state `LOCKED`; any modification creates a new record `version = n+1` with a mandatory `amendment_reason` |
| **Performance requirement** | The consult screen fully loads (including the 5 most recent encounters) within ≤ 2 seconds |
| **Priority** | Must Have |

#### FR-M02-002 — Smart ICD-10 code search
| **Description** | A search box supporting entry by code, English disease name, or approximate keyword |
| **Technique** | OpenSearch index with an English analyzer + edge n-gram; fuzziness AUTO |
| **Rules** | Return up to 20 results, sorted by: (1) exact code match, (2) that doctor's own usage frequency over the last 90 days, (3) text relevance |
| **Performance** | Suggestions appear within ≤ 300ms after typing pauses for 200ms |
| **Priority** | Must Have |

#### FR-M02-003 — Triage & doctor queue routing
| **Description** | The system triages incoming consult requests and routes each patient to an available, appropriately qualified doctor, targeting a median wait ≤ 5 minutes, 24/7 |
| **Rules** | BR-17: Requests are triaged by symptom category and urgency; high-urgency cases are prioritized in the queue<br>BR-18: Routing selects the available doctor with the lowest `(patients waiting) / (average consult throughput)`, honoring modality (chat/voice/video) and language<br>BR-19: If no doctor is available within the target wait, the patient is offered a callback/scheduled follow-up and the event is logged for capacity monitoring |
| **Performance** | Queue assignment computed within ≤ 500ms of a consult request |
| **Priority** | Must Have |

#### FR-M02-004 — Real-time chat/voice/video consult session
| **Description** | The system establishes a secure real-time consult session over WebRTC via a managed SFU media server, supporting chat, voice, and video |
| **Rules** | BR-20: Media is encrypted end-to-end in transit; sessions require an authenticated, authorized patient–doctor pairing<br>BR-21: Chat transcripts, and (where consented) call metadata, are attached to the encounter and retained per the data lifecycle policy<br>BR-22: On network degradation, the session automatically downgrades (video → voice → chat) without dropping the consult; reconnection is attempted with backoff |
| **Priority** | Must Have |

#### FR-M02-005 — Follow-up scheduling
| **Description** | The doctor or patient schedules unlimited follow-ups included in the subscription |
| **Business rules** | BR-23: Follow-ups may be booked with the same doctor where availability allows; otherwise routed via triage<br>BR-24: A follow-up inherits the originating encounter's context and links to it for continuity of care<br>BR-25: Follow-up reminders are dispatched via M11 (WhatsApp/push/email) |
| **Priority** | Should Have |

### 3.3. Module M03 — Electronic Health Records (EHR)

#### FR-M03-001 — Unified electronic health record
| **Description** | The system maintains a unified, longitudinal health record per patient, consolidating consult history, diagnoses, prescriptions, and uploaded documents, exposed via HL7 FHIR R4 resources |
| **Structure** | FHIR R4 resources: Patient · Encounter · Condition · Observation · MedicationRequest · DocumentReference · AllergyIntolerance |
| **Rules** | BR-26: Every clinical entry is attributed to a signed encounter and is immutable once locked (amendments create new versions)<br>BR-27: The record is queryable by the treating doctor for continuity of care, subject to RBAC/ABAC access scoping<br>BR-28: Patients may view their own record and consult history through the patient app/portal (M07) |
| **Performance** | The patient record view (including the 5 most recent encounters) loads within ≤ 2 seconds |
| **Priority** | Must Have |

#### FR-M03-002 — Document & lab-result upload and ingestion
| **Description** | Patients and doctors upload documents and laboratory/test results; the system files them against the patient record as FHIR DocumentReference / Observation resources |
| **Rules** | BR-29: Uploaded files are stored in S3 (`s3://bio-ehr-prod/{patientId}/{documentId}`) with Intelligent-Tiering; metadata is indexed in Aurora<br>BR-30: Structured lab results outside the reference range are flagged `ABNORMAL` (H/L) and highlighted<br>BR-31: A result is visible to the patient only after a doctor has reviewed and released it<br>BR-32: Every view of a document/result is written to the audit log (who, when, which document) |
| **Performance** | Opening an uploaded document/result renders within ≤ 3 seconds |
| **Priority** | Must Have |

#### FR-M03-003 — Health record sharing & connected care
| **Description** | The patient shares their health record (or a subset) with another provider, corporation, or partner, subject to consent |
| **Rules** | BR-33: Sharing requires an active, scoped consent per PDPA (recipient, data subset, purpose, expiry)<br>BR-34: Shared access is time-boxed and revocable by the patient at any time<br>BR-35: Every share grant/revocation and each access by a recipient is recorded in the audit log |
| **Priority** | Should Have |

### 3.4. Module M04 — E-Prescription & Pharmacy

#### FR-M04-001 — Electronic prescribing
| **Business rules** | BR-36: Each prescription line requires: medicine, strength, route, dose per administration, frequency per day, number of days, total quantity<br>BR-37: Total quantity = dose per administration × frequency per day × number of days (auto-calculated, rounding up to the pack unit allowed)<br>BR-38: Antibiotics require a corresponding infection diagnosis to be recorded<br>BR-39: Prescribing is restricted to the 500+ MOH-approved medicines catalogue for short-term/acute treatment; controlled substances under the Poisons Act 1952 require the appropriate authorization and are subject to quantity/duration limits<br>BR-40: Once signed, the prescription is released to fulfilment (M05) within ≤ 5 minutes; on error it is placed on a retry queue |
| **Automated checks** | (1) Drug–drug interaction (internal interaction dataset); (2) Allergy (checked at active-ingredient level via ingredient mapping); (3) Contraindication by age/gender/pregnancy/renal function; (4) Duplicate active ingredient; (5) Maximum daily dose exceeded; (6) Catalogue availability |
| **Priority** | Must Have |

#### FR-M04-002 — Allergy and contraindication alerting
| **Description** | When the doctor prescribes, the system checks the prescription against the patient's recorded allergies and contraindications |
| **Rules** | BR-41: Allergies are recorded at the active-ingredient level, not the brand name — checked via ingredient mapping<br>BR-42: A "Severe" alert blocks saving the prescription; the doctor must enter an override reason and re-sign to confirm<br>BR-43: Every alert override is written to the audit log and reported to clinical governance weekly |
| **Priority** | Must Have |

### 3.5. Module M05 — Medication Delivery & Fulfilment

#### FR-M05-001 — Nationwide medication delivery order
| **Description** | On a signed prescription, the system creates a fulfilment order and dispatches medication nationwide via integrated courier/logistics; delivery is free of charge for eligible plans |
| **Business rules** | BR-44: Free nationwide delivery is included for Premium/Value plans; Access (free plan) does not include medication<br>BR-45: The order is routed to the nearest fulfilment partner and assigned a courier; the delivery address is validated against the patient's confirmed address<br>BR-46: Target delivery SLA ≥ 95% within 24 hours nationwide (Klang Valley same-day where available)<br>BR-47: Controlled/temperature-sensitive medicines follow the applicable handling and chain-of-custody rules |
| **Performance** | Order creation and courier assignment complete within ≤ 1.5 seconds |
| **Priority** | Must Have |
| **Traceability** | BR-M05-01 → FR-M05-001 → BIO-501 → TC-M05-001…022 |

#### FR-M05-002 — Delivery tracking & status
| **Description** | The system tracks each fulfilment order end-to-end and surfaces real-time status to the patient |
| **Rules** | BR-48: Order status transitions (`CONFIRMED` → `PACKED` → `DISPATCHED` → `OUT_FOR_DELIVERY` → `DELIVERED`) are updated via courier webhooks<br>BR-49: The patient receives delivery notifications via M11 (WhatsApp/push/email) at each key status change<br>BR-50: A failed delivery is automatically retried per the courier policy; after the retry limit, a care-coordinator task is created<br>BR-51: Proof of delivery is captured and stored against the order |
| **Priority** | Must Have |

### 3.6. Module M08 — Subscription, Billing & Payments

#### FR-M08-001 — Generate accounting entries automatically from business events
| **Description** | The system listens to events from other services via Kafka and generates accounting entries per a configurable posting rule table, supporting revenue recognition under MFRS/IFRS |
| **Sample mapping table** | |

| Event | Debit | Credit |
|---|---|---|
| Subscription charge (card, Stripe) | Cash / Bank clearing | Deferred subscription revenue<br>Output tax (SST) |
| Subscription charge (FPX / iPay88 / Billplz) | Bank clearing | Deferred subscription revenue, Output tax (SST) |
| Monthly revenue recognition | Deferred subscription revenue | Subscription revenue |
| Corporate invoice issued (B2B) | Accounts receivable — corporate | Deferred subscription revenue |
| Medication delivery cost | Fulfilment / delivery expense | Accounts payable — logistics partner |
| Payment gateway fees | Payment processing expense | Bank clearing |
| Refund / cancellation | Subscription revenue (contra) | Cash / Bank clearing |
| Payroll accrual | Salaries expense | Payroll payable |
| Depreciation of fixed assets | Depreciation expense | Accumulated depreciation |

| **Rules** | BR-52: Every automated entry carries a `source_event_id` for traceability back to the originating transaction<br>BR-53: Automated entries cannot be edited directly; adjustments must be made via a reversing entry<br>BR-54: Total debits must always equal total credits; if unbalanced, the transaction is rolled back and an alert is raised to the Finance lead<br>BR-55: An entry falling into a closed period is automatically moved to the nearest open period with a note |
| **Priority** | Must Have |

#### FR-M08-002 — Subscription lifecycle & payment processing
| **Description** | The system manages the full subscription lifecycle (trial, active, renewal, dunning, cancellation) and processes payments through the integrated gateways |
| **Rules** | BR-56: Supported plans and prices: Premium (RM24/month or RM240/year, 7-day free trial), Value (RM72 one-time 3-month pass), Access (free)<br>BR-57: Payments are processed via Stripe (cards) and Malaysian gateways FPX / iPay88 / Billplz; gateway selection is configurable per payment method<br>BR-58: On a failed renewal, the system runs a dunning sequence (retry + reminders via M11) before downgrading to Access or suspending<br>BR-59: Entitlements (unlimited consults, included medication delivery, family coverage) are resolved from the active plan and enforced across the platform |
| **Priority** | Must Have |

### 3.7. Module M10 — Employer Health Analytics Dashboard

#### FR-M10-001 — Workforce health trends & utilization reporting
| **Description** | From a corporate account, an authorized HR/employer admin views aggregated, de-identified workforce health trends and utilization of the FEV3R benefit |
| **Rules** | BR-60: Reporting is strictly aggregated and de-identified; no individual employee's health data is exposed to the employer<br>BR-61: Metrics include consult utilization, top de-identified condition categories (ICD-10 groupings), delivery volume, and engagement, filterable by period and department<br>BR-62: Employer access to any employee data requires explicit employee authorization per PDPA<br>BR-63: Aggregated dashboards for a corporate cohort of 10,000 employees render within ≤ 5 seconds |
| **Priority** | Must Have |

## 4. Interface requirements

### 4.1. User interface
| ID | Requirement |
|---|---|
| UI-01 | Apply a unified Design System based on Ant Design 5 (web consoles) with FEV3R's own color tokens and typography; the patient app uses Flutter with the matching design language |
| UI-02 | Web consoles (doctor, employer, admin) support a minimum resolution of 1366×768 and are responsive for tablet; the patient app is mobile-first for iOS 13.4+ / Android |
| UI-03 | Frequently used doctor console actions must have keyboard shortcuts (F1–F12, Ctrl+combo) |
| UI-04 | Interactive response time < 100ms (UI effects), with a skeleton loader for tasks > 500ms |
| UI-05 | Error messages must be in clear English, stating the cause and the corrective action — no stack traces shown |
| UI-06 | Meet WCAG 2.1 level AA for color contrast (≥ 4.5:1 for normal text) |
| UI-07 | The doctor consult screen must be fully operable by keyboard, not requiring a mouse |
| UI-08 | Auto-save the consult note draft every 30 seconds, recoverable if the browser/app closes unexpectedly |
| UI-09 | The platform UI language is English; the patient app targets age 16+ |

### 4.2. Hardware / device interfaces
| Device | Protocol / Standard |
|---|---|
| Patient mobile device (camera/mic) | WebRTC media capture over the device OS APIs |
| MyKad / passport capture (eKYC) | Device camera + NFC (where available) via the app's eKYC SDK |
| Doctor console webcam/microphone | WebRTC media capture via the browser |
| Laser printer (e-prescription, e-MC, invoices) | OS driver, print via PDF |
| Barcode/QR reader (fulfilment/packing) | HID keyboard emulation |
| Courier handheld / label printer | Courier partner SDK / label format |

### 4.3. External software interfaces
| System | Protocol | Direction | Frequency |
|---|---|---|---|
| WebRTC media server (SFU) | WebRTC / SDP signaling | Two-way | Realtime (per consult) |
| Payment gateways (Stripe / FPX / iPay88 / Billplz) | REST + Webhook | Two-way | Realtime |
| WhatsApp Business API | REST + Webhook | Two-way | Realtime (messaging/notifications) |
| Courier / logistics partners | REST + Webhook | Two-way | Realtime (order & tracking) |
| Keycloak (identity) | OIDC / OAuth 2.0 | Two-way | Realtime (auth) |
| Insurer / employer claims | REST/JSON | Two-way | Batch / on demand |
| Legacy FEV3R v1 | JDBC read-only | Inbound | Migration phase only |

## 5. Non-functional requirements

### 5.1. Performance
| ID | Requirement | Threshold |
|---|---|---|
| NFR-P-01 | API response time (P95) | ≤ 500ms |
| NFR-P-02 | API response time (P99) | ≤ 1,200ms |
| NFR-P-03 | Consult / patient record screen load | ≤ 2 seconds |
| NFR-P-04 | Patient search | ≤ 1 second |
| NFR-P-05 | Concurrent users | 3,000 CCU with no performance degradation |
| NFR-P-06 | Throughput | ≥ 800 requests/second at peak |
| NFR-P-07 | Consolidated executive report generation | ≤ 60 seconds |
| NFR-P-08 | Median time-to-doctor (consult wait) | ≤ 5 minutes, 24/7 |
| NFR-P-09 | Error rate under normal load | ≤ 0.1% |

### 5.2. Security
| ID | Requirement |
|---|---|
| NFR-S-01 | Authentication via Keycloak OIDC/OAuth 2.0; JWT access token expires after 15 minutes, refresh token after 8 hours |
| NFR-S-02 | MFA (TOTP) is mandatory for System Administrator and Finance lead roles, and for all access from outside the internal network |
| NFR-S-03 | RBAC combined with ABAC: privileges by role + scope by corporate/account; a doctor can only view records of patients they are treating or have consulted |
| NFR-S-04 | At-rest encryption using AWS KMS (a dedicated CMK per data group, with automatic annual rotation) |
| NFR-S-05 | In-transit encryption using TLS 1.3; intra-cluster traffic uses mTLS via the service mesh |
| NFR-S-06 | Field-level encryption for sensitive fields: IC/passport number, biometric data, and sensitive health results (e.g., HIV/mental-health) |
| NFR-S-07 | Passwords: minimum 12 characters, checked against breached-password lists, stored with Argon2id |
| NFR-S-08 | Lock the account after 5 failed login attempts within 15 minutes |
| NFR-S-09 | Auto-logout after 15 minutes of inactivity (30 minutes for the doctor consult screen) |
| NFR-S-10 | Immutable audit logging (WORM on S3 Object Lock) for every read/write/update/delete of PHI, retained for 10 years |
| NFR-S-11 | Automated SAST/DAST/SCA scanning in the pipeline; block deployment if any Critical vulnerability is present |
| NFR-S-12 | Third-party penetration test before every major go-live; all High/Critical findings must be remediated |
| NFR-S-13 | Secrets stored in AWS Secrets Manager, hard-coding in source is prohibited; the pipeline includes a secret-leak scan step |
| NFR-S-14 | Data in DEV/UAT environments must be anonymized (name, IC/passport, contact number, address replaced with consistent synthetic data) |

### 5.3. Availability & Recovery
| ID | Requirement | Threshold |
|---|---|---|
| NFR-A-01 | Overall uptime | ≥ 99.9%/month |
| NFR-A-02 | Uptime during peak hours (06:00–22:00) | ≥ 99.95% |
| NFR-A-03 | RPO (Recovery Point Objective) | ≤ 15 minutes |
| NFR-A-04 | RTO (Recovery Time Objective) | ≤ 4 hours |
| NFR-A-05 | Multi-AZ deployment | At least 3 Availability Zones |
| NFR-A-06 | Aurora backup | Continuous backup + daily snapshots, retained 35 days; monthly snapshots retained 7 years |
| NFR-A-07 | DR drills | At least twice per year, with a written report |
| NFR-A-08 | Zero-downtime deployment | Rolling update / blue-green applied to every service |
| NFR-A-09 | Degraded mode | When ancillary services (payment gateways, courier, WhatsApp) fail, core teleconsultation and clinical functions remain operational |

### 5.4. Maintainability & Scalability
| ID | Requirement |
|---|---|
| NFR-M-01 | Unit test coverage ≥ 80% for backend services, ≥ 70% for frontend |
| NFR-M-02 | Every API has auto-generated OpenAPI 3.1 documentation that is always in sync with the code |
| NFR-M-03 | Every service emits structured (JSON) logs with an end-to-end `traceId`, compatible with OpenTelemetry |
| NFR-M-04 | SonarQube Quality Gate: 0 Blocker, 0 Critical, code duplication ≤ 3% |
| NFR-M-05 | The architecture must allow onboarding new corporate tenants without code changes (config-driven multi-tenancy) |
| NFR-M-06 | The system scales horizontally to 500,000 subscribers and 10,000 CCU without architectural changes |
| NFR-M-07 | Every DB change goes through a Flyway migration with a corresponding rollback script |

### 5.5. Compliance & Legal requirements
| ID | Requirement |
|---|---|
| NFR-C-01 | Achieve ISO/IEC 27001:2022 (ISMS) and ISO 9001:2015 (QMS) alignment as the target certifications this document set supports |
| NFR-C-02 | Electronic health records and e-MCs comply with MOH Malaysia medical records guidelines and the Private Healthcare Facilities and Services Act 1998 (Act 586), with valid electronic signatures |
| NFR-C-03 | Comply with the Telemedicine Act 1997 and the MMC Advisory on Virtual Consultation for all teleconsultation flows |
| NFR-C-04 | Comply with PDPA 2010: consent capture mechanisms, and the ability for patients to view/correct/export their personal data |
| NFR-C-05 | E-prescribing complies with the Poisons Act 1952 and pharmacy registration rules; only MOH-approved medicines are dispensable |
| NFR-C-06 | PHI does not leave the approved legal jurisdiction (AWS Malaysia `ap-southeast-5`); DR in Singapore `ap-southeast-1` and any cross-border transfer occur only with consent per PDPA |
| NFR-C-07 | Financial reporting follows the Malaysian Financial Reporting Standards (MFRS) / IFRS |

## 6. Data requirements

### 6.1. Core entities
| Entity | Estimated records, year 1 | Growth/year |
|---|---|---|
| `patient` | 300,000 | +45,000 |
| `encounter` (consult) | 720,000 | +15% |
| `clinical_note` | 720,000 | +15% |
| `health_document` / `lab_result` | 1,400,000 | +15% |
| `prescription` / `prescription_item` | 640,000 / 2,100,000 | +15% |
| `delivery_order` | 640,000 | +15% |
| `subscription` / `payment` | 300,000 / 3,600,000 | +18% |
| `journal_entry` | 3,200,000 | +15% |
| `corporate_account` / `employee_enrolment` | 500 / 120,000 | +100% |
| `audit_log` | ~45,000,000 | +20% |

Personal data handled by FEV3R (per the privacy notice): name, date of birth, gender, nationality, IC/passport number, biometric data, email, address, contact number, health condition & medical history, and laboratory/test results.

### 6.2. Data lifecycle policy
| Data type | Hot storage (Aurora) | Cold storage | Total retention |
|---|---|---|---|
| Electronic health records | 3 years | S3 + Glacier | 10 years (deceased-patient records: permanent) |
| Laboratory/test results | 3 years | S3 | 10 years |
| Uploaded health documents | 90 days (S3 Standard) | S3 IA → Glacier | 10 years |
| Accounting records | 5 years | S3 | 10 years |
| Audit log | 1 year (OpenSearch) | S3 Object Lock (WORM) | 10 years |
| Application logs | 30 days (CloudWatch) | S3 | 1 year |
| BI data (data warehouse) | Full (Redshift) | — | 7 years |

## 7. Appendix — Authorization matrix (excerpt)

| Function | Care coordinator | Doctor | Nurse | Pharmacist | Delivery ops | Billing | Corporate admin | CRM | System admin |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Create patient account | ✅ | ✅ | ✅ | — | — | — | — | — | ✅ |
| View health record | 👁️* | ✅ | ✅ | 👁️* | — | — | — | — | 👁️ |
| Record/sign consult note | — | ✅ | ✏️** | — | — | — | — | — | — |
| Request investigations | — | ✅ | — | — | — | — | — | — | — |
| Prescribe medication | — | ✅ | — | — | — | — | — | — | — |
| Fulfil / dispense medication | — | — | — | ✅ | — | — | — | — | — |
| Manage delivery order | — | — | — | ✅ | ✅ | — | — | — | — |
| Process payment / billing | — | — | — | — | — | ✅ | — | — | — |
| Accounting entries | — | — | — | — | — | ✅ | — | — | — |
| Manage corporate account | — | — | — | — | — | — | ✅ | — | ✅ |
| Send CRM campaign | — | — | — | — | — | — | — | ✅ | — |
| System configuration | — | — | — | — | — | — | — | — | ✅ |
| View audit log | — | — | — | — | — | — | — | — | ✅ |

*👁️ = view only the portion relevant to the job; ✏️** = a nurse only records the care and vital-signs portion, not the diagnosis*
