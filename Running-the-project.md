# Running the Project (Frontend)

This page covers **frontend** setup only. To run the full stack you also need the backend — follow the [backend setup guide](https://github.com/NIAEFEUP/tts-be/wiki/Running-the-project) once the frontend is running.

> **Before you start:** Make sure you have been added to the NIAEFEUP GitHub organisation. If you haven't, ask a coordinator.

---

## Prerequisites

| Tool | Why | Install guide |
|------|-----|---------------|
| **Git** | Clone the repository | [git-scm.com](https://git-scm.com/downloads) |
| **Node.js** | Run the dev server without Docker | [nodejs.org](https://nodejs.org/) |
| **Docker Desktop** | Run with Docker | [docker.com](https://www.docker.com/products/docker-desktop/) |

> **Windows users:** Docker Desktop requires WSL 2. When installing Docker Desktop it will prompt you to install it — follow those steps. Also make sure all your files use **LF line endings** (not CRLF). In VS Code: bottom-right corner → click `CRLF` → change to `LF`.

> **Linux users:** After installing Docker, follow the [post-install steps](https://docs.docker.com/engine/install/linux-postinstall/) so you can run `docker` without `sudo`.

---

## Step 1 — Clone the repository

```bash
git clone git@github.com:NIAEFEUP/tts-fe.git
cd tts-fe
```

> If you get a `Permission denied (publickey)` error, you need to [add an SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

---

## Step 2 — Set up the environment file

```bash
cp .env.example .env
```

Open `.env` and set:

```bash
VITE_APP_SEMESTER=1                              # 1 for first semester, 2 for second
VITE_APP_BACKEND_URL=https://tts-dev.niaefeup.pt/api
```

Then choose your auth mode:

**Option A — Non-federated auth (simpler, recommended to start)**

```bash
VITE_APP_FEDERATED_AUTH=0
```

**Option B — Federated auth (real Sigarra login)**

```bash
VITE_APP_FEDERATED_AUTH=1
```

For federated auth you also need certificates — see [Federated authentication in development](Federated-authentication-in-development-environment) and complete that guide before continuing.

---

## Step 3 — Run

### With Docker (recommended)

```bash
# First time only (or after dependency changes): build the Docker image
chmod +x build.sh dev.sh      # Linux/macOS only — makes the scripts executable
./build.sh dev

# Start the development server
./dev.sh
```

### Without Docker (bare metal)

```bash
npm install
npm run dev
```

The frontend is now running at **`http://localhost:3100`**.

> The frontend must be started **before** the backend. Once it is running, follow the [backend setup guide](https://github.com/NIAEFEUP/tts-be/wiki/Running-the-project) to start the backend. When both are up, open **`https://tts-dev.niaefeup.pt/planner`**.

---

## Stopping

Press `Ctrl+C` in the terminal where `./dev.sh` (or `npm run dev`) is running.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Permission denied` on `./build.sh` or `./dev.sh` | Run `chmod +x build.sh dev.sh` |
| `docker: command not found` | Make sure Docker Desktop is open and running |
| Frontend shows blank page / can't reach backend | Check `VITE_APP_BACKEND_URL` in `.env` and make sure the backend is running |
| Certificate warning in browser | Follow step 2 of the [federated auth guide](Federated-authentication-in-development-environment) to install the local CA certificate |
| CRLF line ending errors (Windows) | Open the file in VS Code → bottom-right → change `CRLF` to `LF` |
| `Permission denied (publickey)` on git clone | [Add your SSH key to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) |
