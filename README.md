# SaviraNous

> A local-first AI learning companion — vector memory over your notes, an
> Ollama-backed chat agent, and a desktop UI that runs on your own machine.

This repository is the **distribution bundle**: a small set of files that gets
you from a fresh machine to a running **SaviraNous** installation with either
a Docker stack or the bundled Windows installer.

If you are looking for the source code (backend FastAPI service + Electron
frontend + build tooling), see the development repository.

---

## Choose your install path

| Path | You want... | Go to |
|---|---|---|
| 🐳 **Docker Compose** | A reproducible, cross-platform stack on Linux / macOS / Windows-WSL2. | [install.md → Docker section](install.md#docker-compose-recommended) |
| 🪟 **Windows installer** | A click-through desktop app on Windows, no Docker required. | [install.md → Windows section](install.md#windows-installer) |

### Quick start — Docker

```bash
cp .env.example .env        # then edit secrets / API keys
docker compose up -d
```

The backend will be reachable on `http://localhost:8000` once the healthcheck
passes. First-time Ollama boots are slow because the embedding model is pulled
on demand — see [install.md](install.md) for the rest.

### Quick start — Windows

Download the latest SaviraNous Windows installer from the
[Releases](../../releases) page and run it. The installer bundles everything
except the model weights, which are pulled on first launch.

---

## What's in this repo

```
.
├── README.md            ← you are here
├── LICENSE              ← MIT
├── install.md           ← detailed install / troubleshooting guide
├── docker-compose.yml   ← the Docker Compose stack
├── .env.example         ← copy to `.env` and fill in secrets
└── releases/            ← optional local distribution of the Windows installer
```

The `releases/` folder can be used to distribute the installer from this
repository. For public distribution, we recommend uploading the installer to
GitHub Releases instead and ignoring local release binaries (for example, by
adding `releases/` to `.gitignore`).

---

## License

MIT © SaviraNous Contributors.
