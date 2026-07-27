# TEST CASES — PROJECT BIO

| Item | Content |
|---|---|
| Document ID | BIO-TC-001 |
| Version | v1.4 |
| Last updated | 18/01/2027 |
| Authors | QA Lead, QA Engineer (Manual), QA Engineer (Automation) |
| Management tool | Zephyr Scale for Jira |
| Total test cases | 1,847 |

---

## 1. Naming convention and classification

**ID format**: `TC-<Module>-<Sequence>`
Example: `TC-M01-001` = test case #1 of module M01 (Patient Onboarding & Identity).

**Priority levels**
| Level | Meaning | Requirement |
|---|---|---|
| **P1 — Critical** | Affects patient safety, financial correctness, or blocks a core flow | Must pass 100%, no exceptions accepted |
| **P2 — High** | Core function, affects many users | Pass ≥ 95% |
| **P3 — Medium** | Secondary function, workaround exists | Pass ≥ 90% |
| **P4 — Low** | UI, convenience, rare cases | Pass ≥ 80% |

**Test case types**
`FUNC` (functional) · `NEG` (negative) · `BND` (boundary) · `INT` (integration) · `SEC` (security) · `PERF` (performance) · `E2E` (end-to-end) · `MIG` (data migration) · `UAT`

**Automation status**: 🤖 Automated · 👤 Manual · 🔄 Automation in progress

---

## 2. Test case count summary

| Module | P1 | P2 | P3 | P4 | Total | Automated | Rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| M01 Patient Onboarding & Identity | 42 | 58 | 31 | 14 | 145 | 123 | 85% |
| M02 Teleconsultation | 68 | 74 | 39 | 18 | 199 | 139 | 70% |
| M03 Electronic Health Records (EHR) | 71 | 66 | 34 | 12 | 183 | 110 | 60% |
| M04 E-Prescription & Pharmacy | 64 | 52 | 28 | 11 | 155 | 116 | 75% |
| M05 Medication Delivery & Fulfilment | 96 | 81 | 42 | 15 | 234 | 187 | 80% |
| M06 Doctor / Provider Console | 38 | 49 | 27 | 10 | 124 | 81 | 65% |
| M07 Patient App & Web Portal | 34 | 51 | 33 | 19 | 137 | 96 | 70% |
| M08 Subscription, Billing & Payments | 78 | 63 | 31 | 9 | 181 | 154 | 85% |
| M09 Corporate / Employer Management | 26 | 38 | 22 | 8 | 94 | 66 | 70% |
| M10 Employer Health Analytics Dashboard | 44 | 47 | 25 | 8 | 124 | 93 | 75% |
| M11 CRM, Engagement & Notifications | 41 | 44 | 24 | 7 | 116 | 81 | 70% |
| M12 Analytics, BI & Data Platform | 18 | 32 | 26 | 11 | 87 | 44 | 50% |
| Integration (INT) | 39 | 28 | 12 | 3 | 82 | 45 | 55% |
| Security (SEC) | 48 | 22 | 6 | 0 | 76 | 61 | 80% |
| Performance (PERF) | 12 | 8 | 0 | 0 | 20 | 20 | 100% |
| Data migration (MIG) | 34 | 26 | 8 | 0 | 68 | 41 | 60% |
| Cross-module E2E | 12 | 14 | 6 | 0 | 32 | 22 | 69% |
| **TOTAL** | **765** | **753** | **394** | **165** | **1,847** | **1,379** | **74.7%** |

---

## 3. Module M01 — Patient Onboarding & Identity

### TC-M01-001 — Create patient account via MyKad eKYC (standard flow)

| Attribute | Value |
|---|---|
| Priority | P1 |
| Type | FUNC |
| Automation | 👤 Manual (requires real device/hardware) |
| Traceability | BR-M01-01 → FR-M01-001 → BIO-101 |
| Precondition | FEV3R app installed on test device (iOS 13.4+ / Android); MyKad NFC reading enabled, status "Ready"; test MyKad IC `001234567890` not yet registered in the system |
| Test data | Test MyKad #01 (DS-01) |

| Step | Action | Expected result |
|---|---|---|
| 1 | Open app → Sign up → "Verify with MyKad" | eKYC screen opens, NFC reader status "Ready" (green dot) |
| 2 | Tap the MyKad to the device NFC | Within ≤ 3 seconds: form auto-fills IC No `001234567890`, Full name `NURUL BINTI AHMAD`, DOB `22/03/1985`, Gender `Female`, Nationality `Malaysian`, Address. Cursor jumps to "Mobile number" |
| 3 | Enter mobile number `+6012-3456789` | Field accepts the value, no format error |
| 4 | Perform selfie liveness check | Face match ≥ threshold, green "Identity verified" banner |
| 5 | Provide PDPA data-processing consent and set email/password | Values accepted |
| 6 | Tap "Complete" (or F2 on web) | Green message "Account created FEV-Pxxxxxxxxx". PID matches format `FEV-P` + 9 digits + 1 check character |
| 7 | Check welcome notification | Welcome message delivered via WhatsApp/email with account name, PID and plan status |
| 8 | Query DB: `SELECT national_id FROM patient.patient WHERE pid='...'` | `national_id` is stored encrypted, original value not readable |
| 9 | Open Audit log, filter by the new PID | A `PATIENT_CREATED` record exists with correct userId, timestamp, IP |

**Actual result (run 18/01/2027)**: ✅ PASS

---

### TC-M01-002 — Block account creation on duplicate IC

| Attribute | Value |
|---|---|
| Priority | P1 · Type NEG · 🤖 Automated |
| Precondition | Account `FEV-P000098765X` already exists with IC `001234567890` |

| Step | Action | Expected result |
|---|---|---|
| 1 | Create a new account with IC `001234567890` | |
| 2 | Tap "Complete" | HTTP 409 `DUPLICATE_PATIENT`. Modal shows the matching account: PID `FEV-P000098765X`, full name, DOB, match score `100`, last consult |
| 3 | Observe available actions | Only "Use this account" and "Cancel". There is **no** button allowing new creation |
| 4 | Tap "Use this account" | Switches to onboarding for account `FEV-P000098765X`, no new record created |
| 5 | Count rows in the `patient` table | No increase |

**Result**: ✅ PASS

---

### TC-M01-003 — Suspected-duplicate warning (score 50–89)

| Priority | P1 · Type NEG · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | An account already exists: `Ahmad Bin Ismail`, DOB `01/01/1990`, mobile `+60123456789`, no IC on file | |
| 2 | Create a new account: `Ahmad B Ismail`, DOB `01/01/1990`, mobile `+60123456789`, no IC entered | |
| 3 | Tap "Complete" | Yellow warning "1 suspected duplicate found", match score `85`, listing matched fields: `fullName`, `dateOfBirth`, `phoneNumber` |
| 4 | Choose "Create anyway" without entering a reason | Confirm button disabled, shows "Please enter a reason for creating a new account" |
| 5 | Enter reason "Two people with the same name, verified via other documents" then confirm | New account created. Audit log has a `DUPLICATE_OVERRIDE` record with the reason |

**Result**: ✅ PASS

---

### TC-M01-012 — eKYC via passport for a non-Malaysian (foreign national)

| Priority | P1 · Type INT · 🤖 (mock eKYC provider) |
|---|---|
| Traceability | BR-M01-02 → FR-M01-002 → BIO-104 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Non-Malaysian patient, passport nationality = `Singaporean`, starts onboarding | |
| 2 | Choose "Verify with passport" → scan passport MRZ + selfie | Passport data captured, face match passes |
| 3 | Check displayed information | Nationality flagged "Foreign national", notice about service availability and coverage shown |
| 4 | Call API `GET /v1/patients/{pid}/identity` | `idType = "PASSPORT"`, `verificationStatus = "VERIFIED"`, `nationality = "SG"` |
| 5 | Proceed to plan selection | All plans available; cross-border data-transfer consent (PDPA) prompt shown and required |

**Result**: ✅ PASS

---

### TC-M01-015 — Degraded mode when the eKYC provider times out

| Priority | P1 · Type NEG/INT · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Configure the mock eKYC provider to return a 15-second delay (exceeds 10-second timeout) | |
| 2 | Perform onboarding for a patient | After 10 seconds: yellow message "Cannot reach identity verification service. Recorded — the system will retry automatically" |
| 3 | Observe whether the flow can continue | "Continue onboarding" button still works — **not blocked** |
| 4 | Complete onboarding | Account created with flag `identityStatus = PENDING_VERIFICATION` |
| 5 | Check table `identity_verification_retry` | A new record exists, `nextRetryAt` = now + 30 minutes |
| 6 | Restore the mock provider, wait for the retry job | After retry, identity data updated on the account, flag becomes `VERIFIED` |
| 7 | Check Slack `#fev3r-alerts` | A P2 alert "eKYC provider failure" (once 10 consecutive failures are exceeded) |

**Result**: ✅ PASS

---

### TC-M01-028 — Priority consult-queue placement for flagged patients

| Priority | P2 · Type FUNC · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | The General Practice consult queue has 8 patients waiting (positions 15–22) | |
| 2 | An onboarded patient aged 78 (elderly flag) starts a GP consult | Patient inserted at the head of the queue, receives priority number `PRIO-01` |
| 3 | Check the queue order shown on the doctor console | `PRIO-01` appears ahead of position 15 |
| 4 | A patient flagged "pregnant" starts a consult | Receives `PRIO-02`, placed after `PRIO-01` but before position 15 |
| 5 | A standard patient starts a consult | Receives position 23, placed at the end of the queue |

**Result**: ✅ PASS

---

## 4. Module M02 — Teleconsultation

### TC-M02-001 — Conduct a video consult and digitally sign the consultation note

| Priority | P1 · Type FUNC · 👤 (requires WebRTC media + e-signature) |
|---|---|
| Traceability | BR-M02-01 → FR-M02-001 → BIO-201 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Log in as Doctor, open a patient from the consult queue | Consult workspace loads fully in ≤ 2 seconds |
| 2 | Check the alert banner at the top | Shows allergy `Amoxicillin — Anaphylaxis (12/03/2025)` in red, chronic condition `E11.9 Type 2 diabetes mellitus` |
| 3 | Check the history area | Shows the last 5 consults, including one from another provider |
| 4 | Start the video consult (WebRTC) and enter chief complaint, history, assessment | Content accepted, no unreasonable character limit |
| 5 | Enter weight `70`, height `170` | BMI field auto-shows `24.2`, label `Normal` |
| 6 | Enter blood pressure `190/110` | Field turns red, warning "Grade 3 hypertension — consider management" |
| 7 | Wait 30 seconds without any action | Small note "Draft saved at HH:mm" appears |
| 8 | Click "End consultation" before entering a primary diagnosis | Blocked, message "Please select a primary ICD-10 diagnosis", page auto-scrolls to the diagnosis field |
| 9 | Select primary diagnosis `J18.9`, secondary diagnosis `E11.9` | Values accepted |
| 10 | Click "Sign & complete", authenticate with e-signature (Keycloak QES) | Note status changes to `LOCKED`. Signature info shown: signer, certificate serial, signing time |
| 11 | Try to edit the note content directly | All fields become read-only, only an "Addendum/Amend" button remains |
| 12 | Verify the signature with an independent tool | Signature valid, not tampered after signing |

**Result**: ✅ PASS

---

### TC-M02-008 — Editing a signed consultation note creates a new version

| Priority | P1 · Type FUNC · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Open a note in `LOCKED` status (version 1) | |
| 2 | Click "Addendum/Amend" | Modal requires an amendment reason |
| 3 | Enter a 10-character reason "Fix typo" | Blocked: "Amendment reason must be at least 20 characters" |
| 4 | Enter a long-enough reason "Adding lab results received later once HbA1c came back" | Accepted, form opens in edit mode |
| 5 | Edit the content and re-sign | Creates a record with `version = 2`. The `version = 1` record **remains intact** in the DB |
| 6 | Open the "Version history" tab | Shows 2 versions with a diff/compare feature, recording editor, time, and reason |
| 7 | Query the DB record count | `SELECT COUNT(*) FROM clinical.clinical_note WHERE encounter_id='...'` returns `2` |

**Result**: ✅ PASS

---

### TC-M02-021 — ICD-10 search with fuzzy/partial matching

| Priority | P2 · Type FUNC · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Type `pneumonia` in the diagnosis field | Within ≤ 300ms suggestions appear, including `J18.9 — Pneumonia, unspecified` |
| 2 | Clear, type `pneumona` (typo) | Results are **the same/relevant** as step 1 (fuzzy match) |
| 3 | Type `J18` | Shows all codes starting with J18 |
| 4 | Type `diabetes` (this doctor used E11.9 45 times in the last 90 days) | `E11.9` appears in the **first** position (frequency ranking) |
| 5 | Type `abcxyz` | Shows "No matching ICD-10 code found" + a "Browse by chapter" button |
| 6 | Measure API response time 20 times | P95 ≤ 300ms |

**Result**: ✅ PASS

---

## 5. Module M03 — Electronic Health Records (EHR)

### TC-M03-018 — Critical lab-value alert

| Priority | P1 · Type INT/E2E · 👤 + 🤖 |
|---|---|
| Traceability | BR-M03-05 → FR-M03-002 → BIO-305 |
| Precondition | Critical potassium threshold: `< 2.5` or `> 6.5 mmol/L`. Ordering doctor DOC0142 has a valid contact number |

| Step | Action | Expected result |
|---|---|---|
| 1 | Doctor creates an electrolyte-panel lab referral to a partner lab | HL7/FHIR order message is sent, ACK received in ≤ 30 seconds |
| 2 | Mock lab sends result with `OBX\|3\|NM\|K^Potassium\|\|7.2\|mmol/L\|3.5-5.1\|HH` | Result written to the EHR in ≤ 10 seconds |
| 3 | Check display in the EHR | Value `7.2` in red, flag `HH`, label "CRITICAL" |
| 4 | Check WhatsApp/SMS sent to the doctor | Message received in ≤ 5 minutes, content contains no patient name (only patient code, analyte, value) — PDPA-safe |
| 5 | Doctor logs in | Mandatory modal appears, cannot be closed with Esc or by clicking outside |
| 6 | Doctor clicks "Read & acknowledge" | Acknowledgement time written to the DB with userId |
| 7 | **Escalation scenario**: a new critical result is not acknowledged within 15 minutes | After 15 minutes, WhatsApp/SMS escalates to the on-call Medical Lead |
| 8 | Check the Grafana dashboard | Metric `critical_value_unacknowledged` rises, a P1 alert appears in PagerDuty |
| 9 | Check the audit log | Records `CRITICAL_VALUE_DETECTED` and `CRITICAL_VALUE_ACKNOWLEDGED` exist |

**Result**: ✅ PASS

---

### TC-M03-032 — Inbound lab message with no matching order

| Priority | P1 · Type NEG/INT · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Send an ORU^R01 with `Placer Order Number = BIO-ORD-9999999` (nonexistent) | |
| 2 | Check handling | The message is **not** written to any patient's EHR |
| 3 | Check the manual-processing queue | The message appears in the "Needs manual handling" list with reason "No matching order found" |
| 4 | Check notification | The lab-integration lead receives an in-app notification |
| 5 | Check table `hl7_message_log` | The message is stored verbatim |

**Result**: ✅ PASS

---

### TC-M03-045 — EHR document upload, storage and viewing

| Priority | P1 · Type INT · 👤 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Upload a health-record document set (300 files/pages) via the EHR document service | Upload success response returned |
| 2 | Check S3 | Files exist at `s3://fev3r-ehr-uat/{patientId}/{recordId}/{fileId}`, all 300 present |
| 3 | Check the metadata table in Aurora | Record, document and file entries exist with the correct counts |
| 4 | Check encryption | S3 objects have `ServerSideEncryption = aws:kms`, KMS key = `fev3r-ehr-key` |
| 5 | Doctor opens the document viewer from the EHR | Documents render fully in ≤ 8 seconds on a 100Mbps connection |
| 6 | Try viewer tools: zoom, page navigation, download (watermarked) | Work correctly |
| 7 | Check the audit log | An `EHR_DOCUMENT_VIEWED` record exists with userId, recordId, timestamp |
| 8 | Try to access a file URL directly without a token | HTTP 403, file not downloadable |

**Result**: ✅ PASS

---

## 6. Module M04 — E-Prescription & Pharmacy

### TC-M04-020 — Block prescribing a contraindicated drug due to allergy

| Priority | P1 · Type NEG · 🤖 |
|---|---|
| Traceability | BR-M04-02 → FR-M02-003 → BIO-205 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Patient has a recorded allergy to the active ingredient `Amoxicillin`, severity `Anaphylaxis` | |
| 2 | Doctor adds `Augmentin 625mg` (Amoxicillin + Clavulanic acid) to the prescription | Red dialog: "⚠ CONTRAINDICATED — Patient is allergic to Amoxicillin (anaphylaxis, recorded 12/03/2025)" |
| 3 | Check the "Save prescription" button | Disabled |
| 4 | Check the alternative suggestion | System suggests `Cefuroxime 500mg` with availability from the approved medicine catalog |
| 5 | Try prescribing `Panadol` for a patient allergic to `Paracetamol` | Also warned (detection is by active ingredient, not brand name) |
| 6 | Try `Efferalgan` and `Hapacol` next | Both are warned |
| 7 | Choose "Deliberate override" | Requires a clinical reason + e-signature confirmation |
| 8 | Enter the reason, sign, and save the prescription | Prescription saved. Audit log creates an `ALLERGY_OVERRIDE` record |
| 9 | Check the weekly clinical pharmacy review report | The override entry appears in the list |
| 10 | Call the API directly bypassing the UI: `POST /v1/prescriptions` with a contraindicated drug and no override field | HTTP 422 `ALLERGY_CONTRAINDICATION` — **the backend blocks it too, not just the UI** |

**Result**: ✅ PASS

---

### TC-M04-034 — FEFO fulfilment and Poisons Act supply-limit enforcement

| Priority | P1 · Type FUNC · 🤖 |
|---|---|

**Test data preparation**: drug `Cefixime 200mg` has 3 batches

| Batch | Expiry | Stock |
|---|---|---|
| LOT-A | 30/06/2027 | 20 capsules |
| LOT-B | 31/12/2027 | 500 capsules |
| LOT-C | 30/06/2028 | 800 capsules |

| Step | Action | Expected result |
|---|---|---|
| 1 | Fulfil 15 capsules | All picked from LOT-A (nearest expiry). LOT-A has 5 left |
| 2 | Fulfil 30 capsules | 5 from LOT-A (batch depleted) + 25 from LOT-B. LOT-A = 0, LOT-B = 475 |
| 3 | E-prescribe a short-term course; system selects the batch | Skips batches with < 60 days shelf life remaining, selects LOT-B or LOT-C |
| 4 | Try to e-prescribe a quantity exceeding the Poisons Act short-term/acute supply limit | HTTP 422 `POISONS_ACT_LIMIT_EXCEEDED`, prescription blocked |
| 5 | Set the system clock to 01/07/2027 (time-travel test) | LOT-A automatically transitions to `EXPIRED`, can no longer be dispensed |
| 6 | Try to fulfil from the expired LOT-A | HTTP 422, message "Batch has expired" |
| 7 | Check expiry warning | For LOT-B (90 days left as of 02/10/2027), the system alerts the fulfilment stock controller |
| 8 | Check cost accounting | Each issue emits a `StockIssued` event with `unitCost` (USD) at weighted average |

**Result**: ✅ PASS

---

## 7. Module M05 — Medication Delivery & Fulfilment

### TC-M05-001 — Create a medication-delivery order and compute zone, SLA and fee (standard flow)

| Priority | P1 · Type FUNC · 🤖 |
|---|---|
| Traceability | BR-M05-01 → FR-M05-001 → BIO-501 |

**Input data**

| Item | Value |
|---|---|
| Prescription | RX with 3 approved medicines |
| Delivery address | Bangsar, Kuala Lumpur (Klang Valley) |
| Subscription plan | Premium (RM24/month) |
| Order weight | 0.4 kg |

| Step | Action | Expected result |
|---|---|---|
| 1 | Open the delivery-order screen for a completed e-prescription | Order lines show all 3 medicines |
| 2 | Check delivery-zone determination | `Klang Valley — same-day eligible` |
| 3 | Check the delivery fee for a Premium subscriber | `RM 0.00` (free nationwide delivery included in the plan) |
| 4 | Check the promised SLA | `Same-day` (Klang Valley); otherwise ≤ 24h nationwide |
| 5 | Check courier assignment | Assigned to the logistics partner, cold-chain not required |
| 6 | Confirm the order | Order status `CREATED`, tracking number generated |
| 7 | Cross-check against an independently computed answer | Every figure matches |
| 8 | Try to edit the delivery fee directly | Field is read-only, message "Fee determined by plan/policy" |
| 9 | Measure computation time for a 50-line order | ≤ 1.5 seconds |

**Result**: ✅ PASS

---

### TC-M05-014 — Apply delivery SLA by order-placed time and cut-off window

| Priority | P1 · Type BND · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Config: same-day cut-off `15:00`; orders after the cut-off are promised next-day | |
| 2 | Create a Klang Valley order placed at `14:30` | Promised delivery = `same-day` |
| 3 | Create a Klang Valley order placed at `16:00` | Promised delivery = `next-day` |
| 4 | Check the `promisedDate` field on the order | Reflects the cut-off logic |
| 5 | Create an order on a Sunday / public holiday | Promised delivery = next working day |

**Result**: ✅ PASS

---

### TC-M05-022 — Failed-delivery attempts and return-to-pharmacy boundary

| Priority | P1 · Type BND · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Order is out for delivery; courier attempt 1 fails (recipient unavailable) | Status `ATTEMPT_FAILED` (1/3), rescheduled next day, WhatsApp notification to patient |
| 2 | Attempt 2 fails | Status `ATTEMPT_FAILED` (2/3), notification sent |
| 3 | Attempt 3 fails | Order `RETURNED_TO_PHARMACY`, medicines restocked, patient notified, a support task is created |
| 4 | Observe whether further attempts occur | No further automatic attempts after the 3rd failure |
| 5 | Check the order status history / audit log | Full status trail recorded with timestamps |

**Result**: ✅ PASS

---

### TC-M05-047 — Pre-dispatch validation detects order errors

| Priority | P1 · Type FUNC · 🤖 |
|---|---|
| Traceability | BR-M05-05 → FR-M05-002 → BIO-513 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Load dataset DS-06 (1,250 delivery orders, of which 38 are intentionally seeded with errors) | |
| 2 | Run "Pre-dispatch validation" | Result: Valid `1,198`, Critical errors `38`, Warnings `14` |
| 3 | Check an order missing a delivery address | Error `RULE_ADDRESS_MISSING`, `blocking = true`, points to field `ORDER.DELIVERY_ADDR` |
| 4 | Check an order with delivery date before order date | Error `RULE_DATE_SEQUENCE` |
| 5 | Check an order with a controlled medicine exceeding the Poisons Act quantity | Error `RULE_DRUG_QUANTITY_EXCEED` |
| 6 | Check a cold-chain item assigned to a non-cold-chain courier | A **warning** (non-blocking) `RULE_COLDCHAIN_HANDLING` |
| 7 | Click an error row | Opens the corresponding order for correction |
| 8 | Click "Export dispatch manifest" | Only the `1,198` valid orders are included in the manifest. The `38` errored orders are held in the pending list |
| 9 | Check that all 42 rules are installed | Run the per-rule test suite, all pass |

**Result**: ✅ PASS

---

### TC-M05-055 — Generate the monthly fulfilment settlement batch and digitally sign

| Priority | P1 · Type FUNC/PERF · 👤 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Select period `2027-01`, fulfilment centre `FC-KL-001`, click "Generate settlement batch" | Background job starts, progress bar displayed |
| 2 | Wait for the job to complete with 60,000 orders | Completes in ≤ 30 minutes (measured: 22 minutes 14 seconds) |
| 3 | Check the generated file set | Complete set of courier manifests and settlement files with the correct structure |
| 4 | Check the digital signature | Files signed with the organisation's certificate, verifies valid with an independent tool |
| 5 | Validate the files against the courier partner's official schema | No schema errors |
| 6 | Submit the files to the courier partner's sandbox environment | Accepted, no format errors |
| 7 | Check storage | Files and metadata stored on S3 with Object Lock, immutable/undeletable |
| 8 | Check system load while the job runs | Normal user latency degrades no more than 20% |

**Result**: ✅ PASS

---

## 8. Module M08 — Subscription, Billing & Payments

### TC-M08-001 — Auto-generate a journal entry on subscription payment capture

| Priority | P1 · Type INT/E2E · 🤖 |
|---|---|
| Traceability | BR-M08-01 → FR-M08-001 → BIO-801 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Member purchases the Premium plan `RM24/month` via the payment gateway (Stripe/FPX); payment captured for invoice `FEV-INV-2027-0067890` | Payment recorded successfully |
| 2 | Wait up to 30 seconds | Journal entry `JE-2027-xxxxxxx` is generated automatically |
| 3 | Check the journal lines | Dr Bank (gateway clearing) 1111 `RM 24.00` · Cr Deferred subscription revenue 3387 `RM 22.22` · Cr SST output tax 3331 `RM 1.78` |
| 4 | Check the balance | Total Dr `RM 24.00` = Total Cr `RM 24.00`, flag `balanced = true` |
| 5 | Check the traceability fields | `sourceEventId` and `sourceDocument` point correctly back to the source invoice |
| 6 | Click "Source document" | Opens the correct invoice detail with the plan/line items |
| 7 | Try to edit the amount on the journal entry | Fields are read-only, only a "Create adjusting entry" button |
| 8 | Check `costCenter` | Correct cost centre for the B2C subscription business unit |
| 9 | Reconcile one month of sample data against the Chief Accountant's answer key (DS-07) | 100% match, variance = RM 0 |

**Result**: ✅ PASS

---

### TC-M08-009 — Block an unbalanced journal entry

| Priority | P1 · Type NEG · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Deliberately alter the posting-config table to produce an entry off by `RM 1.00` | |
| 2 | Trigger the payment-capture event | The entry-generating transaction is **rolled back**; no record is written to `journal_entry` |
| 3 | Check the application log | An `ERROR`-level log with a clear "out of balance" message |
| 4 | Check the Chief Accountant's email | Alert received in ≤ 5 minutes |
| 5 | Check Slack `#fev3r-alerts` | A notification exists |
| 6 | Check the Kafka event | The event is routed to `bio.dlq.finance` for manual handling |
| 7 | Check the original payment data | **Unaffected** — the payment is still recorded as captured |

**Result**: ✅ PASS

---

### TC-M08-018 — Close the accounting period

| Priority | P1 · Type FUNC · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Log in as an Accountant, try to close period `2027-01` | HTTP 403 — only the Chief Accountant has this permission |
| 2 | Log in as Chief Accountant, try to close while 3 vouchers are still in draft | Blocked: "3 vouchers are incomplete, cannot close the period" with the list |
| 3 | Complete the vouchers, close the period | Period status changes to `CLOSED` |
| 4 | Try to create a new voucher with posting date `25/01/2027` | Automatically moved to period `2027-02` with note "Adjustment for period 2027-01 — period closed" |
| 5 | Try to edit a voucher in the closed period | HTTP 409 `PERIOD_CLOSED` |
| 6 | Chief Accountant tries to reopen the period | Requires CFO approval + a reason |
| 7 | Complete the reopening | Automated alert email sent to the executive team; audit log records `PERIOD_REOPENED` |

**Result**: ✅ PASS

---

## 9. Module M10 — Employer Health Analytics Dashboard

### TC-M10-031 — Data-lineage trace and consent-withdrawal exclusion

| Priority | P1 · Type FUNC/PERF · 🤖 |
|---|---|
| Traceability | BR-M10-04 → FR-M10-001 → BIO-1009 |

| Step | Action | Expected result |
|---|---|---|
| 1 | Prepare corporate account `CORP-ACME` with an employee who has 10,000 utilisation events in history | |
| 2 | Run a data-lineage trace for the employee | Result returns in ≤ 5 seconds (measured: 1.84 seconds) |
| 3 | Check the source attributes | Correct enrolment record, consent record, department, enrolment date, plan |
| 4 | Check aggregate allocation | Correct counts across each dashboard dimension |
| 5 | Check the list of reports/aggregates including this employee | `421` report snapshots with date, metric and owner |
| 6 | Trigger consent withdrawal / offboarding with reference `DSR-1234/2027` | Employee data status `EXCLUDED`, `1,620` aggregated data points locked/queued for recompute |
| 7 | Check generated tasks | `421` recompute tasks created, assigned to the analytics pipeline |
| 8 | Analyst generates a new employer report | The withdrawn employee's data is excluded (consent respected) |
| 9 | Try to export the excluded employee's raw data via the API | HTTP 422, message "Data subject has withdrawn consent" |
| 10 | Check the audit log | A `DATA_SUBJECT_EXCLUDED` record exists with the DSR reference and operator |

**Result**: ✅ PASS

---

## 10. Security test cases

### TC-SEC-004 — Broken Object Level Authorization (IDOR)

| Priority | P1 · Type SEC · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Log in as a Doctor, scope = own care relationships / assigned consults | |
| 2 | Obtain a valid token, call `GET /v1/patients/{pid}` for a patient with no care relationship (assigned to another provider) | HTTP 403 `OUT_OF_SCOPE` |
| 3 | Check the response body | Does **not** reveal whether the patient exists, no PHI fields leaked |
| 4 | Try the same on `/v1/consultations/{id}`, `/v1/health-records/{id}`, `/v1/lab-results/{id}`, `/v1/prescriptions/{id}` | All return 403 |
| 5 | Try sequential numeric IDs (enumeration) from 1 to 100 | All 403 or 404, no leakage |
| 6 | Check the audit log | Each attempt creates an `ACCESS_DENIED` record with userId, denied resource, IP |
| 7 | Check alerting | After 10 `ACCESS_DENIED` in 5 minutes from one user, the system sends a security alert |

**Result**: ✅ PASS

---

### TC-SEC-011 — Mass assignment — privilege escalation via request body

| Priority | P1 · Type SEC · 🤖 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Log in as a Patient | |
| 2 | Call `PATCH /v1/users/me` with body `{"roles": ["SYSTEM_ADMIN"], "scopeCorporates": ["*"]}` | These fields are ignored (HTTP 200 with no change) or HTTP 422 |
| 3 | Log out, log back in, check the JWT | `roles` is still `["PATIENT"]` |
| 4 | Try `POST /v1/patients` with a field `"pid": "FEV-P000000001A"` (self-assigning a PID) | PID is system-generated, the client-supplied value is ignored |
| 5 | Try `POST /v1/invoices` with `"status": "PAID"` | Field ignored, invoice created in `UNPAID` status |

**Result**: ✅ PASS

---

### TC-SEC-023 — Verify field-level encryption in the database

| Priority | P1 · Type SEC · 👤 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Connect directly to Aurora with a DBA account | |
| 2 | `SELECT national_id, contact_number FROM patient.patient LIMIT 10` | Values returned as ciphertext, not readable |
| 3 | `SELECT * FROM clinical.lab_result WHERE analyte LIKE '%HIV%'` | The `value` field is encrypted |
| 4 | Check whether the DBA account can call KMS decrypt | The DBA IAM policy does **not** include `kms:Decrypt` on key `fev3r-phi-key` |
| 5 | Access via the API using an account with valid permissions | Values are decrypted correctly |
| 6 | Check CloudTrail | Every KMS decrypt call is logged |

**Result**: ✅ PASS

---

## 11. End-to-end (E2E) test cases

### TC-E2E-001 — Full journey: Onboarding → Consult → Labs/EHR → E-prescription → Fulfilment → Delivery → Payment → Journal → Analytics

| Priority | P1 · Type E2E · 🤖 (Playwright) |
|---|---|
| Run duration | ~4 minutes 30 seconds |

| Step | Role | Action | Expected result |
|---|---|---|---|
| 1 | Patient | Onboard via MyKad eKYC and subscribe to Premium (7-day free trial) | Account created, identity verified, plan active |
| 2 | Doctor | Open patient from consult queue, record consult note, diagnose `J18.9` | Consult note draft saved successfully |
| 3 | Doctor | Order `Full Blood Count` + `CRP` (partner-lab referral) | HL7/FHIR order sent, order reference generated |
| 4 | Mock Lab | Return result ORU^R01 (abnormal, not critical) | Result written to the EHR, flagged `H`, doctor notified |
| 5 | Patient | Upload a prior supporting document to the EHR | Document stored on S3, viewable in the viewer |
| 6 | Doctor | Review results, e-prescribe `Cefuroxime 500mg` × 7 days | Allergy check passes, stock check passes, prescription created |
| 7 | Doctor | E-sign the consultation note and prescription | Note `LOCKED`, prescription issued (Poisons Act check passes) |
| 8 | Pharmacy | Fulfil the prescription | Picked by FEFO from the nearest-expiry batch |
| 9 | System | Create the delivery order | Klang Valley same-day, tracking number generated |
| 10 | System | WhatsApp delivery notification to patient | Notification delivered with tracking link |
| 11 | Billing | Capture the subscription payment via FPX/Stripe | Webhook received, payment confirmed |
| 12 | System | *(background, ≤ 60 seconds)* | E-invoice issued |
| 13 | System | *(background)* | Journal entry generated, balanced, traced back to the invoice |
| 14 | System | *(background)* | Fulfilment stock decremented correctly, COGS entry posted |
| 15 | System | *(background)* | Analytics/employer dashboard updated within ≤ 5 minutes |
| 16 | Analytics | Run pre-dispatch validation for the delivery order | Order passes all 42 rules |
| 17 | Patient | Open the app, view results, prescription and delivery tracking | All displayed correctly, result reviewed by the doctor |
| 18 | QA | Check the end-to-end audit log | 23 audit records present, no step missing |

**Result**: ✅ PASS

---

### TC-E2E-005 — Degraded flow: several external services fail simultaneously

| Priority | P1 · Type E2E/NEG · 👤 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Disable the eKYC provider mock, the payment gateway mock, and the pharmacy-partner mock | |
| 2 | Run the full care journey from onboarding to delivery | **The care journey completes** — not blocked at any step |
| 3 | Check onboarding | Flag `IDENTITY_PENDING`, onboarding still proceeds |
| 4 | Check payment | Subscription activation deferred; patient placed on trial/grace access, consult not blocked; retry queued |
| 5 | Check the prescription | Prescription still created; queued to push to the pharmacy partner when it recovers |
| 6 | Check Slack `#fev3r-alerts` | 3 corresponding P2 alerts |
| 7 | Re-enable all external services | |
| 8 | Wait for the retry jobs to run | Identity verified, payment reconciled/captured, prescription pushed successfully, no data lost |
| 9 | Check final consistency | All data matches the state achieved under normal service operation |

**Result**: ✅ PASS

---

## 12. Performance test cases

### TC-PERF-002 — Morning peak load (PT-02)

| Priority | P1 · Type PERF · 🤖 (k6) |
|---|---|

| Parameter | Value |
|---|---|
| Virtual users | 3,000 CCU, 15-minute ramp-up |
| Duration | 2 hours |
| Behaviour mix | Per section 9.2 of the Test Plan |
| Environment | PERF (production-equivalent config) |
| Data | DS-10 (2.1 million consultations) |

**Pass criteria and measured results (run 09/01/2027)**

| Metric | Threshold | Measured | Result |
|---|---|---|---|
| P95 latency across all APIs | ≤ 500ms | 412ms | ✅ |
| P99 latency | ≤ 1,200ms | 987ms | ✅ |
| Error rate | ≤ 0.1% | 0.04% | ✅ |
| Throughput | ≥ 800 req/s | 1,140 req/s | ✅ |
| Consult screen — load time | ≤ 2s | 1.68s | ✅ |
| Patient search | ≤ 1s | 640ms | ✅ |
| Delivery-order computation (50 lines) | ≤ 1.5s | 1.12s | ✅ |
| Aurora max CPU | ≤ 80% | 71% | ✅ |
| Auto-scaled pod count | — | 24 → 41 pods | ✅ |
| Max Kafka consumer lag | ≤ 10,000 | 3,240 | ✅ |
| Pod memory after 2 hours | No linear growth | Stable | ✅ |

**Bottlenecks found and resolved**
| # | Issue | Resolution |
|---|---|---|
| 1 | Connection pool to the eKYC/identity provider exhausted at minute 22 | Increased pool 20 → 80, added a circuit breaker (BIO-B0148) |
| 2 | Cross-provider consult-history query did a full table scan | Added index `(patient_id, consult_date DESC)`, time dropped from 4.2s → 180ms |
| 3 | ICD-10 cache missed frequently due to too-short TTL | Increased TTL from 5 minutes to 24 hours, added cache warm-up on startup |

**Result**: ✅ PASS

---

## 13. Data migration test cases

### TC-MIG-001 — Patient record migration reconciliation

| Priority | P1 · Type MIG · 🤖 + 👤 |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Count source records: `SELECT COUNT(*) FROM fev3r_v1.member` | `198,442` |
| 2 | Run the migration ETL | Job completes with no errors |
| 3 | Count target records: `SELECT COUNT(*) FROM patient.patient` | `198,442` — 100% match |
| 4 | Reconcile excluded records (if any) | Exclusion list has clear reasons, approved by the BA |
| 5 | Compare MD5 checksums of key fields | Match ≥ 99.95% (measured: 99.98%) |
| 6 | Check duplicate-IC patients in the source (dirty data) | `1,247` cases merged per the approved rules, with a detailed report |
| 7 | Check patients with no IC (records before 2016 / passport-only) | Migrated with `national_id = NULL`, no error |
| 8 | Check character encoding | Select 500 records with non-ASCII names (Malay/Mandarin/Tamil), all display correctly |
| 9 | BA manually checks a 5% random sample (~9,900 records) | 100% correct |
| 10 | Check 30 patients with complex histories | The full consult timeline is continuous and in the correct order |

**Result**: ✅ PASS

---

### TC-MIG-014 — Accounting balance migration reconciliation

| Priority | P1 · Type MIG · 👤 (Chief Accountant participates) |
|---|---|

| Step | Action | Expected result |
|---|---|---|
| 1 | Extract the trial balance from the legacy accounting system (Xero) for all business units as at `31/12/2026` | |
| 2 | Run the opening-balance migration into BIO | |
| 3 | Run the trial balance in BIO as at `01/01/2027` | Total assets and total equity + liabilities match Xero **to the cent** |
| 4 | Reconcile each level-1 account balance | Variance = `0` |
| 5 | Reconcile each detailed (level 2, 3) account balance | Variance = `0` |
| 6 | Reconcile subscription/insurer receivables per partner | Match |
| 7 | Reconcile supplier payables per vendor | Match |
| 8 | Check unbalanced entries in the legacy system | `23` off-balance entries placed on a separate handling list, Chief Accountant approves the treatment |
| 9 | Chief Accountant signs the reconciliation record | Signature present |

**Result**: ✅ PASS

---

## 14. Execution result record template (Zephyr)

| Field | Value |
|---|---|
| Test Cycle | `BIO R1 — SIT Cycle 3` |
| Test Case | `TC-M05-001` |
| Build version | `fev3r-delivery-svc:1.0.0-rc4` (commit `a3f5c9d`) |
| Environment | UAT |
| Executed by | QA Engineer (Manual) |
| Execution date | 18/01/2027 14:20 |
| Result | ✅ Pass |
| Duration | 8 minutes |
| Evidence | Delivery-order screenshot, reconciliation Excel export, request/response log |
| Linked defect | — |
| Notes | Cross-checked against the Finance analyst's worksheet, fully matched |

---

## 15. Requirement ↔ test case traceability matrix (excerpt)

| BRD | SRS | User Story | Test Cases | Count | Coverage |
|---|---|---|---|---|---|
| BR-M01-01 | FR-M01-001 | BIO-101 | TC-M01-001 → 006 | 6 | 100% |
| BR-M01-02 | FR-M01-002 | BIO-104 | TC-M01-012 → 018 | 7 | 100% |
| BR-M01-03 | FR-M01-003 | BIO-102 | TC-M01-002, 003, 007 → 011 | 7 | 100% |
| BR-M02-01 | FR-M02-001 | BIO-201 | TC-M02-001 → 015 | 15 | 100% |
| BR-M02-05 | FR-M02-003 | BIO-205 | TC-M04-020 → 027 | 8 | 100% |
| BR-M03-01 | FR-M03-001 | BIO-303 | TC-M03-004 → 011 | 8 | 100% |
| BR-M03-05 | FR-M03-002 | BIO-305 | TC-M03-018 → 025 | 8 | 100% |
| BR-M04-04 | FR-M04-002 | BIO-402 | TC-M04-034 → 040 | 7 | 100% |
| BR-M05-01 | FR-M05-001 | BIO-501 | TC-M05-001 → 022 | 22 | 100% |
| BR-M05-04 | FR-M05-002 | BIO-512 | TC-M05-045 → 060 | 16 | 100% |
| BR-M05-05 | FR-M05-002 | BIO-513 | TC-M05-047 → 052 | 6 | 100% |
| BR-M08-01 | FR-M08-001 | BIO-801 | TC-M08-001 → 022 | 22 | 100% |
| BR-M08-07 | FR-M08-002 | BIO-803 | TC-M08-018 → 024 | 7 | 100% |
| BR-M10-04 | FR-M10-001 | BIO-1009 | TC-M10-030 → 036 | 7 | 100% |

**Overall Must-Have requirement coverage**: 100% (218/218 requirements have at least one P1 test case)
