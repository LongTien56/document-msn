# PROJECT PLAN — PROJECT BIO (FEV3R PLATFORM 2.0)

| Item | Detail |
|---|---|
| Project Code | BIO |
| Version | v1.2 |
| Last Updated | 20 Aug 2026 |
| Author | Project Manager (PM, Project BIO) |
| Delivery Model | Agile Scrum (16 sprints × 2 weeks) + Stage-Gate for acceptance milestones |

---

## 1. Methodology

Project BIO applies a **Hybrid Agile** model to deliver the cloud-native rebuild of the FEV3R telemedicine Healthcare-as-a-Service (HaaS) platform for Bio Inteltech Sdn. Bhd.:
- **Discovery & Design phase (Sprints 0–2)**: run as light waterfall to lock down BRD/SRS/Architecture — essential because the telemedicine domain carries regulatory constraints (PDPA 2010, Telemedicine Act 1997, MMC Advisory on Virtual Consultation) and cannot be "discovered as we go".
- **Build phase (Sprints 3–14)**: pure Scrum, 2 weeks per sprint, end-of-sprint demo to the Business Owner.
- **Stabilize & Release phase (Sprints 15–16)**: hardening sprints, UAT, cutover.

**Definition of Ready (DoR)** for a User Story:
- [ ] Acceptance Criteria written in Gherkin
- [ ] Confirmed by the BA and the Business Owner
- [ ] Story Points estimated in Planning Poker
- [ ] No dependency on an unfinished story within the same sprint
- [ ] Figma mockup available (for stories with UI)

**Definition of Done (DoD)** for a User Story:
- [ ] Code complete and pushed to Bitbucket on a `feature/BIO-xxx` branch
- [ ] Unit test coverage ≥ 80% for new code
- [ ] Pull Request approved by ≥ 2 reviewers, pipeline green
- [ ] SonarQube: 0 Blocker, 0 Critical, Code Smells ≤ 5
- [ ] Merged into `develop` and deployed to the DEV environment
- [ ] QA has tested and passed all Acceptance Criteria on UAT
- [ ] API documentation (OpenAPI) updated
- [ ] Jira ticket moved to `Done`

## 2. Work Breakdown Structure (WBS)

```
BIO — FEV3R Telemedicine HaaS Platform 2.0
│
├── 1. PROJECT MANAGEMENT (PM)
│   ├── 1.1 Planning & Charter
│   ├── 1.2 Jira administration, weekly progress reporting
│   ├── 1.3 Risk & issue management
│   ├── 1.4 Change management (Change Request)
│   └── 1.5 Acceptance & project closure
│
├── 2. REQUIREMENTS ANALYSIS (BA)
│   ├── 2.1 Legacy FEV3R v1 assessment & stakeholder discovery
│   ├── 2.2 Build the BRD
│   ├── 2.3 Build the SRS
│   ├── 2.4 Write User Stories & Acceptance Criteria
│   └── 2.5 Requirements Traceability Matrix (RTM)
│
├── 3. DESIGN (Architect + UI/UX)
│   ├── 3.1 System architecture & AWS Landing Zone
│   ├── 3.2 Database design (ERD, data dictionary)
│   ├── 3.3 API design (OpenAPI 3.1)
│   ├── 3.4 UI/UX design (Figma, Design System)
│   └── 3.5 Security & RBAC design
│
├── 4. INFRASTRUCTURE & DEVOPS
│   ├── 4.1 AWS Landing Zone (Organizations, Control Tower, SCP)
│   ├── 4.2 Terraform IaC for VPC/EKS/Aurora/MSK
│   ├── 4.3 Bitbucket Pipelines CI/CD + ArgoCD GitOps
│   ├── 4.4 Observability stack (CloudWatch, Prometheus, Grafana, OTel)
│   └── 4.5 Backup, DR, Runbook
│
├── 5. DEVELOPMENT — CARE PLATFORM (TELEMEDICINE)
│   ├── 5.1 M01 Patient Onboarding & Identity
│   ├── 5.2 M02 Teleconsultation
│   ├── 5.3 M03 Electronic Health Records (EHR)
│   ├── 5.4 M04 E-Prescription & Pharmacy
│   ├── 5.5 M05 Medication Delivery & Fulfilment
│   ├── 5.6 M06 Doctor / Provider Console
│   └── 5.7 M07 Patient App & Web Portal (Flutter)
│
├── 6. DEVELOPMENT — BUSINESS & CORPORATE PLATFORM
│   ├── 6.1 M08 Subscription, Billing & Payments
│   ├── 6.2 M09 Corporate / Employer Management
│   ├── 6.3 M10 Employer Health Analytics Dashboard
│   ├── 6.4 M11 CRM, Engagement & Notifications
│   └── 6.5 M12 Analytics, BI & Data Platform
│
├── 7. INTEGRATION
│   ├── 7.1 HL7 FHIR R4 for EHR interoperability
│   ├── 7.2 WebRTC + managed SFU media (Amazon Chime SDK) for chat/voice/video
│   ├── 7.3 Private insurer & employer claims integration
│   ├── 7.4 MOH-approved medicine list & e-prescription compliance
│   ├── 7.5 Payment gateways (Stripe / FPX / iPay88 / Billplz)
│   └── 7.6 eKYC — MyKad / passport identity verification
│
├── 8. DATA MIGRATION
│   ├── 8.1 Data profiling & mapping
│   ├── 8.2 Build ETL (AWS Glue)
│   ├── 8.3 3 dry-run cycles & reconciliation
│   └── 8.4 Cutover migration
│
├── 9. TESTING
│   ├── 9.1 Test Plan & Test Cases
│   ├── 9.2 SIT (System Integration Test)
│   ├── 9.3 Performance & Load Test (k6)
│   ├── 9.4 Security Test & 3rd-party Pentest
│   └── 9.5 UAT
│
└── 10. DEPLOYMENT & HANDOVER
    ├── 10.1 Train 850 users
    ├── 10.2 Phased cutover & Go-live
    ├── 10.3 Hypercare 60 days
    └── 10.4 Operations handover
```

## 3. Sprint Schedule

| Sprint | Dates | Focus | Key Deliverable |
|---|---|---|---|
| **S0** | 01 Sep – 12 Sep 2026 | Kick-off, set up Jira/Bitbucket/AWS accounts, discovery | Working environment ready |
| **S1** | 15 Sep – 26 Sep 2026 | Care Platform business discovery, draft BRD | BRD v0.5 |
| **S2** | 29 Sep – 10 Oct 2026 | Business Platform discovery, finalize BRD, overall architecture | BRD v1.0, Architecture v0.8 |
| **S3** | 13 Oct – 24 Oct 2026 | SRS, User Stories, DB & API design, AWS Landing Zone | SRS v1.0, Terraform base |
| **S4** | 27 Oct – 07 Nov 2026 | M01 Onboarding, Auth/RBAC, Design System | Login, user management, patient onboarding & eKYC |
| **S5** | 10 Nov – 21 Nov 2026 | M01 complete, M02 Teleconsultation (initiation) | End-to-end onboarding flow |
| **S6** | 24 Nov – 05 Dec 2026 | M02 Teleconsultation (consults, ICD-10 triage) | Chat/voice/video consult & doctor routing |
| **S7** | 08 Dec – 19 Dec 2026 | M03 EHR, HL7 FHIR integration | Health records, consult history & document uploads |
| **S8** | 22 Dec 2026 – 09 Jan 2027 | M04 E-Prescription, M05 Medication Delivery (initiation), **Performance test round 1** | E-prescribing, delivery order creation |
| **S9** | 12 Jan – 23 Jan 2027 | M05 Delivery & fulfilment, insurer/employer claims, hardening R1 | **Release R1 candidate** |
| **S10** | 26 Jan – 06 Feb 2027 | 🚀 **Go-live R1** + M08 Subscription/Billing | R1 Production, subscription & payments |
| **S11** | 09 Feb – 20 Feb 2027 | M09 Corporate/Employer, M10 Health Analytics | Corporate accounts, employee enrolment, HR dashboard |
| **S12** | 23 Feb – 06 Mar 2027 | M11 CRM & Engagement, hardening R2 | **Release R2 candidate** |
| **S13** | 09 Mar – 20 Mar 2027 | 🚀 **Go-live R2** + M06 Doctor/Provider Console | R2 Production |
| **S14** | 23 Mar – 03 Apr 2027 | M07 Patient App & Portal (Flutter), M12 Analytics/BI | iOS/Android app, executive dashboards |
| **S15** | 06 Apr – 17 Apr 2027 | Hardening, Pentest, **full UAT** | Test Summary Report |
| **S16** | 20 Apr – 30 Apr 2027 | 🚀 **Go-live R3**, full nationwide rollout, handover | Handover, acceptance sign-off |
| Hypercare | 01 May – 30 Jun 2027 | Parallel operation, incident resolution | Hypercare closure report |

## 4. Gantt Chart (Summary)

```
                    2026                                    2027
        Sep   Oct   Nov   Dec   Jan   Feb   Mar   Apr   May   Jun
        ──────────────────────────────────────────────────────────
Initiation ███
Analysis   ███████
Design         ██████
Infrastructure ██████
M01-M02          ████████
M03-M05              ██████████
Go-live R1                     ▲
M08-M11                        ████████
Go-live R2                             ▲
M06,M07,M12                        ██████████
Testing                  ────────────────████████
Go-live R3                                     ▲
Training                           ████████████
Hypercare                                      ██████████
```

## 5. Resource Plan

| Role | S0-S3 | S4-S9 | S10-S14 | S15-S16 | Hypercare |
|---|---|---|---|---|---|
| Project Manager | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| Business Analyst | 2.0 | 1.5 | 1.0 | 1.0 | 0.5 |
| Solution Architect | 1.0 | 0.8 | 0.5 | 0.5 | 0.2 |
| Backend Dev | 1.0 | 4.0 | 4.0 | 2.0 | 1.0 |
| Frontend Dev | 0.5 | 3.0 | 3.0 | 1.5 | 0.5 |
| Mobile Dev | 0 | 0 | 2.0 | 1.0 | 0.5 |
| DevOps | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| QA | 0.5 | 2.0 | 3.0 | 3.0 | 1.0 |
| UI/UX | 1.0 | 1.0 | 0.5 | 0 | 0 |
| **Total FTE** | **8.0** | **14.3** | **16.0** | **11.0** | **4.7** |

## 6. Change Management Process

```
Change Request (CR)
        ↓
  BA logs it in Jira (Issue type: Change Request)
        ↓
  Impact analysis (Scope / Time / Cost / Risk) — within 3 business days
        ↓
  ┌─────────────────┬──────────────────┐
  │ Effort ≤ 8 hrs  │ Effort > 8 hrs   │
  ↓                 ↓
PM approves    CCB (PM + Architect + Business Owner) meets
  ↓                 ↓
Add to Backlog   Approve / Reject / Defer to Phase 2
                    ↓
              If budget impact > 2% → escalate to Steering Committee
```

**Rule**: After milestone M1 (Requirement Freeze — 15 Oct 2026), every scope change must go through the CCB. No new CRs accepted after Sprint 14 except for legal/security defects.

## 7. Quality Management Plan

| Activity | Frequency | Owner | Criteria |
|---|---|---|---|
| Code Review (Pull Request) | Every PR | 2 developers | ≥ 2 approvals, no blocking comments |
| Static Analysis (SonarQube) | Every commit to `develop` | Automated pipeline | Quality Gate PASS |
| Unit Test | Every build | Developer | Coverage ≥ 80% |
| Automated Integration Test | Nightly | QA Automation | Pass rate ≥ 95% |
| Regression Test | End of each sprint | QA | 100% of P1 test cases pass |
| Performance Test | S8, S12, S15 | QA + DevOps | P95 ≤ 500ms @ 3,000 CCU |
| Security Scan (SAST/DAST) | Weekly | DevOps | 0 High/Critical vulnerabilities |
| 3rd-party Pentest | S15 | Security partner | Report with no remaining High/Critical |
| Sprint Review | End of each sprint | Whole team + Business Owner | Demo accepted |
| Sprint Retrospective | End of each sprint | Whole team | ≥ 2 improvement action items |

## 8. Communication Plan

| Event | Frequency | Participants | Channel | Output |
|---|---|---|---|---|
| Daily Standup | Daily 9:00 | Dev team + QA | Slack Huddle | Jira board update |
| Sprint Planning | Monday of sprint start | Whole team | MS Teams | Sprint Backlog in Jira |
| Sprint Review / Demo | Friday of sprint end | Whole team + Business Owner | MS Teams | Demo minutes |
| Sprint Retrospective | Friday of sprint end | Whole team | Confluence | Action items |
| Weekly Status Report | Every Friday | PM → Sponsor, CTO | Email + Confluence | Progress report |
| Steering Committee | Monthly | Sponsor, CTO, Business Owners, PM | In-person meeting | Resolutions |
| Backlog Refinement | Wednesday mid-sprint | PM, BA, Tech Lead, QA | MS Teams | Estimated backlog |
| Incident Alert | Realtime | On-call | PagerDuty + Slack `#fev3r-alerts` | Incident ticket |

## 9. Source Code Management Strategy (Bitbucket)

**Repository Structure — Workspace `bio-inteltech`**
| Repository | Content |
|---|---|
| `bio-infra` | Terraform IaC, Helm charts, ArgoCD manifests |
| `bio-service-identity` | Auth, RBAC, onboarding, eKYC, family accounts (M01) |
| `bio-service-consult` | Teleconsultation, WebRTC signaling, doctor queue/routing, provider console backend (M02, M06) |
| `bio-service-ehr` | EHR, consult history, document/lab-result uploads (M03) |
| `bio-service-pharmacy` | E-prescription, approved-medicine catalog (M04) |
| `bio-service-delivery` | Medication delivery, courier/logistics integration, order tracking (M05) |
| `bio-service-billing` | Subscription, billing, payment gateways, invoicing (M08) |
| `bio-service-corporate` | Corporate/employer management, health analytics, BI/data platform (M09, M10, M12) |
| `bio-service-crm` | CRM, engagement, WhatsApp/push/email notifications (M11) |
| `bio-service-integration` | HL7/FHIR adapter, media/SFU, payment & claims connectors |
| `bio-web-portal` | React frontend (doctor console, employer dashboard, admin) |
| `bio-web-patient` | React patient web portal |
| `bio-mobile` | Flutter patient app |
| `bio-shared-libs` | Shared libraries (Java) |

**Branching Strategy (Simplified Git Flow)**
```
main ────────●────────────●────────────●──────  (tag: v1.0.0, v1.1.0)
              \          /              \
release/*      ●────────●                ●───
                \      /                /
develop ──●──●───●────●───●──●─────────●───────
           \    /       \    /
feature/BIO-123        feature/BIO-145

hotfix/BIO-999 ──●─── (branched from main, merged back to both main and develop)
```

- `feature/BIO-<ticket-number>-<short-description>` — one branch per User Story
- `bugfix/BIO-<number>` — in-sprint bug fixes
- `hotfix/BIO-<number>` — urgent Production fixes
- `release/R1`, `release/R2`, `release/R3`

**Branch Permissions in Bitbucket**
| Branch | Direct write | PR required | Min approvals | Build must pass |
|---|---|---|---|---|
| `main` | ❌ No one | ✅ | 2 (Tech Lead mandatory) | ✅ |
| `release/*` | ❌ | ✅ | 2 | ✅ |
| `develop` | ❌ | ✅ | 2 | ✅ |
| `feature/*` | ✅ Author | — | — | — |

**Commit Message Convention**
```
BIO-123: feat(corporate) add employee eligibility lookup by employer ID

- Call the employer claims API with 3 retries
- Cache the result in Redis for 24h
```
Format: `<Jira-Key>: <type>(<scope>) <description>` — type ∈ {feat, fix, refactor, docs, test, chore, perf}

## 10. Jira Administration

**Project key**: `BIO` | **Template**: Scrum

**Issue Types & Hierarchy**
```
Initiative (high-level Epic Link — e.g. "Care Platform")
  └── Epic (e.g. BIO-E01 Patient Onboarding & Identity)
        └── Story / Task / Spike
              └── Sub-task
        └── Bug
```

**Story Workflow**
```
Backlog → Ready for Dev → In Progress → Code Review → Ready for QA
   → In QA → ┬→ Done
             └→ Reopened → In Progress
```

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
| Environment Found | Dropdown | DEV / UAT / STAGING / PROD |
| Root Cause | Dropdown | Code / Config / Data / Requirement / Environment / 3rd-party |
| Release | Version | R1 / R2 / R3 |
| Story Points | Number | Fibonacci: 1, 2, 3, 5, 8, 13 |

**Jira Automation Rules**
1. When a Bitbucket PR is created → move the ticket to `Code Review`.
2. When a PR is merged into `develop` → move to `Ready for QA` and assign to the QA lead.
3. When a ticket stays `In Progress` for more than 5 days → comment reminder to the assignee + Slack notification.
4. When a `Blocker` Bug is created → immediately post to Slack `#fev3r-alerts` and tag the Tech Lead.
5. When a sprint ends, any story not `Done` → automatically roll over to the next sprint and apply the `carry-over` label.

## 11. Training Plan

| Audience | Count | Duration | Format | Timing |
|---|---|---|---|---|
| Panel Doctors | 180 | 8 hours | On-shift instructor-led + e-learning | 01–20 Jan 2027 |
| Clinical Support / Triage Nurses | 320 | 12 hours | On-shift instructor-led | 01–20 Jan 2027 |
| Patient Support / Care Coordinators | 95 | 8 hours | Instructor-led | 05–15 Jan 2027 |
| Pharmacists | 60 | 8 hours | Instructor-led | 10–20 Jan 2027 |
| Fulfilment / Logistics Operators | 75 | 6 hours | Instructor-led | 10–20 Jan 2027 |
| Finance / Accounting | 45 | 16 hours | Instructor-led | 20 Feb – 05 Mar 2027 |
| Corporate Onboarding / Account Managers | 40 | 12 hours | Instructor-led | 20 Feb – 05 Mar 2027 |
| HR / People Operations (internal) | 20 | 12 hours | Instructor-led | 25 Feb – 05 Mar 2027 |
| System Administration (IT) | 15 | 40 hours | Hands-on workshop | 15 Mar – 10 Apr 2027 |
| **Total** | **850** | | | |

## 12. Phased Go-live Plan (Phased Rollout)

| Wave | Cohort | Date | Scope | Notes |
|---|---|---|---|---|
| Pilot | Internal staff + invited closed-beta cohort | 31 Jan 2027 | R1 | Parallel run with v1 for 2 weeks |
| Wave 1 | Klang Valley B2C subscribers | 21 Feb 2027 | R1 | |
| Wave 2 | Nationwide B2C subscribers | 20 Mar 2027 | R1 + R2 | Business platform live |
| Wave 3 | Corporate / employer (B2B) accounts | 10 Apr 2027 | Full | |
| Wave 4 | Full v1 user-base migration + app store GA | 25 Apr 2027 | Full | |

## 13. Go/No-Go Criteria per Wave

| # | Criterion | Threshold |
|---|---|---|
| G-01 | Outstanding Critical/High defects | = 0 |
| G-02 | UAT sign-off from Business Owner | Documented |
| G-03 | Data migration reconciliation match | ≥ 99.95% of records |
| G-04 | Performance test meets SLA | P95 ≤ 500ms |
| G-05 | Backup & Rollback plan rehearsed | Executed, with minutes on file |
| G-06 | Users trained | ≥ 95% of relevant staff |
| G-07 | On-call support team ready | ≥ 2 people for the first 5 days |
| G-08 | Monitoring & alerting operational | Verified on PROD |
