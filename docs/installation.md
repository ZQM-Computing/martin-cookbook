# Installation and runtime prerequisites

## Required local components

- Docker Engine and Compose/compatible container runtime.
- Martin 1.16.1 for the current smoke-test path (README also records 1.15.0 with different CLI/config behavior).
- PostgreSQL with PostGIS and a disposable test database.
- Python 3.11+ with `psycopg[binary]==3.2.9` for the test client.
- Bash for the smoke-test script.

The README's current test uses a pinned Martin 1.16.1 container and a local database. Review the workflow and test script for the exact image reference, ports, and required database schema before running. The smoke-test container uses host networking for database reachability but binds the Martin HTTP listener to `127.0.0.1:13000`; do not broaden this to `0.0.0.0`. Do not substitute 1.15.0: its `--postgres` behavior differs from 1.16.1, and 1.16.1 ignores the documented `srv` config key in favor of CLI flags.

## Python test client

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install 'psycopg[binary]==3.2.9'
```

Windows PowerShell:
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install 'psycopg[binary]==3.2.9'
```

## Disposable integration test

The documented test seeds a synthetic point into a disposable PostGIS database, starts the pinned Martin container, and checks catalog/TileJSON/tile endpoints on loopback. The host-network container binds the HTTP listener to `127.0.0.1:13000` only. Confirm the test database URL and listener port 13000 are disposable and unused. The script removes the Martin container/temp files; database teardown is separate. Never use a production database or expose the test listener.

**Status: pinned Martin 1.16.1 + psycopg smoke-test path documented; this audit did not run the service or database test.**
