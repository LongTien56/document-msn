# USER STORIES — PROJECT BLX

| Item | Content |
|---|---|
| Document ID | BLX-US-001 |
| Version | v1.3 |
| Last updated | 23/10/2026 |
| Management tool | Jira Cloud — Projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO, GitHub branches `PAC2-XXXX`) — `https://blinxsolutions.atlassian.net` |
| Acceptance Criteria format | Gherkin (Given / When / Then) |

> **Test data note**: every NHS Number in this document is in the **999 xxx xxxx** range, which NHS England reserves for synthetic test data. Practice names are fictional. No real patient or practice identifiers appear in this document set.

---

## 1. Epic Structure in Jira

| Epic Key | Epic Name | Module | Story Points | Release |
|---|---|---|---|---|
| BLX-E00 | Platform, Authentication & Authorization | Platform | 84 | R1 |
| BLX-E01 | Digital Front Door & Patient Identity | M01 | 92 | R1 |
| BLX-E02 | Online Consultation & Total Triage | M02 | 118 | R1 |
| BLX-E03 | RocketBar & Quick Forms | M03 | 105 | R1 |
| BLX-E04 | Appointment Self-Booking & Care Navigation | M04 | 121 | R1 |
| BLX-E05 | Virtual Consultation | M05 | 76 | R2 |
| BLX-E06 | Communications Hub | M06 | 98 | R1 |
| BLX-E07 | Clinical System Interoperability (IM1 / GP Connect) | M07 | 152 | R1 |
| BLX-E08 | Real-Time Analytics & Population Health | M08 | 89 | R2 |
| BLX-E09 | Long-Term Condition & Chronic Disease Management | M09 | 71 | R3 |
| BLX-E10 | Neighbourhood Multi-Organisation Workspace | M10 | 83 | R2 |
| BLX-E11 | Tenant Administration & Configuration | M11 | 94 | R2 |
| BLX-E12 | National Integration Services | M12 | 68 | R3 |
| BLX-E13 | NHS Assurance & Clinical Safety | Assurance | 21 | R1–R3 |
| BLX-E14 | Tenant & Data Migration | Migration | 48 | R1–R3 |
| **Total** | | | **1,320 SP** | |

*Expected average velocity: 95 SP/sprint from Sprint 5 onward.*

*Epic BLX-E07 is the largest at 152 SP. This is deliberate: the integration boundary to EMIS Web and TPP SystmOne is where the platform's clinical risk concentrates (Hazard HAZ-005), and it is sized to carry the queueing, retry and reconciliation machinery rather than a thin API client.*

---

## 2. Epic BLX-E00 — Platform, Authentication & Authorization

### BLX-001 — Staff sign-in
> **As** a member of practice, PCN, ICB or partner staff
> **I want** to sign in with my organisation account or NHS identity
> **So that** I can access the functions appropriate to my role

**Story Points**: 5 | **Sprint**: 4 | **Priority**: Highest | **Traceability**: NFR-S-01, NFR-S-02

**Acceptance Criteria**
```gherkin
Scenario 1: Successful sign-in via Microsoft Entra ID
  Given I am on the PACO sign-in page for "Meadowbank Medical Centre"
  And my account is in the Active state
  When I sign in with my organisation credentials
  And I complete the MFA challenge
  Then I am redirected to the home page for the Care Navigator role
  And my name, role and organisation are displayed in the header
  And an access token valid for 15 minutes is issued

Scenario 2: Sign-in via NHS CIS2
  Given my organisation has CIS2 authentication enabled
  When I choose "Sign in with NHS credentials" and authenticate with my smartcard
  Then PACO receives my verified NHS identity and role profile
  And my PACO permissions are derived from that role profile
  And no separate PACO password exists for my account

Scenario 3: MFA is mandatory with no exemption
  Given I am any staff user, of any role, in any organisation
  When I sign in with a correct password
  Then the system always requests a second factor
  And there is no configuration, role or support action that can disable this

Scenario 4: Wrong password
  Given I am on the sign-in page
  When I enter an incorrect password
  Then the system displays "Your sign-in details were not recognised"
  And it does not reveal whether the account exists
  And the failed-attempt counter increases by 1

Scenario 5: Temporary account lockout
  Given I have entered a wrong password 4 times within 15 minutes
  When I enter a wrong password for the 5th time
  Then the account is locked for 30 minutes
  And a warning email is sent to the registered address
  And the practice's own administrator is notified
```

---

### BLX-002 — Organisation-scoped authorization and support elevation
> **As** a system administrator
> **I want** every user's access to be bounded by their organisation and role
> **So that** no one can see data outside their legitimate relationship, and every exception is auditable

**Story Points**: 13 | **Sprint**: 4 | **Priority**: Highest | **Traceability**: NFR-S-03, NFR-S-15, BR-159, BR-160

**Acceptance Criteria**
```gherkin
Scenario 1: Assign role and organisation scope
  Given I am on the "Users and roles" screen for Meadowbank Medical Centre
  When I assign the user "j.okafor" the role "Care Navigator"
  And I save
  Then that user can access only patients and submissions belonging to Meadowbank Medical Centre

Scenario 2: Cross-tenant access is blocked at the data layer
  Given I am a Care Navigator at Meadowbank Medical Centre
  When I request a submission belonging to Riverside Health Centre by editing the URL
  Then the system returns 403 and displays "You do not have permission to view this"
  And an audit record of type "ACCESS_DENIED" is created
  And the response body contains no information about whether the record exists

Scenario 3: Tenant isolation is proven on every build
  Given the automated tenant-isolation suite runs in the pipeline
  When it attempts cross-tenant access through every public API path
  Then every attempt is denied
  And the build fails if any single path returns data

Scenario 4: Blinx support elevation is time-boxed and audited
  Given I am a Blinx Support engineer and a practice has raised a ticket
  When I request elevated access to that tenant, select the ticket reference and enter a reason
  Then access is granted for a maximum of 4 hours
  And the practice's administrator is notified at the moment access is granted
  And every action I take under elevation is written to the tenant's own audit log, visible to the practice

Scenario 5: Elevation cannot be self-extended silently
  Given my elevation expires in 10 minutes
  When I request an extension
  Then a new elevation record is created with its own reason and its own notification
  And the original elevation still closes and appears in the audit log as a completed session
```

---

## 3. Epic BLX-E01 — Digital Front Door & Patient Identity

### BLX-101 — Practice-branded Digital Front Door
> **As** a patient
> **I want** to reach my own practice's online service from a link, without downloading anything
> **So that** I can ask for what I need without phoning at 08:00

**Story Points**: 8 | **Sprint**: 4 | **Priority**: Highest | **Traceability**: BR-M01-01 → FR-M01-001

**Acceptance Criteria**
```gherkin
Scenario 1: Tenant resolution and branding
  Given Meadowbank Medical Centre (ODS code N81002) has the Digital Front Door enabled
  When I open its PACO URL on a mobile browser
  Then the page displays the practice's name and logo
  And within 2 seconds on a 4G connection the first meaningful paint is complete
  And I am not asked to install an application at any point

Scenario 2: Available request types reflect practice configuration
  Given the practice has enabled "Clinical request", "Admin request" and "Sick note request"
  And has disabled "Self-referral"
  When the front door loads
  Then exactly those three request types are shown
  And "Self-referral" is absent entirely — not shown greyed out or disabled

Scenario 3: Practice closed for clinical requests
  Given the practice's clinical daily cap of 40 submissions has been reached
  When I open the front door
  Then clinical request types are not offered
  And the configured message is shown with the alternative routes: NHS 111, urgent care, and the practice telephone number
  And administrative request types remain available

Scenario 4: The urgent-care route is always present
  Given I am on any screen of the patient journey, in any practice configuration
  When the screen renders
  Then the urgent-care banner (999 for emergencies, 111 for urgent advice) is visible
  And no tenant configuration exists that can remove it

Scenario 5: Branding cannot break accessibility
  Given a practice administrator sets a brand colour with a contrast ratio of 2.8:1 against the background
  When they attempt to save
  Then the system rejects the colour and displays "This colour does not meet the minimum contrast of 4.5:1 required for accessibility"
  And the previous compliant colour is retained

Scenario 6: Unresolvable tenant
  Given I open a PACO URL for a practice that does not exist
  Then the system displays a generic NHS-styled "Page not found" message
  And no other practice's branding, name or configuration is disclosed
```

---

### BLX-104 — Patient identity via NHS Login and PDS
> **As** a patient
> **I want** to prove who I am with my NHS login
> **So that** the practice can act on my request without a manual identity check

**Story Points**: 13 | **Sprint**: 5 | **Priority**: Highest | **Traceability**: BR-M01-02 → FR-M01-002

**Acceptance Criteria**
```gherkin
Scenario 1: Successful identity and practice match
  Given I have an NHS login at the required proofing level
  When I choose "Continue with NHS login" and authenticate
  Then PACO receives my verified NHS Number
  And queries PDS for my demographics and registered GP practice
  And confirms I am registered at Meadowbank Medical Centre
  And I proceed to the request form with my details pre-filled and read-only

Scenario 2: Patient registered at a different practice
  Given PDS reports my registered practice as Riverside Health Centre
  When I try to submit a clinical request through the Meadowbank front door
  Then the system tells me plainly: "Our records show you are registered at Riverside Health Centre"
  And offers me only the request types Meadowbank permits for non-registered patients
  And provides a link to Riverside Health Centre's own online service

Scenario 3: NHS Number is never inferred
  Given PDS returns no confident match for my demographics
  When my submission is created
  Then it carries no NHS Number at all
  And it is marked "Identity not verified" in the practice queue
  And PACO does not construct, guess or partially populate an NHS Number under any circumstance

Scenario 4: PDS unavailable
  Given the PDS service is not responding
  When I complete the identity step
  Then I can still continue using my self-declared details
  And my submission is flagged "Demographics not verified"
  And a PDS trace is queued and retried automatically for up to 24 hours
  And the practice sees the flag clearly in the queue

Scenario 5: NHS Login unavailable
  Given NHS Login is not responding
  When I open the front door
  Then I am offered the self-declared identity path (BLX-105)
  And I am told clearly that the practice will need to confirm my identity before acting

Scenario 6: Sensitive or deceased record
  Given PDS returns my record marked as sensitive
  When identity resolution completes
  Then the online journey ends with a message asking me to contact the practice by telephone
  And no submission is created through the online channel
```

---

### BLX-109 — Consent, communication preference and National Data Opt-Out
> **As** a patient
> **I want** my consent and opt-out choices to be respected everywhere
> **So that** I do not have to repeat them to each organisation involved in my care

**Story Points**: 21 | **Sprint**: 5 | **Priority**: Highest | **Traceability**: BR-M01-04 → FR-M01-004

**Acceptance Criteria**
```gherkin
Scenario 1: One consent state across organisations
  Given I have withdrawn consent for research contact at Meadowbank Medical Centre
  When a PCN-level campaign for research recruitment is dispatched
  Then I am excluded
  And the exclusion reason recorded is "Consent withdrawn — research contact"
  And the same exclusion applies at every other organisation for the same purpose

Scenario 2: National Data Opt-Out never blocks direct care
  Given I have registered a National Data Opt-Out
  When my practice sends me an appointment reminder for a booked appointment
  Then the message is sent
  And the audit record states that the opt-out was evaluated and did not apply, because the purpose was direct care

Scenario 3: National Data Opt-Out applied to secondary use
  Given I have registered a National Data Opt-Out
  When an ICB-level planning dataset is compiled
  Then my confidential patient information is excluded
  And the dataset records how many patients were excluded on this basis

Scenario 4: Opt-out service unavailable with a stale cache
  Given the National Data Opt-Out service is unreachable
  And my cached opt-out status is older than its permitted lifetime
  When a secondary-use process evaluates my record
  Then I am treated as opted out
  And the decision, the cache age and the service failure are all recorded

Scenario 5: Accessible Information Standard need overrides the default channel
  Given my record states that I require large-print letters and cannot use SMS
  When the practice runs an SMS recall campaign that includes me
  Then no SMS is sent to me
  And I appear on the staff action list for a large-print letter
  And the campaign's exclusion breakdown shows this reason explicitly

Scenario 6: Every evaluation is explainable after the fact
  Given a practice manager asks why a specific patient did not receive a specific message
  When they open the message's audit detail
  Then they see the ordered evaluation: opt-out status, consent for purpose, communication preference, communication need
  And the exact rule that produced the exclusion
```

---

## 4. Epic BLX-E02 — Online Consultation & Total Triage

### BLX-207 — Red-flag escalation
> **As** a patient with a potentially serious symptom
> **I want** to be told immediately to seek urgent help
> **So that** I do not wait in a routine queue with a time-critical problem

**Story Points**: 21 | **Sprint**: 7 | **Priority**: Highest | **Traceability**: BR-M02-04 → FR-M02-003 | **Hazard**: HAZ-001

**Acceptance Criteria**
```gherkin
Scenario 1: Red-flag match interrupts immediately
  Given the national red-flag rule set includes "chest pain with shortness of breath"
  When I select both symptoms in a clinical Health Form
  Then the journey is interrupted at that moment — not at the end of the form
  And a modal displays the configured urgent-care instruction
  And I cannot dismiss it back into the routine path without an explicit acknowledgement

Scenario 2: The submission is created even if the patient abandons
  Given I have triggered a red-flag interruption
  When I close the browser without completing the form
  Then a submission is still created, marked URGENT, containing the answers given so far
  And it appears in the practice's urgent queue within 60 seconds
  And it is visually distinguished as an abandoned red-flag submission

Scenario 3: A practice cannot remove a nationally mandated rule
  Given I am a practice administrator editing a form derived from the national template
  When I attempt to delete a red-flag rule marked as nationally mandated
  Then the action is refused and the rule is shown as locked
  And I am told which authority owns the rule

Scenario 4: A practice may add a local rule
  Given my ICB has issued additional local guidance
  When I add a local red-flag rule and submit it for clinical approval
  Then the rule is not active until a named clinician has approved it
  And the approval, approver and date are recorded

Scenario 5: Rule changes are versioned and hazard-logged
  Given a red-flag rule is modified
  When the change is published
  Then a new version is created and the previous version is retained
  And the change is recorded against the Hazard Log entry HAZ-001
  And the Clinical Safety Officer is notified

Scenario 6: Every rule is regression-tested on every build
  Given the red-flag regression suite contains one test per active rule
  When any build runs
  Then all rules are exercised
  And the build fails if any single rule does not produce its expected escalation
```

---

### BLX-208 — Non-autonomous triage guardrail
> **As** the Clinical Safety Officer
> **I want** the platform to be structurally incapable of making an autonomous clinical decision
> **So that** clinicians remain accountable and the product stays outside the medical-device threshold

**Story Points**: 13 | **Sprint**: 7 | **Priority**: Highest | **Traceability**: BR-M02-05 → FR-M02-004 | **Risk**: R-01

**Acceptance Criteria**
```gherkin
Scenario 1: Every routing decision names its rule
  Given a submission has been classified and routed
  When a clinician opens it
  Then the decision panel states the exact rule that produced the classification and the queue
  And the version of the rule set that was in force

Scenario 2: No clinical request closes without a staff action
  Given a clinical submission is in the practice queue
  When any automated process runs, including timeouts and housekeeping jobs
  Then the submission is never moved to a closed state
  And only an authenticated staff action can close it

Scenario 3: No inferred priority
  Given a submission contains free-text describing severe symptoms
  When it is classified
  Then the classification uses only clinician-authored rules
  And no score, ranking or ordering derived from the free text is applied or displayed

Scenario 4: Guardrail is enforced in the pipeline
  Given a developer adds a dependency on a machine-learning inference library to a service in the triage path
  When the build runs
  Then the architecture-conformance check fails the build
  And the failure message references FR-M02-004 and risk R-01

Scenario 5: Classification confirmed at each release gate
  Given a release candidate is prepared
  When the Clinical Safety Officer completes the release checklist
  Then the checklist includes an explicit re-confirmation that no autonomous clinical decision has been introduced
  And the release cannot be approved without it
```

---

## 5. Epic BLX-E03 — RocketBar & Quick Forms

### BLX-306 — Quick Forms coded capture
> **As** a clinician or care navigator
> **I want** to record structured information and have it filed to the patient's record as coded data
> **So that** what I record is usable later, not buried in free text

**Story Points**: 21 | **Sprint**: 8 | **Priority**: Highest | **Traceability**: BR-M03-04 → FR-M03-003 | **Hazard**: HAZ-002

**Acceptance Criteria**
```gherkin
Scenario 1: File a Quick Form as coded data
  Given patient "999 000 0018" is open in EMIS Web
  And RocketBar shows that patient in context
  When I complete the "Blood pressure check" Quick Form with 138/84 mmHg
  And I click "File to record"
  Then the reading is written to the clinical record as SNOMED CT-coded observations with the correct units
  And RocketBar confirms with the clinical system's own record identifier
  And the confirmation appears within 5 seconds

Scenario 2: Patient identity is confirmed on every filing action
  Given I am about to file a Quick Form
  When the confirmation dialog appears
  Then it displays the patient's full name, date of birth and NHS Number
  And I must confirm against that display before the filing proceeds

Scenario 3: Filing is blocked when context is ambiguous
  Given the clinical system has not supplied an NHS Number for the patient in context
  When I attempt to file a Quick Form
  Then filing is refused
  And RocketBar displays "No patient in context — search for the patient to continue"
  And it does not offer a best-guess patient

Scenario 4: Context switch preserves work and labels it
  Given I have a partially completed Quick Form for patient "999 000 0018"
  When a colleague opens patient "999 000 0026" in the clinical system on the same workstation
  Then my in-progress form is preserved
  And it is clearly labelled with the patient it belongs to
  And it cannot be filed against the newly opened patient

Scenario 5: Implausible value requires confirmation
  Given I enter a systolic blood pressure of 380 mmHg
  When I attempt to file
  Then the system warns "This value is outside the plausible range — please check"
  And I must explicitly confirm before it will file
  And the confirmation is recorded

Scenario 6: Filing is atomic
  Given a Quick Form produces four coded entries
  And the clinical system rejects the third entry
  When filing is attempted
  Then no entries are written
  And I am told which entry was rejected and why
  And the form remains open with my data intact

Scenario 7: Identical behaviour on both clinical systems
  Given the same Quick Form is used at a TPP SystmOne practice
  When it is filed
  Then the staff-facing behaviour, confirmation and coding are identical to the EMIS Web case
```

---

## 6. Epic BLX-E04 — Appointment Self-Booking & Care Navigation

### BLX-405 — Patient self-booking against the live appointment book
> **As** a patient
> **I want** to book my own appointment from a link
> **So that** I do not have to phone the practice and wait in a queue

**Story Points**: 21 | **Sprint**: 9 | **Priority**: Highest | **Traceability**: BR-M04-04 → FR-M04-001 | **Hazard**: HAZ-003

**Acceptance Criteria**
```gherkin
Scenario 1: Successful booking
  Given I have received a self-booking link by SMS from Meadowbank Medical Centre
  When I open the link on my phone
  Then I see live availability for the slot type the practice permitted, with no app download
  And when I select 09:20 on 04/03/2027 and confirm
  Then the appointment is booked in EMIS Web
  And I see a confirmation only after the clinical system acknowledges the booking
  And I receive a confirmation message within 60 seconds

Scenario 2: The clinical system is authoritative
  Given the clinical system rejects my booking because the slot was taken 3 seconds earlier
  When I confirm my selection
  Then I am told "That appointment has just been taken" and shown refreshed live availability
  And no confirmation message is sent
  And PACO holds no record of a booking that does not exist in the clinical system

Scenario 3: Slot eligibility is enforced
  Given the practice restricts "Nurse — childhood immunisation" slots to patients under 5
  And I am 34 years old
  When I open a self-booking link
  Then those slots are never offered to me
  And the restriction is enforced from the clinical system's own rules, not a PACO-side copy

Scenario 4: Single-use, patient-bound link
  Given I have already used my self-booking link
  When I open the same link again
  Then it is refused with "This link has already been used"
  And when I forward the link to a family member and they open it
  Then it is refused, because the link is bound to my NHS Number

Scenario 5: No eligible slots
  Given no slots matching my permitted type are available in the booking window
  When I open the link
  Then I am offered the waiting list and the practice's alternative routes
  And I never see a blank or error screen

Scenario 6: Availability freshness
  Given availability is displayed to me
  When more than 30 seconds pass without a selection
  Then availability is refreshed before I can confirm

Scenario 7: Self-cancel releases the slot
  Given I have an appointment booked for 04/03/2027
  When I cancel it through the link in my reminder
  Then the slot is released in EMIS Web itself, not only in PACO
  And the practice sees the slot as available immediately

Scenario 8: Booking is idempotent under retry
  Given the network drops after my confirmation is sent but before the response arrives
  When my browser retries the request
  Then exactly one appointment exists in the clinical system
  And I see exactly one confirmation
```

---

## 7. Epic BLX-E06 — Communications Hub

### BLX-608 — Cohort campaign with dispatch-time consent evaluation
> **As** a practice manager
> **I want** every message checked against the patient's current consent at the moment it is sent
> **So that** we never contact someone who has opted out since the campaign was scheduled

**Story Points**: 21 | **Sprint**: 10 | **Priority**: Highest | **Traceability**: BR-M06-04 → FR-M06-001

**Acceptance Criteria**
```gherkin
Scenario 1: Cohort resolution shows exclusions with reasons
  Given I have defined a cohort of patients due a flu vaccination
  When the system resolves the cohort
  Then it displays: 2,140 patients matched, 186 excluded
  And the exclusion breakdown itemises every reason:
    | Consent withdrawn — health promotion | 92 |
    | No valid contact details             | 54 |
    | Communication need: letter only      | 23 |
    | Deceased / deducted                  | 17 |
  And I cannot proceed to send without having seen this breakdown

Scenario 2: Consent is evaluated at dispatch, not at scheduling
  Given I scheduled the campaign on Monday for dispatch on Thursday
  And a patient withdrew consent on Wednesday
  When the campaign dispatches on Thursday
  Then that patient receives nothing
  And the exclusion is recorded against the campaign with a Wednesday timestamp

Scenario 3: Large campaign requires a second approver
  Given the practice threshold for second approval is 1,000 recipients
  And my campaign has 2,140 recipients
  When I attempt to send
  Then the campaign moves to "Awaiting approval"
  And it cannot be dispatched until a second named user with approval rights authorises it
  And both names are recorded against the campaign

Scenario 4: Gateway failure mid-campaign does not duplicate sends
  Given 900 of 2,140 messages have been dispatched
  When the SMS gateway becomes unavailable
  Then the campaign pauses automatically
  And when it resumes, the 900 already-sent recipients receive nothing further
  And the campaign report shows the pause, its duration and its cause

Scenario 5: Lawful basis is recorded
  Given I am creating a campaign
  When I select the campaign type
  Then I must record the purpose and lawful basis before the campaign can be saved
  And this is retrievable from the campaign record afterwards

Scenario 6: Every send is written back to the record
  Given the campaign has completed
  When I inspect a recipient's clinical record
  Then a coded communication entry exists for the message they received
  And the write-back status for the whole campaign is reported (sent, acknowledged, failed)

Scenario 7: Benefit reporting is traceable
  Given the campaign is complete
  When I open the benefit summary
  Then the estimated staff time saved is shown together with the coefficient used and its source
  And the underlying event counts are shown alongside it
```

---

## 8. Epic BLX-E07 — Clinical System Interoperability

### BLX-711 — Guaranteed coded write-back to the clinical record
> **As** a clinician
> **I want** absolute certainty that what PACO records reaches the patient's clinical record
> **So that** the next clinician sees it, and nothing is lost between systems

**Story Points**: 34 | **Sprint**: 6 | **Priority**: Highest | **Traceability**: BR-M07-05 → FR-M07-003 | **Hazard**: HAZ-005

**Acceptance Criteria**
```gherkin
Scenario 1: Successful write and acknowledgement
  Given a completed Health Form submission for patient "999 000 0018" at an EMIS Web practice
  When the write-back is processed
  Then a coded entry and a readable document are written to the clinical record
  And the clinical system's own record identifier is stored against the write intent
  And the intent's state becomes ACKNOWLEDGED
  And the P95 time from queue to acknowledgement is within 30 seconds

Scenario 2: Transient failure is retried automatically
  Given the clinical system returns a timeout on the first attempt
  When the adapter retries
  Then it retries up to 5 times with exponential back-off over 30 minutes
  And on success the intent becomes ACKNOWLEDGED with the attempt count recorded
  And exactly one entry exists in the patient's record

Scenario 3: Permanent failure alerts — it never fails silently
  Given all 5 retry attempts have failed
  When the final attempt completes
  Then the intent moves to the dead-letter queue with state FAILED
  And a PagerDuty alert is raised to the on-call engineer
  And a warning is shown in the practice's integration health panel naming the affected patient action
  And the intent is never discarded

Scenario 4: Invalid payload fails fast without retrying
  Given the clinical system rejects the payload as structurally invalid
  When the rejection is received
  Then the intent fails immediately without consuming retry attempts
  And the rejection reason is surfaced to staff in plain language
  And an engineering alert is raised, because a structurally invalid payload is a defect

Scenario 5: Idempotency under replay
  Given a write intent with idempotency key "wi-7f3a91" has already been acknowledged
  When the same intent is replayed after a service restart
  Then no second entry is created in the patient's record
  And the original acknowledgement is returned

Scenario 6: The queue survives failover
  Given 4,300 write intents are queued
  When a regional failover to UK West is performed
  Then all 4,300 intents are present after failover
  And processing resumes automatically
  And the reconciliation report shows zero lost intents

Scenario 7: Daily reconciliation
  Given the reconciliation job runs at 02:00
  When it compares intents to acknowledgements for the previous 24 hours
  Then any intent without an acknowledgement is listed with its practice, patient action and age
  And the report is delivered to the support team
  And a non-zero gap creates a ticket automatically

Scenario 8: Sustained failure rate pages on-call
  Given the write success rate falls below 99.5% for a practice
  When the condition persists for 15 minutes
  Then the on-call engineer is paged
  And the practice's integration health panel shows the degraded state

Scenario 9: Patient no longer at the practice
  Given a write intent targets a patient who has since been deducted from the practice list
  When the write is attempted
  Then the intent is quarantined for staff resolution rather than discarded
  And it appears on the practice's exception list with a clear explanation
```

**Additional Definition of Done**: Verified against both EMIS Web and TPP SystmOne in the IM1 sandbox, including a forced failover test with a non-empty queue and a reconciliation run proving zero loss.

---

## 9. Epic BLX-E08 — Real-Time Analytics & Population Health

### BLX-803 — Module adoption telemetry
> **As** an ICB digital primary care lead
> **I want** to see which practices are genuinely using which modules
> **So that** I can direct support where adoption has stalled instead of assuming deployment equals use

**Story Points**: 13 | **Sprint**: 13 | **Priority**: Highest | **Traceability**: BR-M08-02 → FR-M08-002 | **Pain point**: PP-02

**Acceptance Criteria**
```gherkin
Scenario 1: Deployed and adopted are reported separately
  Given Meadowbank Medical Centre has the Comms Hub enabled but has sent no campaign in 3 weeks
  When I open the adoption dashboard
  Then Comms Hub shows as DEPLOYED but not ADOPTED for that practice
  And the two states are displayed as distinct values, never combined into one figure

Scenario 2: Adoption threshold
  Given a module is used above the configured weekly threshold for 2 consecutive weeks
  When the weekly evaluation runs
  Then the module's state for that practice becomes ADOPTED
  And the date it became adopted is recorded

Scenario 3: Day-30 exception report
  Given a practice went live 30 days ago
  And fewer than 2 modules are in the ADOPTED state
  When the exception report is generated
  Then that practice appears on the ICB Deployment Board report
  And the report shows which modules are unused and how long they have been enabled

Scenario 4: Telemetry contains no patient data
  Given a usage event is emitted
  When I inspect its payload
  Then it contains tenant, module, user role and action type only
  And it contains no NHS Number, patient identifier, message content or free text

Scenario 5: A practice can see its own position
  Given I am a practice manager
  When I open my own adoption view
  Then I see my practice's module states and usage
  And I see my position relative to the anonymised distribution across my PCN
  And I cannot see another named practice's figures

Scenario 6: Scope cannot be widened
  Given I am a PCN lead for one PCN
  When I alter the scope parameter in the URL to a different PCN
  Then the request is refused with 403
  And an ACCESS_DENIED audit record is created

Scenario 7: ICB dashboard performance
  Given my ICB covers 350 practices
  When I open the ICB adoption dashboard
  Then it renders within 5 seconds
```

---

## 10. Epic BLX-E10 — Neighbourhood Multi-Organisation Workspace

### BLX-1004 — Consent-bounded cross-organisation access
> **As** a patient
> **I want** partner organisations to see only what I have agreed they can see
> **So that** joined-up care does not mean unbounded access to my record

**Story Points**: 21 | **Sprint**: 14 | **Priority**: Highest | **Traceability**: BR-M10-02 → FR-M10-001

**Acceptance Criteria**
```gherkin
Scenario 1: Access within the consented scope
  Given a sharing agreement exists between Meadowbank Medical Centre and Northside Social Care
  And it covers "care needs and mobility information" for the purpose of care coordination
  And I have consented to that agreement
  When a Northside Social Care worker opens my shared view
  Then they see only the categories named in the agreement
  And the categories are filtered at the data layer, so nothing outside them is transmitted

Scenario 2: Deny by default
  Given no consent record exists for me under an agreement
  When a partner worker attempts to open my shared view
  Then access is denied
  And the absence of a record is never interpreted as consent
  And the denial is audited

Scenario 3: Revocation takes effect immediately
  Given a partner worker currently has my shared view open
  When I revoke my consent
  Then their next action returns an access-denied response
  And they are told the patient has withdrawn consent
  And the session is terminated

Scenario 4: Partners never see the clinical record
  Given a partner organisation user is authenticated and consented
  When they attempt to reach clinical record endpoints directly
  Then every such request is refused
  And no path exists through which a partner tenant can read the underlying EMIS or SystmOne record

Scenario 5: The patient can see who has accessed their data
  Given partner workers have accessed my shared view 4 times
  When I open "Who has seen my information"
  Then I see each access with the organisation, the date and the stated purpose
  And I see every consent I have granted, with a control to withdraw each one

Scenario 6: Consent service unavailable fails closed
  Given the consent service is not responding
  When a partner worker attempts access
  Then access is denied
  And they are shown a clear message that consent could not be verified
  And the system does not fall back to any cached permissive state

Scenario 7: Immutable cross-organisation audit
  Given any cross-organisation access occurs
  When the audit record is written
  Then it records who, which organisation, which patient, which categories, when, and the lawful basis
  And the record is written to immutable storage and cannot be altered or deleted by any user role
```

---

## 11. Epic BLX-E11 — Tenant Administration & Configuration

### BLX-1101 — Self-service tenant provisioning
> **As** an implementation manager
> **I want** to stand up a new practice in two working days without engineering help
> **So that** an ICB of several hundred practices can be onboarded within a commissioning year

**Story Points**: 21 | **Sprint**: 13 | **Priority**: Highest | **Traceability**: BR-M11-01 → FR-M11-001 | **Pain point**: PP-01

**Acceptance Criteria**
```gherkin
Scenario 1: Create a tenant from an ODS code
  Given I enter the ODS code "N81002"
  When I create the tenant
  Then the practice name, address and PCN membership are populated from the ODS directory
  And the tenant inherits its ICB and PCN configuration immediately
  And it is usable for configuration before any local settings have been entered

Scenario 2: Guided configuration with no engineering involvement
  Given the tenant has been created
  When I complete the provisioning wizard
  Then I can set branding, invite users, assign roles and select modules
  And at no point is a code change, deployment or engineering ticket required

Scenario 3: Readiness check gates activation
  Given I attempt to activate the tenant
  And the IM1 pairing is not yet live
  When the readiness check runs
  Then activation is refused
  And the failing item states exactly what is outstanding and who must action it:
    | IM1 pairing live            | ✗ Awaiting confirmation from the clinical system supplier |
    | At least one user invited   | ✓                                                          |
    | At least one form published | ✓                                                          |
    | Capacity rules set          | ✓                                                          |

Scenario 4: Activation when ready
  Given all readiness items pass
  When I activate the tenant
  Then the practice becomes live
  And the elapsed time from creation to activation is recorded

Scenario 5: Time-to-provision is measurable
  Given 40 tenants have been provisioned
  When I open the provisioning report
  Then I see the median and 90th-percentile time from creation to activation
  And the figure is measured against the 2-working-day target

Scenario 6: Partial deployment is a valid activated state
  Given I select only the Comms Hub and Call & Recall modules
  When the readiness check runs
  Then activation succeeds with only those modules enabled
  And the Digital Front Door is entirely absent from the patient and staff experience
  And no dead links or empty screens appear anywhere

Scenario 7: Staged adoption presets
  Given I am selecting modules
  When I choose the "Messaging first" preset
  Then the Comms Hub and RocketBar are enabled
  And the recommended next stages are shown with what each one requires
```

---

## 12. Epic BLX-E12 — National Integration Services

### BLX-1206 — National Data Opt-Out enforcement
> **As** the Data Protection Officer
> **I want** the National Data Opt-Out enforced centrally and provably
> **So that** we can demonstrate compliance to the ICB and the regulator

**Story Points**: 13 | **Sprint**: 16 | **Priority**: Highest | **Traceability**: BR-M12-03 → FR-M12-002

**Acceptance Criteria**
```gherkin
Scenario 1: Single central evaluation point
  Given any process in any module requires an opt-out decision
  When it evaluates the patient's status
  Then it calls the single central opt-out service
  And no module holds its own copy of opt-out logic or its own cached status

Scenario 2: Cache lifetime is enforced
  Given a patient's opt-out status was resolved 26 hours ago
  And the permitted cache lifetime is 24 hours
  When a secondary-use process evaluates that patient
  Then the status is re-resolved from the national service before use

Scenario 3: Fail safe on unavailability
  Given the national service is unreachable and the cached value is stale
  When a secondary-use process evaluates the patient
  Then the patient is treated as opted out
  And the decision, cache age and failure are recorded

Scenario 4: Direct care is never blocked
  Given a patient has an active opt-out
  When any direct-care function runs, including appointment reminders and clinical request routing
  Then the function proceeds normally
  And the audit record shows the opt-out was evaluated and correctly did not apply

Scenario 5: Every evaluation is auditable
  Given the ICB requests evidence of opt-out compliance for a specific dataset
  When we produce the audit extract
  Then it shows every evaluation, its inputs, its outcome and the cache age
  And it shows the count of patients excluded from that dataset on this basis

Scenario 6: Compliance report
  Given a month has elapsed
  When the monthly compliance report is generated
  Then it shows total evaluations, exclusions applied, fail-safe events and any service outages
  And it is retained as DSP Toolkit evidence
```

---

## 13. User Stories Summary by Sprint

| Sprint | Stories | Total SP | Focus |
|---|---|---|---|
| S4 | BLX-001, 002, 003, 101, 102 | 49 | Platform auth, tenant scoping, Digital Front Door |
| S5 | BLX-104, 105, 109, 701, 702 | 88 | Patient identity (NHS Login / PDS), consent, IM1 read |
| S6 | BLX-703, 711, 712 | 94 | **IM1 coded write-back** — queue, retry, reconciliation |
| S7 | BLX-201, 205, 207, 208, 713 | 97 | Health Forms, total triage, red flags, SystmOne adapter |
| S8 | BLX-301, 302, 306, 307 | 92 | RocketBar context, Quick Send, Quick Forms |
| S9 | BLX-401, 402, 405, 601 | 96 | Self-booking, reminders, Comms Hub foundations |
| S10 | BLX-403, 602, 605, 608 | 90 | Waiting list, campaigns, call & recall, design studio |
| S12 | BLX-501, 502, 503 | 76 | Virtual consultation — video, web chat, coding |
| S13 | BLX-801, 803, 1101, 1102 | 98 | Analytics, adoption telemetry, tenant provisioning |
| S14 | BLX-1001, 1004, 1005, 1103 | 93 | Neighbourhood workspace, consent-bounded sharing |
| S15 | BLX-901, 902, 904 | 71 | Long-term condition recall and review pathways |
| S16 | BLX-1201, 1203, 1206 | 68 | NHS App, SNOMED terminology, opt-out enforcement |

## 14. Jira Management Conventions

**Naming convention for Story summaries**
```
[M0x] <Verb> <Object> — <context if needed>
Example: [M07] File coded consultation data to the clinical record via IM1
```

**Mandatory labels** *(simulation; real Jira uses: `PACOR2`, `PACO_ANALYTICS`, `PracticeOnboarding`, `TechOnboarding`)*
- Module: `m01` … `m12`
- Type: `frontend`, `backend`, `integration`, `infra`, `data-migration`, `assurance`
- Risk: `high-risk` (external integration, or a legal / regulatory constraint)
- Clinical: `clinical-impact` (requires Clinical Safety Officer review before `Done`)

**Clinical safety linkage**
- Any story with `Clinical Impact ≥ Medium` must carry a `Hazard Reference` before it can reach `Done`
- The Clinical Safety Officer is added as a watcher automatically by Jira automation rule 5
- Hazards HAZ-001 (red-flag escalation), HAZ-002 (wrong-patient context), HAZ-003 (false booking confirmation), HAZ-004 (closed front door for an urgent need) and HAZ-005 (lost clinical write) are the five highest-rated hazards and each is bound to a named story above

**GitHub ↔ Jira linkage**
- Branch: `feature/BLX-711-im1-guaranteed-writeback`
- Commit: `BLX-711: feat(clinical-integration) add write-intent queue with idempotent replay`
- When a PR is opened → Jira automatically transitions to `Code Review`
- When a PR is merged into `develop` → Jira automatically transitions to `Ready for QA`
- Stories labelled `clinical-impact` transition to `Clinical Safety Check`, not straight to `Done`
