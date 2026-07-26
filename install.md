# Installing SynapseLearn

Two install paths are supported. Pick the one that matches your platform and
how comfortable you are with the command line.

| Path | Platforms | Prereqs |
|---|---|---|
| [Docker Compose](#docker-compose-recommended) | Linux, macOS, Windows (WSL2) | Docker Engine 24+, Docker Compose v2 |
| [Windows installer](#windows-installer) | Windows 10/11 (64-bit) | ~2 GB free disk, internet on first launch |

---

## Docker Compose (recommended)

### 1. Prerequisites

- **Docker Engine 24+** with the Compose v2 plugin (`docker compose version`
  should print a version number — not `docker-compose` v1).
- **Git** (to clone this repo).
- **Ollama** runs inside the container, so you do **not** need to install
  it on the host. The compose stack will pull the model on first run.

### 2. Clone & configure

```bash
git clone https://github.com/miyasajid19/SynapseLearn.git
cd SynapseLearn

cp .env.example .env
```

Open `.env` in your editor and fill in at minimum:

- `JWT_SECRET_KEY` — any long random string.
- `MASTER_ADMIN_PASSWORD` / `MASTER_ADMIN_EMAIL` — used the first time the
  backend boots to seed the admin account.
- `OPT_SERVER_EMAIL` + `OPT_SERVER_APP_PASSWORD` — Gmail App Password or any
  SMTP creds, used to send OTP emails.
- `OLLAMA_API_KEY` — leave blank unless your Ollama deployment requires it.

The `POSTGRES_URI`, `REDIS_HOST`, and `OLLAMA_BASE_URL` defaults already point
at the bundled services (`pgvector`, `redis`, `ollama` container names), so
leave them alone unless you are pointing at an external deployment.

### 3. Boot the stack

```bash
docker compose up -d
```

The first boot is slow — Docker pulls the `synapselearn-backend`,
`pgvector/pgvector:pg16`, `redis:7`, and `ollama/ollama` images, and Ollama
then downloads the embedding model on first request.

### 4. Verify

```bash
curl http://localhost:8000/health
```

You should see a JSON `{"status": "ok", ...}` payload. The backend listens on
port `8000`; the database on `5442` (mapped from the container's `5432` so it
won't collide with a local Postgres); Redis on `6379`; Ollama on `11434`.

### 5. Tear down

```bash
docker compose down       # stop, keep volumes
docker compose down -v    # stop AND wipe all data (Postgres, Redis, Ollama)
```

### Troubleshooting

- **Backend healthcheck stays red for >2 min** — Ollama is probably still
  pulling the embedding model. Check `docker compose logs ollama` and wait.
- **`pg_isready` / `redis-cli ping` failing** — almost always a port clash
  with a host-local Postgres / Redis. Edit the `ports:` mappings in
  `docker-compose.yml` and re-up.
- **OTP emails not arriving** — `OPT_SERVER_MAIL_USE_SSL` must be `true` for
  Gmail; double-check the App Password (16 chars, no spaces).

---

## Windows installer

### 1. Download

Grab the latest `SynapseLearn Setup 1.0.0.exe` either from the
[Releases](../../releases) page on GitHub or from this repo's `releases/`
folder (if your distro puts it there).

### 2. Run the installer

Double-click the `.exe`. Windows SmartScreen will warn you the first time —
click **More info → Run anyway**. The installer:

1. Installs the SynapseLearn app to `%LOCALAPPDATA%\Programs\SynapseLearn`.
2. Adds a desktop + Start Menu shortcut.
3. Registers the `synapselearn://` URL protocol for deep links from the
   landing page.

### 3. First launch

The app starts headless on Windows: no Docker required. On the first launch
it will:

1. Pull the embedding model from Ollama's registry (~600 MB).
2. Open a browser window pointing at the local SynapseLearn UI.

Subsequent launches skip the model download.

### 4. Uninstall

Settings → Apps → Installed apps → **SynapseLearn** → Uninstall. The
uninstaller removes app files but keeps your user data under
`%APPDATA%\SynapseLearn` so a reinstall picks up where you left off.

### Troubleshooting

- **Installer blocked by SmartScreen** — click *More info → Run anyway*;
  the binary is unsigned while we ramp up distribution.
- **App starts then immediately exits** — open `%APPDATA%\SynapseLearn\logs`
  and send the most recent `app-*.log` to the issue tracker.
- **Want to wipe all local data** — delete `%APPDATA%\SynapseLearn` and the
  `%LOCALAPPDATA%\Programs\SynapseLearn` folder, then reinstall.

---

## Updating

- **Docker:** `docker compose pull && docker compose up -d`.
- **Windows:** the app checks for updates on launch; you can also re-run the
  installer — it does an in-place upgrade.

## Where to get help

File an issue on the GitHub repo, including:

- OS + version (`winver` on Windows, `uname -a` elsewhere).
- For Docker: the output of `docker compose ps` and `docker compose logs
  backend | tail -200`.
- For Windows: the latest `app-*.log` from `%APPDATA%\SynapseLearn\logs`.