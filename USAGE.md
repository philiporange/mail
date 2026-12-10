# Mail usage reference

Mail is a small Python library for sending email through AWS SES (Simple Email Service). It validates recipient addresses, applies a rate limit stored in an embedded Redis database, renders HTML templates, and can issue and verify six-digit confirmation codes.

## Installation

Run from the repository root. The package lives in `src/mail` and uses relative imports, so import it as `src.mail` from the repository root.

```
pip install -r requirements.txt
```

`requirements.txt` pins: boto3, chevron, premailer, python-dotenv, redislite, validate-email, loguru.

The code also needs valid AWS credentials available to boto3 (for example the standard AWS environment variables or a credentials file), and the sender address must be usable in the configured SES region.

## Quick start

Create a `.env` file in the directory you run from:

```
SES_SENDER=sender@example.com
SES_REGION=us-east-1
```

```python
from src.mail.mail import Mail, MailException

mail = Mail()
try:
    response = mail.send("recipient@example.com", "Hello", msg="Plain text body")
except MailException as exc:
    print("not sent:", exc)
```

`send` returns the dict returned by the SES `send_email` call.

## Configuration

Settings are read in `src/mail/config.py`. `.env` is loaded with python-dotenv from the working directory tree, then the process environment is read.

| Name | Source | Default | Meaning |
|---|---|---|---|
| `SES_SENDER` | environment | none, required | From address used for every message. |
| `SES_REGION` | environment | none, required | AWS region of the SES client. |
| `KV_PATH` | `Config` | `kv.db` | File of the embedded Redis (redislite) database, relative to the working directory. |
| `CHARSET` | `Config` | `UTF-8` | Charset for subject and body. |
| `MAX_EMAILS` | `Config` | `2000` | Defined but not used anywhere. |
| `TEMPLATES_DIR` | `Config` | `src/mail/templates` | Directory of `.html` templates. |
| `LIMITS` | `Config` | `[(3600, 20), (86400, 100)]` | Rate limit windows as `(seconds, max messages)`: 20 per hour and 100 per day. |
| `LOG_PATH` | `Config` | `mail.log` | Log file. |
| `LOG_ROTATION` | `Config` | `1 week` | loguru rotation. |
| `LOG_RETENTION` | `Config` | `7 days` | loguru retention. |
| `LOG_LEVEL` | `Config` | `DEBUG` | Minimum log level written to the file. |

Only `SES_SENDER` and `SES_REGION` come from the environment. If either is missing, importing the package raises `ValueError`. The other values are edited in `config.py`.

## API reference

### `MailException`

Raised for every error the library detects itself (invalid address, rate limit, missing content, missing template).

### `Mail`

```python
Mail(redis_conn: Optional[Redis] = kv, source_addr: str = SES_SENDER, limits: list = LIMITS)
```

- `redis_conn`: Redis-compatible connection used for rate limiting and confirmation codes. Defaults to the shared redislite database at `KV_PATH`.
- `source_addr`: From address.
- `limits`: list of `(window_seconds, max_messages)` tuples.

Creating a `Mail` creates a boto3 SES client in `SES_REGION`.

#### `send(to, subject, msg=None, html=None) -> dict`

Sends one message to one recipient.

1. Raises `MailException("Invalid email address")` if `to` fails validation.
2. Raises `MailException("Rate limit exceeded")` if any configured window is over its limit.
3. If `html` is given it is sent as the HTML body and `msg` is ignored; otherwise `msg` is sent as the text body. If neither is given, raises `MailException("No message content")`.

The rate limit is counted before the content check, so a call that fails with "No message content" still consumes one unit.

```python
mail.send("recipient@example.com", "Report", html="<h1>Done</h1>")
```

#### `send_template(template, to, subject, data) -> dict`

Builds the named template (see Templates), renders it with `data` using Mustache (via chevron), and sends it as HTML.

```python
mail.send_template("confirmation", "recipient@example.com", "Welcome",
                   {"summary": "Preview text", "name": "Ada", "confirmation_code": "123456"})
```

#### `build_template(name) -> str`

Returns the combined, CSS-inlined HTML for template `name`. The result is cached per `Mail` instance. Raises `MailException("Template doesn't exist")` if `<TEMPLATES_DIR>/<name>.html` is missing.

#### `send_confirmation_code(to) -> str`

Generates a random six-digit numeric code, stores it in Redis under `confirmation:<to>` for 3600 seconds, sends it with the `confirmation` template and subject "Email Confirmation", and returns the code. The template data contains `summary` and `confirmation_code` only.

#### `verify_confirmation_code(email, code) -> bool`

Returns `True` and deletes the stored code if `code` matches the unexpired code for `email`; otherwise returns `False`.

```python
code = mail.send_confirmation_code("recipient@example.com")
assert mail.verify_confirmation_code("recipient@example.com", code)
assert not mail.verify_confirmation_code("recipient@example.com", code)  # single use
```

### `RateLimiter`

```python
RateLimiter(redis_conn, limits: List[Tuple[int, int]], user_id: str = "global")
```

Fixed counters kept in Redis under the key `rl:<user_id>:<window_seconds>`.

- `check_and_consume() -> bool`: increments every window counter, sets each key to expire after its window, and returns `False` if any counter now exceeds its limit, otherwise `True`. Counters are incremented even when the call returns `False`.
- `get_remaining() -> List[int]`: remaining allowance for each window, in the order of `limits`, never below 0.

`Mail` always builds its limiter with the default `user_id` of `"global"`, so the limit is shared by all recipients and callers using the same Redis database.

## Templates

Templates are HTML files in the templates directory. `build_template(name)` renders `base.html` with the body of `<name>.html` inserted as `main`, then inlines CSS using premailer, leaving `{{ }}` placeholders intact for the later render.

- `base.html` placeholders: `{{ title }}` (page title, rendered empty at build time), `{{{ summary }}}` (hidden preview text) and `{{{ main }}}`.
- `confirmation.html` placeholders: `{{{ name }}}` and `{{{ confirmation_code }}}`.

To add a template, put `mytemplate.html` (just the inner content rows, as in `confirmation.html`) in the templates directory and call `send_template("mytemplate", ...)` with a `summary` key and any placeholders you used.

## Examples

Custom limits and a separate database:

```python
from redislite import Redis
from src.mail.mail import Mail

mail = Mail(redis_conn=Redis("/path/to/other.db"), limits=[(60, 5)])
```

Checking the remaining allowance:

```python
mail.rate_limiter.get_remaining()   # one number per configured window
```

## Logging

On import, `src/mail/logging.py` adds a loguru file sink at `LOG_PATH` with the configured rotation, retention and level. `send` logs "Sending email to <address>" at info level.

## Troubleshooting

- `ValueError: SOURCE_EMAIL and SES_REGION must be set in the environment` on import: set `SES_SENDER` and `SES_REGION`. The message names `SOURCE_EMAIL`, but the variable actually read is `SES_SENDER`.
- `MailException: Invalid email address`: the recipient failed address validation.
- `MailException: Rate limit exceeded`: a window in `limits` is used up; wait for its window to expire or use larger limits.
- `MailException: No message content`: pass `msg` or `html`.
- `MailException: Template doesn't exist`: the template file is not in the templates directory.

## Known issues

- The confirmation email greets "Hi {{{ name }}}", but `send_confirmation_code` passes no `name`, so the greeting renders as "Hi ,".
- `check_and_consume` keeps incrementing counters for rejected attempts, so repeated rejected sends keep the window counters high.
- The limiter's expiry is reset on every call, so a continuous stream of attempts can keep a counter from ever expiring.
- The rate limit is global across all callers because `Mail` never sets a `user_id`.
- `MAX_EMAILS` is defined but never used.
- The `ValueError` text names `SOURCE_EMAIL` instead of `SES_SENDER`.
