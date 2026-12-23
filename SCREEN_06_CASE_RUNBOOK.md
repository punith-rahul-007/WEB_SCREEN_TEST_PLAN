# Screen 6 — Case (Stage 4 case view, five status tracks): Postman runbook

Sources: `WEB_SCREEN_TEST_PLAN.md` § 6, `src/screens/Case.tsx`, `src/screens/parts/cases.tsx`, `api/ha_openapi.yaml`, and the dev kit
`../ha-dev-kit-r15` (seed `db/seed/30_demo_data.sql`, `packages/api-e2e/tests/staff-intake.spec.ts`, and the
Screen 10 log in `Test_Log` of the QA tracker for the upload flow).

---

## Part 1 — What the screen does

Membership opens one applicant's **case**. The page shows five status tracks, one for each part of the onboarding:

| Track | Read from | What it shows |
|---|---|---|
| Case | `GET /v1/cases/{id}`, `GET /v1/cases?party_id=` | the case row: name, stage, status, owner, checklist counts |
| Checklist | `GET /v1/cases/{id}/checklist` | each item: pending, received, verified or rejected |
| Application | `GET /v1/applications/{id}/full` | the application's stage and checks |
| Membership | `GET /v1/members/{id}` | the membership, once it exists |
| Payment | `GET /v1/members/{id}/money` | invoices and payments |

Two more reads fill the page: the timeline (`GET /v1/members/{id}/timeline`) and the owner and label lists
(`GET /v1/users`, `GET /v1/config/dictionaries/document-kinds`).

**Actions on this screen:**
- **Upload a document for the applicant:** `POST /v1/parties/{id}/documents` (asks for a slot), then the file goes to the
  signed upload address, then `POST /v1/documents/{id}/complete`.
- **Open a document:** `GET /v1/documents/{id}/download` returns a signed link that lasts 15 minutes.
- **Open a refresh case:** `POST /v1/parties/{id}/refresh`.
- **Resume reminders:** `POST /v1/cases/{id}/resume-reminders` (needs `X-Reason`).
- **Hold the case:** `POST /v1/cases/{id}/hold` (needs `X-Reason`).

**Not on this screen:** pausing reminders, requesting outstanding items, proposing a delegate, logging a call, and
reassigning the owner. Those are on the Request screen (Screen 3) and Case actions (Screen 9). The plan lists some of them
here by mistake.

Role: Membership, Ops & Compliance and Ops lead can upload and act. Finance and the Committee can read the case, but cannot
upload or act (see Part 4).

---

## Part 2 — One-time setup

### Step A — The backend
As in Screen 1, Part 2, Step A. In `../ha-dev-kit-r15`, keep these running: `npm run api` (3000), `npm run mock:providers`
(4020: it also takes the signed file upload), `npm run idp` (5190) and `npm run worker`. Check
`GET http://127.0.0.1:3000/v1/tenant` with `X-Tenant: hyderabad-angels` → **200**.

### Step B — Tokens
```bash
npm run -s dev:token -- mahima@ha.example      # Membership team: application.manage, member.read (the main test user)
npm run -s dev:token -- finance@ha.example     # Finance: reads only, used for N5
npm run -s dev:token -- +919800000001          # Soumya, an active MEMBER: used for N6
```

### Step C — Test data (from the seed)

| Person | Case status | Used for |
|---|---|---|
| **Neha Kapoor** (`case5`) | `waiting_applicant` | the case reads, the checklist, and the **document retake** (her bank proof is `rejected`). Upload a new bank proof here. |
| **Soumya Bhattacharya** (active member) | active | the membership and payment tracks, the refresh (A4) |

Find the IDs with `GET {{baseUrl}}/v1/cases?status=waiting_applicant&limit=50` (Neha) and `GET {{baseUrl}}/v1/members?limit=50`
(Soumya, if the list route exists; otherwise copy her party ID from Screen 3's list or the `party_id` on her case).

Add these variables to `HA Local` (see Screen 1, Step C), then select it in the top-right drop-down.

| Variable | Value |
|---|---|
| `baseUrl` | `http://127.0.0.1:3000` |
| `tenant` | `hyderabad-angels` |
| `token` | Mahima's token |
| `tokenFinance` | Finance's token |
| `tokenMember` | Soumya's token |
| `caseId` | Neha's `case_id` |
| `partyId` | Neha's `party_id` |
| `personId` | Neha's `person_id` (from her profile, Screen 2 R3) |
| `checklistItemId` | the rejected `bank_proof` item's `item_id` (from A1 or R2) |
| `activePartyId` | Soumya's `party_id` |
| `documentId` | empty (set in A2) |
| `uploadUrl` | empty (set in A2) |
| `idemKey` | empty (used in N3) |

Save the environment.

**Data warnings**
- **Hold is hard to undo from this screen.** A8 puts Neha's case on hold. The way back is on Case actions (Screen 9),
  not here. Run the hold test **last**, or use a case you do not need afterwards.
- **The refresh (A4) is for an active member.** Run it on Soumya. On a case that is not active, the API may refuse it with
  a 409 or 422. Record the answer.
- **Resume (A6) needs reminders to be paused.** Neha's reminders are not paused in the seed, so resume may refuse. Record
  the answer. If you want a clean 200, pause them first on Case actions (Screen 9).

### Step D — Collection
Collections → **+** → name it **`QA – Screen 6 Case`**.

### The headers

| Header | Value | When | Why |
|---|---|---|---|
| `Authorization` | Authorization tab → **Bearer Token** → `{{token}}` | every API call | who you are |
| `X-Tenant` | `{{tenant}}` | every API call | on `127.0.0.1` the host names no tenant. A mismatch gives 403 `tenant_mismatch` |
| `X-Screen` | `Case` | every call | the screen key, saved in the audit trail |
| `X-Request-Id` | `{{$guid}}` | every call | tracing. New on each Send |
| `Idempotency-Key` | `{{$guid}}` | every POST action | a retry of the same action re-uses its key |
| `X-Reason` | `QA-Punith-<why>` | **hold** and **resume-reminders** (required) | the audit trail. Missing: 422 |
| `Accept` | `application/json` | every call | |

The signed upload in A2b does **not** use the Bearer token. It uses the address the API gives back (see A2b).

---

## Part 3 — The calls, in order

### Reads (all expect **200**)

**R1 — the case list.** `GET {{baseUrl}}/v1/cases?status=open&status=waiting_applicant&status=escalated&status=on_hold&limit=50`
- Expected: **200**. Neha's case is listed. This is the picker the screen shows when no case is open.

**R2 — the case.** `GET {{baseUrl}}/v1/cases/{{caseId}}`
- Expected: **200**, `status` = `waiting_applicant`, `party_id` = `partyId`. Copy `application_id` for R5.

**R3 — the case row for the party.** `GET {{baseUrl}}/v1/cases?party_id={{partyId}}&limit=50`
- Expected: **200**. The list holds Neha's case, once. The screen uses this for the header (name, stage, checklist counts).

**R4 — the checklist.** `GET {{baseUrl}}/v1/cases/{{caseId}}/checklist`
- Expected: **200**. The items include `bank_proof` with `status` `rejected`. Copy its `item_id` to `checklistItemId`.

**R5 — the application track.** `GET {{baseUrl}}/v1/applications/{{applicationId}}/full`
- Expected: **200**, the application with its stage and checks.

**R6 — the membership track.** `GET {{baseUrl}}/v1/members/{{partyId}}`
- Expected: **200** or **404** `not_found`. Neha is not a member yet, so 404 may be correct: record which one you get.
  Soumya must give **200** with the membership (use `{{activePartyId}}`).
- ⚠️ **Open question:** `Case.tsx` passes the party ID to `/v1/members/{id}`, but the Intake test log (Screen 2, S02-T04)
  found that a party ID returned 404 and a member ID returned 200. If Soumya's party ID gives 404, use her **member ID**
  from `GET {{baseUrl}}/v1/members?limit=50` and record the difference. This is a question for the team, not a test result.

**R7 — the payment track.** `GET {{baseUrl}}/v1/members/{{activePartyId}}/money`
- Expected: **200**. Invoices and payments are listed for Soumya. The same party-or-member question as R6 applies: if it
  returns 404, try the member ID and record it.

**R8 — the timeline.** `GET {{baseUrl}}/v1/members/{{partyId}}/timeline`
- Expected: **200**. The events are listed in order.

**R9 — the owner names.** `GET {{baseUrl}}/v1/users`
- Expected: **200**. Prasad (`prasad@ha.example`) and Mahima are listed by name.

**R10 — the document labels.** `GET {{baseUrl}}/v1/config/dictionaries/document-kinds`
- Expected: **200**, not empty. `address_proof` and `bank_proof` are in the list.

### Actions

**A1 — open the upload slot (step 1 of 3).** `POST {{baseUrl}}/v1/parties/{{partyId}}/documents`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`
- Body:
  ```json
  {
    "document_kind": "bank_proof",
    "person_id": "{{personId}}",
    "checklist_item_id": "{{checklistItemId}}",
    "content_type": "application/pdf",
    "size": 110000,
    "file_name": "QA-Punith-bank-proof.pdf"
  }
  ```
  `content_type` allows `application/pdf`, `image/jpeg`, `image/png` and `image/heic`. `size` is at most 20 MB.
- Expected: **201**, an `UploadSlot`: `document_id`, `upload_url` and `expires_at` (about 15 minutes). Copy `document_id` to
  `documentId` and `upload_url` to `uploadUrl`.

**A2 — send the file (step 2 of 3).** `PUT {{uploadUrl}}`
- Headers: `Content-Type: application/pdf`. **No** Bearer token (the address is signed).
- Body: binary. Choose any small PDF file on your machine.
- Expected: **200**. A file that is not a PDF of the size you gave in A1 must be refused. (This is the same flow the
  Screen 10 log in the QA tracker used.)
- If the upload address has expired (15 minutes), run A1 again to get a new one.

**A3 — complete the upload (step 3 of 3).** `POST {{baseUrl}}/v1/documents/{{documentId}}/complete`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`. No body.
- Expected: **200**, a `Document`: `status` = `received`, `source` = `office`, `is_current` = `true`, with `sha256` set.
  Then R4 shows the bank proof as `received`, not `rejected`.

**A4 — open a refresh case.** `POST {{baseUrl}}/v1/parties/{{activePartyId}}/refresh`
- Headers: `Idempotency-Key: {{$guid}}`. No body.
- Expected: **201**, a `Case` for Soumya. Record the answer if it is refused (see Step C warnings).

**A5 — resume reminders.** `POST {{baseUrl}}/v1/cases/{{caseId}}/resume-reminders`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Reason: QA-Punith-Resume reminders`
- Body: `{}`
- Expected: **200**, the case. If reminders were not paused, record the refusal (see Step C).

**A6 — download a document.** `GET {{baseUrl}}/v1/documents/{{documentId}}/download`
- Expected: **200**, a signed URL and its expiry time. Open the URL in the browser within 15 minutes: the file opens.
- Note: the document must be the one from A3.

**A7 — hold the case (run last).** `POST {{baseUrl}}/v1/cases/{{caseId}}/hold`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Reason: QA-Punith-Hold for review`
- Body: `{}`
- Expected: **200**, the case with `status` = `on_hold`. R2 shows it.

---

## Part 4 — Cross-checks and negative tests

### Cross-checks

**C1 — the checklist counts.** The counts on the case row (R3) must match the checklist (R4): the number of items with each
status. If they differ, one of them is wrong.

**C2 — the application track.** The `stage` in R5 must be the same as the stage shown on the case row (R3).

**C3 — the payment track.** The payments listed in R7 must match the payments on Soumya's money record.

### Negative tests (real API, port 3000)

Error body: `{ "type", "title", "status", "code", "errors": [{ "field", "message" }] }`.

**N1 — hold without `X-Reason`.** `POST …/v1/cases/{{caseId}}/hold`, no `X-Reason`, new key.
Expected: **422**, `"code": "validation"`.

**N2 — resume without `X-Reason`.** `POST …/v1/cases/{{caseId}}/resume-reminders`, no `X-Reason`, new key.
Expected: **422**, `"code": "validation"`.

**N3 — the same key with another body.** `POST …/v1/parties/{{partyId}}/documents` with `Idempotency-Key: {{idemKey}}` and
body `{ "document_kind": "address_proof", "content_type": "application/pdf", "size": 1000, "file_name": "QA-Punith-a.pdf" }`.
Expected: **201** the first time. Send again with the same key and body: the same `document_id`, no duplicate. Then change
`file_name` to `QA-Punith-b.pdf` with the same key: **422**, `"code": "idempotency_key_reused"`.

**N4 — an unknown document kind.** `POST …/v1/parties/{{partyId}}/documents` with `document_kind` = `qa_punith_not_a_kind`
(the rest as in A1), new key.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `document_kind`. Check the contract for the exact field name
and record it if different.

**N5 — Finance uploads.** `POST …/v1/parties/{{partyId}}/documents` with `tokenFinance` as the bearer, body from A1, new key.
Expected: **403**, `"code": "forbidden"`. Finance does not hold `application.manage`.

**N6 — a member opens the case.** `GET …/v1/cases/{{caseId}}` with `tokenMember` as the bearer.
Expected: **403**, `"code": "forbidden"`. The staff case view is not open to members.

**N7 — complete before the file is sent.** Run A1 for a new slot, then **do not** send the file. Call
`POST …/v1/documents/{new document_id}/complete`.
Expected: **404**, `"code": "not_found"`. The API refuses a document with no uploaded file (see Screen 10 in the QA tracker).

**N8 — a document from another party.** `GET …/v1/documents/{{documentId}}/download` with Soumya's token (`tokenMember`).
Expected: **403** or **404**. A member must not reach a staff document. Record which one.

**N9 — a case that does not exist.** `GET …/v1/cases/00000000-0000-7000-8000-000000000000` with `token`.
Expected: **404**, `"code": "not_found"`.

A **2xx** on N1, N2, N5, N6, N7, N8 or N9 is a bug. Report it with the request (URL, headers, bearer role) and the response.

---

## Checklist

| # | Call | Expected | ✓ |
|---|---|---|---|
| R1 | case list | 200, Neha listed | ☐ |
| R2 | case | 200, `waiting_applicant` | ☐ |
| R3 | case row for party | 200, one row | ☐ |
| R4 | checklist | 200, rejected bank proof, `checklistItemId` saved | ☐ |
| R5 | application track | 200 | ☐ |
| R6 | membership (Neha, then Soumya) | 404 for Neha (record), 200 for Soumya | ☐ |
| R7 | payment track (Soumya) | 200 | ☐ |
| R8 | timeline | 200 | ☐ |
| R9 | users | 200, Prasad and Mahima listed | ☐ |
| R10 | document kinds | 200, `bank_proof` listed | ☐ |
| A1 | upload slot | 201, `documentId` and `uploadUrl` saved | ☐ |
| A2 | send the file | 200 | ☐ |
| A3 | complete | 200, `received` | ☐ |
| A4 | refresh (Soumya) | 201, or the recorded refusal | ☐ |
| A5 | resume reminders (X-Reason) | 200, or the recorded refusal | ☐ |
| A6 | download | 200, signed link opens the file | ☐ |
| A7 | hold (last) | 200, `on_hold` | ☐ |
| C1 | checklist counts agree | equal | ☐ |
| C2 | stage agrees | equal | ☐ |
| C3 | payments agree | equal | ☐ |
| N1 | hold without X-Reason | 422 `validation` | ☐ |
| N2 | resume without X-Reason | 422 `validation` | ☐ |
| N3 | same key, other body | 422 `idempotency_key_reused` | ☐ |
| N4 | unknown document kind | 422 `validation`, field `document_kind` | ☐ |
| N5 | Finance uploads | 403 `forbidden` | ☐ |
| N6 | member opens case | 403 `forbidden` | ☐ |
| N7 | complete before the file | 404 `not_found` | ☐ |
| N8 | member downloads a staff document | 403 or 404 (record) | ☐ |
| N9 | unknown case | 404 `not_found` | ☐ |

## Error reference

| Status / code | Meaning on this screen |
|---|---|
| 401 `unauthenticated` | the token expired (about 15 minutes): run `dev:token` again. An expired upload address is a different problem: run A1 again |
| 403 `forbidden` | the role lacks `application.manage` (upload, refresh, hold, resume), or the token is a member's |
| 403 `tenant_mismatch` | `X-Tenant` names another tenant than the token |
| 404 `not_found` | a wrong ID, a document with no uploaded file, or a record this session cannot see |
| 409 `idempotency_in_flight` | the same key while the first request is still running |
| 422 `validation` | a missing `X-Reason`, an unknown document kind, a bad content type, or a size over 20 MB |
| 422 `idempotency_key_reused` | the same key with a different body |

## Reset

Uploads, refreshes and holds stay in the database. To run the screen again from the start, reinstall the demo data with
`npm run db:install` in `../ha-dev-kit-r15` (⚠️ this wipes all local data, including the leads, intake changes, requests and
messages of Screens 1–5), then restart the API and get new tokens.
