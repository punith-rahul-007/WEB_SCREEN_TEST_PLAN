# Screen 5 — Follow-ups (outbound messages and tasks): Postman runbook

Sources: `WEB_SCREEN_TEST_PLAN.md` § 5, `src/screens/FollowUps.tsx`, `api/ha_openapi.yaml`, and the dev kit
`../ha-dev-kit-r15` (`api/error_map.json`, `packages/api-e2e/tests/messages-oversight.spec.ts`).

---

## Part 1 — What the screen does

Membership opens **Follow-ups** to see every message and call that is going out, and decides what happens to each one.

1. **Four lists load:**
   - **Today:** messages with today's date (`GET /v1/messages?date=`).
   - **Held:** messages with `status=held`.
   - **Failed:** messages with `status=failed`.
   - **Tasks due:** tasks with `status=due` and `due_to` today.
   It also loads **settings** (`send_window` and `holidays`, the sending rules).
2. **The week view** loads messages and tasks for a date range (`from`, `to`, `due_from`, `due_to`).
3. **Actions on a message:**
   - **Send now** → `POST /v1/messages/{id}/send-now`
   - **Hold** → `POST /v1/messages/{id}/hold` (a reason is optional)
   - **Release** (back to scheduled) → `POST /v1/messages/{id}/release`
   - **Skip** → `POST /v1/messages/{id}/skip` (a reason of at least 3 characters, and `X-Reason`)
   - **Move** to another time → `POST /v1/messages/{id}/move` (a new `scheduled_for`, a reason, and `X-Reason`)
   - **Combine** two messages for one person on one day → `POST /v1/messages/combine`
4. **Actions on a task:**
   - **Done** → `POST /v1/tasks/{id}/done` (an optional comment)
   - **Move** to another day → `POST /v1/tasks/{id}/move` (a new `due_on`)

Every action on this screen writes, so each POST sends an `Idempotency-Key`. There is no `If-Match` on these calls.

---

## Part 2 — One-time setup

### Step A — The backend
As in Screen 1, Part 2, Step A. In `../ha-dev-kit-r15`, keep these running: `npm run api` (3000), `npm run mock:providers`
(4020), `npm run idp` (5190) and `npm run worker`. The worker is needed: it sends the messages whose time has come, so a
message you "send now" is delivered by it. Check `GET http://127.0.0.1:3000/v1/tenant` with `X-Tenant: hyderabad-angels` → **200**.

### Step B — Tokens
```bash
npm run -s dev:token -- mahima@ha.example      # Membership team: message.manage (the main test user)
npm run -s dev:token -- finance@ha.example     # Finance: no message.manage, used for N5
npm run -s dev:token -- +919800000001          # Soumya, an active MEMBER: used for N6
```

### Step C — Test data
Follow-ups needs messages in the `scheduled` state. Screen 3's test created one for Neha Kapoor (`messageId`). Create or
find more before you start:

1. `GET {{baseUrl}}/v1/messages?status=scheduled&limit=200` → 200. Note the `message_id`, `person_id` and `scheduled_for`
   of at least **three** messages, and note which are dated today.
2. Set the variables below from that list. Use a different person for each message where you can.

Add these variables to `HA Local` (see Screen 1, Step C), then select it in the top-right drop-down.

| Variable | Value |
|---|---|
| `baseUrl` | `http://127.0.0.1:3000` |
| `tenant` | `hyderabad-angels` |
| `token` | Mahima's token |
| `tokenFinance` | Finance's token |
| `tokenMember` | Soumya's token |
| `msgA` | a scheduled message: used for send-now (A1) |
| `msgB` | a scheduled message: used for hold, release, skip and move (A2–A5) |
| `msgC` | a scheduled message for a different person: used for combine (A6) |
| `personC` | the `person_id` of `msgC` (from the same list) |
| `taskId` | an open task (from R5) |
| `today` | today's date, `2026-12-23` (update it each day) |
| `idemKey` | empty (used in N9) |

Save the environment.

**Data warnings**
- **Send now is one-way.** Once `msgA` is sent it cannot be sent again. Use a message you do not need afterwards.
- **Skip is one-way.** `msgB` is skipped in A3 and stays skipped. Do the move (A4) and hold (A2) on `msgB` **before** the skip,
  or use a second message for the skip.
- **One message per person per day** (`one_message_per_day`). If the seed or an earlier test already gives a person a
  message today, a second one is refused with 409 `message_cap`. This is a rule, not a bug.

### Step D — Collection
Collections → **+** → name it **`QA – Screen 5 Follow-ups`**. Do not reuse the generated requests in `postman/collections/`.

### The headers
Every call has `Authorization` and `X-Tenant`. Writes also have `X-Screen` and `X-Request-Id`.

| Header | Value | When | Why |
|---|---|---|---|
| `Authorization` | Authorization tab → **Bearer Token** → `{{token}}` | every call | who you are. Use the role named in each test |
| `X-Tenant` | `{{tenant}}` | every call | on `127.0.0.1` the host names no tenant. After sign-in it must match the token, or you get 403 `tenant_mismatch` |
| `X-Screen` | `FollowUps` | every call | the screen key, saved in the audit trail |
| `X-Request-Id` | `{{$guid}}` | every call | a UUID for tracing. New on each Send |
| `Idempotency-Key` | `{{$guid}}` | every POST action. A retry of the same action re-uses its key | a second Send with a new key acts again |
| `X-Reason` | `QA-Punith-<why>` | **skip** and **move** (required), optional elsewhere | goes to the audit trail. Required headers that are missing give 422 |
| `Accept` | `application/json` | every call | |

Note: `FollowUps` is the screen key. Use it exactly; `Followups` or `Follow-ups` is a different string.

---

## Part 3 — The calls, in order

### Reads (all expect **200**)

**R1 — messages today.** `GET {{baseUrl}}/v1/messages?date={{today}}&limit=200` with `token`.
- Expected: **200**. `items` is a list. Every item has a `scheduled_on`, `sent_at` or `scheduled_for` on today's date.
  Note the count: it is used in cross-check C1.

**R2 — held messages.** `GET {{baseUrl}}/v1/messages?status=held&limit=200` with `token`.
- Expected: **200**. Every item has `status` = `held`. Before A2, this list may be empty. That is fine.

**R3 — failed messages.** `GET {{baseUrl}}/v1/messages?status=failed&limit=200` with `token`.
- Expected: **200**. Every item has `status` = `failed`, and `failure_reason` is set. An empty list is fine.

**R4 — the week view.** `GET {{baseUrl}}/v1/messages?from={{today}}&to=2027-01-01&limit=200` with `token`.
- Expected: **200**. Every item's date is between `from` and `to`, and nothing is dated before `from`.
- Replace `2027-01-01` with a date seven days after `today` if you update the variable.

**R5 — tasks due today.** `GET {{baseUrl}}/v1/tasks?status=due&due_to={{today}}&limit=200` with `token`.
- Expected: **200**. Every item has `status` = `due`. Copy one `task_id` to `taskId` for A7 and A8.

**R6 — tasks for the week.** `GET {{baseUrl}}/v1/tasks?due_from={{today}}&due_to=2027-01-01&limit=200` with `token`.
- Expected: **200**. Every item's `due_on` is inside the range.

**R7 — the sending rules.** `GET {{baseUrl}}/v1/settings` with `token`.
- Expected: **200**. The settings include `send_window` and `holidays`. The screen shows them as the rules for sending.

### Actions on messages

Each action below expects **200** and a message back whose `status` shows the change. Each POST sends `Idempotency-Key`.

**A1 — send now.** `POST {{baseUrl}}/v1/messages/{{msgA}}/send-now`
- Headers: `Idempotency-Key: {{$guid}}`. No body.
- Expected: **200**, `status` = `sent`, `sent_at` set. Check that the text reaches
  `../ha-dev-kit-r15/packages/api/.dev-outbox.jsonl` (or the worker log) within a minute.

**A2 — hold.** `POST {{baseUrl}}/v1/messages/{{msgB}}/hold`
- Headers: `Idempotency-Key: {{$guid}}`
- Body: `{ "reason": "QA-Punith-Hold for review" }`
- Expected: **200**, `status` = `held`. Check R2 now lists it.

**A3 — release.** `POST {{baseUrl}}/v1/messages/{{msgB}}/release`
- Headers: `Idempotency-Key: {{$guid}}`. No body.
- Expected: **200**, `status` = `scheduled`. It is back in the queue.

**A4 — move.** `POST {{baseUrl}}/v1/messages/{{msgB}}/move`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Reason: QA-Punith-Move to later`
- Body:
  ```json
  { "scheduled_for": "2027-01-15T10:00:00+05:30", "reason": "QA-Punith-Move to later" }
  ```
  `scheduled_for` is a date and time with the offset. `reason` is required.
- Expected: **200**, `status` = `scheduled`, and `scheduled_for` now shows the new time.
- Quiet hours: the screen moves a message to 06:00 when it falls in quiet hours. If you send a time inside the send window
  from R7, the time may be kept as is. Record what you see.

**A5 — skip.** `POST {{baseUrl}}/v1/messages/{{msgB}}/skip`
- Headers: `Idempotency-Key: {{$guid}}`, `X-Reason: QA-Punith-Skip, applicant called`
- Body: `{ "reason": "QA-Punith-Skip, applicant called" }`
- Expected: **200**, `status` = `skipped`. Skipping is one-way: after this, `msgB` is not sent.
- ⚠️ Run A2–A4 on `msgB` first (see Step C warnings).

**A6 — combine.** `POST {{baseUrl}}/v1/messages/combine`
- Headers: `Idempotency-Key: {{$guid}}`
- Body:
  ```json
  { "person_id": "{{personC}}", "date": "{{today}}" }
  ```
  `personC` is the `person_id` of `msgC`. The contract requires both fields.
- Expected: **200**, the combined message. The messages for that person on that date are now one message (`status` `combined`
  on the others). If there is only one message for that person, record what the API says: the combine may refuse with
  422 or leave it as is.

### Actions on tasks

**A7 — mark a task done.** `POST {{baseUrl}}/v1/tasks/{{taskId}}/done`
- Headers: `Idempotency-Key: {{$guid}}`
- Body: `{ "comment": "QA-Punith-Called, will upload" }` (the comment is optional)
- Expected: **200**, the task with a done status. R5 no longer lists it as due.

**A8 — move a task.** `POST {{baseUrl}}/v1/tasks/{{taskId}}/move`
- Headers: `Idempotency-Key: {{$guid}}`
- Body: `{ "due_on": "2027-01-20" }`. `due_on` is required; `reason` is optional.
- Expected: **200**, and the task's `due_on` is now `2027-01-20`.
- Run A8 on a different task from A7 if A7 has finished it.

---

## Part 4 — Cross-checks

**C1 — the Main screen agrees.** The number of messages in R1 must equal `messages_today` on the Main screen
(`GET {{baseUrl}}/v1/today`, Screen 4, R1). Both count messages sent today. If they differ, one of them is wrong.
(Note: `messages_today` counts sent messages; R1 counts messages dated today. If the two definitions differ, record that.)

**C2 — the held list agrees with the screen.** After A2, R2 must list `msgB`. After A3, it must not.

---

## Part 5 — Negative tests (real API, port 3000)

Error body: `{ "type", "title", "status", "code", "errors": [{ "field", "message" }] }`.

**N1 — skip without `X-Reason`.** `POST …/v1/messages/{{msgB}}/skip` with the body `{ "reason": "QA-Punith-No header" }`,
no `X-Reason` header, new `Idempotency-Key`.
Expected: **422**, `"code": "validation"`. `X-Reason` is required on skip.

**N2 — a skip reason that is too short.** `POST …/skip` with `X-Reason: QA-Punith-Short` and the body `{ "reason": "ab" }`.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `reason`. `reason` must be at least 3 characters.

**N3 — move without a time.** `POST …/v1/messages/{{msgB}}/move` with `X-Reason` and the body `{ "reason": "QA-Punith-No time" }`.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `scheduled_for`.

**N4 — move to a time that is not a time.** `POST …/move` with `X-Reason` and the body `{ "scheduled_for": "tomorrow", "reason": "QA-Punith-Bad time" }`.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `scheduled_for`.

**N5 — wrong role: Finance sends.** `POST …/v1/messages/{{msgA}}/send-now` with `tokenFinance` as the bearer, new key.
Expected: **403**, `"code": "forbidden"`. Finance does not hold `message.manage`.

**N6 — a member reads the staff list.** `GET …/v1/messages?status=scheduled&limit=50` with `tokenMember` as the bearer.
Expected: **403**, `"code": "forbidden"`. The staff list is not open to members.

**N7 — a status that does not exist.** `GET …/v1/messages?status=mars&limit=50` with `token`.
Expected: **422**, `"code": "validation"`. The allowed values are `scheduled`, `held`, `sent`, `delivered`, `read`, `failed`, `skipped` and `combined`.

**N8 — a limit above the maximum.** `GET …/v1/messages?limit=201` with `token`.
Expected: **422**, `"code": "validation"`.

**N9 — the same `Idempotency-Key` with a different body.**
1. Run `uuidgen` and paste the result into `idemKey`. Save.
2. `POST …/v1/messages/{{msgB}}/hold` with `Idempotency-Key: {{idemKey}}`, body `{ "reason": "QA-Punith-Idem one" }`.
   Expected: **200** (or, if the message is already held, record the answer; this is the first send with the key).
3. Change the body to `{ "reason": "QA-Punith-Idem two" }`, same key.
   Expected: **422**, `"code": "idempotency_key_reused"`.
4. Set `Idempotency-Key` back to `{{$guid}}`. Release `msgB` (A3) so later tests still work.

**N10 — a task move without a date.** `POST …/v1/tasks/{{taskId}}/move` with body `{ "reason": "QA-Punith-No date" }`.
Expected: **422**, `"code": "validation"`, `errors[0].field` = `due_on`.

**N11 — send a message that is already sent.** `POST …/v1/messages/{{msgA}}/send-now` again after A1, new key.
Expected: **not 200**. The exact status is not named in the contract. **Record the status and code you get.** A second `200`
is a bug. The message must not be sent twice.

A **2xx** on N1–N6 or N8–N10 is a bug. Report it with the request (URL, headers, body, bearer role) and the response.

---

## Checklist

| # | Call | Expected | ✓ |
|---|---|---|---|
| R1 | messages today | 200, count saved for C1 | ☐ |
| R2 | messages held | 200 | ☐ |
| R3 | messages failed | 200 | ☐ |
| R4 | messages week range | 200, dates in range | ☐ |
| R5 | tasks due today | 200, `taskId` saved | ☐ |
| R6 | tasks week range | 200, dates in range | ☐ |
| R7 | settings | 200, `send_window` and `holidays` | ☐ |
| A1 | send now | 200, `sent` | ☐ |
| A2 | hold | 200, `held` | ☐ |
| A3 | release | 200, `scheduled` | ☐ |
| A4 | move (X-Reason) | 200, new `scheduled_for` | ☐ |
| A5 | skip (X-Reason) | 200, `skipped` | ☐ |
| A6 | combine | 200 or the recorded refusal | ☐ |
| A7 | task done | 200, not in R5 | ☐ |
| A8 | task move | 200, new `due_on` | ☐ |
| C1 | count agrees with Main | equal (or definition noted) | ☐ |
| C2 | held list agrees | after A2 yes, after A3 no | ☐ |
| N1 | skip without X-Reason | 422 `validation` | ☐ |
| N2 | skip reason `ab` | 422 `validation`, field `reason` | ☐ |
| N3 | move without time | 422 `validation`, field `scheduled_for` | ☐ |
| N4 | move to `tomorrow` | 422 `validation`, field `scheduled_for` | ☐ |
| N5 | Finance send-now | 403 `forbidden` | ☐ |
| N6 | member reads list | 403 `forbidden` | ☐ |
| N7 | status `mars` | 422 `validation` | ☐ |
| N8 | limit 201 | 422 `validation` | ☐ |
| N9 | same key, other body | 422 `idempotency_key_reused` | ☐ |
| N10 | task move without date | 422 `validation`, field `due_on` | ☐ |
| N11 | send an already-sent message | not 200 (record code) | ☐ |

## Error reference

| Status / code | Meaning on this screen |
|---|---|
| 401 `unauthenticated` | the token expired (about 15 minutes): run `dev:token` again |
| 403 `forbidden` | the role lacks `message.manage`, or the token is a member's |
| 403 `tenant_mismatch` | `X-Tenant` names another tenant than the token |
| 409 `message_cap` | a second message for one person on one day (`one_message_per_day`) |
| 409 `idempotency_in_flight` | the same key while the first request is still running |
| 422 `validation` | a missing `X-Reason`, a reason under 3 characters, a bad time or date, a status or limit outside the contract |
| 422 `idempotency_key_reused` | the same key with a different body |
| 404 `not_found` | a message or task ID that does not exist, or one this session cannot see |

## Reset

Sent, skipped and combined messages stay that way. To run the screen again from the start, reinstall the demo data with
`npm run db:install` in `../ha-dev-kit-r15` (⚠️ this wipes all local data, including the leads of Screen 1, the intake
changes of Screen 2 and the requests of Screen 3), then restart the API and get new tokens.
