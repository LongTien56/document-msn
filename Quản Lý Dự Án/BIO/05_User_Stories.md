# USER STORIES — PROJECT BIO

| Item | Content |
|---|---|
| Document ID | BIO-US-001 |
| Version | v1.3 |
| Last updated | 24/10/2026 |
| Management tool | Jira Cloud — Project `BIO` |
| Acceptance Criteria format | Gherkin (Given / When / Then) |

---

## 1. Epic Structure in Jira

| Epic Key | Epic Name | Module | Story Points | Release |
|---|---|---|---|---|
| BIO-E00 | Platform, Authentication & Authorization | Platform | 89 | R1 |
| BIO-E01 | Patient Onboarding & Identity | M01 | 76 | R1 |
| BIO-E02 | Teleconsultation | M02 | 121 | R1 |
| BIO-E03 | Electronic Health Records (EHR) | M03 | 134 | R1 |
| BIO-E04 | E-Prescription & Pharmacy | M04 | 97 | R1 |
| BIO-E05 | Medication Delivery & Fulfilment | M05 | 144 | R1 |
| BIO-E06 | Doctor / Provider Console | M06 | 89 | R3 |
| BIO-E07 | Patient App & Web Portal | M07 | 110 | R3 |
| BIO-E08 | Subscription, Billing & Payments | M08 | 128 | R2 |
| BIO-E09 | Corporate / Employer Management | M09 | 63 | R2 |
| BIO-E10 | Employer Health Analytics Dashboard | M10 | 81 | R2 |
| BIO-E11 | CRM, Engagement & Notifications | M11 | 92 | R2 |
| BIO-E12 | Analytics, BI & Data Platform | M12 | 71 | R3 |
| BIO-E13 | External Integrations | Integration | 105 | R1–R3 |
| BIO-E14 | Data Migration | Migration | 55 | R1–R3 |
| **Total** | | | **1,455 SP** | |

*Expected average velocity: 105 SP/sprint from Sprint 5 onward.*

---

## 2. Epic BIO-E00 — Platform, Authentication & Authorization

### BIO-001 — System login
> **As** a healthcare provider / FEV3R staff member
> **I want** to log in with my company account
> **So that** I can access the functions appropriate to my role

**Story Points**: 5 | **Sprint**: 4 | **Priority**: Highest | **Traceability**: NFR-S-01

**Acceptance Criteria**
```gherkin
Scenario 1: Successful login
  Given I am on the login page
  And the account "dr.tanwl" is in the Active state
  When I enter the correct username and password
  And I click the "Log in" button
  Then I am redirected to the home page corresponding to the Doctor role
  And my name and operating context are displayed in the top-right corner
  And an access token valid for 15 minutes is issued

Scenario 2: Wrong password
  Given I am on the login page
  When I enter an incorrect password
  Then the system displays "Incorrect username or password"
  And it does not reveal whether the username exists
  And the failed-attempt counter increases by 1

Scenario 3: Temporary account lockout
  Given I have entered a wrong password 4 times within 15 minutes
  When I enter a wrong password for the 5th time
  Then the account is locked for 30 minutes
  And the system displays "Account locked. Please try again in 30 minutes or contact your administrator"
  And a warning email is sent to the registered address

Scenario 4: MFA for administrator accounts
  Given I am a System Administrator
  When I log in with the correct password
  Then the system requests a 6-digit TOTP code
  And I am granted access only when the code is correct
```

---

### BIO-002 — Role- and scope-based authorization
> **As** a system administrator
> **I want** to assign roles and scope (corporate account / provider panel) to users
> **So that** each person only sees the data within their responsibility

**Story Points**: 13 | **Sprint**: 4 | **Priority**: Highest

**Acceptance Criteria**
```gherkin
Scenario 1: Assign role and scope
  Given I am on the "User Management" screen
  When I select the user "ops.siti" and assign the role "Support Agent"
  And I set the scope to corporate account "Acme Sdn. Bhd." and product line "Care Platform"
  And I click Save
  Then that user can only access patient and account data belonging to the Acme Sdn. Bhd. corporate account

Scenario 2: Block out-of-scope access
  Given I am a Support Agent assigned to the Acme Sdn. Bhd. account
  When I attempt to open the record of a patient enrolled under a different corporate account by typing the URL directly
  Then the system returns a 403 error and displays "You do not have permission to access this record"
  And an audit record of type "ACCESS_DENIED" is created

Scenario 3: Doctor accessing an out-of-scope record in an emergency (Break-the-glass)
  Given I am a doctor and the patient is not on my assigned consultation panel
  When I select "Emergency access" and enter a reason
  Then I am granted access to the record for 4 hours
  And the audit record is flagged "EMERGENCY_ACCESS" and a notification is sent to the Medical Director
```

---

## 3. Epic BIO-E01 — Patient Onboarding & Identity

### BIO-101 — Create a patient profile via MyKad eKYC
> **As** a patient
> **I want** to scan my MyKad to create my profile
> **So that** I reduce data entry time and avoid identity errors

**Story Points**: 8 | **Sprint**: 4 | **Priority**: Highest | **Traceability**: BR-M01-01 → FR-M01-001

**Acceptance Criteria**
```gherkin
Scenario 1: Scan the card and create a new profile
  Given the MyKad NFC reader in the app shows the "Ready" status
  And the patient does not yet have a profile in the system
  When I tap my MyKad against the NFC reader
  Then within 3 seconds the profile creation form is displayed with the following fields pre-filled:
    | Field            | Source     |
    | IC number        | Card chip  |
    | Full name        | Card chip  |
    | Date of birth    | Card chip  |
    | Gender           | Card chip  |
    | Nationality      | Card chip  |
    | Residential address | Card chip |
  And the cursor automatically moves to the "Mobile number" field

Scenario 2: Save the profile and generate a PID
  Given the profile form contains all mandatory information
  When I press "Save" or press Enter
  Then the system generates a PID in the format "BIO-P" + 9 digits + 1 check character
  And it displays the message "Profile BIO-P000123456K created"
  And the PID is added to the patient's digital membership card

Scenario 3: Card cannot be read
  Given the MyKad chip is damaged
  When I tap the card against the reader
  Then after 5 seconds the system displays "Unable to read the card. Please enter your details manually"
  And a manual-entry form opens with empty fields

Scenario 4: Missing mandatory field
  Given the patient is 25 years old
  When I leave the "Mobile number" field empty and press Save
  Then the system displays an error directly beneath the field: "Mobile number is required for users aged 16 and above"
  And the form is not submitted

Scenario 5: Child under 6 years old
  Given I am creating a profile for a patient born in 2022
  When I press Save without entering guardian information
  Then the system requires the guardian's full name and mobile number (family account linkage)
```

**Additional Definition of Done**: Verified against a real MyKad NFC read flow on both iOS and Android using at least 20 different MyKad cards.

---

### BIO-102 — Duplicate patient profile warning
> **As** an onboarding/support agent
> **I want** to be warned when a patient may already have a profile
> **So that** I do not create duplicates that fragment the health record history

**Story Points**: 8 | **Sprint**: 5 | **Priority**: Highest

**Acceptance Criteria**
```gherkin
Scenario 1: Hard block on duplicate IC number
  Given the system already has a profile with IC number "900101-14-5567"
  When I enter the IC number "900101-14-5567" and press Save
  Then the system blocks the creation of a new profile
  And it displays the existing profile with a "Use this profile" button

Scenario 2: Suspected-duplicate warning
  Given the system already has a profile "Ahmad Bin Ismail", born 01/01/1990, mobile 012-3456789
  When I create a profile "Ahmad Ismail", born 01/01/1990, mobile 012-3456789 (without an IC number)
  Then the system displays a "1 suspected duplicate found" panel with a similarity score of 85
  And I have 2 options: "Use existing profile" or "Create new anyway"
  And if I choose "Create new anyway", I must enter a reason before saving

Scenario 3: Duplicate-search performance
  Given the system holds 200,000 patient profiles
  When the system runs the duplicate check
  Then the result is returned within 800ms
```

---

### BIO-104 — Automatic corporate coverage & eligibility check
> **As** an onboarding/support agent
> **I want** the system to automatically verify a patient's coverage when they onboard
> **So that** I immediately know their entitlement and avoid enrolment errors

**Story Points**: 13 | **Sprint**: 5 | **Priority**: Highest | **Traceability**: BR-M01-02 → FR-M01-002

**Acceptance Criteria**
```gherkin
Scenario 1: Valid, in-network employer coverage
  Given the patient's IC is linked to employer "Acme Sdn. Bhd." with an employer-sponsored Premium plan
  When I complete onboarding for the patient
  Then the system displays a green panel with the information:
    | Coverage status | Active until 31/12/2027           |
    | Entitlement     | Premium (fully employer-sponsored) |
    | Sponsor         | Acme Sdn. Bhd. (in-network)        |
  And the response time is no more than 3 seconds

Scenario 2: Not covered by an employer plan
  Given the patient's employer is not an enrolled corporate account
  When I complete onboarding
  Then the system displays a yellow "NOT COVERED" panel
  And it states "No employer plan: patient must self-subscribe (Premium / Value / Access)"

Scenario 3: Expired coverage
  Given the employer coverage expired on 30/06/2026
  When I complete onboarding
  Then the system displays a red "COVERAGE EXPIRED" panel
  And it automatically switches the billing profile to "Self-pay"

Scenario 4: Eligibility service not responding
  Given the corporate eligibility service is experiencing an outage
  When I complete onboarding for the patient
  Then after 10 seconds the system displays "Cannot reach the eligibility service. Recorded — the system will re-check automatically"
  And the profile is flagged "ELIGIBILITY_PENDING"
  And the onboarding flow continues normally
  And the system automatically retries every 30 minutes, for up to 48 hours

Scenario 5: Use of cache
  Given the coverage for IC "900101-14-5567" was checked 2 hours ago
  When I re-onboard or re-check that patient
  Then the system uses the cached result, responding within 200ms
  And displays a small note "Coverage looked up at 08:15 today"
```

---

### BIO-106 — Book a teleconsultation appointment online
> **As** a patient
> **I want** to book a consultation and choose a doctor through the app
> **So that** I do not have to wait long for care

**Story Points**: 13 | **Sprint**: 14 | **Priority**: High

**Acceptance Criteria**
```gherkin
Scenario 1: Successful booking
  Given I am logged in to the FEV3R app
  When I select consultation type "General Practice", channel "Video", and doctor "Dr. Tan Wei Ling"
  And I choose 15/05/2027 in the 09:00–09:15 slot
  And I confirm the booking
  Then the appointment is created with the status "Confirmed"
  And I receive a secure join code for the virtual waiting room
  And I receive a confirmation push notification within 10 seconds

Scenario 2: Slot fully booked
  Given the 09:00–09:15 slot for Dr. Tan Wei Ling already has 3 patients booked
  When I select that slot
  Then the slot is greyed out and cannot be selected
  And the system suggests the 3 nearest available slots

Scenario 3: Automatic appointment reminder
  Given I have an appointment at 09:00 on 15/05/2027
  When the time reaches 09:00 on 14/05/2027
  Then the system sends a push notification and a WhatsApp appointment reminder

Scenario 4: Repeated late cancellations
  Given I have cancelled within 4 hours of the appointment time 3 times in the past 6 months
  When I try to book a new appointment
  Then the system displays "Your account is temporarily unable to book online until 20/07/2027. Please contact support via WhatsApp +6011 1198 2760"

Scenario 5: Join via secure code
  Given I have an appointment at 09:00 and I open the app at 08:40
  When I enter the virtual waiting room with my join code
  Then the system checks me in successfully and assigns a queue position
  And it displays my estimated wait time and the consulting doctor
```

---

## 4. Epic BIO-E02 — Teleconsultation

### BIO-201 — Record a teleconsultation clinical note
> **As** a doctor
> **I want** to record a teleconsultation note using my specialty template
> **So that** I can complete the record quickly while staying legally compliant

**Story Points**: 21 | **Sprint**: 6 | **Priority**: Highest | **Traceability**: BR-M02-01 → FR-M02-001

**Acceptance Criteria**
```gherkin
Scenario 1: Open the consultation screen
  Given patient "BIO-P000123456K" has joined my consultation queue
  When I select the patient from the waiting list
  Then the consultation screen loads fully within 2 seconds, showing:
    - Patient administrative information
    - Summary panel: recorded allergies, chronic conditions, current medications
    - The 5 most recent consultations (date, diagnosis, doctor, channel)
    - Latest lab results within the past 30 days
    - Consultation note form using the General Practice template

Scenario 2: Automatic BMI calculation
  When I enter a weight of 70 kg and a height of 170 cm
  Then the BMI field automatically displays 24.2 with the label "Normal"

Scenario 3: Abnormal-value alert
  When I enter a blood pressure of 190/110 mmHg
  Then that field turns red and displays "Grade 3 hypertension — consider management"

Scenario 4: Mandatory ICD-10 diagnosis
  When I press "End consultation" without selecting a primary diagnosis
  Then the system blocks it and displays "Please select a primary diagnosis with an ICD-10 code"
  And it automatically scrolls to and focuses the diagnosis field

Scenario 5: Automatic draft save
  Given I have entered the history-of-illness section
  When 30 seconds pass
  Then the system auto-saves a draft and displays a small note "Draft saved at 09:32"

Scenario 6: Recover a draft after an interruption
  Given my browser closed unexpectedly during the consultation
  When I log back in and reopen the same patient
  Then the system asks "There is a draft from 09:32. Do you want to restore it?"
  And when I choose "Restore", all previously entered content is recovered

Scenario 7: Digitally sign and lock the note
  Given I have completed the consultation note
  When I press "Sign and finalize" and authenticate with my digital signature credential
  Then the note changes to the "LOCKED" state
  And it can no longer be edited directly
  And the digital signature and timestamp are saved to the record

Scenario 8: Amend a signed note
  Given the note is in the LOCKED state
  When I press "Addendum/Amend"
  Then the system requires an amendment reason (minimum 20 characters)
  And after saving, it creates a version 2 record while retaining version 1
  And the note view has a "Version history" tab for comparison
```

---

### BIO-203 — ICD-10 code search
> **As** a doctor
> **I want** to find ICD-10 codes by typing the disease name in English
> **So that** I do not have to look up a paper code table

**Story Points**: 8 | **Sprint**: 6 | **Priority**: Highest

**Acceptance Criteria**
```gherkin
Scenario 1: Search by full disease name
  When I type "pneumonia" into the diagnosis field
  Then within 300ms a suggestion list appears, including "J18.9 — Pneumonia, unspecified"

Scenario 2: Search by partial term
  When I type "pneu"
  Then the suggestions are consistent with typing the full term

Scenario 3: Search by code
  When I type "J18"
  Then the list shows all codes beginning with J18, with J18.9 first if I use this code frequently

Scenario 4: Prioritization by personal usage
  Given over the past 90 days I have used code "E11.9 — Type 2 diabetes mellitus" 45 times
  When I type "diabetes"
  Then "E11.9" appears in the first position

Scenario 5: No results
  When I type "abcxyz"
  Then the system displays "No matching ICD-10 code found" with a "Browse by disease chapter" button
```

---

### BIO-205 — Allergy alert when prescribing
> **As** a doctor
> **I want** to be warned when I prescribe a medicine the patient has a recorded allergy to
> **So that** I avoid causing an adverse reaction

**Story Points**: 13 | **Sprint**: 8 | **Priority**: Highest | **Traceability**: BR-M02-05 → FR-M02-003

**Acceptance Criteria**
```gherkin
Scenario 1: Critical alert blocks the prescription
  Given the patient has a recorded allergy to the active ingredient "Amoxicillin" with severity "Anaphylaxis"
  When I add "Augmentin 625mg" (which contains Amoxicillin) to the prescription
  Then the system displays a red dialog:
    "⚠ CONTRAINDICATED — Patient is allergic to Amoxicillin (anaphylaxis, recorded 12/03/2025)"
  And the "Save prescription" button is disabled
  And I may only proceed if I choose "Deliberate override" and enter a clinical reason

Scenario 2: Recognition by active ingredient, not brand name
  Given the patient is allergic to the active ingredient "Paracetamol"
  When I prescribe "Panadol" or "Uphamol" or "Champs"
  Then all 3 cases trigger the alert

Scenario 3: Recording the override
  Given I have chosen "Deliberate override" and entered a reason
  When I save the prescription
  Then an audit record of type "ALLERGY_OVERRIDE" is created
  And this record appears in the weekly report sent to Clinical Pharmacy

Scenario 4: Moderate drug-interaction warning
  Given I have prescribed "Warfarin" in the prescription
  When I add "Aspirin"
  Then the system displays a yellow warning "Moderate interaction: increased bleeding risk"
  And I can still save the prescription but must tick the confirmation "Reviewed and accepted"
```

---

## 5. Epic BIO-E03 — Electronic Health Records (EHR)

### BIO-303 — Send a lab order to a partner laboratory via HL7 FHIR
> **As** the system
> **I want** to automatically send lab orders to the partner laboratory via HL7 FHIR
> **So that** lab technicians do not have to re-key orders manually

**Story Points**: 21 | **Sprint**: 7 | **Priority**: Highest | **Traceability**: BR-M03-01 → FR-M03-001

**Acceptance Criteria**
```gherkin
Scenario 1: Order sent successfully
  Given a doctor has just created an order containing "Full Blood Count" and "Fasting Blood Glucose"
  When the order is saved
  Then the system generates an HL7 ORM^O01 message (FHIR R4 ServiceRequest) with 2 OBR segments
  And sends it via MLLP/API to the partner lab at the configured endpoint
  And receives an ACK within 30 seconds
  And prints 1 Code 128 barcode label for the home-collection sample tube

Scenario 2: Partner lab not responding
  Given the partner lab endpoint is offline
  When the system sends the ORM message
  Then the system retries 3 times with intervals of 5s, 15s, 45s
  And if it still fails, the message is placed in a dead-letter queue
  And an alert is shown on the ops screen: "Order BIO-ORD-00123 could not be sent to the lab"
  And a notification is sent to Slack #fev3r-alerts

Scenario 3: Message archival
  When any HL7/FHIR message is sent or received
  Then the verbatim content is stored in the hl7_message_log table
  And retained for at least 10 years
```

---

### BIO-305 — Receive lab results and alert on critical values
> **As** a doctor
> **I want** to receive lab results automatically and be alerted immediately on dangerous values
> **So that** I can act in time for the patient

**Story Points**: 21 | **Sprint**: 7 | **Priority**: Highest

**Acceptance Criteria**
```gherkin
Scenario 1: Receive a normal result
  Given the partner lab sends an ORU^R01 message for order BIO-ORD-00123
  When the system receives and parses the message
  Then the result is written to the patient's EHR within 10 seconds
  And the ordering doctor receives an in-app notification

Scenario 2: Flag an abnormal result
  Given the reference range for Glucose is 3.9–5.6 mmol/L
  When the returned result is 9.8 mmol/L
  Then the value is displayed in orange with an "H" (High) marker

Scenario 3: Critical value
  Given the critical threshold for Potassium is < 2.5 or > 6.5 mmol/L
  When the returned result is 7.2 mmol/L
  Then the system sends an SMS and WhatsApp message to the ordering doctor within 5 minutes
  And creates a modal notification requiring the doctor to acknowledge reading it
  And records the time of the doctor's acknowledgement
  And if no one acknowledges within 15 minutes, it escalates to the Medical Director

Scenario 4: Message does not match an order
  Given the partner lab sends an ORU with a Placer Order Number that does not exist
  When the system processes the message
  Then the message is placed in a "Manual handling required" queue
  And the lead operations agent is notified for reconciliation

Scenario 5: Review results before the patient sees them
  Given a result has been written to the EHR but has not yet been reviewed and released by the ordering doctor
  When the patient opens the app to view results
  Then the app displays "Result pending review" and does not yet show the specific values
```

---

## 6. Epic BIO-E05 — Medication Delivery & Fulfilment

### BIO-501 — Create and track a medication delivery order
> **As** a patient
> **I want** the system to arrange and let me track delivery of my prescribed medicines
> **So that** I receive my treatment reliably without leaving home

**Story Points**: 21 | **Sprint**: 8 | **Priority**: Highest | **Traceability**: BR-M05-01 → FR-M05-001

**Acceptance Criteria**
```gherkin
Scenario 1: Create a delivery order from an e-prescription
  Given my doctor has issued an e-prescription with 3 items
  And my delivery address is confirmed
  When I confirm the delivery order
  Then the system creates the order with the status "Confirmed"
  And it shows "Free nationwide delivery" with no delivery charge
  And it assigns a courier, a tracking number, and an estimated delivery time

Scenario 2: Klang Valley same-day eligibility
  Given my delivery address is within the Klang Valley
  And I confirm the order before the same-day cut-off time
  Then the system offers "Same-day delivery" and sets the SLA to same-day
  And otherwise it sets the SLA to "Within 24 hours"

Scenario 3: Real-time tracking and notifications
  Given my delivery order is being fulfilled
  When the order status changes (Packed → Dispatched → Out for delivery → Delivered)
  Then the tracking screen updates in real time
  And I receive a push and WhatsApp notification at each stage

Scenario 4: Failed delivery and re-attempt
  Given the courier could not complete delivery on the first attempt
  When the courier marks the delivery as failed
  Then the system automatically schedules a re-attempt within 24 hours
  And notifies me to confirm or update my address, and records the SLA exception

Scenario 5: Delivery performance at scale
  Given the system is processing 10,000 active delivery orders
  When I open my order-tracking screen
  Then the current status and ETA are displayed within 1.5 seconds
```

---

### BIO-512 — Generate and validate a courier dispatch batch
> **As** a fulfilment operations agent
> **I want** the system to automatically generate a dispatch batch and flag errors before courier handoff
> **So that** I reduce failed and returned deliveries

**Story Points**: 34 | **Sprint**: 9 | **Priority**: Highest | **Traceability**: BR-M05-04 → FR-M05-002

**Acceptance Criteria**
```gherkin
Scenario 1: Generate a compliant dispatch batch
  Given I select the dispatch cycle for 01/2027 and the fulfilment hub "Kuala Lumpur"
  When I click "Generate dispatch batch"
  Then the system generates the courier manifest and order-label files in the courier-integration format
  And each order is signed with the fulfilment hub's digital certificate
  And the job completes within 30 minutes for 60,000 orders

Scenario 2: Pre-validation detects errors
  Given there are 1,250 orders in the cycle
  When the system runs pre-validation
  Then the results table displays:
    | Valid              | 1,198 |
    | Critical errors    | 38    |
    | Warnings           | 14    |
  And the error list details each order, for example:
    "BIO-ORD-004521: Missing or incomplete delivery address"
    "BIO-ORD-004689: Controlled medicine requires pharmacist verification"
    "BIO-ORD-004712: Cefixim quantity exceeds the 30-day supply limit"
  And I can click each row to open the order and correct it

Scenario 3: Dispatch only valid orders
  When I click "Export batch to courier"
  Then only the 1,198 valid orders are included in the manifest
  And the 38 error orders remain in the pending queue for the next cycle

Scenario 4: Archive the dispatched batch
  When the batch has been exported
  Then a copy of the manifest file and metadata (dispatch time, agent, checksum) is stored in S3 with Object Lock
  And retained for at least 10 years

Scenario 5: Ingest courier confirmations
  Given the courier returns a delivery-confirmation file in which 12 orders were undeliverable
  When I import the response file
  Then the 12 orders are marked "Undeliverable" with the reason code and description
  And the system automatically raises a fulfilment reconciliation entry for the returned stock
```

---

## 7. Epic BIO-E08 — Subscription, Billing & Payments

### BIO-801 — Auto-generate journal entries from subscription transactions
> **As** an accountant
> **I want** journal entries to be generated automatically when a subscription payment is collected
> **So that** I do not re-key documents and the figures always reconcile

**Story Points**: 21 | **Sprint**: 10 | **Priority**: Highest | **Traceability**: BR-M08-01 → FR-M08-001

**Acceptance Criteria**
```gherkin
Scenario 1: Card payment generates a journal entry
  Given a patient has just paid RM240 for an annual Premium subscription by card (healthcare services are SST-exempt, so tax is RM0)
  When the payment transaction completes
  Then within 30 seconds the system generates the journal entry:
    | Dr 1100 — Cash and bank                | 240 |
    | Cr 2400 — Deferred subscription revenue | 240 |
  And the entry carries a source_event_id referencing the payment transaction ID

Scenario 2: Recognize subscription revenue over the term
  Given the annual Premium plan of RM240 is recognized over 12 months
  When the monthly revenue recognition run executes
  Then it generates the entry:
    | Dr 2400 — Deferred subscription revenue | 20 |
    | Cr 4000 — Subscription revenue          | 20 |

Scenario 3: Balance check
  Given a configuration error causes total Debit ≠ total Credit
  When the system attempts to post the entry
  Then the transaction is rolled back
  And an ERROR-level log is written
  And an email alert is sent to the Finance Lead and to Slack #fev3r-alerts

Scenario 4: Auto-generated entries cannot be edited
  When I open an auto-generated journal entry
  Then the account and amount fields are read-only
  And only a "Create adjusting entry" button is available

Scenario 5: Transaction falling into a closed period
  Given period 01/2027 has been closed
  When there is an adjusting transaction with an accounting date of 25/01/2027
  Then the auto-generated entry is moved to period 02/2027
  And it is annotated "Adjustment for period 01/2027 — period already closed"

Scenario 6: Reverse traceability
  Given I am viewing journal entry JE-2027-001234
  When I click the "Source document" link
  Then the system opens the corresponding subscription invoice, including the plan and patient details
```

---

## 8. Epic BIO-E10 — Employer Health Analytics Dashboard

### BIO-1009 — Trace a workforce health cohort and trigger an intervention
> **As** a corporate/HR administrator
> **I want** to trace a workforce health trend down to an aggregated cohort and act on it
> **So that** I can respond quickly to emerging health risks in my workforce

**Story Points**: 13 | **Sprint**: 11 | **Priority**: High | **Traceability**: BR-M10-04 → FR-M10-001

**Acceptance Criteria**
```gherkin
Scenario 1: Drill-down (forward trace)
  Given a rising trend of "elevated hypertension incidence" appears on my Q1 2027 dashboard
  When I drill into this trend
  Then the system displays, all fully aggregated and anonymized (no individual PII):
    - Distribution by department and age band
    - Consultation utilization and follow-up rate
    - Trend over the last 4 quarters
    - Comparison against the platform benchmark
  And the result is returned within 5 seconds over 10,000 employee-consultation records

Scenario 2: Trigger a wellness intervention
  When I click "Launch wellness campaign" for the cohort
  Then the system creates a targeted campaign via CRM & Notifications for the affected employees
  And outreach is delivered on an opt-in basis, with no individual employee identified to the employer

Scenario 3: Privacy suppression for small cohorts
  Given a selected cohort contains fewer than 5 employees
  When I try to view it
  Then the system suppresses the detail and displays "Cohort too small to display (privacy protection under PDPA)"
  And no drill-down to individuals is possible
```

---

## 9. User Stories Summary by Sprint

| Sprint | Stories | Total SP | Focus |
|---|---|---|---|
| S4 | BIO-001, 002, 003, 101, 103 | 47 | Platform auth + core onboarding |
| S5 | BIO-102, 104, 105, 107, 108 | 52 | Complete onboarding, corporate eligibility integration |
| S6 | BIO-201, 202, 203, 204 | 55 | Core teleconsultation |
| S7 | BIO-303, 304, 305, 306, 307 | 89 | EHR & lab integration |
| S8 | BIO-205, 401, 402, 403, 501 | 82 | E-prescription + medication delivery |
| S9 | BIO-502, 503, 512, 513 | 91 | Delivery fulfilment & dispatch batching |
| S10 | BIO-801, 802, 803, 804 | 78 | Subscription billing & accounting |
| S11 | BIO-901, 902, 1001, 1009 | 84 | Corporate management + Employer analytics |
| S12 | BIO-1101, 1102, 1103, 1104 | 92 | CRM, engagement & notifications |
| S13 | BIO-601, 602, 603, 604 | 89 | Doctor / provider console |
| S14 | BIO-106, 701, 702, 1201, 1202 | 96 | Patient app/portal + BI |

## 10. Jira Management Conventions

**Naming convention for Story summaries**
```
[M0x] <Verb> <Object> — <context if needed>
Example: [M01] Create a patient profile via MyKad eKYC
```

**Mandatory labels**
- Module: `m01` … `m12`
- Type: `frontend`, `backend`, `mobile`, `integration`, `infra`, `data-migration`
- Risk: `high-risk` (used for external-integration stories or those with legal/regulatory constraints)

**Bitbucket ↔ Jira linkage**
- Branch: `feature/BIO-201-teleconsult-clinical-note`
- Commit: `BIO-201: feat(clinical) add teleconsultation clinical note form`
- When a PR is opened → Jira automatically transitions to `Code Review`
- When a PR is merged into `develop` → Jira automatically transitions to `Ready for QA`
