# HANDOVER DOCUMENT — PROJECT BLX (PACO PLATFORM 3.0)

| Item | Detail |
|---|---|
| Document ID | BLX-HO-001 |
| Version | v1.0 |
| Handover date | 31/05/2027 |
| Handing-over party | Project BLX delivery team — represented by: Project Manager (PM, Project BLX), Solution Architect / Tech Lead |
| Receiving party | Blinx Platform Operations — represented by: Chief Technology Officer, Blinx Solutions Ltd |
| Clinical safety continuity | Clinical Safety Officer (DCB0129) — role continues unchanged beyond handover |
| Witness | Gareth Bartlett — Co-Founder & Chief Executive Officer, Blinx Solutions Ltd |

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; databases **RDS MySQL + PostgreSQL + Amazon Redshift**; branch model `development` → `pre-prod` → `uat` → `master`; infrastructure **AWS** (not Azure). All runbooks and operational procedures in this document should be adapted from Azure to AWS equivalents before operational use.

## 1. Handover scope

This document records the transfer of operational responsibility for PACO Platform 3.0 from the Project BLX delivery team to Blinx Platform Operations, covering the systems, accounts, documentation, operational knowledge, NHS assurance obligations, and post-handover support commitments.

> **One responsibility does not transfer.** The Clinical Safety Officer role under DCB0129 is a standing appointment, not a project role. It continues unchanged after handover, retains its release veto, and reports to the board rather than to Platform Operations. Nothing in this document alters that.

### 1.1. Systems handed over

| Item | Scale |
|---|---|
| Microservices | 20 services running in PROD |
| Web applications | 2 (staff web application, patient PWA) + the RocketBar desktop host |
| Databases | Azure Database for PostgreSQL Flexible Server 16 — 20 schemas, ~3.8 TB |
| Object storage | Azure Blob — 4 containers, ~52 TB (documents, attachments, immutable audit, backups) |
| Live practice tenants | 900 GP practices (612 EMIS Web, 288 TPP SystmOne) |
| Neighbourhood partner tenants | 118 (social care, local authority, community providers, VCFSE) |
| System tenants | 9 (1 ICB, 8 PCN groupings) |
| Staff users | 11,240 active accounts |
| Patient records | 8.14 million |
| Average volume | ~26,000 form submissions/day, ~48,000 clinical write intents/day, ~11,000 self-bookings/day |

### 1.2. System status at handover

| Metric | Value (last 30 days) | Target | Met? |
|---|---|---|:-:|
| Uptime, core NHS hours | 99.96% | ≥ 99.9% | ✅ |
| Uptime, out of hours | 99.82% | ≥ 99.5% | ✅ |
| P95 latency | 344 ms | ≤ 400 ms | ✅ |
| API error rate | 0.03% | ≤ 0.1% | ✅ |
| **IM1 clinical write success rate** | **99.89%** | **≥ 99.5%** | ✅ |
| **Clinical writes lost without alerting** | **0** | **0** | ✅ |
| **Days with an unexplained reconciliation gap** | **0 of 100** | **0** | ✅ |
| P1 incidents | 2 (resolved in 38 and 51 minutes) | — | — |
| P2 incidents | 9 | — | — |
| Support tickets | 34/day (down from 180/day in week 1) | — | — |
| Practice staff CSAT | 4.28 / 5.0 | ≥ 4.0 | ✅ |
| **Practices with ≥ 4 modules adopted** | **71.4%** | **≥ 70%** | ✅ |
| Latest monthly Azure cost | GBP 11,940 | ≤ GBP 12,500 | ✅ |

### 1.3. Business outcomes at handover (against Charter objectives)

| ID | Objective | Target | Actual | Met? |
|---|---|---|---|:-:|
| BG-01 | Practices live | 900 | 900 | ✅ |
| BG-02 | Time to provision a practice tenant | ≤ 2 working days | 1.3 days median | ✅ |
| BG-03 | Staff minutes saved per practice per week | ≥ 600 | 684 median | ✅ |
| BG-04 | Inbound call volume reduction | ≥ 25% | 28.6% median | ✅ |
| BG-05 | DNA rate reduction | ≥ 20% | 23.1% median; utilisation +5.4pp | ✅ |
| BG-06 | Practices using ≥ 4 modules weekly | ≥ 70% | 71.4% | ✅ |
| BG-07 | Neighbourhood partner organisations | ≥ 120 | 118 | 🟡 Just short — 6 more in onboarding |
| BG-08 | Annual tenant renewal rate | ≥ 92% | Not yet measurable (first renewals from Q4 2027) | — |

> BG-06 at 71.4% is the number to watch, not celebrate. It clears the target by 1.4 points, and roughly a quarter of the estate is still deployed-but-not-adopted. The adoption exception report (§10, action 1) is the mechanism for closing that, and it needs an owner in Platform Operations who treats it as a weekly commitment rather than a report that arrives.

---

## 2. Handover asset catalogue

### 2.1. Source code — GitHub organisation `blinx-solutions`

| Repository | Description | Commits | New maintainer |
|---|---|---|---|
| `paco-infra` | Terraform IaC, Helm charts, Argo CD manifests | 1,142 | Infrastructure Team |
| `paco-service-identity` | Staff & patient auth, roles, org membership, support elevation | 806 | Backend Team |
| `paco-service-tenancy` | Tenant provisioning, ODS lookup, configuration inheritance | 738 | Backend Team |
| `paco-service-frontdoor` | Digital Front Door, branding, capacity rules | 694 | Backend Team |
| `paco-service-consent` | Consent, preference, NDOO, Accessible Information Standard | 612 | Backend Team |
| `paco-service-forms` | Form definitions, builder, submissions, attachments | 1,088 | Backend Team |
| `paco-service-triage` | Classification, routing, **red-flag rule engine** | 574 | Backend Team |
| `paco-service-appointments` | Self-booking, reminders, waiting list, DNA metrics | 961 | Backend Team |
| `paco-service-navigation` | Care Navigation & Connect, service directory | 483 | Backend Team |
| `paco-service-consult` | Video consultation, web chat, WebRTC signalling | 702 | Backend Team |
| `paco-service-comms` | Campaigns, design studio, Quick Send, call & recall | 1,214 | Backend Team |
| `paco-service-clinical-integration` | **IM1 adapters (EMIS, TPP), GP Connect** | 1,467 | **Integration Team** |
| `paco-service-writeback` | **Write-intent queue, replay, reconciliation** | 918 | **Integration Team** |
| `paco-service-terminology` | SNOMED CT UK Edition, release management | 386 | Integration Team |
| `paco-service-analytics` | Dashboards, adoption telemetry, benefit reporting | 847 | Backend Team |
| `paco-service-cohort` | Cohort definition, population health, LTC recall | 726 | Backend Team |
| `paco-service-neighbourhood` | Multi-organisation workspace, sharing agreements | 658 | Backend Team |
| `paco-service-national` | NHS Login, PDS, NHS App, e-RS, MESH, NDOO | 592 | Integration Team |
| `paco-service-audit` | Immutable audit capture and retrieval | 341 | Backend Team |
| `paco-service-notification` | GOV.UK Notify, SMS, email dispatch | 428 | Backend Team |
| `paco-web-staff` | Staff application + RocketBar (React) | 1,738 | Frontend Team |
| `paco-web-patient` | Patient PWA (React, NHS Design System) | 926 | Frontend Team |
| `paco-shared-libs` | Shared libraries (.NET) | 394 | Backend Team |
| `paco-e2e-tests` | Automated test suite, always-on gates, chaos suite | 1,082 | QA Team |

**Access control**: Admin rights on all 24 repositories have been transferred to the `blinx-platform-admins` team on GitHub. The delivery team retains Write access until 31/07/2027 (end of hypercare), after which it is reduced to Read.

### 2.2. Documentation

| Type | Documents | Location |
|---|---|---|
| Project governance | Project Charter, Project Plan | Confluence — Space `BLX` |
| Analysis | BRD, SRS, User Stories, RTM | Confluence — Space `BLX` |
| Design | Architecture Design, API Design, ERD, Data Dictionary, 12 ADRs | Confluence + `paco-infra/docs` |
| Operations | **Runbooks (26 procedures)**, DR Plan, Backup Plan | Confluence — Space `BLX-OPS` |
| Testing | Test Plan, Test Cases (1,562), Test Summary | Xray + Confluence |
| **Clinical safety** | **Hazard Log, Clinical Safety Case Reports (R1, R2, R3), DCB0160 evidence packs** | **Confluence — Space `BLX-CLINICAL` (CSO-owned, restricted)** |
| **NHS assurance** | **DTAC evidence pack, DSPT submission, Cyber Essentials Plus certificate, DPIA, record of processing** | **Confluence — Space `BLX-ASSURANCE` (restricted)** |
| Deployment | Deployment Checklists, Release Notes | Confluence |
| User | 4 role-based guide sets, 14 videos, quick-reference cards, patient help pages | `https://blinxpaco.com/help` |
| API | OpenAPI 3.1 specification (auto-generated) | `https://api.blinxpaco.com/docs` |
| Security | Pentest reports, RBAC matrix, encryption policy, accessibility audit reports | Confluence — Space `BLX-SEC` (restricted) |

### 2.3. Accounts and access

| System | Account type | Handed over to | Notes |
|---|---|---|---|
| Azure tenant | Global Administrator | CTO + Head of Platform Operations | MFA mandatory, held by 2 people |
| Azure PROD subscription | Owner via Entra ID PIM | 3 people: Head of Platform Ops, 2 infra engineers | Just-in-time elevation only; no standing Owner |
| GitHub | Organisation owner | Team `blinx-platform-admins` (4 people) | |
| Jira / Confluence | Site admin | Head of Platform Ops + internal PM | |
| Argo CD | Admin | 2 infra engineers | |
| Grafana / Managed Prometheus | Admin | Infrastructure Team | |
| PagerDuty | Account admin | Head of Platform Operations | |
| **NHS Digital IM1 pairing** | **Supplier account (EMIS and TPP)** | **Integration Lead + Head of Platform Ops** | **See §10 action 2 — annual conformance re-attestation** |
| NHS Login / CIS2 / PDS | Integrating supplier credentials | Integration Team | Rotate per RB-018 |
| NHS App integration | Supplier account | Integration Team | |
| GOV.UK Notify | Service account | Platform Operations | |
| SMS gateway | Account, per-tenant billing configured | Finance + Platform Operations | Recharged to ICB at cost |
| SNOMED CT UK Edition | TRUD subscription | Integration Team | |
| ODS directory | API access | Integration Team | |
| Azure Key Vault Managed HSM | Administrator | Head of Platform Ops + CTO | Quorum of 2 required for key operations |

> **Completed**: all passwords, API keys and certificates created by the delivery team were rotated on 29/05/2027. No delivery-team member retains any PROD credential. Verified by the Head of Platform Operations against the access register.

### 2.4. Contracts and licences

| Item | Vendor | Expiry | Cost/year | Renewal owner |
|---|---|---|---|---|
| Microsoft Azure | Microsoft | Monthly | ~GBP 143,000 | Head of Platform Ops |
| Atlassian (Jira, Confluence) | Atlassian | 15/08/2027 | GBP 14,200 | Head of Platform Ops |
| GitHub Enterprise Cloud | GitHub | 01/09/2027 | GBP 9,800 | Head of Platform Ops |
| Xray for Jira | Xblend | 15/08/2027 | GBP 3,400 | QA Team |
| PagerDuty | PagerDuty | 01/09/2027 | GBP 4,900 | Infrastructure Team |
| Figma | Figma | 01/10/2027 | GBP 2,100 | Frontend Team |
| **Cyber Essentials Plus certification** | **Certification body** | **14/09/2027** | **~GBP 2,800** | **Head of Platform Ops** |
| **DSP Toolkit submission** | **NHS England (no fee)** | **30/06/2027 annual deadline** | **—** | **DPO** |
| **ISO/IEC 27001:2022 surveillance audit** | Certification body | 22/10/2027 | ~GBP 8,500 | Head of Platform Ops |
| **ISO 9001:2015 surveillance audit** | Certification body | 22/10/2027 | ~GBP 4,200 | Head of Platform Ops |
| **Clinical Safety Officer engagement** | Contracted clinician | Rolling, 0.4 FTE | ~GBP 34,000 | CEO (board-level appointment) |
| CHECK-scheme penetration test | CHECK-approved supplier | Annual, next 03/2028 | ~GBP 18,000 | Head of Platform Ops |
| Accessibility audit | Accessibility partner | Annual, next 05/2028 | ~GBP 6,400 | Product Lead |
| SNOMED CT UK Edition (TRUD) | NHS England (no fee) | Annual registration | — | Integration Team |

> ⚠️ **Attention required, in order of urgency:**
> 1. **The DSP Toolkit annual submission is due 30/06/2027 — 30 days after handover.** A lapsed DSPT means every ICB contract is out of compliance, and practices may be instructed to stop using the platform. This is the single most time-critical item in this document.
> 2. **Cyber Essentials Plus expires 14/09/2027.** It is a DTAC prerequisite. Certification takes 4–6 weeks; start by 31/07/2027.
> 3. **The Clinical Safety Officer engagement is a rolling contract with no fixed end.** If it lapses, DCB0129 compliance lapses with it, and no release can be signed off. There is no workaround and no acceptable gap.

---

## 3. Post-handover operating structure

### 3.1. Operations team organisation

| Role | Headcount | Primary responsibility |
|---|---|---|
| Head of Platform Operations | 1 | Overall accountability, approval of major changes |
| Infrastructure / DevOps Engineer | 2 | Azure, AKS, CI/CD, monitoring, backup |
| Backend Engineer (.NET) | 3 | Maintenance and development of services |
| **Integration Engineer** | **2** | **IM1, GP Connect, national services, write-back queue, reconciliation** |
| Frontend Engineer | 2 | Staff application, patient PWA, RocketBar |
| QA | 2 | Regression testing, always-on gates, change testing |
| BA / Product | 2 | Requirements intake, specification, practice liaison |
| Implementation / Adoption | 3 | Tenant onboarding, adoption support, exception-report follow-up |
| User Support (Helpdesk) | 4 | Level-1 ticket intake and handling |
| **Clinical Safety Officer** | **0.4** | **Hazard Log, release sign-off — reports to the board, not to Platform Ops** |
| **Total** | **21.4** | |

> **Two roles are deliberately staffed above what the ticket volume alone would justify.** The second Integration Engineer exists because the IM1 boundary is where the platform's clinical risk concentrates and where a single point of knowledge would be dangerous. The three Implementation/Adoption staff exist because the project's central lesson is that deployment and adoption are different things, and the second one needs people, not dashboards.

### 3.2. On-call schedule

| Shift | Hours | Headcount | Notes |
|---|---|---|---|
| Core NHS hours | 08:00 – 18:30, Mon–Fri | Whole team | The estate's peak is 08:00–09:00 Monday |
| Evening | 18:30 – 22:00 daily | 1 primary + 1 backup engineer | Weekly rotation |
| Overnight | 22:00 – 08:00 | 1 primary engineer (P1 only) | Rotation |
| Weekend | 08:00 – 20:00 | 1 primary + 1 backup engineer | Rotation |
| **Clinical Safety Officer** | **24/7 for any clinical-impact incident** | **1** | **Separate escalation path; not part of the engineering rotation** |

**Tooling**: PagerDuty — schedules `BLX-Primary`, `BLX-Secondary` and `BLX-Clinical`. If the primary does not respond within 10 minutes the alert escalates to the backup; after a further 10 minutes to the Head of Platform Operations. **Any alert tagged `clinical-impact` pages the CSO in parallel, not sequentially.**

### 3.3. Service Level Agreement (SLA)

| Level | Definition | Response time | Resolution time | Notification |
|---|---|---|---|---|
| **P1** | Platform down, patient-safety impact, clinical write lost, or data breach | 15 minutes (24/7) | 4 hours | PagerDuty phone call |
| **P2** | Major function broken but a workaround exists | 1 hour (operating hours) | 1 business day | Teams + email |
| **P3** | Minor function broken | 4 hours | 5 business days | Ticket |
| **P4** | Questions, improvement requests | 1 business day | Per release plan | Ticket |

**Any incident with a possible clinical impact is a P1 regardless of how many users it affects.** One patient is enough.

---

## 4. Operations runbooks — catalogue of 26 procedures

| ID | Procedure | Frequency | Duration |
|---|---|---|---|
| **Daily operations** | | | |
| RB-001 | Morning system health check | Daily 07:00 | 15 min |
| RB-002 | **Review the daily clinical write reconciliation report** | **Daily 08:00** | **15 min** |
| RB-003 | Process dead-letter queues (Service Bus, Event Hubs) | Daily | 10 min |
| RB-004 | Verify nightly jobs (backup, reconciliation, cohort refresh, telemetry rollup) | Daily 08:15 | 10 min |
| RB-005 | Review and clear the alert backlog | Daily | 15 min |
| **Periodic operations** | | | |
| RB-006 | **Adoption exception report review and practice follow-up** | **Weekly** | **1 hour** |
| RB-007 | Storage capacity check and forecast | Weekly | 20 min |
| RB-008 | Azure cost review and optimisation | Weekly | 30 min |
| RB-009 | Security log and Sentinel incident review | Weekly | 45 min |
| RB-010 | Support-elevation audit — every Blinx access to a tenant, with reason | Weekly | 20 min |
| RB-011 | User access review | Monthly | 2 hours |
| RB-012 | Security patching of base images | Monthly | 4 hours |
| RB-013 | **SNOMED CT release promotion with impact assessment** | **Per release (~2×/year)** | **4 hours** |
| RB-014 | Backup restore drill | Quarterly | 4 hours |
| RB-015 | **Disaster recovery drill, including a non-empty write-intent queue** | **Twice/year** | **8 hours** |
| RB-016 | DSP Toolkit and DTAC evidence refresh | Annual | 3 days |
| **Incident handling** | | | |
| RB-017 | **Clinical write failure or reconciliation gap** | As needed | — |
| RB-018 | Clinical system (EMIS/TPP) interface outage | As needed | — |
| RB-019 | National service outage (NHS Login, PDS, NDOO, NHS App) | As needed | — |
| RB-020 | PostgreSQL unresponsive | As needed | — |
| RB-021 | Pod CrashLoopBackOff | As needed | — |
| RB-022 | **Suspected patient-data breach or cross-tenant exposure (UK GDPR)** | As needed | — |
| RB-023 | DDoS attack | As needed | — |
| **System changes** | | | |
| RB-024 | New version deployment (incl. CSO release sign-off) | Per release | 2 hours |
| RB-025 | Rollback procedure (whole release and per tenant) | As needed | 2 hours / 6 min |
| RB-026 | Onboard a new practice or partner tenant | As needed | 2 working days |

---

## 5. Critical operations procedures (excerpts)

### 5.1. RB-001 — Morning system health check

Performed at 07:00 daily, **before practices open**.

| # | Check | How | Normal threshold |
|---|---|---|---|
| 1 | Pod status | Grafana "PACO Cluster Overview" | All `Running`, 0 restarts in 12 hours |
| 2 | PostgreSQL | "Database Health" | CPU < 50%, connections < 60%, replication lag < 1s |
| 3 | **Write-intent queue depth** | **"Clinical Integration"** | **< 500 and falling** |
| 4 | **Write-intent dead-letter count** | **"Clinical Integration"** | **= 0** |
| 5 | **IM1 write success rate, last 24h** | **"Clinical Integration"** | **≥ 99.5%, all tenants** |
| 6 | Event Hubs consumer lag | "Event Streaming" | All groups lag < 1,000 |
| 7 | Redis | "Cache" | Hit rate > 85%, memory < 70% |
| 8 | Nightly jobs | CronJob status | All `Completed` |
| 9 | Backup | Azure Backup | Last night's backup succeeded |
| 10 | External services | "External Integrations" | EMIS, TPP, NHS Login, PDS, NDOO, SNOMED, Notify, SMS all `UP` |
| 11 | Red-flag rule engine | "Clinical Safety" | `Healthy`, last evaluation < 5 min ago |
| 12 | Expiring certificates | "Certificates" | Nothing expiring within 30 days |

**If an anomaly is found**: handle it per the corresponding runbook. Anything touching items 3, 4, 5 or 11 is a clinical-impact concern — raise it to the CSO the same morning, not at the next review.

---

### 5.2. RB-002 — Review the daily clinical write reconciliation report

**This is the most important recurring procedure in this document.** It is the control that would have caught defect BLX-B0091 on day one had it existed in its current form.

| Step | Action |
|---|---|
| 1 | Open the reconciliation report for the previous 24 hours (generated at 02:00, `Europe/London`) |
| 2 | Check `intentsChecked` against expected volume. A sharp drop can mean the platform is not receiving work, which is as serious as a failure |
| 3 | Check `unacknowledged`. **Expected value is 0.** Any non-zero value has an auto-created ticket — confirm it exists and is owned |
| 4 | For each gap: identify the tenant, the patient action and the state. `FAILED` means alerted and replayable; `QUARANTINED` means the patient left the practice and needs a staff decision |
| 5 | **Check the read-back sample result.** The job reads back 2% of written entries from the clinical system. Anything less than 100% confirmed is a P1 — it means an acknowledgement did not correspond to a real record entry |
| 6 | Replay `FAILED` intents where the underlying cause is resolved. Replay is idempotent and safe |
| 7 | Escalate `QUARANTINED` intents to the practice via their implementation contact |
| 8 | Record the review, even when everything is clean. The unbroken run of clean days is itself the evidence |
| 9 | If a gap recurs for the same tenant on 3 consecutive days, raise it as a defect, not an operational task |

> **Do not treat a clean report as a reason to skip the review.** As of handover the platform has run 100 consecutive days without an unexplained gap. That record exists because someone looks every morning.

---

### 5.3. RB-017 — Clinical write failure or reconciliation gap

**Symptoms**: PagerDuty alert "IM1 write success rate below threshold", dead-letter count above zero, or a non-zero reconciliation gap.

| Step | Action |
|---|---|
| 1 | **Determine whether this is a PACO-side or clinical-system-side failure.** Check the adapter logs and attempt a direct call from outside the platform |
| 2 | If clinical-system-side: confirm PACO has degraded correctly — intents queuing, practices seeing the degraded state in their integration health panel. **Confirm staff are not being told writes succeeded** |
| 3 | Notify affected practices via their implementation contacts. State plainly which patient actions have not yet reached the record |
| 4 | Contact the clinical system supplier's technical contact (Confluence `BLX-OPS/contacts`) |
| 5 | Monitor the queue depth. If it approaches capacity, escalate — a full queue is the point at which the guarantee is at risk |
| 6 | **If any intent has been marked `ACKNOWLEDGED` without a clinical-system record reference, treat it as a P1 defect immediately.** This is the BLX-B0091 signature and it must never recur |
| 7 | When the interface recovers, monitor the backlog drain. Verify **zero duplicates** by sampling affected patients |
| 8 | Run an out-of-cycle reconciliation with read-back once the backlog is clear |
| 9 | Notify the CSO of the incident, the number of affected patient actions, and the delay before each reached the record |
| 10 | Write an incident record. If any clinical action was delayed by more than 4 hours, the CSO assesses whether a Hazard Log entry is required |

> **Key point:** degraded mode is designed and proven — patients can still submit and staff can still work while the clinical system is unreachable. What must never happen is a write disappearing or a staff member believing a write succeeded when it did not. That is design principle AP-02, and it is the platform's central safety claim.

---

### 5.4. RB-022 — Suspected patient-data breach or cross-tenant exposure

**This is the most serious procedure. Every step must be fully documented.**

| Step | Action | Owner | Deadline |
|---|---|---|---|
| 1 | Record the time and source of detection | Discoverer | Immediately |
| 2 | Notify the Head of Platform Operations, the CTO and the DPO — **do not discuss on general channels** | Discoverer | 15 minutes |
| 3 | Form an incident response team: CTO, Head of Platform Ops, DPO, CSO, PM | CTO | 1 hour |
| 4 | **Do not delete any logs.** Preserve all evidence: audit records, activity logs, Sentinel incidents | Infrastructure Team | Immediately |
| 5 | Determine scope: what data, how many patients, which organisations, by what path | Infrastructure Team | 4 hours |
| 6 | Contain: revoke affected credentials, block source IPs, suspend affected accounts, revoke any active support elevations | Infrastructure Team | As soon as identified |
| 7 | **If cross-tenant exposure is confirmed, suspend the affected code path rather than the affected tenant.** The tenant did nothing wrong | CTO | Immediately |
| 8 | Assess under UK GDPR whether this is a reportable personal data breach | DPO | 24 hours |
| 9 | If reportable: notify the **ICO within 72 hours** of becoming aware | DPO + CTO | 72 hours |
| 10 | Notify affected data controllers — **each practice is a controller and must be told**, along with the ICB | DPO + PM | Without undue delay |
| 11 | Notify affected patients where required | DPO, via the practices | Per legal advice |
| 12 | Report to NHS England via the DSP Toolkit incident reporting tool | DPO | Per DSPT requirements |
| 13 | Root-cause analysis and remediation | Technical team | Per severity |
| 14 | Full report to the board | CTO | 7 days |
| 15 | Review and improve controls; update the DPIA | Whole team | 30 days |

**Note on step 10:** in this platform the practices are the data controllers and Blinx is the processor. Breach notification obligations flow through them. Do not treat a practice as a stakeholder to be managed — they carry the legal duty, and they need the facts quickly and completely.

**Emergency contacts** stored in Confluence `BLX-SEC/incident-contacts` (restricted).

---

### 5.5. RB-015 — Disaster recovery drill

Performed twice a year; next scheduled: **September 2027**.

| Step | Action | Target time |
|---|---|---|
| 1 | Give 2 weeks' notice; choose a low-impact window (Sunday 22:00) | — |
| 2 | **Deliberately queue at least 3,000 write intents before starting.** A DR drill with an empty queue proves nothing about the guarantee that matters | 20 min |
| 3 | Confirm PostgreSQL geo-replication to UK West is healthy | 10 min |
| 4 | Confirm Service Bus geo-DR alias is healthy and replicating | 5 min |
| 5 | Trigger failover to UK West | 5 min |
| 6 | `terraform apply` to scale the UK West AKS cluster to full size | 15 min |
| 7 | Argo CD syncs all applications | 10 min |
| 8 | Redirect Front Door to the DR region | 5 min |
| 9 | **Count the write-intent queue in UK West — must match step 2 exactly** | 5 min |
| 10 | Resume processing; confirm all intents acknowledge with **zero duplicates** | 20 min |
| 11 | Run the 48-item smoke test | 25 min |
| 12 | Measure actual RTO and record it | — |
| 13 | Check RPO by comparing the last transaction | 10 min |
| 14 | Fail back to UK South | 45 min |
| 15 | Run an out-of-cycle reconciliation with read-back | 20 min |
| 16 | Write the drill report against RTO ≤ 4 hours, RPO ≤ 15 minutes, **and zero write-intent loss** | — |

**Most recent drill (27/04/2027)**: RTO **38 minutes**, RPO **< 1 minute**, **0 intents lost, 0 duplicates** with 4,300 queued. Met all three requirements with margin.

---

## 6. Knowledge handover — things you need to know

### 6.1. Sensitive points in the system

| # | Point to note | Why it matters |
|---|---|---|
| 1 | **A write intent is only acknowledged when the clinical system returns a record reference.** An HTTP 2xx alone is not an acknowledgement | This exact assumption caused BLX-B0091. Any change to the adapter's success predicate must be reviewed by the CSO |
| 2 | **Never confirm anything to a patient that a downstream system has not confirmed** | API principle API-11, enforced as an architecture-conformance rule. It exists because of BLX-B0104 |
| 3 | **Consent is evaluated at the moment of action, never at the moment of scheduling** | BLX-B0118. Any caching added to the consent path must exclude the dispatch decision |
| 4 | **PostgreSQL CPU has only ~8% headroom** at simulated peak | Monitor closely; when it regularly exceeds 75%, scale up (~10-minute operation). `writeback-service` is the first candidate for its own cluster |
| 5 | **Never edit data directly in the PROD database** | The system is event-driven and RLS-scoped; direct edits leave services inconsistent and bypass audit. Always use the API |
| 6 | **Row-level security must be enabled on every tenant-scoped table** | A new table without an RLS policy is a data-exposure defect, not a config oversight. Checked in the deployment checklist and should be a migration-review item |
| 7 | **Audit records cannot be deleted** (immutable Blob, time-based retention) | Not even by a global administrator during the retention period. This is by design |
| 8 | **Degraded mode must always work** | When changing any external integration, re-test the failure scenarios. A patient must always be able to ask for help |
| 9 | **CronJobs must always set `timeZone: Europe/London`** | BLX-B0136. BST/GMT transitions shift UTC schedules by an hour twice a year. Now in the manifest review checklist and the regression suite |
| 10 | **Triage must remain non-autonomous** | Introducing any learned or inferred clinical decision changes the MHRA classification and would require UKCA conformity assessment. There is a build gate; do not disable it |
| 11 | **A red-flag rule change requires clinical approval and a Hazard Log entry** | Nationally mandated rules are locked and cannot be removed locally. The regression suite runs every rule on every build |
| 12 | **Blinx support access to a tenant is always visible to that practice** | Do not build any bypass, "read-only peek" or diagnostic backdoor. Trust in the platform depends on this being absolute |
| 13 | **Production patient data never leaves production** | There is no anonymisation pipeline because there is no copy. Any request to "just take a snapshot for debugging" must be refused |
| 14 | **The DSP Toolkit and Cyber Essentials Plus are contract prerequisites, not paperwork** | If either lapses, ICB contracts are out of compliance and practices may be instructed to stop using the platform |

### 6.2. Known technical debt

| # | Item | Severity | Recommended action |
|---|---|---|---|
| TD-01 | All 20 schemas share one PostgreSQL cluster | Medium | Split `writeback-service` to its own cluster when it exceeds ~3,000 TPS. It is the fastest-growing workload; expect this within 12 months |
| TD-02 | `paco-service-comms` has 3 classes over 700 lines with high complexity, largely from the consent evaluation path | Medium | Refactor in Q4/2027. **Do not refactor the consent evaluation without the CSO in the review** — the ordering is safety-relevant |
| TD-03 | TPP SystmOne adapter has measurably higher latency than the EMIS adapter (780 ms vs 540 ms context switch) | Medium | Root cause not fully established at handover. Tracked as RR-02. Profile properly rather than accepting it as inherent |
| TD-04 | Automated test coverage for M09 (Long-Term Condition) is 70%, the lowest of the clinical modules | Medium | Raise to ≥ 80% before any significant change to recall logic |
| TD-05 | The chaos suite runs manually, not in CI | Medium | Automate at least the pod-kill and queue-durability cases into a weekly scheduled run. The guarantee is only proven as often as it is tested |
| TD-06 | Adoption telemetry hot retention in Data Explorer is the fastest-growing cost line | Low | Review retention quarterly; 24 months hot is generous for the actual reporting need |
| TD-07 | Neighbourhood partner onboarding still requires implementation-team involvement for the sharing agreement setup | Low | Extend M11 self-service to partner tenants |
| TD-08 | GP Connect fallback is implemented but lightly exercised in production, since IM1 covers almost all cases | Low | Include it in the quarterly integration test cycle so it is known to work when it is needed |

### 6.3. Lessons from the delivery

**What to keep doing**
1. **Test guarantees by breaking them.** The chaos and failover suite is why "zero clinical writes lost" is a measured fact and not an intention. TD-05 exists because this must not decay.
2. **Reconcile against the authoritative system, not against your own records.** A system that checks its bookkeeping against its bookkeeping always balances.
3. **Involve practices in real workflow from early on.** BLX-B0107 — a wrong-patient risk from shared front-desk accounts — was found by a practice manager, not by any test case.
4. **Keep the CSO independent, with a real veto.** It was never used against the delivery team's wishes, which is the point: knowing it exists changed what was proposed.
5. **Run both clinical systems on every clinical test case.** The behavioural differences were significant enough that a single-system pass would have been misleading.
6. **Measure adoption separately from deployment.** The whole project exists because the previous platform could not.

**What to avoid**
1. **Acceptance criteria that say a check happens without saying when.** 21.7% of defects came from ambiguous requirements, and the dominant pattern was unstated timing.
2. **Trusting third-party documentation over third-party behaviour.** The most serious defect in the project came from an undocumented response code.
3. **Applying generic optimisations to security-relevant paths.** Authorisation caching quietly weakened the support-elevation time bound — found by pentest, not by review.
4. **Leaving chaos and DR testing until late.** In R1 the write-back suite ran late enough that reconciliation found the defect it was designed to find.
5. **Waiting for third-party sandbox access.** The TPP sandbox arrived late and TD-03 is plausibly a consequence.

---

## 7. Knowledge-transfer programme completed

| Topic | Format | Duration | Participants | Date | Status |
|---|---|---|---|---|---|
| System architecture overview | Workshop | 4 hours | All technical staff (16) | 12/04/2027 | ✅ |
| Azure landing zone & Terraform | Hands-on | 8 hours | Infrastructure Team (2) | 14–15/04/2027 | ✅ |
| AKS & Argo CD | Hands-on | 8 hours | Infrastructure Team (2) | 19–20/04/2027 | ✅ |
| CI/CD with GitHub Actions, incl. the always-on gates | Hands-on | 4 hours | All technical staff (12) | 21/04/2027 | ✅ |
| Multi-tenancy and row-level security | Workshop | 4 hours | Backend Team (3) + QA (2) | 22/04/2027 | ✅ |
| **IM1 integration and the write-back guarantee** | **Code walkthrough + failure injection** | **16 hours** | **Integration Team (2) + Backend (3)** | **26–28/04/2027** | ✅ |
| Access & triage modules deep-dive (M01–M04) | Code walkthrough | 12 hours | Backend Team (3) | 29–30/04, 03/05/2027 | ✅ |
| Comms, analytics & neighbourhood deep-dive (M06, M08, M10) | Code walkthrough | 10 hours | Backend Team (3) | 04–05/05/2027 | ✅ |
| National services: NHS Login, PDS, NHS App, NDOO, e-RS, MESH | Hands-on | 8 hours | Integration Team (2) | 06–07/05/2027 | ✅ |
| SNOMED CT terminology management and release promotion | Hands-on | 4 hours | Integration Team (2) | 10/05/2027 | ✅ |
| Frontend, NHS Design System and accessibility | Code walkthrough | 8 hours | Frontend Team (2) + QA (1) | 11–12/05/2027 | ✅ |
| Monitoring, alerting & incident response | Hands-on + incident simulation | 8 hours | All technical staff (12) | 13–14/05/2027 | ✅ |
| **Clinical safety: DCB0129, Hazard Log, release sign-off** | **Workshop led by the CSO** | **4 hours** | **Whole team (21) + Product** | **17/05/2027** | ✅ |
| NHS assurance: DTAC, DSPT, DCB0160 evidence | Workshop | 4 hours | Ops, DPO, Product (8) | 18/05/2027 | ✅ |
| Security & data protection (UK GDPR, Caldicott) | Workshop | 4 hours | Whole team (21) | 19/05/2027 | ✅ |
| Backup, restore & DR, with a live drill | Hands-on + drill | 8 hours | Infrastructure Team (2) | 20–21/05/2027 | ✅ |
| Operations procedures (26 runbooks) | Walk through each runbook | 10 hours | All technical staff (12) | 24–26/05/2027 | ✅ |
| Tenant onboarding and adoption support | Training | 8 hours | Implementation Team (3) | 26–27/05/2027 | ✅ |
| Level-1 user support | Training | 8 hours | Helpdesk (4) | 27–28/05/2027 | ✅ |
| **Total** | | **140 hours** | | | |

### 7.1. Readiness assessment

The internal team has operated the platform under the delivery team's supervision since **26/04/2027** (reverse-shadow phase — internal team leads, delivery team observes).

| Activity | Times performed by internal team | Result |
|---|---|---|
| Deploy a new version to PROD | 5 | 5/5 successful |
| Handle a P1 incident | 2 | Resolved in 38 and 51 minutes, SLA met |
| Handle P2 incidents | 9 | SLA met 9/9 |
| **Review the daily reconciliation report** | **35 consecutive days** | **Performed in full; 2 gaps correctly identified and resolved** |
| Onboard a new practice tenant | 22 | Median 1.2 working days |
| Adoption exception follow-up | 6 weekly cycles | 14 practices moved from deployed to adopted |
| Morning health check | 35 consecutive days | Performed in full |
| DR drill | 1 | RTO 38 min, 0 intents lost |
| Process dead-letter queues | 8 | Per process |
| **SNOMED CT release promotion** | **1** | **Impact assessed, 2 forms remapped before promotion** |

**Conclusion**: the internal team is sufficiently capable of operating independently.

---

## 8. Post-handover support commitments

| Phase | Period | Support content | Format |
|---|---|---|---|
| **Hypercare** | 01/06 – 31/07/2027 | Full delivery-team support | 4.4 FTE, 30-minute response during business hours |
| **Warranty** | 01/08/2027 – 31/01/2028 | Bug fixes within handover scope, free of charge | P1 response in 2 hours, P2 within 1 business day |
| **On-demand support** | From 01/02/2028 | Advisory, new feature development | Under a separate service contract |

### 8.1. Warranty scope

**Covered**
- Defects that prevent a function working as specified in the SRS
- **Any defect that could cause a clinical write to be lost, delayed beyond SLA, or applied to the wrong patient — without time limit within the warranty period, and treated as P1**
- Security defects in source code written by the delivery team
- Performance defects preventing the SLA at the committed scale
- Data defects arising from the v2 → v3 migration

**Not covered**
- Requests for new features or business changes
- Defects caused by the internal team's code changes after handover
- Defects caused by third-party systems (EMIS, TPP, NHS national services, SMS gateway)
- Defects caused by misconfiguration after handover
- Incidents caused by exceeding the committed scale (> 1,200 tenants, > 10,000 concurrent sessions)
- Changes required by legislation, NHS standards or clinical guidance issued after the handover date — **including changes to DTAC, DSPT, DCB0129 or SNOMED CT**

### 8.2. Post-handover points of contact

| Role | Person | Contact | Hours |
|---|---|---|---|
| Primary contact | Project Manager (PM, Project BLX) | `pm.blx@blinxhealthcare.com` | Business hours |
| Technical — Architecture | Solution Architect / Tech Lead | `architect.blx@blinxhealthcare.com` | Business hours |
| Technical — Infrastructure | DevOps / Cloud Lead | `devops.blx@blinxhealthcare.com` | Business hours + on-call during hypercare |
| **Technical — Clinical integration** | **Integration Lead** | `integration.blx@blinxhealthcare.com` | **Business hours + on-call during hypercare** |
| Business | Business Analyst | `ba.blx@blinxhealthcare.com` | Business hours |
| **Clinical safety** | **Clinical Safety Officer** | `clinicalsafety@blinxhealthcare.com` | **24/7 — role continues beyond handover** |
| General channel | Teams `BLX Handover Support` | — | Business hours |

---

## 9. Handover checklist

| # | Item | Handing-over ✓ | Receiving ✓ |
|---|---|:-:|:-:|
| 9.1 | All source code admin rights transferred | ☐ | ☐ |
| 9.2 | All documentation completed and handed over | ☐ | ☐ |
| 9.3 | 26 operations runbooks handed over and walked through | ☐ | ☐ |
| 9.4 | All admin accounts transferred | ☐ | ☐ |
| 9.5 | Passwords, API keys and certificates created by the delivery team rotated | ☐ | ☐ |
| 9.6 | No delivery-team member retains PROD credentials | ☐ | ☐ |
| 9.7 | **NHS Digital IM1 pairing accounts transferred, with the re-attestation cycle explained** | ☐ | ☐ |
| 9.8 | Contract and licence list with renewal dates handed over | ☐ | ☐ |
| 9.9 | 140 hours of knowledge transfer completed | ☐ | ☐ |
| 9.10 | Internal team operated 35 days under supervision, meeting requirements | ☐ | ☐ |
| 9.11 | On-call schedule set up in PagerDuty, including the clinical escalation path | ☐ | ☐ |
| 9.12 | Disaster recovery drill performed successfully with a non-empty queue | ☐ | ☐ |
| 9.13 | Backup restore drill performed successfully | ☐ | ☐ |
| 9.14 | **Hazard Log and Clinical Safety Case Reports handed to the continuing CSO** | ☐ | ☐ |
| 9.15 | **DTAC, DSPT and DCB0160 evidence packs handed over, with next-submission dates** | ☐ | ☐ |
| 9.16 | Technical-debt list handed over and remediation plan agreed | ☐ | ☐ |
| 9.17 | Open-defect list and remediation plan handed over | ☐ | ☐ |
| 9.18 | Pentest and accessibility audit reports handed over, with the recurring schedule | ☐ | ☐ |
| 9.19 | Post-handover change-management process agreed, **including CSO sign-off on every release** | ☐ | ☐ |
| 9.20 | Hypercare and warranty support commitments signed | ☐ | ☐ |
| 9.21 | Project acceptance record signed | ☐ | ☐ |

---

## 10. Immediate actions for the receiving party

| # | Action | Deadline | Owner |
|---|---|---|---|
| 1 | **Submit the annual DSP Toolkit self-assessment** — the most time-critical item in this handover | **30/06/2027** | DPO |
| 2 | Confirm the NHS Digital IM1 pairing re-attestation cycle and calendar the next date | 30/06/2027 | Integration Lead |
| 3 | Begin Cyber Essentials Plus recertification (expires 14/09/2027; takes 4–6 weeks) | 31/07/2027 | Head of Platform Ops |
| 4 | **Assign a named owner for the weekly adoption exception report (RB-006)** and hold them to it — 28.6% of the estate is deployed but not adopted | 07/06/2027 | Head of Implementation |
| 5 | Onboard the remaining 6 neighbourhood partner organisations to reach the BG-07 target of 120 | 31/07/2027 | Implementation Team |
| 6 | **Automate the chaos suite's pod-kill and queue-durability cases into a weekly scheduled run** (TD-05) | 31/08/2027 | QA + Infrastructure |
| 7 | Profile and resolve the TPP adapter latency gap (TD-03, RR-02) rather than accepting it | 30/09/2027 | Integration Team |
| 8 | Schedule the next DR drill, with at least 3,000 queued intents | September 2027 | Infrastructure Team |
| 9 | Schedule the next CHECK-scheme penetration test and accessibility audit | March 2028 / May 2028 | Head of Platform Ops |
| 10 | Perform the first user access review and support-elevation audit | 30/06/2027 | Infrastructure Team |
| 11 | Plan the PostgreSQL scale-up path; `writeback-service` cluster separation when it exceeds ~3,000 TPS | Continuous | Infrastructure Team |
| 12 | Confirm the Clinical Safety Officer engagement continues without a gap | **Immediately** | CEO |
| 13 | Fix the committed open defects per the agreed schedule | Per defect schedule | Development Team |

---

## 11. Handover minutes

Today, ______ ______ 2027, at the registered office of Blinx Solutions Ltd, Warrington, we the undersigned:

**HANDING-OVER PARTY — Project BLX delivery team**
- Project Manager (PM, Project BLX)
- Solution Architect / Tech Lead

**RECEIVING PARTY — Blinx Platform Operations**
- Chief Technology Officer, Blinx Solutions Ltd

**CLINICAL SAFETY CONTINUITY**
- Clinical Safety Officer (DCB0129) — confirming that the Hazard Log and Clinical Safety Case Reports have been received and that the appointment continues without interruption

**WITNESS**
- Gareth Bartlett — Co-Founder & Chief Executive Officer, Blinx Solutions Ltd

jointly confirm that the handover of PACO Platform 3.0 has been completed in accordance with the scope and conditions set out in this document. The receiving party confirms it has received the systems, documentation, accounts and NHS assurance evidence in full, and has been fully trained to operate independently.

As of the date of signing, responsibility for operating the platform rests with Blinx Platform Operations. The delivery team continues to provide support per the commitments in Section 8. The Clinical Safety Officer's appointment, obligations and release veto under DCB0129 continue unchanged and are unaffected by this handover.

These minutes are made in four (04) counterparts of equal validity: one held by each party, one filed with the company secretary, and one kept in the project records.

| Handing-over party | Receiving party |
|---|---|
| **Project Manager** | **Chief Technology Officer** |
| | |
| ________________________ | ________________________ |
| PM, Project BLX | Chief Technology Officer |
| | |
| **Solution Architect / Tech Lead** | **Clinical Safety Officer (DCB0129)** |
| | |
| ________________________ | ________________________ |
| Tech Lead, Project BLX | Appointed CSO |
| | |
| | **Witness — Chief Executive Officer** |
| | |
| | ________________________ |
| | Gareth Bartlett |
