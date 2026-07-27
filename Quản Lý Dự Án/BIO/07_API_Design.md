# API DESIGN SPECIFICATION — PROJECT BIO (FEV3R Platform 2.0)

| Item | Content |
|---|---|
| Document ID | BIO-API-001 |
| Version | v1.0 |
| Issue date | 30/10/2026 |
| Specification standard | OpenAPI 3.1 |
| Base URL PROD | `https://api.fev3r.com/v1` |
| Base URL UAT | `https://api-uat.fev3r.com/v1` |
| Base URL DEV | `https://api-dev.fev3r.com/v1` |
| Owning company | Bio Inteltech Sdn. Bhd. |
| Product | FEV3R — Telemedicine Healthcare-as-a-Service (HaaS) |

---

## 1. API Design Principles

| # | Principle | Detail |
|---|---|---|
| API-01 | RESTful, resource-oriented | Plural nouns: `/patients`, `/consultations`. Avoid verbs in URLs except for actions that do not map to CRUD (`/consultations/{id}:end`) |
| API-02 | Versioning in the path | `/v1/...`. Breaking change → increment version; keep the previous version for at least 12 months |
| API-03 | JSON, camelCase | Content-Type `application/json; charset=utf-8` |
| API-04 | Date/time in ISO-8601 UTC | `2027-01-15T09:30:00Z`. Clients convert to `Asia/Kuala_Lumpur` |
| API-05 | Money as integer minor units | No floats. Subscription and payment amounts in Malaysian Ringgit (RM) as sen: `2400` = RM24.00. Internal/reporting cost figures in USD |
| API-06 | Idempotency for resource-creating POSTs | Header `Idempotency-Key` (UUID), retained for 24 hours |
| API-07 | Cursor-based pagination for large lists | Avoids slow OFFSET scans on tables with tens of millions of rows |
| API-08 | Errors per RFC 9457 (Problem Details) | Consistent across the whole platform (`application/problem+json`) |
| API-09 | Every request carries a correlation ID | Header `X-Request-Id`; if the client omits it, the gateway generates one |
| API-10 | Never return PHI in logs or error messages | Return IDs only — never names, MyKad/passport numbers, or health data in messages |

## 2. Authentication & Authorization

FEV3R uses **Keycloak** as the identity provider (OIDC / OAuth 2.0). Roles: `patient`, `doctor`, `corporate-admin`, `ops-admin`.

### 2.1. Token acquisition flow (OAuth 2.0 — Authorization Code + PKCE)

```
POST /v1/auth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https://portal.fev3r.com/callback
&client_id=fev3r-web-portal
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
  "scope": "openid profile fev3r.patient fev3r.consultation"
}
```

Patient mobile and web clients use Authorization Code + PKCE. Server-to-server callers (payment gateways, courier partners, corporate HR integrations) use the Client Credentials grant with confidential clients registered in Keycloak.

### 2.2. JWT payload structure

```json
{
  "iss": "https://auth.fev3r.com/realms/fev3r",
  "sub": "8f14e45f-ceea-467a-9e2d-3a4b5c6d7e8f",
  "aud": "fev3r-api",
  "exp": 1800000900,
  "iat": 1800000000,
  "jti": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "preferred_username": "dr.sashi.j",
  "providerCode": "DOC0142",
  "fullName": "Dr. Sashidharan Janisein",
  "roles": ["doctor", "prescriber"],
  "permissions": [
    "patient:read", "consultation:read", "consultation:write",
    "clinicalNote:write", "clinicalNote:sign",
    "healthRecord:read", "prescription:create", "prescription:sign"
  ],
  "mmcRegistrationNo": "MMC-58231",
  "scope_specialties": ["GENERAL_PRACTICE"],
  "mfaVerified": true,
  "primaryEntity": "FEV3R_SDN_BHD"
}
```

For corporate administrators the token carries `roles: ["corporate-admin"]` and a `scope_corporates` claim listing the corporate account IDs the user may manage (e.g. `["CORP-000045"]`). For operations staff the token carries `roles: ["ops-admin"]`.

### 2.3. Standard headers for every request

| Header | Required | Example | Notes |
|---|---|---|---|
| `Authorization` | ✅ | `Bearer eyJhbGc...` | |
| `X-Request-Id` | ⭕ | `550e8400-e29b-41d4-a716-446655440000` | Gateway generates if missing |
| `X-Corporate-Id` | ⭕ | `CORP-000045` | Corporate context for corporate-admin actions; must be within `scope_corporates` |
| `Idempotency-Key` | ⭕ | UUID v4 | Mandatory for POSTs that create payments or subscriptions |
| `Accept-Language` | ⭕ | `en` | Default `en` (platform language) |

## 3. Standard Response Format

### 3.1. Success — single resource
```json
{
  "data": { "...": "..." },
  "meta": { "requestId": "550e8400-...", "timestamp": "2027-01-15T09:30:00Z" }
}
```

### 3.2. Success — list (cursor pagination)
```json
{
  "data": [ { "...": "..." } ],
  "pagination": {
    "nextCursor": "eyJpZCI6IjEyMzQ1IiwidHMiOiIyMDI3LTAxLTE1In0=",
    "hasMore": true,
    "limit": 20
  },
  "meta": { "requestId": "550e8400-...", "timestamp": "2027-01-15T09:30:00Z" }
}
```

### 3.3. Error (RFC 9457)
```json
{
  "type": "https://api.fev3r.com/errors/validation-failed",
  "title": "Invalid data",
  "status": 422,
  "detail": "The request contains 2 invalid fields",
  "instance": "/v1/patients",
  "requestId": "550e8400-e29b-41d4-a716-446655440000",
  "errors": [
    { "field": "phoneNumber", "code": "REQUIRED", "message": "Phone number is required for users aged 16 and above" },
    { "field": "dateOfBirth", "code": "FUTURE_DATE", "message": "Date of birth cannot be in the future" }
  ]
}
```

### 3.4. Error code table

| HTTP | Internal code | Meaning |
|---|---|---|
| 400 | `MALFORMED_REQUEST` | Malformed JSON syntax |
| 401 | `TOKEN_EXPIRED` / `TOKEN_INVALID` | Token expired or invalid |
| 403 | `PERMISSION_DENIED` | Missing permission |
| 403 | `OUT_OF_SCOPE` | Resource outside the caller's corporate/specialty scope |
| 403 | `MFA_REQUIRED` | Operation requires two-factor authentication |
| 404 | `RESOURCE_NOT_FOUND` | Not found |
| 409 | `DUPLICATE_PATIENT` | Duplicate patient record |
| 409 | `RESOURCE_LOCKED` | Clinical note already signed; cannot be edited directly |
| 409 | `SUBSCRIPTION_CONFLICT` | An active subscription already exists for this account |
| 422 | `VALIDATION_FAILED` | Invalid data |
| 422 | `MEDICINE_NOT_APPROVED` | Medicine not on the MOH-approved catalog |
| 422 | `ALLERGY_CONTRAINDICATION` | Contraindicated due to allergy |
| 429 | `RATE_LIMIT_EXCEEDED` | Rate limit exceeded |
| 502 | `UPSTREAM_ERROR` | External system error (payment gateway, courier) |
| 503 | `SERVICE_DEGRADED` | Service running in degraded mode |
| 504 | `UPSTREAM_TIMEOUT` | External system did not respond |

## 4. Endpoint Catalogue

### 4.1. Patient & Identity Service — `/v1/patients`

Module **M01 — Patient Onboarding & Identity**: registration, eKYC (MyKad/passport), family accounts, consent.

| Method | Path | Description | Permission |
|---|---|---|---|
| POST | `/patients` | Create a patient account | `patient:create` |
| GET | `/patients/{pid}` | Patient detail | `patient:read` |
| PATCH | `/patients/{pid}` | Update patient information | `patient:update` |
| GET | `/patients` | Search patients | `patient:read` |
| POST | `/patients:check-duplicate` | Check for duplicate records | `patient:create` |
| GET | `/patients/{pid}/consultations` | Consultation history (all channels) | `consultation:read` |
| GET | `/patients/{pid}/allergies` | Allergy list | `patient:read` |
| POST | `/patients/{pid}/allergies` | Record an allergy | `allergy:write` |
| GET | `/patients/{pid}/family-members` | List linked family members | `patient:read` |
| POST | `/patients/{pid}/family-members` | Add a parent/child under the account | `patient:update` |
| POST | `/identity/ekyc` | Submit MyKad/passport eKYC verification | `patient:create` |

#### POST /v1/patients — Create a patient account

**Request**
```json
{
  "identification": {
    "type": "MYKAD",
    "number": "850322-14-5678",
    "issuedCountry": "MY"
  },
  "fullName": "Nurul Aisyah binti Rahman",
  "dateOfBirth": "1985-03-22",
  "gender": "FEMALE",
  "nationality": "MY",
  "phoneNumber": "+60123456789",
  "email": "nurul.aisyah@example.com",
  "occupation": "Teacher",
  "residentialAddress": {
    "line1": "12-3, Jalan Damansara",
    "city": "Kuala Lumpur",
    "state": "Wilayah Persekutuan",
    "postcode": "50480",
    "country": "MY"
  },
  "emergencyContact": {
    "fullName": "Ahmad bin Ismail",
    "relationship": "SPOUSE",
    "phoneNumber": "+60129876543"
  },
  "consents": {
    "pdpaProcessing": true,
    "telemedicineTerms": true,
    "marketing": false
  },
  "dataSource": "MOBILE_APP_IOS"
}
```

**Response 201 Created**
```json
{
  "data": {
    "pid": "FEV-P000123456K",
    "fullName": "Nurul Aisyah binti Rahman",
    "dateOfBirth": "1985-03-22",
    "gender": "FEMALE",
    "age": 41,
    "phoneNumber": "+6012****789",
    "identification": { "type": "MYKAD", "number": "850322-**-****" },
    "ekyc": {
      "status": "PENDING",
      "method": "MYKAD_OCR_FACE_MATCH"
    },
    "consents": {
      "pdpaProcessing": true,
      "telemedicineTerms": true,
      "marketing": false,
      "capturedAt": "2027-01-15T09:30:00Z"
    },
    "accountStatus": "ACTIVE",
    "createdAt": "2027-01-15T09:30:00Z"
  },
  "meta": { "requestId": "550e8400-...", "timestamp": "2027-01-15T09:30:03Z" }
}
```

**Response 409 Conflict — duplicate record**
```json
{
  "type": "https://api.fev3r.com/errors/duplicate-patient",
  "title": "Duplicate patient record detected",
  "status": 409,
  "detail": "A record already exists for this MyKad number",
  "instance": "/v1/patients",
  "requestId": "550e8400-...",
  "duplicates": [
    {
      "pid": "FEV-P000098765X",
      "fullName": "Nurul Aisyah binti Rahman",
      "dateOfBirth": "1985-03-22",
      "matchScore": 100,
      "matchedFields": ["mykadNumber", "fullName", "dateOfBirth"],
      "lastConsultationAt": "2026-11-03T08:15:00Z"
    }
  ]
}
```

#### POST /v1/identity/ekyc — MyKad/passport eKYC verification

**Request**
```json
{
  "pid": "FEV-P000123456K",
  "documentType": "MYKAD",
  "documentImageFront": "s3://fev3r-ekyc/uploads/9a1c...front.jpg",
  "documentImageBack": "s3://fev3r-ekyc/uploads/9a1c...back.jpg",
  "selfieImage": "s3://fev3r-ekyc/uploads/9a1c...selfie.jpg",
  "provider": "ONBOARDING_APP"
}
```

**Response 200 — verified**
```json
{
  "data": {
    "pid": "FEV-P000123456K",
    "status": "VERIFIED",
    "documentType": "MYKAD",
    "extracted": {
      "fullName": "Nurul Aisyah binti Rahman",
      "dateOfBirth": "1985-03-22",
      "gender": "FEMALE",
      "nationality": "MY"
    },
    "faceMatchScore": 0.982,
    "livenessPassed": true,
    "verifiedAt": "2027-01-15T09:31:10Z",
    "verificationSource": "EKYC_PROVIDER"
  }
}
```

**Response 503 — eKYC provider unavailable (degraded mode)**
```json
{
  "type": "https://api.fev3r.com/errors/service-degraded",
  "title": "eKYC provider unreachable",
  "status": 503,
  "detail": "Your request has been queued. The system will re-run verification automatically and update the account.",
  "instance": "/v1/identity/ekyc",
  "requestId": "550e8400-...",
  "degradedMode": {
    "fallbackApplied": "PENDING_VERIFICATION",
    "retryScheduledAt": "2027-01-15T10:00:00Z",
    "canProceedWithOnboarding": true
  }
}
```

---

### 4.2. Teleconsultation Service — `/v1/consultations`

Module **M02 — Teleconsultation**: 24/7 chat/voice/video consults, triage, doctor queue/routing, follow-ups. Real-time media runs over WebRTC + a managed SFU media server; secure messaging is used for chat sessions.

| Method | Path | Description | Permission |
|---|---|---|---|
| POST | `/consultations` | Start a consultation (join queue) | `consultation:create` |
| GET | `/consultations/{id}` | Consultation detail | `consultation:read` |
| GET | `/consultations/{id}/summary` | Summary for the doctor console | `consultation:read` |
| POST | `/consultations/{id}/clinical-notes` | Create/update a clinical note | `clinicalNote:write` |
| POST | `/consultations/{id}/clinical-notes/{noteId}:sign` | Digitally sign a clinical note | `clinicalNote:sign` |
| POST | `/consultations/{id}/clinical-notes/{noteId}:amend` | Amend a signed clinical note | `clinicalNote:amend` |
| GET | `/consultations/{id}/clinical-notes/{noteId}/versions` | Version history | `clinicalNote:read` |
| POST | `/consultations/{id}:end` | End the consultation | `consultation:close` |
| GET | `/providers/availability` | Doctor availability / queue routing | `consultation:read` |
| GET | `/icd10` | Search ICD-10 codes | `icd10:read` |

#### POST /v1/consultations — Start a consultation

**Request**
```json
{
  "pid": "FEV-P000123456K",
  "channel": "VIDEO",
  "reasonForVisit": "Persistent cough and mild fever for 3 days",
  "triageAnswers": [
    { "question": "symptomOnset", "answer": "3_DAYS" },
    { "question": "breathingDifficulty", "answer": "NO" }
  ],
  "onBehalfOf": null
}
```

`onBehalfOf` carries a `family-members` ID when a subscriber starts a consultation for a linked parent or child.

**Response 201 Created**
```json
{
  "data": {
    "consultationId": "FEV-CON-2027-0045123",
    "channel": "VIDEO",
    "status": "QUEUED",
    "queuePosition": 3,
    "estimatedWaitMinutes": 4,
    "triagePriority": "ROUTINE",
    "subscriptionCheck": { "plan": "PREMIUM", "coverage": "INCLUDED" },
    "media": {
      "sfuRoomId": "room_9f14e45f",
      "iceServers": ["stun:stun.fev3r.com:3478"],
      "joinTokenUrl": "/v1/consultations/FEV-CON-2027-0045123/media-token"
    },
    "createdAt": "2027-01-15T09:30:00Z"
  }
}
```

#### GET /v1/consultations/{id}/summary — Data for the doctor console

**Response 200**
```json
{
  "data": {
    "consultationId": "FEV-CON-2027-0045123",
    "channel": "VIDEO",
    "status": "IN_PROGRESS",
    "queuePosition": 0,
    "patient": {
      "pid": "FEV-P000123456K",
      "fullName": "Nurul Aisyah binti Rahman",
      "dateOfBirth": "1985-03-22",
      "age": 41,
      "gender": "FEMALE",
      "bloodType": "O+"
    },
    "alerts": [
      { "type": "ALLERGY", "severity": "SEVERE", "substance": "Amoxicillin",
        "reaction": "Anaphylaxis", "recordedAt": "2025-03-12" },
      { "type": "CHRONIC_CONDITION", "icd10": "E11.9",
        "description": "Type 2 diabetes mellitus", "since": "2021-06-15" }
    ],
    "activeMedications": [
      { "medicineName": "Metformin 500mg", "dosage": "1 tablet twice daily",
        "prescribedAt": "2026-12-20", "endsAt": "2027-01-20" }
    ],
    "recentConsultations": [
      { "consultationId": "FEV-CON-2026-0398765", "date": "2026-12-20",
        "channel": "CHAT", "doctor": "Dr. Lim Wei Chen",
        "primaryDiagnosis": { "code": "E11.9", "name": "Type 2 diabetes mellitus" } }
    ],
    "recentHealthRecords": [
      { "recordId": "FEV-HR-2026-0112233", "recordedAt": "2026-12-20T14:20:00Z",
        "type": "LAB_RESULT", "analyte": "HbA1c", "value": "7.8", "unit": "%",
        "referenceRange": "4.0-5.6", "abnormalFlag": "H" }
    ],
    "subscription": {
      "plan": "PREMIUM", "status": "ACTIVE", "coverage": "INCLUDED"
    },
    "noteTemplate": { "templateId": "TPL-GP-V3", "name": "General Practice Consultation" }
  }
}
```

#### POST /v1/consultations/{id}/clinical-notes:sign

**Request**
```json
{
  "signatureMethod": "PLATFORM_ESIGN",
  "signedData": "MIIGyAYJKoZIhvcNAQcCoIIGuTCCBrUCAQExDzANBglghkgBZQMEAgEFADAL...",
  "mmcRegistrationNo": "MMC-58231",
  "signedAt": "2027-01-15T10:05:00Z"
}
```

**Response 200**
```json
{
  "data": {
    "noteId": "FEV-NOTE-2027-0045123-1",
    "version": 1,
    "status": "LOCKED",
    "signature": {
      "signerProviderCode": "DOC0142",
      "signerName": "Dr. Sashidharan Janisein",
      "mmcRegistrationNo": "MMC-58231",
      "signedAt": "2027-01-15T10:05:00Z",
      "timestampAuthority": "https://tsa.fev3r.com",
      "valid": true
    }
  }
}
```

#### GET /v1/providers/availability?specialty=GENERAL_PRACTICE&channel=VIDEO

**Response 200**
```json
{
  "data": {
    "specialty": "GENERAL_PRACTICE",
    "channel": "VIDEO",
    "onlineDoctors": 12,
    "queueDepth": 3,
    "estimatedWaitMinutes": 4,
    "slaTarget": { "medianWaitMinutes": 5, "availability": "24/7" },
    "nextAvailableSlots": [
      { "providerCode": "DOC0142", "name": "Dr. Sashidharan Janisein",
        "availableFrom": "2027-01-15T09:34:00Z" },
      { "providerCode": "DOC0198", "name": "Dr. Lim Wei Chen",
        "availableFrom": "2027-01-15T09:36:00Z" }
    ]
  },
  "meta": { "queryTimeMs": 42 }
}
```

#### GET /v1/icd10?q=pneumonia&limit=10

**Response 200**
```json
{
  "data": [
    { "code": "J18.9", "nameEn": "Pneumonia, unspecified", "chapter": "X",
      "personalUsageCount": 45, "relevanceScore": 0.98 },
    { "code": "J15.9", "nameEn": "Bacterial pneumonia, unspecified", "chapter": "X",
      "personalUsageCount": 12, "relevanceScore": 0.91 }
  ],
  "meta": { "queryTimeMs": 187, "totalMatches": 34 }
}
```

---

### 4.3. Health Records Service — `/v1/health-records`

Module **M03 — Electronic Health Records (EHR)**: digital health records, consultation history, document/lab-result uploads, and connected/shared care. FEV3R carries no medical imaging, so there are no DICOM/PACS endpoints; records interoperate as HL7 FHIR R4 resources.

| Method | Path | Description |
|---|---|---|
| POST | `/health-records` | Create a health record entry |
| GET | `/health-records/{id}` | Health record detail |
| GET | `/patients/{pid}/health-records` | Patient timeline (all records) |
| POST | `/health-records/{id}/documents` | Upload a document / lab result (PDF, image) |
| POST | `/health-records/{id}:share` | Grant shared-care access to another provider |
| POST | `/health-records/{id}:acknowledge` | Doctor acknowledges an abnormal result |
| GET | `/health-records/{id}/fhir` | Export the record as an FHIR R4 resource |

#### POST /v1/health-records

**Request**
```json
{
  "pid": "FEV-P000123456K",
  "consultationId": "FEV-CON-2027-0045123",
  "type": "LAB_RESULT",
  "source": "PATIENT_UPLOAD",
  "clinicalNote": "Diabetes follow-up; suspected respiratory infection",
  "observations": [
    { "analyte": "WBC", "name": "White blood cell count", "value": "12.4",
      "unit": "10*9/L", "referenceRange": "4.0-10.0", "abnormalFlag": "H" },
    { "analyte": "GLU_F", "name": "Fasting glucose", "value": "6.8",
      "unit": "mmol/L", "referenceRange": "3.9-5.6", "abnormalFlag": "H" },
    { "analyte": "HBA1C", "name": "HbA1c", "value": "7.8",
      "unit": "%", "referenceRange": "4.0-5.6", "abnormalFlag": "H" }
  ],
  "recordedBy": "DOC0142"
}
```

**Response 201**
```json
{
  "data": {
    "recordId": "FEV-HR-2027-0334455",
    "pid": "FEV-P000123456K",
    "type": "LAB_RESULT",
    "status": "FINAL",
    "observations": [
      { "observationId": "FEV-OBS-001", "analyte": "WBC", "abnormalFlag": "H" },
      { "observationId": "FEV-OBS-002", "analyte": "GLU_F", "abnormalFlag": "H" },
      { "observationId": "FEV-OBS-003", "analyte": "HBA1C", "abnormalFlag": "H" }
    ],
    "fhir": {
      "resourceType": "Observation",
      "profile": "http://hl7.org/fhir/R4/observation.html",
      "exportUrl": "/v1/health-records/FEV-HR-2027-0334455/fhir"
    },
    "createdAt": "2027-01-15T09:35:00Z"
  }
}
```

#### Webhook: Abnormal result detected (sent to notification-svc)

```json
{
  "eventId": "evt_01HQ8XYZ...",
  "eventType": "AbnormalResultDetected",
  "occurredAt": "2027-01-15T11:12:33Z",
  "data": {
    "recordId": "FEV-HR-2027-0334455",
    "observationId": "FEV-OBS-2027-0887766",
    "patientId": "FEV-P000123456K",
    "consultationId": "FEV-CON-2027-0045123",
    "analyte": "Potassium (K+)",
    "value": "7.2",
    "unit": "mmol/L",
    "referenceRange": "3.5-5.1",
    "criticalThreshold": { "low": 2.5, "high": 6.5 },
    "abnormalFlag": "HH",
    "reviewingDoctor": { "providerCode": "DOC0142", "phone": "+60123456789" },
    "escalationPolicy": {
      "level1": { "target": "REVIEWING_DOCTOR", "channel": "WHATSAPP", "withinMinutes": 5 },
      "level2": { "target": "MEDICAL_DIRECTOR", "channel": "WHATSAPP", "afterMinutes": 15 }
    }
  }
}
```

---

### 4.4. Subscription, Billing & Payments Service — `/v1/subscriptions`, `/v1/payments`

Module **M08 — Subscription, Billing & Payments**: Premium / Value / Access plans, payment gateways, invoicing, revenue recognition. Subscription prices are real product facts and remain in **RM** (stored as integer sen).

| Method | Path | Description |
|---|---|---|
| GET | `/subscriptions/plans` | List available plans and prices |
| POST | `/subscriptions` | Subscribe an account to a plan (starts trial where applicable) |
| GET | `/subscriptions/{id}` | Subscription detail |
| POST | `/subscriptions/{id}:cancel` | Cancel a subscription (requires reason) |
| POST | `/payments` | Record / initiate a payment |
| POST | `/payments/{id}:refund` | Refund a payment (requires reason + elevated permission) |
| GET | `/invoices/{id}` | Invoice detail |

#### GET /v1/subscriptions/plans

**Response 200**
```json
{
  "data": [
    {
      "planCode": "PREMIUM",
      "name": "Premium",
      "billing": [
        { "cycle": "MONTHLY", "amount": 2400, "currency": "MYR" },
        { "cycle": "YEARLY", "amount": 24000, "currency": "MYR" }
      ],
      "features": ["UNLIMITED_CONSULTATIONS", "MEDICATION_DELIVERY_INCLUDED"],
      "freeTrialDays": 7
    },
    {
      "planCode": "VALUE",
      "name": "Value",
      "billing": [ { "cycle": "ONE_TIME", "amount": 7200, "currency": "MYR" } ],
      "features": ["THREE_MONTH_PASS"],
      "freeTrialDays": 0
    },
    {
      "planCode": "ACCESS",
      "name": "Access",
      "billing": [ { "cycle": "FREE", "amount": 0, "currency": "MYR" } ],
      "features": ["CONSULTATIONS_ONLY", "NO_MEDICATION"],
      "freeTrialDays": 0
    }
  ]
}
```

#### POST /v1/subscriptions

**Request**
```http
POST /v1/subscriptions
Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7
```
```json
{
  "pid": "FEV-P000123456K",
  "planCode": "PREMIUM",
  "billingCycle": "MONTHLY",
  "paymentMethod": "FPX",
  "startTrial": true
}
```

**Response 201**
```json
{
  "data": {
    "subscriptionId": "FEV-SUB-2027-0067890",
    "pid": "FEV-P000123456K",
    "planCode": "PREMIUM",
    "billingCycle": "MONTHLY",
    "amount": 2400,
    "currency": "MYR",
    "status": "TRIALING",
    "trial": {
      "active": true,
      "startAt": "2027-01-15T11:45:00Z",
      "endAt": "2027-01-22T11:45:00Z"
    },
    "nextBillingDate": "2027-01-22",
    "paymentMethod": "FPX",
    "createdAt": "2027-01-15T11:45:00Z"
  }
}
```

#### POST /v1/payments

**Request**
```http
POST /v1/payments
Idempotency-Key: 3a1c8e42-9f22-4c11-88de-e07fc1f90ae7
```
```json
{
  "subscriptionId": "FEV-SUB-2027-0067890",
  "gateway": "STRIPE",
  "method": "CARD",
  "amount": 2400,
  "currency": "MYR",
  "gatewayReference": "pi_3PQ7Xy2eZvKYlo2C1a2b3c4d"
}
```

**Response 201**
```json
{
  "data": {
    "paymentId": "FEV-PAY-2027-0099887",
    "subscriptionId": "FEV-SUB-2027-0067890",
    "gateway": "STRIPE",
    "method": "CARD",
    "amount": 2400,
    "currency": "MYR",
    "status": "CONFIRMED",
    "invoice": {
      "invoiceId": "FEV-INV-2027-0067890",
      "status": "ISSUED",
      "invoiceNumber": "INV-2027-000012345",
      "lookupUrl": "https://portal.fev3r.com/invoices/FEV-INV-2027-0067890",
      "issuedAt": "2027-01-15T11:45:35Z"
    },
    "revenueRecognition": [
      { "entryNo": "JE-2027-0123456", "status": "PENDING",
        "note": "Accounting entry will be generated asynchronously within 30 seconds" }
    ]
  }
}
```

#### GET /v1/invoices/{id}

**Response 200**
```json
{
  "data": {
    "invoiceId": "FEV-INV-2027-0067890",
    "subscriptionId": "FEV-SUB-2027-0067890",
    "patient": { "pid": "FEV-P000123456K", "fullName": "Nurul Aisyah binti Rahman" },
    "lines": [
      { "itemCode": "PREMIUM_MONTHLY", "description": "Premium plan — monthly (unlimited consultations + medication delivery)",
        "quantity": 1, "unitAmount": 2400, "amount": 2400, "currency": "MYR" }
    ],
    "summary": {
      "subtotal": 2400,
      "discount": 0,
      "tax": 0,
      "totalPayable": 2400,
      "currency": "MYR"
    },
    "status": "PAID",
    "issuedAt": "2027-01-15T11:45:35Z"
  }
}
```

---

### 4.5. E-Prescription & Pharmacy Service — `/v1/prescriptions`, `/v1/medicines`

Module **M04 — E-Prescription & Pharmacy**: e-prescribing, the 500+ approved medicines catalog, MOH / Poisons Act 1952 compliance.

| Method | Path | Description |
|---|---|---|
| GET | `/medicines` | Search the MOH-approved medicine catalog |
| GET | `/medicines/{code}` | Medicine detail |
| POST | `/prescriptions` | Issue an e-prescription |
| GET | `/prescriptions/{id}` | Prescription detail |
| POST | `/prescriptions/{id}:dispense` | Mark a prescription as dispensed |

#### GET /v1/medicines?q=cefuroxime&limit=10

**Response 200**
```json
{
  "data": [
    { "code": "DRG00456", "name": "Cefuroxime 500mg", "activeIngredient": "Cefuroxime",
      "form": "TABLET", "poisonSchedule": "GROUP_C", "mohApproved": true,
      "shortTermTreatment": true }
  ],
  "meta": { "queryTimeMs": 61, "totalMatches": 3 }
}
```

#### POST /v1/prescriptions — Response 422 (contraindication)

```json
{
  "type": "https://api.fev3r.com/errors/allergy-contraindication",
  "title": "Contraindicated due to allergy",
  "status": 422,
  "detail": "The prescription contains an active ingredient to which the patient has a recorded severe allergy",
  "instance": "/v1/prescriptions",
  "requestId": "550e8400-...",
  "contraindications": [
    {
      "severity": "SEVERE",
      "type": "ALLERGY",
      "medicineName": "Augmentin 625mg",
      "activeIngredient": "Amoxicillin + Clavulanic acid",
      "conflictingSubstance": "Amoxicillin",
      "recordedReaction": "Anaphylaxis",
      "recordedAt": "2025-03-12",
      "blocking": true,
      "overrideAllowed": true,
      "overrideRequires": ["clinicalJustification", "digitalSignature"]
    },
    {
      "severity": "MODERATE",
      "type": "DRUG_DRUG_INTERACTION",
      "medicineA": "Warfarin 5mg",
      "medicineB": "Aspirin 81mg",
      "description": "Increased bleeding risk from additive anticoagulant effect",
      "blocking": false,
      "overrideRequires": ["acknowledgement"]
    }
  ],
  "alternatives": [
    { "medicineCode": "DRG00456", "medicineName": "Cefuroxime 500mg",
      "activeIngredient": "Cefuroxime", "reason": "Same therapeutic class, no recorded allergy",
      "mohApproved": true }
  ]
}
```

---

### 4.6. Finance Service — `/v1/journal-entries`

Module **M08/M12** revenue recognition: subscription and payment events post automatically to the general ledger (MFRS/IFRS-aligned). Reporting/cost figures are expressed in USD.

#### GET /v1/journal-entries/{entryNo}

**Response 200**
```json
{
  "data": {
    "entryNo": "JE-2027-0123456",
    "postingDate": "2027-01-15",
    "period": { "id": "2027-01", "status": "OPEN" },
    "description": "Subscription revenue — FEV-INV-2027-0067890",
    "sourceModule": "BILLING",
    "sourceEventId": "evt_01HQ8ABC...",
    "sourceDocument": {
      "type": "INVOICE",
      "id": "FEV-INV-2027-0067890",
      "url": "/v1/invoices/FEV-INV-2027-0067890"
    },
    "status": "POSTED",
    "isAutoGenerated": true,
    "editable": false,
    "currency": "MYR",
    "lines": [
      { "lineNo": 1, "accountCode": "1111", "accountName": "Cash and cash equivalents",
        "debit": 2400, "credit": 0, "costCenter": "CC-FEV3R-B2C" },
      { "lineNo": 2, "accountCode": "2201", "accountName": "Deferred subscription revenue",
        "debit": 2400, "credit": 0, "costCenter": "CC-FEV3R-B2C" },
      { "lineNo": 3, "accountCode": "5111", "accountName": "Subscription revenue",
        "debit": 0, "credit": 2400, "costCenter": "CC-FEV3R-B2C" }
    ],
    "totals": { "debit": 2400, "credit": 2400, "balanced": true },
    "postedAt": "2027-01-15T11:45:52Z",
    "postedBy": "SYSTEM"
  }
}
```

---

### 4.7. Medication Delivery & Fulfilment Service — `/v1/deliveries`

Module **M05 — Medication Delivery & Fulfilment**: free nationwide delivery, courier/logistics integration, order tracking. Klang Valley targets same-day; nationwide SLA ≥ 95% within 24 hours.

| Method | Path | Description |
|---|---|---|
| POST | `/deliveries` | Create a delivery order from a prescription |
| GET | `/deliveries/{id}` | Delivery detail |
| GET | `/deliveries/{id}/tracking` | Courier tracking timeline |
| POST | `/deliveries/{id}:cancel` | Cancel a delivery order (requires reason) |

#### GET /v1/deliveries/{id}/tracking

**Response 200**
```json
{
  "data": {
    "deliveryId": "FEV-DEL-2027-0451",
    "prescriptionId": "FEV-RX-2027-0334455",
    "pid": "FEV-P000123456K",
    "status": "IN_TRANSIT",
    "courier": { "code": "LALAMOVE", "name": "Lalamove", "trackingNumber": "LLM-889900112" },
    "items": [
      { "medicineCode": "DRG00456", "name": "Cefuroxime 500mg", "quantity": 14, "unit": "TABLET" },
      { "medicineCode": "DRG00123", "name": "Paracetamol 500mg", "quantity": 20, "unit": "TABLET" }
    ],
    "deliveryFee": 0,
    "currency": "MYR",
    "slaTarget": { "zone": "KLANG_VALLEY", "commitment": "SAME_DAY" },
    "deliveryAddress": {
      "line1": "12-3, Jalan Damansara", "city": "Kuala Lumpur",
      "state": "Wilayah Persekutuan", "postcode": "50480", "country": "MY"
    },
    "timeline": [
      { "status": "CREATED", "at": "2027-01-15T12:00:00Z" },
      { "status": "PACKED", "at": "2027-01-15T12:40:00Z", "location": "FEV3R Pharmacy Hub, KL" },
      { "status": "PICKED_UP", "at": "2027-01-15T13:10:00Z" },
      { "status": "IN_TRANSIT", "at": "2027-01-15T13:15:00Z" }
    ],
    "estimatedDeliveryAt": "2027-01-15T15:30:00Z",
    "queryTimeMs": 38
  }
}
```

#### POST /v1/deliveries/{id}:cancel

**Request**
```json
{
  "cancelReason": "Patient requested cancellation; will collect from partner pharmacy instead",
  "initiatedBy": "OPS0007"
}
```

**Response 200**
```json
{
  "data": {
    "deliveryId": "FEV-DEL-2027-0451",
    "status": "CANCELLED",
    "cancelledAt": "2027-01-15T13:30:00Z",
    "courierCancellation": { "courier": "LALAMOVE", "status": "CANCELLED", "feeCharged": 0 },
    "prescriptionStatus": "AWAITING_ALTERNATE_FULFILMENT"
  }
}
```

---

## 5. Rate Limiting

| Group | Limit | Window | Applies to |
|---|---|---|---|
| Internal — staff | 1,000 req | 1 minute / user | Doctor console, ops/admin portal |
| Patient app | 100 req | 1 minute / user | iOS/Android app, patient web |
| Login | 10 req | 15 minutes / IP | Endpoint `/auth/token` |
| Provider availability | 500 req | 1 minute / client | Queue/availability polling |
| Heavy reports | 10 req | 1 minute / user | `/analytics/*` |
| Inbound webhooks | 5,000 req | 1 minute / partner | Payments, courier, WhatsApp |

**Response 429**
```json
{
  "type": "https://api.fev3r.com/errors/rate-limit-exceeded",
  "title": "Rate limit exceeded",
  "status": 429,
  "detail": "You have sent too many requests. Please try again in 42 seconds.",
  "retryAfterSeconds": 42
}
```
Accompanying headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`.

## 6. External Integration APIs

### 6.1. HL7 FHIR R4 — Patient & Encounter resources

FEV3R exposes clinical data as HL7 FHIR R4 resources for connected/shared care and third-party EHR interoperability.

```json
{
  "resourceType": "Patient",
  "id": "FEV-P000123456K",
  "identifier": [
    { "system": "https://fev3r.com/pid", "value": "FEV-P000123456K" },
    { "system": "https://www.jpn.gov.my/mykad", "value": "850322-14-5678" }
  ],
  "name": [ { "family": "Rahman", "given": ["Nurul", "Aisyah"] } ],
  "gender": "female",
  "birthDate": "1985-03-22",
  "telecom": [ { "system": "phone", "value": "+60123456789", "use": "mobile" } ],
  "address": [ { "city": "Kuala Lumpur", "postalCode": "50480", "country": "MY" } ]
}
```

```json
{
  "resourceType": "Encounter",
  "id": "FEV-CON-2027-0045123",
  "status": "in-progress",
  "class": { "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "VR", "display": "virtual" },
  "subject": { "reference": "Patient/FEV-P000123456K" },
  "participant": [
    { "individual": { "reference": "Practitioner/DOC0142", "display": "Dr. Sashidharan Janisein" } }
  ],
  "period": { "start": "2027-01-15T09:34:00Z" }
}
```

### 6.2. HL7 FHIR R4 — MedicationRequest & Observation resources

```json
{
  "resourceType": "MedicationRequest",
  "id": "FEV-RX-2027-0334455",
  "status": "active",
  "intent": "order",
  "medicationCodeableConcept": { "text": "Cefuroxime 500mg" },
  "subject": { "reference": "Patient/FEV-P000123456K" },
  "encounter": { "reference": "Encounter/FEV-CON-2027-0045123" },
  "requester": { "reference": "Practitioner/DOC0142" },
  "dosageInstruction": [ { "text": "1 tablet twice daily for 7 days" } ]
}
```

```json
{
  "resourceType": "Observation",
  "id": "FEV-OBS-2027-0887766",
  "status": "final",
  "code": { "text": "Potassium (K+)" },
  "subject": { "reference": "Patient/FEV-P000123456K" },
  "valueQuantity": { "value": 7.2, "unit": "mmol/L" },
  "referenceRange": [ { "low": { "value": 3.5 }, "high": { "value": 5.1 } } ],
  "interpretation": [ { "coding": [ { "code": "HH", "display": "Critical high" } ] } ]
}
```

### 6.3. Payment gateway webhooks (Stripe / FPX / iPay88 / Billplz)

```http
POST https://api.fev3r.com/v1/webhooks/payment/stripe
Stripe-Signature: t=1800000000,v1=a3f5c9d8e7b6...
```
```json
{
  "id": "evt_3PQ7Xy2eZvKYlo2C",
  "type": "payment_intent.succeeded",
  "data": {
    "object": {
      "id": "pi_3PQ7Xy2eZvKYlo2C1a2b3c4d",
      "amount": 2400,
      "currency": "myr",
      "metadata": { "subscriptionId": "FEV-SUB-2027-0067890", "invoiceId": "FEV-INV-2027-0067890" }
    }
  }
}
```
**Handling**: verify the gateway signature (HMAC for Stripe/Billplz; the returned checksum for FPX/iPay88) → check idempotency by gateway event/transaction ID → publish `SubscriptionPaymentConfirmed` to Kafka → return 200 within ≤ 3 seconds. If internal processing fails, still return 200 and enqueue for retry (prevents the gateway from re-sending repeatedly). The same endpoint pattern applies to `/webhooks/payment/fpx`, `/webhooks/payment/ipay88`, and `/webhooks/payment/billplz`.

### 6.4. Courier / logistics tracking webhook

```http
POST https://api.fev3r.com/v1/webhooks/courier/lalamove
X-Lalamove-Signature: sha256=b7c1e9...
```
```json
{
  "eventId": "cev_889900112",
  "eventType": "DELIVERY_STATUS_UPDATED",
  "occurredAt": "2027-01-15T13:15:00Z",
  "data": {
    "trackingNumber": "LLM-889900112",
    "deliveryId": "FEV-DEL-2027-0451",
    "status": "IN_TRANSIT",
    "driver": { "name": "Faizal", "phone": "+60111234567" },
    "location": { "lat": 3.1478, "lng": 101.6953 },
    "estimatedDeliveryAt": "2027-01-15T15:30:00Z"
  }
}
```
**Handling**: verify signature → map the courier status to the internal delivery lifecycle → publish `DeliveryStatusUpdated` to Kafka → notify the patient via WhatsApp/push.

### 6.5. WhatsApp Business API — notifications

```http
POST https://graph.facebook.com/v20.0/{phone_number_id}/messages
Authorization: Bearer {whatsapp_access_token}
Content-Type: application/json
```
```json
{
  "messaging_product": "whatsapp",
  "to": "+60123456789",
  "type": "template",
  "template": {
    "name": "delivery_out_for_delivery",
    "language": { "code": "en" },
    "components": [
      { "type": "body", "parameters": [
        { "type": "text", "text": "FEV-DEL-2027-0451" },
        { "type": "text", "text": "3:30 PM" }
      ] }
    ]
  }
}
```
Inbound delivery-status and message callbacks arrive at `POST /v1/webhooks/whatsapp`; the endpoint verifies the `X-Hub-Signature-256` header, then publishes `NotificationDelivered` / `PatientReplied` events to Kafka for the CRM & engagement service.

## 7. API Lifecycle Management

| Stage | Policy |
|---|---|
| Publishing | OpenAPI 3.1 spec auto-generated from code (springdoc), published to Confluence + internal SwaggerUI |
| Non-breaking change | Adding optional fields or new endpoints — permitted within the same version |
| Breaking change | Requires a version increment (`/v2`), announced 90 days in advance |
| Deprecation | Returns `Deprecation: true` and `Sunset: <date>` headers; every call is logged |
| End of support | After a minimum of 12 months from the release of the new version |
| Contract Testing | Pact broker runs in the pipeline and blocks merges that break a consumer contract |
