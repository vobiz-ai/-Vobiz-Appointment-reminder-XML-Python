# Appointment reminder calls with VobizXML

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-appointment-reminder-xml-python)

Call customers before their appointment so they can confirm, ask to reschedule or cancel with one key press, and store each outcome against the appointment.

**Built with:** Python, the Vobiz Call API, VobizXML `<Speak>`, `<Gather>`, `<Redirect>` and `<Hangup>`, FastAPI

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="Your server places a reminder call through the Vobiz API; the person presses 1 to confirm, 2 to reschedule or 3 to cancel, and the outcome is stored.">
</picture>

1. `POST /appointments` saves the appointment and asks the Vobiz API to place the call.
2. Vobiz calls the person.
3. The phone network rings their phone. When they answer, Vobiz fetches `/answer`, which reads the reminder in a `<Gather>`.
4. The person presses a key.
5. The phone network carries the key press to Vobiz, which posts it to your server. The key press is stored as the outcome: 1 confirmed, 2 reschedule requested, 3 canceled after a second confirmation, 9 repeats. No key press is stored as `no_answer`.

Each appointment moves through `pending` → `calling` → `confirmed`, `reschedule_requested`, `cancelled` or `no_answer`. Canceling through the API before the call is placed sets it to `aborted`.

## Before you start

- Python 3.9 or newer.
- A Vobiz account with a phone number (DID).
- Your Vobiz Auth ID and Auth Token, to place calls.
- A public HTTPS URL for your server. Locally, the app opens an [ngrok](https://ngrok.com) tunnel for you; in production, set `PUBLIC_URL`.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/-Vobiz-Appointment-reminder-XML-Python.git
cd ./-Vobiz-Appointment-reminder-XML-Python
```

### 2. Install the dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Leave `PUBLIC_URL` empty to use ngrok locally.

### 4. Start the server

```bash
python server.py
```

The banner prints the server's public URL, including the **Answer URL** and **Hangup URL**.

### 5. Schedule a reminder

```bash
curl -X POST http://localhost:8000/appointments \
  -H "Content-Type: application/json" \
  -d '{"phone":"+91XXXXXXXXXX","name":"Customer Name","date":"April 5th","time":"3 PM"}'
```

This places the call straight away. The server places calls itself: there's no application to set up.

### 6. Test it

Answer the call and press `1`. `GET /appointments` shows the appointment as `confirmed`, and `GET /appointments/stats` gives the count for each outcome.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `VOBIZ_AUTH_ID` | Yes | None | Your Vobiz Auth ID, sent as `X-Auth-ID` to place calls. |
| `VOBIZ_AUTH_TOKEN` | Yes | None | Your Vobiz Auth Token, sent as `X-Auth-Token`. Keep it out of version control. |
| `FROM_NUMBER` | Yes | Empty | Your Vobiz number: the caller ID on reminder calls. |
| `HTTP_PORT` | No | `8000` | Port the server listens on, and the port ngrok tunnels to. |
| `PUBLIC_URL` | No | Empty | Your server's public HTTPS URL. When set, ngrok is skipped and every callback URL is built from it. |
| `NGROK_AUTH_TOKEN` | No | Empty | ngrok auth token for local development. Without it, ngrok opens a short-lived anonymous tunnel. |

## Endpoints

Vobiz calls `/answer`, `/appt-choice`, `/appt-cancel-confirm` and `/hangup`. Your app uses these:

| Method | Path | Description |
|---|---|---|
| POST | `/appointments` | Create an appointment and place the call: `{phone, name, date, time}`. |
| POST | `/appointments/bulk` | Schedule several at once, as a JSON array. |
| GET | `/appointments` | Every appointment and its outcome. Filter with `?status=`. |
| GET | `/appointments/{id}` | One appointment. |
| PATCH | `/appointments/{id}/cancel` | Cancel before the call is placed. |
| GET | `/appointments/stats` | Count for each outcome. |
| GET | `/health` | Health check. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `POST /appointments` returns `502 "Appointment saved but call failed"` | The Vobiz Call API rejected the request — usually bad credentials, a `FROM_NUMBER` that is not a DID on your account, or a `to` number that is not E.164. | Read the exception text in the response detail and the `Call trigger failed` log line. Verify `VOBIZ_AUTH_ID`/`VOBIZ_AUTH_TOKEN` and that `FROM_NUMBER` is `+`-prefixed E.164. |
| The call connects but the caller hears nothing, or it drops instantly | `BASE_URL` was empty or wrong when the call was placed, so Vobiz could not fetch `/answer`. | `BASE_URL` is only assigned in `main()`. Start the process with `python server.py`, not by importing `app` into another ASGI runner, or set `PUBLIC_URL` explicitly. |
| Caller hears "Hello there … appointment scheduled for tomorrow" | `/answer` could not find the appointment, so it fell back to its defaults — the `appt_id` query parameter was missing or unknown. | Ensure the call was placed through `POST /appointments` so `answer_url` carries `?appt_id=`. A restart clears the in-memory store and orphans in-flight calls. |
| Keypad presses are ignored; the menu just repeats | `/appt-choice` received no `Digits` field, or a digit other than 1, 2, 3, or 9 — both paths redirect back to `/answer`. | Confirm `python-multipart` is installed so FastAPI can parse the form post, and check the caller is sending DTMF rather than speaking. |
| Every appointment ends as `no_answer` even though the caller pressed a key | The `CallUUID` seen at hangup does not match the one bound at dial time, so `update_status()` found nothing to update. | The bound UUID comes from the Call API's `api_id`. Log both values and confirm they agree; the store's `_call_index` is the only link between them. |
| `PATCH /appointments/{id}/cancel` returns `400` | The appointment is no longer `pending` — `abort()` only accepts that state. | Once a call has been placed the appointment is `calling`; cancel it on the call itself rather than in the store. |
| Server exits at startup with an ngrok error | No `NGROK_AUTH_TOKEN` and the anonymous tunnel limit was hit, or another tunnel is already open. | Set `NGROK_AUTH_TOKEN`, kill any stray `ngrok` process, or set `PUBLIC_URL` to skip tunneling. |
| Credentials appear empty despite a populated `.env` | The file is not next to `server.py`. | The loader resolves `.env` relative to `server.py`, so run `cp .env.example .env` inside the repository directory. |

## Before you go to production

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

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-appointment-reminder-xml-python)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Outbound DTMF voice survey with VobizXML](https://github.com/vobiz-ai/Vobiz-Call-Survey-XML-Python): ask several questions on one call.
- [Voice OTP calls with VobizXML and Python](https://github.com/vobiz-ai/Vobiz-OTP-call-XML-Python): read a one-time code to the person instead.
- [Make an outbound call](https://www.vobiz.ai/docs/call/make-call): the Call API the server uses.
- [Gather XML element: collect digits or speech](https://www.vobiz.ai/docs/xml/gather): every `<Gather>` attribute.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/-Vobiz-Appointment-reminder-XML-Python/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
