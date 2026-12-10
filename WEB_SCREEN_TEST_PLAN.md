# Web Screen Test Plan — HA Membership Platform (staff web app)

Built from `docs/SCREEN_KEYS.md`, `docs/API_CATALOGUE.md` › Screen coverage, `docs/RELEASES.md` and `api/ha_openapi.yaml` (generated 2026-12-10).

## Scope

- **31 web (staff) screens**, in the order of `docs/SCREEN_KEYS.md`. The 33 member-app (phone) screens are left out: J1–J11, J_*, S1–S8, E1–E2, M1. D74 fixes the 33/31 split.
- **Endpoints**: the operations that the Screen coverage row of each screen names. Only operations in a released batch (R1–R15) or in R0 (core) are listed. RELEASES.md says a screen must not call any other operation, so each section ends with a line naming the operations left out. Every release status was checked against the `x-release` tag in `api/ha_openapi.yaml`.
- Every screen also calls `POST /v1/auth/refresh` and `POST /v1/auth/logout` through the app session. Those calls aren't repeated in each section.

## Headers on every call

| Header | When |
|---|---|
| `Authorization: Bearer <staff JWT>` | always (staff OIDC session) |
| `X-Screen: <Screen Key>` | every write, and the sign-in calls. Use the key from the section heading |
| `X-Request-Id` | every write |
| `Idempotency-Key` | every POST that creates or acts. A repeat with a different body gives 422 `idempotency_key_reused` |
| `If-Match: <version>` | every PATCH. A stale version gives 412 `precondition_failed` |
| `X-Reason` | mandatory where the table says **X-Reason required** (correct, rescind, override, waive, decline, status change, moves and skips). Send `QA-Punith-<why>` |

## Permitted staff roles: how to read the role column

The API checks each endpoint's permission code (`x-permission`) against `audit.role_permission`. The role→permission seed (`db/seed/00_platform.sql`) **is not in this repo**, and the API does not publish it (see `src/screens/Admin.tsx`). The role column is built from the grants the docs state:

| Permission | Roles | Source |
|---|---|---|
| `config.read` / `config.edit` | all staff / super_admin | D22 |
| `application.read`, `application.manage`, `enquiry.manage`, `member.read`, `member.manage`, `message.manage`, `migration.run`, `report.run`, `review.check`, `export.run` | membership | `GET /v1/me` staff example in the OpenAPI file |
| `application.read` | committee, committee_chair (no documents) | D91 |
| `review.check` | membership, finance, ops_compliance, super_admin (+ ops_lead) | D94, D153 |
| `review.sign`, `access.review` | super_admin, ops_compliance (not ops_lead) | D94, D153 |
| `document.verify` | ops_compliance only (+ ops_lead) | D117, D153 |
| `membership.activate` | super_admin only | D117 |
| `committee.record` | the Committee | D47 |
| `report.run`, `export.run` | + committee (per-report allowlist) | D157 |
| `invoice.manage` | finance; **not** super_admin | D148, D150 |
| `user.manage`, `decision.approve` | super_admin | RELEASES R11, R5 |
| `retention.restrict` | ops_compliance (+ ops_lead) | RELEASES R7, D153 |
| `ops_lead` | holds the ops_compliance grants except `review.sign` and `access.review` | D153 |

A role marked **†** is **inferred** from the role's sidebar (`src/auth/roles.ts`) and isn't confirmed by a documented grant. Before you rely on a negative (403) test for that role, check it with `GET /v1/me` › `permissions` while signed in as the role.

## Test data conventions

- Test names and free text start with **`QA-Punith-`**. Codes that must be snake_case (`value_code`, `event_code`, `template_code`, `sla_code`, `process_kind`, `step_code`, dictionary `code`) use **`qa_punith_`**, because the prefix with a hyphen and capitals would break the code format.
- Test emails use `qa.punith.*@example.com`.
- `{{…}}` values are Postman environment variables. Fill each one with a real id from the matching GET call before you send.
- Every body below was checked against its request schema in `api/ha_openapi.yaml`: required fields, enums, patterns, formats. Code values such as `reason_code`, `contact_type`, `kind` and `fee_code` come from tenant lists, so first confirm each one exists with `GET /v1/config/lists` or `GET /v1/config/dictionaries/{dictionary}`.

---

## 1. Leads

**Screen Key (`X-Screen`):** `Leads`  
**Screen:** Enquiries — interest before an application

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/leads` | R4 | `enquiry.manage` | membership · super_admin† | — |
| 2 | POST | `/v1/leads` | R4 | `enquiry.manage` | membership · super_admin† | Idempotency-Key |
| 3 | PATCH | `/v1/leads/{id}` | R4 | `enquiry.manage` | membership · super_admin† | If-Match |
| 4 | POST | `/v1/leads/{id}/invite` | R4 | `enquiry.manage` | membership · super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/leads`

  ```json
  {
    "source_code": "event",
    "name": "QA-Punith-Lead-Ananya",
    "email": "qa.punith.lead01@example.com",
    "mobile": "+919800000101",
    "note": "QA-Punith-Met at Dec angel meet",
    "referrer_name": "QA-Punith-Referrer-Kiran"
  }
  ```
- `PATCH /v1/leads/{id}`

  ```json
  {
    "name": "QA-Punith-Lead-Ananya-Updated",
    "note": "QA-Punith-Called back, keen to apply"
  }
  ```
- `POST /v1/leads/{id}/invite`

  ```json
  {
    "channel": "email"
  }
  ```

---

## 2. Intake

**Screen Key (`X-Screen`):** `Intake`  
**Screen:** Stage 1 · Application received — check, screen, share with Committee

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/applications` | R0 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/applications/{id}/full` | R0 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | GET | `/v1/parties/{id}/profile` | R3 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 4 | GET | `/v1/members/{id}` | R7 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 5 | PATCH | `/v1/applications/{id}` | R0 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | If-Match |
| 6 | PATCH | `/v1/parties/{id}` | R7 | `member.manage` | membership · super_admin† | If-Match; **X-Reason required** |
| 7 | PATCH | `/v1/parties/{id}/profile` | R3 | `member.manage` | membership · super_admin† | If-Match |
| 8 | POST | `/v1/parties/{id}/delegates/propose` | R15 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 9 | POST | `/v1/applications/{id}/assign` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 10 | POST | `/v1/applications/{id}/checks` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 11 | POST | `/v1/applications/{id}/flags` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 12 | POST | `/v1/applications/{id}/information-required` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 13 | POST | `/v1/applications/{id}/share` | R0 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 14 | POST | `/v1/flags/{id}/clear` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |

**Sample request bodies**

- `PATCH /v1/applications/{id}`

  ```json
  {
    "fatca_us_person": false,
    "crs_tax_residence": "IN",
    "pep": false,
    "pep_detail": null,
    "holds_accreditation": false
  }
  ```
- `PATCH /v1/parties/{id}`

  ```json
  {
    "legal_name": "QA-Punith-Investor-Ritu-Sharma",
    "display_name": "QA-Punith-Ritu",
    "residency": "resident",
    "community_line": "QA-Punith-Community-Line",
    "cheque_band_min": {
      "amount": "500000.00",
      "currency": "INR"
    },
    "cheque_band_max": {
      "amount": "2500000.00",
      "currency": "INR"
    }
  }
  ```
- `PATCH /v1/parties/{id}/profile`

  ```json
  {
    "what_they_bring": "QA-Punith-Operator in SaaS and fintech",
    "community_line": "QA-Punith-Hyderabad founders circle",
    "referred_by_text": "QA-Punith-Referrer-Kiran",
    "contact_points": [
      {
        "kind": "email",
        "value": "qa.punith.profile01@example.com",
        "is_primary": true
      }
    ]
  }
  ```
- `POST /v1/parties/{id}/delegates/propose`

  ```json
  {
    "name": "QA-Punith-Assistant-Meera",
    "destination": "qa.punith.assistant01@example.com",
    "scopes": [
      "forms",
      "documents"
    ],
    "note": "QA-Punith-Office assistant proposed by Ops"
  }
  ```
- `POST /v1/applications/{id}/assign`

  ```json
  {
    "owner_user_id": "{{ops_user_id}}",
    "reason": "QA-Punith-Assign to intake owner"
  }
  ```
- `POST /v1/applications/{id}/checks`

  ```json
  {
    "check_types": [
      "ckyc",
      "aml"
    ]
  }
  ```
- `POST /v1/applications/{id}/flags`

  ```json
  {
    "text": "QA-Punith-Flag-Cheque band above usual range",
    "severity": "attention"
  }
  ```
- `POST /v1/applications/{id}/information-required`

  ```json
  {
    "items": [
      "QA-Punith-Missing-Address-Proof"
    ],
    "message": "QA-Punith-Please upload a recent address proof"
  }
  ```
- `POST /v1/applications/{id}/share`: no request body
- `POST /v1/flags/{id}/clear`

  ```json
  {
    "reason": "QA-Punith-Flag reviewed, no concern",
    "comment": "QA-Punith-Cleared at intake"
  }
  ```

*Not released, so left out: `GET /v1/search`*

---

## 3. Request

**Screen Key (`X-Screen`):** `Request`  
**Screen:** Stage 4 · Request — documents after payment (email / WhatsApp preview)

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/templates/{code}/preview` | R9 | `message.manage` | membership · ops_lead†, super_admin† | — |
| 2 | POST | `/v1/cases/{id}/request-outstanding` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 3 | PATCH | `/v1/messages/{id}` | R9 | `message.manage` | membership · ops_lead†, super_admin† | If-Match |

**Sample request bodies**

- `POST /v1/cases/{id}/request-outstanding`

  ```json
  {
    "channel": "email",
    "due_on": "2026-12-20",
    "body_override": "QA-Punith-Please share the outstanding documents by 20 Dec"
  }
  ```
- `PATCH /v1/messages/{id}`

  ```json
  {
    "subject": "QA-Punith-Documents reminder",
    "body": "QA-Punith-Hello, a gentle reminder to upload your documents.",
    "channel": "email"
  }
  ```

---

## 4. Main

**Screen Key (`X-Screen`):** `Main`  
**Screen:** Ops home — Today, with Committee, Finance and activation work

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/today` | R0 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/cases` | R4 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | GET | `/v1/approvals/summary` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 4 | GET | `/v1/reviews` | R9 | `review.check` | membership, finance, ops_compliance, ops_lead, super_admin | — |

*Not released, so left out: `GET /v1/renewals`, `GET /v1/search`*

---

## 5. FollowUps

**Screen Key (`X-Screen`):** `FollowUps`  
**Screen:** Follow-ups — every message and call before it goes: send now, move, skip; held and not delivered

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/messages` | R9 | `message.manage` | membership · ops_lead†, super_admin† | — |
| 2 | GET | `/v1/tasks` | R9 | `message.manage` | membership · ops_lead†, super_admin† | — |
| 3 | POST | `/v1/messages/{id}/send-now` | R9 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key |
| 4 | POST | `/v1/messages/{id}/move` | R9 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 5 | POST | `/v1/messages/{id}/skip` | R9 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 6 | POST | `/v1/messages/{id}/hold` | R9 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key |
| 7 | POST | `/v1/messages/{id}/release` | R9 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key |
| 8 | POST | `/v1/messages/combine` | R9 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key |
| 9 | POST | `/v1/tasks/{id}/done` | R9 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key |
| 10 | POST | `/v1/tasks/{id}/move` | R9 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key |
| 11 | POST | `/v1/threads/{id}/staff-turns` | R15 | `message.manage` | membership · ops_lead†, super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/messages/{id}/send-now`: no request body
- `POST /v1/messages/{id}/move`

  ```json
  {
    "scheduled_for": "2026-12-16T10:00:00+05:30",
    "reason": "QA-Punith-Member asked for next week"
  }
  ```
- `POST /v1/messages/{id}/skip`

  ```json
  {
    "reason": "QA-Punith-Already spoke on call",
    "comment": "QA-Punith-Skip this reminder"
  }
  ```
- `POST /v1/messages/{id}/hold`

  ```json
  {
    "reason": "QA-Punith-Hold until member returns",
    "comment": "QA-Punith-Travelling"
  }
  ```
- `POST /v1/messages/{id}/release`: no request body
- `POST /v1/messages/combine`

  ```json
  {
    "person_id": "{{person_id}}",
    "date": "2026-12-16"
  }
  ```
- `POST /v1/tasks/{id}/done`

  ```json
  {
    "comment": "QA-Punith-Call completed"
  }
  ```
- `POST /v1/tasks/{id}/move`

  ```json
  {
    "due_on": "2026-12-17",
    "reason": "QA-Punith-Member unavailable today"
  }
  ```
- `POST /v1/threads/{id}/staff-turns`

  ```json
  {
    "text": "QA-Punith-Hello from HA Ops, your documents are under review."
  }
  ```

---

## 6. Case

**Screen Key (`X-Screen`):** `Case`  
**Screen:** Stage 4 · Case view — five status tracks (click items)

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/cases/{id}` | R4 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/cases/{id}/checklist` | R4 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | GET | `/v1/members/{id}/timeline` | R7 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 4 | GET | `/v1/applications/{id}/full` | R0 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 5 | GET | `/v1/members/{id}/money` | R6 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 6 | GET | `/v1/documents/{id}/download` | R3 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Committee opens no document (S4) |
| 7 | POST | `/v1/parties/{id}/documents` | R3 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 8 | POST | `/v1/documents/{id}/complete` | R3 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 9 | POST | `/v1/parties/{id}/refresh` | R7 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 10 | POST | `/v1/cases/{id}/pause-reminders` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 11 | POST | `/v1/cases/{id}/request-outstanding` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 12 | POST | `/v1/cases/{id}/hold` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 13 | POST | `/v1/parties/{id}/delegates/propose` | R15 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/parties/{id}/documents`

  ```json
  {
    "document_kind": "address_proof",
    "checklist_item_id": "{{checklist_item_id}}",
    "content_type": "application/pdf",
    "size": 245760,
    "file_name": "QA-Punith-Address-Proof.pdf"
  }
  ```
- `POST /v1/documents/{id}/complete`: no request body
- `POST /v1/parties/{id}/refresh`: no request body
- `POST /v1/cases/{id}/pause-reminders`

  ```json
  {
    "until": "2026-12-31",
    "reason_code": "travelling",
    "note": "QA-Punith-Member travelling till year end",
    "pause_sla_clock": false
  }
  ```
- `POST /v1/cases/{id}/request-outstanding`

  ```json
  {
    "channel": "email",
    "due_on": "2026-12-20",
    "body_override": "QA-Punith-Please share the outstanding documents by 20 Dec"
  }
  ```
- `POST /v1/cases/{id}/hold`

  ```json
  {
    "reason": "QA-Punith-Waiting on HA decision",
    "comment": "QA-Punith-Case on hold"
  }
  ```
- `POST /v1/parties/{id}/delegates/propose`

  ```json
  {
    "name": "QA-Punith-Assistant-Meera",
    "destination": "qa.punith.assistant01@example.com",
    "scopes": [
      "forms",
      "documents"
    ],
    "note": "QA-Punith-Office assistant proposed by Ops"
  }
  ```

---

## 7. Overdue

**Screen Key (`X-Screen`):** `Overdue`  
**Screen:** Stage 4 · Escalated & stale — Overdue view

> List with `GET /v1/cases?status=escalated`.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/cases` | R4 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | POST | `/v1/cases/{id}/escalate` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 3 | POST | `/v1/cases/{id}/pause-reminders` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 4 | POST | `/v1/cases/{id}/resume-reminders` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 5 | POST | `/v1/cases/{id}/assign` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 6 | POST | `/v1/cases/{id}/log` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 7 | POST | `/v1/cases/{id}/close` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/cases/{id}/escalate`

  ```json
  {
    "assignee_user_id": "{{ops_lead_user_id}}",
    "due_on": "2026-12-12",
    "reason": "QA-Punith-Past SLA, escalate to Ops lead",
    "comment": "QA-Punith-No response in 14 days"
  }
  ```
- `POST /v1/cases/{id}/pause-reminders`

  ```json
  {
    "until": "2026-12-31",
    "reason_code": "travelling",
    "note": "QA-Punith-Member travelling till year end",
    "pause_sla_clock": false
  }
  ```
- `POST /v1/cases/{id}/resume-reminders`

  ```json
  {
    "comment": "QA-Punith-Member is back, resume reminders"
  }
  ```
- `POST /v1/cases/{id}/assign`

  ```json
  {
    "assignee_user_id": "{{membership_user_id}}",
    "due_on": "2026-12-18",
    "reason": "QA-Punith-Rebalance workload",
    "comment": "QA-Punith-Reassigned"
  }
  ```
- `POST /v1/cases/{id}/log`

  ```json
  {
    "contact_type": "call",
    "at": "2026-12-10T11:30:00+05:30",
    "duration_s": 180,
    "note": "QA-Punith-Spoke to applicant, documents by Friday",
    "treat_as_response": true,
    "next_due_on": "2026-12-13"
  }
  ```
- `POST /v1/cases/{id}/close`

  ```json
  {
    "reason": "QA-Punith-Applicant not proceeding",
    "reason_code": "not_proceeding",
    "comment": "QA-Punith-Closed after two follow-ups"
  }
  ```

---

## 8. Item

**Screen Key (`X-Screen`):** `Item`  
**Screen:** Stage 4/5 · Checklist item — verify / reject / waive

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/cases/{id}/checklist` | R4 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/documents/{id}/download` | R3 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Committee opens no document (S4) |
| 3 | POST | `/v1/checklist-items/{id}/request` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 4 | POST | `/v1/checklist-items/{id}/received` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 5 | POST | `/v1/checklist-items/{id}/verify` | R4 | `document.verify` | ops_compliance, ops_lead | Idempotency-Key |
| 6 | POST | `/v1/checklist-items/{id}/reject` | R4 | `document.verify` | ops_compliance, ops_lead | Idempotency-Key; **X-Reason required** |
| 7 | POST | `/v1/checklist-items/{id}/waive` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 8 | POST | `/v1/parties/{id}/documents` | R3 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 9 | POST | `/v1/documents/{id}/complete` | R3 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/checklist-items/{id}/request`

  ```json
  {
    "due_on": "2026-12-20",
    "template_code": "document_request_email",
    "note": "QA-Punith-Please upload address proof"
  }
  ```
- `POST /v1/checklist-items/{id}/received`

  ```json
  {
    "received_note": "QA-Punith-Original seen at office, copy scanned"
  }
  ```
- `POST /v1/checklist-items/{id}/verify`

  ```json
  {
    "document_id": "{{document_id}}",
    "valid_to": "2027-12-31",
    "comment": "QA-Punith-Verified against original"
  }
  ```
- `POST /v1/checklist-items/{id}/reject`

  ```json
  {
    "reason": "QA-Punith-Image blurred, please retake",
    "comment": "QA-Punith-Name not readable"
  }
  ```
- `POST /v1/checklist-items/{id}/waive`

  ```json
  {
    "reason": "QA-Punith-Not applicable for resident individual",
    "comment": "QA-Punith-Waiver requested"
  }
  ```
- `POST /v1/parties/{id}/documents`

  ```json
  {
    "document_kind": "address_proof",
    "checklist_item_id": "{{checklist_item_id}}",
    "content_type": "application/pdf",
    "size": 245760,
    "file_name": "QA-Punith-Address-Proof.pdf"
  }
  ```
- `POST /v1/documents/{id}/complete`: no request body

*Not released, so left out: `GET /v1/records/{table}/{id}/history`*

---

## 9. Actions

**Screen Key (`X-Screen`):** `Actions`  
**Screen:** Case actions — log call, pause, reassign, change type

> Lists read: `contact_type`, `reminder_pause_reason`.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/cases/{id}` | R4 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/config/lists` | R0 | `config.read` | all staff roles | — |
| 3 | POST | `/v1/cases/{id}/log` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 4 | POST | `/v1/cases/{id}/pause-reminders` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 5 | POST | `/v1/cases/{id}/resume-reminders` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 6 | POST | `/v1/cases/{id}/assign` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 7 | PATCH | `/v1/parties/{id}` | R7 | `member.manage` | membership · super_admin† | If-Match; **X-Reason required** |
| 8 | POST | `/v1/parties/{id}/delegates/propose` | R15 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 9 | POST | `/v1/parties/{id}/delegates/{person}/suspend` | R12 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |

**Sample request bodies**

- `POST /v1/cases/{id}/log`

  ```json
  {
    "contact_type": "call",
    "at": "2026-12-10T11:30:00+05:30",
    "duration_s": 180,
    "note": "QA-Punith-Spoke to applicant, documents by Friday",
    "treat_as_response": true,
    "next_due_on": "2026-12-13"
  }
  ```
- `POST /v1/cases/{id}/pause-reminders`

  ```json
  {
    "until": "2026-12-31",
    "reason_code": "travelling",
    "note": "QA-Punith-Member travelling till year end",
    "pause_sla_clock": false
  }
  ```
- `POST /v1/cases/{id}/resume-reminders`

  ```json
  {
    "comment": "QA-Punith-Member is back, resume reminders"
  }
  ```
- `POST /v1/cases/{id}/assign`

  ```json
  {
    "assignee_user_id": "{{membership_user_id}}",
    "due_on": "2026-12-18",
    "reason": "QA-Punith-Rebalance workload",
    "comment": "QA-Punith-Reassigned"
  }
  ```
- `PATCH /v1/parties/{id}`

  ```json
  {
    "legal_name": "QA-Punith-Investor-Ritu-Sharma",
    "display_name": "QA-Punith-Ritu",
    "residency": "resident",
    "community_line": "QA-Punith-Community-Line",
    "cheque_band_min": {
      "amount": "500000.00",
      "currency": "INR"
    },
    "cheque_band_max": {
      "amount": "2500000.00",
      "currency": "INR"
    }
  }
  ```
- `POST /v1/parties/{id}/delegates/propose`

  ```json
  {
    "name": "QA-Punith-Assistant-Meera",
    "destination": "qa.punith.assistant01@example.com",
    "scopes": [
      "forms",
      "documents"
    ],
    "note": "QA-Punith-Office assistant proposed by Ops"
  }
  ```
- `POST /v1/parties/{id}/delegates/{person}/suspend`

  ```json
  {
    "reason": "QA-Punith-Investor to confirm the delegate",
    "comment": "QA-Punith-Suspended pending confirmation"
  }
  ```

---

## 10. Verify

**Screen Key (`X-Screen`):** `Verify`  
**Screen:** Stage 5 · Verify — KYC checks and both signed documents

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/parties/{id}/documents` | R3 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/documents/{id}/download` | R3 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Committee opens no document (S4) |
| 3 | GET | `/v1/signing-sessions/{id}` | R12 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 4 | GET | `/v1/applications/{id}/full` | R0 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 5 | GET | `/v1/parties/{id}/accreditation` | R4 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 6 | POST | `/v1/parties/{id}/accreditation/verify` | R4 | `document.verify` | ops_compliance, ops_lead | Idempotency-Key |
| 7 | POST | `/v1/checklist-items/{id}/verify` | R4 | `document.verify` | ops_compliance, ops_lead | Idempotency-Key |
| 8 | POST | `/v1/checklist-items/{id}/reject` | R4 | `document.verify` | ops_compliance, ops_lead | Idempotency-Key; **X-Reason required** |
| 9 | POST | `/v1/verifications/{id}/override` | R4 | `document.verify` | ops_compliance, ops_lead | Idempotency-Key; **X-Reason required** |
| 10 | POST | `/v1/applications/{id}/ready` | R7 | `document.verify` | ops_compliance, ops_lead | Idempotency-Key |

**Sample request bodies**

- `POST /v1/parties/{id}/accreditation/verify`: no request body
- `POST /v1/checklist-items/{id}/verify`

  ```json
  {
    "document_id": "{{document_id}}",
    "valid_to": "2027-12-31",
    "comment": "QA-Punith-Verified against original"
  }
  ```
- `POST /v1/checklist-items/{id}/reject`

  ```json
  {
    "reason": "QA-Punith-Image blurred, please retake",
    "comment": "QA-Punith-Name not readable"
  }
  ```
- `POST /v1/verifications/{id}/override`

  ```json
  {
    "result": "clear",
    "reason": "QA-Punith-Name variation explained by marriage certificate"
  }
  ```
- `POST /v1/applications/{id}/ready`

  ```json
  {
    "note_for_reviewer": "QA-Punith-Verify pack complete, all KYC checks clear"
  }
  ```

*Not released, so left out: `POST /v1/documents/{id}/extract`*

---

## 11. Review

**Screen Key (`X-Screen`):** `Review`  
**Screen:** Stage 2 · Committee review — screened profile; a Committee member records the decision, Admin approves

> Queue: `GET /v1/applications?stage=with_committee`.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/applications` | R0 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/applications/{id}/full` | R0 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | GET | `/v1/applications/{id}/votes` | R8 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 4 | PUT | `/v1/applications/{id}/votes/me` | R8 | `committee.vote` | committee†, committee_chair† | — |
| 5 | POST | `/v1/applications/{id}/questions` | R8 | `committee.vote` | committee†, committee_chair† | Idempotency-Key |
| 6 | POST | `/v1/applications/{id}/decisions` | R15 | `committee.record` | committee, committee_chair† | Idempotency-Key |
| 7 | POST | `/v1/applications/{id}/information-required` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 8 | POST | `/v1/process-steps/{id}/approve` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key; Only a holder of the step's `assigned_role` may act (D49); no self-approval |
| 9 | POST | `/v1/process-steps/{id}/send-back` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key; **X-Reason required**; Only the step's `assigned_role` may act (D49) |

**Sample request bodies**

- `PUT /v1/applications/{id}/votes/me`

  ```json
  {
    "value": "approve",
    "comment": "QA-Punith-Strong operator profile"
  }
  ```
- `POST /v1/applications/{id}/questions`

  ```json
  {
    "text": "QA-Punith-Could you share your prior angel investments?"
  }
  ```
- `POST /v1/applications/{id}/decisions`

  ```json
  {
    "outcome": "approved",
    "meeting_id": "{{meeting_id}}",
    "rationale": "QA-Punith-Approved by quorum at Dec meeting"
  }
  ```
- `POST /v1/applications/{id}/information-required`

  ```json
  {
    "items": [
      "QA-Punith-Missing-Address-Proof"
    ],
    "message": "QA-Punith-Please upload a recent address proof"
  }
  ```
- `POST /v1/process-steps/{id}/approve`

  ```json
  {
    "comment": "QA-Punith-Approved"
  }
  ```
- `POST /v1/process-steps/{id}/send-back`

  ```json
  {
    "reason": "QA-Punith-Need more detail from requester",
    "comment": "QA-Punith-Sent back"
  }
  ```

---

## 12. Payments

**Screen Key (`X-Screen`):** `Payments`  
**Screen:** Stage 3 · Payments — Finance issues invoice, reconciles, unlocks documents

> Invoice-pending list: `GET /v1/applications?stage=approved`.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/invoices` | R6 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/applications` | R0 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | GET | `/v1/payments` | R6 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 4 | GET | `/v1/bank-imports/{job}/lines` | R6 | `payment.reconcile` | finance† | — |
| 5 | POST | `/v1/invoices` | R6 | `invoice.manage` | finance (not super_admin) | Idempotency-Key |
| 6 | POST | `/v1/invoices/{id}/send` | R6 | `invoice.manage` | finance (not super_admin) | Idempotency-Key |
| 7 | POST | `/v1/invoices/{id}/cancel` | R6 | `invoice.manage` | finance (not super_admin) | Idempotency-Key; **X-Reason required** |
| 8 | POST | `/v1/invoices/{id}/credit-note` | R6 | `invoice.manage` | finance (not super_admin) | Idempotency-Key; **X-Reason required** |
| 9 | POST | `/v1/invoices/{id}/write-off` | R6 | `invoice.manage` | finance (not super_admin) | Idempotency-Key; **X-Reason required** |
| 10 | POST | `/v1/payments` | R6 | `payment.reconcile` | finance† | Idempotency-Key |
| 11 | POST | `/v1/payments/{id}/match` | R6 | `payment.reconcile` | finance† | Idempotency-Key |
| 12 | POST | `/v1/payments/{id}/confirm` | R6 | `payment.reconcile` | finance† | Idempotency-Key |
| 13 | POST | `/v1/payments/{id}/tds-certificate` | R6 | `payment.reconcile` | finance† | Idempotency-Key |
| 14 | POST | `/v1/payments/{id}/query` | R6 | `payment.reconcile` | finance† | Idempotency-Key; **X-Reason required** |
| 15 | POST | `/v1/payments/{id}/reverse` | R6 | `payment.reconcile` | finance† | Idempotency-Key; **X-Reason required** |
| 16 | POST | `/v1/payments/{id}/refund` | R6 | `payment.reconcile` | finance† | Idempotency-Key |
| 17 | POST | `/v1/bank-imports` | R6 | `payment.reconcile` | finance† | Idempotency-Key; multipart |
| 18 | POST | `/v1/bank-statement-lines/{id}/accept` | R6 | `payment.reconcile` | finance† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/invoices`

  ```json
  {
    "party_id": "{{party_id}}",
    "fee_code": "membership_fee",
    "due_on": "2026-12-31"
  }
  ```
- `POST /v1/invoices/{id}/send`: no request body
- `POST /v1/invoices/{id}/cancel`

  ```json
  {
    "reason": "QA-Punith-Issued to the wrong party",
    "comment": "QA-Punith-Cancel and reissue"
  }
  ```
- `POST /v1/invoices/{id}/credit-note`

  ```json
  {
    "reason": "QA-Punith-Wrong residency fee applied",
    "replacement": {
      "party_id": "{{party_id}}",
      "fee_code": "membership_fee",
      "due_on": "2026-12-31"
    }
  }
  ```
- `POST /v1/invoices/{id}/write-off`

  ```json
  {
    "reason": "QA-Punith-Member deceased, approved write-off",
    "comment": "QA-Punith-Write-off"
  }
  ```
- `POST /v1/payments`

  ```json
  {
    "party_id": "{{party_id}}",
    "direction": "in",
    "method": "neft",
    "amount": {
      "amount": "25000.00",
      "currency": "INR"
    },
    "value_date": "2026-12-09",
    "bank_ref": "QA-Punith-NEFT-0001",
    "payer_name": "QA-Punith-Payer-Ritu-Sharma",
    "received_on": "2026-12-09"
  }
  ```
- `POST /v1/payments/{id}/match`

  ```json
  {
    "invoice_id": "{{invoice_id}}"
  }
  ```
- `POST /v1/payments/{id}/confirm`

  ```json
  {
    "bank_ref": "QA-Punith-NEFT-0001",
    "received_on": "2026-12-09"
  }
  ```
- `POST /v1/payments/{id}/tds-certificate`

  ```json
  {
    "received_on": "2026-12-10",
    "in_26as": true
  }
  ```
- `POST /v1/payments/{id}/query`

  ```json
  {
    "reason": "QA-Punith-Partial amount received",
    "ask_member": true
  }
  ```
- `POST /v1/payments/{id}/reverse`

  ```json
  {
    "reason": "QA-Punith-Cheque bounced",
    "comment": "QA-Punith-Reversal"
  }
  ```
- `POST /v1/payments/{id}/refund`

  ```json
  {
    "request_id": "{{refund_request_id}}",
    "amount": {
      "amount": "25000.00",
      "currency": "INR"
    },
    "reference": "QA-Punith-REFUND-0001"
  }
  ```
- `POST /v1/bank-imports`: multipart/form-data — `file` = QA-Punith-statement.csv, `bank` = "hdfc"
- `POST /v1/bank-statement-lines/{id}/accept`

  ```json
  {
    "invoice_id": "{{invoice_id}}"
  }
  ```

---

## 13. Activation

**Screen Key (`X-Screen`):** `Activation`  
**Screen:** Stage 6 · Activation gate — four conditions, exception never for accreditation

> `POST /v1/requests` here raises an `activation_exception` (never for accreditation).

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/applications/{id}/activation-gate` | R7 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | POST | `/v1/applications/{id}/activate` | R7 | `membership.activate` | super_admin | Idempotency-Key; Step-up MFA; 422 if gate closed |
| 3 | POST | `/v1/requests` | R5 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/applications/{id}/activate`

  ```json
  {
    "preferred_channel": "email",
    "platform_codes": [
      "portal",
      "mailing_list"
    ],
    "notify_referrer": true,
    "send_welcome": true
  }
  ```
- `POST /v1/requests`

  ```json
  {
    "kind": "activation_exception",
    "party_id": "{{party_id}}",
    "note": "QA-Punith-Exception: KYC refresh pending, not accreditation",
    "details": {}
  }
  ```

---

## 14. Investor

**Screen Key (`X-Screen`):** `Investor`  
**Screen:** After activation — member record (Soumya)

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/members/{id}` | R7 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/members/{id}/timeline` | R7 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | GET | `/v1/members/{id}/money` | R6 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 4 | GET | `/v1/members/{id}/access` | R7 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 5 | GET | `/v1/members/{id}/terms` | R7 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 6 | GET | `/v1/parties/{id}/documents` | R3 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 7 | POST | `/v1/requests` | R5 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key |
| 8 | POST | `/v1/requests/{id}/prepare` | R5 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key |
| 9 | POST | `/v1/members/{id}/terms` | R13 | `invoice.manage` | finance (not super_admin) | Idempotency-Key; 409 `term_overlap` if the FY term exists |
| 10 | PATCH | `/v1/parties/{id}` | R7 | `member.manage` | membership · super_admin† | If-Match; **X-Reason required** |
| 11 | POST | `/v1/parties/{id}/delegates/propose` | R15 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |
| 12 | POST | `/v1/parties/{id}/delegates/{person}/suspend` | R12 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |

**Sample request bodies**

- `POST /v1/requests`

  ```json
  {
    "kind": "activation_exception",
    "party_id": "{{party_id}}",
    "note": "QA-Punith-Exception: KYC refresh pending, not accreditation",
    "details": {}
  }
  ```
- `POST /v1/requests/{id}/prepare`

  ```json
  {
    "checks": {
      "kyc_ok": true
    },
    "note": "QA-Punith-Membership checks done"
  }
  ```
- `POST /v1/members/{id}/terms`

  ```json
  {
    "membership_id": "{{membership_id}}",
    "fy": "FY2027-28",
    "period": {
      "from": "2027-04-01",
      "to": "2028-03-31"
    },
    "kind": "regular"
  }
  ```
- `PATCH /v1/parties/{id}`

  ```json
  {
    "legal_name": "QA-Punith-Investor-Ritu-Sharma",
    "display_name": "QA-Punith-Ritu",
    "residency": "resident",
    "community_line": "QA-Punith-Community-Line",
    "cheque_band_min": {
      "amount": "500000.00",
      "currency": "INR"
    },
    "cheque_band_max": {
      "amount": "2500000.00",
      "currency": "INR"
    }
  }
  ```
- `POST /v1/parties/{id}/delegates/propose`

  ```json
  {
    "name": "QA-Punith-Assistant-Meera",
    "destination": "qa.punith.assistant01@example.com",
    "scopes": [
      "forms",
      "documents"
    ],
    "note": "QA-Punith-Office assistant proposed by Ops"
  }
  ```
- `POST /v1/parties/{id}/delegates/{person}/suspend`

  ```json
  {
    "reason": "QA-Punith-Investor to confirm the delegate",
    "comment": "QA-Punith-Suspended pending confirmation"
  }
  ```

*Not released, so left out: `GET /v1/records/{table}/{id}/history`*

---

## 15. Closed

**Screen Key (`X-Screen`):** `Closed`  
**Screen:** Exit · Close case — not proceeding / rejected / withdrawn; the record is kept in full

> A withdrawal is the investor's own call (`POST /v1/applications/{id}/withdraw`, member only), so staff don't test it here. A rejection comes from the Committee decision.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/templates/{code}/preview` | R9 | `message.manage` | membership · ops_lead†, super_admin† | — |
| 2 | GET | `/v1/config/lists` | R0 | `config.read` | all staff roles | — |
| 3 | POST | `/v1/cases/{id}/close` | R4 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/cases/{id}/close`

  ```json
  {
    "reason": "QA-Punith-Applicant not proceeding",
    "reason_code": "not_proceeding",
    "comment": "QA-Punith-Closed after two follow-ups"
  }
  ```

---

## 16. Admin

**Screen Key (`X-Screen`):** `Admin`  
**Screen:** Admin — the single home of everything configurable (9 tabs, incl. Rules)

> The coverage row says `GET /v1/config/*` and "POST and PATCH on each configuration table". This section expands that to every released config operation.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/config/checklist-rules` | R0 | `config.read` | all staff roles | — |
| 2 | POST | `/v1/config/checklist-rules` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 3 | PATCH | `/v1/config/checklist-rules/{party_kind}/{residency}/{doc_kind}` | R0 | `config.edit` | super_admin | If-Match |
| 4 | GET | `/v1/config/document-templates` | R0 | `config.read` | all staff roles | — |
| 5 | POST | `/v1/config/document-templates` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 6 | PATCH | `/v1/config/document-templates/{doc_kind}/versions/{version_no}` | R0 | `config.edit` | super_admin | If-Match |
| 7 | GET | `/v1/config/events` | R0 | `config.read` | all staff roles | — |
| 8 | POST | `/v1/config/events` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 9 | PATCH | `/v1/config/events/{event_code}` | R0 | `config.edit` | super_admin | If-Match |
| 10 | GET | `/v1/config/fees` | R0 | `config.read` | all staff roles | — |
| 11 | POST | `/v1/config/fees` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 12 | PATCH | `/v1/config/fees/{fy}/{party_kind}/{residency}/{fee_kind}` | R0 | `config.edit` | super_admin | If-Match |
| 13 | GET | `/v1/config/lists` | R0 | `config.read` | all staff roles | — |
| 14 | POST | `/v1/config/lists` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 15 | PATCH | `/v1/config/lists/{list_code}/{value_code}` | R0 | `config.edit` | super_admin | If-Match |
| 16 | GET | `/v1/config/processes` | R0 | `config.read` | all staff roles | — |
| 17 | POST | `/v1/config/processes` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 18 | PATCH | `/v1/config/processes/{process_kind}` | R0 | `config.edit` | super_admin | If-Match |
| 19 | GET | `/v1/config/processes/{process_kind}/steps` | R2 | `config.read` | all staff roles | — |
| 20 | POST | `/v1/config/processes/{process_kind}/steps` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 21 | PATCH | `/v1/config/processes/{process_kind}/steps/{step_no}` | R2 | `config.edit` | super_admin | If-Match |
| 22 | GET | `/v1/config/sla` | R0 | `config.read` | all staff roles | — |
| 23 | POST | `/v1/config/sla` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 24 | PATCH | `/v1/config/sla/{sla_code}` | R0 | `config.edit` | super_admin | If-Match |
| 25 | GET | `/v1/config/templates` | R0 | `config.read` | all staff roles | — |
| 26 | POST | `/v1/config/templates` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 27 | PATCH | `/v1/config/templates/{template_code}/versions/{version_no}` | R0 | `config.edit` | super_admin | If-Match |
| 28 | POST | `/v1/config/templates/{code}/versions` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 29 | GET | `/v1/config/webhooks` | R0 | `config.read` | all staff roles | — |
| 30 | POST | `/v1/config/webhooks` | R15 | `config.edit` | super_admin | Idempotency-Key |
| 31 | PATCH | `/v1/config/webhooks/{endpoint_id}` | R0 | `config.edit` | super_admin | If-Match |
| 32 | GET | `/v1/config/webhooks/{id}/deliveries` | R15 | `config.read` | all staff roles | — |
| 33 | GET | `/v1/config/dictionaries/{dictionary}` | R1 | `config.read` | all staff roles | — |
| 34 | POST | `/v1/config/dictionaries/{dictionary}` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 35 | PATCH | `/v1/config/dictionaries/{dictionary}/{code}` | R2 | `config.edit` | super_admin | If-Match |
| 36 | GET | `/v1/config/forms` | R1 | `config.read` | all staff roles | — |
| 37 | GET | `/v1/config/forms/{code}/versions/{n}/questions` | R0 | `config.read` | all staff roles | — |
| 38 | POST | `/v1/config/forms/{code}/versions` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 39 | GET | `/v1/config/agreements` | R2 | `config.read` | all staff roles | — |
| 40 | POST | `/v1/config/agreements` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 41 | GET | `/v1/config/json-schemas` | R2 | `config.read` | all staff roles | — |
| 42 | GET | `/v1/roles` | R11 | `config.read` | all staff roles | — |
| 43 | GET | `/v1/permissions` | R11 | `config.read` | all staff roles | — |
| 44 | GET | `/v1/users` | R11 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Directory for every staff role; full account needs `user.manage` (D78) |
| 45 | GET | `/v1/processes/definitions` | R5 | `config.read` | all staff roles | — |
| 46 | GET | `/v1/jobs` | R11 | `config.read` | all staff roles | — |
| 47 | GET | `/v1/job-runs` | R11 | `config.read` | all staff roles | — |
| 48 | GET | `/v1/webhook-events` | R11 | `audit.read` | super_admin†, ops_compliance†, ops_lead† | — |
| 49 | GET | `/v1/support-access` | R11 | `user.manage` | super_admin | — |
| 50 | POST | `/v1/users/invite` | R11 | `user.manage` | super_admin | Idempotency-Key |
| 51 | POST | `/v1/users/{id}/roles` | R11 | `user.manage` | super_admin | Idempotency-Key; Step-up MFA within 10 min |
| 52 | POST | `/v1/keys/rotate` | R11 | `config.edit` | super_admin | Idempotency-Key; **X-Reason required**; Step-up MFA within 10 min |
| 53 | POST | `/v1/support-access` | R11 | `user.manage` | super_admin | Idempotency-Key; **X-Reason required** |
| 54 | POST | `/v1/jobs/{code}/run` | R11 | `config.edit` | super_admin | Idempotency-Key |

**Sample request bodies**

- `POST /v1/config/checklist-rules`

  ```json
  {
    "party_kind": "individual",
    "residency": "nri",
    "doc_kind": "address_proof",
    "required": true,
    "max_age_days": 90,
    "sort_order": 99
  }
  ```
- `PATCH /v1/config/checklist-rules/{party_kind}/{residency}/{doc_kind}`

  ```json
  {
    "required": true,
    "max_age_days": 120
  }
  ```
- `POST /v1/config/document-templates`

  ```json
  {
    "doc_kind": "invoice",
    "body": "<html><body><h1>QA-Punith-Invoice-Layout</h1></body></html>",
    "effective_from": "2027-01-01",
    "note": "QA-Punith-Invoice layout test"
  }
  ```
- `PATCH /v1/config/document-templates/{doc_kind}/versions/{version_no}`

  ```json
  {
    "note": "QA-Punith-Invoice layout note updated"
  }
  ```
- `POST /v1/config/events`

  ```json
  {
    "event_code": "qa_punith_test_event",
    "description": "QA-Punith-Test event",
    "enabled": false,
    "default_lane": "general",
    "trigger": {}
  }
  ```
- `PATCH /v1/config/events/{event_code}`

  ```json
  {
    "description": "QA-Punith-Test event updated",
    "enabled": false
  }
  ```
- `POST /v1/config/fees`

  ```json
  {
    "fy": "FY2028-29",
    "party_kind": "individual",
    "residency": "resident",
    "fee_kind": "membership_fee",
    "amount": {
      "amount": "25000.00",
      "currency": "INR"
    },
    "gst_rate": "18.00"
  }
  ```
- `PATCH /v1/config/fees/{fy}/{party_kind}/{residency}/{fee_kind}`

  ```json
  {
    "amount": {
      "amount": "27500.00",
      "currency": "INR"
    },
    "gst_rate": "18.00"
  }
  ```
- `POST /v1/config/lists`

  ```json
  {
    "list_code": "close_reason",
    "value_code": "qa_punith_test_reason",
    "label": "QA-Punith-Close reason",
    "sort_order": 99,
    "active": true,
    "meta": {}
  }
  ```
- `PATCH /v1/config/lists/{list_code}/{value_code}`

  ```json
  {
    "label": "QA-Punith-Close reason updated",
    "active": true
  }
  ```
- `POST /v1/config/processes`

  ```json
  {
    "process_kind": "qa_punith_test_process",
    "name": "QA-Punith-Test process",
    "active": false
  }
  ```
- `PATCH /v1/config/processes/{process_kind}`

  ```json
  {
    "name": "QA-Punith-Test process renamed"
  }
  ```
- `POST /v1/config/processes/{process_kind}/steps`

  ```json
  {
    "process_kind": "qa_punith_test_process",
    "step_no": 1,
    "step_code": "qa_punith_check",
    "name": "QA-Punith-Check step",
    "assigned_role": "super_admin",
    "optional": false
  }
  ```
- `PATCH /v1/config/processes/{process_kind}/steps/{step_no}`

  ```json
  {
    "name": "QA-Punith-Check step renamed"
  }
  ```
- `POST /v1/config/sla`

  ```json
  {
    "sla_code": "qa_punith_test_sla",
    "working_days": 5,
    "escalate_to": "ops_lead"
  }
  ```
- `PATCH /v1/config/sla/{sla_code}`

  ```json
  {
    "working_days": 7
  }
  ```
- `POST /v1/config/templates`

  ```json
  {
    "template_code": "qa_punith_test_email",
    "event_code": "document_requested",
    "channel": "email",
    "audience": "applicant",
    "subject": "QA-Punith-Template subject",
    "body": "QA-Punith-Hello {{first_name}}, this is a QA template.",
    "buttons": [],
    "effective_from": "2026-12-15"
  }
  ```
- `PATCH /v1/config/templates/{template_code}/versions/{version_no}`

  ```json
  {
    "subject": "QA-Punith-Template subject updated",
    "body": "QA-Punith-Hello {{first_name}}, updated QA body."
  }
  ```
- `POST /v1/config/templates/{code}/versions`

  ```json
  {
    "template_code": "qa_punith_test_email",
    "event_code": "document_requested",
    "channel": "email",
    "audience": "applicant",
    "subject": "QA-Punith-Template v2",
    "body": "QA-Punith-Hello {{first_name}}, version 2.",
    "buttons": [],
    "effective_from": "2027-01-01"
  }
  ```
- `POST /v1/config/webhooks`

  ```json
  {
    "name": "QA-Punith-Webhook-Endpoint",
    "url": "https://qa-punith-hooks.example.com/ha",
    "event_types": [
      "member.activated"
    ]
  }
  ```
- `PATCH /v1/config/webhooks/{endpoint_id}`

  ```json
  {
    "name": "QA-Punith-Webhook-Endpoint-Updated"
  }
  ```
- `POST /v1/config/dictionaries/{dictionary}`

  ```json
  {
    "code": "qa_punith_test_kind",
    "label": "QA-Punith-Test kind"
  }
  ```
- `PATCH /v1/config/dictionaries/{dictionary}/{code}`

  ```json
  {
    "label": "QA-Punith-Test kind updated"
  }
  ```
- `POST /v1/config/forms/{code}/versions`

  ```json
  {
    "effective_from": "2027-01-01",
    "questions": [
      {
        "form_code": "{{form_code}}",
        "question_code": "qa_punith_q1",
        "step_no": 1,
        "label": "QA-Punith-What sectors interest you?",
        "answer_type": "text",
        "required": false,
        "sort_order": 1
      }
    ]
  }
  ```
- `POST /v1/config/agreements`

  ```json
  {
    "kind": "coc",
    "effective_from": "2027-01-01",
    "resign_required": false,
    "checklist_kind": "signed_coc"
  }
  ```
- `POST /v1/users/invite`

  ```json
  {
    "email": "qa.punith.staff01@example.com",
    "name": "QA-Punith-Staff-Membership",
    "role_codes": [
      "membership"
    ],
    "is_tenant_admin": false
  }
  ```
- `POST /v1/users/{id}/roles`

  ```json
  {
    "role_code": "finance",
    "valid_to": "2027-03-31T23:59:59+05:30"
  }
  ```
- `POST /v1/keys/rotate`: no request body
- `POST /v1/support-access`

  ```json
  {
    "reason": "QA-Punith-Support for import issue",
    "valid_to": "2026-12-12T18:00:00+05:30"
  }
  ```
- `POST /v1/jobs/{code}/run`: no request body

*Not released, so left out: `POST /v1/webhook-events/{id}/replay`*

---

## 17. Settings

**Screen Key (`X-Screen`):** `Settings`  
**Screen:** Settings — every configurable value, editable: find, change, review, give a reason, save to the log

> Fee and list writes are refused without `X-Reason` (422). A fee for an FY that has started invoicing is refused (409, D154).

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/settings` | R1 | `config.read` | all staff roles | — |
| 2 | GET | `/v1/settings/{key}/history` | R2 | `audit.read` | super_admin†, ops_compliance†, ops_lead† | — |
| 3 | GET | `/v1/config/fees` | R0 | `config.read` | all staff roles | — |
| 4 | GET | `/v1/seasons` | R1 | `config.read` | all staff roles | — |
| 5 | GET | `/v1/config/lists` | R0 | `config.read` | all staff roles | — |
| 6 | POST | `/v1/settings/changes` | R2 | `config.edit` | super_admin | Idempotency-Key; **X-Reason required** |
| 7 | POST | `/v1/settings/changes/{id}/cancel` | R2 | `config.edit` | super_admin | Idempotency-Key; **X-Reason required** |
| 8 | PATCH | `/v1/settings/{key}` | R2 | `config.edit` | super_admin | If-Match |
| 9 | POST | `/v1/config/fees` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 10 | PATCH | `/v1/config/fees/{fy}/{party_kind}/{residency}/{fee_kind}` | R0 | `config.edit` | super_admin | If-Match |
| 11 | POST | `/v1/config/lists` | R2 | `config.edit` | super_admin | Idempotency-Key |
| 12 | PATCH | `/v1/config/lists/{list_code}/{value_code}` | R0 | `config.edit` | super_admin | If-Match |
| 13 | POST | `/v1/seasons` | R6 | `config.edit` | super_admin | Idempotency-Key; **X-Reason required**; Super Admin, with X-Reason (D154) |

**Sample request bodies**

- `POST /v1/settings/changes`

  ```json
  {
    "changes": [
      {
        "key": "checkin_days",
        "value": 7
      }
    ],
    "reason": "QA-Punith-Weekly check-ins agreed with HA",
    "applies_from": "2027-01-01"
  }
  ```
- `POST /v1/settings/changes/{id}/cancel`

  ```json
  {
    "reason": "QA-Punith-Change no longer needed",
    "comment": "QA-Punith-Cancelled"
  }
  ```
- `PATCH /v1/settings/{key}`

  ```json
  {
    "value": 7,
    "reason": "QA-Punith-Weekly check-ins"
  }
  ```
- `POST /v1/config/fees`

  ```json
  {
    "fy": "FY2028-29",
    "party_kind": "individual",
    "residency": "resident",
    "fee_kind": "membership_fee",
    "amount": {
      "amount": "25000.00",
      "currency": "INR"
    },
    "gst_rate": "18.00"
  }
  ```
- `PATCH /v1/config/fees/{fy}/{party_kind}/{residency}/{fee_kind}`

  ```json
  {
    "amount": {
      "amount": "27500.00",
      "currency": "INR"
    },
    "gst_rate": "18.00"
  }
  ```
- `POST /v1/config/lists`

  ```json
  {
    "list_code": "close_reason",
    "value_code": "qa_punith_test_reason",
    "label": "QA-Punith-Close reason",
    "sort_order": 99,
    "active": true,
    "meta": {}
  }
  ```
- `PATCH /v1/config/lists/{list_code}/{value_code}`

  ```json
  {
    "label": "QA-Punith-Close reason updated",
    "active": true
  }
  ```
- `POST /v1/seasons`

  ```json
  {
    "fy": "FY2028-29",
    "invoice_on": "2028-03-01",
    "due_on": "2028-04-30",
    "late_from": "2028-05-01",
    "late_per_day": {
      "amount": "50.00",
      "currency": "INR"
    },
    "ends_after": "2028-06-30"
  }
  ```

---

## 18. Metrics

**Screen Key (`X-Screen`):** `Metrics`  
**Screen:** Metrics — dashboards with every count, plus cycle times and items past service level

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/metrics` | R9 | `report.run` | membership, committee, committee_chair · finance†, ops_compliance†, super_admin† | — |

---

## 19. Migration

**Screen Key (`X-Screen`):** `Migration`  
**Screen:** Migration · existing members from Taghash

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/imports/{job}` | R11 | `migration.run` | membership · super_admin† | — |
| 2 | GET | `/v1/imports/template` | R11 | `migration.run` | membership · super_admin† | — |
| 3 | POST | `/v1/imports` | R11 | `migration.run` | membership · super_admin† | Idempotency-Key; multipart |
| 4 | POST | `/v1/imports/{job}/map` | R11 | `migration.run` | membership · super_admin† | Idempotency-Key |
| 5 | POST | `/v1/imports/{job}/apply` | R11 | `migration.run` | membership · super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/imports`: multipart/form-data — `file` = QA-Punith-members.xlsx, `source` = "template"
- `POST /v1/imports/{job}/map`

  ```json
  {
    "mapping": {
      "Full Name": "person.first_name",
      "PAN": "person.pan",
      "Email": "contact_point.value"
    }
  }
  ```
- `POST /v1/imports/{job}/apply`: no request body

---

## 20. Deletion

**Screen Key (`X-Screen`):** `Deletion`  
**Screen:** Data & retention — closed applications are kept in full; access restricted, requests answered with a retention notice; no delete action

> Data requests: `GET /v1/requests?kind=data_*`.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/retention` | R7 | `retention.restrict` | ops_compliance, ops_lead · super_admin† | — |
| 2 | GET | `/v1/requests` | R5 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | POST | `/v1/parties/{id}/retention` | R7 | `retention.restrict` | ops_compliance, ops_lead · super_admin† | Idempotency-Key; **X-Reason required** |
| 4 | POST | `/v1/parties/{id}/retention-notice` | R7 | `retention.restrict` | ops_compliance, ops_lead · super_admin† | Idempotency-Key |
| 5 | POST | `/v1/requests/{id}/reply` | R5 | `retention.restrict` | ops_compliance, ops_lead · super_admin† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/parties/{id}/retention`

  ```json
  {
    "retention": "restricted",
    "legal_basis": "QA-Punith-PMLA record-keeping, 5 years"
  }
  ```
- `POST /v1/parties/{id}/retention-notice`: no request body
- `POST /v1/requests/{id}/reply`

  ```json
  {
    "document_id": "{{document_id}}",
    "note": "QA-Punith-Retention notice sent in reply"
  }
  ```

---

## 21. Renewals

**Screen Key (`X-Screen`):** `Renewals`  
**Screen:** Renewals — FY worklist: renewed, not paid, overdue, not renewing, paused

> Use report code `renewals`.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/seasons` | R1 | `config.read` | all staff roles | — |
| 2 | POST | `/v1/reports/{code}/export` | R9 | `export.run` | membership, committee, committee_chair · finance†, ops_compliance†, super_admin† | Idempotency-Key; Report allowlist per role (D157) |

**Sample request bodies**

- `POST /v1/reports/{code}/export`

  ```json
  {
    "filter": {
      "stage": "received"
    },
    "format": "csv"
  }
  ```

*Not released, so left out: `GET /v1/renewals`*

---

## 22. Penalty

**Screen Key (`X-Screen`):** `Penalty`  
**Screen:** Penalty — days overdue, rate, accumulated penalty, waiver with reason and approver

> On this screen, `POST /v1/invoices` carries a `penalty_id` (see body).

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | POST | `/v1/invoices` | R6 | `invoice.manage` | finance (not super_admin) | Idempotency-Key |
| 2 | POST | `/v1/process-steps/{id}/approve` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key; Only a holder of the step's `assigned_role` may act (D49); no self-approval |

**Sample request bodies**

- `POST /v1/invoices`

  ```json
  {
    "party_id": "{{party_id}}",
    "penalty_id": "{{penalty_id}}",
    "due_on": "2026-12-31"
  }
  ```
- `POST /v1/process-steps/{id}/approve`

  ```json
  {
    "comment": "QA-Punith-Approved"
  }
  ```

*Not released, so left out: `GET /v1/penalties`, `POST /v1/penalties/{id}/waive`*

---

## 23. PortfolioOnly

**Screen Key (`X-Screen`):** `PortfolioOnly`  
**Screen:** Portfolio-only — the seven steps and the access list

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/processes/{id}` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/members/{id}/access` | R7 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | POST | `/v1/process-steps/{id}/approve` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key; Only a holder of the step's `assigned_role` may act (D49); no self-approval |
| 4 | POST | `/v1/members/{id}/access/{code}/remove` | R7 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |

**Sample request bodies**

- `POST /v1/process-steps/{id}/approve`

  ```json
  {
    "comment": "QA-Punith-Approved"
  }
  ```
- `POST /v1/members/{id}/access/{code}/remove`

  ```json
  {
    "reason": "QA-Punith-Portfolio-only: remove deal access",
    "comment": "QA-Punith-Access narrowed"
  }
  ```

---

## 24. Termination

**Screen Key (`X-Screen`):** `Termination`  
**Screen:** Termination — decision, notice, access removal, records kept

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/requests/{id}` | R5 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/processes/{id}` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | POST | `/v1/members/{id}/access/{code}/remove` | R7 | `application.manage` | membership · ops_compliance†, ops_lead†, super_admin† | Idempotency-Key; **X-Reason required** |
| 4 | POST | `/v1/processes/{id}/rescind` | R5 | `decision.approve` | super_admin | Idempotency-Key; **X-Reason required** |

**Sample request bodies**

- `POST /v1/members/{id}/access/{code}/remove`

  ```json
  {
    "reason": "QA-Punith-Portfolio-only: remove deal access",
    "comment": "QA-Punith-Access narrowed"
  }
  ```
- `POST /v1/processes/{id}/rescind`

  ```json
  {
    "reason": "QA-Punith-Decision recorded in error",
    "comment": "QA-Punith-Rescinded"
  }
  ```

*Not released, so left out: `POST /v1/members/{id}/status`*

---

## 25. Reports

**Screen Key (`X-Screen`):** `Reports`  
**Screen:** Reports — the seven audit reports, dashboards, role-masked export and export log

> Report codes: pipeline, renewals, payments, decisions, engagement, audit, members.

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/reports/{code}` | R9 | `report.run` | membership, committee, committee_chair · finance†, ops_compliance†, super_admin† | Report allowlist per role (D157) |
| 2 | GET | `/v1/audit/access` | R9 | `audit.read` | super_admin†, ops_compliance†, ops_lead† | — |
| 3 | POST | `/v1/reports/{code}/export` | R9 | `export.run` | membership, committee, committee_chair · finance†, ops_compliance†, super_admin† | Idempotency-Key; Report allowlist per role (D157) |

**Sample request bodies**

- `POST /v1/reports/{code}/export`

  ```json
  {
    "filter": {
      "stage": "received"
    },
    "format": "csv"
  }
  ```

---

## 26. Engagement

**Screen Key (`X-Screen`):** `Engagement`  
**Screen:** Engagement — tracking: events, deals shared, interest, due diligence; member investments and message history

> Messages tab: `GET /v1/messages?party_id=`. Invested and current values show only to Finance and Super Admin (D150).

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/engagement` | R9 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/members/{id}/engagement` | R15 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | GET | `/v1/messages` | R9 | `message.manage` | membership · ops_lead†, super_admin† | — |
| 4 | POST | `/v1/members/{id}/engagement` | R15 | `member.manage` | membership · super_admin† | Idempotency-Key |
| 5 | POST | `/v1/engagement/import` | R15 | `member.manage` | membership · super_admin† | Idempotency-Key; multipart |

**Sample request bodies**

- `POST /v1/members/{id}/engagement`

  ```json
  {
    "party_id": "{{party_id}}",
    "kind": "event_attended",
    "occurred_on": "2026-12-05",
    "title": "QA-Punith-Dec Angel Meet",
    "detail": {},
    "note": "QA-Punith-Attended and pitched interest"
  }
  ```
- `POST /v1/engagement/import`: multipart/form-data — `file` = QA-Punith-engagement.csv, `source` = "event_list"

---

## 27. Reviews

**Screen Key (`X-Screen`):** `Reviews`  
**Screen:** Reviews — quarterly checks with sign-off, access review, annual SOP review in March

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/reviews` | R9 | `review.check` | membership, finance, ops_compliance, ops_lead, super_admin | — |
| 2 | GET | `/v1/reviews/{id}` | R9 | `review.check` | membership, finance, ops_compliance, ops_lead, super_admin | — |
| 3 | GET | `/v1/reviews/{id}/access-items` | R9 | `access.review` | super_admin, ops_compliance | — |
| 4 | POST | `/v1/reviews` | R9 | `review.sign` | super_admin, ops_compliance | Idempotency-Key |
| 5 | POST | `/v1/reviews/{id}/items/{code}` | R9 | `review.check` | membership, finance, ops_compliance, ops_lead, super_admin | Idempotency-Key |
| 6 | POST | `/v1/reviews/{id}/sign-off` | R9 | `review.sign` | super_admin, ops_compliance | Idempotency-Key |
| 7 | POST | `/v1/reviews/{id}/access-items/{user}/{role}/confirm` | R9 | `access.review` | super_admin, ops_compliance | Idempotency-Key |
| 8 | POST | `/v1/reviews/{id}/access-items/{user}/{role}/revoke` | R9 | `access.review` | super_admin, ops_compliance | Idempotency-Key; **X-Reason required** |

**Sample request bodies**

- `POST /v1/reviews`

  ```json
  {
    "kind": "quarterly",
    "period": {
      "from": "2026-10-01",
      "to": "2026-12-31"
    }
  }
  ```
- `POST /v1/reviews/{id}/items/{code}`

  ```json
  {
    "result": "pass",
    "note": "QA-Punith-Check completed, no exceptions"
  }
  ```
- `POST /v1/reviews/{id}/sign-off`

  ```json
  {
    "comment": "QA-Punith-Signed off for Q3 FY2026-27"
  }
  ```
- `POST /v1/reviews/{id}/access-items/{user}/{role}/confirm`: no request body
- `POST /v1/reviews/{id}/access-items/{user}/{role}/revoke`

  ```json
  {
    "reason": "QA-Punith-User moved teams",
    "comment": "QA-Punith-Access revoked in review"
  }
  ```

---

## 28. Audit

**Screen Key (`X-Screen`):** `Audit`  
**Screen:** Audit trail — append-only, anchored log of every critical action; filters, entry detail, daily anchor check, signed export

> Signed export: `POST /v1/reports/audit/export` (code = `audit`; Super Admin only, D157).

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/audit/events` | R9 | `audit.read` | super_admin†, ops_compliance†, ops_lead† | — |
| 2 | GET | `/v1/audit/access` | R9 | `audit.read` | super_admin†, ops_compliance†, ops_lead† | — |
| 3 | GET | `/v1/audit/anchors` | R15 | `audit.read` | super_admin†, ops_compliance†, ops_lead† | — |
| 4 | GET | `/v1/audit/schema-changes` | R9 | `audit.read` | super_admin†, ops_compliance†, ops_lead† | — |
| 5 | POST | `/v1/reports/{code}/export` | R9 | `export.run` | membership, committee, committee_chair · finance†, ops_compliance†, super_admin† | Idempotency-Key; Report allowlist per role (D157) |

**Sample request bodies**

- `POST /v1/reports/{code}/export`

  ```json
  {
    "filter": {
      "stage": "received"
    },
    "format": "csv"
  }
  ```

*Not released, so left out: `POST /v1/audit/anchors/{day}/verify`*

---

## 29. Approvals

**Screen Key (`X-Screen`):** `Approvals`  
**Screen:** Super Admin · Approvals queue — decisions, activations, pauses, terminations, exceptions, settings; one audit entry each

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/approvals` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 2 | GET | `/v1/approvals/summary` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | GET | `/v1/processes/{id}` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 4 | POST | `/v1/requests/{id}/prepare` | R5 | `member.read` | membership · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key |
| 5 | POST | `/v1/process-steps/{id}/approve` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key; Only a holder of the step's `assigned_role` may act (D49); no self-approval |
| 6 | POST | `/v1/process-steps/{id}/deny` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key; **X-Reason required**; Only the step's `assigned_role`; refused 409 on a Committee-decision step (D152) |
| 7 | POST | `/v1/process-steps/{id}/send-back` | R5 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | Idempotency-Key; **X-Reason required**; Only the step's `assigned_role` may act (D49) |
| 8 | POST | `/v1/processes/{id}/rescind` | R5 | `decision.approve` | super_admin | Idempotency-Key; **X-Reason required** |

**Sample request bodies**

- `POST /v1/requests/{id}/prepare`

  ```json
  {
    "checks": {
      "kyc_ok": true
    },
    "note": "QA-Punith-Membership checks done"
  }
  ```
- `POST /v1/process-steps/{id}/approve`

  ```json
  {
    "comment": "QA-Punith-Approved"
  }
  ```
- `POST /v1/process-steps/{id}/deny`

  ```json
  {
    "reason": "QA-Punith-Does not meet the policy",
    "comment": "QA-Punith-Denied"
  }
  ```
- `POST /v1/process-steps/{id}/send-back`

  ```json
  {
    "reason": "QA-Punith-Need more detail from requester",
    "comment": "QA-Punith-Sent back"
  }
  ```
- `POST /v1/processes/{id}/rescind`

  ```json
  {
    "reason": "QA-Punith-Decision recorded in error",
    "comment": "QA-Punith-Rescinded"
  }
  ```

---

## 30. CommitteeHome

**Screen Key (`X-Screen`):** `CommitteeHome`  
**Screen:** Committee member · home — applications waiting for a vote, next meeting, recent decisions; nothing else visible

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/committee/home` | R8 | `committee.vote` | committee†, committee_chair† | — |
| 2 | GET | `/v1/committee/meetings` | R8 | `application.read` | membership, committee, committee_chair · ops_compliance†, ops_lead†, finance†, super_admin† | — |
| 3 | POST | `/v1/committee/meetings/{id}/agenda` | R8 | `committee.record` | committee, committee_chair† | Idempotency-Key |

**Sample request bodies**

- `POST /v1/committee/meetings/{id}/agenda`

  ```json
  {
    "application_ids": [
      "{{application_id}}"
    ]
  }
  ```

---

## 31. FinanceHome

**Screen Key (`X-Screen`):** `FinanceHome`  
**Screen:** Finance lead · home — reconcile, issue, refund, penalties; bank statement matches

| # | Method | Endpoint | Release | Permission | Permitted staff roles | Headers / notes |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/finance/home` | R6 | `invoice.manage` | finance (not super_admin) | — |

---
