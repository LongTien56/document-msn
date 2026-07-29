# DEPLOYMENT CHECKLIST — BLX R1.0.0

| Item | Detail |
|---|---|
| Document ID | BLX-DC-001 |
| Deployment version | R1.0.0 (commit `f8a3c91`) |
| Deployment window | 19/02/2027 20:00 → 20/02/2027 07:00 (GMT) |
| Target environment | PRODUCTION — **AWS** UK region (Elastic Beanstalk); *(simulation referenced Azure UK South / UK West)* |
| Release Manager | DevOps/Cloud Engineer (role) |
| Final approver | Chief Technology Officer, Blinx Solutions Ltd |
| Clinical safety approver | Clinical Safety Officer (DCB0129) — **mandatory, non-delegable** |

> **Downtime budget (C-03):** the maintenance window is 11 hours, deliberately placed on a Friday night into Saturday morning. The hard constraint is that **patient-facing access must not be interrupted for more than 2 hours during core NHS hours (08:00–18:30 Mon–Fri)** — and this window contains none. PACO v2 remains **read-only** throughout so staff can still view historic submissions. Pilot practices do not open their Digital Front Door on v3 until Monday 22/02 at 07:00, giving the support team a full weekend of live-but-quiet operation.

> **The one rule that overrides every other item in this document:** if at any point a clinical write cannot be accounted for — queued, acknowledged, or explicitly quarantined — the deployment stops. Not pauses for discussion. Stops.

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`, `buildspec_uat.yml`) + Elastic Beanstalk; databases **RDS MySQL + PostgreSQL + Amazon Redshift**; branch model `development` → `pre-prod` → `uat` → `master`; infrastructure **AWS** (not Azure — all Azure references in this checklist should be adapted to AWS equivalents before operational use).

## 1. Deployment team and assignments

| Role | Person | Contact | Responsibility |
|---|---|---|---|
| Release Manager | DevOps/Cloud Engineer | @devops-lead | Overall coordination, technical decisions |
| Go/No-Go decision | Chief Technology Officer | @cto | Approve continue or roll back |
| **Clinical safety** | **Clinical Safety Officer (DCB0129)** | @cso | **Independent veto at every checkpoint** |
| Project Manager | PM, Project BLX | @pm-blx | Practice and ICB communication |
| Tech Lead | Solution Architect / Tech Lead | @tech-lead | Application incident handling |
| Integration Engineer | Backend Developer 1 | @integration | IM1 pairing, write-intent queue, reconciliation |
| DBA / Migration | Backend Developer 2 (dual role) | @data-eng | Tenant migration and reconciliation |
| QA Lead | QA Lead | @qa-lead | Post-deployment verification |
| BA | Business Analyst (Clinical) | @ba-clinical | Business reconciliation, practice liaison |
| Business Owner | Michaela Jones — Healthcare Product Lead | @product-lead | Product acceptance |
| ICB Representative | Digital Primary Care Lead, NHS C&M ICB | (on call, not on shift) | Informed at each checkpoint |

**Coordination channel:** Microsoft Teams room "BLX Go-live War Room" (open continuously from 19:00 on 19/02) + `#blx-golive`

---

## 2. T-7 days phase (13/02/2027)

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| 2.1 | Confirm all Go/No-Go criteria in the Test Summary Report are met | QA Lead | ☑ | 15/15 criteria met |
| 2.2 | Business Owner signs UAT acceptance | PM | ☑ | Signed 17/02 |
| 2.3 | **Clinical Safety Case Report signed by the CSO** | CSO | ☑ | Signed 18/02 — deployment cannot proceed without this |
| 2.4 | Notify all 12 pilot practices of the maintenance schedule | PM | ☑ | Email + call from each named implementation contact |
| 2.5 | Notify the ICB Deployment Board | PM | ☑ | Reference BLX/ICB/2027/014 |
| 2.6 | Confirm IM1 pairing is live for all 12 pilot practices on the v3 endpoints | Integration | ☑ | 12/12 confirmed with both suppliers |
| 2.7 | Confirm on-call roster for deployment and hypercare | PM | ☑ | 24/7 cover for 10 days |
| 2.8 | Verify TLS certificate validity for `api.blinxpaco.com`, `app.blinxpaco.com`, `paco.blinxpaco.com` | DevOps | ☑ | Auto-renewal enabled, valid to 11/2027 |
| 2.9 | Verify NHS Login, PDS, CIS2 and National Data Opt-Out production credentials and endpoints | Integration | ☑ | All four verified against production |
| 2.10 | Confirm ≥ 95% of pilot practice staff have completed training | PM | ☑ | 96.8% (243/251) |
| 2.11 | Confirm RocketBar desktop host deployed and tested on every pilot practice workstation | Ops | ☑ | 218/218 workstations |
| 2.12 | Verify SNOMED CT UK Edition January 2027 release promoted and impact-assessed against all published forms | Integration | ☑ | 0 inactive concepts referenced |
| 2.13 | Prepare the manual fallback runbook (telephone triage and paper form) for an extended outage | BA | ☑ | Printed, one copy at each practice front desk |
| 2.14 | Confirm the accessibility statement is published | BA | ☑ | Live at `blinxpaco.com/accessibility` |

---

## 3. T-3 days phase (17/02/2027)

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| 3.1 | **Code Freeze** — lock branch `release/R1` on GitHub | Tech Lead | ☑ | 17/02 18:00 |
| 3.2 | Build and tag the official version `v3.0.0` | DevOps | ☑ | Tagged from commit `f8a3c91` |
| 3.3 | Push all images to Azure Container Registry with tag `3.0.0-f8a3c91` | DevOps | ☑ | 15 images |
| 3.4 | Final image security scan (Trivy) | DevOps | ☑ | 0 Critical CVEs |
| 3.5 | Sign images with Cosign | DevOps | ☑ | |
| 3.6 | Close out BLX-B0141 and BLX-B0144 | Tech Lead | ☑ | Closed 17/02 14:10 |
| 3.7 | Re-run full automated regression, **including all always-on gates** | QA | ☑ | 685/688 pass (3 known non-blocking); red-flag 77/77; tenant isolation 612/612; accessibility 0 violations |
| 3.8 | Confirm no outstanding Blocker/Critical defects | QA Lead | ☑ | 0 |
| 3.9 | **Confirm no outstanding defect with Clinical Impact ≥ Medium** | CSO | ☑ | 0 |
| 3.10 | Full deployment rehearsal on STAGING | DevOps | ☑ | Performed 18/02, successful |
| 3.11 | Rollback rehearsal on STAGING — whole release **and** single tenant, both with a non-empty write-intent queue | DevOps | ☑ | Performed 03/02: whole release 31 min, single tenant 6 min, 0 intents lost |
| 3.12 | Verify PROD Terraform plan shows no unexpected changes | DevOps | ☑ | 0 unplanned changes |
| 3.13 | Verify Azure subscription quotas are sufficient | DevOps | ☑ | vCPU and public IP quota increases granted |
| 3.14 | Confirm Service Bus geo-disaster-recovery pairing is active and healthy | DevOps | ☑ | Alias resolving, replication lag 0 |

---

## 4. T-1 day phase (18/02/2027, daytime)

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| 4.1 | Confirm PROD infrastructure health: AKS, PostgreSQL, Event Hubs, Service Bus, Redis, Data Explorer | DevOps | ☐ | |
| 4.2 | Confirm HA configuration: PostgreSQL zone-redundant + 2 read replicas across 3 zones | DevOps | ☐ | |
| 4.3 | Take a manual PostgreSQL PROD snapshot as a pre-deployment baseline | DBA | ☐ | Name `paco-pre-r1-20270218` |
| 4.4 | Confirm the snapshot completed and is restorable | DBA | ☐ | Test-restore to a scratch server |
| 4.5 | Take a full backup of the PACO v2 database | Ops | ☐ | Two copies, geo-redundant |
| 4.6 | Verify the v2 backup is restorable | Ops | ☐ | Test-restore verified |
| 4.7 | Confirm all Azure Key Vault secrets hold correct PROD values | DevOps | ☐ | DB, Entra ID, CIS2, NHS Login, PDS, NDOO, IM1 credentials per practice, GOV.UK Notify, SMS gateway |
| 4.8 | Verify PROD connectivity to every external system | Integration | ☐ | EMIS, TPP, GP Connect, NHS Login, PDS, NDOO, SNOMED terminology, GOV.UK Notify, SMS |
| 4.9 | **Perform a live coded write to a test patient in each clinical system and confirm the entry exists** | Integration | ☐ | Read-back verified, not just acknowledged |
| 4.10 | Confirm Azure Monitor, Grafana and PagerDuty alerting works (send a test alert) | DevOps | ☐ | |
| 4.11 | Confirm the write-intent queue is empty in PROD before cutover | Integration | ☐ | Must be 0 |
| 4.12 | Confirm the on-call roster is staffed for the next 72 hours | DevOps | ☐ | |
| 4.13 | Confirm named implementation contacts are available from 06:30 on 20/02 | PM | ☐ | |
| 4.14 | Send the final maintenance reminder to pilot practices | PM | ☐ | 14:00 on 18/02 |
| 4.15 | Prepare the maintenance page (NHS-styled, with practice telephone numbers) | DevOps | ☐ | |
| 4.16 | Print this checklist and hand a copy to each deployment team member | Release Manager | ☐ | |
| 4.17 | Deployment team briefing at 19:00 on 19/02 | Release Manager | ☐ | Review roles, runbook, rollback criteria, CSO veto |

---

## 5. GO / NO-GO — Decision at 19:30 on 19/02/2027

| # | Criterion | Threshold | Actual | SC | Met? | Verified by |
|---|---|---|---|---|:-:|---|
| G-01 | Outstanding Critical/High defects | 0 | ☐ | SC-02 | ☐ | QA Lead |
| G-02 | **Outstanding defects with Clinical Impact ≥ Medium** | **0** | ☐ | SC-02 | ☐ | **CSO** |
| G-03 | Written UAT sign-off from the Business Owner | Yes | ☐ | SC-03 | ☐ | PM |
| G-04 | **Clinical Safety Case Report signed for this release** | Signed | ☐ | SC-08 | ☐ | **CSO** |
| G-05 | Tenant migration dry-run reconciliation | ≥ 99.99% | 100% | SC-10 | ☐ | DBA |
| G-06 | IM1 write success rate in UAT | ≥ 99.5% | 99.87% | SC-07 | ☐ | Integration |
| G-07 | Performance test meets SLA (P95 ≤ 400 ms @ 5,000 concurrent) | All scenarios | 8/8 | — | ☐ | QA Lead |
| G-08 | Pentest — no High/Critical vulnerabilities | 0 | 0 | SC-08 | ☐ | DevOps |
| G-09 | WCAG 2.2 AA audit — no outstanding A or AA issues | 0 | 0 | SC-09 | ☐ | QA Lead |
| G-10 | Backup and rollback plan rehearsed, incl. per-tenant and non-empty queue | Signed record | ☐ | — | ☐ | DevOps |
| G-11 | Practice staff trained | ≥ 95% | 96.8% | — | ☐ | PM |
| G-12 | Support cover ready | 2 contacts/practice | ☐ | — | ☐ | PM |
| G-13 | Monitoring and alerting live on PROD | Verified | ☐ | — | ☐ | DevOps |
| G-14 | PostgreSQL snapshot and PACO v2 backup complete and verified | Yes | ☐ | — | ☐ | DBA |
| G-15 | Connectivity to all external systems healthy; live coded write verified on both clinical systems | All | ☐ | SC-07 | ☐ | Integration |
| G-16 | Write-intent queue empty in PROD | 0 | ☐ | SC-07 | ☐ | Integration |
| G-17 | ICB Deployment Board approval for the pilot wave | Minuted | ☐ | — | ☐ | PM |

**Decision:** ☐ GO  ☐ NO-GO — Postponed to: ______________

**Decision maker:** Chief Technology Officer — Signature: ____________ — Time: ______
**Clinical safety concurrence:** Clinical Safety Officer — Signature: ____________ — Time: ______

> **Both signatures are required.** The CSO's is not advisory. A CTO "GO" without CSO concurrence is not a GO.

---

## 6. Deployment execution — detailed timeline

### Phase 1 — Close PACO v2 (20:00 – 20:30)

| Time | # | Item | Owner | ✓ | Actual time |
|---|---|---|---|:-:|---|
| 20:00 | 6.1 | Banner on PACO v2: "PACO will pause in 5 minutes" | Ops | ☐ | |
| 20:05 | 6.2 | Disconnect all users from PACO v2 | Ops | ☐ | |
| 20:08 | 6.3 | **Drain the v2 write-intent queue** — process every queued intent, or quarantine and list any that cannot complete | Integration | ☐ | **Do not proceed until the queue is accounted for** |
| 20:15 | 6.4 | Record the count of in-flight intents carried forward | Integration | ☐ | Expected ~30; recorded: ______ |
| 20:18 | 6.5 | Switch PACO v2 to read-only mode | Ops | ☐ | |
| 20:20 | 6.6 | Take the final snapshot of the PACO v2 database | Ops | ☐ | |
| 20:25 | 6.7 | Verify no remaining write connections to v2 | DBA | ☐ | |
| 20:28 | 6.8 | Enable the maintenance page on `paco.blinxpaco.com` and `app.blinxpaco.com` | DevOps | ☐ | Shows each practice's telephone number and NHS 111 |
| 20:30 | 6.9 | ✅ **Checkpoint 1** — v2 safely closed, in-flight intents accounted for | Release Manager + **CSO** | ☐ | |

### Phase 2 — Tenant and data migration (20:30 – 02:40)

| Time | # | Item | Owner | ✓ | Actual time |
|---|---|---|---|:-:|---|
| 20:30 | 6.10 | Start Azure Data Factory ETL — stage 1: tenant configuration, branding, capacity and routing rules (12 tenants) | DBA | ☐ | Est. 25 min |
| 20:55 | 6.11 | Reconcile tenant configuration — every setting compared | BA | ☐ | **100% match required** |
| 21:05 | 6.12 | Start ETL stage 2: form definitions and versions (384 records) | DBA | ☐ | Est. 30 min |
| 21:35 | 6.13 | **Compare every published form field by field, including SNOMED bindings and red-flag rules** | BA + **CSO** | ☐ | **100% identical required — a form that is not identical is not migrated** |
| 21:50 | 6.14 | ✅ **Checkpoint 2** — configuration and forms verified | Release Manager + **CSO** | ☐ | |
| 21:50 | 6.15 | Start ETL stage 3: patient references and consent records (108,412 + 126,033) | DBA | ☐ | Est. 50 min |
| 22:40 | 6.16 | Reconcile patient and consent record counts and checksums | DBA + BA | ☐ | |
| 22:55 | 6.17 | Start ETL stage 4: form submissions and attachments (291,847) | DBA | ☐ | Est. 1h 20m |
| 00:15 | 6.18 | Start ETL stage 5: messages, campaign recipients, audit (10.8m records) | DBA | ☐ | Est. 1h 40m |
| 01:55 | 6.19 | Reconcile all remaining entities | DBA + BA | ☐ | |
| 02:10 | 6.20 | **Migrate the in-flight write intents recorded at step 6.4 into the v3 queue** | Integration | ☐ | Count must match step 6.4 exactly |
| 02:25 | 6.21 | Rebuild the Azure AI Search index | DBA | ☐ | |
| 02:40 | 6.22 | ✅ **Checkpoint 3** — all data migrated, reconciliation matches, in-flight intents carried | Release Manager + BA | ☐ | |

> **Rollback point 1:** if reconciliation at Checkpoint 3 fails, halt and roll back. There are still 4 hours of buffer at this point — use them rather than pressing on.

### Phase 3 — Application deployment (02:40 – 03:50)

| Time | # | Item | Owner | ✓ | Actual time |
|---|---|---|---|:-:|---|
| 02:40 | 6.23 | Run EF Core migration to schema `V3.0.28` | DBA | ☐ | |
| 02:50 | 6.24 | Verify the schema version and migration history table | DBA | ☐ | |
| 02:55 | 6.25 | **Verify row-level security policies are present and enabled on every tenant-scoped table** | DBA | ☐ | A missing policy is a data-exposure risk, not a config detail |
| 03:00 | 6.26 | Update Helm values in `paco-infra`, version tag `3.0.0` | DevOps | ☐ | |
| 03:05 | 6.27 | Argo CD sync to namespaces `paco-access`, `paco-clinical`, `paco-system`, `paco-platform` (manual sync with approval) | DevOps | ☐ | |
| 03:15 | 6.28 | Watch each service rollout; confirm pods `Running` and `Ready` | DevOps | ☐ | 15 services |
| 03:30 | 6.29 | Check the health endpoint of each service | DevOps | ☐ | All must return `Healthy` |
| 03:35 | 6.30 | Confirm pod connectivity to PostgreSQL, Redis, Event Hubs, Service Bus, Data Explorer | DevOps | ☐ | |
| 03:40 | 6.31 | Verify Event Hubs topics present and consumer groups registered with lag = 0 | DevOps | ☐ | |
| 03:45 | 6.32 | **Verify the write-intent Service Bus queue is reachable, and process the carried-over in-flight intents** | Integration | ☐ | All must reach `ACKNOWLEDGED`, count matching step 6.20 |
| 03:50 | 6.33 | ✅ **Checkpoint 4** — application started, in-flight intents completed | Release Manager + **CSO** | ☐ | |

### Phase 4 — Post-deployment verification (03:50 – 06:50)

#### 4.1 Technical smoke test (03:50 – 04:20)

| # | Item | Owner | ✓ |
|---|---|---|:-:|
| 6.34 | Open `https://app.blinxpaco.com` — sign-in page renders | QA | ☐ |
| 6.35 | Sign in with a test account for each of the 9 roles, MFA enforced on all | QA | ☐ |
| 6.36 | Sign in via NHS CIS2 with a test smartcard | QA | ☐ |
| 6.37 | Verify the TLS certificate is valid with no browser warning | QA | ☐ |
| 6.38 | Verify WAF is active (a probe request is blocked) | DevOps | ☐ |
| 6.39 | Call `GET /v1/health` from the internet | DevOps | ☐ |
| 6.40 | **Run the tenant-isolation suite against PROD** — all 612 assertions must deny | QA | ☐ |
| 6.41 | Confirm Azure Monitor is receiving logs from all pods | DevOps | ☐ |
| 6.42 | Confirm Grafana dashboards display metrics | DevOps | ☐ |
| 6.43 | Confirm OpenTelemetry traces appear in Application Insights | DevOps | ☐ |
| 6.44 | Send a test alert via PagerDuty and confirm receipt | DevOps | ☐ |
| 6.45 | **Confirm no patient identifier or clinical content appears in any log line** (sample 500 lines) | QA | ☐ |

#### 4.2 Business smoke test — 48 items (04:20 – 06:50)

| # | Scenario | Owner | ✓ |
|---|---|---|:-:|
| 6.46 | Open the Digital Front Door for each of the 12 pilot practices; confirm correct branding, capacity state and request types | BA | ☐ |
| 6.47 | Confirm the urgent-care banner is present on every practice's front door | **CSO** | ☐ |
| 6.48 | Authenticate a test patient via NHS Login; confirm PDS resolves demographics and registered practice | QA | ☐ |
| 6.49 | Confirm the National Data Opt-Out is evaluated and logged | QA | ☐ |
| 6.50 | Submit a Health Form; confirm classification, routing and the deciding rule are recorded | QA | ☐ |
| 6.51 | **Trigger a red-flag rule; confirm immediate interruption and that the submission is created even on abandonment** | **CSO** | ☐ |
| 6.52 | **Run the full 47-rule red-flag regression against PROD** | QA + **CSO** | ☐ |
| 6.53 | Confirm the coded form entry and readable document reach the clinical record — **read back from EMIS, not just acknowledged** | Integration | ☐ |
| 6.54 | Repeat 6.53 against TPP SystmOne | Integration | ☐ |
| 6.55 | Open a patient in EMIS Web; confirm RocketBar picks up context in ≤ 1 s | BA | ☐ |
| 6.56 | Repeat 6.55 against TPP SystmOne | BA | ☐ |
| 6.57 | Confirm RocketBar shows "no patient in context" when the clinical system supplies no NHS Number | QA | ☐ |
| 6.58 | Send a Quick Send SMS with a self-booking link; confirm consent was checked and the message logged to the record | BA | ☐ |
| 6.59 | File a Quick Form; confirm atomic coded filing and read-back presence in the record | Integration | ☐ |
| 6.60 | Patient opens the booking link, views live availability, and books a slot | QA | ☐ |
| 6.61 | **Confirm the booking exists in the clinical system's appointment book and that the confirmation carried its reference** | Integration | ☐ |
| 6.62 | Force a booking rejection; confirm **no confirmation message is sent** | QA + **CSO** | ☐ |
| 6.63 | Patient self-cancels; confirm the slot is released in the clinical system | QA | ☐ |
| 6.64 | Look up a patient migrated from v2; confirm submission history is complete and correctly ordered | BA | ☐ |
| 6.65 | Confirm a migrated published form renders identically to its v2 original | BA | ☐ |
| 6.66 | Create a small test campaign (5 synthetic recipients); confirm the exclusion breakdown appears and must be viewed | BA | ☐ |
| 6.67 | Withdraw consent for one recipient between scheduling and dispatch; confirm exclusion at dispatch | QA | ☐ |
| 6.68 | Confirm each sent message is written to the record as a coded communication entry | Integration | ☐ |
| 6.69 | Open the integration health panel for each pilot practice | Integration | ☐ |
| 6.70 | Confirm the daily reconciliation job is scheduled and will run at 02:00 in `Europe/London` | DevOps | ☐ |
| 6.71 | Verify the audit log fully records every action performed above, immutably | QA | ☐ |
| 6.72 | Attempt to alter an audit record as a system administrator; confirm refusal | QA | ☐ |
| 6.73 | Verify field-level encryption: query the database directly and confirm NHS Number and form answers are ciphertext | DBA | ☐ |
| ... | *(and 20 further checks in the full smoke-test table)* | | ☐ |

| 06:50 | 6.74 | ✅ **Checkpoint 5** — All smoke tests pass | QA Lead + Business Owner + **CSO** | ☐ |

> **Rollback point 2:** if any smoke-test item marked with CSO involvement fails, roll back. Do not "note it and monitor". Those items are the hazard controls.

### Phase 5 — Open the platform (06:50 – 07:00)

| Time | # | Item | Owner | ✓ |
|---|---|---|---|:-:|
| 06:50 | 6.75 | Final decision: open or roll back | CTO + **CSO** | ☐ |
| 06:52 | 6.76 | Disable the maintenance page | DevOps | ☐ |
| 06:55 | 6.77 | Cut over DNS/Front Door to v3; enable R1 feature flags for the 12 pilot tenants only | DevOps | ☐ |
| 06:57 | 6.78 | Send the "PACO is ready" notice to each pilot practice's named contact and the ICB | PM | ☐ |
| 07:00 | 6.79 | ✅ **GO-LIVE** — the platform is officially in operation | Whole team | ☐ |

> **Note:** pilot practices do not open their Digital Front Door to patients until **Monday 22/02 at 07:00**. Saturday and Sunday are deliberately quiet — staff-side functions are live and can be exercised, patient-facing volume is near zero, and the team gets two days of real production telemetry before the estate's busiest hour.

---

## 7. Enhanced post-go-live monitoring

### 7.1 First 72 hours — continuous monitoring

| Metric | Alert threshold | Check frequency | Watcher |
|---|---|---|---|
| **IM1 write success rate** | **< 99.5% for 15 min** | **Continuous** | **Integration** |
| **Write-intent dead-letter count** | **> 0** | **Continuous** | **Integration** |
| **Write-intent queue depth** | > 2,000 | Continuous | Integration |
| **Booking confirmation without clinical-system acknowledgement** | **Any occurrence** | **Continuous** | **QA + CSO** |
| **Red-flag rule engine availability** | Any failure | Continuous | DevOps + CSO |
| **Cross-tenant access attempt** | Any occurrence | Continuous | Security on-call |
| API error rate | > 0.5% | Continuous | DevOps |
| P95 latency | > 600 ms | Continuous | DevOps |
| PostgreSQL CPU | > 75% | Continuous | DBA |
| PostgreSQL connection count | > 80% max | Continuous | DBA |
| Event Hubs consumer lag | > 5,000 | 5 min | DevOps |
| Pod restarts | Any | Continuous | DevOps |
| Submissions vs. v2 baseline per practice | Significant deviation | Hourly | BA |
| Consent-evaluation fail-safe events | > 20/hour | 15 min | BA + DPO |
| Support contacts | > 5/hour/practice | Continuous | PM |

**The first daily reconciliation run at 02:00 on 21/02 is the single most important post-go-live check.** The Integration Engineer and the CSO both review it directly; it is not left to the automated ticket.

### 7.2 Reporting cadence

| Time | Content | Reporter | Recipients |
|---|---|---|---|
| 08:00, 12:00, 16:00, 20:00 (days 1–3) | Status report | Release Manager | CTO, CSO, PM, Business Owner |
| **Monday 22/02, 09:00 and 12:00** | **Front-door opening report** | Release Manager | CTO, CSO, PM, ICB |
| Daily 17:00 (days 4–14) | Daily report | PM | Steering Committee, ICB |
| Weekly (weeks 3–10) | Hypercare report | PM | Steering Committee, ICB Deployment Board |

### 7.3 Post-go-live rollback triggers

Rollback is considered if **any** of the following occurs:

| # | Condition | Window |
|---|---|---|
| 1 | **Evidence of a clinical write being lost without alerting** | **Any time — immediate, no 2-hour window** |
| 2 | **A red-flag escalation fails to fire** | **Any time — immediate** |
| 3 | **Evidence of cross-tenant data exposure** | **Any time — immediate** |
| 4 | A patient receives a booking confirmation for an appointment that does not exist | Any time — immediate |
| 5 | The Digital Front Door or submission flow unavailable for more than 30 continuous minutes during core NHS hours | First 14 days |
| 6 | 3 or more P1 incidents within 4 hours | First 14 days |
| 7 | API error rate exceeds 5% sustained for more than 15 minutes | First 14 days |
| 8 | The CSO judges that the platform is compromising patient safety | Any time |

**Rollback decision authority:** CTO (primary), PM (when the CTO is unreachable), **CSO (conditions 1, 2, 4 and 8 — unilaterally, without needing CTO agreement)**.

---

## 8. Rollback procedure

### 8.1 Steps — whole release

| Step | Item | Owner | Time |
|---|---|---|---|
| R1 | Decide to roll back; announce in the War Room | CTO / CSO | 5 min |
| R2 | Enable the maintenance page | DevOps | 2 min |
| R3 | Notify all pilot practices and the ICB | PM | 5 min |
| R4 | **Drain the v3 write-intent queue** — process or explicitly quarantine every queued intent, and record the list | Integration | 15–30 min |
| R5 | Stop writes to PostgreSQL PROD (set all services read-only) | DevOps | 5 min |
| R6 | Extract all data created on v3 since go-live | DBA | 20–40 min |
| R7 | Switch PACO v2 from read-only to write | Ops | 10 min |
| R8 | Import the delta back into v2 | DBA | 20–30 min |
| R9 | BA reconciles the re-imported data | BA | 20 min |
| R10 | Redirect DNS back to v2 | DevOps | 10 min (TTL lowered to 60 s from 17/02) |
| R11 | Confirm v2 operates normally; run smoke tests | Ops + QA | 15 min |
| R12 | **Verify no clinical write was lost in either direction** — reconcile the R4 list against both systems | Integration + **CSO** | 20 min |
| R13 | Announce that v2 is back in service | PM | 5 min |
| R14 | Record the incident report and remediation schedule | Release Manager | — |
| **Total** | | | **~2 hours** |

> **Step R4 is not optional and cannot be shortened to save time.** Rolling back with intents still in flight would strand clinical writes between two systems, which is worse than the incident that prompted the rollback. If the queue cannot be drained, the rollback pauses until it can — and the practices are told exactly that.

### 8.2 Steps — single tenant

A single practice can be rolled back to v2 without affecting the other eleven. This is the mechanism Wave 1 depends on.

| Step | Item | Owner | Time |
|---|---|---|---|
| T1 | Drain that tenant's write intents | Integration | 2 min |
| T2 | Disable the tenant's feature flags on v3 | DevOps | 1 min |
| T3 | Re-enable the tenant on v2 | Ops | 1 min |
| T4 | Export and re-import the tenant's v3 delta | DBA | 1 min |
| T5 | Verify and notify the practice | BA | 1 min |
| **Total** | | | **~6 minutes** |

### 8.3 Rollback pre-requisites

| # | Item | Status |
|---|---|---|
| 8.1 | DNS TTL lowered to 60 s from 17/02 | ☐ |
| 8.2 | `rollback-import` scripts written and tested on STAGING | ☐ |
| 8.3 | PACO v2 backup verified restorable | ☐ |
| 8.4 | PostgreSQL snapshot `paco-pre-r1-20270218` created | ☐ |
| 8.5 | Per-tenant rollback rehearsed with a non-empty queue | ☐ |
| 8.6 | Manual fallback runbook printed and at each practice front desk | ☐ |
| 8.7 | Ops team available to re-enable v2 | ☐ |

---

## 9. Pre-open security checklist

| # | Item | Owner | ✓ |
|---|---|---|:-:|
| 9.1 | All default accounts have had passwords changed or been disabled | DevOps | ☐ |
| 9.2 | Test and demo accounts disabled on PROD | DevOps | ☐ |
| 9.3 | **MFA enforced on every staff account, with no exemption path available** | DevOps | ☐ |
| 9.4 | No hard-coded secrets (final scan run) | DevOps | ☐ |
| 9.5 | Network Security Groups expose no unnecessary ports | DevOps | ☐ |
| 9.6 | PostgreSQL reachable only via Private Endpoint, not from the internet | DevOps | ☐ |
| 9.7 | Blob containers have no public access; the audit container is immutable | DevOps | ☐ |
| 9.8 | WAF rules are in block mode (not detection-only) | DevOps | ☐ |
| 9.9 | Defender for Cloud and Sentinel enabled with no critical findings | DevOps | ☐ |
| 9.10 | Activity logs enabled, stored in an immutable container | DevOps | ☐ |
| 9.11 | Key Vault encryption working — a DB record is unreadable at rest | DBA | ☐ |
| 9.12 | **Row-level security enabled on every tenant-scoped table** | DBA | ☐ |
| 9.13 | Audit log fully recorded and tamper-proof | QA | ☐ |
| 9.14 | Bastion reachable only via Azure Bastion with just-in-time access | DevOps | ☐ |
| 9.15 | **Blinx support elevation requires a ticket reference and notifies the practice — verified in PROD** | DevOps | ☐ |
| 9.16 | Review the list of PROD access holders; remove unnecessary privileges | DevOps + CTO | ☐ |

---

## 10. Compliance checklist

| # | Item | Owner | ✓ |
|---|---|---|:-:|
| 10.1 | **DCB0129 Clinical Safety Case Report signed for R1.0.0** | CSO | ☐ |
| 10.2 | **Hazard Log current, with no hazard above Acceptable residual rating** | CSO | ☐ |
| 10.3 | DCB0160 evidence pack available to each deploying practice and the ICB | BA | ☐ |
| 10.4 | DTAC evidence pack complete and versioned to this release | BA | ☐ |
| 10.5 | DSP Toolkit status "Standards Met" and current | DPO | ☐ |
| 10.6 | Cyber Essentials Plus certificate current | DevOps | ☐ |
| 10.7 | DPIA reviewed and current for R1 scope | DPO | ☐ |
| 10.8 | Record of processing (UK GDPR Art. 30) updated | DPO | ☐ |
| 10.9 | **All patient data resident in the UK; no processing, support access, logging or backup outside Azure UK South / UK West — verified** | DevOps + DPO | ☐ |
| 10.10 | National Data Opt-Out enforcement live and logging every evaluation | Integration | ☐ |
| 10.11 | Retention policies configured per the Records Management Code of Practice 2021 | DevOps | ☐ |
| 10.12 | Accessibility statement published and accurate | BA | ☐ |
| 10.13 | Patients can view their consents and who has accessed their data | QA | ☐ |
| 10.14 | SNOMED CT UK Edition release current, with no inactive concepts in published forms | Integration | ☐ |
| 10.15 | **MHRA classification re-confirmed: no autonomous clinical decision introduced in this release** | CSO | ☐ |

---

## 11. Deployment completion confirmation

| Item | Detail |
|---|---|
| Start time | ______ on 19/02/2027 |
| Platform open time | ______ on 20/02/2027 |
| Total downtime | ______ hours ______ minutes |
| Core-hours patient-access interruption (C-03: must be 0 for this window) | ______ |
| In-flight write intents carried at cutover | ______ |
| In-flight write intents completed after cutover | ______ (**must match**) |
| Clinical writes unaccounted for | ______ (**must be 0**) |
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
| Integration Engineer | Backend Developer 1 | __________ | __________ |
| QA Lead | QA Lead | __________ | __________ |
| DBA | Backend Developer 2 | __________ | __________ |
| **Clinical Safety Officer** | Appointed CSO (DCB0129) | __________ | __________ |
| Business Owner | Michaela Jones — Healthcare Product Lead | __________ | __________ |
| Project Manager | PM, Project BLX | __________ | __________ |
| CTO | Chief Technology Officer | __________ | __________ |

---

## 12. Appendix — Reference deployment commands

```bash
# 1. Verify the image version in Azure Container Registry
az acr repository show-tags \
  --name pacoprodacr \
  --repository paco/writeback-service \
  --orderby time_desc --top 5

# 2. Snapshot PostgreSQL before deployment
az postgres flexible-server backup create \
  --resource-group paco-prod-uks \
  --name paco-prod-pg \
  --backup-name paco-pre-r1-20270218

# 3. Confirm the write-intent queue is empty before cutover
az servicebus queue show \
  --resource-group paco-prod-uks \
  --namespace-name paco-prod-sb \
  --name clinical-write-intents \
  --query "{active:countDetails.activeMessageCount, dlq:countDetails.deadLetterMessageCount}"

# 4. Run the EF Core migration
kubectl run ef-migrate-r1 \
  --namespace paco-clinical \
  --image=pacoprodacr.azurecr.io/paco/migrator:3.0.0-f8a3c91 \
  --restart=Never -- database update

# 5. Verify row-level security is enabled on every tenant-scoped table
kubectl exec -n paco-platform deploy/paco-service-audit -- \
  psql $DB_URL -c "SELECT schemaname, tablename, rowsecurity FROM pg_tables \
    WHERE schemaname NOT IN ('pg_catalog','information_schema') AND rowsecurity = false"
# ^ MUST return zero rows for tenant-scoped tables

# 6. Argo CD sync (manual approval required for PROD)
argocd app sync paco-prod --prune --timeout 900

# 7. Watch the rollout
kubectl rollout status deployment/paco-service-writeback -n paco-clinical --timeout=600s

# 8. Check the health of all pods
kubectl get pods -A -l app.kubernetes.io/part-of=paco --field-selector=status.phase!=Running

# 9. Check health endpoints
for svc in identity frontdoor consent forms triage appointments navigation comms \
           clinical-integration writeback terminology audit notification; do
  echo "--- $svc ---"
  kubectl exec -n paco-platform deploy/paco-service-${svc} -- \
    curl -sf http://localhost:8080/health | jq -r '.status'
done

# 10. VERIFY A LIVE CODED WRITE reaches the clinical record (read-back, not just acknowledgement)
curl -sS -X POST https://api.blinxpaco.com/v1/clinical/write-intents \
  -H "Authorization: Bearer $SMOKE_TOKEN" \
  -H "Idempotency-Key: smoke-$(uuidgen)" \
  -d @smoke-write-intent.json | jq -r '.data.intentId' | tee /tmp/intent

curl -sS "https://api.blinxpaco.com/v1/clinical/write-intents/$(cat /tmp/intent)" \
  -H "Authorization: Bearer $SMOKE_TOKEN" \
  | jq '{state, clinicalSystemRef}'
# ^ state MUST be ACKNOWLEDGED **and** clinicalSystemRef MUST be non-null.
#   An acknowledgement without a record reference is exactly defect BLX-B0091.

# 11. Run the tenant-isolation suite against PROD
kubectl run tenant-isolation-check -n paco-platform \
  --image=pacoprodacr.azurecr.io/paco/isolation-suite:3.0.0-f8a3c91 \
  --restart=Never --env="TARGET=https://api.blinxpaco.com" -- run
# ^ MUST report 612/612 denied

# 12. ROLLBACK: roll Argo CD back to the previous revision
argocd app rollback paco-prod <revision-id>

# 13. ROLLBACK: restore PostgreSQL from the snapshot (only when truly necessary)
az postgres flexible-server restore \
  --resource-group paco-prod-uks \
  --name paco-prod-pg-restored \
  --source-server paco-prod-pg \
  --restore-time "2027-02-18T20:00:00Z"
```

> ⚠️ **Note:** every command that affects PROD must be executed by two people (one types, one confirms). No one operates alone in the Production environment. Commands 3, 10 and 11 are the three that must never be skipped for time — they are the direct verification of the platform's three highest-rated hazards.
