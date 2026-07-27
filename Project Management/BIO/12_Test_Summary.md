# TEST SUMMARY REPORT — PROJECT BIO

| Item | Detail |
|---|---|
| Document ID | BIO-TSR-001 |
| Report scope | **Release R1.0.0 — Care Platform Core** (M01–M05) |
| Test period | 22/12/2026 – 27/01/2027 |
| Version under test | R1.0.0 (RC5, commit `f8a3c91`) |
| Prepared by | QA Lead, Project BIO |
| Date prepared | 28/01/2027 |
| Approved by | Project Manager (Project BIO); Dr. Sashidharan Janisein — Medical Director (Business Owner — Care/Clinical) |

> **Product:** FEV3R telemedicine Healthcare-as-a-Service (HaaS) platform, cloud-native rebuild v2, by Bio Inteltech Sdn. Bhd. **Release R1.0.0 — Care Platform Core** covers Patient Onboarding & Identity (M01), Teleconsultation (M02), Electronic Health Records (M03), E-Prescription & Pharmacy (M04) and Medication Delivery & Fulfilment (M05).

---

## 1. Overall Conclusion

> ### **RECOMMENDATION: APPROVE GO-LIVE OF RELEASE R1.0.0 ON 31/01/2027 (PILOT COHORT)**
>
> All test-exit criteria have been met. No Blocker or Critical defects remain open. UAT pass rate reached 97.3%, exceeding the required 95% threshold. Performance fully meets the SLA (API P95 ≤ 500 ms at 3,000 concurrent users; target availability 99.9%). The third-party penetration test found no High or Critical vulnerabilities. The legacy FEV3R v1 → v2 data migration reconciled at 99.98% with zero clinical-data loss.
>
> **Accompanying recommendation — 3 conditions to complete before go-live:**
> 1. Fully close BIO-B0163 and BIO-B0164 (two race-condition defects in the medication order / payment-at-checkout flow) before 29/01.
> 2. Re-run the full automated regression suite after the two fixes above are merged.
> 3. Deploy the planned support staffing (2 people per pilot site for the first 5 days, plus on-call engineering).

### Go-live against project success criteria (SC-01..SC-07)

| ID | Project success criterion | Threshold | Actual | Met? |
|---|---|---|---|:-:|
| SC-01 | All Must-Have requirements delivered; 100% pass on P1 (Critical) test cases | 100% | 100% (218/218 Must-Have; 512/512 P1) | Yes |
| SC-02 | UAT pass rate | ≥ 95% | 97.3% | Yes |
| SC-03 | Performance meets SLA (P95 ≤ 500 ms @ 3,000 concurrent; availability 99.9%) | All scenarios | 7/7 scenarios met | Yes |
| SC-04 | Security — no High/Critical pentest findings; PDPA 2010 & ISO/IEC 27001-aligned | 0 High/Critical | 0 | Yes |
| SC-05 | Data migration reconciliation; zero clinical-data loss | ≥ 99.95% | 99.98%, zero clinical-data loss | Yes |
| SC-06 | Business Owner (Care/Clinical) signs UAT acceptance | Documented | Signed 27/01 | Yes |
| SC-07 | Rollback drill executed; operations runbooks complete | Executed | Drilled 20/01 (RTO 28 min); runbooks handed over | Yes |

---

## 2. Scope Tested

### 2.1. Modules in R1 scope

| Module | Key functionality tested | Status |
|---|---|---|
| M01 — Patient Onboarding & Identity | Account creation via MyKad/passport eKYC, duplicate detection, subscription/eligibility check, family-account linking, consent capture, degraded mode | Complete |
| M02 — Teleconsultation | Chat/voice/video consults, triage & symptom intake, doctor queue/routing, follow-ups, consult notes by template, ICD-10 coding, digital signature, allergy alerts | Complete |
| M03 — Electronic Health Records (EHR) | HL7 FHIR R4 exchange, document/lab-result upload & viewing, critical-value flags, record sharing with consent, record versioning | Complete |
| M04 — E-Prescription & Pharmacy | E-prescribing, drug–drug interaction checks, 500+ approved-medicine catalog, controlled-substance handling (Poisons Act 1952), e-prescription dispatch | Complete |
| M05 — Medication Delivery & Fulfilment | Order creation, nationwide courier/logistics integration, order & delivery tracking, delivery SLA, payment at checkout, e-receipt | Complete |
| Platform | Authentication (Keycloak OIDC), RBAC/ABAC authorization, audit logging, notifications | Complete |
| Integrations | WebRTC/Chime media, HL7 FHIR R4, pharmacy network, courier/logistics, payment gateways (Stripe/FPX/iPay88/Billplz), WhatsApp Business API, Firebase push | Complete |
| Data migration | Users, consultations, EHR, prescriptions — up to 7 years of history (since 2019) | Complete (3 dry-run rounds) |

### 2.2. Out of R1 scope (deferred to R2/R3)
M06 Doctor/Provider Console · M07 Patient App & Web Portal GA · M08–M11 Business & Corporate Platform (subscription/billing, corporate management, analytics dashboard, CRM/notifications) · M12 Analytics, BI & Data Platform

---

## 3. Test Execution Results

### 3.1. Summary by test level

| Test level | Total TC | Pass | Fail | Blocked | Not run | Pass rate | Met? |
|---|---:|---:|---:|---:|---:|---:|:-:|
| Unit Test | 2,847 | 2,847 | 0 | 0 | 0 | 100% | Yes |
| Integration Test | 486 | 481 | 0 | 0 | 5* | 100% | Yes |
| API Test | 392 | 390 | 2 | 0 | 0 | 99.5% | Yes |
| Functional / System Test | 916 | 903 | 8 | 0 | 5* | 99.1% | Yes |
| End-to-End Test | 32 | 32 | 0 | 0 | 0 | 100% | Yes |
| Regression Test | 748 | 745 | 3 | 0 | 0 | 99.6% | Yes |
| Performance Test | 20 | 20 | 0 | 0 | 0 | 100% | Yes |
| Security Test | 76 | 76 | 0 | 0 | 0 | 100% | Yes |
| Compatibility Test | 48 | 46 | 2 | 0 | 0 | 95.8% | Yes |
| Data Migration Test | 68 | 68 | 0 | 0 | 0 | 100% | Yes |
| Interoperability Test | 54 | 53 | 1 | 0 | 0 | 98.1% | Yes |
| UAT | 187 | 182 | 5 | 0 | 0 | 97.3% | Yes |

*\* 5 not-run test cases: belong to facial-recognition eKYC liveness (a Could-Have feature) and were agreed to be deferred to Phase 2.*

### 3.2. Results by test-case priority

| Priority | Total | Pass | Fail | Pass rate | Required threshold | Met? |
|---|---:|---:|---:|---:|---:|:-:|
| **P1 — Critical** | 512 | **512** | 0 | **100%** | 100% | Yes |
| P2 — High | 498 | 491 | 7 | 98.6% | ≥ 95% | Yes |
| P3 — Medium | 267 | 254 | 13 | 95.1% | ≥ 90% | Yes |
| P4 — Low | 118 | 106 | 12 | 89.8% | ≥ 80% | Yes |

**The most important point:** all 512 P1 test cases — covering every patient-safety scenario (allergy alerts, drug–drug interactions, critical lab values) and every clinical/fulfilment-integrity scenario (correct medicine, correct dose, correct delivery address, correct amount charged at checkout) — passed 100%. This is a non-negotiable condition under the Test Plan.

### 3.3. Requirement coverage

| Requirement type | Total | With test cases | Tested | Pass | Coverage |
|---|---:|---:|---:|---:|---:|
| Must Have | 218 | 218 | 218 | 218 | **100%** |
| Should Have | 47 | 47 | 45 | 44 | 95.7% |
| Could Have | 12 | 7 | 3 | 3 | 25%* |
| **Total (R1)** | **277** | **272** | **266** | **265** | **98.2%** |

*\* The Could-Have group was agreed to be deferred to Phase 2 and does not affect acceptance.*

---

## 4. Detailed UAT Results

### 4.1. UAT organization

| Item | Detail |
|---|---|
| Duration | 21/01 – 27/01/2027 (5 business days) |
| Location | FEV3R product office, Bukit Damansara, Kuala Lumpur (dedicated UAT lab) + remote access |
| Participants | 34 people |
| Format | Scripted testing (187 UAT scripts) + exploratory testing (2 sessions × 3 hours) |

**Participant breakdown**
| Group | People | Scripts executed |
|---|---:|---:|
| Doctors (Physicians) | 8 | 52 |
| Triage Nurses / Care Coordinators | 6 | 28 |
| Patient Support / Onboarding Agents | 5 | 31 |
| Pharmacists | 4 | 24 |
| Clinical Data / EHR Specialists | 4 | 22 |
| Fulfilment / Order Operations | 4 | 18 |
| Delivery & Logistics Coordinators | 3 | 12 |

### 4.2. Results by user group

| Group | Scripts | Pass | Fail | Rate | Satisfaction (1–5) |
|---|---:|---:|---:|---:|---:|
| Doctors | 52 | 50 | 2 | 96.2% | 4.1 |
| Triage Nurses / Care Coordinators | 28 | 28 | 0 | 100% | 4.4 |
| Patient Support / Onboarding Agents | 31 | 30 | 1 | 96.8% | 4.5 |
| Pharmacists | 24 | 24 | 0 | 100% | 4.3 |
| Clinical Data / EHR Specialists | 22 | 21 | 1 | 95.5% | 4.0 |
| Fulfilment / Order Operations | 18 | 18 | 0 | 100% | 4.6 |
| Delivery & Logistics Coordinators | 12 | 11 | 1 | 91.7% | 3.9 |
| **Total** | **187** | **182** | **5** | **97.3%** | **4.26** |

### 4.3. The five UAT scripts that did not pass

| # | Script | Group | Issue | Resolution | Status |
|---|---|---|---|---|---|
| UAT-D-014 | View consultation history for a patient with > 30 consults | Doctors | List loads slowly (~6 s) for patients with many consultations | Added pagination + lazy load; optimized index | Fixed, retest pass 26/01 |
| UAT-D-031 | Enter a consult note longer than 5,000 characters | Doctors | Draft autosave causes typing lag | Switched to 2-second debounce + non-blocking background save | Fixed, retest pass 26/01 |
| UAT-R-009 | Onboard a patient who has no ID document at hand (urgent consult) | Onboarding Agents | System forced one of MyKad/passport, with no "no ID available" option | Added an option for emergency/edge cases with a mandatory reason logged | Fixed, retest pass 27/01 |
| UAT-L-017 | Upload and preview a small/low-resolution scanned lab result in the EHR viewer | Clinical Data / EHR | Preview rendered too small; text unreadable | Added zoom / fit-to-width controls and a thumbnail | Fixed, retest pass 27/01 |
| UAT-A-006 | Reconcile medication delivery orders by courier dispatch batch | Delivery & Logistics | Report only shows monthly totals; cannot break down by dispatch batch/courier run | Logged as an enhancement (CR-2027-004), moved to R2 | Deferred — Business Owner approved |

### 4.4. Qualitative user feedback

**Highly rated**
- Onboarding speed improved markedly: average time for one onboarding dropped from 4 min 20 s (legacy system) to **1 min 35 s** as measured during UAT.
- Automatic ingestion of lab results/documents into the patient EHR was rated by doctors and clinical staff as the highest-impact change, entirely removing the manual re-typing step.
- The patient summary panel (allergies, chronic conditions and current medications combined in a single view) was noted by many doctors as far more useful than the previous layout.
- Pre-dispatch validation of prescriptions/orders was praised by pharmacists for catching errors early — before the order leaves the pharmacy — instead of waiting for a courier rejection.

**To improve (logged for R2/hypercare)**
- Some older doctors reported that the default font size is a little small → an interface zoom option was added and is already deployed.
- Request for a shortcut to "copy the previous consult's prescription" → logged as CR-2027-005, planned for R2.
- Delivery & logistics staff would like to export validation errors to Excel to assign for handling → logged as CR-2027-006, planned for R2.
- Some care coordinators requested a compact display mode for tablets used in field/triage → logged for R3.

### 4.5. UAT acceptance record

| Role | Name | Conclusion | Date signed |
|---|---|---|---|
| Business Owner — Care/Clinical | Dr. Sashidharan Janisein — Medical Director | Approved | 27/01/2027 |
| Head of Clinical Operations | Clinical Operations Lead (role placeholder) | Approved | 27/01/2027 |
| Lead Pharmacist | Lead Pharmacist (role placeholder) | Approved | 27/01/2027 |
| Head of Health Records / Clinical Data | Health Records Lead (role placeholder) | Approved | 27/01/2027 |
| Head of Fulfilment & Logistics | Fulfilment & Logistics Lead (role placeholder) | Approved with conditions* | 27/01/2027 |

*\* Condition: the batch-level reconciliation enhancement (CR-2027-004) must be delivered in R2, no later than 15/03/2027.*

---

## 5. Performance Test Results

### 5.1. Scenario summary

| Scenario | Description | Criteria | Result | Met? |
|---|---|---|---|:-:|
| PT-01 Baseline | 500 CCU, 30 min | P95 ≤ 300 ms | 218 ms | Yes |
| PT-02 Peak Hour | 3,000 CCU, 2 hours | P95 ≤ 500 ms, err ≤ 0.1% | 412 ms, 0.04% | Yes |
| PT-03 Stress | Ramp to breaking point | Sustain > 5,000 CCU | Broke at 6,850 CCU | Yes |
| PT-04 Soak | 1,500 CCU, 12 hours | No memory leak | Memory stable, 0 pod restarts | Yes |
| PT-05 Spike | 500 → 4,000 in 60 s | Auto-scale, no dropped requests | Scaled in 95 s, 0.3% err in first 40 s | Met with note |
| PT-06 Batch + normal load | Delivery dispatch batch of 60k orders + 1,000 CCU | Batch ≤ 30 min | 22 min 14 s | Yes |
| PT-07 Report | 50 users running operational reports | Each report ≤ 60 s | 34 s | Yes |

**PT-05 note:** during the first 40 s of the sudden ramp, the error rate reached 0.3% while Karpenter provisioned new nodes. Mitigated by keeping 4 warm-pool standby nodes during the peak window (19:00–22:00). After the adjustment, the error rate fell to 0.06%.

### 5.2. PT-02 detailed metrics (the most important scenario)

| Metric | SLA threshold | Measured | Safety margin |
|---|---|---|---|
| P50 latency | — | 87 ms | — |
| P95 latency | ≤ 500 ms | 412 ms | 18% |
| P99 latency | ≤ 1,200 ms | 987 ms | 18% |
| Max latency | — | 3.4 s | — |
| Error rate | ≤ 0.1% | 0.04% | 60% |
| Throughput | ≥ 800 req/s | 1,140 req/s | 43% |
| Teleconsultation screen — page load | ≤ 2 s | 1.68 s | 16% |
| Patient/user lookup | ≤ 1 s | 640 ms | 36% |
| Medication order checkout (50-item cart) | ≤ 1.5 s | 1.12 s | 25% |
| ICD-10 code search | ≤ 300 ms | 187 ms | 38% |
| Aurora CPU peak | ≤ 80% | 71% | 11% |
| Aurora replication lag | ≤ 5 s | 0.8 s | 84% |
| Redis hit rate | — | 91.4% | — |
| Kafka consumer lag peak | ≤ 10,000 | 3,240 | 68% |
| Pod scale | — | 24 → 41 | — |

**Assessment:** the system has a relatively thin safety margin on Aurora CPU (11%). We recommend monitoring this metric closely during the first 30 days and keeping an instance-upgrade plan ready in case real load exceeds the simulation.

### 5.3. Comparison with the legacy system

| Operation | Legacy system (v1) | FEV3R v2 (BIO) | Improvement |
|---|---|---|---|
| Onboard one patient | 4 min 20 s | 1 min 35 s | −63% |
| Start a teleconsultation session | 5.8 s | 1.68 s | −71% |
| Retrieve patient consultation history | Not available (had to call another provider) | 640 ms | — |
| Generate a medication order / checkout | 45 s (semi-manual) | 1.12 s | −97.5% |
| Generate a monthly delivery/dispatch reconciliation | 3 days (manual + Excel) | 22 min | −99.5% |

---

## 6. Security Test Results

Security testing was executed against a PDPA 2010 (Malaysia) and ISO/IEC 27001:2022-aligned control baseline, given that the platform handles sensitive personal and medical data (name, DOB, IC/passport, health condition & medical history, lab results).

### 6.1. Automated testing in the pipeline

| Type | Tool | Result |
|---|---|---|
| SAST | SonarQube + Semgrep | 0 Blocker, 0 Critical, 14 Major (all remediated) |
| SCA | Snyk | 0 Critical/High vulnerabilities in dependencies |
| Container Scan | Trivy | 0 Critical CVEs; 3 High CVEs with no available patch (assessed as acceptable risk, documented) |
| Secret Scan | Gitleaks | 0 findings |
| DAST | OWASP ZAP | 0 High, 2 Medium (fixed), 8 Low |

### 6.2. Third-party penetration test

| Item | Detail |
|---|---|
| Performed by | Independent cybersecurity firm (under contract No. 2026/PT-SEC-04) |
| Duration | 06/01 – 14/01/2027 |
| Method | Grey-box, with accounts for 3 different roles |
| Scope | Web portal, doctor console, employer/admin surfaces, API Gateway, mobile app APIs, public-facing infrastructure |

**Results**

| Severity | Initial findings | Remediated | Remaining |
|---|---:|---:|---:|
| Critical | 0 | — | **0** |
| High | 2 | 2 | **0** |
| Medium | 7 | 7 | **0** |
| Low | 14 | 9 | 5 (risk accepted, documented) |
| Informational | 21 | — | 21 |

**The two High vulnerabilities, both remediated**
1. **Rate limiting could be bypassed by manipulating the `X-Forwarded-For` header** — the WAF trusted a client-supplied header. Fix: configured CloudFront to overwrite the header and trust only the real client IP from the CDN layer.
2. **Refresh tokens were not revoked on password change** — allowing an old session to remain active. Fix: revoke all of a user's refresh tokens on password change or account lockout (enforced via Keycloak).

**Tester's conclusion:** the system meets a security level appropriate for handling medical data. The full report is stored at `BIO-PENTEST-R1-FINAL.pdf`.

### 6.3. Authorization testing

| Item | Test combinations | Result |
|---|---:|---|
| Role × Resource × Action | 12 × 40 × 4 = 1,920 | 1,920/1,920 matched the authorization matrix |
| Access outside the authorized patient/tenant scope | 84 scenarios | All blocked with HTTP 403, with audit log |
| IDOR (changing an ID in the URL) | 156 scenarios | All blocked |
| Break-the-glass (emergency access) | 12 scenarios | Works correctly; always raises an alert to the Medical Director |

---

## 7. Data Migration Test Results

Objective: migrate legacy FEV3R v1 data into the v2 platform with **zero clinical-data loss**.

### 7.1. Results of the 3 dry-run rounds

| Round | Date | Run time | Match rate | Issues | Conclusion |
|---|---|---|---|---|---|
| Dry-run 1 | 12–16/01 | 8 h 40 min | 97.2% | 34 | Dirty data needed handling |
| Dry-run 2 | 19–20/01 | 6 h 15 min | 99.7% | 8 | Close to target |
| **Dry-run 3** | 24–25/01 | **5 h 20 min** | **99.98%** | **0 serious** | Passed |

### 7.2. Final reconciliation results (Dry-run 3)

| Entity | Source records | Target records | Difference | Notes |
|---|---:|---:|---:|---|
| Patient/user accounts | 312,847 | 312,847 | 0 | 1,247 records with duplicate national IDs merged per the approved rule |
| Consultations | 487,291 | 487,291 | 0 | |
| Clinical consult notes (EHR) | 482,664 | 482,664 | 0 | 4,627 consultations had no note in the legacy system (missing at source) |
| Lab results & uploaded documents | 829,443 | 829,443 | 0 | |
| Health-record file attachments | 641,204 | 641,204 | 0 | 18.7 TB of data |
| E-prescriptions | 384,552 | 384,552 | 0 | |
| Medication delivery orders | 312,291 | 312,291 | 0 | |
| Cumulative subscription revenue | RM 42,184,472.93 | RM 42,184,472.93 | **RM 0.00** | Exact match |

### 7.3. Handling of data anomalies

| Type | Count | Handling | Approved by |
|---|---:|---|---|
| Duplicate national ID | 1,247 | Merged into the record with the most recent consult, retaining the full history of both | BA + Clinical Operations Lead |
| No national ID (pre-eKYC accounts) | 42,891 | Migrated with `national_id = NULL`, flagged for completion at next login/consult | BA |
| Character-encoding errors (names) | 8,334 | Converted from legacy Latin-1 to UTF-8; 500 samples manually verified | BA |
| Invalid dates | 267 | Set to `NULL` and written to an exception table for later business handling | BA |
| Records missing fields now mandatory under the new schema | 12,483 | Migrated as-is, flagged `legacy_incomplete`; new-standard fields not enforced on legacy data | Medical Director |
| Soft-deleted records in the legacy system | 3,912 | Not migrated; archived separately to S3 for retrieval if needed | PM |

### 7.4. Manual verification

| Activity | Volume | Result |
|---|---|---|
| BA random 5% sample check | 15,642 records | 100% correct |
| Check 30 patients with complex histories (> 50 consults, multiple providers) | 30 records | Timeline intact, correctly ordered, no data loss |
| Check 100 highest-value transactions | 100 transactions | Matched to the sen |
| Doctors reconciling their own consult notes | 5 doctors × 20 notes | 100% correct, content complete |

**Estimated cutover time for go-live day:** 5 h 20 min + 1 h reconciliation = **6 h 20 min**, within the planned 8-hour window (22:00 Fri 30/01 → 06:00 Sat 31/01).

---

## 8. Interoperability Test Results

| System / Integration | Vendor / Version | Standard | Test cases | Result |
|---|---|---|---|---|
| Video/voice consult media | Amazon Chime SDK | WebRTC / SFU | 42 | 42/42 |
| Secure messaging (chat) | In-house | WebSocket (encrypted) | 38 | 38/38 |
| EHR interoperability (external provider records) | FHIR server | HL7 FHIR R4 | 31 | 31/31 |
| eKYC / identity verification (MyKad/passport) | eKYC vendor | REST / OIDC | 18 | 18/18 |
| E-prescription to pharmacy | Pharmacy network | HL7 FHIR R4 / REST | 22 | 22/22 |
| Courier / delivery tracking | Logistics partner | REST + Webhook | 15 | 14/15 — 1 case: real-time GPS tracking event delayed on one courier's webhook |
| Payment gateway — Stripe | Stripe | REST + Webhook | 12 | 12/12 |
| Payment gateway — FPX / iPay88 | iPay88 | REST + Webhook | 36 | 36/36 |
| Payment gateway — Billplz | Billplz | REST + Webhook | 24 | 24/24 |
| Notifications | WhatsApp Business API | REST | 48 | 48/48 |
| Push notifications | Firebase Cloud Messaging | REST | 30 | 30/30 |

**Remaining issue:** one courier partner's real-time GPS tracking webhook uses a non-standard payload, so live-map tracking is unavailable for that courier. Interim workaround: order status still updates via scheduled polling and delivery is unaffected; the parcel is still fully tracked. Logged as BIO-B0175, planned for R2 after working with the courier partner on their payload documentation.

---

## 9. Defect Statistics

*(Full details in document BIO-BUG-001)*

| Severity | Found | Closed | Open | Notes |
|---|---:|---:|---:|---|
| S1 — Blocker | 4 | 4 | **0** | Clear |
| S2 — Critical | 18 | 18 | **0** | Clear |
| S3 — Major | 47 | 44 | **3** | 2 defects must be closed before go-live |
| S4 — Minor | 63 | 51 | **12** | Deferral approved by the Business Owner |
| S5 — Trivial | 29 | 14 | **15** | Deferred to R2 |
| **Total** | **161** | **131** | **30** | |

### Risk assessment of the 30 open defects

| Group | Count | Risk assessment |
|---|---:|---|
| Must be closed before go-live (S3, P2) | 2 | Fixes ready, awaiting retest — expected complete 29/01 (BIO-B0163, BIO-B0164) |
| S3 with a user-accepted workaround | 1 | Low risk |
| S4/S5 deferred with a plan | 27 | No operational impact; all have a specific target resolution date |

---

## 10. Test-Exit Criteria Assessment

| # | Criterion (per Test Plan §7.2) | Threshold | Actual | Met? |
|---|---|---|---|:-:|
| 1 | No Critical defects remaining | 0 | 0 | Yes |
| 2 | No High/Blocker defects remaining | 0 | 0 | Yes |
| 3 | Open Medium defects accepted by the Business Owner | ≤ 10 | 3 (approval signed) | Yes |
| 4 | Test-case coverage of Must-Have requirements | 100% | 100% (218/218) | Yes |
| 5 | P1 test-case pass rate | 100% | 100% (512/512) | Yes |
| 6 | UAT pass rate | ≥ 95% | 97.3% | Yes |
| 7 | Performance tests meet SLA | All | 7/7 scenarios met | Yes |
| 8 | Pentest — no High/Critical vulnerabilities remaining | 0 | 0 | Yes |
| 9 | Data-migration reconciliation match | ≥ 99.95% | 99.98% | Yes |
| 10 | Business Owner signs UAT acceptance | Documented | Signed 27/01 | Yes |
| 11 | Rollback plan drilled | Executed | Drilled 20/01, successful (measured RTO 28 min) | Yes |
| 12 | Operations documentation and runbooks complete | Yes | Handed over | Yes |

**Conclusion:** 12/12 criteria met.

---

## 11. Residual Risks and Monitoring Recommendations

| ID | Risk | Level | Recommendation |
|---|---|---|---|
| RR-01 | Aurora CPU has only an 11% safety margin at simulated load; real load may be higher | Amber | Monitor closely for the first 30 days; keep a scale-up path to `db.r7g.4xlarge` ready (executable in ~15 minutes with Aurora) |
| RR-02 | Real load patterns may differ from the simulated scenarios | Yellow | Collect real metrics in week 1 and recalibrate the performance-test scenarios for R2 |
| RR-03 | Courier/logistics partners and payment gateways are uncontrolled external dependencies | Amber | Degraded mode verified; support staff must be trained on the procedure for extended outages of a dependency |
| RR-04 | Users unfamiliar with the new flows in the first week | Amber | On-site/on-call support (2 people per pilot site for the first 5 days); quick-reference guides at each workstation |
| RR-05 | Real-time GPS tracking not yet available on the web for one courier partner | Yellow | Interim workaround in place; monitor the actual number of affected orders |
| RR-06 | Only a pilot cohort tested; not yet validated at full national scale | Amber | This is the reason for a phased rollout; review carefully after Wave 1 before expanding |

---

## 12. Lessons Learned for Subsequent Releases

**What to continue**
1. Running performance tests from Sprint 8 rather than at the end of the project — this caught 3 performance issues before they became real incidents.
2. Inviting domain experts (a clinical pharmacist, the fulfilment operations lead) to review the acceptance criteria of complex stories directly.
3. Three dry-run rounds for the data migration — the first reached only 97.2%; a single round would have gone live with incorrect data.
4. Requiring 100% pass on P1 test cases, with no exceptions.

**What to improve for R2**
1. The requirement-related defect rate was 21.1%, above the 15% threshold. Decision tables must be applied from the outset for the M08–M11 business/ERP modules, where the business rules are even more complex.
2. Add concurrency tests to the standard suite for every endpoint that creates financial or legal data (subscription/payment).
3. Raise automation coverage for the subscription/billing module to ≥ 85% before UAT — the manual reconciliation consumed a great deal of the operations team's time.
4. Obtain payment-gateway and courier sandbox access earlier; waiting for it delayed Sprint 9 by 4 days.

---

## 13. Approvals

| Role | Name | Conclusion | Signature | Date |
|---|---|---|---|---|
| QA Lead | QA Lead, Project BIO | Recommend go-live with 3 conditions | __________ | 28/01/2027 |
| Solution Architect / Tech Lead | Tech Lead, Project BIO | Agree | __________ | 28/01/2027 |
| Project Manager | PM, Project BIO | Agree | __________ | 28/01/2027 |
| Business Owner — Care/Clinical | Dr. Sashidharan Janisein — Medical Director | Approved | __________ | 28/01/2027 |
| CTO / Technology Owner | Thomas Askew — Chief Technology Officer | Go-live approved | __________ | 29/01/2027 |
