# PROJECT BLX — DOCUMENT SET

**Project BLX — PACO Platform 3.0 on Microsoft Azure**
Cloud-native, multi-tenant re-platforming and scale-up of **PACO (Patient And Care Optimiser)**, the Blinx Healthcare SaaS platform for NHS primary care in England — taking the estate from 180 to 900 GP practices, extending it to neighbourhood partners across health, social care, local government and the VCFSE sector, and integrating deeply with EMIS Web and TPP SystmOne.

---

## 1. Project Information

| Item | Detail |
|---|---|
| Project code | **BLX** *(simulation reference; live Jira project keys: **PACO** and **PAC2** — One PACO)* |
| Timeline | 01 Sep 2026 – 31 May 2027 (9 months, 18 sprints) |
| Budget | GBP 1,850,000 |
| Team size | 14 people (+ a 0.4 FTE Clinical Safety Officer as a governance role) |
| Delivery model | Hybrid Agile (Scrum + Stage-Gate, with a clinical safety gate at every release) |
| Infrastructure | **Amazon Web Services (AWS)** — EMIS data in S3 (`emis-imported`), ETL via AWS Glue, frontend on Elastic Beanstalk, observability via CloudWatch / APM, databases on RDS MySQL *(note: Azure architecture in this doc set is a simulation)* |
| Project management | **Jira Cloud** — project key **`PACO`** — `https://blinxsolutions.atlassian.net` |
| Source control | **GitHub** — organisation `blinxsolutions` (no hyphen); confirmed repos: `NHS-COMMS-HUB-BE`, `nhs-comms-hub-fe`, `nhs-comms-hub-lambda`, `nhs-CommsHubV2Analytics`, `nhs-create-list-lambda` |
| Documentation & Wiki | Confluence — `https://blinxsolutions.atlassian.net/wiki` (spaces: PACO) |
| Owning company | Blinx Solutions Ltd, trading as **Blinx Healthcare** — Warrington, United Kingdom |
| Product website | https://www.blinxhealthcare.com |

## 2. System Scope

**Practice & Patient Access Platform — M01–M07**
| Code | Module |
|---|---|
| M01 | Digital Front Door & Patient Identity (practice-branded entry point, NHS Login, PDS, consent & National Data Opt-Out, capacity rules, accessibility & translation) |
| M02 | Online Consultation & Total Triage (Health Forms, SNOMED-bound structured capture, request classification & routing, red-flag escalation, inherited form library) |
| M03 | RocketBar & Quick Forms (staff toolbar over the clinical system, patient context following, Quick Send, coded in-consultation capture) |
| M04 | Appointment Self-Booking & Care Navigation (self-book and reschedule with no app, intelligent reminders, DNA reduction, waiting list, Care Navigation & Connect) |
| M05 | Virtual Consultation (browser video, web chat, mobile consultation — all coded into the record) |
| M06 | Communications Hub (SMS/email campaigns, email design studio, Quick Send, call & recall, dispatch-time consent evaluation) |
| M07 | Clinical System Interoperability (**IM1 pairing to EMIS Web and TPP SystmOne**, GP Connect, SNOMED CT, guaranteed coded write-back) |

**Neighbourhood & System Platform — M08–M12**
| Code | Module |
|---|---|
| M08 | Real-Time Analytics & Population Health (practice / PCN / Place / ICB dashboards, **module adoption telemetry**, at-risk cohorting, benefit measurement) |
| M09 | Long-Term Condition & Chronic Disease Management (QOF-aligned recall, structured review pathways, automatic recall closure, combined multi-condition invitations) |
| M10 | Neighbourhood Multi-Organisation Workspace (social care, local authority and VCFSE tenants, consent-bounded sharing, onward referral, shared task coordination) |
| M11 | Tenant Administration & Configuration (self-service provisioning, National → ICB → PCN → Practice inheritance, no-code form builder, partial deployment as a first-class state) |
| M12 | National Integration Services (NHS App, NHS Login, PDS, e-RS self-referral, MESH, National Data Opt-Out enforcement, SNOMED CT terminology service) |

## 3. Core Technology

| Layer | Technology (Simulated) | Confirmed Real Stack |
|---|---|---|
| Backend | .NET 8 (C#), ASP.NET Core, 20 microservices | **Node.js + AdonisJS** (MVC framework) confirmed from `NHS-COMMS-HUB-BE` repo (`ace` CLI file, `server.js`, README: `adonis serve --dev`) |
| Frontend | React 18 + TypeScript, NHS Design System | React + **PrimeReact** component library confirmed |
| Patient client | Progressive Web App — **no app download, by design** | Not confirmed |
| Container | Azure Kubernetes Service 1.31, Helm, Argo CD | **AWS Elastic Beanstalk** confirmed (`.ebextensions/` config in repo); Docker (`Dockerfile`, `compose.yaml`) confirmed |
| Databases | Azure Database for PostgreSQL Flexible Server 16 | **AWS RDS MySQL** (Comms Hub), **PostgreSQL** (PR #1657 — `pg_stat_activity`), **Amazon Redshift** (PR PAC2-6940 — analytics) — all confirmed |
| Messaging | Azure Event Hubs Premium / Azure Service Bus | Not confirmed |
| Storage | Azure Blob Storage | **AWS S3** confirmed (`s3://emis-imported/emis_v12/`, `s3://emis-imported/emis_backup/`) |
| ETL / Analytics | Azure Data Explorer, Azure Synapse Analytics | **AWS Glue ETL** confirmed; **Amazon Redshift** confirmed for analytics; S3-based EMIS file ingestion confirmed |
| Clinical integration | **NHS Digital IM1** (EMIS Web, TPP SystmOne), GP Connect (HL7 FHIR), SNOMED CT UK Edition | IM1 (EMIS Web, TPP SystmOne) confirmed from Jira issues |
| National services | NHS Login, NHS CIS2, PDS, NHS App, e-RS, MESH, National Data Opt-Out | Partially confirmed (NHS Login, PDS, National Data Opt-Out referenced in PACO issues) |
| Notifications | GOV.UK Notify, SMS gateway | SMS and email via Comms Hub confirmed; **Google Translate API** confirmed (`google-translate-a6911fb5c060.json` in repo root) |
| CI/CD | GitHub Actions → Azure Container Registry → Argo CD | **AWS CodeBuild** confirmed (`buildspec.yml`, `buildspec_uat.yml` in repo root); GitHub Actions for automated PR promotions between branches |
| Branch strategy | Not specified in simulation | `development` (default) → `pre-prod` → `uat` → `master`; feature branches named `PAC2-XXXX` or `feat/...` |
| Testing | Not specified | **Jest** confirmed (`jest.config.js`, `jest.setup.js` in repo) |
| IaC | Terraform | Not confirmed |
| Observability | Azure Monitor, Application Insights, Managed Prometheus, Managed Grafana | **AWS CloudWatch + APM** confirmed (PACO-2704); per-repo monitors confirmed |
| Security | Azure Front Door + WAF, DDoS Protection, Key Vault | Not confirmed — NOTE: `google-translate-a6911fb5c060.json` (Google service account) committed to repo root (security concern) |
| Identity | Microsoft Entra ID (staff), NHS CIS2, NHS Login | Not confirmed — JWT-based auth confirmed from Jira |

## 4. Document Catalog

| # | Document | ID | Key Content |
|---|---|---|---|
| 01 | [Project Charter](01_Project_Charter.md) | BLX-CHR-001 | Objectives, scope, budget, organisation, high-level risks, success criteria |
| 02 | [Project Plan](02_Project_Plan.md) | BLX-PP-001 | WBS, 18-sprint schedule, resourcing, change management, Git/Jira strategy, training & phased go-live |
| 03 | [BRD](03_BRD.md) | BLX-BRD-001 | As-is analysis, 12 pain points, to-be model, business requirements by MoSCoW, UK/NHS regulatory constraints |
| 04 | [SRS](04_SRS.md) | BLX-SRS-001 | Detailed functional specifications (flows, business rules, exceptions), non-functional requirements, interfaces, data |
| 05 | [User Stories](05_User_Stories.md) | BLX-US-001 | 15 epics, 1,320 story points, acceptance criteria in Gherkin |
| 06 | [Architecture Design](06_Architecture_Design.md) | BLX-ARC-001 | Azure architecture, 20 microservices, event flows, ERD, 8-layer security, DR, cost, 12 ADRs |
| 07 | [API Design](07_API_Design.md) | BLX-API-001 | OpenAPI 3.1, federated auth, detailed endpoints, RFC 9457 error codes, GP Connect/FHIR, webhooks |
| 08 | [Sprint Board](08_Sprint_Board.md) | BLX-SPB-001 | Jira board configuration, sprint backlog, burndown, velocity, standup, retrospective |
| 09 | [Test Plan](09_Test_Plan.md) | BLX-TP-001 | Test strategy, risk matrix, environments, tooling, entry/exit criteria, schedule |
| 10 | [Test Cases](10_Test_Cases.md) | BLX-TC-001 | 1,562 test cases, detailed critical P1 cases, hazard coverage, traceability matrix |
| 11 | [Bug Report](11_Bug_Report.md) | BLX-BUG-001 | 143 defects, root-cause analysis, detailed critical defects, lessons learned |
| 12 | [Test Summary](12_Test_Summary.md) | BLX-TSR-001 | R1 test results, UAT, performance, security, accessibility, write-back assurance, go-live recommendation |
| 13 | [Release Note](13_Release_Note.md) | BLX-RN-R1.0.0 | New features, fixed defects, workflow changes, known issues, roadmap |
| 14 | [Deployment Checklist](14_Deployment_Checklist.md) | BLX-DC-001 | T-7/T-3/T-1 checklists, Go/No-Go, hour-by-hour timeline, rollback (whole release and per tenant) |
| 15 | [Handover Document](15_Handover_Document.md) | BLX-HO-001 | Asset handover, 26 runbooks, knowledge transfer, technical debt, support commitments |

## 5. How to Use This Document Set

**By role**
| You are | Recommended reading |
|---|---|
| Board / Sponsor | 01 → 12 (section 1) → 13 |
| Project Manager | 01 → 02 → 08 → 14 |
| Business Analyst | 03 → 04 → 05 |
| Solution Architect / Tech Lead | 06 → 07 → 04 |
| Developer | 05 → 07 → 06 → 04 |
| QA | 09 → 10 → 11 → 12 |
| **Clinical Safety Officer** | **03 (§7) → 04 (§3, hazard notes) → 10 (§18) → 12 (§3.4, §7) → 14 (§10)** |
| DevOps / Operations | 06 → 14 → 15 |
| NHS assurance / DPO | 03 (§7) → 04 (§5.5) → 12 (§6, §8) → 14 (§10) |
| ICB / commissioning stakeholder | 01 → 12 → 13 |
| Operations handover team | 15 → 06 → 14 |

**By project phase**
```
Initiation   →  01 Project Charter
                02 Project Plan
                    ↓
Analysis     →  03 BRD
                04 SRS
                05 User Stories
                    ↓
Design       →  06 Architecture Design
                07 API Design
                    ↓
Development  →  08 Sprint Board
                    ↓
Testing      →  09 Test Plan
                10 Test Cases
                11 Bug Report
                12 Test Summary
                    ↓
Deployment   →  13 Release Note
                14 Deployment Checklist
                    ↓
Handover     →  15 Handover Document
```

## 6. End-to-End Traceability Chain

Documents are linked by consistent identifier codes, enabling two-way traceability from business requirement to test result — and, for anything with a clinical impact, to the Hazard Log:

```
BR-M07-05   (BRD — business requirement: no clinical write may fail silently)
    ↓
FR-M07-003  (SRS — functional specification: guaranteed coded write-back)
    ↓
BLX-711     (User Story in Jira, 34 SP, Sprint 6)
    ↓
feature/BLX-711-im1-guaranteed-writeback  (GitHub branch)
    ↓
TC-M07-040 → TC-M07-058  (Test cases in Xray, incl. the failover chaos case)
    ↓
HAZ-005     (Hazard Log — "a clinical write is lost silently")
    ↓
BLX-B0091   (Defect found by reconciliation, 14 Dec 2026)
    ↓
BLX-CSCR-R1 (Clinical Safety Case Report — CSO signature)
    ↓
R1.0.0      (Release Note)
```

**The clinical safety chain is what distinguishes this document set from a conventional SDLC set.** Every requirement with a clinical impact carries a Hazard Log reference, every such hazard has named test cases, and no release is approved without a signed Clinical Safety Case Report. The Clinical Safety Officer holds a veto that the Project Manager cannot override.

## 7. The Five Hazards This Project Is Built Around

Reading the document set in order takes a while. If you read nothing else, read this table — it explains most of the design decisions in documents 04, 06, 07, 09, 10 and 14.

| Hazard | Description | Where it is addressed |
|---|---|---|
| **HAZ-001** | A red-flag response is not escalated, and a patient with a time-critical problem waits in a routine queue | FR-M02-003; 47-rule regression on every build; nationally locked rules |
| **HAZ-002** | An action is applied to the wrong patient after a clinical-system context switch | FR-M03-001; context keyed on user *and* workstation; patient identity on every confirm |
| **HAZ-003** | A patient believes they are booked when the clinical system has no appointment | FR-M04-001; API principle API-11; confirmation only on acknowledgement |
| **HAZ-004** | A patient with an urgent need meets a closed front door with no alternative | FR-M01-006; alternative routes always offered; urgent-care banner not configurable off |
| **HAZ-005** | A clinical write is lost silently — the most consequential hazard in the platform | FR-M07-003; durable queue, idempotent replay, dead-lettering, **read-back reconciliation**; ADR-002 |

## 8. Real Jira / GitHub Data (Confirmed 2026-07-29)

The following facts have been confirmed directly from `blinxsolutions.atlassian.net` and the `blinxsolutions` GitHub org (no hyphen):

**Jira**
| Item | Confirmed Value |
|---|---|
| Jira instance | `https://blinxsolutions.atlassian.net` |
| Cloud ID | `d0686fc8-750d-4410-8389-f0971b8d0581` |
| Live project keys | **`PACO`** (operational/older issues, latest PACO-2767) and **`PAC2`** — One PACO (active development, GitHub branches use `PAC2-6903`, `PAC2-6940`) |
| Latest PACO issue | PACO-2767 (April 2026) — Central Liverpool PCN sharing agreement |
| Latest PAC2 issues | PAC2-6903 (merged 2026-07-28), PAC2-6940 (Redshift — open PR) |
| Priority scheme | P1 (Critical), P2 (High), P3 (Medium) — not Highest/High/Medium/Low |
| Active Jira labels | `PACOR2`, `PACO_ANALYTICS`, `PracticeOnboarding`, `TechOnboarding` |
| Confluence wiki | `https://blinxsolutions.atlassian.net/wiki/spaces/PACO` |

**GitHub**
| Item | Confirmed Value |
|---|---|
| GitHub organisation | `blinxsolutions` (no hyphen; `blinx-solutions` returns 404) |
| Primary repo | `NHS-COMMS-HUB-BE` (uppercase; default branch: `development`) |
| Other confirmed repos | `nhs-comms-hub-fe`, `nhs-comms-hub-lambda`, `nhs-CommsHubV2Analytics`, `nhs-create-list-lambda` |
| Backend framework | **Node.js + AdonisJS** — `ace` (AdonisJS CLI), `server.js`, `package.json`; README: `npm i -g @adonisjs/cli && adonis serve --dev` |
| CI/CD | **AWS CodeBuild** — `buildspec.yml` (development), `buildspec_uat.yml` (UAT); `.ebextensions/` for Elastic Beanstalk config |
| Containerisation | `Dockerfile` + `compose.yaml` present in repo root |
| Testing | **Jest** — `jest.config.js`, `jest.setup.js` present |
| Translation | **Google Translate API** — `google-translate-a6911fb5c060.json` service account in repo root |
| Branch strategy | `feature/PAC2-XXXX` → `development` → `pre-prod` → `uat` → `master` |
| PR/branch naming | Jira ticket in branch name (e.g., `PAC2-6903`); PR title contains ticket key |
| Latest merged PR | #1663 — PAC2-6903, merged 2026-07-28 by TaylaWilson |
| Notable open PRs | #1657 — "Set PostgreSQL application_name on database connections" (`pg_stat_activity` — confirms PostgreSQL); PAC2-6940 — "Update redshift database to dev on uat" (confirms Amazon Redshift) |

**Confirmed team (from Jira + GitHub)**
| Handle | Name | Confirmed via |
|---|---|---|
| Mike.Wong | Mike Wong | Jira |
| Hamish.Findlay | Hamish Findlay | Jira |
| Sam.Flanagan | Sam Flanagan | Jira |
| Bala.Inakollu | Bala Inakollu | Jira |
| Emmanuel.Mbole | Emmanuel Mbole | Jira |
| TaylaWilson | Tayla Wilson | GitHub (latest merge, 2026-07-28) |
| Tugberk.Ata | Tugberk Ata | Jira |
| Johnathan.Dyer | Johnathan Dyer | Jira |
| Priscilla.Hancock | Priscilla Hancock | Jira |
| darcio-blinx | Darcio Massala (darcio.massala@blinxsolutions.com) | GitHub commits |
| mustafanawaz01 | Mustafa Nawaz | GitHub PRs |
| peter-doan-solutions | Peter Doan | GitHub PRs |

---

## 9. Content Notes

The company and product facts in this document set — **Blinx Solutions Ltd / Blinx Healthcare** and the **PACO (Patient And Care Optimiser)** platform — are based on public information about the organisation and its product: its founding in 2014 and pivot to health technology in 2018, the October 2022 launch of PACO, its IM1 integration with EMIS Web and TPP SystmOne, its module set (Analytics, Digital Communications, Health Forms, Digital Front Door, Patient Self-Booking, RocketBar, virtual consultation, Care Navigation & Connect), its deployment under an NHS Cheshire & Merseyside ICB primary care pilot independently evaluated by Health Innovation North West Coast, and its published outcomes (26,000+ minutes of staff time saved since February 2023; 100+ days of administration saved by a single health-form campaign; 1,500+ fewer calls in one month across a PCN; a 15% DNA reduction, up to 80% with full adoption of intelligent reminders; a 5% average increase in appointment utilisation). Named individuals — Gareth Bartlett (Co-Founder & CEO), Jonathan Kirby (Co-Founder & Chair) and Michaela Jones (Healthcare Product Lead) — are drawn from public sources; the specific project roles and decisions attributed to them here are part of the simulation, not reported fact.

The SDLC project artifacts — budget figures, schedule dates, sprint/epic/story-point counts, test-case and defect counts, performance measurements, cost estimates and other operational numbers — are a **realistic professional simulation** built on top of the real product. They should be validated against actual internal records before use.

**Technology choices** (Azure, .NET 8, PostgreSQL, the specific service decomposition) are a plausible and internally consistent architecture for this product and these constraints. They are **not** a statement of what Blinx Healthcare actually runs, which is not public.

The following should be reviewed and updated against the current in-force versions at the time of use:

- **NHS assurance standards** — the **Digital Technology Assessment Criteria (DTAC)**, the **Data Security and Protection Toolkit (DSPT)**, **DCB0129** and **DCB0160** clinical risk management, **DCB1605** (Accessible Information Standard), and the **NHS Service Standard**. These change regularly and DTAC in particular has been revised more than once.
- **UK data protection law** — **UK GDPR**, the **Data Protection Act 2018**, the **National Data Opt-Out** operational policy, the **Caldicott Principles**, and the **Records Management Code of Practice**.
- **Medical device regulation** — the **UK Medical Devices Regulations 2002** and current **MHRA guidance on Software as a Medical Device**. Risk R-01 in the Charter turns on where the triage threshold sits, and that guidance is actively evolving.
- **NHS Digital IM1 pairing** terms and interface specifications for EMIS Web and TPP SystmOne, and **GP Connect** specification versions.
- **SNOMED CT UK Edition** release cadence and content.
- **WCAG** version — this set targets **2.2 AA**; check whether a later version applies.
- **GP Contract, PCN DES and QOF** definitions, which change annually and drive the M09 recall logic.
- Azure service versions and software library versions referenced in the technology stack.
- Azure cost estimates — recalculate against current pricing and the regions actually in use (post-go-live run cost ~GBP 12,500/month, **excluding patient SMS**, which is recharged at cost to the commissioner and is discussed in document 06 §10).

---

*This set comprises 15 documents, totaling approximately 275 A4 pages when printed.*
