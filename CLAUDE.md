# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file Flask webhook server that powers a Telegram chatbot for AUTENEX AUTOMATIONS IA. The bot is named "Paloma" and responds to Spanish-language keyword queries about the company's services (voice agents, automations, chatbots, n8n/Make workflows).

## Running the App

```bash
# Install dependencies
pip install -r requirements.txt

# Set required env var (see .env.example)
export TELEGRAM_TOKEN=your_token_here

# Run locally
python3 main.py
# Listens on 0.0.0.0:10000 (or $PORT if set)
```

There are no tests or linters configured in this project.

## Deployment

Deployed on Render (or any platform that reads `Procfile`). The `Procfile` runs `python3 main.py`. The platform must set `PORT` and `TELEGRAM_TOKEN` as environment variables.

Telegram must be configured to send webhook POST requests to `https://<deployed-url>/webhook`.

## Architecture

Everything lives in `main.py` — a single Flask app with one route (`POST /webhook`):

1. Telegram sends a JSON payload to `/webhook` on each message.
2. The handler extracts `chat_id` and `text` from `data['message']`.
3. A chain of `if/elif` blocks matches Spanish keywords in the lowercased message text and selects a hardcoded response string.
4. The response is sent back via `POST https://api.telegram.org/bot{TOKEN}/sendMessage`.

The bot logic is purely keyword-based — no ML, no session state, no database.

## Known Inconsistencies

- `.env.example` uses `BOT_TOKEN` but `main.py` reads `os.getenv("TELEGRAM_TOKEN")`. The correct variable name is `TELEGRAM_TOKEN`.
- `python-telegram-bot==13.15` is listed in `requirements.txt` but is never imported; the code uses raw `requests` calls to the Telegram HTTP API directly.

## Adding New Responses

Add a new `elif` block inside the `webhook()` function in `main.py`, before the final `else` clause, matching on keywords in `user_msg` (which is already `.lower()`-ed).
