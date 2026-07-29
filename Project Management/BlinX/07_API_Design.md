# API DESIGN SPECIFICATION — PROJECT BLX (PACO Platform 3.0)

| Item | Content |
|---|---|
| Document ID | BLX-API-001 |
| Version | v1.0 |
| Issue date | 06/11/2026 |
| Specification standard | OpenAPI 3.1 |
| Base URL PROD | `https://api.blinxpaco.com/v1` |
| Base URL UAT | `https://api-uat.blinxpaco.com/v1` |
| Base URL TEST | `https://api-test.blinxpaco.com/v1` |
| Base URL DEV | `https://api-dev.blinxpaco.com/v1` |
| Owning company | Blinx Solutions Ltd (Blinx Healthcare) |
| Product | PACO — Patient And Care Optimiser |

> **Test data note**: every NHS Number in this document is in the **999 xxx xxxx** synthetic range. ODS codes, practice names and staff names are fictional.

---

> **Real data notice (2026-07-29)**: This is a simulation document. Confirmed facts from real Jira/GitHub: Jira projects **`PACO`** (operational) and **`PAC2`** (active dev — One PACO) at `https://blinxsolutions.atlassian.net`; GitHub org `blinxsolutions` (no hyphen), primary repo `NHS-COMMS-HUB-BE`; backend **Node.js + AdonisJS** (not .NET 8 / C# as simulated); CI/CD **AWS CodeBuild** (`buildspec.yml`) + Elastic Beanstalk; databases **RDS MySQL + PostgreSQL + Amazon Redshift**; branch model `development` → `pre-prod` → `uat` → `master`; infrastructure **AWS** (not Azure). Update all Azure / .NET references to AWS equivalents when using this document operationally.

## 1. API Design Principles

| # | Principle | Detail |
|---|---|---|
| API-01 | RESTful, resource-oriented | Plural nouns: `/submissions`, `/appointments`. Verbs only for actions that do not map to CRUD (`/appointments/{id}:cancel`) |
| API-02 | Versioning in the path | `/v1/...`. Breaking change → increment version; keep the previous version for at least 12 months |
| API-03 | JSON, camelCase | Content-Type `application/json; charset=utf-8` |
| API-04 | Date/time in ISO-8601 UTC | `2027-03-04T09:20:00Z`. Clients render in `Europe/London` — note that BST/GMT transitions matter for appointment display and must never be computed client-side from a fixed offset |
| API-05 | **Every request is tenant-scoped** | The tenant is resolved from the token, or from `X-Tenant-Id` (ODS code) where the caller holds multi-tenant scope. A request that resolves to no tenant is rejected — there is no "all tenants" mode for a standard caller |
| API-06 | Idempotency for state-changing POSTs | Header `Idempotency-Key` (UUID), retained for 24 hours. **Mandatory** for bookings, clinical write intents and campaign dispatch |
| API-07 | Cursor-based pagination for large lists | Avoids slow OFFSET scans on tables with tens of millions of rows |
| API-08 | Errors per RFC 9457 (Problem Details) | Consistent across the whole platform (`application/problem+json`) |
| API-09 | Every request carries a correlation ID | Header `X-Request-Id`; if the client omits it, the gateway generates one |
| API-10 | **Never return patient-identifiable data in logs or error messages** | Return identifiers only. NHS Numbers, names, dates of birth and clinical content must never appear in an error `detail`, a log line or a trace attribute |
| API-11 | **A confirmation is only returned when the downstream system has confirmed** | The API must never return a success that the clinical system has not acknowledged. Where confirmation is asynchronous, return `202 Accepted` with a status resource — never `201 Created` (Hazard HAZ-003) |
| API-12 | Consent is evaluated server-side, at the point of action | No client may pass a "consent checked" flag. The API re-evaluates on every outbound communication and every cross-organisation read |

## 2. Authentication & Authorization

PACO federates identity rather than managing credentials (ADR-008):

| Caller | Identity provider | Grant |
|---|---|---|
| Practice / PCN / ICB / partner staff | **Microsoft Entra ID** or **NHS CIS2** | Authorization Code + PKCE |
| Patients | **NHS Login** | Authorization Code + PKCE |
| Server-to-server (national services, clinical system callbacks, ICB data feeds) | Entra ID confidential client | Client Credentials |

Roles: `patient`, `care-navigator`, `clinician`, `practice-manager`, `pcn-lead`, `icb-user`, `partner-user`, `blinx-support`, `system-admin`.

### 2.1. Token acquisition flow (OAuth 2.0 — Authorization Code + PKCE)

```
POST /v1/auth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https://app.blinxpaco.com/callback
&client_id=paco-staff-web
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

**Response 200**
```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType": "Bearer",
  "expiresIn": 900,
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshExpiresIn": 28800,
  "scope": "openid profile paco.staff paco.clinical"
}
```

### 2.2. JWT payload structure — staff

```json
{
  "iss": "https://auth.blinxpaco.com",
  "sub": "8f14e45f-ceea-467a-9e2d-3a4b5c6d7e8f",
  "aud": "paco-api",
  "exp": 1804000900,
  "iat": 1804000000,
  "jti": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "preferred_username": "j.okafor",
  "fullName": "J. Okafor",
  "identityProvider": "NHS_CIS2",
  "roles": ["clinician"],
  "permissions": [
    "submission:read", "submission:action",
    "quickform:file", "quicksend:issue",
    "appointment:read", "appointment:book", "appointment:cancel",
    "consultation:conduct", "cohort:define", "form:publish"
  ],
  "tenants": [
    { "odsCode": "N81002", "type": "PRACTICE", "role": "clinician" },
    { "odsCode": "U12345", "type": "PCN",      "role": "pcn-lead" }
  ],
  "mfaVerified": true,
  "cis2RoleProfile": "R8000:G8000:R0260"
}
```

**Patient tokens** carry `identityProvider: "NHS_LOGIN"`, a verified `nhsNumber` claim, an `identityAssurance` level, and a `proxyFor` array listing any dependants the patient holds proxy access for.

**Blinx support tokens** additionally require an `elevation` claim, and are rejected without one on any tenant-scoped endpoint:
```json
"elevation": {
  "tenantOdsCode": "N81002",
  "ticketRef": "SUP-2027-04412",
  "reason": "Investigating reported write-back failures",
  "grantedAt": "2027-03-04T08:00:00Z",
  "expiresAt": "2027-03-04T12:00:00Z"
}
```

### 2.3. Standard headers for every request

| Header | Required | Example | Notes |
|---|---|---|---|
| `Authorization` | ✅ | `Bearer eyJhbGc...` | |
| `X-Request-Id` | ⭕ | `550e8400-e29b-41d4-a716-446655440000` | Gateway generates if missing |
| `X-Tenant-Id` | ⭕ | `N81002` | ODS code. Required when the caller holds more than one tenant in `tenants`; must be one of them |
| `Idempotency-Key` | ⭕ | UUID v4 | **Mandatory** for `POST /appointments`, `POST /clinical/write-intents`, `POST /campaigns/{id}:dispatch` |
| `X-Clinical-System` | ⭕ | `EMIS` \| `SYSTMONE` | Set by RocketBar so the adapter can short-circuit capability discovery |
| `Accept-Language` | ⭕ | `en-GB` | Default `en-GB`; patient endpoints honour the recorded language preference over this header |

## 3. Standard Response Format

### 3.1. Success — single resource
```json
{
  "data": { "...": "..." },
  "meta": { "requestId": "550e8400-...", "timestamp": "2027-03-04T09:20:00Z", "tenant": "N81002" }
}
```

### 3.2. Success — list (cursor pagination)
```json
{
  "data": [ { "...": "..." } ],
  "pagination": {
    "nextCursor": "eyJpZCI6IjEyMzQ1IiwidHMiOiIyMDI3LTAzLTA0In0=",
    "hasMore": true,
    "limit": 20
  },
  "meta": { "requestId": "550e8400-...", "timestamp": "2027-03-04T09:20:00Z", "tenant": "N81002" }
}
```

### 3.3. Error (RFC 9457)
```json
{
  "type": "https://api.blinxpaco.com/errors/validation-failed",
  "title": "Invalid data",
  "status": 422,
  "detail": "The request contains 2 invalid fields",
  "instance": "/v1/submissions",
  "requestId": "550e8400-e29b-41d4-a716-446655440000",
  "errors": [
    { "field": "formVersionId", "code": "NOT_PUBLISHED", "message": "This form version is not published for this tenant" },
    { "field": "answers.q_dob", "code": "FUTURE_DATE", "message": "Date of birth cannot be in the future" }
  ]
}
```

*Note the absence of patient data in the message (API-10) — the field is named, the value is not echoed.*

### 3.4. Error code table

| HTTP | Internal code | Meaning |
|---|---|---|
| 400 | `MALFORMED_REQUEST` | Malformed JSON syntax |
| 400 | `TENANT_NOT_RESOLVED` | No tenant could be determined for this request |
| 401 | `TOKEN_EXPIRED` / `TOKEN_INVALID` | Token expired or invalid |
| 403 | `PERMISSION_DENIED` | Missing permission |
| 403 | `OUT_OF_TENANT_SCOPE` | Resource belongs to a tenant outside the caller's scope |
| 403 | `ELEVATION_REQUIRED` | Blinx support caller has no valid, unexpired elevation for this tenant |
| 403 | `CONSENT_REQUIRED` | No active patient consent for this purpose and organisation |
| 403 | `SHARING_AGREEMENT_INACTIVE` | No active sharing agreement between these organisations |
| 403 | `MFA_REQUIRED` | Operation requires a second factor |
| 404 | `RESOURCE_NOT_FOUND` | Not found |
| 409 | `DUPLICATE_PATIENT` | Candidate duplicate patient record |
| 409 | `SLOT_NO_LONGER_AVAILABLE` | The appointment slot was taken between display and booking |
| 409 | `FORM_VERSION_SUPERSEDED` | A newer published version exists; in-flight submissions complete on their original version |
| 409 | `CAMPAIGN_AWAITING_APPROVAL` | Campaign exceeds the tenant threshold and needs a second approver |
| 422 | `VALIDATION_FAILED` | Invalid data |
| 422 | `SLOT_NOT_ELIGIBLE` | The patient does not meet the slot's booking rules |
| 422 | `SNOMED_CONCEPT_INACTIVE` | A referenced SNOMED CT concept is inactive in the current UK Edition release |
| 422 | `RED_FLAG_UNACKNOWLEDGED` | A red-flag escalation has not been acknowledged; the routine path is blocked |
| 422 | `PATIENT_CONTEXT_AMBIGUOUS` | No NHS Number in context — RocketBar cannot file against a guessed patient |
| 423 | `CLINICAL_RECORD_REJECTED` | The clinical system rejected the write as structurally invalid (fails fast, no retry) |
| 429 | `RATE_LIMIT_EXCEEDED` | Rate limit exceeded |
| 502 | `CLINICAL_SYSTEM_ERROR` | EMIS Web / TPP SystmOne returned an error |
| 503 | `SERVICE_DEGRADED` | Running in degraded mode; the request has been queued |
| 503 | `CONSENT_SERVICE_UNAVAILABLE` | Consent could not be verified — access denied (fail closed) |
| 504 | `CLINICAL_SYSTEM_TIMEOUT` | The clinical system did not respond; the write intent has been queued for retry |

## 4. Endpoint Catalogue

### 4.1. Digital Front Door & Patient Identity — `/v1/front-door`, `/v1/patients`

Module **M01**: practice-branded entry point, NHS Login, PDS, consent and National Data Opt-Out.

| Method | Path | Description | Permission |
|---|---|---|---|
| GET | `/front-door/{odsCode}` | Resolve tenant, branding, capacity state and available request types | *(public)* |
| POST | `/front-door/{odsCode}/sessions` | Start a patient session | *(public)* |
| POST | `/patients:resolve` | Resolve identity via NHS Login + PDS | `patient:resolve` |
| POST | `/patients:check-duplicate` | Cross-organisation duplicate check | `patient:create` |
| GET | `/patients/{pacoRef}` | Patient summary (PACO context, not the clinical record) | `patient:read` |
| GET | `/patients/{pacoRef}/consents` | All consents granted by this patient | `consent:read` |
| POST | `/patients/{pacoRef}/consents` | Record a consent decision | `consent:write` |
| DELETE | `/patients/{pacoRef}/consents/{id}` | Withdraw a consent (takes effect immediately, everywhere) | `consent:write` |
| GET | `/patients/{pacoRef}/access-log` | Who has accessed this patient's shared data, and under what basis | `patient:self` |

#### GET /v1/front-door/N81002

**Response 200 — open**
```json
{
  "data": {
    "odsCode": "N81002",
    "practiceName": "Meadowbank Medical Centre",
    "branding": {
      "logoUrl": "https://cdn.blinxpaco.com/tenants/N81002/logo.svg",
      "primaryColour": "#005EB8",
      "contrastRatio": 8.59
    },
    "capacity": {
      "state": "OPEN",
      "clinicalRequestsOpen": true,
      "adminRequestsOpen": true,
      "submissionsUsedToday": 12,
      "dailyCap": 40
    },
    "requestTypes": [
      { "code": "CLINICAL",   "label": "Ask about a health problem", "formDefinitionId": "fd_9a41", "expectedResponse": "By the end of the next working day" },
      { "code": "ADMIN",      "label": "Ask an admin question",      "formDefinitionId": "fd_2b77", "expectedResponse": "Within 3 working days" },
      { "code": "SICK_NOTE",  "label": "Request a sick note",        "formDefinitionId": "fd_5c19", "expectedResponse": "Within 3 working days" }
    ],
    "languages": ["en", "pl", "ur", "ro", "ar"],
    "urgentCare": {
      "alwaysVisible": true,
      "message": "If this is a medical emergency call 999. For urgent advice call 111."
    }
  }
}
```

**Response 200 — clinical requests closed (never a dead end, BR-16)**
```json
{
  "data": {
    "odsCode": "N81002",
    "practiceName": "Meadowbank Medical Centre",
    "capacity": {
      "state": "CLINICAL_CLOSED",
      "clinicalRequestsOpen": false,
      "adminRequestsOpen": true,
      "reason": "DAILY_CAP_REACHED",
      "reopensAt": "2027-03-05T08:00:00Z"
    },
    "requestTypes": [
      { "code": "ADMIN", "label": "Ask an admin question", "formDefinitionId": "fd_2b77", "expectedResponse": "Within 3 working days" }
    ],
    "alternativeRoutes": [
      { "type": "NHS_111",       "label": "Get urgent advice from NHS 111", "url": "https://111.nhs.uk" },
      { "type": "TELEPHONE",     "label": "Call the practice",              "value": "01925 000000" },
      { "type": "PHARMACY_FIRST","label": "Pharmacy First for common conditions", "url": "https://www.nhs.uk/pharmacy" }
    ],
    "urgentCare": { "alwaysVisible": true, "message": "If this is a medical emergency call 999. For urgent advice call 111." }
  }
}
```

#### POST /v1/patients:resolve — NHS Login + PDS

**Request**
```json
{
  "odsCode": "N81002",
  "nhsLoginIdToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",
  "sessionId": "sess_01HQ8XYZ4K7"
}
```

**Response 200 — verified and registered here**
```json
{
  "data": {
    "pacoRef": "PACO-7QK2M4X9BR3T",
    "identityAssurance": "NHS_LOGIN_P9",
    "demographics": {
      "nhsNumber": "999 000 0018",
      "givenName": "A.",
      "familyName": "Bennett",
      "dateOfBirth": "1971-08-14",
      "postcode": "WA1 1AA",
      "source": "PDS",
      "resolvedAt": "2027-03-04T09:20:00Z"
    },
    "registeredPractice": { "odsCode": "N81002", "name": "Meadowbank Medical Centre", "matchesTenant": true },
    "communication": {
      "preferredChannel": "SMS",
      "languagePreference": "en",
      "accessibleInformationNeeds": []
    },
    "nationalDataOptOut": { "status": "NOT_SET", "evaluatedAt": "2027-03-04T09:20:00Z", "cacheAgeSeconds": 0 }
  }
}
```

**Response 200 — registered at a different practice (BR-M01-02 Scenario 2)**
```json
{
  "data": {
    "pacoRef": "PACO-3JD8N1P5WQ6Z",
    "identityAssurance": "NHS_LOGIN_P9",
    "registeredPractice": {
      "odsCode": "N81004",
      "name": "Riverside Health Centre",
      "matchesTenant": false,
      "onlineServiceUrl": "https://paco.blinxpaco.com/N81004"
    },
    "availableRequestTypes": [
      { "code": "REGISTRATION_ENQUIRY", "label": "Ask about registering with this practice" }
    ],
    "message": "Our records show you are registered at Riverside Health Centre."
  }
}
```

**Response 503 — PDS unavailable (degraded mode, never blocks the patient)**
```json
{
  "type": "https://api.blinxpaco.com/errors/service-degraded",
  "title": "Demographics service unreachable",
  "status": 503,
  "detail": "You can continue. The practice will confirm your details before acting on your request.",
  "instance": "/v1/patients:resolve",
  "requestId": "550e8400-...",
  "degradedMode": {
    "fallbackApplied": "DEMOGRAPHICS_UNVERIFIED",
    "canProceedWithSubmission": true,
    "retryScheduledAt": "2027-03-04T09:35:00Z",
    "retryWindowHours": 24
  }
}
```

---

### 4.2. Online Consultation & Total Triage — `/v1/submissions`

Module **M02**: Health Forms, request classification, red-flag escalation.

| Method | Path | Description | Permission |
|---|---|---|---|
| GET | `/forms/{formDefinitionId}/published` | The form version published for this tenant | *(session)* |
| POST | `/submissions` | Submit a completed Health Form | *(session)* |
| GET | `/submissions/{id}` | Submission detail | `submission:read` |
| GET | `/submissions` | Practice queue (filter by classification, status, queue) | `submission:read` |
| POST | `/submissions/{id}:assign` | Assign to a user or queue | `submission:action` |
| POST | `/submissions/{id}:close` | Close with a coded outcome (staff action only) | `submission:action` |
| POST | `/submissions/{id}/attachments` | Attach a document or image | *(session)* |
| POST | `/submissions:evaluate-red-flags` | Evaluate answers against active red-flag rules mid-form | *(session)* |

#### POST /v1/submissions:evaluate-red-flags — mid-form evaluation

**Request**
```json
{
  "odsCode": "N81002",
  "formVersionId": "fv_9a41_v7",
  "sessionId": "sess_01HQ8XYZ4K7",
  "answers": [
    { "questionId": "q_symptom_chest_pain", "value": true },
    { "questionId": "q_symptom_breathless", "value": true }
  ]
}
```

**Response 200 — red flag triggered**
```json
{
  "data": {
    "redFlagTriggered": true,
    "rule": {
      "ruleId": "rf_national_0012",
      "ruleSetVersion": "2027.02",
      "scope": "NATIONAL",
      "locked": true,
      "clinicalApprover": "National Clinical Reference Group",
      "approvedAt": "2027-02-01T00:00:00Z"
    },
    "interruption": {
      "modal": true,
      "dismissible": false,
      "heading": "You need urgent medical help now",
      "body": "Based on your answers you should call 999 immediately. Do not wait for a reply from the practice.",
      "actions": [
        { "type": "CALL", "label": "Call 999", "value": "999", "primary": true },
        { "type": "CALL", "label": "Call 111", "value": "111" },
        { "type": "ACKNOWLEDGE", "label": "I understand — continue to the practice anyway" }
      ]
    },
    "submissionCreated": {
      "submissionId": "sub_01HQ8ABCD42",
      "classification": "URGENT",
      "note": "Created immediately so the practice sees it even if the patient abandons the form (BR-29)"
    }
  }
}
```

#### POST /v1/submissions

**Response 201 Created**
```json
{
  "data": {
    "submissionId": "sub_01HQ8ABCD42",
    "odsCode": "N81002",
    "pacoRef": "PACO-7QK2M4X9BR3T",
    "formVersionId": "fv_9a41_v7",
    "identityAssurance": "NHS_LOGIN_P9",
    "triage": {
      "classification": "CLINICAL",
      "queue": "GP_TRIAGE",
      "ruleId": "tr_practice_N81002_0007",
      "ruleSetVersion": "2027.02",
      "decidedAt": "2027-03-04T09:22:11Z",
      "autonomousDecision": false
    },
    "expectedResponse": "By the end of the next working day",
    "writeBack": {
      "state": "QUEUED",
      "intentIds": ["wi_01HQ8ABCD42_coded", "wi_01HQ8ABCD42_doc"],
      "statusUrl": "/v1/clinical/write-intents?submissionId=sub_01HQ8ABCD42"
    },
    "createdAt": "2027-03-04T09:22:11Z"
  }
}
```

*Note `triage.autonomousDecision: false` — asserted on every response, and asserted in the test suite (FR-M02-004).*

---

### 4.3. RocketBar & Quick Forms — `/v1/rocketbar`

Module **M03**: staff toolbar over EMIS Web / TPP SystmOne.

| Method | Path | Description | Permission |
|---|---|---|---|
| POST | `/rocketbar/context` | Resolve the patient currently open in the clinical system | `submission:read` |
| GET | `/rocketbar/context/{contextId}` | Full PACO context for that patient | `submission:read` |
| POST | `/rocketbar/quick-send` | Send SMS/email, optionally with a self-booking link | `quicksend:issue` |
| GET | `/rocketbar/quick-forms` | Quick Forms available to this role and tenant | `quickform:file` |
| POST | `/rocketbar/quick-forms/{id}:file` | File a completed Quick Form as coded data | `quickform:file` |

#### POST /v1/rocketbar/context

**Request**
```json
{
  "odsCode": "N81002",
  "clinicalSystem": "EMIS",
  "nhsNumber": "999 000 0018",
  "workstationId": "ws_meadowbank_recep_03"
}
```

**Response 200**
```json
{
  "data": {
    "contextId": "ctx_01HQ8M2P7",
    "patient": {
      "pacoRef": "PACO-7QK2M4X9BR3T",
      "nhsNumber": "999 000 0018",
      "displayName": "A. Bennett",
      "dateOfBirth": "1971-08-14"
    },
    "openSubmissions": 1,
    "unreadAttachments": 2,
    "upcomingAppointments": 1,
    "recentMessages": 3,
    "activeRecalls": [ { "condition": "Hypertension", "dueBy": "2027-04-30" } ],
    "communication": {
      "preferredChannel": "SMS",
      "accessibleInformationNeeds": [],
      "consentBlocks": []
    },
    "expiresAt": "2027-03-04T09:37:00Z"
  }
}
```

**Response 422 — no NHS Number in context (never guesses, BR-37)**
```json
{
  "type": "https://api.blinxpaco.com/errors/patient-context-ambiguous",
  "title": "No patient in context",
  "status": 422,
  "detail": "The clinical system did not supply an NHS Number. Search for the patient to continue.",
  "instance": "/v1/rocketbar/context",
  "requestId": "550e8400-...",
  "candidatesOffered": false,
  "guidance": "PACO does not infer a patient from partial demographics. Manual search is required."
}
```

#### POST /v1/rocketbar/quick-forms/qf_bp_check:file

**Request**
```http
POST /v1/rocketbar/quick-forms/qf_bp_check:file
Idempotency-Key: 6f1a9c22-4d80-4b3e-9f11-2ac7d5b41e90
X-Clinical-System: EMIS
```
```json
{
  "contextId": "ctx_01HQ8M2P7",
  "nhsNumber": "999 000 0018",
  "confirmedPatientDisplay": "A. Bennett, 14/08/1971, 999 000 0018",
  "observations": [
    { "questionId": "q_systolic",  "snomedCode": "72313002", "value": 138, "unit": "mm[Hg]" },
    { "questionId": "q_diastolic", "snomedCode": "1091811000000102", "value": 84, "unit": "mm[Hg]" }
  ],
  "recordedBy": "j.okafor"
}
```

**Response 202 Accepted** — *not 201: the record write is asynchronous and unconfirmed at this point (API-11)*
```json
{
  "data": {
    "quickFormFilingId": "qff_01HQ8N4R9",
    "state": "QUEUED",
    "atomic": true,
    "intentIds": ["wi_01HQ8N4R9_obs"],
    "statusUrl": "/v1/clinical/write-intents/wi_01HQ8N4R9_obs",
    "expectedAcknowledgementBy": "2027-03-04T09:25:00Z"
  }
}
```

**Response 422 — implausible value requires explicit confirmation (BR-45)**
```json
{
  "type": "https://api.blinxpaco.com/errors/validation-failed",
  "title": "Value outside plausible range",
  "status": 422,
  "detail": "One observation is outside the plausible range and must be explicitly confirmed",
  "instance": "/v1/rocketbar/quick-forms/qf_bp_check:file",
  "requestId": "550e8400-...",
  "errors": [
    { "field": "observations[0]", "code": "IMPLAUSIBLE_VALUE",
      "message": "Systolic blood pressure is outside the plausible range 50–300 mm[Hg]",
      "resubmitWith": { "confirmImplausible": true } }
  ]
}
```

---

### 4.4. Appointments & Care Navigation — `/v1/appointments`, `/v1/navigation`

Module **M04**: self-booking against the live clinical-system appointment book.

| Method | Path | Description | Permission |
|---|---|---|---|
| GET | `/appointments/slots` | Live availability from the clinical system | *(booking link session)* |
| POST | `/appointments` | Book a slot | `appointment:book` / *(booking link)* |
| POST | `/appointments/{id}:cancel` | Cancel (releases the slot in the clinical system) | `appointment:cancel` / *(patient self)* |
| POST | `/appointments/{id}:reschedule` | Atomic cancel-and-book with compensating rollback | `appointment:book` / *(patient self)* |
| POST | `/booking-links` | Issue a single-use, patient-bound booking link | `quicksend:issue` |
| GET | `/navigation/directory` | ICB service directory (health, community, VCFSE) | `navigation:read` |
| POST | `/navigation/referrals` | Route a patient to a service and code it to the record | `navigation:refer` |

#### GET /v1/appointments/slots?bookingLinkToken=blt_01HQ8...&window=14d

**Response 200**
```json
{
  "data": {
    "odsCode": "N81002",
    "clinicalSystem": "EMIS",
    "permittedSlotTypes": ["GP_ROUTINE_10MIN"],
    "eligibilitySource": "CLINICAL_SYSTEM",
    "slots": [
      { "slotId": "emis_slot_884213", "startsAt": "2027-03-04T09:20:00Z", "durationMinutes": 10,
        "clinician": "Dr. R. Mensah", "slotType": "GP_ROUTINE_10MIN", "mode": "FACE_TO_FACE" },
      { "slotId": "emis_slot_884219", "startsAt": "2027-03-04T14:40:00Z", "durationMinutes": 10,
        "clinician": "Dr. R. Mensah", "slotType": "GP_ROUTINE_10MIN", "mode": "TELEPHONE" }
    ],
    "freshness": { "readAt": "2027-03-04T08:59:41Z", "maxStalenessSeconds": 30, "mustRefreshBefore": "2027-03-04T09:00:11Z" }
  },
  "meta": { "queryTimeMs": 412 }
}
```

#### POST /v1/appointments

**Request**
```http
POST /v1/appointments
Idempotency-Key: 91c0d7ee-6b2a-4a17-8f3d-5e1c9b027a44
```
```json
{
  "bookingLinkToken": "blt_01HQ8XYZ4K7",
  "slotId": "emis_slot_884213"
}
```

**Response 201 Created** — *only returned after the clinical system acknowledges (API-11, BR-53)*
```json
{
  "data": {
    "appointmentId": "appt_01HQ8P6T2",
    "clinicalSystemRef": "EMIS-APPT-884213",
    "confirmedBy": "CLINICAL_SYSTEM",
    "acknowledgedAt": "2027-03-04T09:00:07Z",
    "startsAt": "2027-03-04T09:20:00Z",
    "durationMinutes": 10,
    "clinician": "Dr. R. Mensah",
    "mode": "FACE_TO_FACE",
    "practice": { "odsCode": "N81002", "name": "Meadowbank Medical Centre" },
    "confirmationMessage": { "channel": "SMS", "state": "QUEUED" },
    "reminders": [
      { "sendAt": "2027-03-01T09:20:00Z", "channel": "SMS", "oneTapActions": ["CONFIRM", "CANCEL", "REBOOK"] },
      { "sendAt": "2027-03-03T09:20:00Z", "channel": "SMS", "oneTapActions": ["CONFIRM", "CANCEL", "REBOOK"] }
    ]
  }
}
```

**Response 409 — slot taken between display and booking**
```json
{
  "type": "https://api.blinxpaco.com/errors/slot-no-longer-available",
  "title": "That appointment has just been taken",
  "status": 409,
  "detail": "Someone booked this slot moments ago. Live availability has been refreshed.",
  "instance": "/v1/appointments",
  "requestId": "550e8400-...",
  "noConfirmationSent": true,
  "refreshedSlotsUrl": "/v1/appointments/slots?bookingLinkToken=blt_01HQ8XYZ4K7"
}
```

**Response 422 — patient not eligible for this slot type (BR-52)**
```json
{
  "type": "https://api.blinxpaco.com/errors/slot-not-eligible",
  "title": "This appointment type is not available to you",
  "status": 422,
  "detail": "The practice restricts this slot type. Please choose another appointment or contact the practice.",
  "instance": "/v1/appointments",
  "requestId": "550e8400-...",
  "eligibilitySource": "CLINICAL_SYSTEM",
  "ruleEnforcedBy": "EMIS"
}
```

---

### 4.5. Clinical System Interoperability — `/v1/clinical`

Module **M07**. **This is the most safety-critical surface in the platform.**

| Method | Path | Description | Permission |
|---|---|---|---|
| GET | `/clinical/record/{nhsNumber}/summary` | Read patient context from the clinical system | `clinical:read` |
| GET | `/clinical/capabilities` | What this tenant's pairing supports | `clinical:read` |
| POST | `/clinical/write-intents` | Enqueue a write to the clinical record | `clinical:write` |
| GET | `/clinical/write-intents/{id}` | Write intent status | `clinical:read` |
| GET | `/clinical/write-intents` | Filter by submission, patient, state | `clinical:read` |
| POST | `/clinical/write-intents/{id}:replay` | Replay a dead-lettered intent (idempotent) | `clinical:admin` |
| GET | `/clinical/integration-health` | Practice-visible integration health | `clinical:read` |
| GET | `/clinical/reconciliation/{runDate}` | Daily reconciliation report | `clinical:admin` |

#### POST /v1/clinical/write-intents

**Request**
```http
POST /v1/clinical/write-intents
Idempotency-Key: wi_01HQ8ABCD42_coded
```
```json
{
  "odsCode": "N81002",
  "nhsNumber": "999 000 0018",
  "intentType": "CODED_OBSERVATION",
  "sourceRef": { "type": "SUBMISSION", "id": "sub_01HQ8ABCD42" },
  "codedEntries": [
    { "snomedCode": "763158003", "display": "Medicinal product", "value": null },
    { "snomedCode": "72313002",  "display": "Systolic arterial pressure", "value": 138, "unit": "mm[Hg]" }
  ],
  "consultationText": "Patient-completed online consultation — see attached document.",
  "atomic": true
}
```

**Response 202 Accepted**
```json
{
  "data": {
    "intentId": "wi_01HQ8ABCD42_coded",
    "state": "QUEUED",
    "sessionKey": "sha256:9f2c...",
    "queuePosition": 3,
    "attemptCount": 0,
    "expectedAcknowledgementBy": "2027-03-04T09:22:41Z",
    "statusUrl": "/v1/clinical/write-intents/wi_01HQ8ABCD42_coded",
    "guarantee": "This intent will end in ACKNOWLEDGED or in an alerted FAILED state. It will not be silently dropped."
  }
}
```

#### GET /v1/clinical/write-intents/wi_01HQ8ABCD42_coded

**Response 200 — acknowledged**
```json
{
  "data": {
    "intentId": "wi_01HQ8ABCD42_coded",
    "state": "ACKNOWLEDGED",
    "clinicalSystem": "EMIS",
    "clinicalSystemRef": "EMIS-OBS-99120037",
    "attemptCount": 1,
    "queuedAt": "2027-03-04T09:22:11Z",
    "acknowledgedAt": "2027-03-04T09:22:19Z",
    "latencyMs": 8420
  }
}
```

**Response 200 — failed and alerted (never silent, BR-97)**
```json
{
  "data": {
    "intentId": "wi_01HQ8ABCD42_coded",
    "state": "FAILED",
    "clinicalSystem": "EMIS",
    "attemptCount": 5,
    "queuedAt": "2027-03-04T09:22:11Z",
    "lastAttemptAt": "2027-03-04T09:52:44Z",
    "lastError": { "code": "CLINICAL_SYSTEM_TIMEOUT", "message": "No response within 20s" },
    "deadLettered": true,
    "alerting": {
      "pagerDutyIncident": "PD-INC-88231",
      "practiceVisible": true,
      "staffMessage": "One online consultation has not yet reached the patient record. Support has been alerted."
    },
    "replayUrl": "/v1/clinical/write-intents/wi_01HQ8ABCD42_coded:replay",
    "retained": true
  }
}
```

**Response 423 — clinical system rejected the payload (fails fast, no retry)**
```json
{
  "type": "https://api.blinxpaco.com/errors/clinical-record-rejected",
  "title": "The clinical system rejected this entry",
  "status": 423,
  "detail": "The entry was rejected as structurally invalid and was not retried. Engineering has been alerted.",
  "instance": "/v1/clinical/write-intents",
  "requestId": "550e8400-...",
  "rejection": {
    "clinicalSystem": "SYSTMONE",
    "rejectionCode": "INVALID_UNIT_FOR_CONCEPT",
    "rejectionDetail": "Unit 'mm[Hg]' is not valid for the supplied concept",
    "retried": false,
    "reason": "A structural rejection is a defect, not a transient failure — retrying would not help"
  }
}
```

#### GET /v1/clinical/integration-health

**Response 200**
```json
{
  "data": {
    "odsCode": "N81002",
    "clinicalSystem": "EMIS",
    "pairingStatus": "LIVE",
    "interfaces": { "bulk": true, "transactional": true, "patientFacingServices": true },
    "writeSuccessRate24h": 0.9987,
    "slaThreshold": 0.995,
    "state": "HEALTHY",
    "queueDepth": 4,
    "deadLetterCount": 0,
    "lastSuccessfulRead": "2027-03-04T09:24:02Z",
    "lastSuccessfulWrite": "2027-03-04T09:23:51Z",
    "p95WriteLatencyMs": 9100
  }
}
```

#### GET /v1/clinical/reconciliation/2027-03-03

**Response 200**
```json
{
  "data": {
    "runDate": "2027-03-03",
    "ranAt": "2027-03-04T02:00:00Z",
    "intentsChecked": 41208,
    "acknowledged": 41205,
    "unacknowledged": 3,
    "gap": [
      { "intentId": "wi_01HQ7ZZ01", "odsCode": "N81002", "intentType": "COMMUNICATION", "ageHours": 27, "state": "FAILED" },
      { "intentId": "wi_01HQ7ZZ44", "odsCode": "N81009", "intentType": "CODED_OBSERVATION", "ageHours": 19, "state": "QUARANTINED", "reason": "Patient deducted from practice list" },
      { "intentId": "wi_01HQ7ZZ88", "odsCode": "N81009", "intentType": "DOCUMENT", "ageHours": 14, "state": "FAILED" }
    ],
    "ticketRef": "SUP-2027-04455",
    "note": "A non-zero gap always creates a ticket automatically (BR-97)"
  }
}
```

---

### 4.6. Communications Hub — `/v1/campaigns`, `/v1/messages`

Module **M06**: campaigns, call and recall, consent evaluated at dispatch.

| Method | Path | Description | Permission |
|---|---|---|---|
| POST | `/campaigns` | Create a campaign against a cohort | `campaign:create` |
| POST | `/campaigns/{id}:resolve` | Resolve the cohort and preview exclusions | `campaign:create` |
| POST | `/campaigns/{id}:approve` | Second-approver authorisation | `campaign:approve` |
| POST | `/campaigns/{id}:dispatch` | Dispatch (re-evaluates consent per recipient) | `campaign:dispatch` |
| GET | `/campaigns/{id}/report` | Delivery, exclusions, write-back and benefit report | `campaign:read` |

#### POST /v1/campaigns/camp_01HQ8R2:resolve

**Response 200**
```json
{
  "data": {
    "campaignId": "camp_01HQ8R2",
    "cohortDefinitionId": "cd_flu_2027",
    "cohortDefinitionVersion": 4,
    "matched": 2140,
    "excluded": 186,
    "eligible": 1954,
    "exclusionBreakdown": [
      { "reason": "CONSENT_WITHDRAWN_HEALTH_PROMOTION", "count": 92 },
      { "reason": "NO_VALID_CONTACT_DETAILS",           "count": 54 },
      { "reason": "AIS_LETTER_ONLY",                    "count": 23, "actionList": "/v1/campaigns/camp_01HQ8R2/letter-list" },
      { "reason": "DECEASED_OR_DEDUCTED",               "count": 17 }
    ],
    "approvalRequired": true,
    "approvalThreshold": 1000,
    "note": "Exclusions must be viewed before dispatch is permitted (BR-80)"
  }
}
```

#### POST /v1/campaigns/camp_01HQ8R2:dispatch

**Response 202 Accepted**
```json
{
  "data": {
    "campaignId": "camp_01HQ8R2",
    "state": "DISPATCHING",
    "approvedBy": ["s.hartley", "d.iqbal"],
    "consentEvaluation": "AT_DISPATCH",
    "recipientsQueued": 1954,
    "reportUrl": "/v1/campaigns/camp_01HQ8R2/report"
  }
}
```

#### GET /v1/campaigns/camp_01HQ8R2/report

**Response 200**
```json
{
  "data": {
    "campaignId": "camp_01HQ8R2",
    "state": "COMPLETED",
    "dispatched": 1951,
    "excludedAtDispatch": 3,
    "excludedAtDispatchDetail": [
      { "reason": "CONSENT_WITHDRAWN_AFTER_SCHEDULING", "count": 3,
        "note": "Consent withdrawn between scheduling and dispatch — correctly excluded (BR-79)" }
    ],
    "delivery": { "delivered": 1904, "failed": 47, "failureReasons": { "INVALID_NUMBER": 41, "CARRIER_REJECTED": 6 } },
    "engagement": { "linkOpened": 1103, "actioned": 812 },
    "pauses": [],
    "writeBack": { "intentsQueued": 1951, "acknowledged": 1951, "failed": 0 },
    "benefit": {
      "actionedRecipients": 812,
      "minutesPerTelephoneEquivalent": 4,
      "coefficientSource": "Practice-configured; default from the 2026 Blinx time-and-motion baseline",
      "estimatedMinutesSaved": 3248,
      "note": "Derived directly from the event counts shown above (BR-90)"
    }
  }
}
```

---

### 4.7. Analytics & Adoption — `/v1/analytics`

Module **M08**: real-time dashboards, adoption telemetry.

| Method | Path | Description | Permission |
|---|---|---|---|
| GET | `/analytics/access` | Demand, access and utilisation metrics | `analytics:read` |
| GET | `/analytics/adoption` | Module adoption by practice | `analytics:read` |
| GET | `/analytics/adoption/exceptions` | Practices below the adoption threshold at day 30 | `analytics:read` |
| GET | `/analytics/benefit` | Realised benefit (time saved, calls avoided, slots recovered) | `analytics:read` |

#### GET /v1/analytics/adoption?scope=PCN&odsCode=U12345

**Response 200**
```json
{
  "data": {
    "scope": "PCN",
    "odsCode": "U12345",
    "practiceCount": 8,
    "asAt": "2027-03-04T09:00:00Z",
    "modules": [
      { "module": "M06_COMMS",     "deployed": 8, "adopted": 7, "adoptionRate": 0.875 },
      { "module": "M02_ONLINE_CONSULT", "deployed": 8, "adopted": 5, "adoptionRate": 0.625 },
      { "module": "M04_SELF_BOOKING",   "deployed": 6, "adopted": 3, "adoptionRate": 0.500 },
      { "module": "M03_ROCKETBAR",      "deployed": 8, "adopted": 8, "adoptionRate": 1.000 }
    ],
    "definition": {
      "deployed": "Module enabled for the tenant",
      "adopted": "Used above the configured weekly threshold for 2 consecutive weeks",
      "note": "These are reported as distinct states and are never combined (BR-113)"
    },
    "containsPatientData": false
  },
  "meta": { "queryTimeMs": 640 }
}
```

#### GET /v1/analytics/adoption/exceptions?scope=ICB&odsCode=QYG

**Response 200**
```json
{
  "data": {
    "scope": "ICB",
    "odsCode": "QYG",
    "reportDate": "2027-03-04",
    "threshold": { "modulesAdopted": 2, "daysSinceGoLive": 30 },
    "exceptions": [
      { "odsCode": "N81017", "practiceName": "Practice A", "daysLive": 41, "modulesDeployed": 4, "modulesAdopted": 1,
        "unusedModules": ["M02_ONLINE_CONSULT", "M04_SELF_BOOKING", "M08_ANALYTICS"], "escalatedTo": "ICB_DEPLOYMENT_BOARD" },
      { "odsCode": "N81023", "practiceName": "Practice B", "daysLive": 33, "modulesDeployed": 3, "modulesAdopted": 0,
        "unusedModules": ["M02_ONLINE_CONSULT", "M04_SELF_BOOKING", "M06_COMMS"], "escalatedTo": "ICB_DEPLOYMENT_BOARD" }
    ],
    "totalPracticesLive": 312,
    "exceptionRate": 0.0064
  }
}
```

---

### 4.8. Neighbourhood Workspace — `/v1/neighbourhood`

Module **M10**: consent-bounded cross-organisation working.

| Method | Path | Description | Permission |
|---|---|---|---|
| POST | `/neighbourhood/agreements` | Create a sharing agreement between organisations | `agreement:create` |
| POST | `/neighbourhood/consents` | Record a patient's consent for an agreement | `consent:write` |
| GET | `/neighbourhood/patients/{pacoRef}/shared-view` | The consented, purpose-scoped view | `shared:read` |
| POST | `/neighbourhood/tasks` | Create a shared task | `task:write` |
| GET | `/neighbourhood/patients/{pacoRef}/access-log` | Immutable cross-organisation access log | `audit:read` / `patient:self` |

#### GET /v1/neighbourhood/patients/PACO-7QK2M4X9BR3T/shared-view

**Response 200 — within the consented scope**
```json
{
  "data": {
    "pacoRef": "PACO-7QK2M4X9BR3T",
    "viewingOrganisation": { "odsCode": "ZZ9001", "name": "Northside Social Care", "type": "SOCIAL_CARE" },
    "agreement": { "agreementId": "agr_01HQ8T4", "purpose": "CARE_COORDINATION", "lawfulBasis": "UK GDPR Art.6(1)(e), Art.9(2)(h)" },
    "consent": { "consentId": "shc_01HQ8T9", "grantedAt": "2027-02-11T10:04:00Z", "status": "ACTIVE" },
    "categoriesShared": ["CARE_NEEDS", "MOBILITY"],
    "content": {
      "careNeeds": [ { "summary": "Assistance with meal preparation", "recordedAt": "2027-01-22" } ],
      "mobility":  [ { "summary": "Uses a walking frame indoors", "recordedAt": "2027-01-22" } ]
    },
    "filteredAtDataLayer": true,
    "clinicalRecordAccessible": false,
    "accessLogged": { "accessId": "acc_01HQ8U1", "immutable": true }
  }
}
```

**Response 403 — consent withdrawn (takes effect immediately, BR-133)**
```json
{
  "type": "https://api.blinxpaco.com/errors/consent-required",
  "title": "The patient has withdrawn consent",
  "status": 403,
  "detail": "This patient has withdrawn consent for information sharing under this agreement.",
  "instance": "/v1/neighbourhood/patients/PACO-7QK2M4X9BR3T/shared-view",
  "requestId": "550e8400-...",
  "withdrawnAt": "2027-03-04T09:18:00Z",
  "sessionTerminated": true
}
```

**Response 503 — consent service unavailable (fails closed, never permissive)**
```json
{
  "type": "https://api.blinxpaco.com/errors/consent-service-unavailable",
  "title": "Consent could not be verified",
  "status": 503,
  "detail": "Access is denied because the patient's consent could not be verified. Please try again shortly.",
  "instance": "/v1/neighbourhood/patients/PACO-7QK2M4X9BR3T/shared-view",
  "requestId": "550e8400-...",
  "failMode": "CLOSED",
  "cachedPermissiveFallback": false
}
```

---

### 4.9. Tenant Administration — `/v1/tenants`

Module **M11**: self-service provisioning and configuration inheritance.

| Method | Path | Description | Permission |
|---|---|---|---|
| POST | `/tenants` | Create a tenant from an ODS code | `tenant:create` |
| GET | `/tenants/{odsCode}/readiness` | Activation readiness check | `tenant:read` |
| POST | `/tenants/{odsCode}:activate` | Activate (blocked until readiness passes) | `tenant:activate` |
| GET | `/tenants/{odsCode}/configuration` | Effective configuration with inheritance provenance | `tenant:read` |
| PATCH | `/tenants/{odsCode}/configuration` | Local override (rejected for locked settings) | `tenant:configure` |
| GET | `/tenants/provisioning-report` | Time-to-provision against the 2-working-day target | `tenant:read` |

#### GET /v1/tenants/N81044/readiness

**Response 200 — not ready**
```json
{
  "data": {
    "odsCode": "N81044",
    "ready": false,
    "checks": [
      { "check": "IM1_PAIRING_LIVE", "passed": false,
        "detail": "Awaiting confirmation from the clinical system supplier",
        "actionOwner": "PRACTICE", "actionRequired": "Complete the IM1 pairing request with EMIS" },
      { "check": "AT_LEAST_ONE_USER_INVITED", "passed": true },
      { "check": "AT_LEAST_ONE_FORM_PUBLISHED", "passed": true, "detail": "Inherited 12 forms from ICB QYG" },
      { "check": "CAPACITY_RULES_SET", "passed": true }
    ],
    "activationBlocked": true,
    "createdAt": "2027-03-02T11:00:00Z",
    "elapsedWorkingDays": 1.2
  }
}
```

#### GET /v1/tenants/N81002/configuration?key=redFlagRuleSet

**Response 200 — showing inheritance provenance**
```json
{
  "data": {
    "odsCode": "N81002",
    "key": "redFlagRuleSet",
    "effectiveValue": "2027.02",
    "inheritedFrom": { "scope": "NATIONAL", "odsCode": null },
    "locked": true,
    "lockedBy": "NATIONAL",
    "lockReason": "Nationally mandated clinical safety rule set — local override is not permitted (BR-147)",
    "localOverride": null,
    "lastChangedAt": "2027-02-01T00:00:00Z"
  }
}
```

---

## 5. Rate Limiting

| Group | Limit | Window | Applies to |
|---|---|---|---|
| Staff — practice | 1,000 req | 1 minute / user | Staff web app, RocketBar |
| Patient session | 60 req | 1 minute / session | Digital Front Door, forms, self-booking |
| Sign-in | 10 req | 15 minutes / IP | `/auth/token` |
| Appointment slot polling | 120 req | 1 minute / session | `/appointments/slots` |
| Clinical write intents | 3,000 req | 1 minute / tenant | `/clinical/write-intents` — sized above peak so a backlog drain is never throttled |
| Analytics / dashboards | 30 req | 1 minute / user | `/analytics/*` |
| Campaign dispatch | 5 req | 1 minute / tenant | `/campaigns/{id}:dispatch` |
| Inbound webhooks | 5,000 req | 1 minute / partner | Clinical system callbacks, GOV.UK Notify, NHS App |

**Response 429**
```json
{
  "type": "https://api.blinxpaco.com/errors/rate-limit-exceeded",
  "title": "Rate limit exceeded",
  "status": 429,
  "detail": "Too many requests. Please try again in 42 seconds.",
  "retryAfterSeconds": 42
}
```
Accompanying headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`.

## 6. External Integration APIs

### 6.1. GP Connect — Access Record: Structured (HL7 FHIR)

Used for cross-organisation record access where IM1 is not available (FR-M07-005).

```json
{
  "resourceType": "Patient",
  "id": "9990000018",
  "meta": { "profile": ["https://fhir.nhs.uk/StructureDefinition/GPConnect-Patient-1"] },
  "identifier": [
    { "system": "https://fhir.nhs.uk/Id/nhs-number", "value": "9990000018" }
  ],
  "name": [ { "use": "official", "family": "Bennett", "given": ["A."] } ],
  "gender": "female",
  "birthDate": "1971-08-14",
  "generalPractitioner": [ { "identifier": { "system": "https://fhir.nhs.uk/Id/ods-organization-code", "value": "N81002" } } ]
}
```

```json
{
  "resourceType": "Appointment",
  "id": "emis-appt-884213",
  "meta": { "profile": ["https://fhir.nhs.uk/StructureDefinition/GPConnect-Appointment-1"] },
  "status": "booked",
  "start": "2027-03-04T09:20:00Z",
  "end": "2027-03-04T09:30:00Z",
  "slot": [ { "reference": "Slot/emis_slot_884213" } ],
  "participant": [
    { "actor": { "reference": "Patient/9990000018" }, "status": "accepted" },
    { "actor": { "reference": "Practitioner/emis-prac-4471" }, "status": "accepted" }
  ]
}
```

### 6.2. SNOMED CT-coded Observation written back to the record

```json
{
  "resourceType": "Observation",
  "id": "wi_01HQ8N4R9_obs",
  "status": "final",
  "category": [ { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "vital-signs" } ] } ],
  "code": { "coding": [ { "system": "http://snomed.info/sct", "code": "72313002", "display": "Systolic arterial pressure" } ] },
  "subject": { "identifier": { "system": "https://fhir.nhs.uk/Id/nhs-number", "value": "9990000018" } },
  "effectiveDateTime": "2027-03-04T09:24:00Z",
  "performer": [ { "display": "J. Okafor" } ],
  "valueQuantity": { "value": 138, "unit": "mm[Hg]", "system": "http://unitsofmeasure.org", "code": "mm[Hg]" }
}
```

### 6.3. IM1 patient-context notification (inbound webhook from the clinical system)

```http
POST https://api.blinxpaco.com/v1/webhooks/clinical/context
X-Paco-Signature: sha256=b7c1e9...
X-Clinical-System: EMIS
```
```json
{
  "eventId": "ctxev_01HQ8M2P7",
  "eventType": "PATIENT_CONTEXT_CHANGED",
  "occurredAt": "2027-03-04T09:22:00Z",
  "data": {
    "odsCode": "N81002",
    "workstationId": "ws_meadowbank_recep_03",
    "nhsNumber": "9990000018",
    "clinicalSystemPatientRef": "EMIS-PAT-4471209"
  }
}
```
**Handling**: verify the signature → resolve the tenant → resolve the patient **by NHS Number only** → push the new context to the connected RocketBar session over WebSocket → preserve any in-progress action, labelled with its original patient (BR-38). If `nhsNumber` is absent, RocketBar is put into the explicit "no patient in context" state — a context event is **never** resolved from partial demographics.

### 6.4. GOV.UK Notify delivery receipt

```http
POST https://api.blinxpaco.com/v1/webhooks/notify/delivery
Authorization: Bearer {notify_callback_bearer_token}
```
```json
{
  "id": "740e5834-3a29-46b4-9a6f-16142fde533a",
  "reference": "camp_01HQ8R2:rcpt_00918",
  "to": "+447700900018",
  "status": "delivered",
  "created_at": "2027-03-04T10:00:00Z",
  "completed_at": "2027-03-04T10:00:06Z",
  "notification_type": "sms"
}
```
**Handling**: verify the bearer token → map `reference` to the campaign recipient → publish `DeliveryReceiptReceived` → update the campaign report → enqueue the coded communication write intent if not already queued. A `permanent-failure` status marks the contact detail as invalid and excludes it from future campaigns with a visible reason.

### 6.5. National Data Opt-Out check (outbound)

```http
GET https://api.service.nhs.uk/national-data-optout/{nhsNumberHash}
Authorization: Bearer {nhs_api_access_token}
```
```json
{
  "nhsNumberHash": "sha256:9f2c...",
  "optOutStatus": "OPTED_OUT",
  "checkedAt": "2027-03-04T09:20:00Z"
}
```
**Handling**: cache with a defined TTL → re-check before any secondary-use processing → **if the service is unreachable and the cached value is stale, treat the patient as opted out** (fail safe, BR-166). Every evaluation is logged with its inputs, outcome and cache age (BR-167). The opt-out is never applied to direct care (BR-165).

## 7. API Lifecycle Management

| Stage | Policy |
|---|---|
| Publishing | OpenAPI 3.1 spec auto-generated from code (Swashbuckle), published to Confluence + internal Swagger UI |
| Non-breaking change | Adding optional fields or new endpoints — permitted within the same version |
| Breaking change | Requires a version increment (`/v2`), announced 90 days in advance |
| Deprecation | Returns `Deprecation: true` and `Sunset: <date>` headers; every call is logged |
| End of support | After a minimum of 12 months from the release of the new version |
| Contract testing | Pact broker runs in the pipeline and blocks merges that break a consumer contract |
| **Clinical-surface change control** | Any change to `/v1/clinical/*`, `/v1/submissions:evaluate-red-flags` or the write-intent contract requires Clinical Safety Officer review and a Hazard Log entry before merge, regardless of whether it is technically breaking |
