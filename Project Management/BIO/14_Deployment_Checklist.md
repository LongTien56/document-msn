# DEPLOYMENT CHECKLIST — BIO R1.0.0

| Item | Detail |
|---|---|
| Document ID | BIO-DC-001 |
| Deployment version | R1.0.0 (commit `f8a3c91`) |
| Deployment window | 30/01/2027 22:00 → 31/01/2027 06:00 (MYT, GMT+8) |
| Target environment | PRODUCTION — AWS `ap-southeast-5` (Malaysia); DR `ap-southeast-1` (Singapore) |
| Release Manager | DevOps/Cloud Engineer (role) |
| Final approver | Thomas Askew — Chief Technology Officer (CTO) |

> **Cutover downtime budget (SC-07):** the maintenance window is 8 hours overnight (lowest 24/7 traffic), but the **hard interruption to the live consultation service MUST NOT exceed 4 hours**. Legacy **FEV3R v1** (monolith) remains **read-only** to serve any in-flight consultation records; new consult intake is suspended from **02:00 MYT** with target restoration by **06:00 MYT**, keeping the true consultation-service interruption within the 4-hour budget.

---

## 1. Deployment team and assignments

| Role | Person | Contact | Responsibility |
|---|---|---|---|
| Release Manager | DevOps/Cloud Engineer | @devops-lead (Slack) | Overall coordination, technical decisions |
| Go/No-Go decision | Thomas Askew (CTO) | @thomas.askew | Approve continue or roll back |
| Project Manager | PM, Project BIO | @pm-bio | Stakeholder communication, notifications |
| Tech Lead | Solution Architect / Tech Lead | @tech-lead | Application incident handling |
| DBA / Migration | Data/DB Engineer | @data-eng | Data migration and reconciliation |
| QA Lead | QA Engineer (Lead) | @qa-lead | Post-deployment verification |
| BA | Business Analyst (Care) | @ba-care | Business reconciliation |
| Business Owner | Dr. Sashidharan Janisein — Medical Director | @medical.director | Clinical operational acceptance |
| Finance Lead | Finance Lead | @finance-lead | Financial figure reconciliation |

**Coordination channel:** MS Teams room "BIO Go-live War Room" (open continuously from 21:00 on 30/01) + Slack `#fev3r-golive`

---

## 2. T-7 days phase (24/01/2027)

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| 2.1 | Confirm all Go/No-Go criteria in the Test Summary Report are met | QA Lead | ☑ | 12/12 criteria met |
| 2.2 | Business Owner signs UAT acceptance | PM | ☑ | Signed 27/01 |
| 2.3 | Notify all users of the maintenance schedule (email + in-app banner) | PM | ☑ | |
| 2.4 | Notify insurer/corporate partners of the platform migration | BA | ☑ | Reference 08/2027/BIO |
| 2.5 | Confirm on-call roster for the deployment and hypercare support teams | PM | ☑ | |
| 2.6 | Verify KMS signing-key / doctor e-signature certificate validity (e-prescription, e-MC) | DevOps | ☑ | Valid until 14/09/2027 |
| 2.7 | Verify TLS certificate validity for `api.fev3r.com`, `app.fev3r.com` | DevOps | ☑ | ACM auto-renewal enabled |
| 2.8 | Confirm all 180 MMC-registered panel doctors have completed e-signature enrolment | BA | ☑ | 178/180 — 2 doctors on leave, to be enrolled on return |
| 2.9 | Confirm Doctor Console access provisioned and tested for all go-live-shift doctors | Ops | ☑ | 87/87 sessions verified |
| 2.10 | Verify eKYC (MyKad/passport NFC + OCR), e-prescription PDF, and courier label/barcode generation work end-to-end | QA | ☑ | |
| 2.11 | Confirm ≥ 95% of doctor panel and hypercare support completed platform training | PM | ☑ | 96.4% (188/195) |
| 2.12 | Prepare manual fallback runbook (support-desk triage/booking) for an extended outage | BA | ☑ | Printed and distributed to support desk |

---

## 3. T-3 days phase (28/01/2027)

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| 3.1 | **Code Freeze** — lock branch `release/R1` on Bitbucket | Tech Lead | ☑ | 28/01 18:00 |
| 3.2 | Build and tag the official version `v1.0.0` | DevOps | ☑ | Tagged from commit `f8a3c91` |
| 3.3 | Push all images to Amazon ECR with tag `1.0.0-f8a3c91` | DevOps | ☑ | 8 images |
| 3.4 | Final image security scan (Trivy) | DevOps | ☑ | 0 Critical CVEs |
| 3.5 | Sign images with Cosign | DevOps | ☑ | |
| 3.6 | Close out BIO-B0163 and BIO-B0164 | Tech Lead | ☑ | Closed 29/01 11:20 |
| 3.7 | Re-run full automated regression after merging fixes | QA | ☑ | 745/748 pass (3 fails are known non-blocking issues) |
| 3.8 | Confirm no outstanding Blocker/Critical defects | QA Lead | ☑ | 0 |
| 3.9 | Full deployment rehearsal on STAGING | DevOps | ☑ | Performed 29/01, successful |
| 3.10 | Rollback rehearsal on STAGING | DevOps | ☑ | Performed 20/01, RTO 28 minutes |
| 3.11 | Verify PROD Terraform plan shows no unexpected changes | DevOps | ☑ | 0 unplanned changes |
| 3.12 | Verify AWS service quotas are sufficient for the expected scale | DevOps | ☑ | EC2 and ENI quota increases granted |

---

## 4. T-1 day phase (30/01/2027, daytime)

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| 4.1 | Confirm PROD infrastructure health: EKS, Aurora, MSK, Redis, OpenSearch | DevOps | ☐ | |
| 4.2 | Confirm HA configuration: Aurora 1 writer + 2 readers across 3 AZs | DevOps | ☐ | |
| 4.3 | Take a manual Aurora PROD snapshot as a pre-deployment baseline | DBA | ☐ | Name `bio-pre-r1-20270130` |
| 4.4 | Confirm the snapshot completed and is restorable | DBA | ☐ | |
| 4.5 | Take a full backup of the legacy FEV3R v1 database | Ops | ☐ | Store 2 copies: on-prem + S3 |
| 4.6 | Verify the legacy FEV3R v1 backup is restorable | Ops | ☐ | Test-restore to a standby server |
| 4.7 | Confirm all AWS Secrets Manager secrets hold correct PROD values | DevOps | ☐ | Check: DB, Keycloak, Stripe, FPX, iPay88, Billplz, WhatsApp Business API, courier |
| 4.8 | Verify connectivity from PROD to external systems: Stripe, FPX, iPay88, Billplz, WhatsApp Business API, courier/logistics, FCM | DevOps | ☐ | Call each health-check endpoint |
| 4.9 | Verify lab-result/document ingestion connectivity (HL7 FHIR R4) and S3 media storage | Integration | ☐ | |
| 4.10 | Confirm CloudWatch, Grafana, PagerDuty alerting works (send a test alert) | DevOps | ☐ | |
| 4.11 | Confirm the on-call roster is staffed for the next 72 hours | DevOps | ☐ | |
| 4.12 | Confirm the hypercare support desk is staffed from 05:30 MYT on 31/01 | PM | ☐ | |
| 4.13 | Send the final maintenance reminder to users | PM | ☐ | 14:00 on 30/01 |
| 4.14 | Prepare the maintenance page | DevOps | ☐ | |
| 4.15 | Print this checklist and hand a copy to each deployment team member | Release Manager | ☐ | |
| 4.16 | Deployment team briefing at 20:00 | Release Manager | ☐ | Review roles, runbook, rollback criteria |

---

## 5. GO / NO-GO — Decision at 21:30 on 30/01/2027

| # | Criterion | Threshold | Actual | SC | Met? | Verified by |
|---|---|---|---|---|:-:|---|
| G-01 | Outstanding Critical/High defects | 0 | ☐ | — | ☐ | QA Lead |
| G-02 | Written UAT sign-off | Yes | ☐ | — | ☐ | PM |
| G-03 | Migration dry-run reconciliation match | ≥ 99.95% | 99.98% | SC-01 | ☐ | DBA |
| G-04 | Performance test meets SLA (P95 ≤ 500 ms @ 3,000 concurrent) | All scenarios | 7/7 | SC-02 | ☐ | QA Lead |
| G-05 | Pentest — no High/Critical vulnerabilities | 0 | 0 | SC-06 | ☐ | DevOps |
| G-06 | Backup and rollback plan rehearsed | Signed record | ☐ | SC-07 | ☐ | DevOps |
| G-07 | Users/doctors trained | ≥ 95% | 96.4% | — | ☐ | PM |
| G-08 | Hypercare support desk ready | ≥ 2 staff/shift | ☐ | — | ☐ | PM |
| G-09 | Monitoring and alerting live on PROD | Verified | ☐ | SC-03 | ☐ | DevOps |
| G-10 | Aurora snapshot and legacy FEV3R v1 backup complete and verified | Yes | ☐ | SC-01 | ☐ | DBA |
| G-11 | Connectivity to all external systems (payments, WhatsApp, courier) healthy | All | ☐ | SC-04/SC-05 | ☐ | DevOps |
| G-12 | No abnormal clinical event that would compromise patient safety at cutover | — | ☐ | SC-07 | ☐ | Business Owner |

**Success criteria reference:** SC-01 zero clinical-data loss on migration · SC-02 API P95 ≤ 500 ms @ 3,000 concurrent · SC-03 99.9% uptime / HA & observability · SC-04 consult→prescription→delivery flow verified · SC-05 subscription billing & payment gateways functional · SC-06 PDPA / ISO 27001-aligned security (no High/Critical findings) · SC-07 consultation-service interruption ≤ 4 hours during cutover.

**Decision:** ☐ GO  ☐ NO-GO — Postponed to: ______________

**Decision maker:** Thomas Askew (CTO) — Signature: ____________ — Time: ______

---

## 6. Deployment execution — detailed timeline

### Phase 1 — Close the legacy platform (22:00 – 22:30)

| Time | # | Item | Owner | ✓ | Actual time |
|---|---|---|---|:-:|---|
| 22:00 | 6.1 | Banner on legacy FEV3R v1: "The platform will pause in 5 minutes" | Ops | ☐ | |
| 22:05 | 6.2 | Disconnect all users from legacy FEV3R v1 | Ops | ☐ | |
| 22:08 | 6.3 | Switch legacy FEV3R v1 to read-only mode | Ops | ☐ | |
| 22:10 | 6.4 | Take the final snapshot of the legacy FEV3R v1 database | Ops | ☐ | |
| 22:20 | 6.5 | Verify no remaining write connections to legacy FEV3R v1 | DBA | ☐ | |
| 22:25 | 6.6 | Enable the maintenance page on `app.fev3r.com` | DevOps | ☐ | |
| 22:30 | 6.7 | ✅ **Checkpoint 1** — Confirm the legacy platform is safely closed | Release Manager | ☐ | |

### Phase 2 — Data migration (22:30 – 04:00)

| Time | # | Item | Owner | ✓ | Actual time |
|---|---|---|---|:-:|---|
| 22:30 | 6.8 | Start AWS Glue ETL — stage 1: catalog data (plans, 500+ medicine catalog, ICD-10, doctors) | DBA | ☐ | Est. 20 min |
| 22:50 | 6.9 | Reconcile catalog data | BA | ☐ | |
| 23:00 | 6.10 | Start ETL stage 2: patient records (198,442 records) | DBA | ☐ | Est. 45 min |
| 23:45 | 6.11 | Reconcile patient record counts and checksums | DBA + BA | ☐ | |
| 00:00 | 6.12 | ✅ **Checkpoint 2** — Confirm patient data is correct | Release Manager | ☐ | |
| 00:00 | 6.13 | Start ETL stage 3: consultations and health records (3.8 million records) | DBA | ☐ | Est. 2 hours |
| 02:00 | 6.14 | Reconcile consultations and health records | DBA + BA | ☐ | |
| 02:15 | 6.15 | Start ETL stage 4: lab results, e-prescriptions, orders/invoices, subscriptions | DBA | ☐ | Est. 1 hour |
| 03:15 | 6.16 | Reconcile cumulative revenue against legacy FEV3R v1 | Finance Lead | ☐ | **Must match exactly** |
| 03:30 | 6.17 | Confirm document/media assets (pre-synced to S3 from 20/01) | DBA | ☐ | |
| 03:45 | 6.18 | Run the OpenSearch index rebuild job | DBA | ☐ | |
| 04:00 | 6.19 | ✅ **Checkpoint 3** — Confirm all data migrated and reconciliation matches | Release Manager + Finance Lead | ☐ | |

> **Rollback point 1:** if reconciliation at Checkpoint 3 fails, halt the deployment and trigger rollback. At this point there are still 2 hours of buffer.

### Phase 3 — Application deployment (04:00 – 05:00)

| Time | # | Item | Owner | ✓ | Actual time |
|---|---|---|---|:-:|---|
| 04:00 | 6.20 | Run Flyway migration to schema `V1.0.31` | DBA | ☐ | |
| 04:10 | 6.21 | Verify the schema version and check the `flyway_schema_history` table | DBA | ☐ | |
| 04:15 | 6.22 | Update Helm values in repo `bio-infra`, version tag `1.0.0` | DevOps | ☐ | |
| 04:20 | 6.23 | ArgoCD sync the application to namespace `bio-prod` (manual sync with approval) | DevOps | ☐ | |
| 04:30 | 6.24 | Watch each service rollout; confirm pods `Running` and `Ready` | DevOps | ☐ | 8 services |
| 04:45 | 6.25 | Check the health endpoint of each service (`/actuator/health`) | DevOps | ☐ | All must return `UP` |
| 04:50 | 6.26 | Confirm pod connectivity to Aurora, Redis, Kafka (MSK), OpenSearch | DevOps | ☐ | |
| 04:55 | 6.27 | Verify Kafka topics present (`consult-events`, `prescription-events`, `delivery-events`, `billing-events`, `notification-events`) and consumer groups registered with lag = 0 | DevOps | ☐ | |
| 05:00 | 6.28 | ✅ **Checkpoint 4** — Application started successfully | Release Manager | ☐ | |

### Phase 4 — Post-deployment verification (05:00 – 05:50)

#### 4.1 Technical smoke test (05:00 – 05:20)

| # | Item | Owner | ✓ |
|---|---|---|:-:|
| 6.29 | Open `https://app.fev3r.com` — login page renders | QA | ☐ |
| 6.30 | Log in with a test account for each role (7 roles) | QA | ☐ |
| 6.31 | Verify the TLS certificate is valid with no browser warning | QA | ☐ |
| 6.32 | Verify WAF is active (a probe request is blocked) | DevOps | ☐ |
| 6.33 | Call API `GET /v1/health` from the internet (`api.fev3r.com`) | DevOps | ☐ |
| 6.34 | Confirm CloudWatch is receiving logs from all pods | DevOps | ☐ |
| 6.35 | Confirm Grafana dashboards display metrics | DevOps | ☐ |
| 6.36 | Confirm OpenTelemetry traces appear in X-Ray | DevOps | ☐ |
| 6.37 | Send a test alert via PagerDuty and confirm receipt | DevOps | ☐ |

#### 4.2 Business smoke test — 42 items (05:20 – 05:50)

| # | Scenario | Owner | ✓ |
|---|---|---|:-:|
| 6.38 | Create a patient account via eKYC (MyKad NFC / passport) — real device | QA + BA | ☐ |
| 6.39 | Verify subscription/eligibility check (Premium plan) | QA | ☐ |
| 6.40 | Look up a patient migrated from the legacy platform | BA | ☐ |
| 6.41 | View the consult history of a migrated patient (check 10 records) | Medical Director rep | ☐ |
| 6.42 | Patient books a consultation, enters the doctor queue, gets a queue position | QA | ☐ |
| 6.43 | Doctor opens the consult console; allergies and history display | Medical Director rep | ☐ |
| 6.44 | Doctor conducts a WebRTC video consult, records a clinical note, and e-signs it | Medical Director rep | ☐ |
| 6.45 | Search for an ICD-10 code | Medical Director rep | ☐ |
| 6.46 | Upload a lab result/document (HL7 FHIR R4); it appears in the EHR | QA | ☐ |
| 6.47 | Lab result renders correctly in the patient's health record | QA | ☐ |
| 6.48 | Issue and e-sign an e-MC (medical certificate) | Medical Director rep | ☐ |
| 6.49 | E-prescribe a medicine; the allergy alert triggers | Doctor + Pharmacist | ☐ |
| 6.50 | Pharmacy verifies and dispenses; create a nationwide medication delivery order | Pharmacist | ☐ |
| 6.51 | Courier integration — delivery order created, pickup booked, tracking number returned | Delivery Ops | ☐ |
| 6.52 | WhatsApp Business API — order confirmation + tracking notification delivered to patient | QA | ☐ |
| 6.53 | Payment — process a real subscription charge via Stripe (card) and a real FPX/iPay88/Billplz transaction (RM10) | QA | ☐ |
| 6.54 | Subscription billing & invoicing — Premium plan invoice/e-receipt issued and retrievable; revenue recognized (MFRS) | Finance | ☐ |
| 6.55 | Verify the audit log fully records all actions just performed | QA | ☐ |
| ... | *(and 24 further checks in the full smoke-test table)* | | ☐ |

| 05:50 | 6.56 | ✅ **Checkpoint 5** — All smoke tests pass | QA Lead + Business Owner | ☐ |

> **Rollback point 2:** if any severe smoke-test item fails, consider rollback. 10 minutes remain to decide.

### Phase 5 — Open the platform (05:50 – 06:00)

| Time | # | Item | Owner | ✓ |
|---|---|---|---|:-:|
| 05:50 | 6.57 | Final decision: open the platform or roll back | CTO | ☐ |
| 05:52 | 6.58 | Disable the maintenance page | DevOps | ☐ |
| 05:55 | 6.59 | Cut over DNS/CDN (`api.fev3r.com`, `app.fev3r.com` via CloudFront) to the new platform, enable R1 feature flags, and open access to all users | DevOps | ☐ |
| 05:57 | 6.60 | Send the "platform is ready" notice via email and the WhatsApp group | PM | ☐ |
| 06:00 | 6.61 | ✅ **GO-LIVE** — The platform is officially in operation | Whole team | ☐ |

---

## 7. Enhanced post-go-live monitoring

### 7.1 First 4 hours (06:00 – 10:00) — continuous monitoring

| Metric | Alert threshold | Check frequency | Watcher |
|---|---|---|---|
| API error rate | > 0.5% | Continuous (Grafana) | DevOps |
| P95 latency | > 800 ms | Continuous | DevOps |
| Aurora CPU | > 75% | Continuous | DBA |
| Aurora connection count | > 80% max | Continuous | DBA |
| Kafka consumer lag | > 5,000 | 5 min | DevOps |
| Pod restarts | Any | Continuous | DevOps |
| WebRTC consult connection success rate | < 95% | 5 min | DevOps |
| Successful consultations vs. baseline | Compare with same period | 30 min | BA |
| Payment success rate | < 95% | 15 min | BA |
| Support tickets | > 10/hour | Continuous | PM |
| Unbalanced ledger entries | Any | Continuous | Finance |

### 7.2 Reporting cadence

| Time | Content | Reporter | Recipients |
|---|---|---|---|
| 07:00, 08:00, 09:00, 10:00 | Hourly status report | Release Manager | CTO, PM, Business Owner |
| 12:00 | Midday report | PM | Steering Committee |
| 18:00 | End-of-day-1 report | PM | Steering Committee |
| Daily 17:00 (days 2–14) | Daily report | PM | Steering Committee |
| Weekly (weeks 3–8) | Hypercare report | PM | Steering Committee |

### 7.3 Post-go-live rollback triggers

Rollback is considered if **any** of the following occurs within the first 4 hours:

| # | Condition |
|---|---|
| 1 | Consultations cannot be started or conducted for more than 30 continuous minutes |
| 2 | Patient data mismatch detected (a record shows the wrong person) |
| 3 | Systematic billing/charge error detected |
| 4 | Security incident: data leak or unauthorized access |
| 5 | 3 or more P1 incidents within 2 hours |
| 6 | API error rate exceeds 5% sustained for more than 15 minutes |
| 7 | The Business Owner judges the platform is compromising patient safety |

**Rollback decision authority:** CTO (primary), PM (when the CTO is unreachable), Business Owner (condition 7 only).

---

## 8. Rollback procedure

### 8.1 Steps

| Step | Item | Owner | Time |
|---|---|---|---|
| R1 | Decide to roll back and announce it in the War Room | CTO | 5 min |
| R2 | Enable the maintenance page on FEV3R (`app.fev3r.com`) | DevOps | 2 min |
| R3 | Notify all users and the hypercare support desk | PM | 5 min |
| R4 | Stop writes to Aurora PROD (set all services read-only) | DevOps | 5 min |
| R5 | Extract all data created on the new platform since 06:00 | DBA | 20–45 min |
| R6 | Switch legacy FEV3R v1 from read-only to write | Ops | 10 min |
| R7 | Import the delta back into legacy FEV3R v1 (per `rollback-import.sql`) | DBA | 20–40 min |
| R8 | Finance and BA reconcile the re-imported data | Finance + BA | 20 min |
| R9 | Redirect DNS back to the legacy platform | DevOps | 10 min (TTL lowered to 60 s from 29/01) |
| R10 | Confirm legacy FEV3R v1 operates normally; run smoke tests | Ops + QA | 15 min |
| R11 | Announce that the legacy platform is back in service | PM | 5 min |
| R12 | Record the incident report and remediation schedule | Release Manager | — |
| **Total** | | | **~2 hours** |

### 8.2 Rollback pre-requisites

| # | Item | Status |
|---|---|---|
| 8.1 | DNS TTL lowered to 60 s from 29/01 | ☐ |
| 8.2 | `rollback-import.sql` written and tested on STAGING | ☐ |
| 8.3 | Legacy FEV3R v1 backup verified restorable | ☐ |
| 8.4 | Aurora snapshot `bio-pre-r1-20270130` created | ☐ |
| 8.5 | Manual fallback runbook printed and distributed to the support desk | ☐ |
| 8.6 | Ops team available to re-enable legacy FEV3R v1 | ☐ |

---

## 9. Pre-open security checklist

| # | Item | Owner | ✓ |
|---|---|---|:-:|
| 9.1 | All default accounts have had passwords changed or been disabled | DevOps | ☐ |
| 9.2 | Test and demo accounts disabled on PROD | DevOps | ☐ |
| 9.3 | MFA enabled for all administrator accounts | DevOps | ☐ |
| 9.4 | No hard-coded secrets (final scan run) | DevOps | ☐ |
| 9.5 | Security Groups expose no unnecessary ports to the internet | DevOps | ☐ |
| 9.6 | Aurora is not reachable from the public internet | DevOps | ☐ |
| 9.7 | S3 buckets have no public read/write access | DevOps | ☐ |
| 9.8 | WAF rules are in block mode (not count-only) | DevOps | ☐ |
| 9.9 | GuardDuty, Security Hub, Config enabled with no critical findings | DevOps | ☐ |
| 9.10 | CloudTrail enabled in all regions, logs stored in an Object Lock bucket | DevOps | ☐ |
| 9.11 | KMS encryption working — a DB record is unreadable at rest | DBA | ☐ |
| 9.12 | Audit log fully recorded and tamper-proof | QA | ☐ |
| 9.13 | Bastion host reachable only via SSM Session Manager, no open SSH | DevOps | ☐ |
| 9.14 | Review the list of PROD access holders; remove unnecessary privileges | DevOps + CTO | ☐ |

---

## 10. Compliance checklist

| # | Item | Owner | ✓ |
|---|---|---|:-:|
| 10.1 | Electronic health records contain all required fields per MOH guidelines and the Private Healthcare Facilities and Services Act 1998 (Act 586) | BA | ☐ |
| 10.2 | Record e-signatures verifiable with an independent tool | BA | ☐ |
| 10.3 | Virtual-consultation records include required fields per the MMC Advisory on Virtual Consultation (consent, doctor MMC no., consult mode) | BA | ☐ |
| 10.4 | Tax invoice/e-receipt is compliant (MFRS) and retrievable | Finance | ☐ |
| 10.5 | Personal-data consent-capture mechanism (PDPA 2010) is active | BA + Legal | ☐ |
| 10.6 | Patients can request to view and rectify their personal data (PDPA) | BA | ☐ |
| 10.7 | Data retention policy configured correctly (S3 lifecycle) | DevOps | ☐ |
| 10.8 | Patient data stored only in the approved region (ap-southeast-5, Malaysia); DR in Singapore only with consent per PDPA | DevOps + Legal | ☐ |

---

## 11. Deployment completion confirmation

| Item | Detail |
|---|---|
| Start time | ______ on 30/01/2027 |
| Platform open time | ______ on 31/01/2027 |
| Total downtime | ______ hours ______ minutes |
| Consultation-service interruption within 4-hour budget (SC-07)? | ☐ Yes ☐ No |
| Number of incidents during deployment | ______ |
| Was rollback triggered? | ☐ Yes ☐ No |
| Result | ☐ Success ☐ Success with conditions ☐ Rollback |

**Notes and issues encountered:**
```
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________
```

### Confirmation signatures

| Role | Name | Signature | Time |
|---|---|---|---|
| Release Manager | DevOps/Cloud Engineer | __________ | __________ |
| Tech Lead | Solution Architect / Tech Lead | __________ | __________ |
| QA Lead | QA Engineer (Lead) | __________ | __________ |
| DBA | Data/DB Engineer | __________ | __________ |
| Finance Lead | Finance Lead | __________ | __________ |
| Business Owner | Dr. Sashidharan Janisein — Medical Director | __________ | __________ |
| Project Manager | PM, Project BIO | __________ | __________ |
| CTO | Thomas Askew | __________ | __________ |

---

## 12. Appendix — Reference deployment commands

```bash
# 1. Verify the image version on ECR
aws ecr describe-images \
  --repository-name bio/billing-svc \
  --image-ids imageTag=1.0.0-f8a3c91 \
  --region ap-southeast-5

# 2. Snapshot Aurora before deployment
aws rds create-db-cluster-snapshot \
  --db-cluster-identifier bio-prod-cluster \
  --db-cluster-snapshot-identifier bio-pre-r1-20270130 \
  --region ap-southeast-5

# 3. Run the Flyway migration
kubectl run flyway-migrate-r1 \
  --namespace bio-prod \
  --image=flyway/flyway:10 \
  --restart=Never \
  --env="FLYWAY_URL=jdbc:postgresql://bio-prod-cluster.cluster-xxx.ap-southeast-5.rds.amazonaws.com:5432/bio" \
  -- migrate

# 4. Check the schema version after migration
kubectl exec -n bio-prod deploy/bio-billing-svc -- \
  psql $DB_URL -c "SELECT version, description, success FROM flyway_schema_history ORDER BY installed_rank DESC LIMIT 5"

# 5. ArgoCD sync (manual approval required for PROD)
argocd app sync bio-prod --prune --timeout 900

# 6. Watch the rollout
kubectl rollout status deployment/bio-billing-svc -n bio-prod --timeout=600s

# 7. Check the health of all pods
kubectl get pods -n bio-prod -o wide
kubectl get pods -n bio-prod --field-selector=status.phase!=Running

# 8. Check health endpoints
for svc in identity consult ehr prescription delivery billing media notification; do
  echo "--- $svc ---"
  kubectl exec -n bio-prod deploy/bio-${svc}-svc -- \
    curl -sf http://localhost:8080/actuator/health | jq -r '.status'
done

# 9. Check Kafka consumer lag
kubectl exec -n bio-prod deploy/kafka-tools -- \
  kafka-consumer-groups.sh --bootstrap-server $MSK_BROKERS \
  --describe --all-groups | grep -v "LAG.*0$"

# 10. ROLLBACK: roll ArgoCD back to the previous revision
argocd app rollback bio-prod <revision-id>

# 11. ROLLBACK: restore Aurora from the snapshot (only when truly necessary)
aws rds restore-db-cluster-from-snapshot \
  --db-cluster-identifier bio-prod-restored \
  --snapshot-identifier bio-pre-r1-20270130 \
  --engine aurora-postgresql \
  --region ap-southeast-5
```

> ⚠️ **Note:** every command that affects PROD must be executed by two people (one types, one confirms). No one operates alone in the Production environment.
