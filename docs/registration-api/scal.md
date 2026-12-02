# Supplier Conformance Assessment List: Registrations API v1.0

These are the tests a DTx supplier runs, with evidence from their own system, before HealthStore accepts a product onto the Registrations API. HealthStore QA reviews the completed list. Completed copies are not stored in this repository.

The supplier's backend makes two calls during the patient's NHS login sign-in to the supplier's app. This is not the earlier NHS login in the NHS App.

1. `GET /registrations`, straight after the supplier's own NHS login `/userinfo` call.
2. `POST /registrations/{registration-id}/tasks`, one `Task` per open registration, in the same sign-in.

The full contract is in [`resources.md`](resources.md) and [`fhir.md`](fhir.md). The POST is the only acknowledgement endpoint in v1.0. Activation, deactivation, off-boarding and retraction come later, on the same path. See [`lifecycle.md`](lifecycle.md).

## How the app connects

The Registrations API is served through NHS England API Management, with user-restricted access through NHS login.

- The supplier registers one application per product per environment on the [NHS API platform developer portal](https://onboarding.prod.api.platform.nhs.uk/). Its `productid` attribute is set at onboarding. The supplier also gives HealthStore its NHS login `client_id`.
- At each sign-in, the app exchanges the patient's P9 NHS login ID token at `/oauth2/token`, and calls both endpoints with `Authorization: Bearer <access_token>`.
- The app doesn't send `NHSD-ID-Token` or `NHSE-Product-ID`. API Management replaces any copies the app sends.
- HealthStore verifies the ID token on both calls: its signature, `iss`, `exp`, `aud`, P9 proofing and NHS number.

## Filling it in

- **Evidence** is a captured request and response, or a log, from the supplier's system.
- **Result** is Pass, Fail or N/A. Give a reason for N/A.

## Authentication

Each application belongs to one product in one environment. The access token fixes the supplier, the product and the patient.

| ID | Test | Expected | Evidence | Result |
| --- | --- | --- | --- | --- |
| SCAL-AUTH-01 | Token exchange at `/oauth2/token` with `grant_type` `urn:ietf:params:oauth:grant-type:token-exchange`. `subject_token` is the patient's P9 ID token, with `subject_token_type` `urn:ietf:params:oauth:token-type:id_token`. The `client_assertion` is a single-use RS512-signed JWT: `iss` and `sub` are the API key, `aud` is the token endpoint, `jti` is unique, and `exp` is at most 5 minutes away | `200` with an `access_token` and `expires_in`. The next `GET /registrations` succeeds without the app setting `NHSD-ID-Token` | | |
| SCAL-AUTH-02 | Call either endpoint with no bearer token, or an expired or invalid one | `401` from API Management. The app gets a new access token and retries | | |
| SCAL-AUTH-03 | Token exchange with an expired ID token, or one below P9 | Refused by API Management at the token exchange. The app doesn't call the Registrations API. Expired: the patient signs in again. Below P9: the patient is told they need a P9 NHS login | | |

## GET /registrations

Called at every NHS login sign-in to the supplier's app. No body. The app sends `Authorization: Bearer <access_token>`, `X-Request-ID` (a GUID) and, optionally, `X-Correlation-ID`. It ignores elements it doesn't recognise and still processes the registration.

| ID | Test | Expected | Evidence | Result |
| --- | --- | --- | --- | --- |
| SCAL-GET-01 | One open registration | `200` `application/fhir+json` searchset Bundle, `total` 1. The `ServiceRequest` has the registration id (system `https://fhir.dtx.national.nhs.uk/Id/registration`), intervention code, contracting organisation ODS code, and the contained `Patient` has the administrative gender. Gender is always present: `male`, `female`, `other` or `unknown`, from PDS gender codes `1`, `2`, `9` and `0`. `other` is the Data Dictionary's indeterminate code. `unknown` means PDS holds no value | | |
| SCAL-GET-02 | Interim demographics | The contained `Patient` has `gender`, `name.given` and, when PDS holds them, `email` and `phone`. It never has family name, date of birth or NHS number. The app takes each item from `/userinfo` when its scopes allow, falls back to the contained `Patient`, and copes with `email` or `phone` missing. The interim demographics will be withdrawn for all suppliers on an agreed date, through a versioned change | | |
| SCAL-GET-03 | Nothing open | `200` `application/fhir+json` searchset Bundle, `total` 0, `entry` `[]` | | |
| SCAL-GET-04 | Two open registrations | `200` `application/fhir+json` searchset Bundle, `total` 2, each entry with its own registration id | | |

## POST /registrations/{registration-id}/tasks

One call per registration from the GET, in the same sign-in, with `Content-Type: application/fhir+json` and `X-Request-ID`. No call when the Bundle is empty. `status` is the Task's own workflow status, and any valid FHIR code works. `intent` is `order`.

| ID | Test | Expected | Evidence | Result |
| --- | --- | --- | --- | --- |
| SCAL-POST-01 | `businessStatus` `registered`, no `statusReason` | `200`, empty body | | |
| SCAL-POST-02 | `businessStatus` `registered`, `statusReason` `already-registered` | `200`, empty body | | |
| SCAL-POST-03 | `businessStatus` `rejected`, `statusReason` `licence-exhausted` | `200`, empty body | | |
| SCAL-POST-04 | `businessStatus` `rejected`, `statusReason` `intervention-not-configured`, used when the intervention or contracting organisation isn't set up | `200`, empty body | | |
| SCAL-POST-05 | `businessStatus` `rejected`, `statusReason` `other`, with a `note` that holds no patient data | `200`, empty body | | |
| SCAL-POST-06 | Two open registrations | Two calls, one `Task` each, using each entry's registration id. Not one Bundle of Tasks. `200` on each | | |

## Non-functional

Copied from the programme's Non-Functional Requirements (Private Beta). Latency targets are p95 unless stated otherwise. Ask HealthStore for the full NFRs.

| ID | Test | Expected | Evidence | Result |
| --- | --- | --- | --- | --- |
| SCAL-NFR-01 | NFR-P11-F. Within 10 seconds of receiving HealthStore's response to `GET /registrations`, the supplier shows the patient one of: their prescribed therapeutic (registration found and processed); an error page explaining they have not been prescribed this therapeutic through HealthStore (no registration found); or an error page (registration found but could not be processed). Until then, a loading page is shown (for example, "Please wait while we create your new account") | Outcome shown within 10 seconds of the GET response, with a loading page displayed in the meantime | | |
| SCAL-NFR-02 | NFR-P11-I. The supplier processes the registration and posts the `registered` or `rejected` FHIR `Task` within 10 seconds | `Task` posted within 10 seconds | | |
| SCAL-NFR-03 | NFR-P03-S. The supplier handles 15,000 patient sign-ins in 5 minutes (50 a second for 300 seconds), posting 15,000 lifecycle `Task` events, while still meeting the other NFRs | NFR-P11-F and NFR-P11-I still met during the spike | | |
| SCAL-NFR-04 | NFR-R06. DTx supplier availability (Silver) | Minimum 99.50% availability, 08:00–18:00 Monday to Friday excluding bank holidays | | |
| SCAL-NFR-05 | NFR-R08. Disaster recovery: Recovery Time Objective (RTO) | RTO ≤ 4 hours | | |
| SCAL-NFR-06 | NFR-R09. Disaster recovery: Recovery Point Objective (RPO) | RPO ≤ 24 hours | | |

## Recoverability

The app recovers from the failures in the [error table](resources.md#errors). A retry resends the same `X-Request-ID`. A terminal error is never resent unchanged: the app takes the action in the table, then makes a call that succeeds. A stub of the API can produce errors the supplier can't trigger against HealthStore.

| ID | Test | Expected | Evidence | Result |
| --- | --- | --- | --- | --- |
| SCAL-REC-01 | `429` `TOO_MANY_REQUESTS` | Wait at least `Retry-After` seconds, then resend | Logs of the `429`, the wait, and the later success | |
| SCAL-REC-02 | `503` `SYSTEM_UNAVAILABLE`, or a timeout, from HealthStore or API Management, including a cold start | Retry with exponential backoff. If a GET runs out of retries, the registration comes back at the next sign-in. A timed-out POST may already be recorded, so resending the same `Task` is safe and returns `200`. If the POST's retries run out, the next GET shows whether it was recorded | Logs of the failure, the retries, and the later success or the next sign-in | |
| SCAL-REC-03 | Each terminal code in the error table: `INVALID_FHIR_STRUCTURE`, `MISSING_VALUE`, `INVALID_VALUE`, `INVALID_CODE`, `MISSING_HEADER`, `NO_ACCESS`, `TOKEN_INVALID`, `TOKEN_EXPIRED`, `WRONG_AUDIENCE`, `PROOFING_BELOW_P9`, `NHS_NUMBER_MISSING`, `REFERENCE_NOT_FOUND` | `NO_ACCESS`: get a new access token, or check the `productid` with onboarding. `TOKEN_INVALID`, `TOKEN_EXPIRED`: sign the patient in again and exchange a new token. `WRONG_AUDIENCE`: raise with onboarding. `PROOFING_BELOW_P9`: the patient needs a P9 NHS login. `NHS_NUMBER_MISSING`: raise with HealthStore, as this is unexpected. Any other code: fix the request or configuration | A log per error class of the failure, the action taken, and the later success | |
| SCAL-REC-04 | Unconfigured or missing contracting organisation ODS code on a registration | The app does not crash or stall. It shows the patient an error page (NFR-P11-F) and posts a `rejected` `Task` with `statusReason` `intervention-not-configured`. Once the contracting organisation is configured on the supplier's platform, a subsequent registration for that ODS code succeeds | Logs of the GET with the unconfigured or missing ODS code, the patient-facing error, the `rejected` `Task`, and a later successful registration once configured | |
