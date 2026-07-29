# SOFTWARE REQUIREMENTS SPECIFICATION (SRS) — PROJECT BLX

| Item | Content |
|---|---|
| Document ID | BLX-SRS-001 |
| Version | v1.0 |
| Issue date | 23/10/2026 |
| Reference standard | IEEE 830-1998 (adapted) |
| Authors | Business Analysts (Clinical / Primary Care & Platform / Commercial) — Solution Architect |
| Clinical safety review | Clinical Safety Officer (DCB0129) — 22/10/2026 |

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; databases **RDS MySQL + PostgreSQL + Amazon Redshift**; branch model `development` → `pre-prod` → `uat` → `master`; infrastructure **AWS** (not Azure). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. Introduction

### 1.1. Purpose
This document specifies in detail the functional and non-functional requirements of the PACO platform, serving as the basis for design, development, testing, NHS assurance and acceptance. It is intended for: the development team, QA, architects, the Clinical Safety Officer, and business representatives at acceptance sign-off.

### 1.2. Product scope
The PACO platform (Project BLX — *PACO Platform 3.0*) comprises 12 functional modules (M01–M12) deployed as microservices on Microsoft Azure, delivering a multi-tenant **Patient And Care Optimiser** for NHS primary care in England. PACO wraps around — and never replaces — the clinical system of record (EMIS Web, TPP SystmOne). It supports a target estate of 900 GP practice tenants, 120 neighbourhood partner organisations, and approximately 8.1 million registered patients.

### 1.3. Definitions & Abbreviations

| Term | Explanation |
|---|---|
| PACO | Patient And Care Optimiser — the Blinx Healthcare platform |
| Tenant | An organisation with its own configuration and data boundary: a GP practice, PCN, ICB, or neighbourhood partner |
| PACO Ref | PACO's internal patient reference (format `PACO-` + 12 characters); the **NHS Number remains the authoritative patient identifier** |
| RocketBar | The PACO staff toolbar that sits over the clinical system and follows the currently open patient |
| DFD | Digital Front Door — the practice-branded patient entry point |
| Quick Send | One-click SMS/email to the patient from RocketBar |
| Quick Forms | Structured, staff-completed data capture filed to the record as coded data |
| IM1 | NHS Digital Interface Mechanism 1 — the pairing mechanism for integration with EMIS Web and TPP SystmOne (Bulk, Transactional, Patient Facing Services interfaces) |
| GP Connect | NHS national API set for cross-organisation access to GP records and appointments |
| SNOMED CT | Systematized Nomenclature of Medicine — Clinical Terms (UK Edition); the mandated NHS clinical terminology |
| PDS | Personal Demographics Service — the national NHS demographics register |
| NHS Login | The national patient identity service |
| CIS2 | NHS Care Identity Service 2 — national staff authentication |
| e-RS | NHS e-Referral Service |
| MESH | Message Exchange for Social care and Health |
| NDOO | National Data Opt-Out |
| DTAC | Digital Technology Assessment Criteria |
| DSPT | Data Security and Protection Toolkit |
| DCB0129 / DCB0160 | NHS clinical risk management standards (manufacturer / deploying organisation) |
| CSO / CSCR | Clinical Safety Officer / Clinical Safety Case Report |
| DNA | Did Not Attend |
| PCN | Primary Care Network |
| ICB | Integrated Care Board |
| VCFSE | Voluntary, Community, Faith and Social Enterprise sector |
| QOF | Quality and Outcomes Framework |
| LTC | Long-Term Condition |
| PWA | Progressive Web Application |
| RBAC / ABAC | Role-Based / Attribute-Based Access Control |
| RPO / RTO | Recovery Point Objective / Recovery Time Objective |

### 1.4. Reference documents
- BLX-CHR-001 — Project Charter v1.0
- BLX-BRD-001 — Business Requirements Document v1.0
- BLX-ARC-001 — Architecture Design Document v1.0
- BLX-API-001 — API Design Specification v1.0
- BLX-HAZ-001 — DCB0129 Hazard Log (living document)
- NHS Digital IM1 Pairing specifications; GP Connect specifications; SNOMED CT UK Edition
- NHS Digital Technology Assessment Criteria (DTAC); Data Security and Protection Toolkit
- UK GDPR / Data Protection Act 2018; Records Management Code of Practice 2021

## 2. Overall description

### 2.1. System context

```
                       ┌──────────────────────────────┐
   Patient / carer ────►│                              │◄──► EMIS Web   (IM1 pairing)
   (mobile browser,     │                              │◄──► TPP SystmOne (IM1 pairing)
    NHS App, PWA)       │                              │◄──► GP Connect
                        │                              │
   Practice staff ─────►│      PACO PLATFORM 3.0       │◄──── NHS Login  (patient identity)
   (RocketBar +         │  (Azure UK South, UK West DR)│◄──── NHS CIS2   (staff identity)
    staff web app)      │                              │◄──► PDS         (demographics)
                        │                              │◄──► NHS App
   PCN / ICB ──────────►│                              │◄──► e-RS  /  MESH
   (analytics console)  │                              │◄──── National Data Opt-Out
                        │                              │◄──► SNOMED CT terminology service
   Neighbourhood ──────►│                              │◄──► GOV.UK Notify / SMS gateway
   partner (social care,│                              │◄──► WebRTC media (video consultation)
    LA, VCFSE)          └──────────────────────────────┘
                                     │
                                     ▼
                          PACO v2 (read-only, 12 months)
```

### 2.2. User classes

| Role | Count | IT proficiency | Usage frequency | Primary modules |
|---|---|---|---|---|
| Patient / carer | ~8,100,000 registered | Very diverse | Occasional | M01, M02, M04, M05 |
| GP / Advanced Nurse Practitioner | 4,200 | Basic–Intermediate | 4–6h/day | M03, M05, M07, M09 |
| Reception staff / Care Navigator | 9,000 | Basic | Continuous 8h/day | M03, M04, M06 |
| Practice Manager | 900 | Intermediate | 2–4h/day | M06, M08, M11 |
| Practice Digital Champion (super-user) | 900 | Intermediate–High | 1h/day | M08, M11 |
| PCN Digital / Transformation Lead | 320 | Intermediate | 2h/day | M04, M08, M10 |
| ICB Digital Primary Care Team | 60 | Intermediate | 2h/day | M08, M11 |
| Neighbourhood partner user (social care / LA / VCFSE) | 1,200 | Basic–Intermediate | 2h/day | M04, M10 |
| Blinx Support & Implementation | 15 | High | 8h/day | All + configuration |
| System administrator | 8 | High | On demand | All + configuration |

### 2.3. Design constraints
| ID | Constraint |
|---|---|
| DC-01 | The backend must use .NET 8 (C#) / ASP.NET Core to align with the internal engineering team's capability |
| DC-02 | All Azure resources must be provisioned via Terraform; manual creation in the Portal is prohibited in PROD |
| DC-03 | All patient data must be stored in Azure **UK South**; the DR copy resides in **UK West**. No patient data may be processed outside the UK |
| DC-04 | PROD data must never be copied into DEV/TEST/UAT; non-production data is synthetic or irreversibly pseudonymised |
| DC-05 | All public APIs must pass through Azure Front Door + WAF + API Management; services must not be exposed directly |
| DC-06 | Every patient-facing journey must function in a mobile browser with no installation, and must meet WCAG 2.2 AA |
| DC-07 | All DB schema changes must go through EF Core migrations with a corresponding rollback script; no manual edits |
| DC-08 | All clinical-system access must route through the single clinical-integration adapter (M07); no service may call EMIS or TPP directly |
| DC-09 | PACO must never be the sole store of a clinically significant fact — every such fact is written back to the clinical system of record |
| DC-10 | Triage and prioritisation logic must remain clinician-configured and non-autonomous, to stay outside the MHRA Software as a Medical Device threshold |

## 3. Detailed functional requirements

### 3.1. Module M01 — Digital Front Door & Patient Identity

#### FR-M01-001 — Render the practice-branded Digital Front Door
| Attribute | Content |
|---|---|
| **Description** | The system renders a practice-branded patient entry point, embeddable in the practice website and reachable by direct link, QR code or SMS link, with no app download |
| **Actor** | Patient, carer |
| **Preconditions** | The practice tenant is provisioned and the Digital Front Door module is enabled |
| **Main flow** | 1. The patient opens the practice's PACO URL<br>2. The system resolves the tenant from the hostname/path and loads its branding, opening rules and enabled request types<br>3. The system evaluates the practice capacity rules (see FR-M01-006)<br>4. The system displays the available request types (clinical, administrative, self-referral) in plain English<br>5. The patient selects a request type and proceeds to identity (FR-M01-002) |
| **Alternative flow** | 3a. If the practice is closed or at capacity → display the configured message and the alternative routes (111, urgent care, call the practice), and do not offer a submission path |
| **Postconditions** | A session is created against the tenant; an access event is logged |
| **Business rules** | BR-01: The tenant must always be resolvable from the URL; an unresolvable tenant returns a generic NHS-styled error, never a stack trace or another practice's branding<br>BR-02: Branding is limited to logo, practice name and an approved colour set — contrast is validated so that no configuration can breach WCAG 2.2 AA<br>BR-03: The front door must render its first meaningful paint within 2 seconds on a 4G connection |
| **Exception handling** | E01: Branding assets unavailable → fall back to unbranded NHS-styled layout rather than failing<br>E02: Capacity service unavailable → fail **closed** for clinical requests (show the alternative-routes message) and **open** for administrative requests |
| **Priority** | Must Have |
| **Traceability** | BR-M01-01 → BLX-101 → TC-M01-001…011 |

#### FR-M01-002 — Patient identity via NHS Login and PDS
| Attribute | Content |
|---|---|
| **Description** | The system authenticates the patient through NHS Login and resolves their demographics and registered practice from PDS |
| **Actor** | Patient, carer |
| **Main flow** | 1. The patient selects "Continue with NHS login"<br>2. The system redirects to NHS Login (OIDC) and receives the verified identity and NHS Number<br>3. The system queries PDS for demographics and the registered GP practice<br>4. The system confirms the patient is registered at the tenant practice<br>5. The system checks the National Data Opt-Out and consent state (FR-M01-004)<br>6. The patient proceeds to the request form |
| **Alternative flow** | 4a. If the patient is not registered at this practice → offer only the request types the practice permits for non-registered patients (e.g. registration enquiry), and state this clearly<br>2a. If the patient has no NHS Login → proceed via FR-M01-003 |
| **Business rules** | BR-04: The **NHS Number returned by PDS is authoritative**; PACO must never derive or infer an NHS Number<br>BR-05: PDS demographics are refreshed on every authenticated session and at most cached for 24 hours<br>BR-06: If PDS reports the patient as deceased or the record as sensitive, the session is terminated and routed to a staff-handled path |
| **Exception handling** | E01: NHS Login unavailable → offer the FR-M01-003 unverified path and mark the submission `IDENTITY_UNVERIFIED`<br>E02: PDS unavailable → allow submission using patient-entered demographics, mark `DEMOGRAPHICS_UNVERIFIED`, and queue a PDS trace for staff review |
| **Priority** | Must Have |
| **Traceability** | BR-M01-02 → BLX-104 → TC-M01-012…019 |

#### FR-M01-003 — Unverified patient submission
| **Description** | A patient without NHS Login submits a request using self-declared identity fields, flagged for staff verification |
| **Business rules** | BR-07: Required fields are full name, date of birth and postcode; NHS Number is optional<br>BR-08: The submission is created with `identity_assurance = SELF_DECLARED` and is **never** written to the clinical record until a staff member has matched it to a patient<br>BR-09: A PDS demographics trace is attempted in the background; a single confident match may be proposed to staff but never auto-accepted<br>BR-10: Unverified submissions are visually distinguished in every staff queue |
| **Exception handling** | E01: Multiple candidate PDS matches → present all candidates to staff with no default selection |
| **Priority** | Must Have |

#### FR-M01-004 — Consent, communication preference and National Data Opt-Out
| Attribute | Content |
|---|---|
| **Description** | The system holds one consent and opt-out state per patient across all organisations, and enforces it at every channel |
| **Algorithm** | 1. On first contact, resolve the patient's NDOO status from the national service and cache it with a defined TTL<br>2. Record each consent decision with `consent_type`, `version`, `granted_at`, `organisation_id`, `purpose` and channel<br>3. Before every processing or outbound-communication action, evaluate: NDOO → consent for purpose → communication preference → Accessible Information Standard needs<br>4. On withdrawal, revoke the associated processing immediately across all organisations and log the event |
| **Business rules** | BR-11: Consent is held **per patient**, not per tenant; a withdrawal at one organisation takes effect everywhere for the same purpose<br>BR-12: NDOO applies to secondary use of confidential patient information; it must never block direct care<br>BR-13: A recorded communication need under the Accessible Information Standard overrides the default channel and format<br>BR-14: Every consent evaluation is logged with its inputs and outcome, so any send can be justified retrospectively |
| **Exception handling** | E01: NDOO service unavailable and the cached value is stale → treat the patient as **opted out** for secondary use (fail safe) and continue direct care normally |
| **Priority** | Must Have |
| **Traceability** | BR-M01-04 → BLX-109 → TC-M01-030…036 |

#### FR-M01-005 — Cross-organisation duplicate identity detection
| **Description** | The system detects when the same person exists under more than one PACO record and warns before creating a new one |
| **Algorithm** | Similarity score = weighted sum:<br>• NHS Number match: 100 points (certain match)<br>• Full name (Levenshtein normalised ≥ 0.9) + date of birth match: 55 points<br>• Postcode match: 20 points<br>• Mobile number match: 25 points<br>• Email match: 15 points |
| **Rules** | ≥ 90 points → block creation and use the existing record<br>55–89 points → warn; staff may override with a recorded reason<br>< 55 points → create normally |
| **Performance** | Results returned within ≤ 800 ms against 8.1 million records (Azure AI Search index) |
| **Priority** | Must Have |

#### FR-M01-006 — Practice capacity rules and switch-off
| **Description** | A practice controls whether, when and for what the front door accepts submissions |
| **Business rules** | BR-15: Configurable rules are opening hours, daily submission cap per request type, cut-off time, holiday closure, and manual override switch<br>BR-16: Reaching a cap or an override must present the patient with a clear alternative route (111, urgent care, telephone) — it must never present a dead end<br>BR-17: A practice may overflow to PCN cover, routing submissions to another practice in the neighbourhood where configured and consented<br>BR-18: Administrative request types may remain open while clinical types are closed, and vice versa<br>BR-19: Every switch-off and override is logged with the actor, time and reason |
| **Clinical safety** | Hazard HAZ-004: a patient with an urgent need meets a closed front door. Mitigation: BR-16 plus a permanently visible urgent-care banner that is not configurable off |
| **Priority** | Must Have |

### 3.2. Module M02 — Online Consultation & Total Triage

#### FR-M02-001 — Health Form submission
| Attribute | Content |
|---|---|
| **Description** | The patient completes a Health Form capturing structured, codeable answers for a clinical or administrative request |
| **Actor** | Patient, carer |
| **Main flow** | 1. The system loads the form version published for this tenant<br>2. The patient answers each question; branching logic shows only relevant questions<br>3. The system validates answers on entry and on submit<br>4. The system evaluates red-flag rules (FR-M02-003)<br>5. The patient reviews a plain-English summary and submits<br>6. The system creates a submission, classifies it (FR-M02-002) and confirms what will happen next, with an expected response time |
| **Alternative flow** | 2a. The patient saves and resumes later via a one-time link valid for 24 hours<br>4a. A red-flag match interrupts the flow immediately and presents the urgent-care instruction |
| **Postconditions** | A submission exists in the practice queue; a coded record entry is queued for the clinical system (FR-M07-003) |
| **Business rules** | BR-20: Every question that maps to a clinical concept carries a **SNOMED CT** code in the form definition, so the answer can be filed as coded data rather than free text<br>BR-21: The confirmation screen must state the expected response time configured by the practice — never an unqualified "we will be in touch"<br>BR-22: A submission is never discarded on a downstream failure; it is queued and replayed (BP-08) |
| **Exception handling** | E01: The published form version changes mid-completion → the patient completes on the version they started<br>E02: Upload fails → the submission proceeds without the attachment and staff are told an attachment was attempted |
| **Priority** | Must Have |

#### FR-M02-002 — Request classification and routing
| **Description** | The system classifies each submission and routes it to the correct practice workflow queue |
| **Rules** | BR-23: Classification is `CLINICAL`, `ADMINISTRATIVE` or `URGENT`, determined by the form type plus practice-configured rules — never by an inferred or learned model<br>BR-24: Routing targets a queue (clinician, care navigator, admin, prescribing, PCN cover) resolved from the practice's routing table<br>BR-25: An unroutable submission goes to the practice's configured default queue and raises an operational alert — it is never left unassigned<br>BR-26: Every routing decision records the rule that produced it, so any outcome can be explained to a clinician |
| **Performance** | Classification and routing complete within ≤ 500 ms of submission |
| **Priority** | Must Have |

#### FR-M02-003 — Red-flag escalation
| Attribute | Content |
|---|---|
| **Description** | The system interrupts the patient journey when an answer matches a clinician-configured red-flag rule and presents the appropriate urgent-care instruction |
| **Rules** | BR-27: Red-flag rules are authored and approved by a clinician at national or ICB level and inherited by practices; a practice may add but never remove a nationally mandated rule<br>BR-28: On a match, the interruption is immediate and modal — the patient cannot continue the routine path without acknowledging it<br>BR-29: The submission is still created and marked `URGENT` even if the patient abandons the journey after the interruption, so the practice sees it<br>BR-30: Red-flag rule changes are versioned, clinically approved, and recorded in the Hazard Log |
| **Clinical safety** | Hazard HAZ-001 (highest-rated hazard in the log): a red-flag response is not escalated. Mitigations: BR-28, BR-29, plus an automated regression suite that re-runs every red-flag rule on every build |
| **Priority** | Must Have |
| **Traceability** | BR-M02-04 → BLX-207 → TC-M02-018…029 |

#### FR-M02-004 — Non-autonomous triage constraint
| **Description** | The system supports clinician decision-making but makes no autonomous clinical decision |
| **Rules** | BR-31: PACO must not compute a clinical priority, diagnosis, or urgency score by any method not explicitly authored and approved by a clinician<br>BR-32: Every routed request remains subject to clinician review before any clinical action; PACO never closes a clinical request without a staff action<br>BR-33: No machine-learning model may be introduced into the triage path without a fresh MHRA classification opinion and a Hazard Log entry |
| **Rationale** | Keeps the product outside the MHRA Software as a Medical Device threshold — see risk R-01 in BLX-CHR-001 |
| **Priority** | Must Have |
| **Traceability** | BR-M02-05 → BLX-208 → TC-M02-030…034 |

#### FR-M02-005 — Inherited form library
| **Description** | Forms are authored at National / ICB / PCN level and inherited by practices with controlled local override |
| **Rules** | BR-34: A practice inherits the published version of a form; a local override creates a derived version that records its parent<br>BR-35: When a parent form is republished, practices on the unmodified inherited version update automatically; practices on a derived version are notified and shown a difference view<br>BR-36: A form containing a nationally mandated red-flag rule cannot be published locally with that rule removed |
| **Priority** | Must Have |

### 3.3. Module M03 — RocketBar & Quick Forms

#### FR-M03-001 — Patient context synchronisation
| Attribute | Content |
|---|---|
| **Description** | RocketBar follows the patient currently open in EMIS Web / TPP SystmOne, so staff never re-select the patient |
| **Actor** | Reception staff, Care Navigator, GP, ANP |
| **Main flow** | 1. Staff open a patient in the clinical system<br>2. The clinical system notifies RocketBar of the patient context via the IM1 integration<br>3. RocketBar resolves the patient by NHS Number and loads their PACO context (submissions, documents, messages, bookings)<br>4. The toolbar updates without the staff member taking any action |
| **Business rules** | BR-37: Context is resolved **only** by NHS Number; if the clinical system supplies no NHS Number, RocketBar shows an explicit "no patient in context" state and offers manual search — it must never guess<br>BR-38: When context changes, any in-progress unsent action in the toolbar is preserved and clearly labelled with the patient it belongs to<br>BR-39: Context is cleared when the clinical system closes the patient or after 15 minutes of inactivity |
| **Clinical safety** | Hazard HAZ-002: an action is applied to the wrong patient after a context switch. Mitigations: BR-37, BR-38, plus the patient's name, DOB and NHS Number displayed on every confirm action |
| **Performance** | Context switch completes within ≤ 1 second |
| **Priority** | Must Have |

#### FR-M03-002 — Quick Send
| **Description** | Staff send an SMS or email to the patient in context, optionally containing a self-booking link, in ≤ 3 clicks |
| **Rules** | BR-40: The send is preceded by an automatic consent, preference and Accessible Information Standard check (FR-M01-004); a blocked send explains why and offers a compliant alternative<br>BR-41: Templates are inherited from PCN/practice level, with merge fields validated before send<br>BR-42: A self-booking link is single-use, patient-bound, and expires after the configured window (default 7 days)<br>BR-43: Every send is queued for write-back to the clinical record as a coded communication entry (FR-M07-003) |
| **Performance** | Send confirmation returned to the staff member within ≤ 800 ms; actual dispatch is asynchronous |
| **Priority** | Must Have |

#### FR-M03-003 — Quick Forms coded capture
| **Description** | Staff record structured information during or after a contact, filed to the record as SNOMED CT-coded data |
| **Rules** | BR-44: Every Quick Form field that represents a clinical concept maps to a SNOMED CT code and, where applicable, a unit of measure<br>BR-45: Numeric observations are range-validated; a value outside the plausible range requires explicit confirmation before it can be filed<br>BR-46: The form cannot be filed while the patient context is ambiguous or absent<br>BR-47: Filing is atomic — either all coded entries reach the record or none do, and the staff member is told which |
| **Priority** | Must Have |
| **Traceability** | BR-M03-04 → BLX-306 → TC-M03-015…024 |

#### FR-M03-004 — Cross-clinical-system parity
| **Description** | RocketBar behaves identically for staff on EMIS Web and TPP SystmOne |
| **Rules** | BR-48: Any capability unavailable on one clinical system must be hidden rather than shown and failing<br>BR-49: The clinical-integration adapter (M07) exposes one internal contract; RocketBar contains no system-specific logic<br>BR-50: Every RocketBar test case is executed against both clinical systems |
| **Priority** | Must Have |

### 3.4. Module M04 — Appointment Self-Booking & Care Navigation

#### FR-M04-001 — Patient self-booking
| Attribute | Content |
|---|---|
| **Description** | A patient books an appointment directly into the practice appointment book from a link, with no app download |
| **Main flow** | 1. The patient opens a self-booking link (from Quick Send, a form outcome, or the front door)<br>2. The system validates the link (single-use, unexpired, patient-bound)<br>3. The system queries the live appointment book via IM1 for slots matching the permitted slot type, clinician and window<br>4. The patient selects a slot<br>5. The system books the slot in the clinical system and receives confirmation<br>6. The system confirms to the patient and sends a confirmation message |
| **Alternative flow** | 3a. No eligible slots → offer the waiting list (FR-M04-004) or an alternative route, never a blank screen<br>5a. The slot was taken between display and booking → inform the patient and re-present live availability |
| **Business rules** | BR-51: The **clinical system's appointment book is authoritative**; PACO never holds a booking that does not exist there<br>BR-52: Slot eligibility rules (slot type, clinician, duration, patient age/cohort restrictions) are read from the clinical system and enforced — a patient must never be offered a slot they are not eligible for<br>BR-53: A booking attempt that fails in the clinical system must fail visibly to the patient; PACO must never show a confirmation it has not received<br>BR-54: Availability shown to the patient is at most 30 seconds stale |
| **Clinical safety** | Hazard HAZ-003: a patient believes they are booked when they are not. Mitigations: BR-51, BR-53, plus confirmation messaging generated only from the clinical system's acknowledgement |
| **Priority** | Must Have |
| **Traceability** | BR-M04-04 → BLX-405 → TC-M04-020…031 |

#### FR-M04-002 — Self-cancel and reschedule
| **Description** | A patient cancels or reschedules their own appointment, releasing the slot immediately |
| **Rules** | BR-55: Cancellation writes through to the clinical system and the slot is released there, not merely in PACO<br>BR-56: A cancellation within the practice-configured cut-off window is permitted but flagged to the practice<br>BR-57: A reschedule is an atomic cancel-and-book; if the new booking fails, the original appointment is retained and the patient is told |
| **Priority** | Must Have |

#### FR-M04-003 — Intelligent reminders and DNA reduction
| **Description** | The system sends configurable reminders with one-tap confirm, cancel or rebook, targeting ≥ 20% DNA reduction |
| **Rules** | BR-58: Reminder schedule, channel and content are configurable per practice and per slot type (default: 3 days and 1 day before)<br>BR-59: Every reminder includes a one-tap action; a cancel action releases the slot immediately<br>BR-60: Reminders respect consent, communication preference, quiet hours and the Accessible Information Standard<br>BR-61: The system stops reminding once the appointment is cancelled or attended |
| **Measurement** | DNA rate and appointment utilisation are reported per practice, clinician and slot type, against a pre-deployment baseline |
| **Priority** | Must Have |

#### FR-M04-004 — Waiting list and slot recycling
| **Description** | A released slot is automatically offered to the next eligible patient on the waiting list |
| **Rules** | BR-62: Eligibility is determined by the clinician-configured cohort definition; ordering is by clinical priority then time waiting<br>BR-63: An offer is time-boxed (default 2 hours); on expiry it passes to the next patient<br>BR-64: A slot released within the practice's minimum notice period is not offered automatically, to avoid unattendable short-notice offers |
| **Priority** | Should Have |

#### FR-M04-005 — Care Navigation and Connect
| **Description** | Staff route a patient to the right service across the practice, PCN, community provider or VCFSE sector, and the destination is recorded |
| **Rules** | BR-65: The service directory is maintained at ICB level and inherited; each entry carries eligibility criteria, referral method and expected response time<br>BR-66: The onward destination is written to the clinical record as a coded entry — signposting must be visible to the next clinician<br>BR-67: Where the destination is a PACO neighbourhood partner (M10), the referral is delivered in-platform and its outcome returned; otherwise it is delivered by the directory-configured method<br>BR-68: A referral with no returned outcome after the expected response time is surfaced to the practice for follow-up |
| **Priority** | Must Have |

### 3.5. Module M05 — Virtual Consultation

#### FR-M05-001 — Browser-based video consultation
| **Description** | Clinician and patient hold a video consultation in the browser, launched from a link, with no download |
| **Rules** | BR-69: Media is transported over WebRTC with DTLS-SRTP; signalling is authenticated and the session is bound to a specific clinician–patient pairing and time window<br>BR-70: On bandwidth degradation the session downgrades video → audio-only automatically, without dropping the call<br>BR-71: A telephone fallback number is always visible to both parties<br>BR-72: The clinician may admit a third party (interpreter, carer, another clinician); every participant is listed to both parties throughout |
| **Performance** | Session established within ≤ 5 seconds of both parties joining |
| **Priority** | Must Have |

#### FR-M05-002 — Web chat
| **Description** | Patient and practice exchange text messages within a bounded conversation, with the transcript filed to the record |
| **Rules** | BR-73: A conversation has an explicit lifecycle (`OPEN` → `AWAITING_PATIENT` → `AWAITING_PRACTICE` → `CLOSED`) and a practice-configured response-time expectation shown to the patient<br>BR-74: Chat is not a channel for urgent need; the urgent-care banner is permanently visible and non-configurable<br>BR-75: The full transcript is filed to the clinical record as a document plus a coded consultation entry when the conversation closes |
| **Priority** | Must Have |

#### FR-M05-003 — Consultation coding and recording policy
| **Description** | Every virtual consultation is coded into the clinical record; media is not retained by default |
| **Rules** | BR-76: The correct SNOMED CT consultation-type code is applied per modality (video, telephone, online text)<br>BR-77: Video and audio content is **not recorded or stored by default**; where a practice enables recording it requires explicit, recorded patient consent per session and a retention period ≤ the practice's configured maximum<br>BR-78: Chat transcripts are retained per the Records Management Code of Practice, not indefinitely |
| **Priority** | Must Have |

### 3.6. Module M06 — Communications Hub

#### FR-M06-001 — Cohort campaign send
| Attribute | Content |
|---|---|
| **Description** | Staff send SMS or email to a defined patient cohort at practice, PCN, Place or ICB scope |
| **Main flow** | 1. The user defines or selects a cohort (coded criteria, list upload, or saved definition)<br>2. The system resolves the cohort and displays the size, plus the number excluded and why<br>3. The user selects or builds a message and previews it as the patient will see it<br>4. The user schedules or sends<br>5. The system evaluates consent, preference, NDOO and communication needs **per recipient** at dispatch time<br>6. The system dispatches, tracks delivery, and queues a coded record entry per recipient |
| **Business rules** | BR-79: The consent evaluation happens at **dispatch**, not at scheduling — a patient who opts out between the two must not receive the message<br>BR-80: Exclusions are always shown with a reason breakdown before send; a silent exclusion is not permitted<br>BR-81: A campaign above a configurable size threshold requires a second named approver<br>BR-82: Every campaign records its lawful basis and purpose (PECR / UK GDPR) |
| **Exception handling** | E01: The SMS gateway fails mid-campaign → the campaign pauses, already-sent recipients are recorded, and it resumes without duplicating sends |
| **Priority** | Must Have |
| **Traceability** | BR-M06-04 → BLX-608 → TC-M06-022…030 |

#### FR-M06-002 — Email design studio
| **Description** | Non-technical staff build branded, accessible messages without writing HTML |
| **Rules** | BR-83: The studio emits only components that pass WCAG 2.2 AA — contrast, text size and link purpose are validated before a message can be published<br>BR-84: A plain-text alternative is generated automatically for every email<br>BR-85: Templates are versioned and inheritable from ICB/PCN level |
| **Priority** | Must Have |

#### FR-M06-003 — Call and recall
| **Description** | The system runs recall campaigns driven by a coded cohort definition, excluding patients already actioned |
| **Rules** | BR-86: The cohort is re-resolved before each wave, so patients who have since been seen and coded are removed automatically<br>BR-87: Escalation across channels is configurable (e.g. SMS → email → letter list for staff), with a maximum contact count per patient per campaign<br>BR-88: A patient in more than one active recall receives a single combined invitation where the practice has enabled combining (see FR-M09-004) |
| **Priority** | Must Have |

#### FR-M06-004 — Benefit measurement
| **Description** | The system quantifies the staff time saved and calls avoided by each campaign |
| **Rules** | BR-89: Time saved is calculated as `actioned_recipients × practice-configured minutes-per-telephone-equivalent`; the coefficient and its source are shown alongside every figure<br>BR-90: Reported benefit must always be traceable to the underlying event counts — no unattributed headline numbers |
| **Priority** | Should Have |

### 3.7. Module M07 — Clinical System Interoperability

#### FR-M07-001 — Clinical record read
| **Description** | The system reads the patient record from EMIS Web / TPP SystmOne to present context to staff |
| **Rules** | BR-91: Read scope is limited to what the current staff role and purpose require (Caldicott minimum necessary)<br>BR-92: Read data is presented but **not persisted** in PACO beyond the session cache, except where a specific requirement mandates it and the retention is documented<br>BR-93: Every read is logged with the actor, patient, purpose and fields accessed |
| **Performance** | Record context returned within ≤ 1.5 seconds (P95) |
| **Priority** | Must Have |

#### FR-M07-002 — Appointment book read and write
| **Description** | The system interrogates and books into practice appointment books |
| **Rules** | BR-94: All slot, clinician and booking rules are read from the clinical system and enforced (see BR-52)<br>BR-95: A booking is only confirmed to the patient on receipt of the clinical system's acknowledgement<br>BR-96: Booking operations are idempotent — a retried booking must not create a duplicate appointment |
| **Priority** | Must Have |

#### FR-M07-003 — Guaranteed coded write-back
| Attribute | Content |
|---|---|
| **Description** | Every clinically significant PACO event is written back to the clinical record as coded data and a readable entry, with delivery guaranteed |
| **Algorithm** | 1. The originating service publishes a write intent to a durable queue with an idempotency key<br>2. The clinical-integration adapter dequeues it, maps it to the target system's format and SNOMED CT codes, and submits it<br>3. On success, the acknowledgement (including the clinical system's own record identifier) is stored against the intent<br>4. On failure, the write is retried with exponential back-off (5 attempts over 30 minutes)<br>5. After the final failure the intent moves to a dead-letter queue and raises a PagerDuty alert and a practice-visible warning<br>6. A daily reconciliation job compares intents to acknowledgements and reports any gap |
| **Business rules** | BR-97: **No write may fail silently** — every intent ends in `ACKNOWLEDGED` or in an alerted `FAILED` state (BP-02)<br>BR-98: All writes are idempotent by key; a replay must never duplicate an entry in the patient record<br>BR-99: The write-back queue must survive a service restart and a regional failover with no loss<br>BR-100: Practice-visible integration health shows queue depth, last successful write and failure rate<br>BR-101: Target success rate ≥ 99.5%; sustained breach for 15 minutes pages the on-call engineer |
| **Exception handling** | E01: The clinical system rejects the payload as invalid → the intent fails immediately without retry, alerts, and is surfaced to staff with the rejection reason<br>E02: The patient no longer exists at the practice → the intent is quarantined for staff resolution, never discarded |
| **Clinical safety** | Hazard HAZ-005: a consultation note or coded outcome never reaches the patient record. Mitigations: BR-97 through BR-101, plus the daily reconciliation report reviewed by the support team |
| **Priority** | Must Have |
| **Traceability** | BR-M07-05 → BLX-711 → TC-M07-040…058 |

#### FR-M07-004 — Clinical system abstraction
| **Description** | All clinical-system access is contained within one adapter exposing a single internal contract |
| **Rules** | BR-102: No other service may hold EMIS- or TPP-specific knowledge, credentials or payload formats<br>BR-103: Adding a third clinical system must require changes only within the adapter<br>BR-104: The adapter exposes capability metadata per practice, so callers can determine what is supported before attempting an operation |
| **Priority** | Must Have |

#### FR-M07-005 — GP Connect fallback
| **Description** | Where IM1 is unavailable, the system uses GP Connect for cross-organisation record and appointment access |
| **Rules** | BR-105: GP Connect is used for read and appointment management across organisational boundaries; IM1 remains the primary path within a paired practice<br>BR-106: The caller sees one contract regardless of which underlying mechanism is used<br>BR-107: Capability differences between the two mechanisms are surfaced as unavailable features, never as silent no-ops |
| **Priority** | Must Have |

### 3.8. Module M08 — Real-Time Analytics & Population Health

#### FR-M08-001 — Multi-scope dashboards
| **Description** | Dashboards present demand, access, utilisation and outcome metrics at practice, PCN, Place and ICB scope |
| **Rules** | BR-108: A user's visible scope is derived from their organisation membership and role; scope can never be widened by URL manipulation<br>BR-109: Metrics are computed from the platform event stream, refreshed within 60 seconds of the underlying event<br>BR-110: Comparative views across practices apply a documented normalisation for list size and deprivation; the method is shown alongside the chart<br>BR-111: Any cell derived from fewer than 5 patients is suppressed |
| **Performance** | An ICB-scope dashboard across 350 practices renders within ≤ 5 seconds |
| **Priority** | Must Have |

#### FR-M08-002 — Module adoption telemetry
| **Description** | The system reports which modules each practice actually uses, how often, and by how many staff |
| **Rules** | BR-112: Every module emits a usage event carrying tenant, module, user role and action — never patient-identifiable data<br>BR-113: A practice is `DEPLOYED` when a module is enabled and `ADOPTED` only when it has been used for 2 consecutive weeks above a configured threshold; the two states are reported separately<br>BR-114: Practices below the adoption threshold at day 30 after go-live appear on an exception report for the ICB Deployment Board<br>BR-115: Adoption telemetry is available to Blinx, the ICB and the practice itself — a practice must be able to see its own position |
| **Priority** | Must Have |
| **Traceability** | BR-M08-02 → BLX-803 → TC-M08-008…015 |

#### FR-M08-003 — Cohort definition and at-risk identification
| **Description** | Users define cohorts against coded clinical data to identify at-risk patients and unmanaged long-term conditions |
| **Rules** | BR-116: Cohort criteria are expressed in SNOMED CT concepts with explicit inclusion/exclusion and a stated time window<br>BR-117: A cohort definition is versioned; any report must state the definition version used<br>BR-118: Cohorts used for direct care may show identifiable patients to users with a legitimate relationship; cohorts used for planning are aggregated and suppressed per BR-111<br>BR-119: PACO must not infer risk by any method not explicitly defined by a clinician (see BR-31) |
| **Priority** | Must Have |

### 3.9. Module M09 — Long-Term Condition & Chronic Disease Management

#### FR-M09-001 — Recall cohort generation
| **Description** | The system generates LTC recall cohorts from coded clinical data, aligned to QOF and PCN DES requirements |
| **Rules** | BR-120: Cohort rules per condition are maintained centrally, versioned, and updated when QOF definitions change; the applicable QOF year is recorded on every cohort<br>BR-121: Cohorts are refreshed at a configured cadence and immediately before each recall wave<br>BR-122: A patient is excluded automatically where an exception code is present in the record |
| **Priority** | Must Have |

#### FR-M09-002 — Structured review pathway
| **Description** | A review runs as invite → patient form → measurements → clinician review → coded outcome, with each step coded |
| **Rules** | BR-123: Each pathway step files its own coded entry, so a partially completed review is visible in the record rather than invisible until finished<br>BR-124: A review is only marked complete when the clinician has recorded the outcome; patient-submitted data alone never completes a review<br>BR-125: Measurements submitted by the patient are filed with a SNOMED code that identifies them as patient-reported, distinct from clinician-measured |
| **Priority** | Must Have |

#### FR-M09-003 — Automatic recall closure
| **Description** | A patient is removed from an active recall once the review is completed and coded, without staff action |
| **Rules** | BR-126: Closure is driven by the presence of the coded outcome in the clinical record, not by a PACO-side flag<br>BR-127: Closure is evaluated before every recall wave, so a patient seen elsewhere is not re-invited<br>BR-128: Any patient removed from a recall for a reason other than completion is reported, with the reason |
| **Priority** | Must Have |

#### FR-M09-004 — Combined multi-condition invitation
| **Description** | A patient due for several reviews receives one combined invitation, not one per condition |
| **Rules** | BR-129: Where combining is enabled, all reviews due within the configured window are merged into a single invitation and a single appointment offer<br>BR-130: The invitation lists what will be covered, so the patient knows what to expect and what to bring<br>BR-131: Each constituent review is still tracked and coded individually |
| **Priority** | Must Have |

### 3.10. Module M10 — Neighbourhood Multi-Organisation Workspace

#### FR-M10-001 — Consent-bounded cross-organisation access
| Attribute | Content |
|---|---|
| **Description** | A partner organisation sees only the information the patient has consented to share with that organisation, for the recorded purpose |
| **Algorithm** | 1. A sharing agreement is created between the practice and the partner, specifying the data categories, purpose and duration<br>2. The patient grants consent for that specific agreement (in-platform, or recorded by staff with an evidence note)<br>3. On every access, the system evaluates: active agreement → active patient consent → user's role in the partner organisation → purpose of the current access<br>4. Data outside the consented categories is not returned — it is filtered at the data layer, not hidden in the UI<br>5. Every access is written to an immutable audit record including the lawful basis |
| **Business rules** | BR-132: Access is **deny by default**; the absence of a consent record is never treated as consent<br>BR-133: Consent is revocable by the patient at any time and takes effect immediately, including on in-progress sessions<br>BR-134: A partner organisation may never see the underlying clinical record; it sees only the shared, purpose-scoped view<br>BR-135: The patient can see every consent they have granted, who has accessed data under it, and when |
| **Exception handling** | E01: The consent service is unavailable → access is **denied** (fail closed), and the user is told why |
| **Priority** | Must Have |
| **Traceability** | BR-M10-02 → BLX-1004 → TC-M10-010…021 |

#### FR-M10-002 — Onward referral to non-clinical services
| **Description** | A practice refers a patient into a community, local authority or VCFSE service, with the referral and its outcome recorded in the clinical record |
| **Rules** | BR-136: The referral records the destination, reason and consent basis, and is coded into the patient record on creation<br>BR-137: The receiving organisation acknowledges receipt; a referral unacknowledged after the directory-configured window is surfaced to the practice<br>BR-138: The outcome returned by the partner is coded back into the clinical record (BP-01) |
| **Priority** | Must Have |

#### FR-M10-003 — Neighbourhood shared task coordination
| **Description** | Organisations coordinate tasks and cases for a defined cohort across the neighbourhood |
| **Rules** | BR-139: A shared task carries an owning organisation and an accountable user; it can never be in a state where no organisation owns it<br>BR-140: Task content is subject to the same consent-bounded filter as record access (FR-M10-001)<br>BR-141: Task history is immutable and shows every organisation that has acted |
| **Priority** | Must Have |

### 3.11. Module M11 — Tenant Administration & Configuration

#### FR-M11-001 — Self-service tenant provisioning
| Attribute | Content |
|---|---|
| **Description** | A new practice tenant is provisioned in ≤ 2 working days, largely self-service |
| **Main flow** | 1. Blinx or the ICB creates the tenant from the ODS code<br>2. The system pulls organisation details from the ODS directory and pre-populates the tenant<br>3. The practice completes branding, users, roles and module selection through a guided wizard<br>4. The practice completes the IM1 pairing step with its clinical system supplier<br>5. The system runs an automated readiness check (pairing live, users invited, at least one form published, capacity rules set)<br>6. The tenant is activated |
| **Business rules** | BR-142: A tenant cannot be activated until the readiness check passes; each failing item states exactly what to do<br>BR-143: Provisioning must require **no engineering involvement** for a standard practice<br>BR-144: The tenant inherits ICB and PCN configuration on creation, so it is usable before any local configuration is done<br>BR-145: Every provisioning step is timestamped, so time-to-provision is measurable against the ≤ 2 working day target |
| **Priority** | Must Have |
| **Traceability** | BR-M11-01 → BLX-1101 → TC-M11-001…012 |

#### FR-M11-002 — Configuration inheritance hierarchy
| **Description** | Configuration flows National → ICB → PCN → Practice, with controlled override |
| **Rules** | BR-146: A practice inherits every setting not explicitly overridden locally; the UI always shows the effective value and where it came from<br>BR-147: A setting may be marked **locked** at a higher level, preventing local override — used for nationally mandated clinical safety rules<br>BR-148: When an inherited value changes, practices on the inherited value update automatically; practices with an override are notified and shown the difference<br>BR-149: Every configuration change records actor, timestamp, previous value and new value |
| **Priority** | Must Have |

#### FR-M11-003 — Partial deployment as a supported state
| **Description** | A practice may enable modules in any order and operate with only some live |
| **Rules** | BR-150: Every module declares its dependencies; the system prevents enabling a module whose dependencies are not met and explains which are missing<br>BR-151: A disabled module must be genuinely absent from the staff and patient experience — no dead links, greyed controls or empty screens<br>BR-152: The staged-adoption paths observed in the field (messaging first → call and recall → Digital Front Door) are provided as named presets |
| **Rationale** | Directly addresses PP-07 and the phased-adoption behaviour identified in the independent Cheshire & Merseyside evaluation |
| **Priority** | Must Have |

#### FR-M11-004 — No-code form builder
| **Description** | Staff build and publish Health Forms and Quick Forms without developer involvement |
| **Rules** | BR-153: Every clinical question must be bound to a SNOMED CT concept before the form can be published<br>BR-154: A form containing a clinical question requires clinical approval — recorded, named and dated — before publication<br>BR-155: Forms are versioned; a published version is immutable and in-flight submissions complete on the version they started<br>BR-156: The builder validates accessibility (reading level, label presence, keyboard operability) and blocks publication on failure |
| **Priority** | Must Have |

#### FR-M11-005 — Staff identity and access
| **Description** | Users, roles and permissions are managed per organisation, with NHS CIS2 where required |
| **Rules** | BR-157: Staff authenticate via Microsoft Entra ID or **NHS CIS2** (smartcard/CIS2 authentication) where the organisation requires it<br>BR-158: MFA is mandatory for every staff account without exception<br>BR-159: A user's permissions are the intersection of their role and their organisation membership; cross-tenant access is impossible for a standard user<br>BR-160: Blinx support access to a tenant requires an explicit, time-boxed, audited elevation with a recorded reason |
| **Priority** | Must Have |

### 3.12. Module M12 — National Integration Services

#### FR-M12-001 — NHS App integration
| **Description** | Patients see and act on their PACO requests, bookings and messages within the NHS App |
| **Rules** | BR-161: PACO exposes requests, bookings and messages to the NHS App through the supported national integration route<br>BR-162: An action taken in the NHS App and the same action taken in the PACO front door must produce identical outcomes and identical record entries<br>BR-163: The patient's view must reconcile with the clinical system's appointment book, never with a PACO-only copy |
| **Priority** | Must Have |

#### FR-M12-002 — National Data Opt-Out enforcement
| **Description** | The NDOO is checked and enforced centrally at every channel and organisation |
| **Rules** | BR-164: NDOO status is resolved from the national service, cached with a defined TTL, and re-checked before any secondary-use processing<br>BR-165: NDOO must never block direct care<br>BR-166: A stale cache with the service unavailable is treated as opted out for secondary use (fail safe)<br>BR-167: Every NDOO evaluation is logged with its inputs, outcome and cache age |
| **Priority** | Must Have |
| **Traceability** | BR-M12-03 → BLX-1206 → TC-M12-014…020 |

#### FR-M12-003 — SNOMED CT terminology service
| **Description** | A single terminology service provides all coded concepts used across the platform |
| **Rules** | BR-168: All modules resolve concepts through this service; no module may hold a hard-coded SNOMED code<br>BR-169: The UK Edition release is updated on a documented cadence; each release is regression-tested against all published forms and cohort definitions before promotion<br>BR-170: A concept that becomes inactive is reported against every form and cohort that references it, and must be remapped before the next publication |
| **Priority** | Must Have |

#### FR-M12-004 — e-RS self-referral and MESH
| **Description** | The system supports commissioned self-referral pathways via e-RS and document exchange via MESH |
| **Rules** | BR-171: A self-referral pathway is only offered where the ICB has commissioned and enabled it for that patient cohort<br>BR-172: MESH is used only where a partner cannot receive documents by API; every MESH transfer is acknowledged and reconciled<br>BR-173: A self-referral outcome is coded back into the patient record |
| **Priority** | Must Have |

## 4. Interface requirements

### 4.1. User interface
| ID | Requirement |
|---|---|
| UI-01 | Apply the **NHS Design System** (NHS.UK Frontend) for all patient-facing journeys; the staff application uses the Blinx design system built on the same accessibility foundations |
| UI-02 | The staff web application supports a minimum resolution of 1366×768; RocketBar must remain usable at 1280×720 alongside the clinical system |
| UI-03 | Every patient-facing journey must work in a mobile browser with no installation, no account creation barrier and no store dependency |
| UI-04 | Frequently used staff actions must have keyboard shortcuts; RocketBar must be fully operable by keyboard |
| UI-05 | Interactive response time < 100 ms (UI effects), with a skeleton loader for tasks > 500 ms |
| UI-06 | Error messages must be in plain English, stating the cause and the corrective action — no stack traces, no error codes alone |
| UI-07 | Meet **WCAG 2.2 AA** on every journey; verified by automated scan on every build and by external audit before each release |
| UI-08 | Patient-facing content must target a reading age of 9–11 and be available in the languages configured by the practice |
| UI-09 | Auto-save form drafts every 30 seconds, recoverable if the browser closes unexpectedly |
| UI-10 | The urgent-care route (999 / 111) must be visible on every patient-facing screen and must not be configurable off |
| UI-11 | Every staff confirm action that affects a patient must display that patient's name, date of birth and NHS Number |

### 4.2. Hardware / device interfaces
| Device | Protocol / Standard |
|---|---|
| Patient mobile device (camera/mic) | WebRTC media capture via the mobile browser |
| Clinician webcam / microphone | WebRTC media capture via the browser |
| NHS smartcard reader | NHS CIS2 authentication via the national identity agent |
| Practice workstation running EMIS Web / TPP SystmOne | RocketBar desktop host + IM1 context notification |
| Printer (letters, patient information) | OS driver, print via PDF |

### 4.3. External software interfaces
| System | Protocol | Direction | Frequency |
|---|---|---|---|
| EMIS Web | NHS Digital IM1 (Bulk / Transactional / Patient Facing Services) | Two-way | Realtime + scheduled bulk |
| TPP SystmOne | NHS Digital IM1 (Bulk / Transactional / Patient Facing Services) | Two-way | Realtime + scheduled bulk |
| GP Connect | HL7 FHIR (Access Record: Structured / HTML; Appointment Management) | Two-way | Realtime |
| NHS Login | OIDC / OAuth 2.0 | Inbound | Realtime (patient auth) |
| NHS CIS2 | OIDC / OAuth 2.0 | Inbound | Realtime (staff auth) |
| Personal Demographics Service (PDS) | HL7 FHIR REST | Two-way | Realtime |
| NHS App | National integration route | Two-way | Realtime |
| National Data Opt-Out service | REST | Inbound | Realtime + cached |
| SNOMED CT UK Edition terminology service | REST / FHIR terminology | Inbound | On demand + scheduled release |
| e-RS | REST / FHIR | Two-way | On demand |
| MESH | MESH API | Two-way | Scheduled + on demand |
| GOV.UK Notify / SMS gateway | REST + Webhook | Two-way | Realtime |
| WebRTC media (SFU) | WebRTC / SDP signalling | Two-way | Realtime (per consultation) |
| ODS (Organisation Data Service) | REST | Inbound | Scheduled |
| PACO v2 | Read-only database access | Inbound | Migration phase only |

## 5. Non-functional requirements

### 5.1. Performance
| ID | Requirement | Threshold |
|---|---|---|
| NFR-P-01 | API response time (P95) | ≤ 400 ms |
| NFR-P-02 | API response time (P99) | ≤ 1,000 ms |
| NFR-P-03 | Digital Front Door first meaningful paint (4G) | ≤ 2 seconds |
| NFR-P-04 | RocketBar patient context switch | ≤ 1 second |
| NFR-P-05 | Clinical record context read (P95) | ≤ 1.5 seconds |
| NFR-P-06 | Concurrent sessions | 5,000 concurrent staff and patient sessions with no degradation |
| NFR-P-07 | Throughput | ≥ 1,200 requests/second at peak (08:00–08:30 Monday is the estate-wide peak) |
| NFR-P-08 | IM1 write-back latency (P95, queue to acknowledgement) | ≤ 30 seconds |
| NFR-P-09 | ICB-scope dashboard across 350 practices | ≤ 5 seconds |
| NFR-P-10 | Analytics event freshness | ≤ 60 seconds from source event |
| NFR-P-11 | Error rate under normal load | ≤ 0.1% |

### 5.2. Security
| ID | Requirement |
|---|---|
| NFR-S-01 | Staff authentication via Microsoft Entra ID or NHS CIS2 (OIDC/OAuth 2.0); patient authentication via NHS Login. Access token expires after 15 minutes, refresh token after 8 hours |
| NFR-S-02 | MFA is mandatory for **every** staff account, with no exemption path |
| NFR-S-03 | RBAC combined with ABAC: privileges by role, scoped by organisation membership and legitimate relationship. Cross-tenant access is impossible for a standard user and requires audited elevation for Blinx support |
| NFR-S-04 | At-rest encryption using Azure Key Vault-managed keys (a dedicated key per data classification, with automatic annual rotation) |
| NFR-S-05 | In-transit encryption using TLS 1.3; intra-cluster traffic uses mTLS via the service mesh |
| NFR-S-06 | Field-level encryption for NHS Number, date of birth and free-text clinical content at rest |
| NFR-S-07 | Where local passwords exist at all, minimum 12 characters, checked against breached-password lists, stored with Argon2id |
| NFR-S-08 | Lock the account after 5 failed sign-in attempts within 15 minutes |
| NFR-S-09 | Auto-logout after 15 minutes of inactivity for staff sessions |
| NFR-S-10 | Immutable audit logging (Azure Blob immutable/WORM storage) for every read, write, update and delete of patient data, including cross-organisation access and the lawful basis, retained for the full statutory period |
| NFR-S-11 | Automated SAST/DAST/SCA scanning in the pipeline; block deployment on any Critical vulnerability |
| NFR-S-12 | CHECK-scheme penetration test before every major go-live; all High/Critical findings remediated and retested |
| NFR-S-13 | Secrets stored in Azure Key Vault; hard-coding in source is prohibited and the pipeline includes a secret-leak scan step |
| NFR-S-14 | Non-production data is synthetic or irreversibly pseudonymised; no production patient data may be copied to any lower environment under any circumstance |
| NFR-S-15 | Tenant isolation verified by an automated test on every build that attempts cross-tenant access through every public API path and must be denied on all of them |
| NFR-S-16 | Cyber Essentials Plus certification maintained; DSP Toolkit "Standards Met" submitted annually |

### 5.3. Availability & Recovery
| ID | Requirement | Threshold |
|---|---|---|
| NFR-A-01 | Uptime during core NHS hours (08:00–18:30 Mon–Fri) | ≥ 99.9% |
| NFR-A-02 | Uptime out of hours | ≥ 99.5% |
| NFR-A-03 | RPO (Recovery Point Objective) | ≤ 15 minutes |
| NFR-A-04 | RTO (Recovery Time Objective) | ≤ 4 hours |
| NFR-A-05 | Multi-zone deployment | At least 3 Availability Zones in UK South |
| NFR-A-06 | Database backup | Continuous backup + daily snapshots retained 35 days; monthly snapshots retained per the Records Management Code of Practice |
| NFR-A-07 | DR drills | At least twice per year, with a written report; the write-back queue must be proven to survive failover with no loss |
| NFR-A-08 | Zero-downtime deployment | Rolling update / blue-green applied to every service; no deployment during core NHS hours without CSO approval |
| NFR-A-09 | Degraded mode | If IM1, PDS, NDOO or the SMS gateway is unavailable, patients can still submit requests and staff can still work; work is queued, replayed and reconciled on recovery (BP-08) |
| NFR-A-10 | Queue durability | No message loss on service restart, node failure or regional failover |

### 5.4. Maintainability & Scalability
| ID | Requirement |
|---|---|
| NFR-M-01 | Unit test coverage ≥ 80% for backend services, ≥ 70% for frontend |
| NFR-M-02 | Every API has auto-generated OpenAPI 3.1 documentation that is always in sync with the code |
| NFR-M-03 | Every service emits structured (JSON) logs with an end-to-end `traceId`, compatible with OpenTelemetry |
| NFR-M-04 | SonarQube Quality Gate: 0 Blocker, 0 Critical, code duplication ≤ 3% |
| NFR-M-05 | A new practice tenant must be onboarded with **no code change and no deployment** (config-driven multi-tenancy) |
| NFR-M-06 | The system scales horizontally to 900 practice tenants and 10,000 concurrent sessions without architectural change |
| NFR-M-07 | Every DB change goes through an EF Core migration with a corresponding rollback script |
| NFR-M-08 | Adding a third clinical system must require changes only inside the clinical-integration adapter |

### 5.5. Compliance & Legal requirements
| ID | Requirement |
|---|---|
| NFR-C-01 | Achieve **ISO/IEC 27001:2022** (ISMS) and **ISO 9001:2015** (QMS) certification — the target certifications this document set supports |
| NFR-C-02 | Conform to the **NHS Digital Technology Assessment Criteria (DTAC)** across clinical safety, data protection, technical security, interoperability, and usability & accessibility |
| NFR-C-03 | Maintain **DSP Toolkit "Standards Met"** and **Cyber Essentials Plus** |
| NFR-C-04 | Comply with **DCB0129**: named Clinical Safety Officer, maintained Hazard Log, and a signed Clinical Safety Case Report for every release; provide the evidence deploying organisations need for **DCB0160** |
| NFR-C-05 | Comply with **UK GDPR** and the **Data Protection Act 2018**, with a completed and maintained DPIA and a published record of processing |
| NFR-C-06 | Apply the **Common Law Duty of Confidentiality** and the **Caldicott Principles** to every cross-organisation data flow |
| NFR-C-07 | Enforce the **National Data Opt-Out** for secondary use, and never for direct care |
| NFR-C-08 | Retain and dispose of records per the **Records Management Code of Practice 2021** |
| NFR-C-09 | All patient data remains resident in the UK (Azure UK South / UK West); no processing, support access or backup outside the UK |
| NFR-C-10 | Meet **WCAG 2.2 AA** and publish an accessibility statement, per the Public Sector Bodies Accessibility Regulations 2018 |
| NFR-C-11 | Comply with **PECR** for electronic messaging, recording a lawful basis for every campaign type |
| NFR-C-12 | Use the **SNOMED CT UK Edition** as the sole clinical terminology, with a documented release-update cadence |
| NFR-C-13 | Support the **Accessible Information Standard (DCB1605)** by recording and honouring each patient's communication needs |
| NFR-C-14 | Keep triage and prioritisation non-autonomous so the product remains outside the MHRA Software as a Medical Device threshold; re-confirm the classification at every release gate |

## 6. Data requirements

### 6.1. Core entities
| Entity | Estimated records, year 1 | Growth/year |
|---|---|---|
| `tenant` (practice, PCN, ICB, partner) | 1,020 | +15% |
| `patient` (PACO reference, keyed on NHS Number) | 8,100,000 | +4% |
| `form_definition` / `form_version` | 4,200 / 21,000 | +20% |
| `form_submission` | 6,750,000 | +25% |
| `triage_decision` | 6,750,000 | +25% |
| `appointment_booking` | 3,100,000 | +30% |
| `consultation_session` (video / chat) | 820,000 | +35% |
| `message` (SMS / email) | 45,000,000 | +20% |
| `campaign` / `campaign_recipient` | 26,000 / 38,000,000 | +20% |
| `clinical_write_intent` | 12,400,000 | +25% |
| `consent_record` | 9,600,000 | +10% |
| `sharing_agreement` / `sharing_consent` | 3,400 / 640,000 | +40% |
| `cohort_definition` / `cohort_membership` | 8,500 / 74,000,000 | +25% |
| `adoption_event` | 210,000,000 | +20% |
| `audit_log` | ~400,000,000 | +25% |

Personal data handled by PACO: NHS Number, name, date of birth, address and postcode, contact number, email, communication and language preference, GP practice registration, submitted clinical and administrative request content, uploaded images and documents, appointment details, consultation transcripts, and coded clinical data read from and written to the clinical system of record.

### 6.2. Data lifecycle policy
| Data type | Hot storage (PostgreSQL) | Cold storage | Total retention |
|---|---|---|---|
| Form submissions & triage decisions | 12 months | Azure Blob (Cool → Archive) | Per Records Management Code of Practice 2021 |
| Consultation transcripts (chat) | 12 months | Azure Blob (Cool) | Per Records Management Code of Practice 2021 |
| Video / audio consultation media | **Not stored by default** | — | Where a practice enables recording: ≤ the practice's configured maximum, explicitly consented |
| Uploaded patient images / documents | 90 days | Azure Blob (Cool → Archive) | Per Records Management Code of Practice 2021 |
| Messages & campaign recipient records | 12 months | Azure Blob (Cool) | 6 years |
| Clinical write intents & acknowledgements | 24 months | Azure Blob (Cool) | 10 years (integration assurance evidence) |
| Consent & sharing records | Full (hot) | — | Life of the record + statutory period |
| Adoption & usage telemetry (non-identifiable) | 24 months | Azure Blob | 5 years |
| Audit log | 12 months (hot, queryable) | Azure Blob **immutable / WORM** | Full statutory period |
| Application logs | 30 days (Azure Monitor) | Azure Blob | 1 year |
| Analytics warehouse | Full | — | 7 years |

*PACO holds no data that exists **only** in PACO and is clinically significant — every such fact is written back to the clinical system of record (DC-09).*

## 7. Appendix — Authorization matrix (excerpt)

| Function | Patient | Care Navigator | GP / ANP | Practice Manager | PCN Lead | ICB Team | Partner user | Blinx Support | System admin |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Submit a request via the front door | ✅ | — | — | — | — | — | — | — | — |
| View own record / bookings / consents | ✅ | — | — | — | — | — | — | — | — |
| View submission queue | — | ✅ | ✅ | ✅ | 👁️* | — | — | 👁️† | 👁️ |
| Send Quick Send message | — | ✅ | ✅ | ✅ | — | — | — | — | — |
| File Quick Form coded data | — | ✏️** | ✅ | — | — | — | — | — | — |
| Book / cancel an appointment | ✅*** | ✅ | ✅ | ✅ | ✅ | — | — | — | — |
| Conduct a video consultation | ✅*** | — | ✅ | — | — | — | — | — | — |
| Send a cohort campaign | — | — | — | ✅ | ✅ | ✅ | — | — | — |
| Approve a campaign above threshold | — | — | — | ✅ | ✅ | ✅ | — | — | — |
| Define a cohort | — | — | ✅ | ✅ | ✅ | ✅ | — | — | — |
| View practice dashboard | — | 👁️ | 👁️ | ✅ | ✅ | ✅ | — | 👁️† | 👁️ |
| View PCN / ICB dashboard | — | — | — | — | ✅ | ✅ | — | 👁️† | 👁️ |
| Access shared neighbourhood view | — | ✅ | ✅ | — | ✅ | — | ✅**** | — | — |
| Publish a clinical form | — | — | ✅ | — | ✅ | ✅ | — | — | — |
| Configure tenant / capacity rules | — | — | — | ✅ | ✅ | ✅ | — | 👁️† | ✅ |
| Manage users and roles | — | — | — | ✅ | ✅ | ✅ | ✅**** | 👁️† | ✅ |
| View audit log | 👁️***** | — | — | ✅ | — | ✅ | — | 👁️† | ✅ |

*👁️* = view only, aggregated or scoped to their footprint; *👁️†* = Blinx Support access requires explicit, time-boxed, audited elevation with a recorded reason (BR-160); *✏️\*\** = administrative Quick Forms only, no clinical coding; *✅\*\*\** = for themselves and any patient they hold proxy access for; *✅\*\*\*\** = within their own partner organisation and only within the consented sharing scope; *👁️\*\*\*\*\** = a patient can see who has accessed data under the consents they granted (BR-135).
