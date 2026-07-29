# PROJECT CHARTER — PROJECT BLX
**PACO Platform 3.0 — Cloud-Native Neighbourhood Health Platform for NHS Primary Care on Microsoft Azure**

| Item | Detail |
|---|---|
| Document ID | BLX-CHR-001 |
| Project code | BLX |
| Document version | v1.0 |
| Issue date | 03 Aug 2026 |
| Owning company | Blinx Solutions Ltd, trading as **Blinx Healthcare** (registered in England & Wales — company number to be confirmed against Companies House) |
| Registered address | Warrington, Cheshire, United Kingdom |
| Product | **PACO** — Patient And Care Optimiser (SaaS for NHS Primary Care) |
| Website | https://www.blinxhealthcare.com |
| Author | Project Manager, Project BLX |
| Approved by | Steering Committee, Blinx Solutions Ltd |
| Status | Approved |

---

## 1. Background & Rationale

Blinx Solutions Ltd was founded in **2014** delivering business applications, and in **2018** made a strategic pivot into health technology in partnership with primary care providers. Its flagship product **PACO (Patient And Care Optimiser)** launched in **October 2022** as a cloud-based SaaS platform for NHS primary care in England.

PACO is a *wrap-around* platform: rather than replacing the clinical system of record, it integrates deeply with **EMIS Web** and **TPP/SystmOne** via **NHS Digital IM1** pairing, reading from and writing to the clinical record, interrogating and booking appointment books, posting consultation notes, and filing **SNOMED CT**-coded data. It brings together Analytics, Digital Communications, Health Forms, Digital Front Door, Patient Self-Booking, and virtual/mobile consultations behind a single staff toolbar (**RocketBar**).

Published outcomes from live deployments include **26,000+ minutes of staff time saved** since February 2023, **over 100 days of administration time saved** from a single health-form campaign, **1,500+ fewer inbound telephone calls in one month across a single PCN**, a **15% reduction in DNA (Did Not Attend) rates** (up to **80%** where intelligent reminders and self-rescheduling are fully adopted), and a **5% average increase in appointment utilisation**.

PACO is now deployed at scale — including an **NHS Primary Care Pilot led by NHS Cheshire and Merseyside ICB**, independently evaluated by **Health Innovation North West Coast** — and is live at both EMIS and TPP/SystmOne practices. That scale has exposed the limits of the current platform (PACO v2):

1. **Single-tenant scaling ceiling**: PACO v2 was designed around the individual GP practice. Onboarding an ICB with several hundred practices requires largely manual tenant provisioning and cannot support system-level (PCN / Place / ICB) aggregation.
2. **Uneven adoption and no adoption telemetry**: The independent evaluation found adoption across Cheshire and Merseyside "progressed steadily but unevenly", with variation in pace, staff confidence and depth of use. The platform cannot currently measure module-level adoption per practice, so support cannot be targeted.
3. **Interoperability limited to practice boundaries**: Integration is per-practice and per-clinical-system. Neighbourhood working across health, social care, local government and VCFSE organisations — the direction of travel for NHS neighbourhood health — is not supported.
4. **Assurance burden repeats per deployment**: DTAC, DSPT, DCB0129/DCB0160 and IG evidence are re-assembled for each new ICB. There is no single, versioned assurance and clinical-safety evidence base tied to releases.
5. **Analytics are descriptive, not proactive**: Reporting shows what happened. Population health management — identifying at-risk patients and proactively managing long-term conditions — requires a cohorting and call/recall engine PACO v2 does not have.
6. **Release velocity and observability**: Limited end-to-end observability across the IM1 integration boundary makes failed writes to the clinical record hard to detect and slow to diagnose, and constrains release cadence.

## 2. Project Objectives

### 2.1. Business Objectives
| # | Objective | KPI | Target |
|---|---|---|---|
| BG-01 | Grow the live practice estate | GP practices live on PACO | 180 → 900 |
| BG-02 | Enable ICB-scale onboarding | Time to provision a new practice tenant | ≤ 2 working days (from ~10) |
| BG-03 | Reduce avoidable practice workload | Staff minutes saved per practice per week | ≥ 600 minutes |
| BG-04 | Reduce inbound telephone demand | Inbound call volume per practice | ≥ 25% reduction |
| BG-05 | Reduce wasted appointment capacity | DNA rate | ≥ 20% reduction; appointment utilisation +5pp |
| BG-06 | Deepen adoption, not just deployment | Practices using ≥ 4 modules weekly | ≥ 70% of live practices |
| BG-07 | Support neighbourhood working | Non-GP organisations (social care / local authority / VCFSE) onboarded | ≥ 120 |
| BG-08 | Retain the practice estate | Annual tenant renewal rate | ≥ 92% |

### 2.2. Technical Objectives
> **Infrastructure note**: The simulation below references Azure. The real PACO platform runs on **AWS** (S3, Elastic Beanstalk, RDS MySQL, CloudWatch, AWS Glue). Update infrastructure specifics to AWS equivalents when using this document operationally.

- Build a multi-tenant microservices platform achieving an SLA of **99.9%** uptime during core NHS hours (08:00–18:30 Mon–Fri) and 99.5% out of hours.
- Achieve and maintain **NHS DTAC** conformance, **DSP Toolkit "Standards Met"**, **DCB0129** clinical risk management with a named Clinical Safety Officer, and **Cyber Essentials Plus**.
- Certify the ISMS to **ISO/IEC 27001:2022** and the QMS to **ISO 9001:2015**.
- Deliver bi-directional **IM1** integration to EMIS Web and TPP SystmOne with **≥ 99.5% successful writes** to the clinical record, plus **GP Connect**, **NHS Login**, **PDS**, and **NHS App** integration.
- Deliver API response time **P95 ≤ 400 ms** at **5,000 concurrent staff and patient sessions**.
- Meet **WCAG 2.2 AA** and the **NHS Service Standard** on all patient-facing journeys.
- Migrate all PACO v2 practice tenants with **zero loss of clinically coded data**.

## 3. Scope

### 3.1. In-Scope

**Practice & Patient Access Platform — M01–M07**
- M01 — Digital Front Door & Patient Identity (practice-branded entry point, NHS Login, no-app-download access, PDS demographics match, accessibility & multi-language translation)
- M02 — Online Consultation & Total Triage (Health Forms capture, clinical vs administrative request routing, urgency triage, capacity switch-off / overflow rules)
- M03 — RocketBar & Quick Forms (staff toolbar over the clinical system, Quick Send, in-consultation mobile data capture, SNOMED CT coding written back to the record)
- M04 — Appointment Self-Booking & Care Navigation (self-book and self-reschedule without an app, intelligent reminders, DNA reduction, Care Navigation & Connect onward routing across PCN, community and VCFSE services)
- M05 — Virtual Consultation (video consultation, web chat, mobile consultation — all coded into the patient record)
- M06 — Communications Hub (SMS/email campaigns, email design studio, Quick Send, call & recall, waiting-list management, translation)
- M07 — Clinical System Interoperability (IM1 pairing to EMIS Web and TPP SystmOne, GP Connect, SNOMED CT, document filing, appointment-book read/write)

**Neighbourhood & System Platform — M08–M12**
- M08 — Real-Time Analytics & Population Health (practice / PCN / Place / ICB dashboards, access and utilisation metrics, at-risk cohorting)
- M09 — Long-Term Condition & Chronic Disease Management (structured review pathways, QOF-aligned recall, automated campaigns and waiting lists)
- M10 — Neighbourhood Multi-Organisation Workspace (shared working across health, social care, local government and VCFSE; referral into non-clinical services; consent-bounded record sharing)
- M11 — Tenant Administration & Configuration (self-service onboarding of practices/PCNs/ICBs, branding, form builder, rota and capacity configuration, adoption telemetry)
- M12 — National Integration Services (NHS App integration, NHS Login, PDS, e-RS self-referral, MESH, National Data Opt-Out enforcement)

**Platform & DevOps**
- AWS infrastructure (Elastic Beanstalk, S3, RDS, Glue, Redshift, CloudWatch), CI/CD on AWS CodeBuild (`buildspec.yml`), project management on Jira.
- Tenant and data migration from PACO v2 (practices, forms, templates, campaigns, audit history).
- NHS assurance evidence pack (DTAC, DSPT, DCB0129 Clinical Safety Case Report & Hazard Log, IG, penetration test).
- User training and a 60-day hypercare period.

### 3.2. Out-of-Scope
| # | Item | Note |
|---|---|---|
| OS-01 | Replacement of EMIS Web or TPP SystmOne as the clinical system of record | PACO wraps around the incumbent system; it does not replace it |
| OS-02 | AI-assisted clinical diagnosis or autonomous triage decisions | Phase 2; would change the MHRA SaMD classification (see R-01) |
| OS-03 | Secondary care (acute trust) and hospital PAS integration | Phase 2 — primary and community care only |
| OS-04 | Community pharmacy dispensing and prescribing (EPS) | Phase 2 |
| OS-05 | Deployment outside England (Scotland, Wales, Northern Ireland) | Different national systems and assurance regimes |
| OS-06 | Native iOS / Android applications | Deliberate — "no app download" is a core PACO design principle; delivered as a PWA |
| OS-07 | Blinx Solutions' non-healthcare business applications | Separate product line |

## 4. Deliverables

| # | Deliverable | Delivery date |
|---|---|---|
| D-01 | Analysis document set (BRD, SRS, User Stories) | 23 Oct 2026 |
| D-02 | Design documents (Architecture, API, DB, UI/UX to NHS Design System) | 06 Nov 2026 |
| D-03 | Azure infrastructure — 4 environments (DEV/TEST/UAT/PROD) via Terraform | 23 Oct 2026 |
| D-04 | Release R1.0.0 — Access & Communications Core (M01–M04, M06, M07) | 20 Feb 2027 |
| D-05 | Release R2.0.0 — Neighbourhood & Analytics (M05, M08, M10, M11) | 10 Apr 2027 |
| D-06 | Release R3.0.0 — Full scope (M09, M12) | 15 May 2027 |
| D-07 | Test document set & UAT report | 22 May 2027 |
| D-08 | NHS assurance pack — DTAC, DSPT, DCB0129 CSCR + Hazard Log, pentest report | 30 Apr 2027 |
| D-09 | Operations documentation, Runbooks, Handover | 28 May 2027 |
| D-10 | Acceptance & handover record | 31 May 2027 |

## 5. Key Milestones

| Milestone | Description | Date |
|---|---|---|
| M0 | Project kick-off | 01 Sep 2026 |
| M1 | Analysis complete & requirements frozen (Requirement Freeze) | 23 Oct 2026 |
| M2 | Architecture design complete & Azure landing zone ready | 06 Nov 2026 |
| M3 | Go-live R1.0.0 — Access & Communications Core (pilot cohort) | 20 Feb 2027 |
| M4 | Go-live R2.0.0 — Neighbourhood & Analytics | 10 Apr 2027 |
| M5 | NHS assurance pack complete (DTAC / DSPT / DCB0129 / pentest) | 30 Apr 2027 |
| M6 | Go-live R3.0.0 — Full scope | 15 May 2027 |
| M7 | UAT complete & acceptance | 22 May 2027 |
| M8 | Full estate rollout & operations handover | 31 May 2027 |
| M9 | End of Hypercare | 31 Jul 2027 |

## 6. Budget

Total project budget: **GBP 1,850,000**.

| Line item | Budget (GBP) | % |
|---|---:|---:|
| Project staff (14 FTE × 9 months) | 1,180,000 | 63.8% |
| Azure infrastructure (build phase, 4 environments) | 110,000 | 5.9% |
| Software licences (Jira, GitHub Enterprise, Figma, test tooling, WebRTC/media, SMS & GOV.UK Notify) | 85,000 | 4.6% |
| NHS assurance, compliance & security (DTAC/DSPT advisory, DCB0129 Clinical Safety Officer, IM1 Pairing Agreement & conformance-testing fees, CHECK-scheme penetration test, ISO 27001 & ISO 9001 certification) | 175,000 | 9.5% |
| Training & documentation | 75,000 | 4.1% |
| Data & tenant migration (PACO v2 → v3) | 60,000 | 3.2% |
| Contingency | 165,000 | 8.9% |
| **TOTAL** | **1,850,000** | **100%** |

*Estimated post-go-live Azure run cost at 900 practices: ~GBP 12,500 / month.*

## 7. Project Organization

### 7.1. Steering Committee
| Role | Person | Responsibility |
|---|---|---|
| Project Sponsor | Gareth Bartlett — Co-Founder & CEO, Blinx Solutions Ltd | Approve budget, resolve executive-level blockers |
| Board Chair | Jonathan Kirby — Co-Founder & Chair | Board oversight, investor and commercial assurance |
| Business Owner — Product / Clinical | Michaela Jones — Healthcare Product Lead | Sign off primary care product and clinical workflow requirements |
| CTO / Technology Owner | Chief Technology Officer, Blinx Solutions Ltd | Approve architecture and security |
| Clinical Safety Officer (CSO) | Appointed clinician (DCB0129) | Own the Clinical Safety Case Report and Hazard Log; clinical safety sign-off at every release gate |
| NHS Customer Representative | Digital Primary Care Lead, NHS Cheshire & Merseyside ICB | Represent the commissioning ICB; sign off deployment readiness |

### 7.2. Core Team
| Role | Count | Note |
|---|---|---|
| Project Manager | 1 | PM, Project BLX |
| Business Analyst | 2 | 1 Clinical / Primary Care, 1 Platform / Commercial |
| Solution Architect / Tech Lead | 1 | |
| Backend Developer (Node.js / AdonisJS) | 3 | *Simulation listed .NET 8 / C#; real repo `NHS-COMMS-HUB-BE` uses Node.js + AdonisJS* |
| Frontend Developer (React + TypeScript) | 3 | |
| DevOps / Cloud Engineer (AWS) | 1 | *Simulation listed Azure; real stack is AWS* |
| QA Engineer | 2 | 1 Automation, 1 Manual |
| UI/UX Designer (NHS Design System) | 1 | |
| **Total** | **14** | |
| *Clinical Safety Officer* | *0.4 FTE* | *Governance role — not counted in the 14; reports to the Steering Committee, not the PM* |

### 7.3. RACI Matrix (summary)
| Activity | Sponsor | PM | BA | Architect | Dev | QA | DevOps | CSO | Business Owner |
|---|---|---|---|---|---|---|---|---|---|
| Approve Charter | A | R | C | C | I | I | I | C | C |
| Elicit & freeze requirements | I | A | R | C | I | C | I | C | C |
| Architecture design | I | A | C | R | C | I | C | C | I |
| Clinical hazard assessment (DCB0129) | I | C | C | C | C | C | I | R/A | C |
| Development | I | A | C | C | R | I | C | I | I |
| Testing & UAT | I | A | C | I | C | R | I | C | C |
| NHS assurance evidence (DTAC/DSPT) | I | A | C | R | I | C | R | C | I |
| Production deployment | C | A | I | C | C | C | R | C | I |
| Acceptance | A | R | C | I | I | C | I | C | R |

*R = Responsible, A = Accountable, C = Consulted, I = Informed*

## 8. High-Level Risks

| ID | Risk | P | I | Level | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | Triage / prioritisation features cross the MHRA threshold for Software as a Medical Device (SaMD), triggering UKCA conformity assessment | Med | Very High | 🔴 | Keep all triage logic clinician-configured and non-autonomous (no automated clinical decision); obtain a written regulatory classification opinion before Sprint 6; re-review at each release gate | CSO + Architect |
| R-02 | The NHS Digital **IM1 Pairing Agreement** and conformance testing for the new architecture are delayed, blocking EMIS/SystmOne integration | High | Very High | 🔴 | Start the IM1 pairing application in Sprint 0, ahead of build; maintain the existing v2 pairing as an interim path; build against the IM1 sandbox from Sprint 3 | Tech Lead |
| R-03 | Uneven practice adoption repeats at scale — practices deploy but do not use the platform | High | High | 🔴 | Build module-level adoption telemetry (M11) into R1, not R3; fund a phased adoption playbook and per-practice digital champions; ICB-level adoption dashboard reviewed monthly | Business Owner |
| R-04 | PACO v2 tenant migration corrupts practice-configured forms, templates or coded audit history | Med | Very High | 🟠 | 3 dry-run cycles with per-tenant reconciliation; keep v2 read-only for 12 months; migrate in practice-sized batches with rollback per tenant | Tech Lead |
| R-05 | DTAC / DSPT / DCB0129 evidence is incomplete at the assurance gate, blocking ICB deployment | Med | High | 🟠 | Treat assurance as a tracked workstream from Sprint 0, not a pre-go-live task; Hazard Log maintained every sprint; DSPT self-assessment reviewed quarterly | CSO |
| R-06 | Patient data breach or inappropriate cross-organisation record access in the neighbourhood workspace (M10) | Low | Very High | 🟠 | Consent-bounded access model with National Data Opt-Out enforcement; Key Vault + TLS 1.3; immutable audit; CHECK-scheme penetration test before go-live | Architect |
| R-07 | Performance SLA missed at 900 practices / 5,000 concurrent sessions, particularly on IM1 write throughput | Med | High | 🟠 | Performance testing from Sprint 8 rather than at project end; IM1 write queue with back-pressure and replay; per-tenant rate limiting | QA Lead |
| R-08 | Azure cost overrun from sub-optimal multi-tenant design | Med | Med | 🟡 | Azure Budgets + Cost Anomaly Detection; FinOps review each sprint; Reserved Instances and AKS spot node pools for non-production | DevOps |
| R-09 | Shortage of .NET engineers with NHS primary care integration experience in a 14-person team | Med | Med | 🟡 | Back-up contract with a UK development partner; pair-programming and documented IM1 integration patterns to avoid single points of knowledge | PM |
| R-10 | Clinical system supplier (EMIS / TPP) changes the IM1 interface or partner terms mid-project | Med | High | 🟠 | Abstract all clinical-system access behind an internal adapter (M07) so a supplier change is contained to one service; monitor supplier partner bulletins monthly | Architect |

## 9. Assumptions & Constraints

**Assumptions**
- A-01: The Business Owner and Clinical Safety Officer commit at least 8 hours/week to project activities.
- A-02: NHS Digital grants the IM1 Pairing Agreement (Bulk, Transactional and Patient Facing Services interfaces) covering the v3 architecture by 30 Nov 2026.
- A-03: PACO v2 tenant configuration and audit history can be extracted from production database backups and exports.
- A-04: NHS Cheshire & Merseyside ICB continues to sponsor the pilot cohort and provides access to pilot practices for UAT.
- A-05: All patient and staff data remains resident in the UK — Azure **UK South** primary, **UK West** for disaster recovery.
- A-06: Participating practices remain on supported versions of EMIS Web / TPP SystmOne throughout the project.

**Constraints**
- C-01: Maximum budget of GBP 1,850,000; overruns beyond 5% require Steering Committee approval.
- C-02: Full go-live before 31 May 2027 to align with the NHS financial year and the ICB commissioning cycle.
- C-03: No interruption to patient-facing access (Digital Front Door) exceeding 2 hours during core NHS hours for any cutover; cutovers are scheduled at weekends.
- C-04: No release may be deployed to production without written clinical safety sign-off from the CSO.
- C-05: All source code must reside in the Blinx GitHub organisation (`blinxsolutions` — no hyphen); no personal repositories.
- C-06: Patient data must never be copied into DEV/TEST/UAT environments; all non-production data is synthetic or irreversibly pseudonymised.
- C-07: Patient-facing journeys must pass a WCAG 2.2 AA accessibility audit before go-live.

## 10. Success Criteria

| # | Criterion | Acceptance threshold |
|---|---|---|
| SC-01 | All Must-Have requirements (MoSCoW) implemented | 100% |
| SC-02 | No Critical/High defects at go-live | 0 Critical, 0 High |
| SC-03 | UAT pass rate | ≥ 95% of test cases |
| SC-04 | Uptime during 60-day hypercare (core NHS hours) | ≥ 99.9% |
| SC-05 | Actual spend vs. approved budget | ≤ 105% of approved budget |
| SC-06 | Practice staff satisfaction (CSAT) after 60 days | ≥ 4.0 / 5.0 |
| SC-07 | IM1 clinical-record write success rate | ≥ 99.5% |
| SC-08 | NHS assurance | DTAC conformant, DSPT "Standards Met", DCB0129 CSCR signed, Cyber Essentials Plus held |
| SC-09 | Accessibility | WCAG 2.2 AA audit passed with no outstanding A or AA issues |
| SC-10 | Tenant migration completeness | 100% of v2 tenants migrated, ≥ 99.99% record reconciliation |

## 11. Governance Channels & Tooling

| Purpose | Tool | Note |
|---|---|---|
| Work, sprint & backlog management | **Jira Software Cloud** — Project keys **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) — `https://blinxsolutions.atlassian.net` | Scrum board, 2-week sprints |
| Source code management | **GitHub** — Organisation `blinxsolutions` (no hyphen); key repos: `NHS-COMMS-HUB-BE`, `nhs-comms-hub-fe`, `nhs-comms-hub-lambda`, `nhs-CommsHubV2Analytics`, `nhs-create-list-lambda` | Branch model: `development` → `pre-prod` → `uat` → `master`; PR branches named `PAC2-XXXX` |
| CI/CD | **AWS CodeBuild** — `buildspec.yml` (dev), `buildspec_uat.yml` (UAT); Elastic Beanstalk for deployment | |
| Documentation & Wiki | **Confluence** — Space `PACO` — `https://blinxsolutions.atlassian.net/wiki/spaces/PACO` | |
| Defect management | **Jira** — Issue type `Bug`; priority scheme: P1/P2 (High)/P3 (Medium) | |
| Test-case management | **Xray for Jira** | |
| Clinical safety | **Hazard Log** (Confluence register, versioned per release) | Owned by the CSO under DCB0129 |
| UI/UX design | **Figma** — NHS Design System component library | |
| Communication | **Microsoft Teams** (`Project BLX`, `#blx-alerts`) | |
| Operations monitoring | **AWS CloudWatch + APM + PagerDuty** *(simulation referenced Azure Monitor + Application Insights; real stack confirmed as CloudWatch/APM)* | |

## 12. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Project Sponsor | Gareth Bartlett — Co-Founder & CEO | ____________ | ___ ___ 2026 |
| Board Chair | Jonathan Kirby — Co-Founder & Chair | ____________ | ___ ___ 2026 |
| CTO / Technology Owner | Chief Technology Officer | ____________ | ___ ___ 2026 |
| Business Owner — Product / Clinical | Michaela Jones — Healthcare Product Lead | ____________ | ___ ___ 2026 |
| Clinical Safety Officer | Appointed CSO (DCB0129) | ____________ | ___ ___ 2026 |
| Project Manager | PM, Project BLX | ____________ | ___ ___ 2026 |
