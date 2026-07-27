# PROJECT BIO — DOCUMENT SET

**Project BIO — FEV3R Platform 2.0 on AWS**
Cloud-native re-platforming and scale-up of the FEV3R telemedicine Healthcare-as-a-Service (HaaS) platform for Bio Inteltech Sdn. Bhd. — serving 300,000+ users across Malaysia and delivering better primary care to both consumers (B2C) and corporate employers (B2B).

---

## 1. Project Information

| Item | Detail |
|---|---|
| Project code | **BIO** |
| Timeline | 01 Sep 2026 – 30 Apr 2027 (8 months, 16 sprints) |
| Budget | USD 2,600,000 |
| Team size | 18 people |
| Delivery model | Hybrid Agile (Scrum + Stage-Gate) |
| Infrastructure | **AWS** — `ap-southeast-5` (Malaysia, primary), `ap-southeast-1` (Singapore, DR) |
| Project management | **Jira Cloud** — project key `BIO` |
| Source control | **Bitbucket Cloud** — workspace `bio-inteltech` |
| Documentation & Wiki | Confluence — space `BIO` |

## 2. System Scope

**Care Platform (Telemedicine) — M01–M07**
| Code | Module |
|---|---|
| M01 | Patient Onboarding & Identity (registration, eKYC, family accounts, consent) |
| M02 | Teleconsultation (24/7 chat/voice/video, triage, doctor queue/routing, follow-ups) |
| M03 | Electronic Health Records (EHR) — digital health records, consult history, document/lab-result uploads, sharing |
| M04 | E-Prescription & Pharmacy (e-prescribing, 500+ approved medicines, MOH/Poisons Act compliance) |
| M05 | Medication Delivery & Fulfilment (nationwide delivery, courier/logistics integration, order tracking) |
| M06 | Doctor / Provider Console (doctor workspace, availability & rostering, clinical notes, e-MC) |
| M07 | Patient App & Web Portal (iOS/Android/web, booking, results, engagement, family management) |

**Business & Corporate Platform — M08–M12**
| Code | Module |
|---|---|
| M08 | Subscription, Billing & Payments (Premium/Value/Access plans, payment gateways, invoicing, revenue recognition) |
| M09 | Corporate / Employer Management (B2B accounts, employee enrolment, contracts, eligibility) |
| M10 | Employer Health Analytics Dashboard (workforce health trends, utilization, HR reporting) |
| M11 | CRM, Engagement & Notifications (WhatsApp/push/email campaigns, reminders, help center / support) |
| M12 | Analytics, BI & Data Platform (data warehouse, executive & operational dashboards, KPI reporting) |

## 3. Core Technology

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.3, microservices |
| Frontend | React 18 + TypeScript, Ant Design 5 |
| Mobile | Flutter |
| Real-time consult | WebRTC + managed SFU media server (Amazon Chime SDK / Twilio-style), secure messaging |
| Container | Amazon EKS 1.31, Helm, ArgoCD (GitOps), Istio |
| Databases | Aurora PostgreSQL 16, ElastiCache Redis, OpenSearch, Redshift |
| Messaging | Amazon MSK (Kafka 3.7) |
| Storage | Amazon S3 (Intelligent-Tiering, Object Lock for clinical/audit records) |
| Payments | Stripe + Malaysian gateways (FPX / iPay88 / Billplz) |
| Notifications | WhatsApp Business API, Firebase Cloud Messaging, Amazon SES/SNS |
| CI/CD | Bitbucket Pipelines → Amazon ECR → ArgoCD |
| IaC | Terraform |
| Observability | CloudWatch, Prometheus, Grafana, OpenTelemetry, X-Ray, PagerDuty |
| Security | WAF, Shield, KMS, Secrets Manager, GuardDuty, Security Hub |
| Identity / auth | Keycloak (OIDC/OAuth 2.0) |
| Health interoperability | HL7 FHIR R4, ICD-10 |

## 4. Document Catalog

| # | Document | ID | Key Content |
|---|---|---|---|
| 01 | [Project Charter](01_Project_Charter.md) | BIO-CHR-001 | Objectives, scope, budget, organization, high-level risks, success criteria |
| 02 | [Project Plan](02_Project_Plan.md) | BIO-PP-001 | WBS, 16-sprint schedule, resourcing, change management, Git/Jira strategy, training & go-live plan |
| 03 | [BRD](03_BRD.md) | BIO-BRD-001 | As-is analysis, 12 pain points, To-Be model, business requirements by MoSCoW, regulatory constraints |
| 04 | [SRS](04_SRS.md) | BIO-SRS-001 | Detailed functional specifications (flows, business rules, exceptions), non-functional requirements, interfaces, data |
| 05 | [User Stories](05_User_Stories.md) | BIO-US-001 | 15 epics, 1,455 story points, acceptance criteria in Gherkin |
| 06 | [Architecture Design](06_Architecture_Design.md) | BIO-ARC-001 | AWS architecture, 20 microservices, Kafka event flows, ERD, 7-layer security, DR, cost, 10 ADRs |
| 07 | [API Design](07_API_Design.md) | BIO-API-001 | OpenAPI 3.1, OAuth2/JWT auth, detailed endpoints, RFC 9457 error codes, HL7 FHIR/webhooks |
| 08 | [Sprint Board](08_Sprint_Board.md) | BIO-SPB-001 | Jira board configuration, sprint backlog, burndown, velocity, standup, retrospective |
| 09 | [Test Plan](09_Test_Plan.md) | BIO-TP-001 | Test strategy, risk matrix, environments, tooling, entry/exit criteria, schedule |
| 10 | [Test Cases](10_Test_Cases.md) | BIO-TC-001 | 1,847 test cases, detailed critical P1 cases, traceability matrix |
| 11 | [Bug Report](11_Bug_Report.md) | BIO-BUG-001 | 161 defects, root-cause analysis, detailed critical defects, lessons learned |
| 12 | [Test Summary](12_Test_Summary.md) | BIO-TSR-001 | R1 test results, UAT, performance, security, data migration, go-live recommendation |
| 13 | [Release Note](13_Release_Note.md) | BIO-RN-R1.0.0 | New features, fixed defects, process changes, known issues, roadmap |
| 14 | [Deployment Checklist](14_Deployment_Checklist.md) | BIO-DC-001 | T-7/T-3/T-1 checklists, Go/No-Go, hour-by-hour deployment timeline, rollback |
| 15 | [Handover Document](15_Handover_Document.md) | BIO-HO-001 | Asset handover, 28 runbooks, knowledge transfer, technical debt, support commitments |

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
| DevOps / Operations | 06 → 14 → 15 |
| Operations Handover Team | 15 → 06 → 14 |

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

Documents are linked by consistent identifier codes, enabling two-way traceability from business requirement to test result:

```
BR-M05-01   (BRD — business requirement: nationwide medication delivery SLA)
    ↓
FR-M05-001  (SRS — functional specification)
    ↓
BIO-501     (User Story in Jira)
    ↓
feature/BIO-501-medication-delivery-tracking  (Bitbucket branch)
    ↓
TC-M05-001 → TC-M05-022  (Test cases in Zephyr)
    ↓
BIO-B0142   (Bug if a defect is found)
    ↓
R1.0.0      (Release Note)
```

## 7. Content Notes

The company and product facts in this document set — Bio Inteltech Sdn. Bhd. and the FEV3R telemedicine platform — are based on real public information about the organization and its product.

The SDLC project artifacts (budget figures, schedule dates, sprint/epic/story-point counts, test-case and bug counts, and other operational numbers) are a **realistic professional simulation** built on top of the real product. They should be validated against actual internal records before use.

The following should be reviewed and updated against the current in-force versions at the time of use:

- Regulatory references — **PDPA 2010 (Malaysia)**, **Telemedicine Act 1997**, the **Malaysian Medical Council (MMC) Advisory on Virtual Consultation**, **Poisons Act 1952**, the **Private Healthcare Facilities and Services Act 1998 (Act 586)**, **MFRS/IFRS**, and **ISO/IEC 27001:2022** and **ISO 9001:2015** — as healthcare, data-protection, and accounting rules change frequently.
- Cross-border data-transfer conditions and data-residency requirements under PDPA (patient data hosted in AWS Malaysia `ap-southeast-5`; DR in Singapore `ap-southeast-1`).
- Versions of AWS services and software libraries referenced in the technology stack.
- AWS cost estimates — recalculate against current pricing and the actual regions in use (post-go-live run cost ~USD 18,000/month).

---

*This set comprises 15 documents, totaling approximately 260 A4 pages when printed.*
