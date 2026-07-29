# ARCHITECTURE DESIGN DOCUMENT — PROJECT BLX (PACO PLATFORM 3.0)

| Item | Detail |
|---|---|
| Document ID | BLX-ARC-001 |
| Version | v1.0 |
| Issue date | 06/11/2026 |
| Author | Solution Architect / Tech Lead — Project BLX |
| Approved by | Chief Technology Officer, Blinx Solutions Ltd |
| Clinical safety review | Clinical Safety Officer (DCB0129) — 05/11/2026 |

---

> **Real infrastructure notice (confirmed 2026-07-29)**: This document describes a simulated Azure architecture. The live PACO platform is confirmed as follows — replace all Azure references accordingly:
> - **Backend**: Node.js + **AdonisJS** (not .NET 8 / C# as simulated); repo `blinxsolutions/NHS-COMMS-HUB-BE`
> - **Infrastructure**: **AWS** — S3 for EMIS file ingestion (`s3://emis-imported/`), AWS Glue for ETL, Elastic Beanstalk for hosting (`.ebextensions/`), RDS MySQL (Comms Hub), PostgreSQL (`pg_stat_activity` confirmed — PR #1657), Amazon Redshift (analytics — PR PAC2-6940), CloudWatch + APM for observability
> - **CI/CD**: AWS CodeBuild (`buildspec.yml`, `buildspec_uat.yml`) — not GitHub Actions → Azure Container Registry → Argo CD
> - **Branch strategy**: `development` (default) → `pre-prod` → `uat` → `master`; PR branches named `PAC2-XXXX`
> - **Jira**: Active development project key **`PAC2`** (One PACO); operational/older issues in **`PACO`**; both at `https://blinxsolutions.atlassian.net`
> - **Translation**: Google Translate API (service account `google-translate-a6911fb5c060.json` — security review advised)
> - All Azure service names (AKS, Event Hubs, Service Bus, Front Door, Key Vault, Azure Monitor, Application Insights) are simulated; replace with AWS equivalents when using this document operationally.

---

## 1. Architecture Principles

| # | Principle | Explanation |
|---|---|---|
| AP-01 | **The clinical system of record stays authoritative** | PACO wraps EMIS Web / TPP SystmOne and never becomes a parallel patient record. Any clinically significant fact is written back and coded. No architectural decision may create a PACO-only clinical truth |
| AP-02 | **No clinical write is ever lost** | The write-back path is a durable, idempotent, acknowledged, reconciled queue — not a synchronous API call. This is the single most safety-critical property of the system (Hazard HAZ-005) |
| AP-03 | **Tenant isolation is enforced at the data layer** | Every query is bounded by tenant at the persistence layer, not by application-level filtering. A missing filter must fail, not leak |
| AP-04 | **Patient data protection is a design input, not a review step** | Every decision is assessed against UK GDPR, DTAC, DSPT and the Caldicott Principles before performance or cost |
| AP-05 | **Microservices aligned to business domains (bounded context)** | Each service owns its own data and never reads another service's schema |
| AP-06 | **Event-driven integration between domains** | Asynchronous communication over Event Hubs between access, clinical-integration and analytics domains, reducing tight coupling |
| AP-07 | **Infrastructure as Code (IaC)** | 100% of cloud resources are provisioned through IaC (Terraform or AWS CDK/CloudFormation); manual changes in PROD are prohibited |
| AP-08 | **Graceful degradation, never a closed door** | A failure in a supporting service must never prevent a patient from asking for help. Work is queued and replayed |
| AP-09 | **All data stays in the UK** | No processing, support access, logging or backup outside UK-region AWS infrastructure |
| AP-10 | **Observability by design** | Every service emits structured logs, metrics and traces from day one. Integration health is a first-class, practice-visible signal |
| AP-11 | **Open and national standards over proprietary ones** | SNOMED CT, HL7 FHIR (GP Connect), OpenAPI, OpenTelemetry, NHS Design System |
| AP-12 | **Continuous cost optimisation** | FinOps review every sprint; reserved instances for steady workloads, spot node pools for non-production |

## 2. High-Level Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              USERS & CLIENTS                                  │
│  Patient PWA      │  Staff Web App   │  RocketBar      │  PCN / ICB Console  │
│  (React, NHS      │  (React)         │  (toolbar over  │  (React)            │
│   Design System)  │                  │   EMIS / TPP)   │                     │
└────────┬──────────────────┬──────────────────┬──────────────────┬───────────┘
         │ HTTPS            │ HTTPS            │ HTTPS/WSS        │ HTTPS
         ▼                  ▼                  ▼                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  Azure Front Door Premium  →  Azure WAF (OWASP + rate limit)                  │
│  →  Azure DDoS Network Protection  →  TLS 1.3                                 │
└────────┬──────────────────────────────────────────────────┬──────────────────┘
         │                                                   │
         ▼                                                   ▼
┌────────────────────────┐                     ┌──────────────────────────────┐
│  Azure Blob + Front Door│                    │  Azure API Management        │
│  (Static assets / PWA)  │                    │  + Entra ID / CIS2 / NHS      │
│                         │                    │    Login token validation     │
└─────────────────────────┘                    └──────────────┬───────────────┘
                                                               │
                            ┌──────────────────────────────────▼────────────────────┐
                            │        VNet 10.30.0.0/16  (UK South — primary)        │
   ┌────────────────────────┴───────────────────────────────────────────────────┐   │
   │  Ingress Subnet (3 AZ) — App Gateway / AKS ingress, NAT Gateway,           │   │
   │                          Azure Bastion (JIT only)                          │   │
   └────────────────────────┬───────────────────────────────────────────────────┘   │
                            ▼                                                        │
   ┌────────────────────────────────────────────────────────────────────────────┐   │
   │  Private App Subnets (3 AZ) — Azure Kubernetes Service 1.31                 │   │
   │                                                                             │   │
   │   ┌─────────────── Namespace: paco-access ─────────────────────┐           │   │
   │   │ identity-service   │ frontdoor-service  │ consent-service   │           │   │
   │   │ forms-service      │ triage-service     │ rocketbar-bff     │           │   │
   │   │ appointment-service│ navigation-service │ consult-service   │           │   │
   │   │ comms-service                                              │           │   │
   │   └────────────────────────────────────────────────────────────┘           │   │
   │                                                                             │   │
   │   ┌─────────────── Namespace: paco-clinical ───────────────────┐           │   │
   │   │ clinical-integration-service  │ writeback-service          │           │   │
   │   │ terminology-service                                        │           │   │
   │   └────────────────────────────────────────────────────────────┘           │   │
   │                                                                             │   │
   │   ┌─────────────── Namespace: paco-system ────────────────────┐            │   │
   │   │ analytics-service │ cohort-service │ neighbourhood-service │            │   │
   │   │ tenancy-service   │ national-gateway-service               │            │   │
   │   └────────────────────────────────────────────────────────────┘           │   │
   │                                                                             │   │
   │   ┌─────────────── Namespace: paco-platform ──────────────────┐            │   │
   │   │ audit-service │ notification-service                       │            │   │
   │   │ patient-bff   │ staff-bff                                  │            │   │
   │   └────────────────────────────────────────────────────────────┘           │   │
   │                                                                             │   │
   │   Istio service mesh add-on (internal mTLS)  │  Node autoscaling            │   │
   └────────────────────────┬────────────────────────────────────────────────────┘   │
                            ▼                                                        │
   ┌────────────────────────────────────────────────────────────────────────────┐   │
   │  Private Data Subnets (3 AZ) — all reached via Private Endpoints            │   │
   │                                                                             │   │
   │  Azure Database for      Azure Cache      Azure Event Hubs   Azure Service  │   │
   │  PostgreSQL Flex 16      for Redis        Premium (Kafka     Bus Premium    │   │
   │  (zone-redundant HA      Premium P2 ×2    protocol)          (write-intent  │   │
   │   + 2 read replicas)                                          queue)        │   │
   │                                                                             │   │
   │  Azure Data Explorer          Azure AI Search        Azure Synapse          │   │
   │  (real-time analytics &       (patient / service     Analytics              │   │
   │   adoption telemetry)          directory search)     (warehouse)            │   │
   └────────────────────────────────────────────────────────────────────────────┘   │
                            │                                                        │
                            ▼                                                        │
   ┌────────────────────────────────────────────────────────────────────────────┐   │
   │  Azure Blob Storage                                                         │   │
   │  paco-documents-prod (Hot→Cool→Archive)  │  paco-forms-prod                 │   │
   │  paco-audit-prod (immutable, WORM)       │  paco-backup-prod (GRS)          │   │
   └────────────────────────────────────────────────────────────────────────────┘   │
                                                                                     │
   ┌────────────────────────────────────────────────────────────────────────────┐   │
   │  MONITORING & SECURITY                                                      │   │
   │  Azure Monitor │ Application Insights │ Managed Prometheus + Grafana        │   │
   │  OpenTelemetry │ PagerDuty │ Microsoft Sentinel (SIEM)                      │   │
   │  Defender for Cloud │ Key Vault (Managed HSM) │ Entra ID │ Azure Policy     │   │
   └────────────────────────────────────────────────────────────────────────────┘   │
                            └──────────────────────────────────────────────────────┘
                                          │
        ┌─────────────────────────────────┼──────────────────────────────┐
        │ Cross-region replication        │  National & clinical systems │
        ▼                                 ▼                              ▼
┌───────────────────────┐   ┌────────────────────────┐   ┌───────────────────────┐
│  DR Region: UK West    │   │  EMIS Web  (IM1)       │   │  NHS Login / CIS2     │
│  PostgreSQL geo-replica│   │  TPP SystmOne (IM1)    │   │  PDS / NHS App        │
│  Blob GRS              │   │  GP Connect (FHIR)     │   │  e-RS / MESH / NDOO   │
│  Minimal AKS pre-warmed│   │                        │   │  SNOMED CT terminology│
│  Strategy: Warm Standby│   └────────────────────────┘   └───────────────────────┘
└───────────────────────┘
```

## 3. Microservices Decomposition

| Service | Bounded Context | Language | Own Database (schema) | Events Emitted |
|---|---|---|---|---|
| `identity-service` | Staff & patient authentication, roles, organisation membership, support elevation | .NET 8 | `identity` | `UserCreated`, `RoleChanged`, `SupportElevationGranted` |
| `tenancy-service` | Tenant provisioning, ODS lookup, configuration hierarchy, module enablement | .NET 8 | `tenancy` | `TenantCreated`, `TenantActivated`, `ModuleEnabled`, `ConfigChanged` |
| `frontdoor-service` | Digital Front Door orchestration, tenant/branding resolution, capacity rules | .NET 8 | `frontdoor` | `FrontDoorOpened`, `CapacityRuleTriggered`, `SubmissionStarted` |
| `consent-service` | Consent, communication preference, National Data Opt-Out, Accessible Information Standard | .NET 8 | `consent` | `ConsentGranted`, `ConsentWithdrawn`, `OptOutEvaluated` |
| `forms-service` | Form definitions & versions, no-code builder, submissions, attachments | .NET 8 | `forms` | `FormPublished`, `SubmissionCreated`, `AttachmentUploaded` |
| `triage-service` | Request classification, routing rules, red-flag rule engine | .NET 8 | `triage` | `RequestClassified`, `RedFlagTriggered`, `RequestRouted` |
| `rocketbar-bff` | Staff toolbar backend-for-frontend, patient context resolution | .NET 8 | *(no store)* | `ContextResolved`, `QuickSendIssued` |
| `appointment-service` | Self-booking, cancel/reschedule, reminders, waiting list, DNA metrics | .NET 8 | `appointment` | `SlotBooked`, `BookingCancelled`, `ReminderSent`, `DnaRecorded` |
| `navigation-service` | Care Navigation & Connect, ICB service directory, onward referral | .NET 8 | `navigation` | `PatientNavigated`, `ReferralRaised`, `ReferralOutcomeReceived` |
| `consult-service` | Video consultation & web chat lifecycle, WebRTC signalling, transcripts | .NET 8 | `consult` | `SessionStarted`, `SessionEnded`, `TranscriptClosed` |
| `comms-service` | Campaigns, email design studio, Quick Send, call & recall, benefit measurement | .NET 8 | `comms` | `CampaignApproved`, `CampaignDispatched`, `RecipientExcluded` |
| `clinical-integration-service` | **IM1 adapters (EMIS Web, TPP SystmOne), GP Connect, capability metadata** | .NET 8 | `clinical` | `RecordRead`, `AppointmentBookRead`, `CapabilityChanged` |
| `writeback-service` | **Write-intent queue, idempotent replay, retry, dead-letter, reconciliation** | .NET 8 | `writeback` | `WriteIntentQueued`, `WriteAcknowledged`, `WriteFailed` |
| `terminology-service` | SNOMED CT UK Edition concept resolution, release management, impact analysis | .NET 8 | `terminology` | `TerminologyReleasePromoted`, `ConceptInactivated` |
| `analytics-service` | Real-time practice/PCN/Place/ICB dashboards, module adoption telemetry, benefit reporting | .NET 8 | ADX (read) | — (consumer) |
| `cohort-service` | Cohort definition, population health, at-risk identification, LTC recall pathways | .NET 8 | `cohort` | `CohortResolved`, `RecallWaveGenerated`, `RecallClosed` |
| `neighbourhood-service` | Multi-organisation workspace, sharing agreements, consent-bounded views, shared tasks | .NET 8 | `neighbourhood` | `AgreementCreated`, `SharedViewAccessed`, `SharedTaskAssigned` |
| `national-gateway-service` | NHS Login, PDS, NHS App, e-RS, MESH, National Data Opt-Out | .NET 8 | `national` | `IdentityVerified`, `DemographicsResolved`, `SelfReferralSubmitted` |
| `audit-service` | Immutable audit capture and retrieval, including cross-organisation access | .NET 8 | ADX + Blob (WORM) | — (consumer) |
| `notification-service` | GOV.UK Notify, SMS gateway, email dispatch, delivery receipts | .NET 8 | `notification` | `MessageDispatched`, `DeliveryReceiptReceived` |

**Total: 20 microservices.**

> `patient-bff` and `staff-bff` (.NET 8 minimal APIs) sit at the edge as backend-for-frontend aggregators for the patient PWA and the staff web application. They hold no persistent store.

**Data strategy**: each service owns a dedicated schema within a shared PostgreSQL Flexible Server cluster (database-per-service at the schema level, not the instance level). This is a deliberate trade-off between service independence and operating cost at 900 tenants; a service is split into its own cluster once it exceeds ~3,000 TPS. `writeback-service` is the first candidate — its throughput grows fastest with estate size.

**Tenant isolation**: every tenant-scoped table carries a non-nullable `tenant_id` and is protected by PostgreSQL **row-level security** policies bound to a session-level tenant claim set by the data-access layer from the caller's token. An application query that omits the tenant predicate returns zero rows rather than another tenant's data. This is verified on every build by the automated isolation suite (BLX-002 Scenario 3).

## 4. Event-Driven Architecture

### 4.1. Event Hubs Topics (Azure Event Hubs Premium, Kafka protocol)

| Topic | Partitions | Retention | Producer | Primary Consumers |
|---|---|---|---|---|
| `paco.frontdoor.events` | 12 | 7 days | frontdoor-service | analytics-service, audit-service |
| `paco.forms.events` | 24 | 7 days | forms-service | triage-service, writeback-service, analytics-service |
| `paco.triage.events` | 12 | 7 days | triage-service | appointment-service, navigation-service, comms-service, analytics-service |
| `paco.appointment.events` | 24 | 7 days | appointment-service | comms-service, writeback-service, cohort-service, analytics-service |
| `paco.consult.events` | 12 | 7 days | consult-service | writeback-service, analytics-service |
| `paco.comms.events` | 24 | 30 days | comms-service | writeback-service, analytics-service, audit-service |
| `paco.consent.events` | 12 | 90 days | consent-service | comms-service, neighbourhood-service, cohort-service, audit-service |
| `paco.clinical.reads` | 12 | 3 days | clinical-integration-service | audit-service, analytics-service |
| `paco.clinical.acknowledgements` | 24 | 30 days | writeback-service | forms-service, appointment-service, comms-service, analytics-service |
| `paco.cohort.events` | 12 | 30 days | cohort-service | comms-service, analytics-service |
| `paco.neighbourhood.events` | 12 | 90 days | neighbourhood-service | navigation-service, audit-service |
| `paco.tenancy.events` | 6 | 90 days | tenancy-service | all services (configuration propagation) |
| `paco.adoption.telemetry` | 24 | 30 days | all services | analytics-service |
| `paco.audit.events` | 24 | 30 days | all services | audit-service |
| `paco.notification.requests` | 12 | 3 days | all services | notification-service |
| `paco.dlq.*` | 3 | 30 days | — | Support team (manual handling) |

**The clinical write path deliberately does not use Event Hubs.** Write intents are carried on **Azure Service Bus Premium** with sessions, per-message dead-lettering, duplicate detection and scheduled delivery — see §4.3.

### 4.2. Example Event Flow — From Patient Request to Coded Clinical Record

```
[frontdoor-service] Patient completes a Health Form
     │ publish: SubmissionCreated { submissionId, tenantId, nhsNumber, formVersionId }
     ▼
[paco.forms.events]
     ├──► [triage-service] Classify + evaluate red-flag rules + route
     │       │ publish: RequestClassified { submissionId, class, queue, ruleId, ruleSetVersion }
     │       ▼
     │    [paco.triage.events]
     │       ├──► [appointment-service] Issue a self-booking link if the rule outcome says so
     │       │       │ publish: SlotBooked { bookingId, clinicalSystemRef }   (patient books)
     │       │       ▼
     │       │    [paco.appointment.events] ──► [comms-service] Confirmation + reminders
     │       │
     │       ├──► [navigation-service] Offer onward routing to PCN / community / VCFSE
     │       └──► [comms-service] Notify the patient of the expected response time
     │
     └──► [writeback-service] Enqueue write intents (Service Bus, not Event Hubs)
             │   • coded form answers (SNOMED CT)
             │   • readable form document
             │   • communication entry for the acknowledgement message
             ▼
          [sb-queue: clinical-write-intents]  ── session key = nhsNumber (preserves per-patient order)
             │
             ▼
          [clinical-integration-service] IM1 adapter → EMIS Web / TPP SystmOne
             │ on success: publish WriteAcknowledged { intentId, clinicalSystemRef }
             │ on failure: retry ×5 (exponential back-off) → dead-letter → PagerDuty
             ▼
          [paco.clinical.acknowledgements]
             ├──► [forms-service]     Mark the submission as filed to the record
             ├──► [analytics-service] Update integration health & write success rate
             └──► [audit-service]     Record the write and its acknowledgement
```

### 4.3. Consistency & Delivery Guarantees

| Mechanism | Applied to |
|---|---|
| **Transactional Outbox** | Every service that writes to its DB and publishes an event writes to an `outbox` table in the same transaction; a CDC shipper publishes to Event Hubs. No event is emitted for a transaction that rolled back |
| **Idempotency key on every write intent** | `writeback-service` and every consumer deduplicate by key (Redis, TTL 7 days). A replay after failover cannot duplicate an entry in a patient's record (BR-98) |
| **Service Bus sessions keyed by NHS Number** | Guarantees that write intents for the same patient are applied in order, so a later amendment can never overtake the entry it amends |
| **Duplicate detection window (Service Bus, 1 hour)** | Second line of defence against duplicate submission of the same intent |
| **Retry policy** | 5 attempts with exponential back-off over 30 minutes for transient failures; **zero retries** for structural rejections, which fail fast and alert (FR-M07-003 E01) |
| **Dead-letter queue + reconciliation** | Any intent that exhausts retries is dead-lettered, alerted and retained. A daily reconciliation job compares intents to acknowledgements and raises a ticket on any gap |
| **Saga (choreography)** | Reschedule flow: cancel → book → confirm, with a compensating re-book if the new booking fails, so the patient never loses their original appointment (BR-57) |
| **Event versioning** | Azure Schema Registry, BACKWARD compatibility |

## 5. Database Design

### 5.1. Condensed ERD — Access & Request Domain

```
┌────────────────┐        ┌────────────────────┐       ┌──────────────────┐
│    tenant      │1      *│  form_definition   │1     *│  form_version    │
├────────────────┤────────├────────────────────┤───────├──────────────────┤
│ id (PK)        │        │ id (PK)            │       │ id (PK)          │
│ ods_code (UQ)  │        │ tenant_id (FK)     │       │ definition_id(FK)│
│ name           │        │ parent_definition  │       │ version_no       │
│ type           │        │  (inheritance)     │       │ schema (jsonb)   │
│ (practice/PCN/ │        │ scope              │       │ snomed_bindings  │
│  ICB/partner)  │        │ (national/ICB/PCN/ │       │ redflag_rules    │
│ parent_id (FK) │        │  practice)         │       │ clinical_approver│
│ branding(jsonb)│        │ clinical           │       │ approved_at      │
│ modules(jsonb) │        └────────────────────┘       │ published_at     │
│ status         │                                      │ immutable        │
└───────┬────────┘                                      └────────┬─────────┘
        │1                                                        │1
        │*                                                        │*
┌───────▼────────┐        ┌────────────────────┐       ┌─────────▼────────┐
│    patient     │1      *│  form_submission   │1     1│ triage_decision  │
├────────────────┤────────├────────────────────┤───────├──────────────────┤
│ id (PK)        │        │ id (PK)            │       │ id (PK)          │
│ paco_ref (UQ)  │        │ tenant_id (FK)     │       │ submission_id(FK)│
│ nhs_number*(UQ)│        │ patient_id (FK)    │       │ classification   │
│ full_name*     │        │ form_version_id(FK)│       │ (clinical/admin/ │
│ dob*           │        │ answers (jsonb)*   │       │  urgent)         │
│ postcode*      │        │ identity_assurance │       │ queue            │
│ mobile*        │        │ status             │       │ rule_id          │
│ email*         │        │ redflag_triggered  │       │ ruleset_version  │
│ language_pref  │        │ submitted_at       │       │ decided_at       │
│ ais_needs      │        └─────────┬──────────┘       └──────────────────┘
└───────┬────────┘                  │1
        │1                          │*
        │*                 ┌────────▼─────────┐
┌───────▼────────┐         │   attachment     │
│ consent_record │         ├──────────────────┤
├────────────────┤         │ id (PK)          │
│ id (PK)        │         │ submission_id(FK)│
│ patient_id (FK)│         │ blob_key         │
│ organisation_id│         │ content_type     │
│ consent_type   │         │ retention_until  │
│ purpose        │         └──────────────────┘
│ version        │
│ granted_at     │
│ withdrawn_at   │
│ channel        │
└────────────────┘

* = field encrypted at the application layer (field-level encryption)
```

### 5.2. Condensed ERD — Clinical Integration & Neighbourhood Domain

```
┌──────────────────────┐        ┌───────────────────────┐
│  clinical_pairing    │1      *│  write_intent         │
├──────────────────────┤────────├───────────────────────┤
│ id (PK)              │        │ id (PK)               │
│ tenant_id (FK)       │        │ tenant_id (FK)        │
│ clinical_system      │        │ idempotency_key (UQ)  │
│ (EMIS / TPP)         │        │ session_key (nhs_no)* │
│ interface_types      │        │ intent_type           │
│ (bulk/txn/pfs)       │        │ (coded_obs / document │
│ capabilities (jsonb) │        │  / consultation /     │
│ status               │        │  communication)       │
│ last_success_at      │        │ payload (jsonb)*      │
│ last_failure_at      │        │ snomed_codes[]        │
└──────────────────────┘        │ state                 │
                                │ (QUEUED/IN_FLIGHT/    │
┌──────────────────────┐        │  ACKNOWLEDGED/FAILED/ │
│  reconciliation_run  │        │  QUARANTINED)         │
├──────────────────────┤        │ attempt_count         │
│ id (PK)              │        │ clinical_system_ref   │
│ run_date             │        │ queued_at             │
│ intents_checked      │        │ acknowledged_at       │
│ unacknowledged       │        │ last_error            │
│ ticket_ref           │        └───────────────────────┘
└──────────────────────┘

┌──────────────────────┐        ┌───────────────────────┐        ┌──────────────────┐
│  sharing_agreement   │1      *│   sharing_consent     │       *│  shared_access   │
├──────────────────────┤────────├───────────────────────┤────────├──────────────────┤
│ id (PK)              │        │ id (PK)               │        │ id (PK)          │
│ practice_tenant_id   │        │ agreement_id (FK)     │        │ consent_id (FK)  │
│ partner_tenant_id    │        │ patient_id (FK)       │        │ accessed_by      │
│ data_categories[]    │        │ granted_at            │        │ organisation_id  │
│ purpose              │        │ withdrawn_at          │        │ categories_seen[]│
│ lawful_basis         │        │ evidence_note         │        │ purpose          │
│ valid_from / until   │        │ status                │        │ accessed_at      │
└──────────────────────┘        └───────────────────────┘        │ lawful_basis     │
                                                                  │ (immutable)      │
                                                                  └──────────────────┘
```

### 5.3. Key Database Design Decisions

| # | Decision | Rationale |
|---|---|---|
| DB-01 | **Azure Database for PostgreSQL Flexible Server 16** with zone-redundant HA | Automatic failover across availability zones, read replicas for analytics, geo-replica for DR, and mature row-level security for tenant isolation |
| DB-02 | **Row-level security bound to a session tenant claim** on every tenant-scoped table | Tenant isolation fails closed. A developer who forgets a `WHERE tenant_id = …` gets zero rows, never another practice's data (AP-03) |
| DB-03 | Partition `form_submission`, `write_intent`, `message`, `shared_access` and `audit` tables by month | The largest table (`write_intent`) reaches ~12.4 million rows/year; partition pruning keeps queries and retention purges fast |
| DB-04 | Use `jsonb` for form `schema`, `answers`, `payload` and tenant `branding` | Form structures are tenant-defined and versioned; they cannot be modelled as fixed columns |
| DB-05 | No cross-schema foreign keys between services | Preserves service independence; referential integrity is enforced at the application and event layer |
| DB-06 | Field-level encryption via Key Vault-managed keys for `nhs_number`, `dob`, `full_name`, `postcode`, contact details, submission `answers` and write-intent `payload` | Even a database administrator cannot read patient content. Required for the DSPT and DTAC data-protection criteria |
| DB-07 | `write_intent` retains its acknowledgement and error history for 24 months hot, then Blob for 10 years | This table is the evidence base for the safety claim "no clinical write is lost". It is integration assurance data, not transient state |
| DB-08 | Audit written to **Azure Data Explorer** (hot, queryable, 12 months) + **immutable Blob (WORM)** for the statutory period | Write-heavy, read-light; immutability is required for DSPT, UK GDPR and cross-organisation access evidence |
| DB-09 | Dedicated read replica for `analytics-service` and `cohort-service` | Isolates population-health and dashboard load from the patient-facing transactional path |
| DB-10 | EF Core migrations only, each with a mandatory rollback script | No manual schema changes in any environment |
| DB-11 | **No clinically significant fact is stored only in PACO** | Enforced by design review: every new clinical field must declare its write-back intent type or be rejected (AP-01, DC-09) |

## 6. Security Design

### 6.1. Defence in Depth

```
Layer 1 — Network edge   : Azure Front Door Premium → Azure WAF (OWASP rules +
                            rate limiting per tenant) → DDoS Network Protection
Layer 2 — Network        : VNet private subnets, NSGs (least privilege),
                            Private Endpoints for PostgreSQL / Blob / Key Vault /
                            Event Hubs / Service Bus — no public data-plane path
Layer 3 — Authentication : Staff via Entra ID or NHS CIS2; patients via NHS Login.
                            OIDC/OAuth 2.0, 15-minute access tokens, MFA mandatory
                            for all staff, internal mTLS via the Istio add-on
Layer 4 — Authorization  : RBAC + ABAC; OPA policy evaluated at API Management
                            and again at the service layer (defence in depth)
Layer 5 — Data isolation : PostgreSQL row-level security bound to the tenant claim;
                            cross-tenant access impossible by construction
Layer 6 — Application    : Input validation, parameterised queries, output encoding,
                            CSP headers, secrets from Key Vault, architecture-
                            conformance checks in CI (incl. the no-ML triage guardrail)
Layer 7 — Data at rest   : Key Vault Managed HSM keys per data classification,
                            field-level encryption, TLS 1.3, immutable Blob for audit
Layer 8 — Monitoring     : Microsoft Sentinel (SIEM), Defender for Cloud,
                            Azure Policy, activity logs, anomalous-access detection
```

### 6.2. Encryption Key Management

| Key | Protects | Rotation |
|---|---|---|
| `paco-patient-key` | Patient identifiers and demographics in PostgreSQL | Automatic, annual |
| `paco-content-key` | Form answers, write-intent payloads, transcripts, attachments | Automatic, annual |
| `paco-audit-key` | Audit records in immutable Blob storage | Automatic, annual |
| `paco-backup-key` | Snapshots and geo-redundant backups | Automatic, annual |
| `paco-secrets-key` | Key Vault secret encryption | Automatic, annual |

All keys are held in **Azure Key Vault Managed HSM** in UK South, with a UK West replica. No key material leaves the UK.

### 6.3. Authorization Model

```
User
   └─ belongs to → Organisation (tenant: practice / PCN / ICB / partner)
   └─ has many  → Role
                    └─ has many → Permission (resource:action)

Access decision = Permission allows the action
                  AND the resource's tenant is within the user's organisation scope
                  AND the tenant hierarchy permits it
                       (a PCN lead reaches their member practices;
                        an ICB user reaches their member PCNs — aggregated only)
                  AND (ABAC conditions, e.g.:
                       a partner user additionally requires an active sharing
                         agreement AND an active patient consent for the purpose;
                       a Blinx support user additionally requires an unexpired,
                         audited elevation naming a ticket reference)
```

**Deny by default.** The absence of a consent or agreement record is never interpreted as permission (BR-132). The consent service failing is treated as a denial, not a bypass.

## 7. Availability & Disaster Recovery Strategy

### 7.1. Multi-Zone Deployment Model

| Component | HA Configuration |
|---|---|
| AKS node pools | System and user node pools spanning 3 availability zones, minimum 2 nodes/zone, cluster autoscaler |
| Application pods | Minimum 3 replicas, `podAntiAffinity` by `topology.kubernetes.io/zone`, PodDisruptionBudget `minAvailable: 2` |
| PostgreSQL Flexible Server | Zone-redundant HA (synchronous standby in a second zone) + 2 read replicas |
| Azure Cache for Redis | Premium tier, zone-redundant, 2 shards with replicas |
| Azure Event Hubs Premium | Zone-redundant namespace |
| Azure Service Bus Premium | Zone-redundant namespace — **the write-intent queue must survive a zone loss with no message loss** |
| Azure Data Explorer | 3 nodes across 3 zones |
| Front Door / API Management | Globally distributed edge; API Management deployed zone-redundant |

### 7.2. DR Strategy — Warm Standby

| Criterion | Value | How it is achieved |
|---|---|---|
| RPO | ≤ 15 minutes (actual < 1 minute) | PostgreSQL geo-replica to UK West; Blob geo-redundant storage; Service Bus geo-disaster-recovery pairing |
| RTO | ≤ 4 hours (actual ~40 minutes) | Minimal AKS cluster pre-warmed in UK West, Argo CD deploys all manifests, Front Door health probe fails traffic over automatically |
| **Write-intent queue continuity** | **Zero loss** | Service Bus geo-DR alias; the queue is failed over with the region and processing resumes automatically. Proven in every DR drill (NFR-A-07) |
| Validation | Twice a year | DR drills with documented reports measuring actual RTO **and** running a reconciliation proving zero lost write intents with a non-empty queue |

### 7.3. Backup Plan

| Object | Method | Frequency | Retention |
|---|---|---|---|
| PostgreSQL | Continuous backup (PITR) | Continuous | 35 days |
| PostgreSQL | Geo-redundant automated backup | Daily | 35 days |
| PostgreSQL | Month-end logical export | Monthly | Per Records Management Code of Practice 2021 |
| Blob documents / attachments | Versioning + geo-redundant storage | Real-time | Per lifecycle and retention policy |
| Blob audit | **Immutable container, time-based retention (WORM)** | Real-time | Full statutory period, non-deletable |
| Write intents & acknowledgements | Included in PostgreSQL PITR + monthly export to Blob | Continuous | 10 years (integration assurance evidence) |
| AKS configuration | Velero backup to Blob | Daily | 30 days |
| Terraform state | Azure Storage + state locking + versioning | Every apply | Indefinite |

### 7.4. Graceful Degradation Modes

| Failing component | System behaviour |
|---|---|
| **IM1 / clinical system unavailable** | Patients can still submit requests; staff can still work in RocketBar with reduced context. Write intents queue and replay on recovery. The practice's integration health panel shows the degraded state explicitly — staff are never left assuming writes succeeded |
| PDS unavailable | Submissions proceed with self-declared demographics, flagged `DEMOGRAPHICS_UNVERIFIED`; a PDS trace is queued and retried for 24 hours |
| NHS Login unavailable | The self-declared identity path is offered, clearly marked as requiring staff verification |
| National Data Opt-Out service unavailable with a stale cache | Patient treated as opted out for secondary use (**fail safe**); direct care continues unaffected |
| Consent service unavailable | Cross-organisation access is **denied** (fail closed). Direct care within the practice continues |
| SMS gateway / GOV.UK Notify unavailable | Campaigns pause automatically and resume without duplicating sends; transactional messages queue |
| WebRTC media unavailable | Video degrades to audio-only, then to the always-visible telephone fallback |
| Event Hubs unavailable | Services write to the `outbox` table and publish automatically on recovery (no event loss) |
| Redis unavailable | Fall back to reading directly from PostgreSQL — slower, still functional |
| Analytics / ADX unavailable | Dashboards degrade; **no patient-facing or clinical function is affected** |
| Entire region failure | Activate DR to UK West per runbook RB-DR-001 |

**The rule that governs every row above (AP-08):** a supporting-service failure may degrade the experience, but must never prevent a patient from asking for help or cause a clinical write to be silently dropped.

## 8. CI/CD Architecture (GitHub + Azure)

```
Developer pushes feature/BLX-xxx branch to GitHub
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│  GitHub Actions — .github/workflows/build.yml            │
│                                                          │
│  Step 1: Build & Unit Test      (.NET 8, xUnit)         │
│  Step 2: SonarQube Scan         (Quality Gate)          │
│  Step 3: SCA — dependency scan  (vulnerable packages?)  │
│  Step 4: Secret Scan            (gitleaks)              │
│  Step 5: Architecture conformance                       │
│            • no direct EMIS/TPP calls outside the adapter│
│            • no ML inference dependency in triage path   │
│            • no tenant-scoped query without RLS context  │
│  Step 6: Tenant-isolation suite (must deny every path)  │
│  Step 7: Red-flag rule regression (every active rule)   │
│  Step 8: Accessibility scan     (axe, 0 A/AA violations)│
│  Step 9: Build container image                          │
│  Step 10: Trivy image scan      (block on any Critical) │
│  Step 11: Push to Azure Container Registry (tag = SHA)  │
│  Step 12: Update Helm values in the paco-infra repo     │
└──────────────────────┬──────────────────────────────────┘
                       │ commit to paco-infra
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Argo CD (GitOps) — watches the paco-infra repo         │
│  Auto-sync: DEV (auto) → TEST (auto) → UAT (auto after  │
│  PR merge) → PROD (manual sync, requires Tech Lead       │
│  approval AND Clinical Safety Officer release sign-off) │
│  Strategy: Rolling update (Argo Rollouts for canary)    │
└─────────────────────────────────────────────────────────┘
```

**Quality Gates in the pipeline**
| Gate | Blocking condition |
|---|---|
| Unit test | Coverage < 80% (backend) / < 70% (frontend), or any failing test |
| SonarQube | Any Blocker/Critical, duplication > 3% |
| Architecture conformance | Any violation of DC-08, DC-10 or the RLS-context rule |
| Tenant isolation | Any cross-tenant path returns data |
| Red-flag regression | Any active red-flag rule fails to escalate |
| Accessibility (axe) | Any WCAG 2.2 A or AA violation |
| Trivy | Image has an unpatched Critical CVE |
| Gitleaks | Secret detected in code |
| Integration test (nightly, IM1 sandbox) | Pass rate < 95% |
| Deploy PROD | No Tech Lead approval, no UAT sign-off, **or no signed Clinical Safety Case Report for the release** |

## 9. Observability

| Pillar | Tooling | What is collected |
|---|---|---|
| **Logs** | OpenTelemetry → Azure Monitor Logs | Structured JSON; every log carries `traceId`, `tenantId`, `userId`. **Never** patient content or NHS Number |
| **Metrics** | Azure Managed Prometheus → Managed Grafana | System metrics + business metrics (submissions/hour, IM1 write success rate, booking success rate, DNA rate, module adoption) |
| **Traces** | OpenTelemetry SDK → Application Insights | Cross-service traces, 10% sampling (100% for failed requests and all clinical write paths) |
| **Real-time analytics** | Azure Data Explorer | Adoption telemetry and dashboard aggregates, refreshed within 60 seconds |
| **Alerts** | Alertmanager / Azure Monitor → PagerDuty + Teams `#blx-alerts` | Severity tiers P1–P4 |
| **Uptime** | Azure Monitor availability tests | Checks the 6 core journeys every 5 minutes, per region |
| **Integration health (practice-visible)** | analytics-service → staff web app | Queue depth, last successful write, failure rate — shown to the practice itself, not only to Blinx |
| **Security** | Microsoft Sentinel | Anomalous access, cross-tenant attempts, support elevations, out-of-hours admin activity |

### 9.1. Critical Alerts

| Alert | Threshold | Severity | Action |
|---|---|---|---|
| **IM1 write success rate** | < 99.5% for a practice over 15 minutes | **P1** | PagerDuty pages on-call immediately; practice integration panel shows degraded |
| **Write-intent dead-letter queue** | > 0 messages | **P1** | PagerDuty + ticket auto-created; each message names the affected patient action |
| **Red-flag rule engine unavailable** | Any failure | **P1** | PagerDuty; the front door fails closed for clinical requests |
| API error rate | > 1% over 5 minutes | P1 | PagerDuty |
| Pod CrashLoopBackOff | Any pod | P1 | PagerDuty |
| Booking confirmation without clinical-system acknowledgement | Any occurrence | **P1** | PagerDuty — this would breach Hazard HAZ-003 and must never happen |
| Cross-tenant access attempt | Any occurrence | **P1** | Sentinel incident + security on-call |
| API P95 latency | > 800 ms over 10 minutes | P2 | Teams + email |
| PostgreSQL CPU | > 80% over 15 minutes | P2 | Teams |
| PostgreSQL replication lag | > 5 seconds | P2 | Teams |
| Event Hubs consumer lag | > 10,000 messages | P2 | Teams |
| Write-intent queue depth | > 5,000 messages | P2 | Teams + integration lead |
| Consent service unavailable | > 2 minutes | P2 | Teams — cross-organisation access is failing closed |
| NDOO fail-safe events | > 100 in an hour | P2 | Teams + DPO notified |
| WebRTC session failure rate | > 3% over 10 minutes | P2 | Teams |
| Campaign paused by gateway failure | Any occurrence | P3 | Teams + practice notified |
| Abnormal Azure cost | > 120% of daily budget | P3 | Email to DevOps + PM |

## 10. Monthly Azure Cost Estimate (PROD, at 900 practices)

| Service | Configuration | Cost/month (GBP) |
|---|---|---:|
| AKS control plane | Standard tier, 1 cluster | 60 |
| AKS nodes | 12 × D8ds v5 (1-yr reserved) | 1,840 |
| PostgreSQL Flexible Server | 1 × D16ds v5 zone-redundant HA + 2 read replicas | 2,050 |
| PostgreSQL storage, IOPS & backup | ~5 TB | 480 |
| Azure Cache for Redis | Premium, 2 × P2, zone-redundant | 520 |
| Azure Event Hubs | Premium, 1 processing unit | 690 |
| **Azure Service Bus** | **Premium, 1 messaging unit — the clinical write-intent queue** | **520** |
| Azure Data Explorer | 3 nodes — real-time analytics & adoption telemetry | 690 |
| Azure Synapse Analytics | Serverless + off-peak dedicated pool | 250 |
| Azure AI Search | S1, 2 replicas | 190 |
| Azure Blob Storage | 60 TB across Hot/Cool/Archive + immutable audit container | 620 |
| Azure Front Door Premium + WAF + DDoS Network Protection | ~3 TB transfer | 1,180 |
| Azure API Management | Standard v2, 2 units | 480 |
| WebRTC media / SFU | ~180,000 consultation minutes | 610 |
| Azure Communication Services | Email dispatch only (see note) | 140 |
| Azure Monitor, App Insights, Managed Prometheus & Grafana | Logs, metrics, traces | 420 |
| Microsoft Defender for Cloud + Sentinel | SIEM ingest and analytics rules | 390 |
| Key Vault Managed HSM, Container Registry Premium, Private Endpoints | — | 310 |
| Backup & geo-redundant replication | — | 260 |
| DR region (UK West, warm standby) | PostgreSQL geo-replica + minimal AKS + Service Bus geo-DR | 820 |
| **TOTAL** | | **≈ 12,520 GBP/month** |

**Note on patient SMS — deliberately excluded from this figure.** At estate scale PACO dispatches roughly 11 million patient SMS per year. At bulk NHS rates this is by far the largest single variable cost and would dominate every other line above. It is **recharged at cost to the commissioning ICB or practice** rather than absorbed in the platform run cost, and is metered per tenant so each organisation sees exactly what it has spent. Email is included above because it is negligible by comparison. Presenting SMS inside the platform run cost would understate the true unit economics for both Blinx and the commissioner, so it is reported separately in both directions.

*This aligns with the ~GBP 12,500/month post-go-live run-cost baseline in the Project Charter. The three largest drivers are the PostgreSQL estate, AKS compute, and Front Door/WAF edge protection. Recommendations to the Steering Committee: (a) move `writeback-service` to its own PostgreSQL cluster once it exceeds ~3,000 TPS rather than scaling the shared cluster for one hot workload, (b) keep DR as Warm Standby rather than Pilot Light — the write-intent queue continuity requirement (zero loss on failover) is worth the ~GBP 400/month difference, and (c) review Data Explorer retention quarterly, since adoption telemetry is the fastest-growing dataset and its hot window drives the cost.*

## 11. Architecture Decision Records (ADR) — Summary

| ADR | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| ADR-001 | Multi-tenant microservices instead of the per-practice deployment model of PACO v2 | Per-tenant deployment (status quo), modular monolith | PACO v2's practice-scoped model made ICB onboarding a manual, ~10-day-per-practice exercise (PP-01) and offered no PCN/Place/ICB aggregation (PP-05). Neither can be fixed without a shared multi-tenant estate |
| ADR-002 | **Separate the clinical write path onto Azure Service Bus, not Event Hubs** | One event bus for everything; synchronous IM1 calls | This is the most consequential decision in the document. The safety requirement is *guaranteed, ordered, idempotent, dead-lettered, reconcilable delivery per patient* (Hazard HAZ-005). Event Hubs is a high-throughput log, optimised for streaming and replay, not for per-message dead-lettering, duplicate detection and session ordering. Service Bus provides exactly those primitives. Using one bus for both would have meant hand-building the guarantees that make the safety case — the accepted cost is a second messaging technology to operate |
| ADR-003 | A **single clinical-integration adapter** that every service must route through | Per-service integration clients | Contains EMIS/TPP-specific knowledge in one place, so a supplier interface change (risk R-10) is a one-component change, and adding a third clinical system does not touch 20 services. Enforced by an architecture-conformance check in CI (DC-08) |
| ADR-004 | **PostgreSQL row-level security** for tenant isolation, rather than application-level filtering | Application-level `WHERE tenant_id`, database-per-tenant | Application filtering fails open on a developer omission; with 900 tenants and 20 services, that is a matter of when, not if. Database-per-tenant would restore the v2 provisioning problem. RLS fails closed and is verifiable by an automated suite on every build (AP-03) |
| ADR-005 | **.NET 8 / C#** for backend services | Java/Spring, Node.js, Go | Internal engineering capability; strong Azure and Entra ID integration; mature NHS-sector library ecosystem for FHIR and CIS2 |
| ADR-006 | **Azure UK South / UK West**, no other region | AWS eu-west-2, multi-cloud | UK data residency is a hard constraint (NFR-C-09). Azure's UK regions plus Entra ID and CIS2 alignment reduce the assurance surface for DTAC and the DSP Toolkit. Multi-cloud would double the assurance evidence for no user-facing benefit |
| ADR-007 | **Progressive Web App, no native mobile apps** | Native iOS/Android apps | "No app download" is a core PACO product principle and a genuine adoption driver in primary care — an app-store install is a hard barrier for exactly the patients most at risk of digital exclusion. A PWA also removes app-store review from the release path |
| ADR-008 | **Federated identity — Entra ID, NHS CIS2, NHS Login** rather than PACO-managed credentials | Self-managed identity, single IdP | Staff already hold NHS identities; patients already hold NHS Login. Managing a parallel credential store would add a phishing surface and an assurance burden with no benefit. MFA becomes non-negotiable because it is inherited (NFR-S-02) |
| ADR-009 | **Warm Standby DR in UK West** | Active-Active, Pilot Light | Active-Active doubles cost and complicates the ordering guarantees on the clinical write path. Pilot Light cannot meet the zero-loss requirement for the write-intent queue on failover. Warm Standby meets the 4-hour RTO with an actual ~40 minutes |
| ADR-010 | **Terminology as a service, with no hard-coded SNOMED codes anywhere** | Codes embedded in form definitions and service code | A SNOMED UK Edition release that inactivates a concept must be detectable across every published form and cohort definition before it is promoted (BR-170). Hard-coded codes make that impossible to audit and silently degrade coding quality over time |
| ADR-011 | **Configuration inheritance (National → ICB → PCN → Practice) instead of per-practice cloning** | Clone-on-provision (the v2 model) | Cloning produced hundreds of drifting copies of the same form and made a national template change a manual exercise (PP-04). Inheritance with controlled override, plus locked settings for clinical safety rules, makes a national change a single publication |
| ADR-012 | **Adoption telemetry as a first-class module, delivered in R1** | Report on usage post-hoc from application logs | The independent Cheshire & Merseyside evaluation found adoption "steady but uneven" and the platform could not show where. Log-derived reporting cannot distinguish *deployed* from *adopted* reliably. Building it as a designed capability in R1 — not R3 — is what makes the adoption risk (R-03) manageable rather than merely observable in hindsight |
