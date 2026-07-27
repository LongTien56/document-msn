# ARCHITECTURE DESIGN DOCUMENT — PROJECT BIO (FEV3R PLATFORM 2.0)

| Item | Detail |
|---|---|
| Document ID | BIO-ARC-001 |
| Version | v1.0 |
| Issue date | 30/10/2026 |
| Author | Solution Architect / Tech Lead — Project BIO |
| Approved by | Thomas Askew — Chief Technology Officer, Bio Inteltech Sdn. Bhd. |

---

## 1. Architecture Principles

| # | Principle | Explanation |
|---|---|---|
| AP-01 | **Patient data protection is priority number one** | Every design decision must assess its impact on PHI/personal-data security (PDPA 2010, ISO/IEC 27001:2022) before performance or cost is considered |
| AP-02 | **Microservices aligned to business domains (bounded context)** | Each service owns its own data and never reads another service's database |
| AP-03 | **No single point of failure (No SPOF)** | Every component runs across multiple AZs, with a minimum of 2 instances |
| AP-04 | **Event-driven architecture for cross-domain integration** | Asynchronous communication over Kafka between the Care Platform ↔ Business Platform, reducing tight coupling |
| AP-05 | **Infrastructure as Code (IaC)** | 100% of AWS resources are provisioned through Terraform; manual changes in PROD are prohibited |
| AP-06 | **Open standards over proprietary ones** | HL7 FHIR R4 / ICD-10 / OpenAPI / OpenTelemetry |
| AP-07 | **Graceful degradation** | A failure in a supporting service must never halt the consultation (care) flow |
| AP-08 | **Observability by design** | Every service emits structured logs, metrics and traces from day one — never bolted on afterwards |
| AP-09 | **Continuous cost optimisation** | FinOps review every sprint; use Graviton and Spot for suitable workloads, tiering for S3 |

## 2. High-Level Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              USERS & CLIENTS                                   │
│  Web Portal (React)  │  Patient App (Flutter)  │  Doctor Console  │  Employer │
│                       │  iOS / Android          │  (React)         │  Dashboard│
└────────┬──────────────────────┬───────────────┬──────────────────────┬────────┘
         │ HTTPS                │ HTTPS         │ HTTPS/WebRTC          │ HTTPS
         ▼                      ▼               ▼                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  AWS Route 53  →  CloudFront (WAF + Shield Advanced)  →  ACM TLS 1.3          │
└────────┬──────────────────────────────────────────────────┬──────────────────┘
         │                                                   │
         ▼                                                   ▼
┌────────────────────────┐                     ┌──────────────────────────────┐
│  Amazon S3 + CloudFront│                     │  Amazon API Gateway (REST)   │
│  (Static assets / SPA) │                     │  + Keycloak (OIDC) Authorizer │
└────────────────────────┘                     └──────────────┬───────────────┘
                                                               │
                            ┌──────────────────────────────────▼────────────────────┐
                            │            VPC 10.20.0.0/16  (ap-southeast-5)          │
                            │                        Malaysia (primary)              │
   ┌────────────────────────┴───────────────────────────────────────────────────┐   │
   │  Public Subnets (3 AZ)   — ALB, NAT Gateway, Bastion (SSM only)            │   │
   └────────────────────────┬───────────────────────────────────────────────────┘   │
                            ▼                                                        │
   ┌────────────────────────────────────────────────────────────────────────────┐   │
   │  Private App Subnets (3 AZ) — Amazon EKS 1.31                              │   │
   │                                                                             │   │
   │   ┌──────────────── Namespace: bio-care ────────────────────────┐          │   │
   │   │ identity-service   │ onboarding-service │ consultation-service│          │   │
   │   │ media-service      │ ehr-service        │ prescription-service│          │   │
   │   │ pharmacy-catalog-service │ delivery-service │ provider-service │          │   │
   │   └──────────────────────────────────────────────────────────────┘          │   │
   │                                                                             │   │
   │   ┌──────────────── Namespace: bio-business ────────────────────┐          │   │
   │   │ subscription-service │ billing-service │ corporate-service    │          │   │
   │   │ analytics-dashboard-service │ crm-service                     │          │   │
   │   └──────────────────────────────────────────────────────────────┘          │   │
   │                                                                             │   │
   │   ┌──────────────── Namespace: bio-integration ─────────────────┐          │   │
   │   │ fhir-gateway │ payment-adapter                               │          │   │
   │   └──────────────────────────────────────────────────────────────┘          │   │
   │                                                                             │   │
   │   ┌──────────────── Namespace: bio-platform ────────────────────┐          │   │
   │   │ notification-service │ audit-service │ bi-data-service │ file-service │  │   │
   │   │ portal-bff (Web/App BFF)                                       │        │   │
   │   └──────────────────────────────────────────────────────────────┘          │   │
   │                                                                             │   │
   │   Istio Service Mesh (internal mTLS)  │  Karpenter (node autoscaling)       │   │
   └────────────────────────┬────────────────────────────────────────────────────┘   │
                            ▼                                                        │
   ┌────────────────────────────────────────────────────────────────────────────┐   │
   │  Private Data Subnets (3 AZ)                                               │   │
   │                                                                             │   │
   │  Aurora PostgreSQL 16       ElastiCache      Amazon MSK       OpenSearch    │   │
   │  (Writer + 2 Readers)       (Redis 7)        (Kafka 3.7)      (3 nodes)     │   │
   │  db.r7g.2xlarge             cache.r7g.large  kafka.m7g.large  r6g.large     │   │
   │                                                                             │   │
   │  Amazon Redshift Serverless (Data Warehouse for BI)                        │   │
   └────────────────────────────────────────────────────────────────────────────┘   │
                            │                                                        │
                            ▼                                                        │
   ┌────────────────────────────────────────────────────────────────────────────┐   │
   │  Amazon S3                                                                  │   │
   │  bio-media-prod (Intelligent-Tiering)  │  bio-documents-prod                │   │
   │  bio-audit-prod (Object Lock WORM)     │  bio-backup-prod                   │   │
   └────────────────────────────────────────────────────────────────────────────┘   │
                                                                                     │
   ┌────────────────────────────────────────────────────────────────────────────┐   │
   │  MONITORING & SECURITY                                                      │   │
   │  CloudWatch │ Prometheus+Grafana │ OpenTelemetry+X-Ray │ PagerDuty          │   │
   │  GuardDuty │ Security Hub │ Config │ CloudTrail │ Inspector │ Macie         │   │
   │  KMS (CMK) │ Secrets Manager │ IAM Identity Center                          │   │
   └────────────────────────────────────────────────────────────────────────────┘   │
                            └──────────────────────────────────────────────────────┘
                                          │
                                          │ Cross-region replication
                                          ▼
                        ┌─────────────────────────────────────┐
                        │  DR Region: ap-southeast-1           │
                        │  Singapore                           │
                        │  Aurora Global DB (read replica)     │
                        │  S3 CRR │ Terraform ready to enable  │
                        │  Strategy: Warm Standby              │
                        └─────────────────────────────────────┘
```

## 3. Microservices Decomposition

| Service | Bounded Context | Language | Own Database (schema) | Events Emitted |
|---|---|---|---|---|
| `identity-service` | Users, roles, sessions, eKYC (MyKad/passport) | Java 21 / Spring Boot | `identity` | `UserCreated`, `RoleChanged`, `KycVerified` |
| `onboarding-service` | Registration, family accounts, consent, plan selection | Java 21 | `onboarding` | `PatientRegistered`, `FamilyMemberAdded`, `ConsentGranted` |
| `consultation-service` | 24/7 chat/voice/video consults, triage, doctor queue/routing, follow-ups | Java 21 | `consultation` | `ConsultRequested`, `ConsultAssigned`, `ConsultCompleted` |
| `media-service` | WebRTC signalling + managed SFU (Amazon Chime SDK), secure messaging | Java 21 | `media` | `SessionStarted`, `SessionEnded`, `RecordingStored` |
| `ehr-service` | Digital health records, consult history, document/lab-result uploads, sharing | Java 21 | `ehr` | `HealthRecordUpdated`, `DocumentUploaded`, `RecordShared` |
| `prescription-service` | E-prescribing, e-MC, ICD-10 coding, Poisons Act compliance | Java 21 | `prescription` | `PrescriptionSigned`, `MedicalCertIssued` |
| `pharmacy-catalog-service` | 500+ MOH-approved medicines catalog, formulary, stock availability | Java 21 | `pharmacy` | `MedicineActivated`, `MedicineOutOfStock` |
| `delivery-service` | Nationwide medication delivery, courier/logistics integration, order tracking | Java 21 | `delivery` | `DeliveryOrderCreated`, `DeliveryDispatched`, `DeliveryDelivered` |
| `provider-service` | Doctor workspace, availability & rostering, clinical notes | Java 21 | `provider` | `ProviderOnboarded`, `RosterPublished`, `ProviderAvailable` |
| `subscription-service` | Premium / Value / Access plans, trials, renewals, entitlements | Java 21 | `subscription` | `SubscriptionActivated`, `TrialStarted`, `SubscriptionRenewed`, `SubscriptionCancelled` |
| `billing-service` | Invoicing, payments, payment-gateway orchestration, revenue recognition | Java 21 | `billing` | `InvoiceIssued`, `PaymentReceived`, `RefundIssued` |
| `corporate-service` | B2B accounts, employee enrolment, contracts, eligibility | Java 21 | `corporate` | `CorporateAccountCreated`, `EmployeeEnrolled`, `EligibilityChanged` |
| `analytics-dashboard-service` | Employer health analytics, workforce trends, utilisation, HR reporting | Java 21 | `analytics` (read) | — (consumer) |
| `crm-service` | Engagement campaigns, reminders, help center / support tickets | Java 21 | `crm` | `CampaignTriggered`, `TicketOpened` |
| `notification-service` | WhatsApp Business API, FCM push, email/SMS (SES/SNS) | Java 21 | `notification` | — (consumer) |
| `audit-service` | Audit-log capture & retrieval | Java 21 | OpenSearch + S3 | — (consumer) |
| `bi-data-service` | Data warehouse loads, executive & operational dashboards, KPI reporting | Java 21 | Redshift (read) | — |
| `file-service` | Upload/download, presigned URLs for documents & media | Java 21 | S3 metadata | `FileUploaded` |
| `fhir-gateway` | HL7 FHIR R4 in/out, ICD-10 terminology, external EHR exchange | Java 21 + HAPI FHIR | `integration` | `FhirResourceReceived` |
| `payment-adapter` | Stripe / FPX / iPay88 / Billplz webhooks & reconciliation | Java 21 | `integration` | `OnlinePaymentConfirmed` |

> The `portal-bff` (Node.js 22 / NestJS) sits at the edge as the Backend-for-Frontend for the patient web/app and consoles; it aggregates domain services and holds no persistent store.

**Data strategy**: each service owns a dedicated schema within a shared Aurora cluster (Database-per-Service at the schema level, not the instance level). This is a deliberate trade-off between service independence and operating cost at the current scale; a service is split into its own cluster once it exceeds ~5,000 TPS.

## 4. Event-Driven Architecture

### 4.1. Kafka Topics (Amazon MSK)

| Topic | Partitions | Retention | Producer | Primary Consumers |
|---|---|---|---|---|
| `bio.onboarding.events` | 12 | 7 days | onboarding-service | identity-service, subscription-service, audit-service |
| `bio.consultation.events` | 12 | 7 days | consultation-service | ehr-service, prescription-service, billing-service, bi-data-service |
| `bio.prescription.events` | 24 | 7 days | prescription-service, fhir-gateway | pharmacy-catalog-service, delivery-service, notification-service |
| `bio.delivery.events` | 12 | 7 days | delivery-service | notification-service, billing-service, bi-data-service |
| `bio.billing.events` | 24 | 30 days | billing-service | subscription-service, bi-data-service, notification-service |
| `bio.subscription.events` | 12 | 30 days | subscription-service | billing-service, corporate-service, notification-service |
| `bio.corporate.events` | 12 | 90 days | corporate-service | analytics-dashboard-service, bi-data-service |
| `bio.provider.events` | 6 | 90 days | provider-service | consultation-service, notification-service |
| `bio.audit.events` | 24 | 30 days | All services | audit-service |
| `bio.notification.requests` | 12 | 3 days | All services | notification-service |
| `bio.dlq.*` | 3 | 30 days | — | Operations team (manual handling) |

### 4.2. Example Event Flow — From Consultation Completion to Fulfilment & Revenue

```
[consultation-service] Doctor completes the video consult
     │ publish: ConsultCompleted { consultId, patientId, providerId, diagnosis[] }
     ▼
[bio.consultation.events]
     ├──► [billing-service] Meter consult against subscription entitlement
     │       │ publish: InvoiceIssued { invoiceId, lines[], planCovered, patientPayable }
     │       ▼
     │    [bio.billing.events]
     │       ├──► [subscription-service] Update entitlement / usage counters
     │       ├──► [bi-data-service]  Update real-time revenue & utilisation
     │       └──► [notification-service] Send app/WhatsApp confirmation to patient
     │
     └──► [prescription-service] Doctor signs e-prescription (ICD-10 coded)
             │ publish: PrescriptionSigned { prescriptionId, patientId, items[] }
             ▼
          [bio.prescription.events]
             ├──► [delivery-service] Create nationwide medication delivery order
             │       │ publish: DeliveryOrderCreated { orderId, address, items[] }
             │       ▼
             │    [bio.delivery.events]
             │       ├──► [notification-service] Send tracking link to patient
             │       └──► [bi-data-service] Update delivery-SLA metrics
             │
             └──► [audit-service] Record prescription-signing event
```

### 4.3. Consistency Guarantees

| Mechanism | Applied to |
|---|---|
| **Transactional Outbox** | Every service that writes to its DB and publishes an event writes to an `outbox` table in the same transaction; Debezium CDC ships it to Kafka |
| **Idempotency Key** | Every consumer checks whether an `eventId` has already been processed (stored in Redis, TTL 7 days) |
| **Saga Pattern (Choreography)** | Online payment flow: authorise → capture → confirm → issue invoice; with compensating steps on failure |
| **Dead Letter Queue** | An event that fails processing 5 times is moved to `bio.dlq.*` and raises an operations alert |
| **Event Versioning** | Schema Registry (AWS Glue Schema Registry), BACKWARD compatibility |

## 5. Database Design

### 5.1. Condensed ERD — Care (Telemedicine) Domain

```
┌──────────────┐        ┌──────────────────┐        ┌────────────────┐
│   patient    │1      *│   consultation   │1      *│ clinical_note  │
├──────────────┤────────├──────────────────┤────────├────────────────┤
│ id (PK)      │        │ id (PK)          │        │ id (PK)        │
│ patient_no(UQ)│       │ patient_id (FK)  │        │ consultation_id│
│ full_name    │        │ provider_id (FK) │        │ version        │
│ dob          │        │ channel          │        │ chief_complaint│
│ gender       │        │ (chat/voice/video)│       │ history        │
│ nationality  │        │ triage_level     │        │ assessment     │
│ national_id* │        │ started_at       │        │ vitals (jsonb) │
│ phone*       │        │ ended_at         │        │ icd10_codes    │
│ address*     │        │ status           │        │ signed_at      │
│ biometric*   │        │ subscription_id  │        │ signed_by      │
│ created_at   │        │ follow_up_of     │        │ locked         │
└──────┬───────┘        └────┬─────────┬───┘        └────────────────┘
       │                     │         │
       │1                    │1        │1
       │*                    │*        │*
┌──────▼───────┐   ┌─────────▼─────┐  ┌▼─────────────┐
│ family_member│   │ health_record │  │ prescription │
├──────────────┤   ├───────────────┤  ├──────────────┤
│ id (PK)      │   │ id (PK)       │  │ id (PK)      │
│ patient_id   │   │ patient_id    │  │ consultation_id│
│ relationship │   │ consultation_id│ │ signed_at    │
│ member_name  │   │ doc_type      │  │ mc_issued    │
│ dob          │   │ (lab/report/  │  │ status       │
│ national_id* │   │  document)    │  └──────┬───────┘
│ is_minor     │   │ s3_key        │         │1
└──────────────┘   │ shared_with   │         │*
                   │ uploaded_at   │  ┌──────▼───────────┐
                   └───────────────┘  │prescription_item │
                                      ├──────────────────┤
                   ┌───────────────┐  │ id (PK)          │
                   │   medicine    │* │ prescription_id  │
                   ├───────────────┤◄─│ medicine_id (FK) │
                   │ id (PK)       │1 │ dose_per_time    │
                   │ code (UQ)     │  │ times_per_day    │
                   │ name          │  │ days             │
                   │ active_ingr   │  │ total_qty        │
                   │ moh_approved  │  └──────────────────┘
                   │ is_poison     │
                   │ unit          │
                   └───────────────┘

* = field encrypted at the application layer (field-level encryption)
```

### 5.2. Condensed ERD — Business & Corporate Domain

```
┌──────────────────┐   ┌──────────────────┐   ┌─────────────────┐
│ subscription_plan│1 *│   subscription   │1 *│     invoice     │
├──────────────────┤───├──────────────────┤───├─────────────────┤
│ code (PK)        │   │ id (PK)          │   │ id (PK)         │
│ name             │   │ patient_id (FK)  │   │ subscription_id │
│ (Premium/Value/  │   │ plan_code (FK)   │   │ invoice_no (UQ) │
│  Access)         │   │ status           │   │ issue_date      │
│ price_rm         │   │ trial_ends_at    │   │ amount          │
│ billing_cycle    │   │ started_at       │   │ currency (RM)   │
│ delivery_included│   │ renews_at        │   │ status          │
└──────────────────┘   │ corporate_id(nul)│   └──────┬──────────┘
                       └────────┬─────────┘          │1
                                │                     │*
┌──────────────────┐            │            ┌───────▼─────────┐
│ corporate_account│1          *│            │    payment      │
├──────────────────┤────────────┘            ├─────────────────┤
│ id (PK)          │                          │ id (PK)         │
│ company_name     │      ┌──────────────┐    │ invoice_id (FK) │
│ ssm_reg_no       │1    *│   employee   │    │ gateway         │
│ contract_ref     │──────├──────────────┤    │ (Stripe/FPX/    │
│ seats_purchased  │      │ id (PK)      │    │  iPay88/Billplz)│
│ eligibility_rule │      │ corporate_id │    │ txn_ref         │
└──────────────────┘      │ patient_id   │    │ paid_at         │
                          │ status       │    │ status          │
┌──────────────────┐      └──────────────┘    └─────────────────┘
│  delivery_order  │
├──────────────────┤      ┌──────────────┐
│ id (PK)          │1    *│delivery_item │
│ prescription_id  │──────├──────────────┤
│ patient_id       │      │ id (PK)      │
│ courier_ref      │      │ order_id (FK)│
│ address*         │      │ medicine_id  │
│ status           │      │ quantity     │
│ dispatched_at    │      │ batch_no     │
│ delivered_at     │      └──────────────┘
└──────────────────┘
```

### 5.3. Key Database Design Decisions

| # | Decision | Rationale |
|---|---|---|
| DB-01 | Use **Aurora PostgreSQL 16** instead of RDS PostgreSQL | Failover < 30s, storage auto-scales to 128TB, Global Database for DR |
| DB-02 | Partition `consultation`, `health_record`, `invoice`, `audit_log` tables by month | Largest table is estimated at ~45 million rows/year; partition pruning keeps queries fast |
| DB-03 | Use `jsonb` for `vitals` and consult `template_data` | Consult templates differ by specialty and cannot be fixed as columns |
| DB-04 | No cross-schema foreign keys between services | Preserve independence; referential integrity is enforced at the application + event layer |
| DB-05 | Field-level encryption via AWS KMS for `national_id`, `biometric`, `phone`, `address` and sensitive health results | Even a DBA cannot read the most sensitive data |
| DB-06 | Write `audit_log` to OpenSearch (hot, 1 year) + S3 Object Lock (WORM, 10 years) | Write-heavy, read-light; immutability required to satisfy PDPA/ISO 27001 evidence needs |
| DB-07 | Dedicated read replica for `bi-data-service` | Isolate reporting load from transactional business traffic |
| DB-08 | Flyway for every migration, each with a mandatory rollback script | No manual schema changes in any environment |

## 6. Security Design

### 6.1. Defence in Depth

```
Layer 1 — Network edge   : Route53 → CloudFront → AWS WAF (OWASP rules + rate limit)
                            → Shield Advanced (DDoS protection)
Layer 2 — Network        : VPC private subnets, least-privilege Security Groups,
                            NACLs, VPC Endpoints for S3/KMS/Secrets (no Internet path)
Layer 3 — Authentication : OIDC/OAuth2 (Keycloak on EKS), 15-min JWTs,
                            MFA mandatory for admins, internal mTLS via Istio
Layer 4 — Authorization  : RBAC + ABAC; policy engine (OPA) evaluated at the API Gateway
                            and again at the service layer (defense in depth)
Layer 5 — Application     : Input validation, prepared statements, output encoding,
                            CSP headers, secrets from Secrets Manager
Layer 6 — Data           : Per-data-group KMS CMKs, field-level encryption,
                            TLS 1.3, S3 Object Lock for audit
Layer 7 — Monitoring     : GuardDuty, Security Hub, CloudTrail (multi-region),
                            Macie scanning for PHI leakage, Config rules, Inspector
```

### 6.2. Encryption Key Management

| CMK | Protects | Rotation |
|---|---|---|
| `bio-phi-key` | Patient data in Aurora, encrypted fields | Automatic, annual |
| `bio-media-key` | Consult media/recordings on S3 | Automatic, annual |
| `bio-audit-key` | Audit logs on S3 (Object Lock) | Automatic, annual |
| `bio-backup-key` | Snapshots, backups | Automatic, annual |
| `bio-secrets-key` | Secrets Manager | Automatic, annual |

### 6.3. Authorization Model

```
User
   └─ has many → Role
                    └─ has many → Permission (resource:action)
   └─ has many → Scope (corporate_id[], provider_id[])

Access decision = Permission allows
                  AND resource is within Scope
                  AND (additional ABAC conditions, e.g.:
                       a doctor may view only patients they have consulted
                       OR the patient is currently in that doctor's queue
                       OR a valid EMERGENCY_ACCESS session exists)
```

## 7. Availability & Disaster Recovery Strategy

### 7.1. Multi-AZ Deployment Model

| Component | HA Configuration |
|---|---|
| EKS worker nodes | Managed node group spanning 3 AZs, minimum 2 nodes/AZ, Karpenter auto-scaling |
| Application pods | Minimum 3 replicas, `podAntiAffinity` by `topology.kubernetes.io/zone`, PodDisruptionBudget `minAvailable: 2` |
| Aurora PostgreSQL | 1 Writer + 2 Readers across 3 different AZs, automatic failover |
| ElastiCache Redis | Cluster mode, 3 shards × 2 replicas, Multi-AZ, automatic failover |
| Amazon MSK | 3 brokers across 3 AZs, replication factor 3, min.insync.replicas 2 |
| OpenSearch | 3 data nodes + 3 dedicated masters, zone awareness |
| ALB / NAT Gateway | One NAT Gateway per AZ (avoids cross-AZ dependency) |

### 7.2. DR Strategy — Warm Standby

| Criterion | Value | How it is achieved |
|---|---|---|
| RPO | ≤ 15 minutes (actual < 1 second) | Aurora Global Database cross-region replication |
| RTO | ≤ 4 hours (actual ~35 minutes) | Minimal EKS cluster pre-warmed in Singapore (ap-southeast-1), ArgoCD deploys all manifests, Route53 health check auto-fails-over |
| Validation | Twice a year | DR drills with documented reports measuring actual RTO |

### 7.3. Backup Plan

| Object | Method | Frequency | Retention |
|---|---|---|---|
| Aurora | Continuous backup (PITR) | Continuous | 35 days |
| Aurora | Manual snapshot | Daily 02:00 | 35 days |
| Aurora | Month-end snapshot | Monthly | 7 years (S3 Glacier) |
| S3 media/documents | Versioning + Cross-Region Replication | Real-time | Per lifecycle policy |
| S3 Audit | Object Lock Compliance mode | Real-time | 10 years, non-deletable |
| EKS configuration | Velero backup to S3 | Daily | 30 days |
| Terraform state | S3 + DynamoDB lock + versioning | Every apply | Indefinite |

### 7.4. Graceful Degradation Modes

| Failing component | System behaviour |
|---|---|
| Payment gateway unresponsive | Consultation and delivery order still proceed; invoice flagged `PAYMENT_PENDING`, background retry |
| Delivery/courier API down | Delivery order is created and queued; dispatched once the courier API recovers |
| EHR document/lab-upload service offline | Consult proceeds; uploads queued, patient notified when processed |
| E-prescription / FHIR gateway error | Prescription is still signed and stored; pushed to external EHR later via retry queue |
| Kafka unavailable | Services write to the `outbox` table and auto-publish once Kafka recovers (no data loss) |
| Redis failure | Fall back to reading directly from Aurora (slower but still functional) |
| Entire region failure | Activate DR to Singapore (ap-southeast-1) per runbook RB-DR-001 |

## 8. CI/CD Architecture (Bitbucket + AWS)

```
Developer pushes feature/BIO-xxx branch to Bitbucket
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│  Bitbucket Pipelines — bitbucket-pipelines.yml          │
│                                                          │
│  Step 1: Build & Unit Test    (Gradle, JDK 21)          │
│  Step 2: SonarQube Scan       (Quality Gate)            │
│  Step 3: SCA — Snyk/OWASP DC  (vulnerable libraries?)   │
│  Step 4: Secret Scan          (gitleaks)                │
│  Step 5: Build Docker image   (multi-arch, Graviton)    │
│  Step 6: Trivy image scan     (block if any Critical)   │
│  Step 7: Push to Amazon ECR   (tag = commit SHA)        │
│  Step 8: Update Helm values in the bio-infra repo       │
└──────────────────────┬──────────────────────────────────┘
                       │ commit to bio-infra
                       ▼
┌─────────────────────────────────────────────────────────┐
│  ArgoCD (GitOps) — watches the bio-infra repo           │
│  Auto-sync to EKS: DEV (auto) → UAT (auto after PR merge)│
│  → PROD (manual sync, requires Tech Lead approval)      │
│  Strategy: Rolling update (Argo Rollouts for canary)    │
└─────────────────────────────────────────────────────────┘
```

**Quality Gates in the pipeline**
| Gate | Blocking condition |
|---|---|
| Unit test | Coverage < 80% or any failing test |
| SonarQube | Any Blocker/Critical, duplication > 3% |
| Trivy | Image has an unpatched Critical CVE |
| Gitleaks | Secret detected in code |
| Integration test (nightly) | Pass rate < 95% |
| Deploy PROD | No Tech Lead approval + UAT sign-off not obtained |

## 9. Observability

| Pillar | Tooling | What is collected |
|---|---|---|
| **Logs** | Fluent Bit → CloudWatch Logs → OpenSearch | Structured JSON logs; every log carries `traceId`, `userId`, `corporateId` |
| **Metrics** | Prometheus (kube-prometheus-stack) → Grafana | System metrics + business metrics (consults/hour, time-to-doctor, delivery-SLA breach rate) |
| **Traces** | OpenTelemetry SDK → AWS X-Ray + Tempo | Cross-service traces, 10% sampling (100% for failed requests) |
| **Alerts** | Alertmanager → PagerDuty + Slack `#fev3r-alerts` | Severity tiers P1–P4 |
| **Uptime** | CloudWatch Synthetics Canary | Checks the 5 core business flows every 5 minutes |

### 9.1. Critical Alerts

| Alert | Threshold | Severity | Action |
|---|---|---|---|
| API error rate | > 1% over 5 minutes | P1 | PagerDuty pages on-call immediately |
| API P95 latency | > 1s over 10 minutes | P2 | Slack + email |
| Aurora CPU | > 80% over 15 minutes | P2 | Slack |
| Aurora replication lag | > 5 seconds | P2 | Slack |
| Kafka consumer lag | > 10,000 messages | P2 | Slack |
| Pod CrashLoopBackOff | Any pod | P1 | PagerDuty |
| Event/FHIR dead-letter queue | > 0 messages | P2 | Slack + email to integration lead |
| Consult time-to-doctor breach | Median wait > 5 min for 15 min | P1 | SMS to on-call medical ops |
| WebRTC media session failure rate | > 3% over 10 minutes | P2 | Slack |
| Abnormal AWS cost | > 120% of daily budget | P3 | Email to DevOps + PM |
| Payment gateway failures | > 10 consecutive | P2 | Slack |

## 10. Monthly AWS Cost Estimate (PROD)

| Service | Configuration | Cost/month (USD) |
|---|---|---:|
| EKS Control Plane | 1 cluster | 73 |
| EC2 (EKS nodes) | 12 × m7g.xlarge (Graviton, 1-yr Savings Plan) | 1,180 |
| Aurora PostgreSQL | 1 × db.r7g.2xlarge Writer + 2 × db.r7g.xlarge Reader | 1,640 |
| Aurora Storage & I/O | ~4 TB + I/O | 620 |
| ElastiCache Redis | 3 shards × cache.r7g.large | 490 |
| Amazon MSK | 3 × kafka.m7g.large + 1 TB storage | 680 |
| OpenSearch | 3 × r6g.large.search + 2 TB | 720 |
| S3 | 45 TB (Intelligent-Tiering) + requests | 780 |
| WebRTC/SFU media (Amazon Chime SDK) | ~1.6M consult minutes | 4,800 |
| CloudFront + WAF + Shield Advanced | ~2 TB transfer | 3,240 |
| API Gateway | ~40 million requests | 140 |
| NAT Gateway | 3 gateways + data processing | 320 |
| Redshift Serverless | ~120 RPU-hours | 430 |
| WhatsApp Business API + SES/SNS + FCM | Messaging volume | 620 |
| Delivery/logistics courier API + data egress | Integration traffic | 400 |
| CloudWatch + X-Ray | Logs, metrics, traces | 380 |
| Backup & Cross-region replication | Snapshots + CRR | 290 |
| KMS, Secrets Manager, GuardDuty, Config, Macie, Security Hub | — | 260 |
| DR Region (warm standby) | Aurora replica + minimal EKS | 890 |
| **TOTAL** | | **≈ 18,103 USD/month** |

*This aligns with the ~USD 18,000/month post-go-live run-cost baseline in the Project Charter. The two largest drivers are the WebRTC/SFU media minutes (inherent to a 24/7 video-consult product serving 300,000+ users) and Shield Advanced (USD 3,000/month, charged per organisation rather than per account). Recommendations to the Steering Committee: (a) share the Shield Advanced cost across other Bio Inteltech workloads, (b) consider moving DR to a Pilot Light model to save ~USD 600/month, trading RTO up from ~35 minutes to ~2 hours, and (c) apply Chime SDK usage-based tiering and off-peak recording lifecycle rules to contain media cost.*

## 11. Architecture Decision Records (ADR) — Summary

| ADR | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| ADR-001 | Microservices instead of a monolith | Modular monolith | The FEV3R v1 monolith cannot scale to 300k+ users; the 12 modules have very different lifecycles and load — the Care Platform and Business Platform must release independently |
| ADR-002 | EKS instead of ECS Fargate | ECS Fargate, plain EC2 | Need for Istio mTLS, Karpenter, and the Helm/ArgoCD ecosystem; the team has existing Kubernetes experience |
| ADR-003 | Aurora PostgreSQL instead of RDS | RDS PostgreSQL, Amazon DocumentDB | Fast failover, Global Database for DR, auto-scaling storage |
| ADR-004 | MSK (Kafka) instead of SNS/SQS for the event-driven consult lifecycle | EventBridge + SQS | Need event replay, per-partition ordering (consult → prescription → delivery → billing), and consumer groups for many consumers |
| ADR-005 | Java 21 + Spring Boot | Node.js, .NET, Go | Internal engineering capability; the strongest HL7 FHIR ecosystem (HAPI FHIR) runs on the JVM |
| ADR-006 | WebRTC over a managed SFU (Amazon Chime SDK) | Self-hosted SFU (Janus/mediasoup), Twilio Programmable Video | Managed SFU removes media-server operations burden, offers Malaysia/Singapore edge locations for low-latency consults, and keeps recordings within our AWS accounts for PDPA data residency |
| ADR-007 | GitOps with ArgoCD instead of deploying directly from the pipeline | Bitbucket Pipelines direct deploy | Desired state lives in Git — easy to audit and roll back; separates build permissions from deploy permissions |
| ADR-008 | Self-hosted Keycloak instead of Amazon Cognito | Cognito, Auth0 | Deep ABAC customisation by provider/corporate scope, eKYC (MyKad/passport) integration, and avoidance of vendor lock-in |
| ADR-009 | Warm Standby with data residency in Malaysia (ap-southeast-5), DR in Singapore (ap-southeast-1) | Active-Active, Pilot Light | Primary patient data must stay in Malaysia under PDPA 2010; Active-Active doubles cost and complicates clinical-data consistency; Warm Standby meets the 4-hour RTO |
| ADR-010 | Payment orchestration over multiple gateways (Stripe + FPX / iPay88 / Billplz) | A single payment gateway | Malaysian patients expect FPX and local wallets; a multi-gateway abstraction (payment-adapter) improves conversion and provides failover if one gateway is down |
