# PROJECT CHARTER — PROJECT BIO
**FEV3R Platform 2.0 — Cloud-Native Telemedicine Healthcare-as-a-Service on AWS**

| Item | Detail |
|---|---|
| Document ID | BIO-CHR-001 |
| Project code | BIO |
| Document version | v1.0 |
| Issue date | 01 Aug 2026 |
| Owning company | Bio Inteltech Sdn. Bhd. (Reg. No. 1341394-T / 201901032064) |
| Registered address | 27-9, Level 9, Signature Office, Bandar Mid Valley, 59200 Kuala Lumpur, Wilayah Persekutuan, Malaysia |
| Product | FEV3R — Digital Healthcare / Telemedicine (HaaS) |
| Author | Project Manager, Project BIO |
| Approved by | Steering Committee, Bio Inteltech Sdn. Bhd. |
| Status | Approved |

---

## 1. Background & Rationale

Bio Inteltech Sdn. Bhd. operates **FEV3R**, a subscription telemedicine Healthcare-as-a-Service (HaaS) platform providing 24/7 access to MOH-certified, MMC-registered Malaysian doctors via chat, voice, and video, with e-prescription, 500+ approved medicines, and free nationwide medication delivery. FEV3R has served **300,000+ users** and **300,000+ completed consultations** at a **4.9/5** patient rating. The current platform (FEV3R v1) presents the following problems:

1. **Cannot scale**: Legacy FEV3R v1 is a monolith that cannot scale to 300k+ users or absorb the spiky, 24/7 consultation load.
2. **Fragmented data**: Consultation, prescription, delivery, subscription, and EHR data live in separate stores, with no unified patient record.
3. **Compliance gaps**: The current stack has no formal ISO/IEC 27001 or ISO 9001 posture; the privacy policy lacks documented encryption, retention, and breach procedures. The platform must formalize **PDPA 2010**, **MMC virtual-consultation**, and **MOH** compliance.
4. **High infrastructure cost & downtime**: Legacy hosting carries high operating cost and downtime, with no multi-AZ high availability or disaster recovery.
5. **Slow B2B growth**: Employer onboarding and the HR health analytics dashboard are manual; corporate reporting takes days.
6. **Limited observability & release velocity**: The monolith offers limited observability and a slow release cadence.

## 2. Project Objectives

### 2.1. Business Objectives
| # | Objective | KPI | Target |
|---|---|---|---|
| BG-01 | Grow active subscribers | Users | 300,000 → 500,000 |
| BG-02 | Reduce time-to-doctor (consult wait) | Median wait | ≤ 5 minutes, 24/7 |
| BG-03 | Reduce infrastructure TCO | 3-year TCO | ≥ 35% reduction |
| BG-04 | Grow B2B / corporate | Enrolled employees (corporate) | +100% YoY |
| BG-05 | Consult → prescription → delivery fulfilment | Delivery SLA | ≥ 95% within 24h (Klang Valley same-day) |
| BG-06 | Subscription retention | Annual renewal rate | ≥ 80% |
| BG-07 | Patient satisfaction | Rating / CSAT | Maintain ≥ 4.9 / 5 |

### 2.2. Technical Objectives
- Build a microservices platform on **AWS EKS**, achieving an SLA of **99.9%** uptime.
- Achieve health-interoperability standards **HL7 FHIR R4** and **ICD-10**.
- Comply with the **Personal Data Protection Act 2010 (PDPA), Malaysia** and align with **ISO/IEC 27001:2022** and **HIPAA** best practice.
- Deliver API response time **P95 ≤ 500ms** at **3,000 concurrent users**.
- Migrate legacy FEV3R v1 data with **zero clinical-data loss**.

## 3. Scope

### 3.1. In-Scope

**Care Platform (Telemedicine) — M01–M07**
- M01 — Patient Onboarding & Identity (registration, eKYC via MyKad/passport, family accounts, consent)
- M02 — Teleconsultation (24/7 chat/voice/video consults, triage, doctor queue/routing, follow-ups)
- M03 — Electronic Health Records (EHR) (digital health records, consult history, document/lab-result uploads, sharing)
- M04 — E-Prescription & Pharmacy (e-prescribing, 500+ approved medicines catalog, MOH/Poisons Act compliance)
- M05 — Medication Delivery & Fulfilment (nationwide delivery, courier/logistics integration, order tracking)
- M06 — Doctor / Provider Console (doctor workspace, availability & rostering, clinical notes, e-MC / medical certificate)
- M07 — Patient App & Web Portal (iOS/Android/web, booking, results, engagement, family management)

**Business & Corporate Platform — M08–M12**
- M08 — Subscription, Billing & Payments (Premium/Value/Access plans, payment gateways, invoicing, revenue recognition)
- M09 — Corporate / Employer Management (B2B accounts, employee enrolment, contracts, eligibility)
- M10 — Employer Health Analytics Dashboard (workforce health trends, utilization, HR reporting)
- M11 — CRM, Engagement & Notifications (WhatsApp/push/email campaigns, reminders, help center / support)
- M12 — Analytics, BI & Data Platform (data warehouse, executive & operational dashboards, KPI reporting)

**Platform & DevOps**
- AWS infrastructure (Terraform IaC), CI/CD on Bitbucket Pipelines, project management on Jira.
- Data migration from the legacy FEV3R v1 platform (consult, prescription, delivery, subscription, and EHR data).
- User training and a 60-day hypercare period.

### 3.2. Out-of-Scope
| # | Item | Note |
|---|---|---|
| OS-01 | Replacement of hardware medical devices | Integration via HL7 FHIR only |
| OS-02 | AI-assisted clinical triage / diagnosis engine | Planned for Phase 2 |
| OS-03 | AI-assisted medical image analysis | Not applicable — no imaging in FEV3R |
| OS-04 | Corporate office network (LAN/WiFi) upgrades | Owned by internal IT Infrastructure |
| OS-05 | Private insurer claims integration (beyond employer claims) | Phase 2 |
| OS-06 | Additional languages beyond English | — |

## 4. Deliverables

| # | Deliverable | Delivery date |
|---|---|---|
| D-01 | Analysis document set (BRD, SRS, User Stories) | 15 Oct 2026 |
| D-02 | Design documents (Architecture, API, DB, UI/UX) | 30 Oct 2026 |
| D-03 | AWS infrastructure — 3 environments (DEV/UAT/PROD) via Terraform | 15 Oct 2026 |
| D-04 | Release R1.0.0 — Care Platform Core (M01–M05) | 31 Jan 2027 |
| D-05 | Release R2.0.0 — Business Platform Core (M08–M11) | 15 Mar 2027 |
| D-06 | Release R3.0.0 — Full scope (M06, M07, M12) | 10 Apr 2027 |
| D-07 | Test document set & UAT report | 20 Apr 2027 |
| D-08 | Operations documentation, Runbook, Handover | 28 Apr 2027 |
| D-09 | Acceptance & handover record | 30 Apr 2027 |

## 5. Key Milestones

| Milestone | Description | Date |
|---|---|---|
| M0 | Project kick-off | 01 Sep 2026 |
| M1 | Analysis complete & requirements frozen (Requirement Freeze) | 15 Oct 2026 |
| M2 | Architecture design complete & AWS infrastructure ready | 31 Oct 2026 |
| M3 | Go-live R1.0.0 — Care Platform Core (pilot cohort) | 31 Jan 2027 |
| M4 | Go-live R2.0.0 — Business Platform Core | 15 Mar 2027 |
| M5 | Go-live R3.0.0 — Full scope | 10 Apr 2027 |
| M6 | UAT complete & acceptance | 20 Apr 2027 |
| M7 | Full production rollout & operations handover | 30 Apr 2027 |
| M8 | End of Hypercare | 30 Jun 2027 |

## 6. Budget

Total project budget: **USD 2,600,000**.

| Line item | Budget (USD) | % |
|---|---:|---:|
| Project staff (18 FTE × 8 months) | 1,700,000 | 65.4% |
| AWS infrastructure (build phase) | 160,000 | 6.2% |
| Software licenses (Jira, Bitbucket, Atlassian, Figma, test tools, WebRTC/media, WhatsApp API) | 120,000 | 4.6% |
| Compliance & security (HL7/FHIR consulting, 3rd-party pentest, PDPA/MOH/ISO 27001 advisory) | 180,000 | 6.9% |
| Training & documentation | 90,000 | 3.5% |
| Data migration (legacy FEV3R v1 → v2) | 100,000 | 3.8% |
| Contingency (10%) | 250,000 | 9.6% |
| **TOTAL** | **2,600,000** | **100%** |

*Estimated post-go-live AWS run cost: ~USD 18,000 / month.*

## 7. Project Organization

### 7.1. Steering Committee
| Role | Person | Responsibility |
|---|---|---|
| Project Sponsor | Adlan Hercus — CEO, Bio Inteltech Sdn. Bhd. | Approve budget, resolve executive-level blockers |
| Business Owner — Clinical/Medical | Dr. Sashidharan Janisein — Medical Director | Sign off clinical/medical business requirements |
| CTO / Technology Owner | Thomas Askew — Chief Technology Officer | Approve architecture and security |
| Business Owner — Commercial (B2C/B2B) | VP, Commercial | Sign off subscription, corporate, and analytics requirements |

### 7.2. Core Team
| Role | Count | Note |
|---|---|---|
| Project Manager | 1 | PM, Project BIO |
| Business Analyst | 2 | 1 Care/Clinical, 1 Commercial |
| Solution Architect / Tech Lead | 1 | |
| Backend Developer (Java/Spring Boot) | 4 | |
| Frontend Developer (React + TypeScript) | 3 | |
| Mobile Developer (Flutter) | 2 | |
| DevOps / Cloud Engineer (AWS) | 1 | |
| QA Engineer | 3 | 1 Automation, 2 Manual |
| UI/UX Designer | 1 | |
| **Total** | **18** | |

### 7.3. RACI Matrix (summary)
| Activity | Sponsor | PM | BA | Architect | Dev | QA | DevOps | Business Owner |
|---|---|---|---|---|---|---|---|---|
| Approve Charter | A | R | C | C | I | I | I | C |
| Elicit & freeze requirements | I | A | R | C | I | C | I | C |
| Architecture design | I | A | C | R | C | I | C | I |
| Development | I | A | C | C | R | I | C | I |
| Testing & UAT | I | A | C | I | C | R | I | C |
| Production deployment | C | A | I | C | C | C | R | I |
| Acceptance | A | R | C | I | I | C | I | R |

*R = Responsible, A = Accountable, C = Consulted, I = Informed*

## 8. High-Level Risks

| ID | Risk | P | I | Level | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | Change in MMC/MOH virtual-consultation or e-prescription regulations mid-project | High | High | 🔴 | Design compliance rules as configurable templates, not hard-coded; monitor MMC/MOH advisories monthly | BA Care/Clinical |
| R-02 | Legacy FEV3R v1 data (consults, EHR, prescriptions) corrupted or lost during migration | Med | Very High | 🔴 | 3 dry-run cycles, checksum reconciliation, keep v1 read-only for 12 months | Tech Lead |
| R-03 | Doctors/providers resist new console workflows | High | Med | 🟠 | Change-management program, recruit 15 "champion users", train by shift roster | PM |
| R-04 | AWS cost overrun due to sub-optimal design | Med | Med | 🟡 | Enable AWS Budgets + Cost Anomaly Detection, FinOps review each sprint, use Savings Plans | DevOps |
| R-05 | Performance SLA missed at 3,000 concurrent users | Med | High | 🟠 | Performance testing from Sprint 8, not deferred to project end | QA Lead |
| R-06 | Patient health data (PHI) breach | Low | Very High | 🟠 | KMS encryption at-rest + TLS 1.3 in-transit, WAF, GuardDuty, 3rd-party pentest before go-live | Architect |
| R-07 | Payment gateway / courier-logistics partners slow to provide integration docs | High | Med | 🟠 | Contractual integration-support SLAs, prepare mock/sandbox integrations | PM |
| R-08 | Shortage of Java/Spring engineers with healthcare experience | Med | Med | 🟡 | Sign a backup contract with an outsourcing partner | PM |

## 9. Assumptions & Constraints

**Assumptions**
- A-01: Business Owners commit at least 8 hours/week to project activities.
- A-02: Managed AWS network connectivity and third-party API endpoints (WhatsApp, payment gateways, courier partners) meet availability requirements with redundancy.
- A-03: Legacy FEV3R v1 data can be extracted from database backups / exports.
- A-04: WebRTC media (SFU) and courier-logistics providers support the required integration standards and APIs.
- A-05: AWS region `ap-southeast-5` (Malaysia) is approved for patient data residency, with disaster recovery in `ap-southeast-1` (Singapore).

**Constraints**
- C-01: Maximum budget of USD 2,600,000; overruns beyond 5% require Steering Committee approval.
- C-02: Full go-live before 30 Apr 2027 to align with the new fiscal year.
- C-03: No interruption of live consultation service exceeding 4 hours during any cutover.
- C-04: All source code must reside in the Bio Inteltech Bitbucket Cloud workspace (`bio-inteltech`); no personal repositories.
- C-05: Patient data must not be copied to DEV/UAT environments without anonymization.

## 10. Success Criteria

| # | Criterion | Acceptance threshold |
|---|---|---|
| SC-01 | All Must-Have requirements (MoSCoW) implemented | 100% |
| SC-02 | No Critical/High defects at go-live | 0 Critical, 0 High |
| SC-03 | UAT pass rate | ≥ 95% of test cases |
| SC-04 | Uptime during 60-day hypercare | ≥ 99.9% |
| SC-05 | Actual spend vs. approved budget | ≤ 105% of approved budget |
| SC-06 | End-user satisfaction (CSAT) after 60 days | ≥ 4.0 / 5.0 |
| SC-07 | Medication delivery fulfilment SLA | ≥ 95% within 24h |

## 11. Governance Channels & Tooling

| Purpose | Tool | Note |
|---|---|---|
| Work, sprint & backlog management | **Jira Software Cloud** — Project key `BIO` | Scrum board, 2-week sprints |
| Source code management | **Bitbucket Cloud** — Workspace `bio-inteltech` | Trunk-based / lightweight Git Flow |
| CI/CD | **Bitbucket Pipelines** → Amazon ECR → ArgoCD | GitOps |
| Documentation & Wiki | **Confluence** — Space `BIO` | |
| Defect management | **Jira** — Issue type `Bug` | Integrated with Zephyr Scale |
| Test-case management | **Zephyr Scale for Jira** | |
| UI/UX design | **Figma** | |
| Communication | **Slack** (`#fev3r-dev`, `#fev3r-alerts`) + MS Teams for meetings | |
| Operations monitoring | **Amazon CloudWatch + Prometheus + Grafana + PagerDuty** | |

## 12. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Project Sponsor | Adlan Hercus — CEO | ____________ | ___ ___ 2026 |
| CTO / Technology Owner | Thomas Askew — CTO | ____________ | ___ ___ 2026 |
| Business Owner — Clinical/Medical | Dr. Sashidharan Janisein — Medical Director | ____________ | ___ ___ 2026 |
| Project Manager | PM, Project BIO | ____________ | ___ ___ 2026 |
