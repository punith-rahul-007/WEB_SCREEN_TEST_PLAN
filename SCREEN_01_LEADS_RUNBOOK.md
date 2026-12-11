# Screen 1 — Leads (Enquiries): Postman runbook

Sources: `WEB_SCREEN_TEST_PLAN.md` § 1, `src/screens/Leads.tsx`, `api/ha_openapi.yaml`, and the dev kit
`../ha-dev-kit-r15` (README, `docs/`, `db/seed/`, `api/error_map.json`, `scripts/dev-token.mjs`,
`packages/api-e2e/tests/staff-intake.spec.ts`).

---

## Part 1 — What the screen does

When a Membership team member opens **Enquiries**:

1. **The page makes 3 read calls when it loads.**
   - `GET /v1/leads?limit=200` fills the table. The list is sorted newest first.
   - `GET /v1/config/lists` fills the **Source** drop-down from the `lead_source` list: `referral`, `event`, `website`, `linkedin`, `other`.
   - `GET /v1/applications?stage=received` counts the forms that have arrived and shows a link to Intake.
2. **The table** shows one row per lead with these columns: Person, Source (and "Referred by …"), Received, Status pill, Note. Each row has buttons on the right.
3. **Add enquiry** opens a form. Save stays disabled until **Name and Source** are filled in. Saving calls `POST /v1/leads`.
4. **Edit** opens the same form, pre-filled. Saving sends **only the changed fields**, with the lead's `version` in `If-Match`. That is `PATCH /v1/leads/{id}`.
5. **Send the application link** shows only on rows with no application yet. You pick a channel (email, whatsapp, sms or in_app). Confirming calls `POST /v1/leads/{id}/invite`, and the lead's status becomes **invited**.
6. After each save, the app re-reads `GET /v1/leads`.

Leads also arrive from the **website form** (source `website`), through a webhook. This screen doesn't call that
webhook, but those leads show up in the list.

---

## Part 2 — One-time setup

### Step A — Start the real backend (the dev kit)
The mock API on port **4010** lets every call succeed. It doesn't check roles, the tenant or the data, so it **can't run the
negative tests**. Use the real API on port **3000**.

In `../ha-dev-kit-r15`, open **4 terminals** and keep each one running:

| Terminal | Command | Port |
|---|---|---|
| 1 | `npm run api` | 3000 |
| 2 | `npm run mock:providers` | 4020 |
| 3 | `npm run idp` (staff sign-in; `dev:token` needs it) | 5190 |
| 4 | `npm run worker` (jobs and messages) | — |

Optional, for clean demo data: `npm run db:install` (⚠️ this wipes all local data), then restart terminal 2.

**Health check:** in Postman, `GET http://127.0.0.1:3000/v1/tenant` with the header `X-Tenant: hyderabad-angels` should return **200**
with the tenant's card.

### Step B — Get the tokens
In a 5th terminal in `../ha-dev-kit-r15`:

```bash
npm run -s dev:token -- mahima@ha.example      # Membership team: the ONLY role with enquiry.manage
npm run -s dev:token -- rathnakar@ha.example   # Super Admin: used only for negative test N3
```

Each command prints a token starting with `eyJ…`. Copy the whole string.

- A staff token lasts **15 minutes**. Running the command again prints the same token while it's still valid, or a
  refreshed one. Add `--new` to force a new sign-in. Add `--json` to see the whole session (`access_token`,
  `refresh_token`, `expires_in`).
- If it says *"… does not answer"*, start the server it names (Step A).
- If a Postman call returns **401 `unauthenticated`**, run the command again and paste the new token.

### Step C — Postman Environment
1. Left sidebar → **Environments** → **+** → name it **`HA Local`**.
2. Add these variables (fill **Initial value** and **Current value**):

   | Variable | Value |
   |---|---|
   | `baseUrl` | `http://127.0.0.1:3000` |
   | `tenant` | `hyderabad-angels` |
   | `token` | Mahima's token |
   | `tokenSuperAdmin` | Rathnakar's token |
   | `leadId` | *(empty)* |
   | `leadVersion` | *(empty)* |
   | `idemKey` | *(empty — used in N4)* |

3. **Save**. Top-right drop-down → choose **`HA Local`**.

### Step D — A new collection
Sidebar → **Collections** → **+** → name it **`QA – Screen 1 Leads`**. Don't reuse the generated requests in
`postman/collections/`: they contain placeholders (`cursor=string`, a made-up `party_id`, a `baseUrl` that doesn't resolve).

### The headers

| Header | Value | Why |
|---|---|---|
| `Authorization` | Authorization tab → **Bearer Token** → `{{token}}` | who you are |
| `X-Tenant` | `{{tenant}}` | on `127.0.0.1` the host names no tenant. After sign-in it must match the token, or you get 403 `tenant_mismatch` |
| `X-Screen` | `Leads` | screen key, saved in the audit trail. Required on every write |
| `X-Request-Id` | `{{$guid}}` | a UUID for tracing, new on each Send |
| `Idempotency-Key` | `{{$guid}}` | POSTs only. A new UUID per action; a retry of the *same* action re-uses its key |
| `If-Match` | `{{leadVersion}}` | PATCH only. The record's `version` (or `ETag`, the same value), sent as is |
| `Accept` | `application/json` | |
| `Content-Type` | added for you by Body → raw → JSON | |

The kit README says: send every header the contract names, *even where the API doesn't refuse a call without it
today*. A later release may refuse it, and the audit trail needs it.

---

## Part 3 — The 4 calls

### CALL 1 — `GET /v1/leads`
1. Collection **⋯** → **Add request** → name it `1 GET leads`. Method: **GET**.
2. URL: `{{baseUrl}}/v1/leads?limit=200` (limit must be 1–200; the default is 50).
3. **Authorization** → Bearer Token → `{{token}}`.
4. **Headers:** `X-Tenant: {{tenant}}`, `X-Screen: Leads`, `Accept: application/json`.
5. **Body:** none. Click **Send**.
6. ✅ **200 OK.** The body is `{ "items": [ … ], "next_cursor": null }`.
   On fresh demo data, `items` includes **Rohan Das** (`source_code: "referral"`, `status: "new"`).
7. Copy: nothing yet.

Optional pre-check: `GET {{baseUrl}}/v1/config/lists` with the same auth and headers → **200**. Search for `"lead_source"` and
confirm that `"value_code": "event"` is there and `"active": true`.

### CALL 2 — `POST /v1/leads`
1. Add request `2 POST lead`. Method **POST**. URL `{{baseUrl}}/v1/leads`.
2. Authorization → Bearer → `{{token}}`.
3. **Headers:** `X-Tenant: {{tenant}}`, `X-Screen: Leads`, `X-Request-Id: {{$guid}}`,
   `Idempotency-Key: {{$guid}}`, `Accept: application/json`.
4. **Body** → **raw** → **JSON**:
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
   Only `source_code` and `name` are required. Any field that isn't in `LeadInput` is refused.
5. **Send.** ✅ **201 Created**, with `"status": "new"`.
6. Copy:
   - `lead_id` → environment `leadId`
   - `version` → environment `leadVersion` (the response **Headers** tab shows the same value as `ETag`)
   - Also paste this `version` into a notepad. It's needed for N1.
   - **Save** the environment.
7. ⚠️ Don't click Send again. `{{$guid}}` makes a new key on each Send, so you would get a **second** lead.
8. Re-run `1 GET leads`: your lead is now **first** (newest first).

### CALL 3 — `PATCH /v1/leads/{id}`
1. Add request `3 PATCH lead`. Method **PATCH**. URL `{{baseUrl}}/v1/leads/{{leadId}}`.
2. Authorization → Bearer → `{{token}}`.
3. **Headers:** `X-Tenant: {{tenant}}`, `X-Screen: Leads`, `X-Request-Id: {{$guid}}`,
   `If-Match: {{leadVersion}}`, `Accept: application/json`. **No** Idempotency-Key.
4. **Body** → raw → JSON (only the fields that change):
   ```json
   {
     "name": "QA-Punith-Lead-Ananya-Updated",
     "note": "QA-Punith-Called back, keen to apply"
   }
   ```
   `status` can't be set here. State changes only through actions such as invite.
5. **Send.** ✅ **200 OK**, showing the new name and note.
6. Copy the **new** `version` → `leadVersion`, then **Save**. Keep the old one in the notepad for N1.

### CALL 4 — `POST /v1/leads/{id}/invite`
1. Add request `4 POST invite`. Method **POST**. URL `{{baseUrl}}/v1/leads/{{leadId}}/invite`.
2. Authorization → Bearer → `{{token}}`.
3. **Headers:** `X-Tenant: {{tenant}}`, `X-Screen: Leads`, `X-Request-Id: {{$guid}}`,
   `Idempotency-Key: {{$guid}}`, `Accept: application/json`. (No If-Match: the contract doesn't list it here.)
4. **Body** → raw → JSON:
   ```json
   { "channel": "email" }
   ```
   Allowed values: `email`, `whatsapp`, `sms`, `in_app`. With `{}` (no channel) and a lead that has both an email and a mobile,
   the link goes **by email and by WhatsApp** (D156/H27).
5. **Send.** ✅ **201 Created.** The body is an **Invitation**. Check: `lead_id` = your lead, `channel: "email"`,
   `sent_to: "qa.punith.lead01@example.com"`, `kind: "application"`, and `expires_at` about 7 days ahead.
6. Copy (optional): `invitation_id`.
7. **Prove it was "sent":** open `../ha-dev-kit-r15/packages/api/.dev-outbox.jsonl` and look at the last lines.
   One has `"destination": "qa.punith.lead01@example.com"` and a link containing `/invite/<token>`. Nothing is
   really emailed in development. The API itself writes this line when the invite commits; the worker isn't involved.
   If the line isn't there, check the API terminal (terminal 1) for an error.
8. Re-run `1 GET leads`: your lead's `status` is now **`invited`**.
9. ⚠️ Each staff user can send a limited number of invitations per day: the setting `invitations_per_staff_day`, which is
   **200** in the template seed. Past it you get **429 `rate_limited`**. (`API_CATALOGUE.md` still says twenty; the database
   enforces 200.)
10. If you name a `channel` the lead has no contact for (for example `"whatsapp"` on a lead with no mobile), you get
    **422 `validation`** with `errors[0].field` = `"channel"`.

---

## Part 4 — Negative tests (real API, port 3000)

An error body looks like:
```json
{ "type": "…", "title": "…", "status": 422, "code": "validation", "errors": [{ "field": "source_code", "message": "…" }] }
```

### N1 — Stale `If-Match`
1. In `3 PATCH lead` → Headers, set `If-Match` to the **old** version from your notepad (instead of `{{leadVersion}}`).
2. Body: `{ "note": "QA-Punith-Stale edit attempt" }` → **Send**.
3. ✅ **412**, `"code": "precondition_failed"`. Re-run GET: the note did **not** change.
4. Change `If-Match` back to `{{leadVersion}}`.

### N2 — Unknown `source_code`
1. In `2 POST lead`, set the body to:
   ```json
   { "source_code": "qa_punith_not_a_source", "name": "QA-Punith-Lead-BadSource", "email": "qa.punith.lead02@example.com" }
   ```
2. **Send.** ✅ **422**, `"code": "validation"`, and `errors[0].field` = `"source_code"` (from `api/error_map.json`).
3. Re-run GET: no `QA-Punith-Lead-BadSource` lead exists.

### N3 — Wrong role: the Super Admin (from the kit)
1. In `1 GET leads` → Authorization tab, change the token to `{{tokenSuperAdmin}}` → **Send**.
2. ✅ **403**, `"code": "forbidden"`. Only `membership` holds `enquiry.manage` (`db/seed/00_platform.sql`).
3. Set the token back to `{{token}}`.

### N4 — Idempotency key re-used with a different body (from the kit)
1. Run `uuidgen` in a terminal, paste the result into the environment variable `idemKey`, and **Save**.
2. In `2 POST lead` → Headers, set `Idempotency-Key` to `{{idemKey}}`. Body:
   ```json
   { "source_code": "referral", "name": "QA-Punith-Lead-Idem", "email": "qa.punith.lead03@example.com" }
   ```
3. **Send** → **201**. Note the `lead_id`.
4. **Send again, unchanged.** ✅ You get the **same** `lead_id` again (the first result replayed, no duplicate).
5. Change `"name"` to `"QA-Punith-Lead-Idem-Changed"` → **Send**.
   ✅ **422**, `"code": "idempotency_key_reused"`.
6. Set `Idempotency-Key` back to `{{$guid}}`.

### N5 — `limit` out of range (from the contract)
1. In `1 GET leads`, change the URL to `{{baseUrl}}/v1/leads?limit=201` → **Send**.
2. ✅ **422**, `"code": "validation"` (limit must be 1–200). Change it back to `limit=200`.

A **2xx** on any negative test is a bug. Report it with a screenshot of the request (URL, headers, body) and the response.

---

## Checklist

| # | Call | Expected | ✓ |
|---|---|---|---|
| 1 | GET /v1/leads | 200 (Rohan Das on fresh data) | ☐ |
| 2 | POST /v1/leads | 201, `leadId` and `leadVersion` saved | ☐ |
| 3 | PATCH /v1/leads/{id} | 200, new `leadVersion` saved | ☐ |
| 4 | POST /v1/leads/{id}/invite | 201, a line in `.dev-outbox.jsonl`, lead `invited` | ☐ |
| N1 | stale If-Match | 412 `precondition_failed` | ☐ |
| N2 | bad source_code | 422 `validation`, field `source_code` | ☐ |
| N3 | Super Admin token | 403 `forbidden` | ☐ |
| N4 | same key, other body | 422 `idempotency_key_reused` | ☐ |
| N5 | limit=201 | 422 `validation` | ☐ |

## Error reference (`API_CATALOGUE.md` › Error codes, kit README § 12)

| Status / code | Meaning in this screen |
|---|---|
| 401 `unauthenticated` | the token expired (15 min) or the keys were reset: run `dev:token` again |
| 403 `forbidden` | the role lacks `enquiry.manage`: use Mahima |
| 403 `tenant_mismatch` | `X-Tenant` names another tenant than the token |
| 404 `tenant_unknown` | no tenant named, or the data was reinstalled: run `dev:token` again |
| 404 `not_found` | a wrong `leadId` (or one this session can't see) |
| 409 `idempotency_in_flight` | the same key while the first request is still running |
| 412 `precondition_failed` | a stale `If-Match` |
| 422 `validation` | a body, header or query value doesn't match the contract, a bad `source_code`, or an invite `channel` the lead has no contact for |
| 422 `idempotency_key_reused` | the same key with a different body |
| 422 `cross_tenant_reference` | a `party_id` or `referred_by_party_id` from another tenant |
| 429 `rate_limited` | more invitations in a day than `invitations_per_staff_day` (200 by default) |
