# PROJECT PLAN — PROJECT BLX (PACO PLATFORM 3.0)

| Item | Detail |
|---|---|
| Project Code | BLX |
| Version | v1.2 |
| Last Updated | 21 Aug 2026 |
| Author | Project Manager (PM, Project BLX) |
| Delivery Model | Agile Scrum (18 sprints × 2 weeks) + Stage-Gate for acceptance and clinical safety milestones |

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; databases **RDS MySQL + PostgreSQL + Amazon Redshift**; branch model `development` → `pre-prod` → `uat` → `master`; infrastructure **AWS** (not Azure). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. Methodology

Project BLX applies a **Hybrid Agile** model to deliver the cloud-native, multi-tenant rebuild of the **PACO (Patient And Care Optimiser)** platform for Blinx Solutions Ltd:

- **Discovery & Design phase (Sprints 0–3)**: run as light waterfall to lock down BRD/SRS/Architecture — essential because NHS primary care carries assurance constraints (DTAC, DSP Toolkit, DCB0129 clinical risk management, UK GDPR, NHS Digital IM1 pairing) that cannot be "discovered as we go".
- **Build phase (Sprints 4–16)**: pure Scrum, 2 weeks per sprint, end-of-sprint demo to the Business Owner and a pilot-practice representative.
- **Stabilize & Release phase (Sprints 17–18)**: hardening sprints, UAT with pilot practices, assurance close-out, cutover.

**Clinical safety is a first-class gate.** Every sprint ends with a Hazard Log review by the Clinical Safety Officer (CSO). No release candidate may be promoted to production without a signed Clinical Safety Case Report (CSCR) update under **DCB0129**.

**Definition of Ready (DoR)** for a User Story:
- [ ] Acceptance Criteria written in Gherkin
- [ ] Confirmed by the BA and the Business Owner
- [ ] Story Points estimated in Planning Poker
- [ ] Clinical-safety screening completed — hazard raised in the Hazard Log if the story touches a clinical workflow or writes to the patient record
- [ ] No dependency on an unfinished story within the same sprint
- [ ] Figma mockup available, built from NHS Design System components (for stories with UI)

**Definition of Done (DoD)** for a User Story:
- [ ] Code complete and pushed to GitHub on a `feature/BLX-xxx` branch
- [ ] Unit test coverage ≥ 80% for new code
- [ ] Pull Request approved by ≥ 2 reviewers, pipeline green
- [ ] SonarQube: 0 Blocker, 0 Critical, Code Smells ≤ 5
- [ ] Merged into `develop` and deployed to the DEV environment
- [ ] QA has tested and passed all Acceptance Criteria on UAT
- [ ] Accessibility check passed (axe automated scan clean; manual keyboard + screen-reader check for patient-facing UI)
- [ ] Any associated hazard closed or mitigated, and the Hazard Log updated
- [ ] API documentation (OpenAPI) updated
- [ ] Jira ticket moved to `Done`

## 2. Work Breakdown Structure (WBS)

```
BLX — PACO Neighbourhood Health Platform 3.0
│
├── 1. PROJECT MANAGEMENT (PM)
│   ├── 1.1 Planning & Charter
│   ├── 1.2 Jira administration, weekly progress reporting
│   ├── 1.3 Risk & issue management
│   ├── 1.4 Change management (Change Request)
│   └── 1.5 Acceptance & project closure
│
├── 2. REQUIREMENTS ANALYSIS (BA)
│   ├── 2.1 PACO v2 assessment & pilot-practice discovery
│   ├── 2.2 Build the BRD
│   ├── 2.3 Build the SRS
│   ├── 2.4 Write User Stories & Acceptance Criteria
│   └── 2.5 Requirements Traceability Matrix (RTM)
│
├── 3. DESIGN (Architect + UI/UX)
│   ├── 3.1 System architecture & Azure Landing Zone
│   ├── 3.2 Multi-tenant data model (ERD, data dictionary, tenant isolation)
│   ├── 3.3 API design (OpenAPI 3.1)
│   ├── 3.4 UI/UX design (Figma + NHS Design System, WCAG 2.2 AA)
│   └── 3.5 Security, RBAC & consent model design
│
├── 4. INFRASTRUCTURE & DEVOPS
│   ├── 4.1 Azure Landing Zone (Management Groups, Policy, RBAC)
│   ├── 4.2 Terraform IaC for VNet/AKS/PostgreSQL/Event Hubs
│   ├── 4.3 GitHub Actions CI/CD + Argo CD GitOps
│   ├── 4.4 Observability stack (Azure Monitor, App Insights, Prometheus, Grafana, OTel)
│   └── 4.5 Backup, DR, Runbook
│
├── 5. DEVELOPMENT — PRACTICE & PATIENT ACCESS PLATFORM
│   ├── 5.1 M01 Digital Front Door & Patient Identity
│   ├── 5.2 M02 Online Consultation & Total Triage
│   ├── 5.3 M03 RocketBar & Quick Forms
│   ├── 5.4 M04 Appointment Self-Booking & Care Navigation
│   ├── 5.5 M05 Virtual Consultation (video / web chat)
│   ├── 5.6 M06 Communications Hub
│   └── 5.7 M07 Clinical System Interoperability (IM1 / GP Connect)
│
├── 6. DEVELOPMENT — NEIGHBOURHOOD & SYSTEM PLATFORM
│   ├── 6.1 M08 Real-Time Analytics & Population Health
│   ├── 6.2 M09 Long-Term Condition & Chronic Disease Management
│   ├── 6.3 M10 Neighbourhood Multi-Organisation Workspace
│   ├── 6.4 M11 Tenant Administration & Configuration
│   └── 6.5 M12 National Integration Services
│
├── 7. INTEGRATION
│   ├── 7.1 NHS Digital IM1 pairing — EMIS Web
│   ├── 7.2 NHS Digital IM1 pairing — TPP SystmOne
│   ├── 7.3 GP Connect (Access Record: Structured / HTML, Appointment Management)
│   ├── 7.4 NHS Login, PDS (Personal Demographics Service), NHS App
│   ├── 7.5 SNOMED CT terminology service & coded write-back
│   ├── 7.6 e-RS self-referral, MESH, National Data Opt-Out
│   └── 7.7 Notifications — GOV.UK Notify, SMS gateway, email
│
├── 8. DATA & TENANT MIGRATION
│   ├── 8.1 Tenant profiling & configuration mapping
│   ├── 8.2 Build ETL (Azure Data Factory)
│   ├── 8.3 3 dry-run cycles & per-tenant reconciliation
│   └── 8.4 Batched cutover migration (practice cohorts)
│
├── 9. TESTING
│   ├── 9.1 Test Plan & Test Cases
│   ├── 9.2 SIT (System Integration Test) incl. IM1 sandbox
│   ├── 9.3 Performance & Load Test (k6)
│   ├── 9.4 Security Test & CHECK-scheme Penetration Test
│   ├── 9.5 Accessibility audit (WCAG 2.2 AA)
│   └── 9.6 UAT with pilot practices
│
├── 10. NHS ASSURANCE & COMPLIANCE
│   ├── 10.1 DTAC evidence pack
│   ├── 10.2 DSP Toolkit self-assessment ("Standards Met")
│   ├── 10.3 DCB0129 Hazard Log & Clinical Safety Case Report
│   ├── 10.4 DPIA, UK GDPR records of processing, Caldicott review
│   ├── 10.5 Cyber Essentials Plus recertification
│   └── 10.6 ISO/IEC 27001:2022 & ISO 9001:2015 certification
│
└── 11. DEPLOYMENT & HANDOVER
    ├── 11.1 Train 1,240 users
    ├── 11.2 Phased cutover & Go-live (practice cohorts)
    ├── 11.3 Hypercare 60 days
    └── 11.4 Operations handover
```

## 3. Sprint Schedule

| Sprint | Dates | Focus | Key Deliverable |
|---|---|---|---|
| **S0** | 01 Sep – 11 Sep 2026 | Kick-off, set up Jira/GitHub/Azure subscriptions, **submit the NHS Digital IM1 Pairing application**, discovery | Working environment ready; IM1 application lodged |
| **S1** | 14 Sep – 25 Sep 2026 | Practice & patient access discovery, draft BRD, DPIA started | BRD v0.5 |
| **S2** | 28 Sep – 09 Oct 2026 | Neighbourhood & analytics discovery, finalize BRD, overall architecture | BRD v1.0, Architecture v0.8 |
| **S3** | 12 Oct – 23 Oct 2026 | SRS, User Stories, multi-tenant data & API design, Azure Landing Zone | **SRS v1.0, Terraform base — Requirement Freeze** |
| **S4** | 26 Oct – 06 Nov 2026 | M01 Digital Front Door, Auth/RBAC (Entra ID + NHS CIS2 + NHS Login), NHS Design System | Practice-branded front door, staff & patient sign-in |
| **S5** | 09 Nov – 20 Nov 2026 | M01 complete, M07 IM1 adapter (EMIS) against sandbox | Read from EMIS Web clinical record |
| **S6** | 23 Nov – 04 Dec 2026 | M07 IM1 write-back + SNOMED CT, M02 Online Consultation (initiation) | Coded write-back to the patient record |
| **S7** | 07 Dec – 18 Dec 2026 | M02 Health Forms & Total Triage, M07 TPP/SystmOne adapter | Form capture → triage → routed to practice workflow |
| **S8** | 21 Dec 2026 – 08 Jan 2027 | M03 RocketBar & Quick Forms, **Performance test round 1** | Staff toolbar over the clinical system |
| **S9** | 11 Jan – 22 Jan 2027 | M04 Self-Booking & Care Navigation, M06 Comms Hub (initiation) | Patient self-book / self-reschedule, no app download |
| **S10** | 25 Jan – 05 Feb 2027 | M06 Comms Hub complete (Quick Send, campaigns, call & recall), hardening R1 | **Release R1 candidate** |
| **S11** | 08 Feb – 19 Feb 2027 | R1 UAT with pilot practices, accessibility audit, tenant migration dry-run 1 | UAT sign-off R1 |
| **S12** | 22 Feb – 05 Mar 2027 | 🚀 **Go-live R1 (20 Feb)** + M05 Virtual Consultation | R1 Production; video & web chat coded to record |
| **S13** | 08 Mar – 19 Mar 2027 | M08 Analytics & Population Health, M11 Tenant Administration | Practice/PCN/ICB dashboards, self-service onboarding |
| **S14** | 22 Mar – 02 Apr 2027 | M10 Neighbourhood Workspace, hardening R2, **CHECK penetration test** | **Release R2 candidate**, pentest report |
| **S15** | 05 Apr – 16 Apr 2027 | 🚀 **Go-live R2 (10 Apr)** + M09 Long-Term Condition management | R2 Production |
| **S16** | 19 Apr – 30 Apr 2027 | M12 National Integration (NHS App, e-RS, MESH, opt-out), **assurance pack close-out** | DTAC / DSPT / DCB0129 CSCR complete |
| **S17** | 03 May – 14 May 2027 | Hardening, **full UAT**, tenant migration dry-run 3 | Test Summary Report |
| **S18** | 17 May – 31 May 2027 | 🚀 **Go-live R3 (15 May)**, full estate rollout, handover | Handover, acceptance sign-off |
| Hypercare | 01 Jun – 31 Jul 2027 | Parallel operation, incident resolution, adoption support | Hypercare closure report |

## 4. Gantt Chart (Summary)

```
                    2026                                          2027
        Sep   Oct   Nov   Dec   Jan   Feb   Mar   Apr   May   Jun   Jul
        ────────────────────────────────────────────────────────────────
Initiation ███
Analysis   ███████
Design         ██████
Infrastructure ██████
IM1 Pairing ───────────────▲ (approval)
M01,M07          ██████████
M02-M04                  ██████████
M06                          ██████
Go-live R1                         ▲
M05,M08,M10,M11                    ████████
Go-live R2                                 ▲
M09,M12                                ████████
Assurance  ──────────────────────────────████
Testing                  ────────────────────████████
Go-live R3                                     ▲
Training                           ████████████████
Hypercare                                          ██████████
```

## 5. Resource Plan

| Role | S0-S3 | S4-S10 | S11-S16 | S17-S18 | Hypercare |
|---|---|---|---|---|---|
| Project Manager | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| Business Analyst | 2.0 | 1.5 | 1.0 | 1.0 | 0.5 |
| Solution Architect | 1.0 | 0.8 | 0.6 | 0.5 | 0.2 |
| Backend Dev (.NET) | 1.0 | 3.0 | 3.0 | 1.5 | 1.0 |
| Frontend Dev (React) | 0.5 | 3.0 | 3.0 | 1.5 | 0.5 |
| DevOps | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| QA | 0.5 | 2.0 | 2.0 | 2.0 | 1.0 |
| UI/UX | 1.0 | 1.0 | 0.5 | 0 | 0 |
| Clinical Safety Officer | 0.4 | 0.4 | 0.4 | 0.4 | 0.2 |
| **Total FTE** | **8.4** | **13.7** | **12.5** | **8.9** | **4.4** |

## 6. Change Management Process

```
Change Request (CR)
        ↓
  BA logs it in Jira (Issue type: Change Request)
        ↓
  Impact analysis (Scope / Time / Cost / Risk / Clinical Safety) — within 3 business days
        ↓
  ┌──────────────────────────┬─────────────────────────────┐
  │ Effort ≤ 8 hrs           │ Effort > 8 hrs OR any        │
  │ AND no clinical impact   │ clinical-workflow impact     │
  ↓                          ↓
PM approves            CCB (PM + Architect + Business Owner + CSO) meets
  ↓                          ↓
Add to Backlog       Approve / Reject / Defer to Phase 2
                             ↓
                    If budget impact > 2% → escalate to Steering Committee
                    If it changes a clinical workflow → Hazard Log entry
                       + CSCR revision required before release
```

**Rule**: After milestone M1 (Requirement Freeze — 23 Oct 2026), every scope change must go through the CCB. No new CRs accepted after Sprint 16 except for legal, security, clinical-safety or accessibility defects.

## 7. Quality Management Plan

| Activity | Frequency | Owner | Criteria |
|---|---|---|---|
| Code Review (Pull Request) | Every PR | 2 developers | ≥ 2 approvals, no blocking comments |
| Static Analysis (SonarQube) | Every commit to `develop` | Automated pipeline | Quality Gate PASS |
| Unit Test | Every build | Developer | Coverage ≥ 80% |
| Automated Integration Test | Nightly | QA Automation | Pass rate ≥ 95% |
| Automated accessibility scan (axe) | Every UI build | Automated pipeline | 0 violations at A / AA |
| Regression Test | End of each sprint | QA | 100% of P1 test cases pass |
| **Hazard Log review (DCB0129)** | End of each sprint | CSO | 0 open hazards rated Unacceptable |
| Performance Test | S8, S14, S17 | QA + DevOps | P95 ≤ 400 ms @ 5,000 concurrent sessions |
| Security Scan (SAST/DAST/dependency) | Weekly | DevOps | 0 High/Critical vulnerabilities |
| CHECK-scheme Penetration Test | S14 | External CHECK-approved supplier | Report with no remaining High/Critical |
| Manual accessibility audit (WCAG 2.2 AA) | S11, S17 | External auditor | No outstanding A or AA issues |
| Sprint Review | End of each sprint | Whole team + Business Owner + pilot practice rep | Demo accepted |
| Sprint Retrospective | End of each sprint | Whole team | ≥ 2 improvement action items |

## 8. Communication Plan

| Event | Frequency | Participants | Channel | Output |
|---|---|---|---|---|
| Daily Standup | Daily 09:15 | Dev team + QA | MS Teams | Jira board update |
| Sprint Planning | Monday of sprint start | Whole team | MS Teams | Sprint Backlog in Jira |
| Sprint Review / Demo | Friday of sprint end | Whole team + Business Owner + pilot practice rep | MS Teams | Demo minutes |
| Sprint Retrospective | Friday of sprint end | Whole team | Confluence | Action items |
| **Clinical Safety Review** | Friday of sprint end | CSO, BA (Clinical), Tech Lead | MS Teams | Hazard Log updated |
| Weekly Status Report | Every Friday | PM → Sponsor, CTO | Email + Confluence | Progress report |
| Steering Committee | Monthly | Sponsor, Chair, CTO, Business Owner, CSO, PM | In-person / Teams | Resolutions |
| **ICB Deployment Board** | Monthly | PM, Business Owner, ICB Digital Primary Care Lead | MS Teams | Rollout & adoption actions |
| Backlog Refinement | Wednesday mid-sprint | PM, BA, Tech Lead, QA | MS Teams | Estimated backlog |
| Incident Alert | Realtime | On-call | PagerDuty + Teams `#blx-alerts` | Incident ticket |

## 9. Source Code Management Strategy (GitHub)

**Repository Structure — Organisation `blinx-solutions`**
| Repository | Content |
|---|---|
| `paco-infra` | Terraform IaC, Helm charts, Argo CD manifests |
| `paco-service-identity` | Staff & patient authentication, RBAC, tenant membership, NHS Login / CIS2 / Entra ID (M01) |
| `paco-service-frontdoor` | Digital Front Door orchestration, practice branding, capacity switching (M01, M02) |
| `paco-service-forms` | Health Forms, Quick Forms, form builder, submission pipeline (M02, M03, M11) |
| `paco-service-triage` | Total triage rules, request classification and routing (M02) |
| `paco-service-appointments` | Self-booking, rescheduling, reminders, DNA logic, Care Navigation & Connect (M04) |
| `paco-service-consult` | Video consultation, web chat, WebRTC signalling, mobile consultation (M05) |
| `paco-service-comms` | Comms Hub, campaigns, email design studio, Quick Send, call & recall (M06) |
| `paco-service-clinical-integration` | **IM1 adapters (EMIS Web, TPP SystmOne)**, GP Connect, SNOMED CT, document filing (M07) |
| `paco-service-analytics` | Real-time analytics, population health cohorting, adoption telemetry (M08) |
| `paco-service-ltc` | Long-term condition pathways, QOF-aligned recall, automated waiting lists (M09) |
| `paco-service-neighbourhood` | Multi-organisation workspace, consent-bounded sharing, VCFSE referral (M10) |
| `paco-service-tenancy` | Tenant provisioning, configuration, branding, rota & capacity config (M11) |
| `paco-service-national` | NHS App, PDS, e-RS, MESH, National Data Opt-Out (M12) |
| `paco-web-staff` | React staff application (practice, PCN, ICB consoles) + RocketBar |
| `paco-web-patient` | React patient PWA (Digital Front Door, forms, booking) |
| `paco-shared-libs` | Shared libraries (.NET) |

**Branching Strategy (Simplified Git Flow)**
```
main ────────●────────────●────────────●──────  (tag: v3.0.0, v3.1.0)
              \          /              \
release/*      ●────────●                ●───
                \      /                /
develop ──●──●───●────●───●──●─────────●───────
           \    /       \    /
feature/BLX-123        feature/BLX-145

hotfix/BLX-999 ──●─── (branched from main, merged back to both main and develop)
```

- `feature/BLX-<ticket-number>-<short-description>` — one branch per User Story
- `bugfix/BLX-<number>` — in-sprint bug fixes
- `hotfix/BLX-<number>` — urgent Production fixes
- `release/R1`, `release/R2`, `release/R3`

**Branch Protection in GitHub**
| Branch | Direct write | PR required | Min approvals | Checks must pass |
|---|---|---|---|---|
| `main` | ❌ No one | ✅ | 2 (Tech Lead mandatory) | ✅ + signed commits |
| `release/*` | ❌ | ✅ | 2 | ✅ |
| `develop` | ❌ | ✅ | 2 | ✅ |
| `feature/*` | ✅ Author | — | — | — |

**Commit Message Convention**
```
BLX-123: feat(clinical-integration) file SNOMED-coded consultation note via IM1

- Retry the EMIS write 3 times with exponential back-off
- Queue to Service Bus dead-letter after final failure and raise a PagerDuty alert
```
Format: `<Jira-Key>: <type>(<scope>) <description>` — type ∈ {feat, fix, refactor, docs, test, chore, perf}

## 10. Jira Administration

**Project key**: `BLX` | **Template**: Scrum

**Issue Types & Hierarchy**
```
Initiative (high-level Epic Link — e.g. "Practice & Patient Access Platform")
  └── Epic (e.g. BLX-E01 Digital Front Door & Patient Identity)
        └── Story / Task / Spike
              └── Sub-task
        └── Bug
        └── Hazard (linked to the DCB0129 Hazard Log)
```

**Story Workflow**
```
Backlog → Ready for Dev → In Progress → Code Review → Ready for QA
   → In QA → ┬→ Clinical Safety Check → Done
             └→ Reopened → In Progress
```
*(The `Clinical Safety Check` step is skipped automatically for stories with `Clinical Impact = None`.)*

**Bug Workflow**
```
New → Triaged → In Progress → Code Review → Ready for Retest
   → In Retest → ┬→ Verified → Closed
                 ├→ Reopened → In Progress
                 └→ Rejected / Duplicate / Cannot Reproduce → Closed
```

**Custom Fields**
| Field | Type | Values |
|---|---|---|
| Module | Dropdown | M01…M12 |
| Severity | Dropdown | Blocker / Critical / Major / Minor / Trivial |
| Environment Found | Dropdown | DEV / TEST / UAT / PROD |
| Root Cause | Dropdown | Code / Config / Data / Requirement / Environment / 3rd-party (EMIS, TPP, NHS Digital) |
| Clinical Impact | Dropdown | None / Low / Medium / High |
| Hazard Reference | Text | HAZ-xxx (links to the Hazard Log) |
| Clinical System | Dropdown | EMIS Web / TPP SystmOne / Both / N/A |
| Release | Version | R1 / R2 / R3 |
| Story Points | Number | Fibonacci: 1, 2, 3, 5, 8, 13 |

**Jira Automation Rules**
1. When a GitHub PR is opened → move the ticket to `Code Review`.
2. When a PR is merged into `develop` → move to `Ready for QA` and assign to the QA lead.
3. When a ticket stays `In Progress` for more than 5 days → comment reminder to the assignee + Teams notification.
4. When a `Blocker` Bug is created → immediately post to Teams `#blx-alerts` and tag the Tech Lead.
5. When any issue is created with `Clinical Impact ≥ Medium` → automatically assign the CSO as a watcher and require a `Hazard Reference` before the issue can reach `Done`.
6. When a sprint ends, any story not `Done` → automatically roll over to the next sprint and apply the `carry-over` label.

## 11. Training Plan

| Audience | Count | Duration | Format | Timing |
|---|---|---|---|---|
| GP Practice Reception / Care Navigators | 640 | 4 hours | Remote instructor-led + e-learning | 12 Jan – 13 Feb 2027 |
| GPs & Advanced Nurse Practitioners | 210 | 2 hours | Remote instructor-led (protected learning time) | 19 Jan – 13 Feb 2027 |
| Practice Managers | 180 | 6 hours | Remote instructor-led | 12 Jan – 13 Feb 2027 |
| PCN Digital & Transformation Leads | 60 | 8 hours | Workshop | 19 Jan – 06 Feb 2027 |
| Practice Digital Champions (super-users) | 90 | 12 hours | Hands-on workshop | 05 Jan – 30 Jan 2027 |
| ICB Digital Primary Care Team | 25 | 8 hours | Workshop | 15 Mar – 03 Apr 2027 |
| Neighbourhood partners (social care / local authority / VCFSE) | 20 | 4 hours | Remote instructor-led | 22 Mar – 09 Apr 2027 |
| Blinx Support & Implementation team (internal) | 15 | 24 hours | Hands-on workshop | 01 Feb – 26 Feb 2027 |
| System Administration (internal IT / DevOps) | 8 | 40 hours | Hands-on workshop | 19 Apr – 14 May 2027 |
| **Total** | **1,248** | | | |

*Training is delivered predominantly remotely and in short blocks — practice staff cannot be released for full-day sessions. Each cohort is scheduled against the practice's own cutover date, not a single national date.*

## 12. Phased Go-live Plan (Phased Rollout)

| Wave | Cohort | Date | Scope | Notes |
|---|---|---|---|---|
| Pilot | 12 pilot practices (Cheshire & Merseyside, mixed EMIS/TPP) | 20 Feb 2027 | R1 | Parallel run with PACO v2 for 3 weeks |
| Wave 1 | 180 existing v2 practices, migrated in batches of 30 | 13 Mar 2027 | R1 | One batch per week; per-tenant rollback available |
| Wave 2 | New Cheshire & Merseyside practices (≈ 350) | 10 Apr 2027 | R1 + R2 | Neighbourhood & analytics live |
| Wave 3 | Neighbourhood partners (social care, local authority, VCFSE) | 01 May 2027 | R2 | Non-clinical organisations only |
| Wave 4 | Remaining estate to 900 practices + NHS App integration GA | 15 May 2027 | Full | |

**Adoption gate**: a practice is only counted as "live" once it has used ≥ 2 modules for 2 consecutive weeks. Practices below that threshold at day 30 are escalated to the ICB Deployment Board — a direct response to the uneven-adoption finding in the independent Cheshire & Merseyside evaluation.

## 13. Go/No-Go Criteria per Wave

| # | Criterion | Threshold |
|---|---|---|
| G-01 | Outstanding Critical/High defects | = 0 |
| G-02 | UAT sign-off from Business Owner | Documented |
| G-03 | **Clinical Safety Case Report signed by the CSO for this release** | Signed, dated |
| G-04 | Tenant migration reconciliation match | ≥ 99.99% of records |
| G-05 | IM1 write success rate in UAT | ≥ 99.5% |
| G-06 | Performance test meets SLA | P95 ≤ 400 ms @ 5,000 concurrent sessions |
| G-07 | Accessibility audit | No outstanding WCAG 2.2 A or AA issues |
| G-08 | Backup & Rollback plan rehearsed | Executed, with minutes on file |
| G-09 | Users trained | ≥ 95% of relevant practice staff in the wave |
| G-10 | On-call support team ready | ≥ 2 people for the first 5 days |
| G-11 | Monitoring & alerting operational | Verified on PROD |
| G-12 | ICB Deployment Board approval for the wave | Minuted |
