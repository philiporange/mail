# mail

A Python library for sending email via AWS SES with address validation, embedded Redis rate limiting, Mustache HTML templating, confirmation codes, and file logging.

## Features

- AWS SES email delivery (`boto3`)
- Recipient email validation (`validate-email`)
- Fixed-window rate limiting backed by embedded Redis (`redislite`)
- Mustache HTML templates (`chevron`) with automatic CSS inlining (`premailer`)
- Single-use 6-digit email confirmation codes with 1-hour expiry
- Rotating file logging (`loguru`)

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Configure AWS credentials for `boto3` (standard AWS environment variables or credentials file) with SES access.
3. Create a `.env` file in the repository root with the required SES settings:
   ```env
   SES_SENDER=sender@example.com
   SES_REGION=us-east-1
   ```

## Quick Start

Run from the repository root:

```python
from src.mail.mail import Mail

mail = Mail()

# Plain text email
mail.send("recipient@example.com", "Subject", msg="Hello")

# HTML email
mail.send("recipient@example.com", "Subject", html="<h1>Hello</h1>")

# Confirmation code flow
code = mail.send_confirmation_code("recipient@example.com")
is_valid = mail.verify_confirmation_code("recipient@example.com", code)
```

For full configuration options, API details, templating, and troubleshooting, see [USAGE.md](USAGE.md).

## Project Structure

- `src/mail/mail.py` — `Mail` class and `MailException` for sending messages, rendering templates, and managing confirmation codes
- `src/mail/ratelimiter.py` — `RateLimiter` class backed by Redis
- `src/mail/config.py` — Environment loading (`SES_SENDER`, `SES_REGION`) and `Config` defaults
- `src/mail/db.py` — Shared `redislite.Redis` instance (`kv`)
- `src/mail/logging.py` — `loguru` file sink configuration
- `src/mail/templates/` — `base.html` layout and `confirmation.html` template
- `tests/` — Unit tests (`test_mail.py`, `test_ratelimiter.py`)
