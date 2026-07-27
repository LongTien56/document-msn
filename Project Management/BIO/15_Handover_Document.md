# HANDOVER DOCUMENT — PROJECT BIO (FEV3R PLATFORM 2.0)

| Item | Detail |
|---|---|
| Document ID | BIO-HO-001 |
| Version | v1.0 |
| Handover date | 30/04/2027 |
| Handing-over party | Project BIO delivery team — represented by: Project Manager (PM, Project BIO), Solution Architect / Tech Lead |
| Receiving party | Bio Inteltech Platform Operations — represented by: Thomas Askew (Chief Technology Officer) |
| Witness | Adlan Hercus — Chief Executive Officer, Bio Inteltech Sdn. Bhd. |

---

## 1. Handover scope

This document records the transfer of operational responsibility for the FEV3R Platform 2.0 from the Project BIO delivery team to the Bio Inteltech Platform Operations organization, covering the systems, accounts, documentation, operational knowledge, and post-handover support commitments.

### 1.1. Systems handed over

| Item | Scale |
|---|---|
| Microservices | 20 services running in PROD |
| Web applications | 2 (Provider & Admin Portal, Patient Web Portal) |
| Mobile applications | 2 (iOS, Android — Flutter) |
| Databases | Aurora PostgreSQL 16 — 11 schemas, ~4.2 TB |
| Object storage | S3 — 5 buckets, ~47 TB (mainly consultation media recordings and uploaded health documents) |
| Live corporate accounts | 14 corporate / employer accounts |
| Internal users | 2,847 active accounts (doctors, clinical operations, support agents, corporate HR admins) |
| Patient users | 213,556 registered app accounts |
| Average volume | ~2,400 consultations/day, ~14,000 transactions/day |

### 1.2. System status at handover

| Metric | Value (last 30 days) | Target | Met? |
|---|---|---|:-:|
| Uptime | 99.96% | ≥ 99.9% | ✅ |
| P95 latency | 388 ms | ≤ 500 ms | ✅ |
| API error rate | 0.03% | ≤ 0.1% | ✅ |
| P1 incidents | 1 (resolved in 47 minutes) | — | — |
| P2 incidents | 6 | — | — |
| Average support tickets | 18/day (down from 94/day in the first week) | — | — |
| User satisfaction (CSAT) | 4.31/5.0 | ≥ 4.0 | ✅ |
| Latest monthly AWS cost | USD 11,842 | ≤ USD 12,500 | ✅ |

---

## 2. Handover asset catalogue

### 2.1. Source code — Bitbucket workspace `bio-inteltech`

| Repository | Description | Commits | New maintainer |
|---|---|---|---|
| `bio-infra` | Terraform IaC, Helm charts, ArgoCD manifests | 1,284 | Infrastructure Team |
| `bio-service-identity` | Authentication & authorization (Keycloak / OIDC) | 892 | Internal Backend Team |
| `bio-service-onboarding` | Patient onboarding & identity, eKYC, family accounts, consent | 1,147 | Internal Backend Team |
| `bio-service-consult` | Teleconsultation — triage, doctor queue/routing, follow-ups | 1,386 | Internal Backend Team |
| `bio-service-ehr` | Electronic Health Records, consult history, document/lab uploads | 964 | Internal Backend Team |
| `bio-service-pharmacy` | E-prescription & approved-medicine catalog | 812 | Internal Backend Team |
| `bio-service-billing` | Subscription, billing & payments | 1,523 | Internal Backend Team |
| `bio-service-media` | WebRTC / SFU media service, secure chat/voice/video | 645 | Internal Backend Team |
| `bio-service-finance` | Revenue recognition, invoicing (MFRS) | 1,089 | Internal Backend Team |
| `bio-service-delivery` | Medication delivery & fulfilment, courier/logistics | 878 | Internal Backend Team |
| `bio-service-corporate` | Corporate/employer management & health analytics | 734 | Internal Backend Team |
| `bio-service-integration` | HL7 FHIR, payment gateways, WhatsApp API, courier, notifications | 1,192 | Integration Team |
| `bio-web-portal` | Provider/admin/employer frontend (React) | 1,641 | Internal Frontend Team |
| `bio-web-patient` | Patient web portal | 587 | Internal Frontend Team |
| `bio-mobile` | Flutter mobile app | 723 | Internal Mobile Team |
| `bio-shared-libs` | Shared libraries | 412 | Internal Backend Team |
| `bio-e2e-tests` | Automated test suite | 856 | Internal QA Team |

**Access control**: Admin rights on all 17 repositories have been transferred to the `bio-platform-admins` group on Bitbucket. The delivery team retains Write access until 30/06/2027 (end of hypercare), after which it is reduced to Read.

### 2.2. Documentation

| Type | Documents | Location |
|---|---|---|
| Project governance | Project Charter, Project Plan | Confluence — Space `BIO` |
| Analysis | BRD, SRS, User Stories, RTM | Confluence — Space `BIO` |
| Design | Architecture Design, API Design, ERD, Data Dictionary | Confluence + repo `bio-infra/docs` |
| Operations | **Runbooks (28 procedures)**, DR Plan, Backup Plan | Confluence — Space `BIO-OPS` |
| Testing | Test Plan, Test Cases (1,847), Test Summary | Zephyr Scale + Confluence |
| Deployment | Deployment Checklist, Release Notes | Confluence |
| User | 6 role-based guide sets, 12 videos, FAQ | `https://help.fev3r.com` |
| API | OpenAPI 3.1 specification (auto-generated) | `https://api.fev3r.com/docs` |
| Security | Pentest report, RBAC matrix, encryption policy | Confluence — Space `BIO-SEC` (restricted access) |

### 2.3. Accounts and access

| System | Account type | Handed over to | Notes |
|---|---|---|---|
| AWS Organizations | Management account | CTO + Head of Platform Operations | MFA mandatory, held by 2 people |
| AWS PROD account | Admin via IAM Identity Center | 3 people: Head of Platform Ops, 2 infra engineers | No root usage; root credential sealed in safe |
| Bitbucket | Workspace admin | Group `bio-platform-admins` (4 people) | |
| Jira / Confluence | Site admin | Head of Platform Ops + internal PM | |
| Keycloak | Realm admin (`fev3r` realm) | 2 engineers | |
| ArgoCD | Admin | 2 infra engineers | |
| Grafana / Prometheus | Admin | Infrastructure Team | |
| PagerDuty | Account admin | Head of Platform Operations | |
| Payment gateways (Stripe, FPX, iPay88, Billplz) | Merchant accounts | Finance Lead | |
| WhatsApp Business API | Business account | Integration Team | Number rotation per RB (see certificate/secret rotation) |
| e-Invoicing (MyInvois / LHDN) | Account | Finance Lead | |
| e-Prescription / e-MC signing certificate | KMS-managed signing keys | Head of Platform Ops + Medical Director's office | Expires 14/09/2027 |
| Apple Developer / Google Play | Publisher account | Head of Platform Operations | |

> **Completed**: all passwords and API keys created by the delivery team were rotated on 28/04/2027. No delivery-team member retains any PROD credential.

### 2.4. Contracts and licenses

| Item | Vendor | Expiry | Cost/year | Renewal owner |
|---|---|---|---|---|
| AWS | Amazon Web Services | Monthly | ~USD 142,000 | Head of Platform Ops |
| Atlassian (Jira, Confluence, Bitbucket) | Atlassian | 15/08/2027 | USD 18,400 | Head of Platform Ops |
| Zephyr Scale | SmartBear | 15/08/2027 | USD 4,200 | Internal QA |
| Snyk | Snyk | 01/09/2027 | USD 9,600 | Infrastructure Team |
| PagerDuty | PagerDuty | 01/09/2027 | USD 5,800 | Infrastructure Team |
| Figma | Figma | 01/10/2027 | USD 2,400 | Frontend Team |
| Document / e-MC signing certificate | MSC Trustgate / Pos Digicert | 14/09/2027 | ~USD 140 | Head of Platform Ops |
| Doctor e-signing certificates (180 keys) | MSC Trustgate / Pos Digicert | Staggered | ~USD 7,200 | People / HR |
| e-Invoicing | MyInvois / LHDN-approved provider | 31/12/2027 | ~USD 960 | Finance Lead |
| Drug-interaction database | Medicine database vendor | 30/06/2027 | ~USD 1,800 | Pharmacy Lead |

> ⚠️ **Attention required**: the drug-interaction database license expires on **30/06/2027** — only 2 months away. This data directly affects prescribing safety and must be renewed early.

---

## 3. Post-handover operating structure

### 3.1. Operations team organization

| Role | Headcount | Primary responsibility |
|---|---|---|
| Head of Platform Operations | 1 | Overall accountability, approval of major changes |
| Infrastructure / DevOps Engineer | 2 | AWS, Kubernetes (EKS), CI/CD, monitoring, backup |
| Backend Engineer | 3 | Maintenance and development of Java services |
| Frontend Engineer | 2 | Maintenance of the Portal and Patient Web Portal |
| Mobile Engineer | 1 | Maintenance of the Flutter app |
| Integration Engineer | 1 | HL7 FHIR, payment gateways, WhatsApp, courier |
| QA | 2 | Regression testing, change testing |
| BA / Product | 1 | Intake of business requirements, writing specs |
| User Support (Helpdesk) | 3 | Level-1 ticket intake and handling |
| **Total** | **16** | |

### 3.2. On-call schedule

| Shift | Hours | Headcount | Notes |
|---|---|---|---|
| Business hours | 08:00 – 17:30, Mon–Fri | Whole team | |
| After hours | 17:30 – 22:00 daily | 1 primary + 1 backup engineer | Weekly rotation |
| Overnight | 22:00 – 06:00 | 1 primary engineer (P1 only) | Rotation |
| Weekend / holidays | 06:00 – 22:00 | 1 primary + 1 backup engineer | Rotation |

**Tooling**: PagerDuty — schedules `BIO-Primary` and `BIO-Secondary`. If the primary on-call does not respond within 10 minutes, the alert automatically escalates to the backup; after a further 10 minutes it escalates to the Head of Platform Operations.

### 3.3. Service Level Agreement (SLA)

| Level | Definition | Response time | Resolution time | Notification |
|---|---|---|---|---|
| **P1** | System down, patient-safety impact, or data breach | 15 minutes (24/7) | 4 hours | PagerDuty phone call |
| **P2** | Major function broken but a workaround exists | 1 hour (operating hours) | 1 business day | Slack + email |
| **P3** | Minor function broken | 4 hours | 5 business days | Ticket |
| **P4** | Questions, improvement requests | 1 business day | Per release plan | Ticket |

---

## 4. Operations runbooks — catalogue of 28 procedures

| ID | Procedure | Frequency | Duration |
|---|---|---|---|
| **Daily operations** | | | |
| RB-001 | Morning system health check | Daily 07:00 | 15 min |
| RB-002 | Process dead-letter queues (Kafka/MSK, FHIR) | Daily | 10 min |
| RB-003 | Verify nightly jobs (backup, reports, reconciliation) | Daily 08:00 | 10 min |
| RB-004 | Review and clear the alert backlog | Daily | 15 min |
| **Periodic operations** | | | |
| RB-005 | Storage capacity check and forecast | Weekly | 20 min |
| RB-006 | AWS cost review and optimization | Weekly | 30 min |
| RB-007 | Security log review and anomaly detection | Weekly | 45 min |
| RB-008 | User access review | Monthly | 2 hours |
| RB-009 | Security patching of base images | Monthly | 4 hours |
| RB-010 | Temporary-data check and cleanup | Monthly | 1 hour |
| RB-011 | Backup restore drill | Quarterly | 4 hours |
| RB-012 | Disaster recovery (DR) drill | Twice/year | 8 hours |
| **Incident handling** | | | |
| RB-013 | Aurora PostgreSQL unresponsive | As needed | — |
| RB-014 | Pod CrashLoopBackOff | As needed | — |
| RB-015 | Kafka/MSK consumer lag spike | As needed | — |
| RB-016 | Extended medication-delivery courier outage | As needed | — |
| RB-017 | WebRTC media service / SFU connectivity loss | As needed | — |
| RB-018 | Payment gateway failure | As needed | — |
| RB-019 | Unbalanced accounting journal entry / payment reconciliation mismatch | As needed | — |
| RB-020 | Suspected patient-data breach (PDPA) | As needed | — |
| RB-021 | DDoS attack | As needed | — |
| **System changes** | | | |
| RB-022 | New version deployment | Per release | 2 hours |
| RB-023 | Rollback procedure | As needed | 2 hours |
| RB-024 | Scale-out under increased load | As needed | 30 min |
| RB-025 | Onboard a new corporate/employer account | As needed | 4 hours |
| RB-026 | Provision and deprovision user accounts | Daily | 5 min/account |
| RB-027 | Update subscription plans and pricing | On decision | 1 hour |
| RB-028 | Update medicine catalog and drug-interaction data | Quarterly | 3 hours |

---

## 5. Critical operations procedures (excerpts)

### 5.1. RB-001 — Morning system health check

Performed at 07:00 daily, **before consultation volume starts to rise**.

| # | Check | How | Normal threshold |
|---|---|---|---|
| 1 | Pod status | Grafana dashboard "FEV3R Cluster Overview" | All `Running`, 0 restarts in 12 hours |
| 2 | Aurora | Dashboard "Aurora Health" | CPU < 50%, connections < 60%, replication lag < 1s |
| 3 | Kafka/MSK consumer lag | Dashboard "Kafka Lag" | All consumer groups lag < 1,000 |
| 4 | Redis | Dashboard "Redis" | Hit rate > 85%, memory < 70% |
| 5 | Dead-letter queues | Dashboard "DLQ" | = 0 |
| 6 | Nightly jobs | Check CronJob status | All `Completed` |
| 7 | Backup | AWS Backup console | Last night's backup succeeded |
| 8 | External integrations | Dashboard "External Integrations" | Payment gateways (Stripe/FPX/iPay88/Billplz), WhatsApp Business API, courier/logistics, e-invoicing all `UP` |
| 9 | Media connectivity | Dashboard "Media / WebRTC" | SFU media nodes and TURN/STUN `Connected` |
| 10 | Expiring certificates | Dashboard "Certificates" | No certificate expiring within 30 days |

**If an anomaly is found**: handle it per the corresponding runbook; if it affects operations, raise a ticket and post to `#fev3r-alerts`.

---

### 5.2. RB-016 — Handling an extended medication-delivery courier outage

**Symptoms**: alert "Courier API failed > 10 consecutive times", delivery-booking success rate < 50%.

| Step | Action |
|---|---|
| 1 | Confirm this is a courier-side incident, not a FEV3R-side one: check logs, attempt a direct call from a machine outside the platform |
| 2 | If it is a FEV3R-side incident: check circuit breaker, connection pool, certificates, auth token → resolve by root cause |
| 3 | If it is a courier-side incident: confirm the system has switched to degraded mode (consultation and e-prescription continue normally; delivery orders are queued) |
| 4 | Notify the operations desk via Slack `#fev3r-ops` / the WhatsApp ops group: "Courier gateway is disrupted; consultations and prescriptions continue normally, delivery bookings will be reconciled once service is restored" |
| 5 | Monitor the retry queue — check how many delivery orders are pending dispatch |
| 6 | If the outage exceeds 4 hours: contact the courier vendor's technical point of contact (details in Confluence `BIO-OPS/contacts`) |
| 7 | If the outage exceeds 24 hours: report to management; consider a manual dispatch process with recorded order handoff |
| 8 | When the gateway recovers: monitor the retry job clearing the backlog; verify no order was dropped |
| 9 | Write an incident record; update the number of affected orders for finance reconciliation |

> **Key point**: degraded mode has been designed and validated — **teleconsultation and e-prescription must never be blocked** just because the courier/delivery gateway is down. This is design principle AP-07.

---

### 5.3. RB-019 — Handling an unbalanced accounting journal entry

**Symptoms**: automatic alert "Journal entry unbalanced", email to the Finance Lead.

| Step | Action |
|---|---|
| 1 | **Do not edit data immediately.** First determine the scope: how many journal entries are affected, over what period |
| 2 | Query the source events in `bio.dlq.finance` to see which event failed to process |
| 3 | Determine the cause: misconfigured posting rules, bad input data, or a code defect |
| 4 | Check: is the underlying transaction data (payments, fulfilment) **affected**? Usually no — only the journal entry failed |
| 5 | Notify the Finance Lead of the scope and cause |
| 6 | If configuration-related: fix the posting rules, replay the events from the DLQ |
| 7 | If code-related: raise a P1 ticket, fix and deploy a patch, then replay the events |
| 8 | After resolution: reconcile the balances of affected accounts with the Finance Lead |
| 9 | If the accounting period is already closed: the adjusting entry must be posted to the nearest open period, with a clear note |
| 10 | Write a record; the Finance Lead signs to confirm reconciliation is complete |

---

### 5.4. RB-020 — Handling a suspected patient-data breach

**This is the most serious procedure. Every step must be fully documented.**

| Step | Action | Owner | Deadline |
|---|---|---|---|
| 1 | Record the time and source of detection | Discoverer | Immediately |
| 2 | Immediately notify the Head of Platform Operations and the CTO — **do not discuss on public channels** | Discoverer | 15 minutes |
| 3 | Form an incident response team: CTO, Head of Platform Ops, Legal/DPO, PM | CTO | 1 hour |
| 4 | **Do not delete any logs.** Preserve all evidence: audit logs, CloudTrail, application logs | Infrastructure Team | Immediately |
| 5 | Determine scope: what data, how many patients, by what path | Infrastructure Team | 4 hours |
| 6 | Contain: revoke affected credentials, block IPs, disable suspect accounts | Infrastructure Team | As soon as identified |
| 7 | Assess under PDPA 2010 whether this is a mandatory breach-notification case | Legal/DPO | 24 hours |
| 8 | If mandatory: notify the Personal Data Protection Commissioner (JPDP) within 72 hours per PDPA breach-notification requirements | Legal/DPO + CTO | 72 hours |
| 9 | Notify affected patients (if required by law) | Legal/DPO + PM | Per legal advice |
| 10 | Root-cause analysis and remediation | Technical team | Per severity |
| 11 | Full report to management | CTO | 7 days |
| 12 | Review and improve controls | Whole team | 30 days |

**Emergency contacts** (stored in Confluence `BIO-SEC/incident-contacts`, restricted access):
- CTO: +60 1x-xxx xxxx
- Head of Legal / Data Protection Officer: +60 1x-xxx xxxx
- FEV3R PDPA officer: PDPAenquiries@fev3r.com / +603-2282 8820
- Cybersecurity partner (incident-response retainer): +60 3-xxxx xxxx

---

### 5.5. RB-012 — Disaster recovery drill

Performed twice a year; next scheduled: **July 2027**.

| Step | Action | Target time |
|---|---|---|
| 1 | Give 2 weeks' notice, choose a low-impact window (Sunday 22:00) | — |
| 2 | Confirm Aurora Global Database is replicating normally to Singapore (`ap-southeast-1`) | 10 min |
| 3 | Trigger manual failover to region `ap-southeast-1` | 5 min |
| 4 | `terraform apply` to scale the EKS cluster in Singapore up to full size | 15 min |
| 5 | ArgoCD syncs all applications | 10 min |
| 6 | Redirect Route 53 to the DR region | 5 min |
| 7 | Run the 42-item smoke test | 20 min |
| 8 | Measure actual RTO and record it | — |
| 9 | Check data loss (RPO) by comparing the last transaction | 10 min |
| 10 | Fail back to the primary region (`ap-southeast-5`) | 45 min |
| 11 | Write the drill report, compared against targets RTO ≤ 4 hours, RPO ≤ 15 minutes | — |

**Most recent drill result (13/04/2027)**: measured RTO **34 minutes**, measured RPO **< 1 second**. Met the requirements with a large margin.

---

## 6. Knowledge handover — things you need to know

### 6.1. Sensitive points in the system

| # | Point to note | Why it matters |
|---|---|---|
| 1 | **Aurora CPU has only ~11% safety headroom** at simulated peak load | Monitor closely; when CPU regularly exceeds 75%, upgrade to `db.r7g.4xlarge` (~15-min operation, brief downtime during failover) |
| 2 | **Subscription/consultation pricing applies by date of service, not payment date** | When updating pricing, set the correct `effective_date`. Errors here skew figures and revenue recognition |
| 3 | **Never edit data directly in the PROD DB** | The whole system is event-driven; direct DB edits leave other services out of sync. Always use the API or a business function |
| 4 | **Auto-generated journal entries must not be edited** | To adjust, post a contra entry. This is an audit requirement (MFRS) |
| 5 | **Audit logs cannot be deleted** (S3 Object Lock Compliance mode) | Not even the root account can delete them during the retention period. This is by design |
| 6 | **Degraded mode must always work** | When changing code related to external integrations (payment, courier, WhatsApp), re-test the external-service-failure scenarios. External failures must never block consultations |
| 7 | **CronJobs must always set `timeZone: Asia/Kuala_Lumpur`** | This once caused bug BIO-B0159. Now part of the manifest review checklist |
| 8 | **Every endpoint creating financial/legal data needs idempotency and optimistic locking** | This previously caused 3 Critical bugs. There is a dedicated code-review checklist |
| 9 | **PROD data must not be copied to other environments unless anonymized** | Violates PDPA 2010. An automatic anonymization job runs when refreshing UAT |
| 10 | **The e-prescription / e-MC signing certificate** | Expires 14/09/2027. If it expires before renewal, prescriptions and medical certificates cannot be signed |

### 6.2. Known technical debt

| # | Item | Severity | Recommended action |
|---|---|---|---|
| TD-01 | All schemas currently share one Aurora cluster | Medium | When a service exceeds 5,000 TPS, split it to a dedicated cluster. Not needed yet |
| TD-02 | `bio-service-billing` has 2 classes over 800 lines with high complexity | Medium | Refactor in Q3/2027, prioritize splitting the fee-calculation logic |
| TD-03 | Automated test coverage for M12 (Analytics/BI) is only 50% | Medium | Raise to ≥ 70% before any major change to this module |
| TD-04 | Some legacy v1 consult video recordings (VP8) do not play in the new web viewer | Low | Transcoding workaround in place; needs a permanent codec fix |
| TD-05 | No long-term retention strategy for the `audit_log` index on OpenSearch | Medium | After ~1 year the index becomes very large. Configure ILM to roll over to S3 |
| TD-06 | Some report queries run directly on the read replica instead of Redshift | Low | Migrate progressively to Redshift to relieve Aurora |
| TD-07 | Partner-facing API documentation (insurer/employer integrations) is incomplete | Low | Needed for external partner integrations |

### 6.3. Lessons from the delivery

**What to keep doing**
1. Run performance testing early (from mid-project) rather than at the end — caught 3 issues before they became real incidents
2. Three data-migration dry runs — the first only reached 97.2%
3. Invite domain experts (clinical pharmacist, Finance Lead) to review acceptance criteria directly
4. Roll out in stages (pilot → wave) rather than switching everything on at once
5. The "never block clinical care for technical reasons" principle — proven valuable during 3 courier/delivery outages

**What to avoid**
1. Acceptance criteria that only describe the happy path — 21% of defects came from missing requirements. For multi-branch logic, use a complete decision table
2. Skipping concurrency testing — 3 Critical bugs came from this
3. Letting one person be a bottleneck for pull-request approvals
4. Waiting until the end to request access to third-party sandboxes (payment gateways, WhatsApp API, courier)

---

## 7. Knowledge-transfer program completed

| Topic | Format | Duration | Participants | Date | Status |
|---|---|---|---|---|---|
| System architecture overview | Workshop | 4 hours | All IT team (16) | 15/03/2027 | ✅ |
| AWS Landing Zone & Terraform | Hands-on | 8 hours | Infrastructure Team (2) | 18–19/03/2027 | ✅ |
| Kubernetes (EKS) & ArgoCD | Hands-on | 8 hours | Infrastructure Team (2) | 22–23/03/2027 | ✅ |
| CI/CD with Bitbucket Pipelines | Hands-on | 4 hours | All technical staff (10) | 25/03/2027 | ✅ |
| Microservices & event flow (Kafka/MSK) | Workshop | 6 hours | Backend Team (3) | 29–30/03/2027 | ✅ |
| Care Platform modules — service deep-dive (M01–M07) | Code walkthrough | 12 hours | Backend Team (3) | 01–03/04/2027 | ✅ |
| Business & Corporate Platform modules — service deep-dive (M08–M12) | Code walkthrough | 10 hours | Backend Team (3) | 05–07/04/2027 | ✅ |
| Integrations: HL7 FHIR, payment gateways, WhatsApp, courier | Hands-on | 8 hours | Integration Engineer (1) + Backend (2) | 08–09/04/2027 | ✅ |
| Frontend React & Design System | Code walkthrough | 6 hours | Frontend Team (2) | 12/04/2027 | ✅ |
| Flutter application | Code walkthrough | 4 hours | Mobile Engineer (1) | 13/04/2027 | ✅ |
| Monitoring, alerting & incident response | Hands-on + incident simulation | 8 hours | All technical staff (10) | 15–16/04/2027 | ✅ |
| Security & compliance (PDPA, ISO 27001) | Workshop | 4 hours | Whole team (16) + Legal | 19/04/2027 | ✅ |
| Backup, restore & DR | Hands-on + drill | 8 hours | Infrastructure Team (2) | 20–21/04/2027 | ✅ |
| Operations procedures (28 runbooks) | Walk through each runbook | 12 hours | All technical staff (10) | 22–24/04/2027 | ✅ |
| Level-1 user support | Training | 8 hours | Helpdesk (3) | 26–27/04/2027 | ✅ |
| **Total** | | **110 hours** | | | |

### 7.1. Readiness assessment

The internal IT team has operated the system under the delivery team's supervision since **10/04/2027** (reverse-shadow phase — internal team leads, delivery team observes).

| Activity | Times performed by internal team | Result |
|---|---|---|
| Deploy a new version to PROD | 4 | 4/4 successful |
| Handle a P1 incident | 1 | Resolved in 47 minutes, SLA met |
| Handle P2 incidents | 6 | SLA met 6/6 |
| Provision/deprovision accounts | 47 | Per process |
| Morning health check | 20 consecutive days | Performed in full |
| DR drill | 1 | RTO 34 minutes, met |
| Process dead-letter queues | 12 | Per process |

**Conclusion**: the internal IT team is sufficiently capable of operating independently.

---

## 8. Post-handover support commitments

| Phase | Period | Support content | Format |
|---|---|---|---|
| **Hypercare** | 01/05 – 30/06/2027 | Full delivery-team support, on site when needed | 4.7 FTE, 30-minute response during business hours |
| **Warranty** | 01/07 – 31/12/2027 | Bug fixes within handover scope, free of charge | P1 response in 2 hours, P2 within 1 business day |
| **On-demand support** | From 01/01/2028 | Advisory, new feature development | Under a separate service contract |

### 8.1. Warranty scope

**Covered**
- Defects that prevent a function from working as specified in the SRS
- Security defects in source code written by the delivery team
- Performance defects that prevent the system from meeting the SLA at the committed scale
- Data defects arising from the migration

**Not covered**
- Requests for new features or business changes
- Defects caused by the internal team's source-code changes after handover
- Defects caused by third-party systems (payment gateways, courier, WhatsApp API, medical devices)
- Defects caused by misconfiguration after handover
- Incidents caused by exceeding the committed scale (> 50 corporate accounts, > 10,000 concurrent users)
- Changes required by laws or regulations issued after the handover date

### 8.2. Post-handover points of contact

| Role | Person | Contact | Hours |
|---|---|---|---|
| Primary contact | Project Manager (PM, Project BIO) | `pm.bio@bio-inteltech.com` / +60 1x-xxx xxxx | Business hours |
| Technical — Architecture | Solution Architect / Tech Lead | `architect.bio@bio-inteltech.com` / +60 1x-xxx xxxx | Business hours |
| Technical — Infrastructure | DevOps / Cloud Lead | `devops.bio@bio-inteltech.com` / +60 1x-xxx xxxx | Business hours + on-call during hypercare |
| Business | Business Analyst | `ba.bio@bio-inteltech.com` / +60 1x-xxx xxxx | Business hours |
| General channel | Slack `#fev3r-handover-support` | — | Business hours |

---

## 9. Handover checklist

| # | Item | Handing-over ✓ | Receiving ✓ |
|---|---|:-:|:-:|
| 9.1 | All source code admin rights transferred | ☐ | ☐ |
| 9.2 | All documentation completed and handed over | ☐ | ☐ |
| 9.3 | 28 operations runbooks handed over and walked through | ☐ | ☐ |
| 9.4 | All admin accounts transferred | ☐ | ☐ |
| 9.5 | Passwords and API keys created by the delivery team rotated | ☐ | ☐ |
| 9.6 | No delivery-team member retains PROD credentials | ☐ | ☐ |
| 9.7 | Contract and license list with renewal dates handed over | ☐ | ☐ |
| 9.8 | 110 hours of knowledge-transfer training completed | ☐ | ☐ |
| 9.9 | Internal team operated 20 days under supervision, meeting requirements | ☐ | ☐ |
| 9.10 | On-call schedule set up in PagerDuty | ☐ | ☐ |
| 9.11 | Disaster recovery drill performed successfully | ☐ | ☐ |
| 9.12 | Backup restore drill performed successfully | ☐ | ☐ |
| 9.13 | Technical-debt list handed over and remediation plan agreed | ☐ | ☐ |
| 9.14 | Open-defect list and remediation plan handed over | ☐ | ☐ |
| 9.15 | Pentest report and periodic security-testing plan handed over | ☐ | ☐ |
| 9.16 | Post-handover change-management process agreed | ☐ | ☐ |
| 9.17 | Hypercare and warranty support commitments signed | ☐ | ☐ |
| 9.18 | Project acceptance record signed | ☐ | ☐ |

---

## 10. Immediate actions for the receiving party

| # | Action | Deadline | Owner |
|---|---|---|---|
| 1 | **Renew the drug-interaction database license** (expires 30/06/2027) | 15/06/2027 | Pharmacy Lead |
| 2 | Renew the e-prescription / e-MC signing certificate (expires 14/09/2027) | 15/08/2027 | Head of Platform Ops |
| 3 | Issue signing certificates to 2 doctors who have not yet received them (on leave) | On return | People / HR |
| 4 | Configure ILM for the `audit_log` index on OpenSearch | 30/06/2027 | Infrastructure Team |
| 5 | Plan an Aurora upgrade if CPU regularly exceeds 75% | Continuous | Infrastructure Team |
| 6 | Schedule the next DR drill | July 2027 | Infrastructure Team |
| 7 | Schedule periodic pentesting (recommended annually or before each major release) | October 2027 | Head of Platform Ops |
| 8 | Perform the first user access review | 31/05/2027 | Infrastructure Team |
| 9 | Raise automated test coverage for the Analytics/BI module to ≥ 70% | Q3/2027 | QA Team |
| 10 | Fix the committed open defects in R2/R3 | Per defect schedule | Development Team |

---

## 11. Handover minutes

Today, ______ ______ 2027, at the head office of Bio Inteltech Sdn. Bhd., Kuala Lumpur, we the undersigned:

**HANDING-OVER PARTY — Project BIO delivery team**
- Project Manager (PM, Project BIO)
- Solution Architect / Tech Lead

**RECEIVING PARTY — Bio Inteltech Platform Operations**
- Thomas Askew — Chief Technology Officer

**WITNESS**
- Adlan Hercus — Chief Executive Officer, Bio Inteltech Sdn. Bhd.

jointly confirm that the handover of the FEV3R Platform 2.0 has been completed in accordance with the scope and conditions set out in this document. The receiving party confirms it has received the systems, documentation, and accounts in full, and has been fully trained to operate independently.

As of the date of signing, responsibility for operating the system rests with Bio Inteltech Platform Operations. The delivery team continues to provide support per the commitments in Section 8 of this document.

These minutes are made in four (04) counterparts of equal validity: one held by each party, one filed with the Administration department, and one kept in the project records.

| Handing-over party | Receiving party |
|---|---|
| **Project Manager** | **Chief Technology Officer** |
| | |
| ________________________ | ________________________ |
| PM, Project BIO | Thomas Askew |
| | |
| **Solution Architect / Tech Lead** | **Witness — Chief Executive Officer** |
| | |
| ________________________ | ________________________ |
| Tech Lead, Project BIO | Adlan Hercus |
