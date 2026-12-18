# TimeTracker

[![tests](https://github.com/kacaben/TimeTracker/actions/workflows/tests.yml/badge.svg)](https://github.com/kacaben/TimeTracker/actions/workflows/tests.yml)

Personal start/stop time tracker for several clients. Python standard library only (no `pip install`), SQLite storage, single-page UI.

![TimeTracker: client picker and start/stop timer, entries for the selected day, and the client's monthly overview with worked, target and missing hours](docs/screenshot.png)

- One-click start/stop timer, manual entries, editing, per-day entry list with the day's total.
- Several clients, each with its own entries and daily hours. One timer: starting it for another client stops the running one.
- Monthly overview per client: worked vs. target hours, overtime, and hours needed per remaining workday.
- Daily-hours target with history: a change applies from a chosen date, past months stay as they were.
- Runs fully offline on your own PC; data stays in a local SQLite file.

Requires Python 3.10+ and a modern browser.

Open **http://localhost:8765** in a browser. The server listens on `127.0.0.1` only (this PC).

## Run manually

Double-click `start.bat` (it opens the browser once the server is ready), or:

```powershell
python server.py
```

Settings via environment variables: `TT_PORT` (default `8765`), `TT_DB` (default `timetracker.db` next to `server.py`), `TT_LOG` (default `timetracker.log` next to `server.py`).

`start.bat` is for Windows; on macOS/Linux run `python3 server.py` and open the URL.

## Start automatically with Windows

A Task Scheduler task runs `pythonw.exe server.py` (no console window) each time you sign in. It starts right away, unlike Startup-folder shortcuts, which Windows runs only after all other startup apps.

Create it once (PowerShell, no admin needed):

```powershell
$dir = "C:\path\to\TimeTracker"   # this project folder
$pyw = Join-Path (Split-Path (Get-Command python).Source) "pythonw.exe"
$user = "$env:USERDOMAIN\$env:USERNAME"
Register-ScheduledTask -TaskName "TimeTracker" `
  -Action (New-ScheduledTaskAction -Execute $pyw -Argument "server.py" -WorkingDirectory $dir) `
  -Trigger (New-ScheduledTaskTrigger -AtLogOn -User $user) `
  -Settings (New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit 0) `
  -Principal (New-ScheduledTaskPrincipal -UserId $user -LogonType Interactive)
```

- Start it now without signing out: `Start-ScheduledTask TimeTracker`.
- If you move the project folder or reinstall Python, delete the task and create it again.
- Only one copy can run: a second start (e.g. `start.bat` while the task's copy runs) exits and writes the reason to `timetracker.log`.

### Disable autostart

```powershell
Unregister-ScheduledTask -TaskName TimeTracker -Confirm:$false
```
### Stop the running server

It runs hidden, so end the process listening on the port:

```powershell
Stop-Process -Id (Get-NetTCPConnection -LocalPort 8765 -State Listen).OwningProcess -Force
```

The server does not restart by itself until the next login or a manual start. Stopping it does not stop a running timer: the timer is stored in the database and keeps counting from its start time.

## Tests

```powershell
python -m unittest discover -s tests -v
```

Standard library only. The daylight-saving test is skipped when the local time zone has no DST; CI runs it on Linux with `TZ=Europe/Prague`.

## Security

Meant for a single user on their own PC:

- Listens on `127.0.0.1` only, and answers only requests addressed to `localhost` (blocks DNS rebinding).
- Write requests must be JSON and may not come from a foreign `Origin`, so other websites cannot change your data.
- No login: any program or user on the same PC can reach the API. Do not expose the port to a network.
- Unexpected errors, including a failed start, are written to `timetracker.log` next to `server.py` (override with `TT_LOG`).

## Clients

- Pick the client at the top right. The entries, month overview and daily hours below are for that client. The browser remembers your choice.
- **New client** asks for a name and daily hours. Its daily hours apply to all dates until you set a change with *valid from*.
- **Start** starts the timer for the selected client. If the timer runs for another client, the button says **Switch here**: it stops that timer and starts this one at the same second.
- Time can't overlap between clients: you can't work for two at once, so double billing is impossible.
- **Edit** on an entry can move it to another client.
- **Archive** hides a finished client: its data stays, it appears in the *Archived* group of the list, and it can't get new time until you **Restore** it. Its existing entries can still be corrected or moved to another client.

## Data and backup

All data is in `timetracker.db` (SQLite) in this folder. Back up that file.

Databases from before clients existed are upgraded automatically on the first start: all entries and daily hours move to a client named *Client 1* (rename it in the app). A copy of the old file is saved first as `timetracker.before-clients.db`.

## Notes

- Dates are entered as `DD.MM.YYYY HH:MM` (calendar popup via flatpickr).
- Holidays count as workdays; weekend work counts as worked time but adds no target.
- Daily hours changes apply from the chosen date onward; earlier days keep their previous value.
- Date picker library: flatpickr 4.6.13 (MIT), stored in `vendor/flatpickr/` so the app works offline.
- Typed or edited times must be between the years 2000 and 2100 and an entry at most 7 days long (catches typos). A timer you forgot to stop is saved as it is, however long; fix its times with **Edit**.

## License

MIT, see [LICENSE](LICENSE). flatpickr is MIT-licensed by its authors, see [vendor/flatpickr/LICENSE](vendor/flatpickr/LICENSE).
