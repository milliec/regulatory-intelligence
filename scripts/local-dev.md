# Run the app on your own computer

This runs the app in **stand-in mode**: the agents return fixed test answers, no AI model is called and
nothing costs money. All data is mock and the fund is fictional.

## Prerequisites

- **Git**, to download the code.
- **uv**, a tool that installs Python and the app's packages: <https://docs.astral.sh/uv/>
- **make**, which runs the short commands below (already on macOS and Linux).

## Setup (once)

From the project's top folder:

```bash
make install              # creates .venv (Python 3.12) and installs everything
cp .env.example .env      # your local settings file; git ignores it
```

Keep `AGENTS_MODE=stand_in` in `.env`. No API key is needed. For a private sign-in cookie, set
`SESSION_SECRET` in `.env` to any long random value.

## Start the app

```bash
make run
```

For a clean demo with no earlier reviews in it, point the app at a new, empty database file:

```bash
AGENTS_MODE=stand_in DATABASE_PATH=data/showcase.db make run
```

Stop the app with `Ctrl+C`.

## Expected local address

- App: <http://localhost:8000>
- Health check: <http://localhost:8000/health> answers `{"status": "ok"}`

Sign in as the **Compliance specialist** to run a review, or as the **General Partner** to read the
published calendar. Neither needs a password.

## Hosted copy

<https://compliance-calendar-demo.onrender.com> (stand-in mode; the first load may take about a minute).
