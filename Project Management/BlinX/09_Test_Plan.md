# TEST PLAN — PROJECT BLX (PACO PLATFORM 3.0)

| Item | Content |
|---|---|
| Document ID | BLX-TP-001 |
| Version | v1.2 |
| Issue date | 23/10/2026 (updated 08/01/2027) |
| Author | QA Lead, Project BLX |
| Approved by | Project Manager (PM), Project BLX; Michaela Jones — Healthcare Product Lead (Business Owner); Clinical Safety Officer (DCB0129) |
| Reference standard | ISO/IEC/IEEE 29119; NHS DCB0129 |

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; testing with **Jest** (`jest.config.js` confirmed); databases **RDS MySQL + PostgreSQL + Amazon Redshift**; branch model `development` → `pre-prod` → `uat` → `master`; infrastructure **AWS** (not Azure). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. Introduction

### 1.1. Purpose
This document defines the strategy, scope, approach, resources and schedule for testing PACO Platform 3.0 (Project BLX). It is the shared reference for the whole team, the basis for quality acceptance ahead of each go-live, and a source document for the DTAC and DCB0129 assurance evidence pack.

### 1.2. Audience
The QA team, the development team, the PM, the Business Owner, the Clinical Safety Officer, the Blinx Support & Implementation team, pilot practices, the commissioning ICB, and the independent penetration-test and accessibility-audit partners.

### 1.3. What makes testing this product different

PACO writes into someone else's system of record. Most defects in a conventional SaaS product are visible to the user who hit them. In PACO, the most dangerous class of defect is **invisible at the point of failure**: a consultation note that never reaches EMIS, a booking confirmation the clinical system never acknowledged, a red-flag response that routes to the routine queue. Nobody notices at the time; the harm surfaces later, to a different clinician, with no obvious cause.

The test strategy is shaped around that asymmetry. Three commitments follow from it, and they take precedence over coverage percentages and schedule:

1. **Every guarantee is tested by breaking something.** Queue durability, idempotent replay, failover with a non-empty queue and fail-closed behaviour are proven by inducing the failure, not by asserting the happy path.
2. **Every safety-critical rule is regression-tested on every build**, not per release. Red-flag rules and tenant isolation run on every commit.
3. **A clinical-impact defect is never traded against a date.** No release proceeds with an open clinical-impact defect, regardless of schedule pressure.

## 2. Test Scope

### 2.1. In scope

| Test type | Objective | Performed by |
|---|---|---|
| Unit Test | Correctness of each unit of code | Developer |
| Integration Test | Correctness when services communicate with one another | Developer + QA Automation |
| API Test | API contract, error codes, authorization | QA Automation |
| Functional / System Test | Full functionality per the SRS | QA Manual |
| End-to-End Test | Business flows spanning multiple modules (front door → triage → booking → coded write-back) | QA Manual + Automation |
| **Clinical System Integration Test (IM1)** | Read, appointment book, and coded write-back against EMIS Web **and** TPP SystmOne sandboxes | QA + integration engineer |
| **Write-back guarantee test** | Queue durability, retry, idempotent replay, dead-lettering, reconciliation, failover with a non-empty queue | QA + DevOps |
| **Red-flag regression** | Every active red-flag rule produces its expected escalation | QA Automation (every build) |
| **Tenant isolation test** | Every public API path denies cross-tenant access | QA Automation (every build) |
| **Consent & opt-out test** | Consent, preference, NDOO and Accessible Information Standard evaluated in the correct order, at the correct time, failing safe | QA + BA + DPO |
| Regression Test | Existing functionality is not broken after changes | QA Automation |
| Performance / Load Test | Meeting the performance SLA | QA + DevOps |
| Stress / Soak Test | Behaviour at peak load and under sustained load | QA + DevOps |
| Security Test | Vulnerabilities, authorization | DevOps + CHECK-scheme partner |
| **Accessibility Test (WCAG 2.2 AA)** | Automated scan on every build; external manual audit before each release | QA Automation + external auditor |
| Compatibility Test | Browsers, operating systems, mobile devices | QA Manual |
| Usability Test | Real practice staff and patients completing real tasks | UI/UX + BA + pilot practices + PPG |
| Tenant & Data Migration Test | Correctness and completeness migrating PACO v2 → v3 | QA + BA + Implementation |
| Notification Test | SMS/email delivery, templates, receipts, exclusions | QA Automation |
| WebRTC / Media Quality Test | Video consultation quality, jitter, packet loss, degradation, reconnection | QA + DevOps |
| Disaster Recovery Test | Actual RTO/RPO **and zero write-intent loss** | DevOps |
| UAT | Acceptance by pilot practices and the Business Owner | Business Owner + pilot practices |

### 2.2. Out of scope
| # | Item | Reason |
|---|---|---|
| OS-T-01 | Testing EMIS Web or TPP SystmOne themselves | Supplier responsibility; only the PACO side of the integration is tested |
| OS-T-02 | Testing Azure platform infrastructure | Covered by the Microsoft shared-responsibility model |
| OS-T-03 | Testing national services (NHS Login, PDS, NHS App, e-RS, MESH, NDOO) | Only PACO's integration and its degraded-mode behaviour are tested |
| OS-T-04 | Testing practice LAN/WiFi or practice workstation builds | Practice IT responsibility |
| OS-T-05 | Testing patients' own devices | Compatibility is tested against a defined browser/OS matrix, not against arbitrary hardware |

## 3. Test Strategy

### 3.1. Test pyramid

```
                       ╱╲
                      ╱  ╲          Manual E2E & UAT
                     ╱ 5% ╲         ~165 test cases
                    ╱──────╲
                   ╱        ╲       Automated E2E (Playwright)
                  ╱   14%    ╲      ~220 test cases
                 ╱────────────╲
                ╱              ╲    API & Integration Test
               ╱      31%       ╲   (xUnit, Testcontainers, WireMock)
              ╱                  ╲  ~780 test cases
             ╱────────────────────╲
            ╱                      ╲ Unit Test (xUnit, Vitest)
           ╱          50%           ╲ ~3,900 test cases
          ╱──────────────────────────╲
```

**Sitting outside the pyramid — always-on gates that run on every build regardless of level:**
- Red-flag rule regression (one test per active rule — currently 47)
- Tenant isolation (every public API path × every role — currently 612 assertions)
- Accessibility scan (axe, 0 violations at A/AA)
- Architecture conformance (no direct clinical-system calls, no ML in the triage path, no tenant query without RLS context)

### 3.2. Guiding principles

| # | Principle | Explanation |
|---|---|---|
| TS-01 | **Shift-left** | QA joins from refinement and reviews acceptance criteria before a story moves to Ready for Dev. Since ACT-022, QA specifically challenges any criterion that says a check happens without saying *when* |
| TS-02 | **Automate what repeats** | Every P1 regression test case must be automated within one sprint |
| TS-03 | **Risk-based testing** | Test depth follows the risk matrix (Section 4), not module size |
| TS-04 | **Patient safety is non-negotiable** | Every red-flag, patient-context, booking-confirmation and clinical-write test case must reach 100% pass, with no exceptions and no risk-accepted variances |
| TS-05 | **Test the guarantee by breaking it** | Durability, idempotency, ordering and fail-closed behaviour are proven by inducing failure — killing pods mid-queue, forcing failover with a non-empty queue, taking the consent service offline |
| TS-06 | **Never test with real patient data** | All non-production data is synthetic. There is no anonymisation path, because there is no copy of production data to anonymise (DC-04) |
| TS-07 | **Do not test your own code** | A developer may not act as the primary QA for a story they wrote |
| TS-08 | **Both clinical systems, always** | Any test case touching the clinical record is executed against both EMIS Web and TPP SystmOne. A pass on one is not a pass |

> **Note on TS-06.** This differs from common practice, where production data is anonymised for test environments. PACO cannot take that route: patient data never leaves production (DC-04, NFR-S-14), so realistic complexity has to be *manufactured* rather than borrowed. The cost is that the synthetic datasets in Section 5.2 must be deliberately dirty — mismatched demographics, missing NHS Numbers, inactive SNOMED concepts, patients registered at two organisations — or testing will be easier than reality. Dataset realism is reviewed each release; it is the main standing weakness of this approach and is treated as such.

### 3.3. Test-level matrix by module

| Module | Risk | Test level | Automation | Notes |
|---|---|---|---|---|
| M01 Digital Front Door & Patient Identity | High | Full + accessibility audit | 85% | Gateway to every patient journey; digital-exclusion risk |
| M02 Online Consultation & Total Triage | **Very high** | Full + exploratory + red-flag regression on every build | 80% | Red-flag escalation is the highest-rated hazard (HAZ-001) |
| M03 RocketBar & Quick Forms | **Very high** | Full + both clinical systems + context-switch scenarios | 70% | Wrong-patient risk (HAZ-002) |
| M04 Appointment Self-Booking & Care Navigation | **Very high** | Full + both clinical systems + concurrency testing | 80% | False-confirmation risk (HAZ-003) |
| M05 Virtual Consultation | High | Full + media-quality testing | 60% | Degradation and fallback paths |
| M06 Communications Hub | **Very high** | Full + dual-run of 2 campaign cycles + consent matrix | 80% | Consent, opt-out and mass-contact risk |
| M07 Clinical System Interoperability | **Very high** | Full + failure injection + failover + reconciliation | 75% | Lost-write risk (HAZ-005). The single highest-risk module |
| M08 Real-Time Analytics & Population Health | Medium | Standard + suppression and scope testing | 70% | Small-number disclosure risk |
| M09 Long-Term Condition Management | High | Full + recall closure verification | 70% | Missed or duplicated recall risk |
| M10 Neighbourhood Multi-Organisation Workspace | **Very high** | Full + consent matrix + fail-closed testing | 75% | Inappropriate cross-organisation disclosure risk |
| M11 Tenant Administration & Configuration | High | Full + isolation testing + inheritance matrix | 75% | A configuration defect affects every tenant at once |
| M12 National Integration Services | High | Full + degraded-mode testing | 65% | External dependencies; NDOO fail-safe behaviour |

## 4. Risk & Priority Matrix

| ID | Quality risk | Likelihood | Impact | Level | Test countermeasure |
|---|---|---|---|---|---|
| QR-01 | A red-flag response is not escalated and the patient waits in a routine queue | Low | Catastrophic | 🔴 | 100% of red-flag cases must pass; one automated test per active rule, run on every build; every rule change re-runs the full suite; clinician reviews the rule set each release |
| QR-02 | A consultation note or coded outcome never reaches the patient record, silently | Medium | Catastrophic | 🔴 | Failure-injection suite: kill the adapter mid-write, force 5 consecutive failures, restart the service with a non-empty queue, fail over to UK West with 4,000+ queued intents. Daily reconciliation must report zero unexplained gaps across a 14-day soak |
| QR-03 | An action is applied to the wrong patient after a clinical-system context switch | Low | Catastrophic | 🔴 | 60 context-switch scenarios including rapid switching, two workstations on one account, context lost mid-form, and a clinical system supplying no NHS Number. Both clinical systems |
| QR-04 | A patient is told they are booked when the clinical system has no appointment | Medium | Very high | 🔴 | Concurrency testing with 50 simultaneous bookings against 10 slots; forced acknowledgement failures; verify no confirmation message is dispatched without a clinical-system reference |
| QR-05 | A message is sent to a patient who has opted out or withdrawn consent | Medium | Very high | 🔴 | Full consent decision-table coverage (ACT-023): 96 combinations of NDOO × consent × preference × communication need. Withdrawal injected between scheduling and dispatch on every campaign test |
| QR-06 | A partner organisation sees information outside the consented scope | Low | Very high | 🔴 | Category-by-category filter verification at the data layer, not the UI; consent revoked mid-session; consent service taken offline to prove fail-closed; direct attempts on clinical-record endpoints from a partner token |
| QR-07 | One tenant's data is visible to another | Low | Very high | 🔴 | 612 automated cross-tenant assertions on every build; manual penetration of the tenant boundary during pentest; RLS verified by attempting queries with the tenant context deliberately unset |
| QR-08 | Tenant migration from v2 loses practice configuration, forms or coded audit history | Medium | Very high | 🔴 | 3 dry-run rounds; per-tenant reconciliation; 100% of published forms compared field by field; 5% random manual sample plus 100% of forms containing red-flag rules |
| QR-09 | A patient who cannot use the digital channel is excluded rather than routed | Medium | High | 🟠 | Accessibility audit at WCAG 2.2 AA; assisted-digital journey testing; AIS need honoured in every campaign test; verify the urgent-care banner cannot be configured off |
| QR-10 | An inactive SNOMED concept silently degrades coding quality | Medium | High | 🟠 | Terminology release rehearsal: promote a release in TEST, verify every published form and cohort definition is reported for impact before promotion is allowed |
| QR-11 | The platform is unavailable at 08:00 Monday, the estate-wide peak | Medium | High | 🟠 | PT-02 models the real Monday-morning surge across 900 tenants; 12-hour soak; spike test from 500 to 6,000 sessions in 60 seconds |
| QR-12 | Practices deploy but do not adopt, and it is not visible | High | Medium | 🟠 | Verify `DEPLOYED` and `ADOPTED` are reported as distinct states; verify the day-30 exception report fires; verify a practice can see its own position |

> QR-12 is a *product* risk being tested as a *quality* risk deliberately. The independent Cheshire & Merseyside evaluation found adoption uneven and unmeasurable; if the telemetry that fixes that is itself wrong, the project repeats the problem it set out to solve.

## 5. Test Environments

| Environment | Purpose | Infrastructure | Data | Access |
|---|---|---|---|---|
| **LOCAL** | Dev self-test | Docker Compose on the developer machine | Small synthetic seed | Developer |
| **DEV** | Continuous integration | AKS namespace `paco-dev`, PostgreSQL B2s | Auto-generated synthetic data | Dev, QA |
| **TEST** | Integration & clinical-system sandbox | AKS namespace `paco-test`, PostgreSQL D2ds v5 | Synthetic; **EMIS and TPP IM1 sandboxes paired** | Dev, QA, integration engineer |
| **UAT** | System test & UAT | AKS namespace `paco-uat`, PostgreSQL D4ds v5 | Synthetic at realistic scale (reset nightly) | QA, BA, pilot practice users |
| **PERF** | Performance testing | PROD-like configuration (provisioned on demand with Terraform, torn down after) | Synthetic at 900-tenant, 3-year scale | QA, DevOps |
| **STAGING** | Pre-go-live rehearsal & DR drills | Identical to PROD configuration, including UK West standby | Synthetic; migrated copies of v2 tenant configuration | DevOps, QA Lead |
| **PROD** | Live operations | Full multi-zone HA, Azure UK South (UK West DR) | Real data | End users |

### 5.1. Test data policy

| # | Rule |
|---|---|
| TD-01 | **Production patient data is never copied to any other environment, under any circumstance.** There is no approved anonymisation route, because the data never leaves production (DC-04) |
| TD-02 | All NHS Numbers in test data are in the **999 xxx xxxx** synthetic range reserved by NHS England |
| TD-03 | Synthetic data must be deliberately imperfect — mismatched demographics, absent NHS Numbers, duplicate identities across organisations, inactive SNOMED concepts, patients registered at two practices, deducted patients with queued write intents |
| TD-04 | Synthetic identities are stable across resets, so a patient's history remains coherent between test runs |
| TD-05 | UAT resets to the standard synthetic snapshot nightly at 22:00 |
| TD-06 | A fixed golden dataset for automation, unaffected by the reset |
| TD-07 | Dataset realism is formally reviewed before each release; gaps found in UAT that the synthetic data could not have produced are logged and the datasets extended |

### 5.2. Standard test datasets

| Dataset | Content | Used for |
|---|---|---|
| DS-01 | 12 tenants: 6 EMIS practices, 4 TPP practices, 1 PCN, 1 ICB — plus 3 neighbourhood partner organisations | All modules, tenant isolation |
| DS-02 | 5,000 synthetic patients across all demographics, including 400 with Accessible Information Standard needs, 300 with no NHS Number, 120 registered at two organisations | M01, M06, M10 |
| DS-03 | 47 red-flag rules with their expected escalation outcomes, plus 30 near-miss answer sets that must **not** escalate | M02 (every build) |
| DS-04 | 120 published form versions across the inheritance hierarchy, including 20 local overrides and 8 containing locked national rules | M02, M11 |
| DS-05 | 400 IM1 sandbox scenarios: successful writes, timeouts, structural rejections, deducted patients, duplicate replays | M07 |
| DS-06 | 96 consent combinations (NDOO × consent × communication preference × AIS need) with expected send/exclude outcomes | M06, M12 |
| DS-07 | 2,000 appointment slots across 14 slot types with age, cohort and clinician eligibility restrictions | M04 |
| DS-08 | 30 cohort definitions across 8 long-term conditions, with exception-coded patients and multi-condition patients | M08, M09 |
| DS-09 | 40 sharing agreements across 3 partner types, with granted, withdrawn and expired consents | M10 |
| DS-10 | Full-estate synthetic load: 900 tenants, 8.1m patients, 3 years of history | PERF |
| DS-11 | A complete PACO v2 tenant export for 20 practices, including deliberately drifted cloned forms | Migration |

## 6. Test Tools

| Purpose | Tool | Notes |
|---|---|---|
| Test-case management & execution | **Xray for Jira** | Linked directly to User Stories (Jira project key **BLX**) |
| Defect management | **Jira** (issue type Bug) | Carries `Clinical Impact` and `Hazard Reference` fields |
| Hazard tracking | **Confluence Hazard Log** (DCB0129) | Owned by the Clinical Safety Officer; linked from Jira |
| Automated API Test | **xUnit** + **RestSharp** | Runs in the pipeline |
| Integration Test | **Testcontainers** | Real PostgreSQL, Redis, Service Bus emulator in containers |
| External service mocking | **WireMock** | IM1, GP Connect, PDS, NHS Login, NDOO stubs with fault injection |
| Contract Test | **Pact** | Verifies consumer–provider contracts |
| E2E Web | **Playwright** (TypeScript) | Chrome, Edge, Firefox, Safari; mobile viewports |
| Performance | **k6** + Grafana | Scenarios scripted in JavaScript |
| WebRTC / media QoS | **testRTC** | Media quality, jitter, packet loss, degradation, reconnection |
| **Chaos / failure injection** | **Chaos Mesh** on AKS | Pod kill, network partition, dependency latency — used to prove the write-back guarantees |
| Accessibility (automated) | **axe-core** | Every UI build; 0 violations at A/AA is a hard gate |
| Accessibility (manual) | External auditor + **NVDA / VoiceOver / JAWS** | Before each release |
| Security SAST | **SonarQube** + **Semgrep** | In the pipeline |
| Security DAST | **OWASP ZAP** + **Burp Suite** | Weekly on UAT |
| Dependency Scan | **GitHub Dependabot** + SCA | In the pipeline |
| Container Scan | **Trivy** | In the pipeline |
| Secret Scan | **Gitleaks** | In the pipeline |
| Monitoring during tests | **Grafana + Azure Monitor** | Observe resource usage and queue depth during load and chaos tests |
| CI/CD | **GitHub Actions** | Test stages gate every build |

## 7. Entry and Exit Criteria

### 7.1. Entry criteria

| Level | Criteria |
|---|---|
| **Story-level** | Code merged into `develop`; pipeline green including all always-on gates; unit test coverage ≥ 80%; deployed to DEV; acceptance criteria unchanged for the past 24 hours; any hazard raised and recorded |
| **Sprint-level (SIT)** | ≥ 90% of the sprint's stories are Ready for QA; smoke test on UAT passes; synthetic test data loaded; both IM1 sandboxes reachable |
| **UAT** | SIT complete with pass rate ≥ 95%; no remaining Critical/High bugs; **zero open clinical-impact defects**; UAT scripts approved by the BA and Business Owner; pilot practice users trained |
| **Performance Test** | PERF environment built and verified; dataset DS-10 loaded; baseline metrics recorded |
| **Accessibility audit** | All automated axe gates passing; the auditor has the full journey inventory |

### 7.2. Exit criteria

| Level | Criteria |
|---|---|
| **Sprint-level** | 100% of P1 test cases pass; ≥ 95% of P2 test cases pass; 0 Critical bugs; ≤ 2 High bugs with a clear remediation plan; **0 open clinical-impact defects**; 0 open hazards rated Unacceptable |
| **Release-level** | 0 Critical bugs; 0 High bugs; ≤ 10 Medium bugs accepted by the Business Owner; 100% requirement-test coverage of Must-Have items; **100% pass on every red-flag, patient-context, booking-confirmation and clinical-write test case**; performance test meets the SLA; pentest has no remaining High/Critical findings; WCAG 2.2 AA audit clear of A and AA issues; **Clinical Safety Case Report signed by the CSO** |
| **UAT** | ≥ 95% of UAT scripts pass; Business Owner signs written acceptance; all Critical/High feedback resolved; pilot practices from **both** clinical systems represented in the sample |

### 7.3. Suspension & resumption criteria

**Suspend testing when:**
- The UAT environment is unavailable for > 4 hours
- Either IM1 sandbox is unavailable for > 8 hours (testing continues against the other, but no release-level exit can be claimed)
- A Critical bug is found that blocks > 30% of test cases
- **Any defect is found that could cause a clinical write to be lost silently** — testing stops and the whole team moves to root cause
- The deployed build is not the expected version
- Test data is severely corrupted

**Resume when:** the cause of suspension has been resolved, the smoke test passes, and the QA Lead confirms. For a suspension triggered by a lost-write defect, the Clinical Safety Officer must also confirm before testing resumes.

## 8. Test Schedule

| Phase | Timing | Content | Performed by |
|---|---|---|---|
| Sprint-level testing | S4 → S16 (continuous) | Per-story functional test, end-of-sprint regression | QA team |
| **Always-on gates** | Every build, S4 onward | Red-flag regression, tenant isolation, accessibility, architecture conformance | Pipeline |
| Integration Test round 1 | 21/12/2026 – 08/01/2027 | Integration of M01–M04, M07 against both IM1 sandboxes | QA + Dev |
| Performance Test round 1 | 04/01 – 08/01/2027 | Baseline, early bottleneck detection | QA + DevOps |
| **Write-back chaos suite round 1** | 11/01 – 15/01/2027 | Pod kill, queue durability, idempotent replay, reconciliation | QA + DevOps |
| Tenant migration dry-run 1 | 08/02 – 12/02/2027 | Trial migration of 20 v2 tenants | QA + BA + Implementation |
| SIT Release R1 | 25/01 – 05/02/2027 | System test of R1 | QA team |
| Accessibility audit round 1 | 08/02 – 12/02/2027 | External WCAG 2.2 AA audit of patient journeys | External auditor |
| UAT Release R1 | 08/02 – 17/02/2027 | Pilot practice acceptance (6 EMIS, 6 TPP) | Pilot practices + Business Owner |
| **Go-live R1 (pilot)** | 20/02/2027 | | |
| SIT Release R2 | 22/03 – 02/04/2027 | Neighbourhood & analytics testing | QA team |
| **Security Pentest (CHECK scheme)** | 22/03 – 31/03/2027 | Independent penetration test | CHECK-approved partner |
| Tenant migration dry-run 2 | 23/03 – 27/03/2027 | Migration at batch scale (60 tenants) | QA + Implementation |
| UAT Release R2 | 30/03 – 07/04/2027 | | Pilot practices + ICB |
| **Go-live R2** | 10/04/2027 | | |
| Performance Test round 2 | 19/04 – 23/04/2027 | Full-estate load (900 tenants) | QA + DevOps |
| **Write-back chaos suite round 2 + DR drill** | 26/04 – 28/04/2027 | Failover to UK West with a non-empty queue; prove zero write-intent loss | DevOps + QA |
| Tenant migration dry-run 3 | 03/05 – 07/05/2027 | Final round, cutover timing measurement | QA + BA |
| Accessibility audit round 2 | 03/05 – 07/05/2027 | Full patient and staff journey audit | External auditor |
| SIT Release R3 | 03/05 – 12/05/2027 | Full-system testing | QA team |
| Comprehensive UAT | 10/05 – 22/05/2027 | Final acceptance | Business Owner + ICB |
| **Go-live R3** | 15/05/2027 | | |

## 9. Performance Test Plan

### 9.1. Load scenarios

| Scenario | Description | Virtual users | Duration | Pass criteria |
|---|---|---|---|---|
| PT-01 Baseline | Normal weekday load | 800 concurrent | 30 min | P95 ≤ 250 ms |
| PT-02 Monday 08:00 | The real estate-wide peak — every practice opening simultaneously | 5,000 concurrent (5-min ramp) | 90 min | P95 ≤ 400 ms, error ≤ 0.1% |
| PT-03 Stress | Ramp until degradation | 800 → 12,000 | Until failure | Breaking point must exceed 8,000 concurrent |
| PT-04 Soak | Sustained medium load, detect memory and queue leaks | 2,500 concurrent | 12 hours | Memory does not grow linearly; no pod restarts; write-intent queue drains fully |
| PT-05 Spike | Sudden surge (a national campaign SMS landing at once) | 800 → 6,000 in 60 seconds | 30 min | System auto-scales; no lost requests; no dropped write intents |
| PT-06 Write-back backlog drain | 50,000 queued write intents released at once after a simulated 2-hour clinical-system outage | 1,000 concurrent + backlog | 2 hours | Backlog fully drained; **zero duplicates**; P95 request latency does not degrade more than 20% |
| PT-07 Campaign dispatch | 8 concurrent ICB-scale campaigns totalling 400,000 recipients | 500 concurrent + dispatch | 1 hour | Dispatch completes; consent evaluated per recipient; no duplicate sends |
| PT-08 ICB dashboard | 60 users opening ICB-scope dashboards across 350 practices concurrently | 60 concurrent | 30 min | Each dashboard ≤ 5 seconds |

> **PT-06 is the scenario the architecture is most likely to fail.** A two-hour clinical-system outage during core hours is a realistic event, and the backlog it creates is exactly the condition under which an idempotency or ordering defect would produce duplicate entries in patient records. It is run at every performance round, not only the final one.

### 9.2. User-behaviour distribution in scenario PT-02

| Action | Weight | Notes |
|---|---:|---|
| Patient opens the Digital Front Door | 24% | The 08:00 surge is overwhelmingly patient-side |
| Patient completes and submits a Health Form | 16% | |
| Staff open the submission queue | 13% | Polled every 30 seconds |
| RocketBar patient context switch | 12% | Highest-frequency staff action |
| Appointment slot query | 9% | Reads the live clinical-system book |
| Appointment booking | 6% | Writes to the clinical system |
| Quick Send message | 6% | |
| Quick Form filing (coded write) | 5% | |
| Clinical record context read | 5% | |
| Dashboard / analytics | 4% | |

## 10. Security Test Plan

| Type | Content | Frequency | Performed by |
|---|---|---|---|
| SAST | Scan source code for vulnerabilities | Every commit | Pipeline (SonarQube, Semgrep) |
| SCA | Scan dependency packages | Every build | Pipeline (Dependabot + SCA) |
| Container Scan | Scan container images | Every build | Pipeline (Trivy) |
| Secret Scan | Detect committed credentials | Every commit | Pipeline (Gitleaks) |
| **Tenant isolation** | 612 cross-tenant assertions across every public API path × role | **Every build** | Pipeline (automated) |
| DAST | Scan the running application | Weekly | OWASP ZAP + Burp Suite on UAT |
| Authorization testing | 9 roles × 48 resources × 4 actions, plus the partner-organisation consent dimension | Every release | QA (automated) |
| **CHECK-scheme penetration test** | Comprehensive external penetration test | Before each major go-live | CHECK-approved partner |
| UK GDPR / DSPT compliance testing | Consent capture, subject access, erasure, retention, audit immutability | Before go-live R2 and R3 | BA + DPO |
| DTAC evidence verification | Every DTAC criterion has current, versioned evidence | Before go-live R3 | QA Lead + CSO |

**Focused security test checklist (OWASP Top 10, OWASP API Top 10, plus PACO-specific)**
1. Broken Object Level Authorization — attempt to read another tenant's submissions, patients and campaigns by changing identifiers
2. **Tenant boundary** — attempt every public API path with a token scoped to a different tenant; attempt with the RLS context deliberately unset
3. Broken Authentication — expired tokens, tokens from another environment, tampered payloads, a support token with no `elevation` claim
4. Excessive Data Exposure — verify no endpoint returns clinical content outside the consented category set
5. Injection — SQL, command, and template injection in form definitions and campaign templates
6. Mass Assignment — attempt to set `tenants`, `roles` or `elevation` via the request body
7. Security Misconfiguration — security headers, CORS, verbose errors, error messages leaking patient data (API-10)
8. Rate-limiting bypass — including whether a tenant can exhaust another tenant's quota
9. **Encryption verification** — confirm NHS Number, demographics and form answers are genuinely encrypted at rest and unreadable to a database administrator
10. **Audit immutability** — confirm audit records cannot be altered or deleted by any role, including system administrator
11. **Support elevation** — confirm elevation cannot be self-granted, cannot be silently extended, and always notifies the practice
12. **Fail-closed verification** — take the consent service offline and confirm cross-organisation access is denied rather than falling back to a cached permissive state

## 11. Tenant & Data Migration Test Plan (PACO v2 → v3)

### 11.1. Reconciliation method

| Level | Method | Acceptance threshold |
|---|---|---|
| Level 1 — Record count | Compare record counts source ↔ target per tenant per entity | 100% match |
| Level 2 — Configuration | Compare every tenant setting, branding value, capacity rule and routing rule | 100% match |
| Level 3 — Form fidelity | Compare every published form version field by field, including SNOMED bindings and red-flag rules | 100% match — a form is not migrated correctly unless it is identical |
| Level 4 — Checksum | Hash of key fields per record | ≥ 99.99% match |
| Level 5 — Manual sample | BA and Implementation manually verify 5% of random records + **100% of forms containing red-flag rules** | 100% correct |
| Level 6 — Business | Select 10 practices and verify a complete patient journey end to end on the migrated tenant | 100% correct |

### 11.2. Edge cases requiring special testing
- Cloned forms that have drifted apart between practices — which parent do they inherit from after migration?
- Practices that ran a partial v2 deployment (messaging only, no Digital Front Door)
- Patients registered at two migrating practices with conflicting consent state
- In-flight form submissions at the moment of cutover
- **Queued v2 write intents that have not yet reached the clinical record at cutover**
- Practices that changed clinical system (EMIS → TPP) during the v2 period
- Campaign schedules that straddle the cutover
- Consent records with no recorded purpose (v2 did not always capture one)
- Practices that have since merged or closed, and their ODS codes
- Audit records referencing users who no longer exist

> The most dangerous item in that list is the fifth. A v2 write intent queued but unacknowledged at cutover exists in neither system's completed state. Every migration dry-run must deliberately create this condition and prove the intent is carried across and completed, not dropped.

## 12. Resources & Assignment

| Role | Person | Responsibility |
|---|---|---|
| QA Lead | QA Lead, Project BLX | Strategy, planning, reporting, approval of exit criteria |
| QA Manual | QA Manual Engineer | Functional and exploratory testing across all modules |
| QA Automation | QA Automation Engineer | Automated suite, always-on gates, chaos suite, CI integration |
| Performance Engineer | DevOps/Cloud Engineer (dual role) | k6 scenarios, chaos injection, results analysis |
| Clinical Safety Officer | Appointed CSO (0.4 FTE) | Hazard Log, clinical test-case review, release sign-off |
| Security Tester | CHECK-approved external partner | Penetration test |
| Accessibility Auditor | External accessibility partner | WCAG 2.2 AA audit |
| Business Tester | 12 pilot practices (6 EMIS, 6 TPP) + ICB digital team | UAT |
| Patient Tester | Patient Participation Group representatives | Patient journey usability and accessibility testing |

> The QA team is 2 people for a 12-module platform. That is the tightest constraint in this plan, and it is the reason the always-on gates in Section 3.1 exist: anything that must never regress is automated into the pipeline rather than depending on manual regression capacity that does not exist. TR-05 below tracks the residual risk.

## 13. Handover & Reporting

| Deliverable | Frequency | Recipient |
|---|---|---|
| Test Execution Report (Xray) | Daily during SIT/UAT | PM, Tech Lead |
| Defect Report | Daily | Dev team, PM |
| **Clinical-impact defect report** | Immediately on discovery | CSO, PM, Business Owner |
| **Hazard Log review record** | End of each sprint | CSO, Steering Committee |
| Sprint Test Summary | End of each sprint | Whole team |
| Performance Test Report | After each round | PM, Solution Architect, CTO |
| **Write-back chaos suite report** | After each round | CTO, CSO, PM |
| Security Test Report | After each round | CTO, PM |
| Accessibility Audit Report | After each audit | Business Owner, PM, published accessibility statement |
| Tenant Migration Reconciliation Report | After each dry-run | PM, Business Owner, Implementation Lead |
| **Test Summary Report** | Before each go-live | Steering Committee, ICB Deployment Board |
| **Clinical Safety Case Report** | Before each go-live | Signed by the CSO; provided to deploying organisations for DCB0160 |
| UAT Sign-off Form | End of UAT | Signed by the Business Owner |

## 14. Testing-Activity Risks

| ID | Risk | Countermeasure |
|---|---|---|
| TR-01 | IM1 sandbox access from one or both clinical system suppliers is delayed or withdrawn | WireMock IM1 stubs built from the specification in Sprint 3, with fault injection, so functional testing is never blocked. Sandbox time is booked in advance and treated as a scarce resource. **No release-level exit is claimed on stubs alone** |
| TR-02 | National services (NHS Login, PDS, NDOO, NHS App) have limited or no supplier test environments | Stub every national dependency with realistic latency and failure modes; register early for national integration environments; test degraded mode more thoroughly than the happy path, since degraded mode is what stubs model well |
| TR-03 | Pilot practice staff cannot free up time for UAT — they are running clinical services | Schedule UAT 8 weeks ahead with ICB backing; run sessions in short blocks matched to practice rotas; never require a full day; provide reserve practices for both clinical systems |
| TR-04 | Synthetic test data is cleaner than reality, so defects only surface in production | TD-03 and TD-07: datasets are deliberately dirty and formally reviewed each release. Every production defect that synthetic data could not have produced results in a dataset extension, tracked as an action |
| TR-05 | QA capacity is 2 people for 12 modules and rises sharply in the final phase | Always-on automated gates carry everything that must never regress; automation ratio targeted above 75% for high-risk modules; the plan explicitly accepts that exploratory testing depth is the first thing to suffer under pressure, and the QA Lead reports it rather than absorbing it |
| TR-06 | The Clinical Safety Officer is 0.4 FTE and is a single point of approval for every release | Clinical test-case review is scheduled at sprint start, not sprint end; the `Clinical Safety Check` WIP limit of 4 surfaces overload early; a deputy CSO is identified and briefed for absence cover |
| TR-07 | Flaky automated tests erode confidence in the always-on gates | A flaky test in a safety gate is treated as a Critical defect, not an annoyance: fixed or the gate is repaired within 24 hours. Flaky rate tracked weekly and reported to the Steering Committee |
| TR-08 | Chaos and failover testing requires environments and windows that compete with UAT | STAGING is dedicated to chaos and DR work; the two rounds are scheduled outside UAT windows and are protected — they are not moved to accommodate schedule pressure elsewhere |
