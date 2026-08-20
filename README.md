# Vobiz XML — Appointment Reminder Calls

An outbound appointment reminder service that calls a customer, reads back their appointment details, and records whether they confirmed, want to reschedule, or cancelled — built with Vobiz Voice XML, FastAPI, and Python.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![Docs](https://img.shields.io/badge/Docs-docs.vobiz.ai-0A66C2.svg)](https://docs.vobiz.ai)

## Overview

No-shows are expensive. A clinic, salon, garage, or field-service business books a
slot, the customer forgets, and the slot is lost with no chance to refill it. A
reminder call the day before recovers most of that: the customer either confirms,
tells you they need a different time, or cancels early enough for the slot to be
resold.

This repository is a complete working implementation of that loop. It exposes a
small JSON API that your own application calls to schedule reminders, places the
outbound call through the Vobiz Call API, drives the conversation with Vobiz Voice
XML, and writes the outcome back against the appointment record. Cancellation is
deliberately two-step — a single mis-pressed key should never destroy a booking —
and a caller who hangs up without pressing anything is recorded as `no_answer`
rather than being silently lost.

The example is built around an appointment store with an explicit status
lifecycle, so the interesting part is not just the XML but the correlation: each
outbound call is bound to a Vobiz `CallUUID` at dial time, and every webhook that
arrives later is matched back to the right appointment through that UUID. That is
the pattern you will reuse in any outbound campaign where the result of the call
matters more than the call itself.

At the end you have a service you can point your booking system at: POST an
appointment, and later GET the outcome. The store is in-memory so you can run it
immediately with no database; swapping it for Postgres is a single-class change.

## What you can build with it

- **Clinic and dental reminders** — call patients 24 hours before a slot and free
  up cancelled appointments for the waiting list.
- **Field-service confirmations** — confirm an engineer visit window before the
  van is dispatched, avoiding a wasted trip.
- **Salon, spa, and studio bookings** — reduce no-shows on high-value time slots
  where walk-in replacement is unlikely.
- **Delivery and collection windows** — confirm someone will be at the address
  before a courier is routed.
- **Interview and viewing confirmations** — recruiters and letting agents
  confirming attendance at a scheduled time.
- **Renewal and service-due nudges** — reuse the same confirm / defer / decline
  keypad flow for any yes-no-later decision.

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
              │             ├── 1 → status: cancelled → Speak → Hangup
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

## Prerequisites

- A **Vobiz account** with an auth ID and auth token — [sign up](https://vobiz.ai).
- A **Vobiz phone number (DID)** with outbound calling enabled, used as the
  caller ID. See the [phone numbers guide](https://docs.vobiz.ai).
- **Python 3.9 or newer**. `appointment_store.py` uses builtin generic types in
  annotations (`dict[str, Appointment]`), so 3.9 is the floor; 3.10+ is
  recommended.
- **A public HTTPS URL.** Vobiz must reach your webhooks from the internet. For
  local development the server starts an [ngrok](https://ngrok.com) tunnel for
  you via `pyngrok`; in a deployed environment set `PUBLIC_URL` instead.

## Setup

1. **Clone the repository and enter it.**

   ```bash
   git clone https://github.com/vobiz-ai/-Vobiz-Appointment-reminder-XML-Python.git
   cd -Vobiz-Appointment-reminder-XML-Python
   ```

2. **Create a virtual environment.**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   ```

3. **Install dependencies.**

   ```bash
   pip install -r requirements.txt
   ```

4. **Create your environment file.**

   ```bash
   cp .env.example .env
   ```

   The server loads `.env` from its own directory, so this works no matter where
   you start the process from.

5. **Fill in `.env`.** Set `VOBIZ_AUTH_ID`, `VOBIZ_AUTH_TOKEN`, and
   `FROM_NUMBER` at minimum. Leave `PUBLIC_URL` empty for local development.

6. **Optional — add an ngrok auth token.** Set `NGROK_AUTH_TOKEN` to get a
   stable, rate-limit-free tunnel. Without it `pyngrok` still works, on ngrok's
   anonymous tier.

## Configuration

Every variable the code reads, all via `os.getenv` in `server.py`:

| Variable | Required | Default | Description |
|---|---|---|---|
| `VOBIZ_AUTH_ID` | Yes | *(empty)* | Vobiz account auth ID. Sent as the `X-Auth-ID` header and interpolated into the Call API path. |
| `VOBIZ_AUTH_TOKEN` | Yes | *(empty)* | Vobiz account auth token. Sent as the `X-Auth-Token` header. |
| `FROM_NUMBER` | Yes | *(empty)* | Your Vobiz DID in E.164, used as the outbound caller ID in the Call API payload. |
| `HTTP_PORT` | No | `8000` | Port Uvicorn binds on `0.0.0.0`. Also the port tunnelled by ngrok. |
| `PUBLIC_URL` | No | *(empty)* | Public HTTPS base URL of this service. When set, ngrok is skipped entirely. A trailing slash is stripped automatically. |
| `NGROK_AUTH_TOKEN` | No | *(empty)* | ngrok auth token for local development. Ignored when `PUBLIC_URL` is set. |

There are no other variables. Anything you add to `.env` beyond this table has no
effect on the running server.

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
See the [Voice XML reference](https://docs.vobiz.ai) for the full element set.

## Security notes

- **Credentials live in `.env` only.** `.env` is git-ignored; `.env.example`
  contains placeholders. Never commit a real auth token.
- **Appointment records are personal data.** Name, phone number, and appointment
  time are PII. The in-memory store keeps them only for the process lifetime — if
  you move to a database, apply your own retention policy and access controls.
- **The Vobiz webhooks are unauthenticated as written.** Any host that can reach
  your `PUBLIC_URL` can POST to `/answer` and friends. Before deploying, restrict
  those routes to Vobiz — by source-IP allowlist, a shared secret in the URL, or
  request signature validation.
- **`appt_id` is a UUID4** and acts as a capability: anyone holding it can drive
  that appointment's flow. Do not log full webhook URLs where they can leak.
- **The scheduling API has no authentication.** `POST /appointments` places a real,
  billable call. Put it behind your own auth before exposing it beyond localhost.
- **ngrok tunnels are public.** Treat a running tunnel as a publicly addressable
  service and shut it down when you are finished.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `POST /appointments` returns `502 "Appointment saved but call failed"` | The Vobiz Call API rejected the request — usually bad credentials, a `FROM_NUMBER` that is not a DID on your account, or a `to` number that is not E.164. | Read the exception text in the response detail and the `Call trigger failed` log line. Verify `VOBIZ_AUTH_ID`/`VOBIZ_AUTH_TOKEN` and that `FROM_NUMBER` is `+`-prefixed E.164. |
| The call connects but the caller hears nothing, or it drops instantly | `BASE_URL` was empty or wrong when the call was placed, so Vobiz could not fetch `/answer`. | `BASE_URL` is only assigned in `main()`. Start the process with `python server.py`, not by importing `app` into another ASGI runner, or set `PUBLIC_URL` explicitly. |
| Caller hears "Hello there … appointment scheduled for tomorrow" | `/answer` could not find the appointment, so it fell back to its defaults — the `appt_id` query parameter was missing or unknown. | Ensure the call was placed through `POST /appointments` so `answer_url` carries `?appt_id=`. A restart clears the in-memory store and orphans in-flight calls. |
| Keypad presses are ignored; the menu just repeats | `/appt-choice` received no `Digits` field, or a digit other than 1, 2, 3, or 9 — both paths redirect back to `/answer`. | Confirm `python-multipart` is installed so FastAPI can parse the form post, and check the caller is sending DTMF rather than speaking. |
| Every appointment ends as `no_answer` even though the caller pressed a key | The `CallUUID` seen at hangup does not match the one bound at dial time, so `update_status()` found nothing to update. | The bound UUID comes from the Call API's `api_id`. Log both values and confirm they agree; the store's `_call_index` is the only link between them. |
| `PATCH /appointments/{id}/cancel` returns `400` | The appointment is no longer `pending` — `abort()` only accepts that state. | Once a call has been placed the appointment is `calling`; cancel it on the call itself rather than in the store. |
| Server exits at startup with an ngrok error | No `NGROK_AUTH_TOKEN` and the anonymous tunnel limit was hit, or another tunnel is already open. | Set `NGROK_AUTH_TOKEN`, kill any stray `ngrok` process, or set `PUBLIC_URL` to skip tunnelling. |
| Credentials appear empty despite a populated `.env` | The file is not next to `server.py`. | The loader resolves `.env` relative to `server.py`, so run `cp .env.example .env` inside the repository directory. |

## Roadmap

> Planned improvements to this example. Ideas and pull requests are welcome —
> open an issue to discuss anything here.

- [ ] Replace the in-memory `AppointmentStore` with a persistent backend so
      outcomes survive a restart and in-flight calls are not orphaned.
- [ ] Add scheduled dispatch — store a `remind_at` timestamp and place the call
      at that time, rather than immediately on `POST /appointments`.
- [ ] Retry calls that end as `no_answer`, with a configurable attempt limit and
      backoff between attempts.
- [ ] Authenticate the scheduling API and verify that inbound webhooks genuinely
      originate from Vobiz.
- [ ] Add a test suite covering the status lifecycle and the generated XML for
      every digit branch.
- [ ] Emit structured logs and metrics for confirm, reschedule, cancel, and
      no-answer rates so campaign performance is observable.
- [ ] Support additional languages and voices, selected per appointment rather
      than hard-coded to `en-US`.

## Contributing

Issues and pull requests are welcome. Before opening a PR:

```bash
pip install -r requirements.txt
python -m compileall server.py appointment_store.py
python server.py        # confirm the server starts and /health responds
```

Keep changes grounded in what the code actually does, and update the
Configuration and API reference tables if you add or rename anything.

## License

Released under the [MIT License](./LICENSE) © Vobiz.

MIT is permissive: you may use, modify, and redistribute this code, including in
closed-source commercial products, provided the copyright notice and licence text
are retained. There is no warranty. If your organisation needs a different
licensing arrangement, contact [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

## Built by Team Vobiz

[Vobiz](https://vobiz.ai) is a programmable voice and SIP-trunking platform for
voice APIs, SIP trunking, and AI voice agents. This repository is built and
maintained by the Vobiz team.

**Maintainer:** Piyush Sahoo — [piyush@vobiz.ai](mailto:piyush@vobiz.ai) · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)

Questions, or want to talk through an integration? Open an issue on this repo,
or reach out directly at [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

**Useful links:** [Docs](https://docs.vobiz.ai) · [API reference](https://docs.vobiz.ai/api-reference) · [Sign up](https://vobiz.ai)
