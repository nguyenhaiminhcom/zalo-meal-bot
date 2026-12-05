# Zalo Meal Coordination Bot

A Python Zalo bot project (2026) for collecting daily meal choices and sending scheduled messages. It also includes Zalo commands for meal records and Google Calendar event creation.

## Features

- Receives Zalo updates through a Flask `POST /webhook` endpoint and records meal choices for the following day in JSON data.
- Sends daily meal prompts, applies an evening default choice for people who have not responded, and sends a meal schedule using APScheduler.
- Provides `/start`, `/help`, `/check`, `/update`, `/create_event`, `/create_events`, and `/summarize_meals` handlers.
- Creates Google Calendar events from bot commands through the Google Calendar API wrapper.
- Exposes `POST /send_user` to send a text message to a specified Zalo user.
- Contains routines for calculating and sending household bill messages with QR payment images.

## Tech stack

- Python 3
- Flask, APScheduler, and `python-zalo-bot`
- Google Calendar API client and Google authentication libraries
- JSON files for meal and user records
- Requests and qrcode for QR generation and upload routines

## Project structure

```text
.
├── app.py                 Flask webhook, messaging routines, and scheduler
├── config.py              Environment-backed bot configuration
├── requirements.txt       Python dependencies
├── bot/                   Zalo bot handlers, models, and data managers
├── data/                  JSON records used by the bot
└── services/              Google Calendar and YouTube API helpers
```

## Getting started

Use Python 3 with pip. From the repository root, install the pinned dependencies:

```bash
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in the required Zalo settings described below. Start the Flask app with:

```bash
python app.py
```

The app binds to port `8443` as set in `config.py`. The Zalo webhook URL must be publicly reachable and configured with the bot provider. Startup, webhook registration, and external API calls have not been tested as part of this README update.

## Configuration

Set these variables in `.env` (the file is loaded by `config.py`):

| Variable | Used for |
| --- | --- |
| `ZALO_BOT_TOKEN` | Zalo bot authentication |
| `WEBHOOK_URL` | Bot webhook registration |
| `SECRET_TOKEN` | Webhook secret token |

Do not commit `.env` or other secrets. The Google Calendar command handlers also refer to a service account key path in source code; that path is machine-specific, so Calendar commands require configuration before use.

## Notes

- Runtime data is read from and written to JSON files under `data/`.
- Running `app.py` starts scheduled jobs and invokes the meal schedule sender during startup.
- Some optional API helpers use local credential paths and external services; those flows are untested here.

More projects: https://nguyenhaiminh.com
