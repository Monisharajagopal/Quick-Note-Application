# Quick Notes

A one-page note app: type a note, press Save, and it appears at the top of the list without reloading the page. Notes are stored in a SQLite database, so they are still there after the server restarts. Built for people who just want somewhere fast to jot things down.

![Screenshot](screenshot.png)

## Built with
Python, Flask, SQLite, HTML, CSS, JavaScript (fetch)

## Run it on your computer
Requirements: Python 3.10 or newer.

Windows (PowerShell):
```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```
macOS / Linux:
```
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```
Open http://127.0.0.1:5000

If port 5000 is busy (common on macOS), start with another port, e.g. `PORT=5001 .venv/bin/python app.py` (PowerShell: `$env:PORT=5001; .venv\Scripts\python app.py`) and open that address instead.

The database file `notes.db` is created automatically next to `app.py` on first start.

## API
| Method | Path | What it does |
|---|---|---|
| GET | `/notes` | All notes as a JSON list, newest first |
| POST | `/notes` | Save a note: `{"text": "..."}` |

POST replies:

| Situation | Status |
|---|---|
| Saved (returns the new note with `id`, `text`, `created_at`) | 201 |
| Body is not a JSON object | 400 |
| Text missing, not a string, empty or only spaces | 400 `{"error": "Write something before saving."}` |
| Text longer than 1000 characters | 400 |

Text is trimmed before it is checked and saved. Timestamps come from SQLite's `CURRENT_TIMESTAMP`, which is **UTC**; the page shows them as stored, with a "UTC" label.

## How it works
1. Clicking **Save** runs a `submit` handler in `app.js`. `event.preventDefault()` stops the normal form submit, so the page never reloads.
2. `fetch("/notes", { method: "POST" })` sends the text as JSON to Flask.
3. Flask checks the text on the **server** (not just in the browser). If it is empty it answers 400 and the page shows the error message.
4. Otherwise it runs `INSERT ... VALUES (?)` (a placeholder, so user text can't change the SQL), reads the new row back and answers 201.
5. `app.js` clears the box, then calls `GET /notes` and rebuilds the list with `textContent` (so notes can't inject HTML). The list is ordered by `id DESC`, newest first.
6. Because notes live in a file (`notes.db`), `GET /notes` still returns everything after a restart.

## How I tested it
Start the server, then in another terminal run `python check_notes.py`; restart the server and run `python check_notes.py --after-restart`.

```
PASS  GET /notes answers 200 with a JSON list
PASS  POST /notes with empty text is refused with 400
PASS  POST /notes with only spaces is refused with 400
PASS  POST /notes with no text field is refused with 400
PASS  POST /notes with a number instead of text is refused with 400
PASS  POST /notes with a body that is not JSON is refused with 400
PASS  POST /notes with text is accepted (200 or 201)
PASS  POST /notes replies 201 with the saved note (api_contract.md)
PASS  both new notes are in GET /notes
PASS  newest first: the second note comes before the first
PASS  every note has id, text and created_at
7 passed, 0 failed

(after restarting the server)
PASS  GET /notes answers 200 with a list
PASS  the note saved before the restart is still there
2 passed, 0 failed
```
I also checked in a real browser that an empty Save shows the server's error message and that a note containing `<b>` is displayed as text, not rendered as HTML.

## Project structure
```
app.py            Flask server and API routes
check_notes.py    Test script for the running server
requirements.txt  Python dependency (Flask)
static/           index.html, app.js, style.css
docs/             request_flow.png (request flow diagram)
```

## What I learned
- Validation must happen on the server; the browser can be bypassed (e.g. with curl).
- Parameterised queries (`?`) keep user text out of the SQL.
- A SQLite file next to `app.py` (built from `__file__`) persists across restarts and doesn't depend on where the server is started.
- `fetch()` doesn't reject on 400/500, so the response status has to be checked.

## Credits
Starter project, API contract and checker script by VirtualWorks (internship practice material). No other images or code used.
