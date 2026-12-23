# Screen 4 — Main (Ops home, "Today"): Postman runbook

Sources: `WEB_SCREEN_TEST_PLAN.md` § 4, `src/screens/Main.tsx`, `api/ha_openapi.yaml`, and the dev kit
`../ha-dev-kit-r15` (seed `db/seed/30_demo_data.sql`, `packages/api-e2e/tests/applications.spec.ts`, the refusal test
`packages/api-e2e/tests/refusals.spec.ts`).

---

## Part 1 — What the screen does

Main is the home page for staff. It is **read-only**: it makes no writes and has no buttons that change data.

When the page loads it makes two calls:

1. `GET /v1/today` fills the page with:
   - **Your cases · do next**: the cases assigned to the signed-in user (`my_cases`).
   - **Team worklists**: how many items wait in each team queue (`worklists`). Four queues have a link to a screen:
     `received` → Intake, `with_committee` → Review, `payments_to_confirm` → Payments, `documents_to_verify` → Verify.
     Any other queue is listed without a link.
   - **Overdue**: the number of overdue cases (`overdue`).
   - **Follow-ups**: the number of messages sent today (`messages_today`).
   - **Stat tiles**: the number of cases per status (`cases_by_status`).
2. `GET /v1/cases` with the four open statuses fills **Open cases** (50 per page).

The find box at the top is disabled. Search is not released yet (`GET /v1/search` has no release tag in the contract).
The plan also lists `/v1/approvals/summary` and `/v1/reviews` for this screen. **Main does not call them**, so they are
not tested here. They belong to the Approvals and Reviews screens.

Role: every staff role holds `application.read`, so every staff role can open Main. The page header shows the role name.

---

## Part 2 — One-time setup

### Step A — The backend
As in Screen 1, Part 2, Step A. In `../ha-dev-kit-r15`, keep these running: `npm run api` (3000), `npm run mock:providers`
(4020), `npm run idp` (5190) and `npm run worker`. Check `GET http://127.0.0.1:3000/v1/tenant` with
`X-Tenant: hyderabad-angels` → **200**.

### Step B — Tokens
```bash
npm run -s dev:token -- mahima@ha.example      # Membership team (the main test user)
npm run -s dev:token -- finance@ha.example     # Finance: a second staff role
npm run -s dev:token -- mvarma@ha.example      # Committee chair: a third staff role
npm run -s dev:token -- +919800000001          # Soumya, an active MEMBER: used for the refusal test N1
```
Each command prints a token starting with `eyJ…`. A staff token lasts about 15 minutes; if a call returns
**401 `unauthenticated`**, run the command again.

### Step C — Postman environment
Add these variables to `HA Local` (see Screen 1, Step C), then select `HA Local` in the top-right drop-down.

| Variable | Value |
|---|---|
| `baseUrl` | `http://127.0.0.1:3000` |
| `tenant` | `hyderabad-angels` |
| `token` | Mahima's token |
| `tokenFinance` | Finance's token |
| `tokenCommittee` | the Committee chair's token |
| `tokenMember` | Soumya's token |
| `cursor` | empty (set in P2) |

Save the environment.

### Step D — Collection
Collections → **+** → name it **`QA – Screen 4 Main`**.

### The headers
Every call has the same headers. Nothing on this screen writes, so there is no `Idempotency-Key` and no `If-Match`.

| Header | Value | Why |
|---|---|---|
| `Authorization` | Authorization tab → **Bearer Token** → `{{token}}` | who you are. Use the role named in each test |
| `X-Tenant` | `{{tenant}}` | on `127.0.0.1` the host names no tenant. After sign-in it must match the token, or you get 403 `tenant_mismatch` |
| `X-Screen` | `Main` | the screen key. The contract asks for it on every call |
| `X-Request-Id` | `{{$guid}}` | a UUID for tracing. New on each Send |
| `Accept` | `application/json` | |

---

## Part 3 — The calls, in order

### Reads: the two calls the screen makes

**R1 — the Today payload.** `GET {{baseUrl}}/v1/today`
- Bearer: `{{token}}` (Mahima). Body: none.
- Expected: **200**. The body has the keys `my_cases`, `worklists`, `overdue`, `messages_today` and `cases_by_status`.
  `overdue` and `messages_today` are whole numbers. `worklists` is an object: each key is a queue name, each value a
  count.
- Copy one value for the cross-check in R3: the value of `worklists.received`.

**R2 — the open cases.** `GET {{baseUrl}}/v1/cases?status=open&status=waiting_applicant&status=escalated&status=on_hold&limit=50`
- Bearer: `{{token}}`.
- Expected: **200**. Every item has a `status` of `open`, `waiting_applicant`, `escalated` or `on_hold`. None is `closed`.
  The body has `items` and `next_cursor`. If there are more than 50 cases, `next_cursor` is not null.

### Cross-checks: the numbers must agree with the source lists

**R3 — the received queue.** `GET {{baseUrl}}/v1/applications?stage=received&limit=200`
- Expected: **200**. The number of `items` equals `worklists.received` from R1.
  (The Intake queue and the Today count read the same stage. If they differ, one of them is wrong.)

**R4 — the cases per status.** `GET {{baseUrl}}/v1/cases?status=open&limit=200`
- Expected: **200**. Count the items with `status` = `open`. That count equals `cases_by_status.open` from R1.
  Repeat with `status=waiting_applicant`, `escalated` and `on_hold`. Each count matches its tile.
  - If there are more than 200 open cases in the seed, the count will not match. Use `limit=200` and a cursor (see P2).

### Other roles: the same page works for every staff role

**R5 — Finance.** `GET {{baseUrl}}/v1/today` with `tokenFinance` as the bearer.
- Expected: **200**, the same five keys as R1. The numbers can differ from Mahima's, because `my_cases` depends on the user.
- Why: Finance holds `application.read`, which this endpoint needs.

**R6 — the Committee chair.** `GET {{baseUrl}}/v1/today` with `tokenCommittee` as the bearer.
- Expected: **200**, the same five keys as R1.

### Paging: the Open cases list

**P1 — the first page.** `GET {{baseUrl}}/v1/cases?status=open&status=waiting_applicant&status=escalated&status=on_hold&limit=1`
- Expected: **200**, one item. If there is more than one open case, `next_cursor` is not null. Copy it to `cursor`.

**P2 — the second page.** `GET {{baseUrl}}/v1/cases?status=open&status=waiting_applicant&status=escalated&status=on_hold&limit=1&cursor={{cursor}}`
- Expected: **200**, one item, with a different `case_id` from P1. The list has no duplicates across the two pages.

### Screen behaviour to check in the app (not an API call)

These checks need the web app running. They confirm the screen shows what the API returned.

- **Find box:** disabled, with the placeholder "Search comes with a later API release".
- **Worklist links:** clicking `received` opens Intake; `with_committee` opens Review; `payments_to_confirm` opens Payments;
  `documents_to_verify` opens Verify. A queue with no link (any other code) is shown as plain text.
- **Empty state:** if `my_cases` is empty, the card shows "nothing waiting" (or the screen's own empty text). It does not crash.

---

## Part 4 — Negative tests (real API, port 3000)

Error body: `{ "type", "title", "status", "code", "errors": [{ "field", "message" }] }`.

**N1 — a member cannot open the staff home.**
`GET {{baseUrl}}/v1/today` with `tokenMember` as the bearer.
Expected: **403**, `"code": "forbidden"`. `/v1/today` is a staff operation. The kit's refusal test checks that staff
operations refuse members (`packages/api-e2e/tests/refusals.spec.ts`).

**N2 — no token.**
`GET {{baseUrl}}/v1/today` with **No Auth** selected.
Expected: **401**, `"code": "unauthenticated"`.

**N3 — a status that does not exist.**
`GET {{baseUrl}}/v1/cases?status=mars&limit=50` with `token`.
Expected: **422**, `"code": "validation"`. The allowed values are `open`, `waiting_applicant`, `escalated`, `on_hold` and `closed`.

**N4 — a limit above the maximum.**
`GET {{baseUrl}}/v1/cases?status=open&limit=201` with `token`.
Expected: **422**, `"code": "validation"`. `limit` must be 1 to 200.

**N5 — another tenant's header.**
`GET {{baseUrl}}/v1/today` with `X-Tenant: some-other-tenant` (a slug that is not the token's tenant) and `token`.
Expected: **403**, `"code": "tenant_mismatch"`, or **404** `tenant_unknown` if the slug does not exist. Both are correct
refusals; record which one you get.

A **2xx** on N1, N2, N3, N4 or N5 is a bug. Report it with the request (URL, headers, bearer role) and the response.

---

## Checklist

| # | Call | Expected | ✓ |
|---|---|---|---|
| R1 | GET today (Mahima) | 200, five keys, `worklists.received` saved | ☐ |
| R2 | GET cases, open statuses | 200, no `closed` items | ☐ |
| R3 | received applications = `worklists.received` | counts equal | ☐ |
| R4 | cases per status = `cases_by_status` | counts equal for each status | ☐ |
| R5 | GET today (Finance) | 200 | ☐ |
| R6 | GET today (Committee chair) | 200 | ☐ |
| P1 | cases, limit 1 | 200, `cursor` saved | ☐ |
| P2 | cases, limit 1, cursor | 200, different `case_id` | ☐ |
| UI | find box, worklist links, empty state | as described | ☐ |
| N1 | member token | 403 `forbidden` | ☐ |
| N2 | no token | 401 `unauthenticated` | ☐ |
| N3 | status `mars` | 422 `validation` | ☐ |
| N4 | limit 201 | 422 `validation` | ☐ |
| N5 | other tenant header | 403 `tenant_mismatch` or 404 `tenant_unknown` | ☐ |

## Error reference

| Status / code | Meaning on this screen |
|---|---|
| 401 `unauthenticated` | the token expired (about 15 minutes) or is missing: run `dev:token` again |
| 403 `forbidden` | the token belongs to a member, or the role lacks `application.read` |
| 403 `tenant_mismatch` | `X-Tenant` names another tenant than the token |
| 404 `tenant_unknown` | the tenant slug does not exist |
| 422 `validation` | a status outside the enum, or a limit outside 1–200 |

## Why this screen has few calls

Main reads two things and changes nothing, so it has two endpoints and no writes. Its test depth comes from checking that
the numbers on the page agree with the source lists (R3, R4), that every staff role sees the page (R5, R6), and that paging
works (P1, P2). The plan's extra entries (`/v1/approvals/summary`, `/v1/reviews`) belong to other screens.
