# Screen 3 — Request (Stage 4, documents after payment): Postman runbook

Sources: `WEB_SCREEN_TEST_PLAN.md` § 3, `src/screens/Request.tsx`, `src/screens/parts/intake.tsx`, `api/ha_openapi.yaml`,
and the dev kit `../ha-dev-kit-r15` (seed `db/seed/30_demo_data.sql` and `db/seed/10_template_config.sql`,
test `packages/api-e2e/tests/messages-oversight.spec.ts`, `api/error_map.json`).

---

## Part 1 — What the screen does

Membership opens **Send checklist request** for one open case. The screen shows the applicant's channels and the
outstanding checklist items (status `pending` or `rejected`). It then:

1. Shows the two templates of the event `document_requested` (email and WhatsApp), with a preview of the wording.
2. **Send** calls `POST /v1/cases/{id}/request-outstanding`. One message goes out with every outstanding item.
   The button is disabled when no item is outstanding.
3. After sending, the screen shows the scheduled message. **Edit the wording** calls `PATCH /v1/messages/{id}`. It
   changes the wording of this one message, only while its status is `scheduled` or `held`.

The screen lists only cases in the statuses `open`, `waiting_applicant`, `escalated` and `on_hold`.

---

## Part 2 — One-time setup

### Step A — The backend
Same as Screen 1, Part 2, Step A. In `../ha-dev-kit-r15`, keep these running: `npm run api` (3000),
`npm run mock:providers` (4020), `npm run idp` (5190) and `npm run worker` (the worker sends the scheduled messages).
Check `GET http://127.0.0.1:3000/v1/tenant` with `X-Tenant: hyderabad-angels` → **200**.

### Step B — Tokens
```bash
npm run -s dev:token -- mahima@ha.example     # Membership team: application.manage, message.manage, application.read
npm run -s dev:token -- finance@ha.example    # Finance: used only for negative test N6 (no application.manage)
```

### Step C — Test data (from the seed)

The target is **Neha Kapoor**. Her case is in status `waiting_applicant`, which the screen lists, and her checklist has
pending items and one rejected item (the bank proof). She has an email and a WhatsApp contact, so both templates work.

| Setup fact (seed) | Value |
|---|---|
| Case status | `waiting_applicant` (seed sets it on her case) |
| Outstanding items | at least one `pending` item; `bank_proof` is `rejected` |
| Contacts | email `neha@example.com`, WhatsApp `+919800000006` |

Do not run this screen on a case that has no outstanding items: the button is disabled and the API has nothing to send.

Add these variables to the `HA Local` environment (see Screen 1, Step C):

| Variable | Value |
|---|---|
| `baseUrl` | `http://127.0.0.1:3000` |
| `tenant` | `hyderabad-angels` |
| `token` | Mahima's token |
| `tokenFinance` | Finance's token |
| `caseId` | Neha's `case_id` (from R1) |
| `partyId` | Neha's `party_id` (from R2) |
| `messageId` | empty (set in W1) |
| `messageVersion` | empty (set in W1, updated in W2) |
| `messageVersionOld` | empty (copied from W2 before W3; used by N1) |
| `idemKey` | empty (used by N5) |

Save the environment.

### Step D — A new collection
Collections → **+** → name it **`QA – Screen 3 Request`**. Do not reuse the generated requests in `postman/collections/`.

Select `HA Local` in the top-right drop-down before you send anything. Otherwise `{{token}}` and `{{baseUrl}}` stay unresolved.

### The headers

| Header | Value | When | Why |
|---|---|---|---|
| `Authorization` | Authorization tab → **Bearer Token** → `{{token}}` | every call | who you are. Mahima's token has the permissions this screen needs |
| `X-Tenant` | `{{tenant}}` | every call | on `127.0.0.1` the host names no tenant. After sign-in it must match the token, or you get 403 `tenant_mismatch` |
| `X-Screen` | `Request` | every call | the screen key, saved in the audit trail. The contract asks for it on every write |
| `X-Request-Id` | `{{$guid}}` | every write | a UUID for tracing. New on each Send |
| `Idempotency-Key` | `{{$guid}}` | every POST (the send). A retry of the same action re-uses its key | stops a double send if you click twice |
| `If-Match` | the message's `version` | every PATCH (W3, N1) | stale-edit protection. A stale version gives 412 |
| `Accept` | `application/json` | every call | |
| `Content-Type` | added by Body → raw → JSON | every body | |

The kit README says to send every header the contract names, even where the API doesn't refuse a call without it
today. A later release may refuse it, and the audit trail needs it.

---

## Part 3 — The calls, in order

### Reads (all expect **200** unless stated)

**R1 — the open cases.** `GET {{baseUrl}}/v1/cases?status=open&status=waiting_applicant&status=escalated&status=on_hold&limit=200`
→ Neha's case is listed with status `waiting_applicant`. Copy its `case_id` to `caseId`.

**R2 — the case.** `GET {{baseUrl}}/v1/cases/{{caseId}}`
→ `status` = `waiting_applicant`. Copy `party_id` to `partyId`.

**R3 — the checklist.** `GET {{baseUrl}}/v1/cases/{{caseId}}/checklist`
→ the items. At least one has `status` `pending`, and `bank_proof` has `status` `rejected`. This is what the Send button counts.

**R4 — the profile.** `GET {{baseUrl}}/v1/parties/{{partyId}}/profile`
→ `contact_points` includes an email and a WhatsApp number. The screen shows these as the applicant's channels.

**R5 — the templates.** `GET {{baseUrl}}/v1/config/templates`
→ contains `document_request_email` and `document_request_wa` (event `document_requested`).

**R6 — the email preview.** `GET {{baseUrl}}/v1/templates/document_request_email/preview?party={{partyId}}`
→ **200**, a `MessagePreview` with `subject`, `body`, `channel: "email"` and `buttons` (label `Upload`).

**R7 — the WhatsApp preview.** `GET {{baseUrl}}/v1/templates/document_request_wa/preview?party={{partyId}}`
→ **200**, `channel: "whatsapp"`, no subject.

**R8 — the labels.** `GET {{baseUrl}}/v1/config/dictionaries/document-kinds` → **200**, not empty. The screen uses it to show the item names.

### Writes

**W1 — send the request.** `POST {{baseUrl}}/v1/cases/{{caseId}}/request-outstanding`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`
- Body:
  ```json
  {
    "channel": "email",
    "due_on": "2027-01-15",
    "body_override": "QA-Punith-Please share the outstanding documents by 15 Jan 2027"
  }
  ```
  `channel` allows `email`, `whatsapp`, `sms` and `in_app`. `due_on` is a date. `body_override` is the wording edited on
  the screen, and it applies to this send only.
- Expected: **201**, a `Message`: `channel` `email`, `status` `scheduled`, `case_id` = Neha's case, and `body` contains
  the QA text. Copy `message_id` to `messageId` and `version` to `messageVersion`.
- ⚠️ Do not click Send again. A second send with a new key is refused (N2), so you will get a second message only if
  the rule allows it.

**W2 — re-read the message.** `GET {{baseUrl}}/v1/messages/{{messageId}}`
→ **200**, `status` = `scheduled`, `version` = the value you saved. Keep this value in `messageVersionOld` before W3, for N1.

**W3 — edit the wording.** `PATCH {{baseUrl}}/v1/messages/{{messageId}}`
- Headers: `If-Match: {{messageVersion}}`, `X-Request-Id`. No `Idempotency-Key` (PATCH calls do not take one).
- Body (email, so the subject is allowed):
  ```json
  {
    "subject": "QA-Punith-Documents reminder",
    "body": "QA-Punith-Hello, a gentle reminder to upload your documents."
  }
  ```
- Expected: **200**, the message with the new `subject` and `body`. Copy the new `version` to `messageVersion`.
- If you get **412**, re-read W2 and try again: the version changed.

**W4 — the message in the list.** `GET {{baseUrl}}/v1/messages?status=scheduled&limit=200`
→ **200**, Neha's message is listed with the new wording.

**W5 — the message is sent (when its time comes).** The worker sends scheduled messages. Once `scheduled_for` has
passed, `GET {{baseUrl}}/v1/messages/{{messageId}}` shows `status` `sent` with `sent_at`. Development does not send
real mail: the text is written to `../ha-dev-kit-r15/packages/api/.dev-outbox.jsonl`. Check that file for the QA text.
If the status stays `scheduled`, check the worker terminal (terminal 4).

---

## Part 4 — Negative tests (real API, port 3000)

Error body: `{ "type", "title", "status", "code", "errors": [{ "field", "message" }] }`.

**N1 — stale `If-Match` on the message.**
`PATCH …/v1/messages/{{messageId}}` with `If-Match: {{messageVersionOld}}` (the version before W3), body `{ "body": "QA-Punith-Stale edit" }`.
Expected: **412**, `"code": "precondition_failed"`. Re-read W2: the wording did not change.

**N2 — a second request for the same case on the same day.**
`POST …/v1/cases/{{caseId}}/request-outstanding` with a **new** `Idempotency-Key`, body `{ "channel": "email" }`.
Expected: **409**, `"code": "message_cap"`. The database allows one message per person per day (`one_message_per_day`,
`api/error_map.json`). If you get **201**, record it: the rule was not applied and that is a bug to report.

**N3 — a channel outside the contract.**
`POST …/v1/cases/{{caseId}}/request-outstanding`, body `{ "channel": "fax" }`, new `Idempotency-Key`.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `channel`.

**N4 — a date that is not a date.**
`POST …/v1/cases/{{caseId}}/request-outstanding`, body `{ "channel": "email", "due_on": "15-01-2027" }`, new key.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `due_on`.

**N5 — the same `Idempotency-Key` with a different body.**
1. Run `uuidgen` and paste the result into `idemKey`. Save.
2. `POST …/request-outstanding` with `Idempotency-Key: {{idemKey}}`, body `{ "channel": "email", "body_override": "QA-Punith-Idem-One" }`.
   Expected: **201** if no message was sent today; otherwise **409** `message_cap`. If you get 409 here, use N2 as the
   proof that this test cannot send, and skip N5. Do not change the rule to make the test pass.
3. Send again with the same key and body. Expected: the same answer as step 2 (the first result is replayed).
4. Change `body_override` to `QA-Punith-Idem-Two`, same key. Expected: **422**, `"code": "idempotency_key_reused"`.
   (If step 2 gave 409, this step also gives 409 or 422: record which.)

**N6 — wrong role: Finance.**
`POST …/v1/cases/{{caseId}}/request-outstanding` with `tokenFinance` as the bearer, body `{ "channel": "email" }`, new key.
Expected: **403**, `"code": "forbidden"`. Finance has `application.read` but not `application.manage`.

**N7 — a preview without the applicant.**
`GET …/v1/templates/document_request_email/preview` with no `party` query.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `party`. (`party` is required in the contract.)

**N8 — an unknown message.**
`PATCH …/v1/messages/00000000-0000-7000-8000-000000000000` with `If-Match: {{messageVersion}}`, body `{ "body": "QA-Punith-Unknown" }`.
Expected: **404**, `"code": "not_found"`.

A **2xx** on N1, N3, N4, N6, N7 or N8 is a bug. Report it with the request (URL, headers, body) and the response.

---

## Checklist

| # | Call | Expected | ✓ |
|---|---|---|---|
| R1 | open cases | 200, Neha listed, `caseId` saved | ☐ |
| R2 | case | 200, `waiting_applicant`, `partyId` saved | ☐ |
| R3 | checklist | 200, pending items and a rejected one | ☐ |
| R4 | profile | 200, email and WhatsApp contacts | ☐ |
| R5 | templates | 200, both `document_request_*` templates | ☐ |
| R6 | email preview | 200, subject and body | ☐ |
| R7 | WhatsApp preview | 200, no subject | ☐ |
| R8 | document kinds | 200 | ☐ |
| W1 | send request | 201, `scheduled`, `messageId` and `messageVersion` saved | ☐ |
| W2 | re-read message | 200, `messageVersionOld` saved | ☐ |
| W3 | edit wording | 200, new version | ☐ |
| W4 | message list | 200, Neha's message with new wording | ☐ |
| W5 | sent by worker | `sent`, text in `.dev-outbox.jsonl` | ☐ |
| N1 | stale If-Match | 412 `precondition_failed` | ☐ |
| N2 | second request same day | 409 `message_cap` | ☐ |
| N3 | channel `fax` | 422 `validation`, field `channel` | ☐ |
| N4 | due_on `15-01-2027` | 422 `validation`, field `due_on` | ☐ |
| N5 | same key, other body | 422 `idempotency_key_reused` (or 409, recorded) | ☐ |
| N6 | Finance sends | 403 `forbidden` | ☐ |
| N7 | preview without party | 422 `validation`, field `party` | ☐ |
| N8 | unknown message | 404 `not_found` | ☐ |

## Error reference

| Status / code | Meaning on this screen |
|---|---|
| 401 `unauthenticated` | the token expired (about 15 minutes) or the database was reset: run `dev:token` again |
| 403 `forbidden` | the role lacks `application.manage` (send) or `message.manage` (edit, preview): use Mahima |
| 403 `tenant_mismatch` | `X-Tenant` names another tenant than the token |
| 404 `not_found` | a wrong ID, or a record this session cannot see |
| 409 `message_cap` | a second message for this person today (one per day) |
| 409 `idempotency_in_flight` | the same key while the first request is still running |
| 412 `precondition_failed` | a stale `If-Match` version |
| 422 `validation` | a bad channel, a bad date, a missing query parameter, or a body that does not match the contract |
| 422 `idempotency_key_reused` | the same key with a different body |

## Reset

A send is not undone by a reset of the screen. To start again, reinstall the demo data with `npm run db:install` in
`../ha-dev-kit-r15` (⚠️ this wipes all local data, including the leads of Screen 1 and the intake changes of Screen 2),
then restart the API and get new tokens.
