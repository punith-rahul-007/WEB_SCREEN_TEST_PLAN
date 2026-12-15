# Screen 2 — Intake (Stage 1, application received): Postman runbook

Sources: `WEB_SCREEN_TEST_PLAN.md` § 2, `src/screens/Intake.tsx`, `api/ha_openapi.yaml`, and the dev kit
`../ha-dev-kit-r15` (seed `db/seed/30_demo_data.sql`, test `packages/api-e2e/tests/staff-intake.spec.ts`,
`api/error_map.json`, README).

---

## Part 1 — What the screen does

Membership opens **Applications received** and checks each application before sharing it with the Committee.

1. **The list** shows applications at stage `received`, `screened` or `information_required`.
2. **Opening one application** reads its full record, the person's profile, the member, the owners, the dictionaries,
   the checklist rules and the contact and address kinds.
3. **Actions**, in the screen's order:
   - edit the person's kind, residency and names (`PATCH /v1/parties/{id}`)
   - edit contacts, address, community line and referrer (`PATCH /v1/parties/{id}/profile`)
   - propose an assistant (`POST /v1/parties/{id}/delegates/propose`)
   - set the Ops owner (`POST /v1/applications/{id}/assign`)
   - run checks (`POST /v1/applications/{id}/checks`)
   - add a flag and clear it (`POST /v1/applications/{id}/flags`, `POST /v1/flags/{id}/clear`)
   - ask the applicant for missing items (`POST /v1/applications/{id}/information-required`)
   - **share with the Committee** (`POST /v1/applications/{id}/share`). This is the last step on an application.
4. **Share** is enabled only for stages `received` and `screened`. After sharing, the application leaves the list.

---

## Part 2 — One-time setup

### Step A — The backend
Same as Screen 1, Part 2, Step A: in `../ha-dev-kit-r15`, run `npm run api` (3000), `npm run mock:providers` (4020),
`npm run idp` (5190) and `npm run worker`. Check `GET http://127.0.0.1:3000/v1/tenant` with `X-Tenant: hyderabad-angels` → **200**.

### Step B — Tokens
```bash
npm run -s dev:token -- mahima@ha.example     # Membership team: application.manage and member.manage
npm run -s dev:token -- finance@ha.example    # Finance: used only for negative test N3 (no application.manage)
```

### Step C — Test data (from the seed)

The seed has three applications at stage `received`. Use them as follows.

| Person (seed) | Used for | Rule |
|---|---|---|
| **Ritu Sharma** (`app2b`, owner Mahima) | the main path, steps W1–W9 | share **last**; sharing is one-way |
| **Neha Kapoor** (`app5`) | the information-required step W8 | not shared |
| **Vikram Ventures** (`app4`) | negative tests N3–N6 | the negative tests change nothing except N4's first flag |

Find each one in `GET /v1/applications?stage=received&stage=screened&stage=information_required&limit=200`
and copy its `application_id` and `party_id`.

Stage the values you need in `HA Local` (Screen 1, Step C). Add these variables:

| Variable | Value |
|---|---|
| `baseUrl` | `http://127.0.0.1:3000` |
| `tenant` | `hyderabad-angels` |
| `token` | Mahima's token |
| `tokenFinance` | Finance's token |
| `applicationId` | Ritu's `application_id` |
| `partyId` | Ritu's `party_id` |
| `applicationIdB` | Neha's `application_id` |
| `applicationIdC` | Vikram's `application_id` |
| `opsUserId` | the `user_id` of Prasad (`prasad@ha.example`), from `GET /v1/users` |
| `partyVersion` | empty (set in R3) |
| `partyVersionOld` | empty (set in R3, used by N1) |
| `flagId` | empty (set in W6) |
| `checkId` | empty (set in W5) |
| `idemKey` | empty (used by N4) |

Save the environment.

### Step D — A new collection
Collections → **+** → name it **`QA – Screen 2 Intake`**. Do not reuse the generated requests in `postman/collections/`.

### The headers
Every call has `Authorization: Bearer {{token}}` and `X-Tenant: {{tenant}}`, plus:

| Header | Value | When |
|---|---|---|
| `X-Screen` | `Intake` | every call in this runbook (the contract asks for it on every write) |
| `X-Request-Id` | `{{$guid}}` | every write |
| `Idempotency-Key` | `{{$guid}}`, new for each new action | every POST that creates or acts. A retry of the *same* action re-uses its key |
| `If-Match` | the record's `version` (or its `ETag`) | every PATCH (W1, W2) and N1 |
| `X-Reason` | `QA-Punith-<why>` | where the table says so (W1 needs it; W7 sends it) |
| `Accept` | `application/json` | |

---

## Part 3 — The calls, in order

### Reads (all expect **200**)

**R1 — the list.** `GET {{baseUrl}}/v1/applications?stage=received&stage=screened&stage=information_required&limit=200`
→ Ritu, Neha and Vikram are listed. Copy their IDs if you have not already.

**R2 — one application.** `GET {{baseUrl}}/v1/applications/{{applicationId}}/full`
→ `stage` is `received`, `owner_user_id` is Mahima's id, `shared_with_committee_at` is `null`.

**R3 — the person's profile.** `GET {{baseUrl}}/v1/parties/{{partyId}}/profile`
→ 200. Copy `party.version` to `partyVersion`, and copy it to `partyVersionOld` as well. You need the old version for N1.

**R4 — the member.** `GET {{baseUrl}}/v1/members/{{partyId}}`
→ 200, with the person and the scopes.

**R5 — the users.** `GET {{baseUrl}}/v1/users`
→ 200. Find the entry with `"email": "prasad@ha.example"` and copy its `user_id` to `opsUserId`.

**R6 — the lists and dictionaries.**
- `GET {{baseUrl}}/v1/config/lists` → 200. It contains `contact_kind` (`email`, `mobile`, `whatsapp`, `mobile_2`) and `address_kind` (`office`, `residential`, `overseas`).
- `GET {{baseUrl}}/v1/config/dictionaries/party-kinds` → 200, not empty.
- `GET {{baseUrl}}/v1/config/dictionaries/document-kinds` → 200, not empty.
- `GET {{baseUrl}}/v1/config/checklist-rules` → 200, not empty.

### Writes (on Ritu unless marked otherwise)

**W1 — edit the person.** `PATCH {{baseUrl}}/v1/parties/{{partyId}}`
- Headers: `If-Match: {{partyVersion}}`, `X-Reason: QA-Punith-Correct display name`, `X-Request-Id`
- Body:
  ```json
  { "display_name": "QA-Punith-Ritu" }
  ```
- Expected: **200** with the new `display_name` and a new `version`. Copy the new `version` to `partyVersion`.

**W2 — edit the profile.** `PATCH {{baseUrl}}/v1/parties/{{partyId}}/profile`
- Headers: `If-Match: {{partyVersion}}`, `X-Request-Id`. No `Idempotency-Key` (PATCH calls do not take one).
- Body:
  ```json
  { "community_line": "QA-Punith-Hyderabad founders circle" }
  ```
- Expected: **200**, the `ProfileView` with the new community line.
- **Rule for every PATCH:** W1 changed the person's version, so re-read `GET /v1/parties/{{partyId}}/profile` and copy the
  fresh `party.version` to `partyVersion` before sending W2. If you send an old version you get **412**, which is the
  correct answer but not the test you want.

**W3 — propose an assistant.** `POST {{baseUrl}}/v1/parties/{{partyId}}/delegates/propose`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`
- Body:
  ```json
  {
    "name": "QA-Punith-Assistant-Meera",
    "destination": "qa.punith.assistant01@example.com",
    "scopes": ["forms", "documents"],
    "note": "QA-Punith-Office assistant proposed by Ops"
  }
  ```
  `scopes` allows only `forms`, `documents`, `money` and `general`.
- Expected: **201**, the new person.
- ⚠️ Do not click Send twice. A second Send with a new key creates a second proposal.

**W4 — set the Ops owner.** `POST {{baseUrl}}/v1/applications/{{applicationId}}/assign`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`
- Body:
  ```json
  { "owner_user_id": "{{opsUserId}}" }
  ```
- Expected: **200**, the application with `owner_user_id` = Prasad's id, and an `ETag` header.
- Check: `GET …/full` shows the new owner.

**W5 — run the checks.** `POST {{baseUrl}}/v1/applications/{{applicationId}}/checks`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`
- Body: `{}` (all configured checks, as the screen sends)
- Expected: **200**, an **array** of verifications. Copy the first `verification_id` to `checkId`.

**W6 — add a flag.** `POST {{baseUrl}}/v1/applications/{{applicationId}}/flags`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`
- Body:
  ```json
  { "text": "QA-Punith-Flag-Cheque band above usual range", "severity": "attention" }
  ```
  `severity` allows only `note` and `attention`.
- Expected: **201**, with `flag_id`. Copy it to `flagId`.

**W7 — clear the flag.** `POST {{baseUrl}}/v1/flags/{{flagId}}/clear`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Reason: QA-Punith-Flag reviewed, no concern`, `X-Request-Id`
- Body:
  ```json
  { "reason": "QA-Punith-Flag reviewed, no concern", "comment": "QA-Punith-Cleared at intake" }
  ```
  `reason` must be 3–500 characters.
- Expected: **200**, with `cleared_at` set.

**W8 — ask for missing items (on Neha, `applicationIdB`).** `POST {{baseUrl}}/v1/applications/{{applicationIdB}}/information-required`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`
- Body:
  ```json
  {
    "items": ["QA-Punith-Missing-Address-Proof"],
    "message": "QA-Punith-Please upload a recent address proof"
  }
  ```
  `items` must not be empty.
- Expected: **200**, the application. Its `stage` changes to `information_required`. Share is then disabled for this application, so do not share Neha.

**W9 — share with the Committee (on Ritu, last).** `POST {{baseUrl}}/v1/applications/{{applicationId}}/share`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Request-Id`. No body.
- Expected: **200**, a `ProcessView` with one step, `committee_decision`, `status: awaiting`, assigned to the committee.
- Then:
  - `GET …/full` shows `shared_with_committee_at` set and the stage changed from `received`.
  - Ritu is no longer in R1's list (the list only shows the three intake stages).

---

## Part 4 — Negative tests (real API, port 3000)

Use the error bodies as the reference: `{ "type", "title", "status", "code", "errors": [{ "field", "message" }] }`.
Run these on **Vikram** (`applicationIdC`) and on a fresh `partyVersionOld` where stated.

**N1 — stale `If-Match` on the person.**
`PATCH …/v1/parties/{{partyId}}` with `If-Match: {{partyVersionOld}}` (the version from before W1), body `{ "display_name": "QA-Punith-Stale" }`.
Expected: **412**, `"code": "precondition_failed"`. Re-read the record: the name did not change.
⚠️ Ritu has been shared by now if you ran W9. Run N1 **before** W9, or use the person of another application.

**N2 — a value outside the contract.**
`PATCH …/v1/parties/{{partyId}}` on Vikram's party, with `If-Match` = its current version, `X-Reason: QA-Punith-Negative`, body `{ "residency": "mars" }`.
Expected: **422**, `"code": "validation"`, and `errors[0].field` = `residency`. `residency` allows only `resident`, `nri` and `foreign`.

**N3 — wrong role: Finance.**
`POST …/v1/applications/{{applicationIdC}}/assign` with `tokenFinance` as the bearer, body `{ "owner_user_id": "{{opsUserId}}" }`, `Idempotency-Key` new.
Expected: **403**, `"code": "forbidden"`. Finance does not hold `application.manage` (`db/seed/00_platform.sql`). Vikram's owner did not change.

**N4 — the same `Idempotency-Key` with a different body.**
1. `POST …/v1/applications/{{applicationIdC}}/flags` with `idemKey`, body `{ "text": "QA-Punith-Idem-One", "severity": "note" }`. Expected **201**.
2. Send again unchanged. Expected: the same `flag_id`, no duplicate.
3. Change the text to `QA-Punith-Idem-Two`, same key. Expected: **422**, `"code": "idempotency_key_reused"`.
4. Set the key back to `{{$guid}}`.

**N5 — a severity outside the contract.**
`POST …/v1/applications/{{applicationIdC}}/flags` with body `{ "text": "QA-Punith-Bad-Severity", "severity": "urgent" }`.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `severity`.

**N6 — a clear reason that is too short.**
`POST …/v1/flags/{{flagId}}/clear` with body `{ "reason": "ab" }` (a flag from W6 or N4).
Expected: **422**, `"code": "validation"`.

**N7 — a missing required header.**
`PATCH …/v1/parties/{{partyId}}` on Vikram's party, **without** the `X-Reason` header.
Expected: **422**, `"code": "validation"`. The README says a header that does not match the contract gives 422.

**N8 — a delegate without a destination.**
`POST …/v1/parties/{{partyId}}/delegates/propose` with body `{ "name": "QA-Punith-No-Destination" }`.
Expected: **422**, `errors[0].field` = `destination`.

**N9 — share a second time (on Ritu, after W9).**
`POST …/v1/applications/{{applicationId}}/share` again, new `Idempotency-Key`.
Expected: **not 200**. The contract does not name the exact code for this case, so **write down the status and code you get**. A second `200` is a bug: report it with the request and the response.

A **2xx** on any negative test (N1–N8) is a bug. Report it with the request (URL, headers, body) and the response.

---

## Checklist

| # | Call | Expected | ✓ |
|---|---|---|---|
| R1 | list | 200, Ritu, Neha and Vikram listed | ☐ |
| R2 | GET full | 200, stage `received` | ☐ |
| R3 | GET profile | 200, `partyVersion` saved | ☐ |
| R4 | GET member | 200 | ☐ |
| R5 | GET users | 200, `opsUserId` saved | ☐ |
| R6 | lists, dictionaries, rules | 200 | ☐ |
| W1 | PATCH party | 200, new version | ☐ |
| W2 | PATCH profile (after re-read) | 200 | ☐ |
| W3 | propose delegate | 201 | ☐ |
| W4 | assign | 200, owner = Prasad, `ETag` | ☐ |
| W5 | checks | 200, array, `checkId` saved | ☐ |
| W6 | add flag | 201, `flagId` saved | ☐ |
| W7 | clear flag | 200, `cleared_at` set | ☐ |
| W8 | information required (Neha) | 200, stage `information_required` | ☐ |
| W9 | share (Ritu, last) | 200, `committee_decision` awaiting; Ritu leaves the list | ☐ |
| N1 | stale If-Match | 412 `precondition_failed` | ☐ |
| N2 | residency `mars` | 422 `validation`, field `residency` | ☐ |
| N3 | Finance assigns | 403 `forbidden` | ☐ |
| N4 | same key, other body | 422 `idempotency_key_reused` | ☐ |
| N5 | severity `urgent` | 422 `validation`, field `severity` | ☐ |
| N6 | clear reason `ab` | 422 `validation` | ☐ |
| N7 | no `X-Reason` | 422 `validation` | ☐ |
| N8 | delegate without destination | 422, field `destination` | ☐ |
| N9 | share again | not 200 (record the code) | ☐ |

## Error reference (from `api/error_map.json` and `docs/API_CATALOGUE.md`)

| Status / code | Meaning on this screen |
|---|---|
| 401 `unauthenticated` | the token expired (about 15 minutes) or the database was reset: run `dev:token` again |
| 403 `forbidden` | the role lacks `application.manage` or `member.manage`: use Mahima, not Finance |
| 403 `tenant_mismatch` | `X-Tenant` names another tenant than the token |
| 404 `not_found` | a wrong ID, or a record this session cannot see |
| 409 `idempotency_in_flight` | the same key while the first request is still running |
| 412 `precondition_failed` | a stale `If-Match` version |
| 422 `validation` | a body, header or query value does not match the contract (wrong enum, empty `items`, missing `X-Reason`, a short reason) |
| 422 `idempotency_key_reused` | the same key with a different body |
| 422 `cross_tenant_reference` | an ID from another tenant |
| 429 `rate_limited` | too many requests for this rule |

## Reset

Sharing and clearing change the data. To run the whole screen again from the start, reinstall the demo data:
`npm run db:install` in `../ha-dev-kit-r15` (⚠️ this wipes all local data, including Screen 1's leads). Then restart the API and get new tokens.
