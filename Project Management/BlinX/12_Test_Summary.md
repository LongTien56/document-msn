# TEST SUMMARY REPORT — PROJECT BLX

| Item | Detail |
|---|---|
| Document ID | BLX-TSR-001 |
| Report scope | **Release R1.0.0 — Access & Communications Core** (M01–M04, M06, M07) |
| Test period | 21/12/2026 – 17/02/2027 |
| Version under test | R1.0.0 (RC5, commit `f8a3c91`) |
| Prepared by | QA Lead, Project BLX |
| Date prepared | 18/02/2027 |
| Approved by | Project Manager (Project BLX); Michaela Jones — Healthcare Product Lead (Business Owner); Clinical Safety Officer (DCB0129) |

> **Product:** PACO — Patient And Care Optimiser, the Blinx Healthcare platform for NHS primary care in England, multi-tenant cloud-native rebuild v3. **Release R1.0.0 — Access & Communications Core** covers Digital Front Door & Patient Identity (M01), Online Consultation & Total Triage (M02), RocketBar & Quick Forms (M03), Appointment Self-Booking & Care Navigation (M04), Communications Hub (M06) and Clinical System Interoperability (M07).

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; testing with **Jest** confirmed; databases **RDS MySQL + PostgreSQL + Amazon Redshift**; infrastructure **AWS** (not Azure). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. Overall Conclusion

> ### **RECOMMENDATION: APPROVE PILOT GO-LIVE OF RELEASE R1.0.0 ON 20/02/2027**
>
> All test-exit criteria have been met. No Blocker or Critical defects remain open, and **no defect with a clinical impact of Medium or High remains open**. UAT pass rate reached 97.0% across 12 pilot practices spanning both clinical systems, exceeding the required 95% threshold. Performance fully meets the SLA (API P95 ≤ 400 ms at 5,000 concurrent sessions). The CHECK-scheme penetration test found no High or Critical vulnerabilities. The WCAG 2.2 AA audit closed with no outstanding A or AA issues. The IM1 write-back guarantee has been demonstrated under failure injection and full regional failover with **zero lost intents and zero duplicates**.
>
> **The Clinical Safety Case Report has been signed by the Clinical Safety Officer for this release.** Without that signature this recommendation would not stand, regardless of every other result in this document.
>
> **Accompanying recommendation — 3 conditions to complete before go-live:**
> 1. Fully close BLX-B0141 and BLX-B0144 before 17/02.
> 2. Re-run the full automated regression suite, including all always-on gates, after those two fixes are merged.
> 3. Deploy the planned support staffing (2 named implementation contacts per pilot practice for the first 10 days, plus 24/7 on-call engineering).

### Go-live against project success criteria (SC-01..SC-10)

| ID | Project success criterion | Threshold | Actual | Met? |
|---|---|---|---|:-:|
| SC-01 | All Must-Have requirements delivered; 100% pass on P1 test cases | 100% | 100% (142/142 R1 Must-Have; 442/442 P1) | Yes |
| SC-02 | No Critical/High defects at go-live | 0 / 0 | 0 / 0 | Yes |
| SC-03 | UAT pass rate | ≥ 95% | 97.0% | Yes |
| SC-04 | Uptime during pilot (measured in STAGING soak, projected) | ≥ 99.9% core hours | 99.97% over a 14-day soak | Yes |
| SC-05 | Spend vs. approved budget | ≤ 105% | 96% at the R1 milestone | Yes |
| SC-06 | Practice staff satisfaction (CSAT) | ≥ 4.0 / 5.0 | 4.21 (UAT measure; the 60-day measure follows) | Provisional |
| SC-07 | IM1 clinical-record write success rate | ≥ 99.5% | 99.87% over the UAT period | Yes |
| SC-08 | NHS assurance — DTAC, DSPT, DCB0129, Cyber Essentials Plus | All current | DSPT "Standards Met"; Cyber Essentials Plus held; **DCB0129 CSCR signed 18/02**; DTAC pack complete for R1 scope | Yes |
| SC-09 | Accessibility — WCAG 2.2 AA, no outstanding A or AA issues | 0 | 0 (external audit 12/02) | Yes |
| SC-10 | Tenant migration completeness | 100% tenants, ≥ 99.99% reconciliation | Dry-runs complete; Wave 1 migration follows go-live | On track |

---

## 2. Scope Tested

### 2.1. Modules in R1 scope

| Module | Key functionality tested | Status |
|---|---|---|
| M01 — Digital Front Door & Patient Identity | Practice-branded entry point, NHS Login, PDS demographics, self-declared identity path, capacity rules and switch-off, consent / preference / National Data Opt-Out / Accessible Information Standard evaluation, duplicate detection, translation, degraded mode | Complete |
| M02 — Online Consultation & Total Triage | Health Form submission, structured SNOMED-bound answers, request classification and routing, **red-flag escalation (47 rules)**, non-autonomous triage guardrail, inherited form library with locked national rules, save and resume, attachments | Complete |
| M03 — RocketBar & Quick Forms | Patient context synchronisation from both clinical systems, Quick Send with consent check, Quick Forms coded capture, atomic filing, context-switch safety across 60 scenarios, cross-system parity | Complete |
| M04 — Appointment Self-Booking & Care Navigation | Live slot query, booking with clinical-system authority, self-cancel and reschedule, intelligent reminders, waiting list, slot eligibility enforcement, concurrency, Care Navigation & Connect, service directory | Complete |
| M06 — Communications Hub | Cohort campaigns, dispatch-time consent evaluation, exclusion breakdown, second-approver workflow, email design studio with accessibility validation, call and recall, resumable dispatch, benefit measurement | Complete |
| M07 — Clinical System Interoperability | IM1 read, appointment book read/write, **guaranteed coded write-back**, retry, dead-letter, idempotent replay, reconciliation with read-back, failover, GP Connect fallback, capability metadata, cross-system abstraction | Complete |
| Platform | Entra ID / NHS CIS2 / NHS Login authentication, MFA, RBAC + ABAC, tenant isolation, support elevation, immutable audit | Complete |
| Integrations | EMIS Web (IM1), TPP SystmOne (IM1), GP Connect, NHS Login, PDS, National Data Opt-Out, SNOMED CT terminology, GOV.UK Notify, SMS gateway | Complete |
| Tenant migration | 3 dry-runs across 20 PACO v2 tenants, including in-flight write intents at cutover | Complete |

### 2.2. Out of R1 scope (deferred to R2/R3)
M05 Virtual Consultation · M08 Real-Time Analytics & Population Health · M09 Long-Term Condition Management · M10 Neighbourhood Multi-Organisation Workspace · M11 Tenant Administration self-service · M12 National Integration Services (NHS App, e-RS, MESH)

*R1 tenants are provisioned by the implementation team using the pre-M11 process. Self-service provisioning arrives in R2; this is a deliberate sequencing choice, since the pilot is 12 practices and does not need it.*

---

## 3. Test Execution Results

### 3.1. Summary by test level

| Test level | Total TC | Pass | Fail | Blocked | Not run | Pass rate | Met? |
|---|---:|---:|---:|---:|---:|---:|:-:|
| Unit Test | 2,614 | 2,614 | 0 | 0 | 0 | 100% | Yes |
| Integration Test | 512 | 508 | 0 | 0 | 4* | 100% | Yes |
| API Test | 366 | 364 | 2 | 0 | 0 | 99.5% | Yes |
| Functional / System Test | 704 | 693 | 7 | 0 | 4* | 99.0% | Yes |
| **Clinical System Integration (IM1, both systems)** | 248 | 248 | 0 | 0 | 0 | **100%** | Yes |
| **Write-back guarantee / chaos** | 34 | 34 | 0 | 0 | 0 | **100%** | Yes |
| **Red-flag regression (always-on)** | 77 | 77 | 0 | 0 | 0 | **100%** | Yes |
| **Tenant isolation (always-on)** | 612 assertions | 612 | 0 | 0 | 0 | **100%** | Yes |
| End-to-End Test | 28 | 28 | 0 | 0 | 0 | 100% | Yes |
| Regression Test | 688 | 685 | 3 | 0 | 0 | 99.6% | Yes |
| Performance Test | 22 | 22 | 0 | 0 | 0 | 100% | Yes |
| Security Test | 74 | 74 | 0 | 0 | 0 | 100% | Yes |
| **Accessibility (WCAG 2.2 AA)** | 40 | 40 | 0 | 0 | 0 | **100%** | Yes |
| Compatibility Test | 52 | 50 | 2 | 0 | 0 | 96.2% | Yes |
| Tenant Migration Test | 58 | 58 | 0 | 0 | 0 | 100% | Yes |
| UAT | 168 | 163 | 5 | 0 | 0 | 97.0% | Yes |

*\* 4 not-run test cases belong to the low-bandwidth text-only mode (a Could-Have feature, FR-M01-009) and were agreed to be deferred to Phase 2.*

### 3.2. Results by test-case priority (R1 scope)

| Priority | Total | Pass | Fail | Pass rate | Required threshold | Met? |
|---|---:|---:|---:|---:|---:|:-:|
| **P1 — Critical** | 442 | **442** | 0 | **100%** | 100% | Yes |
| P2 — High | 386 | 380 | 6 | 98.4% | ≥ 95% | Yes |
| P3 — Medium | 196 | 187 | 9 | 95.4% | ≥ 90% | Yes |
| P4 — Low | 72 | 64 | 8 | 88.9% | ≥ 80% | Yes |

**The most important point:** all 442 P1 test cases passed. That set covers every patient-safety scenario in R1 — red-flag escalation, wrong-patient prevention, false-booking prevention, guaranteed clinical write-back, and consent enforcement — plus every data-protection scenario, including 612 tenant-isolation assertions. This is a non-negotiable condition under the Test Plan, and it is the condition under which the CSO signed the Clinical Safety Case Report.

### 3.3. Requirement coverage

| Requirement type | Total (R1) | With test cases | Tested | Pass | Coverage |
|---|---:|---:|---:|---:|---:|
| Must Have | 142 | 142 | 142 | 142 | **100%** |
| Should Have | 31 | 31 | 29 | 28 | 93.5% |
| Could Have | 8 | 5 | 2 | 2 | 25%* |
| **Total (R1)** | **181** | **178** | **173** | **172** | **97.7%** |

*\* The Could-Have group was agreed to be deferred to Phase 2 and does not affect acceptance.*

### 3.4. Hazard coverage (DCB0129 evidence)

| Hazard | Description | Initial rating | Residual rating | Test evidence | CSO position |
|---|---|---|---|---|---|
| HAZ-001 | A red-flag response is not escalated | Unacceptable | Acceptable | TC-M02-018→029; 47-rule always-on gate, 77/77 | Closed |
| HAZ-002 | Wrong-patient action after a context switch | Unacceptable | Acceptable | TC-M03-015, TC-M03-022 (60/60); patient identity displayed on every confirm | Closed |
| HAZ-003 | Patient believes they are booked when they are not | Unacceptable | Acceptable | TC-M04-020, TC-M04-028; P1 alert on any unconfirmed confirmation | Closed |
| HAZ-004 | Urgent need meets a closed front door | Undesirable | Acceptable | TC-M01-006; urgent-care banner not configurable off | Closed |
| HAZ-005 | A clinical write is lost silently | Unacceptable | Acceptable | TC-M07-040/046/052/058; read-back reconciliation; failover with 0 loss, 0 duplicates | Closed |
| HAZ-009 | Message sent to a patient who has withdrawn consent | Undesirable | Acceptable | TC-M06-022, TC-M01-030; 96/96 consent combinations | Closed |

**0 hazards remain at an Unacceptable or Undesirable residual rating.**

---

## 4. Detailed UAT Results

### 4.1. UAT organization

| Item | Detail |
|---|---|
| Duration | 08/02 – 17/02/2027 (8 working days, run in short blocks around clinical rotas) |
| Location | Remote, at each pilot practice, on their own workstations alongside their live clinical system |
| Participants | 47 people across 12 pilot practices in Cheshire & Merseyside |
| Clinical systems | **6 EMIS Web practices, 6 TPP SystmOne practices** |
| Format | Scripted testing (168 UAT scripts) + exploratory sessions (3 sessions × 2 hours) + 2 patient testing sessions with the Patient Participation Group |

*Running UAT on practice workstations rather than in a lab was a deliberate choice. It cost scheduling flexibility and produced two environment-related false alarms, but it is also how BLX-B0107 (shared front-desk accounts) was found. Testing a workflow tool anywhere other than the real workflow hides the defects that matter most.*

**Participant breakdown**
| Group | People | Scripts executed |
|---|---:|---:|
| Reception staff / Care Navigators | 16 | 48 |
| GPs | 9 | 34 |
| Advanced Nurse Practitioners | 5 | 18 |
| Practice Managers | 8 | 30 |
| Practice Digital Champions | 6 | 22 |
| PCN Digital Leads | 3 | 16 |

### 4.2. Results by user group

| Group | Scripts | Pass | Fail | Rate | Satisfaction (1–5) |
|---|---:|---:|---:|---:|---:|
| Reception staff / Care Navigators | 48 | 47 | 1 | 97.9% | 4.4 |
| GPs | 34 | 32 | 2 | 94.1% | 3.9 |
| Advanced Nurse Practitioners | 18 | 18 | 0 | 100% | 4.2 |
| Practice Managers | 30 | 29 | 1 | 96.7% | 4.5 |
| Practice Digital Champions | 22 | 22 | 0 | 100% | 4.3 |
| PCN Digital Leads | 16 | 15 | 1 | 93.8% | 4.0 |
| **Total** | **168** | **163** | **5** | **97.0%** | **4.21** |

### 4.3. Results by clinical system

| Clinical system | Scripts | Pass | Fail | Rate |
|---|---:|---:|---:|---:|
| EMIS Web | 84 | 82 | 2 | 97.6% |
| TPP SystmOne | 84 | 81 | 3 | 96.4% |

The 1.2-point gap is within noise for this sample size, but it is the metric to watch: the TPP adapter was built second and has had fewer real-world hours. It is called out in the residual risks (RR-02) rather than dismissed.

### 4.4. The five UAT scripts that did not pass

| # | Script | Group | Issue | Resolution | Status |
|---|---|---|---|---|---|
| UAT-G-011 | Review a submission queue of more than 60 items | GPs | Queue loads slowly (~5 s) at high volume | Added pagination and a virtualised list; index optimised | Fixed, retest pass 14/02 |
| UAT-G-027 | File a Quick Form during a consultation without leaving the clinical system | GPs | Toolbar overlapped the SystmOne consultation panel at 1280×720 | RocketBar made dockable and position-persistent per user | Fixed, retest pass 16/02 |
| UAT-R-006 | Handle a patient who cannot complete the online form and telephones instead | Reception | No staff-side path to complete a Health Form on a patient's behalf | Added assisted-completion mode, recording that the form was staff-completed and by whom | Fixed, retest pass 16/02 |
| UAT-M-019 | Preview an email campaign exactly as the patient will receive it | Practice Managers | Preview did not reflect the recipient's language preference | Preview now renders per selected recipient profile, including language and accessibility variant | Fixed, retest pass 17/02 |
| UAT-P-013 | Compare access metrics across the practices in a PCN | PCN Digital Leads | Comparison view is in M08, not R1 scope | Confirmed as out of scope for R1; delivered in R2 | Deferred — Business Owner approved |

### 4.5. Qualitative user feedback

**Highly rated**
- **Reception workload.** Care navigators consistently reported that Quick Send with a self-booking link replaced a call-back that previously took several attempts. Measured during UAT: mean handling time for a routine appointment request fell from 4 min 10 s to **1 min 05 s**.
- **RocketBar following the patient** was the single most-praised feature across all groups. Staff repeatedly noted that not re-selecting the patient is what makes the tool usable inside a 10-minute appointment.
- **Coded write-back.** GPs specifically valued that PACO activity appears in the record as coded data rather than as an attached document, because it remains findable later.
- **The exclusion breakdown before campaign send** was called out by practice managers as the feature that made them trust the tool with patient contact.

**To improve (logged for R2/hypercare)**
- GPs asked for a way to see, at a glance, whether a patient's online submission has already been actioned by reception → logged as CR-2027-011, planned for R2.
- Practice managers requested campaign templates shareable across a PCN without ICB involvement → logged as CR-2027-012, R2.
- Several practices asked for a "practice closed today" one-click override rather than editing capacity rules → logged as CR-2027-013, R2.
- Two TPP practices reported that context switching is perceptibly slower than colleagues on EMIS describe → measured at 780 ms vs 540 ms; within the 1-second SLA but tracked as RR-02.

**Patient Participation Group sessions (2 sessions, 11 participants)**
- All 11 completed a request end to end without assistance. Two required the text-size control, which they found unaided.
- The clearest feedback was on expectation-setting: participants said the stated response time ("by the end of the next working day") was the single most reassuring element, more than the speed of the form itself. This validates BR-21 and is worth protecting against future simplification.
- One participant using a screen reader completed the journey including the red-flag interruption, which was announced correctly.

### 4.6. UAT acceptance record

| Role | Name | Conclusion | Date signed |
|---|---|---|---|
| Business Owner — Product / Clinical | Michaela Jones — Healthcare Product Lead | Approved | 17/02/2027 |
| Clinical Safety Officer | Appointed CSO (DCB0129) | Approved — CSCR signed | 18/02/2027 |
| Pilot Practice Representative (EMIS) | Practice Manager, pilot practice A | Approved | 17/02/2027 |
| Pilot Practice Representative (TPP) | Practice Manager, pilot practice G | Approved with conditions* | 17/02/2027 |
| PCN Digital Lead | PCN Digital & Transformation Lead | Approved | 17/02/2027 |
| ICB Digital Primary Care Lead | NHS Cheshire & Merseyside ICB | Approved for pilot scope | 18/02/2027 |

*\* Condition: the TPP context-switch latency gap (RR-02) is measured weekly during hypercare and reported to the ICB Deployment Board.*

---

## 5. Performance Test Results

### 5.1. Scenario summary

| Scenario | Description | Criteria | Result | Met? |
|---|---|---|---|:-:|
| PT-01 Baseline | 800 concurrent, 30 min | P95 ≤ 250 ms | 191 ms | Yes |
| PT-02 Monday 08:00 | 5,000 concurrent, 90 min | P95 ≤ 400 ms, err ≤ 0.1% | 338 ms, 0.03% | Yes |
| PT-03 Stress | Ramp to breaking point | Sustain > 8,000 concurrent | Degraded at 11,200 | Yes |
| PT-04 Soak | 2,500 concurrent, 12 hours | No memory or queue leak | Stable, 0 pod restarts, queue fully drained | Yes |
| PT-05 Spike | 800 → 6,000 in 60 s | Auto-scale, no dropped requests, no dropped intents | Scaled in 88 s; 0.24% err in the first 35 s; 0 intents dropped | Met with note |
| **PT-06 Write-back backlog drain** | 50,000 queued intents after a 2-hour outage | Full drain, **0 duplicates**, ≤ 20% latency degradation | Drained in 47 min, **0 duplicates**, 14% degradation | Yes |
| PT-07 Campaign dispatch | 8 concurrent campaigns, 400,000 recipients | Complete, consent per recipient, no duplicates | Completed in 71 min, 0 duplicates | Yes |
| PT-08 ICB dashboard | 60 concurrent ICB-scope users | ≤ 5 s per dashboard | 3.2 s | Yes |

**PT-05 note:** during the first 35 seconds of the sudden ramp the error rate reached 0.24% while new nodes were provisioned. Mitigated by keeping 3 warm standby nodes during the 07:45–09:15 window on weekdays. After the adjustment the error rate fell to 0.05%. Critically, **no write intents were dropped** during the scale event — they queued and drained, which is the behaviour the architecture is designed for.

### 5.2. PT-02 detailed metrics (the most important scenario)

| Metric | SLA threshold | Measured | Safety margin |
|---|---|---|---|
| P50 latency | — | 71 ms | — |
| P95 latency | ≤ 400 ms | 338 ms | 16% |
| P99 latency | ≤ 1,000 ms | 812 ms | 19% |
| Max latency | — | 2.9 s | — |
| Error rate | ≤ 0.1% | 0.03% | 70% |
| Throughput | ≥ 1,200 req/s | 1,640 req/s | 37% |
| Digital Front Door first paint (4G) | ≤ 2 s | 1.5 s | 25% |
| RocketBar context switch | ≤ 1 s | 620 ms | 38% |
| Clinical record context read (P95) | ≤ 1.5 s | 1.18 s | 21% |
| **IM1 write acknowledgement (P95)** | ≤ 30 s | 11.4 s | 62% |
| **IM1 write success rate** | ≥ 99.5% | 99.91% | — |
| PostgreSQL CPU peak | ≤ 80% | 74% | 8% |
| PostgreSQL replication lag | ≤ 5 s | 0.9 s | 82% |
| Redis hit rate | — | 93.1% | — |
| Write-intent queue max depth | — | 6,180 (drained 4 min after peak) | — |
| Pod scale | — | 31 → 58 | — |

**Assessment:** the thinnest margin is PostgreSQL CPU at 8%. This is the single metric most likely to be exceeded by real load, because the simulation models 900 tenants with synthetic behaviour and real practices cluster their activity more tightly than the model assumes. Monitor closely for the first 30 days with a scale-up path ready.

### 5.3. Comparison with PACO v2

| Operation | PACO v2 | PACO v3 (BLX) | Improvement |
|---|---|---|---|
| Digital Front Door first paint (4G) | 4.8 s | 1.5 s | −69% |
| RocketBar context switch | 2.1 s | 620 ms | −70% |
| Handle a routine appointment request (reception, measured in UAT) | 4 min 10 s | 1 min 05 s | −74% |
| Provision a new practice tenant | ~10 working days | 1.4 working days (R2 self-service; R1 measured on the assisted process) | −86% |
| Detect a failed clinical write | Not detected | ≤ 30 min, alerted | — |
| Report module adoption per practice | Not possible | Real-time (R2) | — |

---

## 6. Security Test Results

Security testing was executed against a UK GDPR, DSP Toolkit and NHS DTAC-aligned control baseline, given that the platform processes special-category health data across multiple organisations.

### 6.1. Automated testing in the pipeline

| Type | Tool | Result |
|---|---|---|
| SAST | SonarQube + Semgrep | 0 Blocker, 0 Critical, 11 Major (all remediated) |
| SCA | Dependabot + SCA | 0 Critical/High vulnerabilities in dependencies |
| Container Scan | Trivy | 0 Critical CVEs; 2 High CVEs with no available patch (assessed as acceptable risk, documented) |
| Secret Scan | Gitleaks | 0 findings |
| DAST | OWASP ZAP | 0 High, 3 Medium (fixed), 6 Low |
| **Tenant isolation** | Automated suite, every build | **612/612 assertions denied access** |

### 6.2. CHECK-scheme penetration test

| Item | Detail |
|---|---|
| Performed by | CHECK-approved supplier (contract 2026/PT-BLX-02) |
| Duration | 22/03 – 31/03/2027 *(R2 window; the R1 pre-pilot test ran 26/01 – 04/02/2027)* |
| Method | Grey-box, with accounts across 5 roles including a partner-organisation account and a Blinx support account |
| Scope | Patient PWA, staff web application, RocketBar, API Management, IM1 adapter surface, tenant boundary, public infrastructure |

**Results (R1 pre-pilot test, 26/01 – 04/02/2027)**

| Severity | Initial findings | Remediated | Remaining |
|---|---:|---:|---:|
| Critical | 0 | — | **0** |
| High | 2 | 2 | **0** |
| Medium | 6 | 6 | **0** |
| Low | 11 | 7 | 4 (risk accepted, documented) |
| Informational | 18 | — | 18 |

**The two High vulnerabilities, both remediated**
1. **Rate limiting could be bypassed by manipulating the `X-Forwarded-For` header** — the WAF trusted a client-supplied header. Fix: Azure Front Door now overwrites the header and only the CDN-supplied client IP is trusted. Verified by re-test.
2. **A Blinx support token whose `elevation` claim had expired was still accepted for up to 90 seconds** due to a cached authorisation decision. Fix: elevation is re-evaluated on every request and is deliberately excluded from the authorisation cache. Verified by re-test.

The second finding is worth noting for what it says about the design: the elevation mechanism worked, but a generic performance optimisation applied to authorisation caching quietly weakened it. Time-bounded permissions and caching are a bad combination unless the exclusion is explicit.

**Tester's conclusion:** the platform meets a security standard appropriate for handling NHS special-category data across organisational boundaries. The tenant-isolation model in particular was described as "materially stronger than application-layer filtering, and demonstrably so." Full report: `BLX-PENTEST-R1-FINAL.pdf`.

### 6.3. Authorization testing

| Item | Test combinations | Result |
|---|---:|---|
| Role × Resource × Action | 9 × 48 × 4 = 1,728 | 1,728/1,728 matched the authorization matrix |
| **Cross-tenant access attempts** | 612 assertions | **All denied**; no response revealed whether the resource existed |
| Partner-organisation access outside consented scope | 94 scenarios | All denied at the data layer |
| Consent service unavailable (fail-closed check) | 12 scenarios | All denied; no permissive fallback observed |
| Blinx support elevation | 22 scenarios | Cannot be self-granted, self-extended or forged; practice always notified |
| IDOR (identifier manipulation) | 168 scenarios | All blocked |

---

## 7. Clinical Write-Back Assurance Results

*This section exists because it is the primary evidence for the highest-rated hazard in the project, and it is the result the Steering Committee should read first.*

### 7.1. Chaos and failover results

| Test | Condition | Requirement | Result |
|---|---|---|---|
| Pod kill with a non-empty queue | 4,300 queued intents, all pods killed | 0 loss | **0 lost, 0 duplicates** |
| Full regional failover | 4,300 queued intents, UK South → UK West | 0 loss, RTO ≤ 4 h | **0 lost, 0 duplicates, RTO 38 min** |
| Idempotent replay | 200 already-acknowledged intents replayed | 0 duplicate entries | **0 duplicates** |
| Per-patient ordering through failover | Entry followed by amendment | Order preserved | **Preserved** |
| Backlog drain after a 2-hour outage | 50,000 intents | Full drain, 0 duplicates | **Drained in 47 min, 0 duplicates** |
| Structural rejection handling | Invalid payload | Fail fast, no retry, alert | **Correct** |
| Sustained failure-rate alerting | < 99.5% for 15 min | Page on-call | **Paged in 15 min 20 s** |
| Deducted-patient intent | Patient no longer at practice | Quarantine, not discard | **Quarantined and surfaced** |

### 7.2. Read-back reconciliation over the UAT period

| Metric | Value |
|---|---|
| Total write intents processed | 512,847 |
| Acknowledged | 512,394 (99.91%) |
| Failed and alerted | 401 (0.078%) |
| Quarantined (deducted patients) | 52 (0.010%) |
| **Silently lost** | **0** |
| Entries read back and confirmed present in the clinical system (2% daily sample) | 10,248 sampled / 10,248 confirmed |
| Days with an unexplained reconciliation gap | **0 of 58** |

The 401 failures are not a defect — they are the mechanism working. Each one was alerted, surfaced to the practice, and either replayed successfully or resolved by staff. The number that matters is the one immediately below it.

---

## 8. Accessibility Audit Results

| Item | Detail |
|---|---|
| Performed by | Independent accessibility auditor |
| Standard | WCAG 2.2 Level AA; NHS Service Standard |
| Date | 08/02 – 12/02/2027 |
| Scope | All patient-facing journeys, RocketBar, and generated email content |
| Assistive technologies | NVDA, JAWS, VoiceOver, Dragon, screen magnifier, switch access |

| Level | Initial findings | Remediated | Remaining |
|---|---:|---:|---:|
| A | 3 | 3 | **0** |
| AA | 7 | 7 | **0** |
| AAA (advisory) | 9 | 4 | 5 (documented, not required) |

**Notable findings, all remediated**
- The red-flag interruption modal did not receive focus on open, so screen-reader users could continue answering questions beneath it. This is the most serious accessibility finding in the audit because it intersects with HAZ-001 — an accessibility defect on a safety control is a safety defect. Fixed and added to TC-A11Y-004 step 4.
- Link contrast in generated emails was outside the accessibility gate entirely (BLX-B0139). The axe gate now scans rendered message previews.
- The text-size control was not reachable by keyboard before the first form field.

An accessibility statement has been published, as required by the Public Sector Bodies Accessibility Regulations 2018.

---

## 9. Defect Statistics

*(Full details in document BLX-BUG-001)*

| Severity | Found | Closed | Open | Notes |
|---|---:|---:|---:|---|
| S1 — Blocker | 3 | 3 | **0** | Clear |
| S2 — Critical | 16 | 16 | **0** | Clear |
| S3 — Major | 41 | 38 | **3** | 2 must be closed before go-live |
| S4 — Minor | 56 | 46 | **10** | Deferral approved by the Business Owner |
| S5 — Trivial | 27 | 13 | **14** | Deferred to R2 |
| **Total** | **143** | **116** | **27** | |

| Clinical Impact | Found | Closed | Open |
|---|---:|---:|---:|
| High | 4 | 4 | **0** |
| Medium | 11 | 11 | **0** |
| Low | 23 | 21 | 2 |
| None | 105 | 80 | 25 |

### Risk assessment of the 27 open defects

| Group | Count | Risk assessment |
|---|---:|---|
| Must be closed before go-live (S3, P2) | 2 | Fixes ready, awaiting retest — expected complete 17/02 (BLX-B0141, BLX-B0144) |
| S3 with a practice-accepted workaround | 1 | Low risk, written acceptance on file |
| S4/S5 deferred with a plan | 24 | No operational impact; all have a specific target resolution date |
| **Clinical Impact ≥ Medium** | **0** | **None open — the release gate** |

---

## 10. Test-Exit Criteria Assessment

| # | Criterion (per Test Plan §7.2) | Threshold | Actual | Met? |
|---|---|---|---|:-:|
| 1 | No Critical defects remaining | 0 | 0 | Yes |
| 2 | No High/Blocker defects remaining | 0 | 0 | Yes |
| 3 | **No defect with Clinical Impact ≥ Medium remaining** | 0 | 0 | Yes |
| 4 | Open Medium defects accepted by the Business Owner | ≤ 10 | 3 (approval signed) | Yes |
| 5 | Test-case coverage of Must-Have requirements | 100% | 100% (142/142) | Yes |
| 6 | P1 test-case pass rate | 100% | 100% (442/442) | Yes |
| 7 | 100% pass on red-flag, patient-context, booking-confirmation and clinical-write cases | 100% | 100% | Yes |
| 8 | UAT pass rate, both clinical systems represented | ≥ 95% | 97.0% (6 EMIS, 6 TPP practices) | Yes |
| 9 | Performance tests meet SLA | All | 8/8 scenarios met | Yes |
| 10 | Pentest — no High/Critical vulnerabilities remaining | 0 | 0 | Yes |
| 11 | WCAG 2.2 AA audit — no outstanding A or AA issues | 0 | 0 | Yes |
| 12 | Tenant migration reconciliation | ≥ 99.99% | 100% across 3 dry-runs | Yes |
| 13 | **Clinical Safety Case Report signed by the CSO** | Signed | Signed 18/02/2027 | Yes |
| 14 | Rollback plan drilled, including per-tenant rollback | Executed | Drilled 03/02 (whole release 31 min; single tenant 6 min) | Yes |
| 15 | Operations documentation and runbooks complete | Yes | Handed over | Yes |

**Conclusion:** 15/15 criteria met.

---

## 11. Residual Risks and Monitoring Recommendations

| ID | Risk | Level | Recommendation |
|---|---|---|---|
| RR-01 | PostgreSQL CPU has only an 8% safety margin at simulated load; real practice activity clusters more tightly than the model | Amber | Monitor closely for the first 30 days; keep a scale-up path to a larger SKU ready (executable in ~10 minutes) |
| RR-02 | TPP SystmOne adapter has fewer real-world hours than the EMIS adapter; context switch measurably slower (780 ms vs 540 ms) and UAT pass rate 1.2 points lower | Amber | Measure weekly during hypercare; report to the ICB Deployment Board; treat any widening gap as a defect, not as variation |
| RR-03 | Pilot is 12 practices; adoption behaviour at 900 practices is not yet observable | Amber | This is precisely why the rollout is phased and why adoption telemetry (M08/R2) precedes Wave 2. Review carefully after Wave 1 |
| RR-04 | Adoption telemetry arrives in R2, so R1 pilot adoption must be measured manually | Amber | Weekly manual adoption review per pilot practice by the implementation team until M08 ships |
| RR-05 | Clinical system suppliers may change interface behaviour without notice — the root cause of the most serious defect in R1 | Amber | Read-back reconciliation is now permanent and is the detection mechanism. Monitor supplier partner bulletins monthly |
| RR-06 | External dependencies (PDS, NHS Login, National Data Opt-Out, SMS gateway) are outside our control | Amber | Degraded mode verified for all four; support staff trained on the procedure for an extended outage |
| RR-07 | Practice staff unfamiliar with new workflows in the first weeks | Amber | 2 named implementation contacts per pilot practice for 10 days; quick-reference cards at each workstation; digital champions briefed |
| RR-08 | Shared front-desk accounts remain common practice, mitigated but not eliminated | Yellow | Mitigation is in place (context keyed on workstation; patient identity on every confirm). Recommend the ICB encourage individual accounts, but the platform must not depend on it |

---

## 12. Lessons Learned for Subsequent Releases

**What to continue**
1. **Testing guarantees by breaking them.** The chaos and failover suite is the reason this report can state zero lost clinical writes as a measured fact rather than a design intention.
2. **Read-back reconciliation against the authoritative system.** Introduced after BLX-B0091; it is now the most valuable single control in the platform.
3. **Running UAT on practice workstations inside real workflow.** It cost scheduling flexibility and found the defects a lab never would.
4. **Both clinical systems on every clinical test case.** The EMIS/TPP behavioural differences were significant enough that a single-system pass would have been misleading.
5. **Requiring 100% pass on P1 with no exceptions, and giving the CSO an independent veto.** Neither was tested under pressure this release, but both need to exist before they are.

**What to improve for R2**
1. The requirement-defect rate was 21.7%, above the 15% threshold. ACT-022 ("state when the check occurs") is working but arrived late in R1 — apply it from the first refinement session of M10, where stale permissions grant access rather than send a message.
2. Two clinical-impact defects escaped to UAT against a target of zero. Both were found, but the escape route in each case was a test environment that did not model an organisational reality. Extend synthetic data and test conditions accordingly (TR-04, TD-07).
3. Run the write-back chaos suite **before** UAT for R2, not during. In R1 it ran late enough that BLX-B0091 was found by reconciliation rather than by the suite designed to find exactly that.
4. Obtain the TPP sandbox earlier. Waiting for it compressed the TPP adapter's testing window and is the most plausible explanation for RR-02.
5. Involve neighbourhood partner organisations in walkthroughs from the start of M10, as pilot practices were involved in M03.

---

## 13. Approvals

| Role | Name | Conclusion | Signature | Date |
|---|---|---|---|---|
| QA Lead | QA Lead, Project BLX | Recommend go-live with 3 conditions | __________ | 18/02/2027 |
| Solution Architect / Tech Lead | Tech Lead, Project BLX | Agree | __________ | 18/02/2027 |
| **Clinical Safety Officer** | Appointed CSO (DCB0129) | **Clinical Safety Case Report signed; no open hazard above Acceptable** | __________ | 18/02/2027 |
| Project Manager | PM, Project BLX | Agree | __________ | 18/02/2027 |
| Business Owner — Product / Clinical | Michaela Jones — Healthcare Product Lead | Approved | __________ | 18/02/2027 |
| ICB Digital Primary Care Lead | NHS Cheshire & Merseyside ICB | Approved for pilot scope | __________ | 19/02/2027 |
| CTO / Technology Owner | Chief Technology Officer | Go-live approved | __________ | 19/02/2027 |
