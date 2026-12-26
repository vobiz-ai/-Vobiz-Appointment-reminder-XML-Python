# Reference: Appointment reminder calls with VobizXML

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

Your application POSTs an appointment. The service stores it, immediately places
an outbound call through the Vobiz Call API, and binds the returned `api_id` to
the appointment as its `call_uuid`. When the customer answers, Vobiz fetches the
`answer_url`, which carries the `appt_id` as a query parameter — that parameter is
how each webhook knows which appointment it is speaking about. The keypad response
is written back against the appointment via the `CallUUID` present in every Vobiz
webhook form post.

```
POST /appointments  {phone, name, date, time}
  └── store.create()  → status: pending
        └── POST https://api.vobiz.ai/api/v1/Account/{auth_id}/Call/
              └── store.bind_call(api_id) → status: calling

Vobiz answers → POST /answer?appt_id=<id>
  └── "Hello <name>! You have an appointment scheduled for <date> at <time>."
        └── Gather: 1=Confirm, 2=Reschedule, 3=Cancel, 9=Repeat
              ├── 1 → status: confirmed             → Speak → Hangup
              ├── 2 → status: reschedule_requested  → Speak → Hangup
              ├── 3 → "Are you sure you want to cancel?"
              │       └── Gather: 1=Yes, 2=Keep it
              │             ├── 1 → status: canceled → Speak → Hangup
              │             └── 2 → Redirect back to /answer
              ├── 9 → Redirect back to /answer
              └── (no input / other) → Redirect back to /answer

Call ends → POST /hangup
  └── still "calling"? → status: no_answer
```

Two details are worth calling out. First, the fall-through: if the caller presses
nothing at all, the `<Gather>` completes without digits and the `<Speak>` element
after it plays a closing message before `<Hangup/>`. Second, an unrecognised digit
does not fail — it redirects back to `/answer`, so the menu simply repeats.

## Architecture

| File | Responsibility |
|---|---|
| `server.py` | FastAPI application. Hosts both the scheduling API your app calls and the Vobiz webhooks, generates all Voice XML, and triggers outbound calls via `_trigger_vobiz_call()`. |
| `appointment_store.py` | In-memory `AppointmentStore` plus the `Appointment` dataclass. Owns the status lifecycle and the `call_uuid → appointment` index used to correlate webhooks. |
| `.env.example` | Template for the six environment variables the server reads. Copy to `.env`. |
| `requirements.txt` | Pinned dependencies: FastAPI, Uvicorn, python-multipart, python-dotenv, pyngrok, requests, pydantic. |
| `.gitignore` | Excludes `.env`, virtualenvs, logs, and key material from version control. |

### Appointment status lifecycle

`appointment_store.py` defines seven states. Every appointment is in exactly one:

| Status | Set by | Meaning |
|---|---|---|
| `pending` | `store.create()` | Scheduled, call not yet placed. |
| `calling` | `store.bind_call()` | Outbound call accepted by Vobiz, awaiting an outcome. |
| `confirmed` | `/appt-choice`, digit `1` | Customer confirmed attendance. |
| `reschedule_requested` | `/appt-choice`, digit `2` | Customer wants a different time. |
| `cancelled` | `/appt-cancel-confirm`, digit `1` | Customer cancelled and double-confirmed. |
| `no_answer` | `/hangup` | Call ended while still `calling` — no keypad response was recorded. |
| `aborted` | `PATCH /appointments/{id}/cancel` | Cancelled by your application before the call went out. Only valid from `pending`. |

## Running it

Start the server:

```bash
python server.py
```

You should see a banner listing the resolved base URL and the routes:

```
============================================================
  04 — Appointment Reminder
  Schedule call : POST https://<your-tunnel>.ngrok.io/appointments
  Bulk schedule : POST https://<your-tunnel>.ngrok.io/appointments/bulk
  List outcomes : GET  https://<your-tunnel>.ngrok.io/appointments
  Stats         : GET  https://<your-tunnel>.ngrok.io/appointments/stats
  Hangup URL    : https://<your-tunnel>.ngrok.io/hangup
============================================================
```

Confirm it is healthy:

```bash
curl http://localhost:8000/health
```

Schedule a reminder call — this places the call immediately:

```bash
curl -X POST http://localhost:8000/appointments \
  -H "Content-Type: application/json" \
  -d '{"phone":"+15550003333","name":"John","date":"April 5th","time":"3 PM"}'
```

The response is the created appointment, including its `id` and the `call_uuid`
returned by Vobiz. Answer the call, press a key, then read the outcome back:

```bash
curl http://localhost:8000/appointments
curl http://localhost:8000/appointments/stats
```

`stats` returns a total and a per-status breakdown, which is the quickest way to
see a campaign's confirm rate.

## API reference

### Your application calls these

| Method | Path | Body / query | Description |
|---|---|---|---|
| `POST` | `/appointments` | `{"phone","name","date","time"}` | Creates an appointment and immediately places the outbound call. Returns `201` with the appointment, or `502` if the appointment was saved but the call could not be placed. |
| `POST` | `/appointments/bulk` | JSON array of the same object | Schedules several reminders in one request. Each result carries `call_triggered`, plus `error` when that one failed. Returns `201`. |
| `GET` | `/appointments` | `?status=confirmed` *(optional)* | Lists appointments newest-first, optionally filtered to one status. |
| `GET` | `/appointments/stats` | — | Total count and a count per status. |
| `GET` | `/appointments/{id}` | — | One appointment. `404` if the id is unknown. |
| `PATCH` | `/appointments/{id}/cancel` | — | Aborts a reminder before the call is placed. `400` unless the appointment is still `pending`. |
| `GET` | `/health` | — | Liveness check. Returns status, the resolved `base_url`, and the store stats. |

Note that `/appointments/stats` is declared before `/appointments/{appt_id}` in
`server.py`; FastAPI matches routes in order, so the literal path wins over the
parameterised one.

### Vobiz calls these

| Method | Path | Description |
|---|---|---|
| `POST` | `/answer?appt_id=<id>` | Answer webhook. Returns the reminder `<Gather>`. |
| `POST` | `/appt-choice?appt_id=<id>` | Handles digit `1` / `2` / `3` / `9`; anything else redirects back to `/answer`. |
| `POST` | `/appt-cancel-confirm?appt_id=<id>` | Second cancellation confirmation. Digit `1` cancels; anything else keeps the appointment and redirects to `/answer`. |
| `POST` | `/hangup` | Call-ended webhook. Marks a still-`calling` appointment as `no_answer`. |

### Outbound call payload

`_trigger_vobiz_call()` POSTs to
`https://api.vobiz.ai/api/v1/Account/{VOBIZ_AUTH_ID}/Call/` with a 10-second
timeout, authenticating with the `X-Auth-ID` and `X-Auth-Token` headers:

| Field | Value |
|---|---|
| `from` | `FROM_NUMBER` |
| `to` | The appointment's `phone` |
| `answer_url` | `{BASE_URL}/answer?appt_id={appt.id}` |
| `answer_method` | `POST` |
| `hangup_url` | `{BASE_URL}/hangup` |
| `hangup_method` | `POST` |

The call UUID is read from the `api_id` field of the JSON response.

### Voice XML elements used

| Element | Attributes used here | Purpose |
|---|---|---|
| `<Speak>` | `voice="WOMAN"`, `language="en-US"` | Reads the reminder and every outcome message. |
| `<Gather>` | `action`, `method="POST"`, `inputType="dtmf"`, `numDigits="1"`, `executionTimeout` | Collects a single keypad digit. `executionTimeout` is `10` on the main menu and `8` on the cancellation confirmation. |
| `<Redirect>` | `method="POST"` | Returns control to `/answer` to repeat the menu, or after keeping an appointment. |
| `<Hangup/>` | — | Ends the call once a terminal outcome has been spoken. |

The digit is delivered to your webhook in the `Digits` form field; `CallUUID` is
present on every webhook and is what correlates the response to an appointment.
See the [Voice XML reference](https://www.vobiz.ai/docs) for the full element set.
