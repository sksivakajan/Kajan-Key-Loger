# Kajan Key Loger

Kajan Key Loger is a Flask dashboard for viewing simulated keystroke log data in a controlled cybersecurity learning environment.

## Features

- Live dashboard with styled terminal log view
- Statistics cards:
  - total keystrokes
  - characters per minute
  - special characters
  - log size
- Manual refresh and auto-refresh
- Clear logs action
- Consent disclaimer gate before dashboard access
- Custom `404` and `500` pages
- Startup terminal summary when `app.py` runs

## Project Files

```text
keylogger/
|-- app.py
|-- keylog.txt
|-- keylogger.log
|-- requirements.txt
|-- setup-dashboard.bat
|-- static/
|   `-- styles.css
|-- templates/
|   |-- base.html
|   |-- dashboard.html
|   |-- disclaimer.html
|   |-- 404.html
|   `-- 500.html
|-- README.md
`-- LICENSE
```

## Requirements

- Python 3.10+
- Windows terminal for `.bat` script usage

## Quick Start (Windows)

1. Open terminal in the `keylogger` folder.
2. Run:

```bat
setup-dashboard.bat
```

3. Open:

`http://127.0.0.1:5000/`

The script creates `.venv`, installs Flask, and starts `app.py`.

## Manual Setup

1. Open terminal in `keylogger`.
2. Create virtual environment:

```bat
python -m venv .venv
```

3. Activate:

```bat
.venv\Scripts\activate
```

4. Install dependencies:

```bat
python -m pip install --upgrade pip
pip install flask==2.3.3
```

5. Run:

```bat
python app.py
```

6. Open:

`http://127.0.0.1:5000/`

## First Run Flow

1. Visit `/`.
2. If not authenticated, app opens `/disclaimer`.
3. Accept the disclaimer checkbox.
4. App redirects to the dashboard.
5. Dashboard fetches log data from `/logs`.

## Routes

- `GET /` dashboard page (requires disclaimer acceptance)
- `GET /disclaimer` disclaimer page
- `POST /disclaimer` sets authenticated session
- `GET /logs` returns logs as JSON
- `POST /clear-logs` clears and resets log file

## Configuration

- Default port is set in `app.py`:
  - `APP_PORT = 5000`
- Log file path:
  - `LOG_FILE = os.path.join(BASE_DIR, "keylog.txt")`

## UI Editing

- Shared layout: `templates/base.html`
- Dashboard page: `templates/dashboard.html`
- Disclaimer page: `templates/disclaimer.html`
- Error pages: `templates/404.html`, `templates/500.html`
- Styling: `static/styles.css`

## Troubleshooting

- `python is not recognized`
  - Install Python and add it to PATH.
- `ModuleNotFoundError: flask`
  - Activate `.venv` and run `pip install flask==2.3.3`.
- Raw Jinja text appears (`{% ... %}`, `{{ ... }}`)
  - Do not open HTML files with `file:///`.
  - Run Flask and use `http://127.0.0.1:5000/`.
- Port 5000 is busy
  - Stop the conflicting process or change `APP_PORT`.
- CSS changes not visible
  - Hard refresh browser (`Ctrl + F5`).

## Security and Legal

- Use only in authorized, controlled, and legal environments.
- Do not use for unauthorized surveillance or credential theft.
- Follow privacy and data-protection laws.

## Scope Note

- `key-logger.py` is intentionally excluded from setup and usage instructions in this README.
- Documented workflow is dashboard-only:
  - `app.py`
  - `setup-dashboard.bat`

## License

MIT License. See [LICENSE](LICENSE).
