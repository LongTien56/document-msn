# TEST PLAN — PROJECT BIO (FEV3R PLATFORM 2.0)

| Item | Content |
|---|---|
| Document ID | BIO-TP-001 |
| Version | v1.2 |
| Issue date | 15/10/2026 (updated 05/01/2027) |
| Author | QA Lead, Project BIO |
| Approved by | Project Manager (PM), Project BIO; Dr. Sashidharan Janisein — Medical Director (Business Owner) |
| Reference standard | ISO/IEC/IEEE 29119 |

---

## 1. Introduction

### 1.1. Purpose
This document defines the strategy, scope, approach, resources, and schedule for testing the FEV3R Platform 2.0 (Project BIO). It is the shared reference for the whole team and the basis for quality acceptance ahead of each go-live.

### 1.2. Audience
The QA team, the development team, the PM, the Business Owner, the operations team, and the independent verification/pentest partner.

## 2. Test Scope

### 2.1. In scope

| Test type | Objective | Performed by |
|---|---|---|
| Unit Test | Correctness of each unit of code | Developer |
| Integration Test | Correctness when services communicate with one another | Developer + QA Automation |
| API Test | API contract, error codes, authorization | QA Automation |
| Functional / System Test | Full functionality per the SRS | QA Manual |
| End-to-End Test | Business flows spanning multiple modules (consult → prescription → delivery) | QA Manual + Automation |
| Regression Test | Existing functionality is not broken after changes | QA Automation |
| Performance / Load Test | Meeting the performance SLA | QA + DevOps |
| Stress / Soak Test | Behaviour at peak load and under sustained load | QA + DevOps |
| Security Test | Security vulnerabilities, authorization | DevOps + pentest partner |
| Compatibility Test | Browsers, operating systems, devices (iOS/Android/web) | QA Manual |
| Usability Test | End-user usability | UI/UX + BA + champion users |
| Data Migration Test | Correctness and completeness when migrating data (legacy FEV3R v1 → v2) | QA + BA + Finance |
| Interoperability Test | HL7 FHIR R4 standard with partner systems | QA + integration engineer |
| WebRTC / Media Quality Test | Chat/voice/video consult media quality, jitter, packet loss, connection recovery | QA + DevOps |
| Notification Test | WhatsApp Business API / push / email delivery, templates, reminders | QA Automation |
| Disaster Recovery Test | Actual RTO/RPO | DevOps |
| UAT | Acceptance by business users | Business Owner + users |

### 2.2. Out of scope
| # | Item | Reason |
|---|---|---|
| OS-T-01 | Testing of end-user mobile device hardware | Manufacturer responsibility; devices are already certified |
| OS-T-02 | Testing of AWS internal infrastructure | Covered by the AWS shared-responsibility model |
| OS-T-03 | Testing of third-party systems (payment gateways FPX/iPay88/Billplz, WhatsApp Business API, courier/logistics platforms) | Only the integration on the BIO side is tested |
| OS-T-04 | Testing of corporate/clinic LAN/WiFi networks | Handled by the Infrastructure function |

## 3. Test Strategy

### 3.1. Test pyramid

```
                       ╱╲
                      ╱  ╲          Manual E2E & UAT
                     ╱ 5% ╲         ~180 test cases
                    ╱──────╲
                   ╱        ╲       Automated E2E (Playwright)
                  ╱   15%    ╲      ~240 test cases
                 ╱────────────╲
                ╱              ╲    API & Integration Test
               ╱      30%       ╲   (RestAssured, Testcontainers)
              ╱                  ╲  ~850 test cases
             ╱────────────────────╲
            ╱                      ╲ Unit Test (JUnit 5, Jest)
           ╱          50%           ╲ ~4,200 test cases
          ╱──────────────────────────╲
```

### 3.2. Guiding principles

| # | Principle | Explanation |
|---|---|---|
| TS-01 | **Shift-left** | QA joins from refinement and reviews acceptance criteria before a story moves to Ready for Dev |
| TS-02 | **Automate what repeats** | Every P1 regression test case must be automated within one sprint |
| TS-03 | **Risk-based testing** | Prioritize test depth according to the risk matrix (Section 4) |
| TS-04 | **Patient safety is a non-negotiable criterion** | Every feature related to medication, allergies, and critical results must reach 100% pass, with no exceptions |
| TS-05 | **Test with anonymized real data** | Test data is drawn from PROD (after anonymization) to reflect real-world complexity |
| TS-06 | **Do not test your own code** | A developer may not act as the primary QA for a story they wrote |

### 3.3. Test-level matrix by module

| Module | Risk | Test level | Automation | Notes |
|---|---|---|---|---|
| M01 Patient Onboarding & Identity | High | Full | 85% | Gateway to every flow (eKYC, consent) |
| M02 Teleconsultation | **Very high** | Full + exploratory + media-quality testing | 70% | Affects patient safety; legal dimension; WebRTC media |
| M03 Electronic Health Records (EHR) | **Very high** | Full + testing with real FHIR payloads | 60% | Critical values; wrong-patient risk |
| M04 E-Prescription & Pharmacy | **Very high** | Full + review by a clinical pharmacist | 75% | Drug interactions, allergies |
| M05 Medication Delivery & Fulfilment | **Very high** | Full + independent numeric reconciliation | 80% | Fulfilment SLA and delivery accuracy |
| M06 Doctor / Provider Console | High | Full | 65% | e-MC (medical certificate), rostering |
| M07 Patient App & Web Portal | Medium | Full | 70% | Reputational risk |
| M08 Subscription, Billing & Payments | **Very high** | Full + reconciliation with Finance | 85% | Financial figures, revenue recognition |
| M09 Corporate / Employer Management | Medium | Standard | 70% | Eligibility, contracts |
| M10 Employer Health Analytics Dashboard | High | Full | 75% | Utilization and workforce-health reporting |
| M11 CRM, Engagement & Notifications | High | Full + dual-run of 2 campaign cycles | 70% | WhatsApp/push/email delivery |
| M12 Analytics, BI & Data Platform | Medium | Standard | 50% | |
| Integration | **Very high** | Full + testing with real external systems | 55% | External dependencies |

## 4. Risk & Priority Matrix

| ID | Quality risk | Likelihood | Impact | Level | Test countermeasure |
|---|---|---|---|---|---|
| QR-01 | Allergy alert does not fire → patient suffers an adverse drug reaction | Low | Catastrophic | 🔴 | 100% of allergy test cases must pass; test with 50 real active-ingredient combinations; clinical pharmacist reviews results |
| QR-02 | Critical lab/test value is not notified | Low | Catastrophic | 🔴 | Test all 28 indicators with critical thresholds; test escalation when the doctor does not acknowledge |
| QR-03 | Lab result assigned to the wrong patient | Very low | Catastrophic | 🔴 | Test HL7 FHIR with 200 payloads including noise, including same name/date-of-birth cases |
| QR-04 | Subscription fee or plan entitlement calculated incorrectly | Medium | Very high | 🔴 | 120 billing test cases across all plan/entitlement combinations (Premium/Value/Access); independent reconciliation with an Excel workbook prepared by Finance |
| QR-05 | Malformed insurer/employer claim file → mass rejection by the payer | Medium | Very high | 🔴 | Submit test files to the insurer/employer test environment 30 days in advance; test 42 validation rules |
| QR-06 | Accounting entry incorrect or unbalanced | Medium | Very high | 🔴 | Reconcile 100% of transactions in a sample month; verify the constraint Σ Debit = Σ Credit |
| QR-07 | Data migration loses or corrupts data | Medium | Very high | 🔴 | 3 dry-run rounds; reconcile via checksum and a random 5% sample manually verified by a BA |
| QR-08 | Patient data leak | Low | Very high | 🟠 | Third-party pentest; test authorization for 12 roles × 40 resources (PDPA 2010) |
| QR-09 | System crashes during peak consult load | Medium | High | 🟠 | Load test simulating the real 24/7 peak pattern; 12-hour soak test |
| QR-10 | Wrong batch dispatched, no traceability on recall | Low | High | 🟠 | Test FEFO with 30 batch/expiry scenarios; test the full recall flow |
| QR-11 | Digitally signed record (e-prescription / e-MC) is not legally valid | Low | High | 🟠 | Verify the signature with an independent tool; test with 3 different signing methods/certificates |
| QR-12 | Subscription proration/renewal charged incorrectly | Medium | High | 🟠 | Dual-run 2 billing cycles against the legacy system, reconciling per subscriber |

## 5. Test Environments

| Environment | Purpose | Infrastructure | Data | Access |
|---|---|---|---|---|
| **LOCAL** | Dev self-test | Docker Compose on the developer machine | Small seed data | Developer |
| **DEV** | Continuous integration | EKS namespace `bio-dev`, Aurora db.t4g.medium | Auto-generated data | Dev, QA |
| **UAT** | System test & UAT | EKS namespace `bio-uat`, Aurora db.r7g.large | Anonymized PROD copy (refreshed weekly) | QA, BA, business users |
| **PERF** | Performance testing | PROD-like configuration (provisioned on demand with Terraform, torn down after the test) | Synthetic data at 3-year scale | QA, DevOps |
| **STAGING** | Pre-go-live rehearsal | Identical to PROD configuration | Anonymized PROD copy | DevOps, QA Lead |
| **PROD** | Live operations | Full multi-AZ HA on AWS ap-southeast-5 (Malaysia) | Real data | End users |

### 5.1. Test data policy

| # | Rule |
|---|---|
| TD-01 | **Strictly forbidden** to use non-anonymized PROD data in any environment other than PROD |
| TD-02 | Anonymization must be consistent: the same patient is always replaced by the same synthetic identity, so consult history remains coherent |
| TD-03 | Fields to anonymize: full name, IC/passport number, phone, email, detailed address, bank account number. Retained: age (rounded), gender, condition code, clinical data |
| TD-04 | The UAT data-refresh job runs at 22:00 every Sunday and resets to the standard snapshot at 22:00 daily |
| TD-05 | A fixed golden dataset for automation, unaffected by the reset |

### 5.2. Standard test datasets

| Dataset | Content | Used for |
|---|---|---|
| DS-01 | 50 patients across all combinations: Premium/Value/Access plans, with/without family accounts, entitlement tiers, with/without allergies | M01, M08 |
| DS-02 | The 200 most common ICD-10 codes | M02 |
| DS-03 | 300 medicines from the approved catalog with drug-interaction data and active-ingredient mapping | M04 |
| DS-04 | 200 sample HL7 FHIR R4 payloads (normal, abnormal, critical, malformed) | M03 |
| DS-05 | 30 document/lab-result uploads (PDF and image) | M03 |
| DS-06 | 1,000 complete consult records for one month to test billing/settlement | M08 |
| DS-07 | One month of accounting vouchers with a reconciliation answer key prepared by Finance | M08 |
| DS-08 | 100 medicine batches in various expiry states | M05 |
| DS-09 | Corporate enrolment data for 200 employees across all plan tiers and eligibility types | M09 |
| DS-10 | Synthetic data at 3-year scale (2.1 million consults) for performance testing | PERF |

## 6. Test Tools

| Purpose | Tool | Notes |
|---|---|---|
| Test-case management & execution | **Zephyr Scale for Jira** | Linked directly to User Stories (Jira project key **BIO**) |
| Defect management | **Jira** (issue type Bug) | |
| Automated API Test | **RestAssured** + JUnit 5 | Runs in the pipeline |
| Integration Test | **Testcontainers** | Real PostgreSQL, Kafka, Redis in containers |
| Contract Test | **Pact** | Verifies consumer–provider contracts |
| E2E Web | **Playwright** (TypeScript) | Chrome, Edge, Firefox |
| E2E Mobile | **Appium** + Flutter Driver | iOS + Android |
| Performance | **k6**, **JMeter**, **Gatling** + Grafana | Scenarios scripted in JavaScript/Java/Scala |
| WebRTC / media QoS | **testRTC / KITE** | Media quality, jitter, packet loss, reconnection |
| Security SAST | **SonarQube** + **Semgrep** | In the pipeline |
| Security DAST | **OWASP ZAP** + **Burp Suite** | Runs weekly on UAT |
| Dependency Scan | **Snyk** | In the pipeline |
| Container Scan | **Trivy** | In the pipeline |
| Secret Scan | **Gitleaks** | In the pipeline |
| HL7 FHIR Test | **HAPI FHIR** + a purpose-built mock partner service | |
| Accessibility check | **axe DevTools** | |
| Monitoring during tests | **Grafana + CloudWatch** | Observe resource usage during load tests |
| CI/CD | **Bitbucket Pipelines** | Test stages gate every build |

## 7. Entry and Exit Criteria

### 7.1. Entry criteria

| Level | Criteria |
|---|---|
| **Story-level** | Code merged into `develop`; pipeline green; unit test coverage ≥ 80%; deployed to DEV; acceptance criteria unchanged for the past 24 hours |
| **Sprint-level (SIT)** | ≥ 90% of the sprint's stories are Ready for QA; smoke test on UAT passes; test data ready |
| **UAT** | SIT complete with pass rate ≥ 95%; no remaining Critical/High bugs; UAT scripts approved by the BA and Business Owner; UAT users trained |
| **Performance Test** | PERF environment built and verified; dataset DS-10 loaded; baseline metrics recorded |

### 7.2. Exit criteria

| Level | Criteria |
|---|---|
| **Sprint-level** | 100% of P1 test cases pass; ≥ 95% of P2 test cases pass; 0 Critical bugs; ≤ 2 High bugs with a clear remediation plan |
| **Release-level** | 0 Critical bugs; 0 High bugs; ≤ 10 Medium bugs accepted by the Business Owner; 100% requirement-test coverage of Must-Have items; performance test meets the SLA; pentest has no remaining High/Critical findings |
| **UAT** | ≥ 95% of UAT scripts pass; Business Owner signs written acceptance; all Critical/High feedback resolved |

### 7.3. Suspension & resumption criteria

**Suspend testing when:**
- The UAT environment is unavailable for > 4 hours
- A Critical bug is found that blocks > 30% of test cases
- The deployed build is not the expected version
- Test data is severely corrupted

**Resume when:** the cause of suspension has been resolved, the smoke test passes, and the QA Lead confirms.

## 8. Test Schedule

| Phase | Timing | Content | Performed by |
|---|---|---|---|
| Sprint-level testing | S4 → S14 (continuous) | Per-story functional test, end-of-sprint regression | QA team |
| Integration Test round 1 | 22/12/2026 – 09/01/2027 | Integration of M01–M05 | QA + Dev |
| Performance Test round 1 | 05/01 – 09/01/2027 | Baseline, early bottleneck detection | QA + DevOps |
| Data Migration dry-run 1 | 12/01 – 16/01/2027 | Trial migration of all data (v1 → v2) | QA + BA + Finance |
| SIT Release R1 | 12/01 – 20/01/2027 | System test of R1 (Care Platform) | QA team |
| UAT Release R1 | 21/01 – 27/01/2027 | Business-user acceptance | Business Users |
| **Go-live R1** | 31/01/2027 | | |
| SIT Release R2 | 23/02 – 03/03/2027 | Business Platform testing | QA team |
| Data Migration dry-run 2 | 24/02 – 28/02/2027 | Migration of billing/finance data | QA + Finance |
| UAT Release R2 | 04/03 – 10/03/2027 | | Business Users |
| **Go-live R2** | 15/03/2027 | | |
| Performance Test round 2 | 06/04 – 10/04/2027 | Testing at full load | QA + DevOps |
| Security Pentest | 06/04 – 14/04/2027 | Independent security partner | Third party |
| Data Migration dry-run 3 | 07/04 – 11/04/2027 | Final round, cutover timing measurement | QA + BA |
| DR Test | 13/04/2027 | Failover rehearsal to Singapore (ap-southeast-1) | DevOps |
| SIT Release R3 | 06/04 – 14/04/2027 | Full-system testing | QA team |
| Comprehensive UAT | 15/04 – 22/04/2027 | Final acceptance | Business Owner |
| **Go-live R3** | 30/04/2027 | | |

## 9. Performance Test Plan

### 9.1. Load scenarios

| Scenario | Description | Virtual users | Duration | Pass criteria |
|---|---|---|---|---|
| PT-01 Baseline | Normal load | 500 CCU | 30 min | P95 ≤ 300ms |
| PT-02 Peak Consult | Simulate the 24/7 consult peak | 3,000 CCU (15-min ramp) | 2 hours | P95 ≤ 500ms, error ≤ 0.1% |
| PT-03 Stress | Ramp until the system degrades | 500 → 8,000 CCU | Until failure | Identify the breaking point, must be > 5,000 CCU |
| PT-04 Soak | Sustained medium load, detect memory leaks | 1,500 CCU | 12 hours | Memory does not grow linearly, no pod restarts |
| PT-05 Spike | Sudden surge (simulating a corporate health event) | 500 → 4,000 in 60 seconds | 30 min | System auto-scales, no lost requests |
| PT-06 Batch | Notification/claim batch job over 60,000 records concurrent with normal load | 1,000 CCU + batch | 1 hour | Batch ≤ 30 min, normal load does not degrade > 20% |
| PT-07 Report | 50 users running the consolidated employer/executive analytics dashboard concurrently | 50 CCU running reports | 30 min | Each report ≤ 60 seconds |

### 9.2. User-behaviour distribution in scenario PT-02

| Action | Weight | Notes |
|---|---:|---|
| View the waiting patient queue | 22% | Poll every 30 seconds |
| Open the consult screen | 15% | Heaviest query |
| Write and save a draft clinical note | 18% | Auto-save every 30 seconds |
| Search ICD-10 | 8% | |
| Create a lab/document request | 7% | |
| View EHR / results | 9% | |
| Issue an e-prescription | 6% | With interaction check |
| Onboard a new patient (eKYC) | 5% | Calls the identity/verification gateway |
| Process payment / subscription | 6% | |
| View a dashboard/report | 4% | |

## 10. Security Test Plan

| Type | Content | Frequency | Performed by |
|---|---|---|---|
| SAST | Scan source code for vulnerabilities | Every commit | Pipeline (SonarQube, Semgrep) |
| SCA | Scan dependency libraries | Every build | Pipeline (Snyk) |
| Container Scan | Scan Docker images | Every build | Pipeline (Trivy) |
| Secret Scan | Detect committed credentials | Every commit | Pipeline (Gitleaks) |
| DAST | Scan the running application | Weekly | OWASP ZAP + Burp Suite on UAT |
| Authorization testing | 12 roles × 40 resources × 4 actions | Every release | QA (automated) |
| Pentest | Comprehensive penetration test | Before each major go-live | Independent partner |
| PDPA 2010 compliance testing | Consent, personal-data access/erasure rights | Before go-live R3 | BA + Legal |

**Focused security test checklist (based on OWASP Top 10 and OWASP API Top 10)**
1. Broken Object Level Authorization — attempt to access patient records outside scope by changing the ID in the URL
2. Broken Authentication — attempt expired tokens, tokens from another environment, and tokens with a tampered payload
3. Excessive Data Exposure — verify the API does not return surplus sensitive fields
4. Injection — SQL, NoSQL, command, LDAP injection
5. Mass Assignment — attempt to set the `role` and `corporateScope` fields via the request body
6. Security Misconfiguration — security headers, CORS, verbose errors
7. Rate-limiting bypass
8. Encryption verification: confirm data in the DB is genuinely encrypted at the field level
9. Audit logs cannot be deleted or altered
10. Break-the-glass access must always raise an alert

## 11. Data Migration Test Plan (legacy FEV3R v1 → v2)

### 11.1. Reconciliation method

| Level | Method | Acceptance threshold |
|---|---|---|
| Level 1 — Record count | Compare record counts source ↔ target per table and per year | 100% match |
| Level 2 — Aggregate check | Compare sums of numeric fields (total revenue, total stock value) | Difference = 0 |
| Level 3 — Checksum | MD5 hash of key fields per record | ≥ 99.95% match |
| Level 4 — Manual sample | BA and Finance manually check 5% of random records + 100% of high-value records | 100% correct |
| Level 5 — Business | Select 30 patients with complex history and verify the entire consult timeline | 100% correct |

### 11.2. Edge cases requiring special testing
- Patients with duplicate IC/passport numbers in the legacy system (dirty data)
- Patients with no IC (legacy records)
- Records with special characters or encoding/Unicode errors
- Health records missing fields now mandatory under the new standard
- Accounting vouchers with unbalanced entries in the legacy system
- Negative stock in the legacy system
- Invalid dates (29/02 in a non-leap year, future dates)
- Soft-deleted records in the legacy system

## 12. Resources & Assignment

| Role | Person | Responsibility |
|---|---|---|
| QA Lead | QA Lead, Project BIO | Strategy, planning, reporting, approval of exit criteria |
| QA Manual | QA Manual Engineer 1 | Functional test M01–M07, exploratory testing |
| QA Manual | QA Manual Engineer 2 *(added from S10)* | Functional test M08–M12 |
| QA Automation | QA Automation Engineer | Build and maintain the automated test suite, CI integration |
| Performance Engineer | DevOps/Cloud Engineer (dual role) | k6/JMeter/Gatling scenarios, results analysis |
| Security Tester | External partner | Pentest |
| Business Tester | 15 champion users | UAT |

## 13. Handover & Reporting

| Deliverable | Frequency | Recipient |
|---|---|---|
| Test Execution Report (Zephyr) | Daily during SIT/UAT | PM, Tech Lead |
| Defect Report | Daily | Dev team, PM |
| Sprint Test Summary | End of each sprint | Whole team |
| Performance Test Report | After each round | PM, Solution Architect, CTO |
| Security Test Report | After each round | CTO, PM |
| Data Migration Reconciliation Report | After each dry-run | PM, Business Owner, Finance Lead |
| **Test Summary Report** | Before each go-live | Steering Committee |
| UAT Sign-off Form | End of UAT | Signed by the Business Owner |

## 14. Testing-Activity Risks

| ID | Risk | Countermeasure |
|---|---|---|
| TR-01 | No access to a real managed SFU/media server or partner FHIR endpoint for testing | Build a mock HL7 FHIR and media QoS harness from Sprint 5; negotiate access to partner endpoints outside business hours |
| TR-02 | Payment gateways (FPX/iPay88/Billplz) and WhatsApp Business API lack a sandbox | Build mock services per the provider documentation; register early for access to the provider test environments |
| TR-03 | Business users cannot free up time for UAT | Schedule UAT 8 weeks in advance with a Business Owner commitment; run UAT in shifts so clinical operations are not affected |
| TR-04 | The UAT environment is unstable | Automated data-reset job; monitor UAT like PROD; DevOps on standby during the UAT phase |
| TR-05 | QA shortage as workload rises in the final phase | Add 1 QA from Sprint 10; raise the automation ratio to reduce manual regression load |
| TR-06 | Flaky automated test cases erode confidence | Rule: a flaky test must be fixed or removed within 2 days; track the flaky rate weekly |
