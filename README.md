# ISO 9001 & ISO 27001 — Project Management Document Set

A repository of project management documentation standardised against ISO 9001 (Quality Management) and ISO 27001 (Information Security Management).

> ⚠️ **Internal documentation.** This repository contains internal project documents (BRD, SRS, system architecture, API design, test cases, handover). Do not share externally without approval.

---

## Structure

```
Project Management/
├── BIO/      — Project BIO  (FEV3R Platform 2.0 on AWS)
└── BlinX/    — Project BLX  (PACO Platform 3.0 on Microsoft Azure)
```

Each project folder contains 16 documents built on the same framework, numbered by project lifecycle stage.

## Document catalogue (applies to both projects)

| # | Document | Stage |
|---|---|---|
| 00 | README Index | Overview |
| 01 | Project Charter | Initiation |
| 02 | Project Plan | Planning |
| 03 | BRD — Business Requirements Document | Business analysis |
| 04 | SRS — Software Requirements Specification | Requirements analysis |
| 05 | User Stories | Requirements analysis |
| 06 | Architecture Design | Design |
| 07 | API Design | Design |
| 08 | Sprint Board | Execution |
| 09 | Test Plan | Testing |
| 10 | Test Cases | Testing |
| 11 | Bug Report | Testing |
| 12 | Test Summary | Testing |
| 13 | Release Note | Delivery |
| 14 | Deployment Checklist | Delivery |
| 15 | Handover Document | Delivery |

---

## Projects

### BIO — FEV3R Platform 2.0 on AWS

Cloud-native re-platforming and scale-up of the FEV3R telemedicine Healthcare-as-a-Service (HaaS) platform for Bio Inteltech Sdn. Bhd. — serving 300,000+ users across Malaysia, for both consumers (B2C) and corporate employers (B2B).

| Item | Detail |
|---|---|
| Project code | `BIO` |
| Timeline | 01 Sep 2026 – 30 Apr 2027 (8 months, 16 sprints) |
| Budget | USD 2,600,000 |
| Team size | 18 people |
| Delivery model | Hybrid Agile (Scrum + Stage-Gate) |
| Infrastructure | AWS — `ap-southeast-5` (Malaysia), `ap-southeast-1` (Singapore, DR) |
| Core technology | Java 21 / Spring Boot 3.3, React 18 + TypeScript, Flutter, Amazon EKS, Aurora PostgreSQL 16, Amazon MSK |
| Scope | 12 modules (M01–M12) |

📄 [View details](Project%20Management/BIO/00_README_Index.md)

### BLX — PACO Platform 3.0 on Microsoft Azure

Multi-tenant re-platforming of **PACO (Patient And Care Optimiser)** — the Blinx Healthcare SaaS platform for NHS primary care in England — scaling the estate from 180 to 900 GP practices and integrating deeply with EMIS Web and TPP SystmOne.

| Item | Detail |
|---|---|
| Project code | `BLX` |
| Timeline | 01 Sep 2026 – 31 May 2027 (9 months, 18 sprints) |
| Budget | GBP 1,850,000 |
| Team size | 14 people (+ 0.4 FTE Clinical Safety Officer) |
| Delivery model | Hybrid Agile (Scrum + Stage-Gate, with a clinical safety gate at every release) |
| Infrastructure | Microsoft Azure — `UK South` (primary), `UK West` (DR), all data resident in the UK |
| Core technology | .NET 8 (C#) / ASP.NET Core, React 18 + TypeScript, NHS Design System, AKS, PostgreSQL Flexible Server 16, Azure Event Hubs |
| Scope | 12 modules (M01–M12) |

📄 [View details](Project%20Management/BlinX/00_README_Index.md)

---

## Conventions

- **Format:** Markdown (`.md`), UTF-8.
- **File naming:** `<NN>_<Document_Name>.md` — two-digit sequence number following the project lifecycle.
- **Language:** English throughout, for both technical and executive documents.
- **Changes:** every update goes through its own commit, naming the document and the section changed.
