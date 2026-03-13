# Running the Project

This page walks you through getting the full TTS stack (frontend + backend) running on your machine. Follow every step in order.

> **Before you start:** Make sure you have been added to the NIAEFEUP GitHub organisation. If you haven't, ask a coordinator.

---

## Prerequisites

You need to install these tools before anything else:

| Tool | Why | Install guide |
|------|-----|---------------|
| **Git** | Clone the repositories | [git-scm.com](https://git-scm.com/downloads) |
| **Docker Desktop** | Run the project in containers | [docker.com](https://www.docker.com/products/docker-desktop/) |

> **Windows users:** Docker Desktop requires WSL 2. When installing Docker Desktop it will prompt you to install it — follow those steps. Also make sure all your files use **LF line endings** (not CRLF). In VS Code: bottom-right corner → click `CRLF` → change to `LF`.

> **Linux users:** After installing Docker, follow the [post-install steps](https://docs.docker.com/engine/install/linux-postinstall/) so you can run `docker` without `sudo`.

---

## Step 1 — Add the TTS domain to your hosts file

The backend uses HTTPS with a local domain (`tts-dev.niaefeup.pt`). You need to tell your machine that this domain points to your own computer.

### Linux / macOS

Open a terminal and run:

```bash
sudo nano /etc/hosts
```

Add this line at the bottom:

```
127.0.0.1 tts-dev.niaefeup.pt
```

Save with `Ctrl+O`, then exit with `Ctrl+X`.

### Windows

1. Open **File Explorer** and navigate to `C:\Windows\System32\drivers\etc`
2. Right-click the `hosts` file → **Open with** → **Notepad** (run as administrator)
3. Add this line at the bottom:
   ```
   127.0.0.1 tts-dev.niaefeup.pt
   ```
4. Save the file.

### Verify it works

```bash
ping tts-dev.niaefeup.pt
# Should show replies from 127.0.0.1
```

---

## Step 2 — Clone the repositories

Clone both the frontend and backend into the same parent folder so they share the Docker network:

```bash
git clone git@github.com:NIAEFEUP/tts-fe.git
git clone git@github.com:NIAEFEUP/tts-be.git
```

> If you get a `Permission denied (publickey)` error, you need to [add an SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

---

## Step 3 — Set up the frontend

```bash
cd tts-fe
cp .env.example .env
```

Open `.env` and set these two variables:

```bash
VITE_APP_SEMESTER=1                              # 1 for first semester, 2 for second
VITE_APP_BACKEND_URL=https://tts-dev.niaefeup.pt/api
```

Leave everything else as-is for now.

Then choose your auth mode:

**Option A — Non-federated auth (simpler, recommended to start)**

```bash
VITE_APP_FEDERATED_AUTH=0
```

**Option B — Federated auth (real Sigarra login)**

```bash
VITE_APP_FEDERATED_AUTH=1
```

For federated auth you also need certificates — see [Federated authentication in development](https://github.com/NIAEFEUP/tts-fe/wiki/Federated-authentication-in-development-environment) and complete that guide before continuing.

---

## Step 4 — Set up the backend

```bash
cd ../tts-be/django
cp .env.example .env.dev
```

Open `django/.env.dev` and fill in:

```bash
SIGARRA_USERNAME=20XXXXXXX    # your UP number (digits only, no "up" prefix)
SIGARRA_PASSWORD=your_password
```

If you chose **non-federated auth** (Option A), also set:

```bash
FEDERATED_AUTH=0
```

If you chose **federated auth** (Option B), set:

```bash
FEDERATED_AUTH=1
OIDC_RP_CLIENT_ID=     # ask a coordinator or project manager
OIDC_RP_CLIENT_SECRET= # ask a coordinator or project manager
```

---

## Step 5 — Add the database

The backend needs a pre-populated SQLite database to have real course and schedule data.

1. Download `database.db` from the [NIAEFEUP Google Drive](https://drive.google.com/drive/folders/17vEa8E6kUp3EiIO7f4zYzcua2g-zZKeP) (NIAEFEUP members only).
   - If you're a UPorto student without Drive access, you can generate it yourself using [uporto-schedule-scrapper](https://github.com/NIAEFEUP/uporto-schedule-scrapper).
2. Place the file at: `tts-be/django/tts_be/database.db`

---

## Step 6 — Build and run

> **Important:** The frontend must be started **before** the backend.

### Start the frontend

```bash
cd tts-fe

# First time only (or after dependency changes): build the Docker image
chmod +x build.sh dev.sh      # Linux/macOS only — makes the scripts executable
./build.sh dev

# Start the development server
./dev.sh
```

The frontend is now running at `http://localhost:3100`.

### Start the backend

Open a **new terminal** and run:

```bash
cd tts-be
docker compose build
docker compose up
```

Once both are running, open your browser at **`https://tts-dev.niaefeup.pt/planner`**.

> You may see a browser security warning about the certificate. This is expected in development. Follow step 2 of the [Federated authentication guide](https://github.com/NIAEFEUP/tts-fe/wiki/Federated-authentication-in-development-environment) to install the local CA certificate and remove the warning permanently.

---

## Step 7 — (Optional) Populate exchange mock data

If you're working on the **Feup Exchange** milestone you'll want mock marketplace data:

```bash
cd tts-be/django
# Replace 202300001 with your UP number to make yourself the exchange admin
./scripts/marketplace/mock_data.sh 202300001
```

> **Warning:** This script wipes the `marketplace_exchange` and `direct_exchange` tables. Only run it on a dev database.

To switch to a different logged-in user (useful for testing exchanges between accounts):

```bash
./scripts/marketplace/change_login.sh 202405731
```

---

## Stopping the project

```bash
# Frontend — press Ctrl+C in the tts-fe terminal

# Backend
docker compose down
```

---

## Running without Docker (bare metal)

If you prefer not to use Docker for the frontend:

```bash
cd tts-fe
npm install
npm run dev
```

The app will be available at `http://localhost:3100`.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Permission denied` on `./build.sh` or `./dev.sh` | Run `chmod +x build.sh dev.sh` |
| `docker: command not found` | Make sure Docker Desktop is open and running |
| Frontend shows blank page / can't reach backend | Check `VITE_APP_BACKEND_URL` in `.env` |
| Backend can't find `database.db` | File must be at `django/tts_be/database.db` |
| Certificate warning in browser | Follow step 2 of the [federated auth guide](https://github.com/NIAEFEUP/tts-fe/wiki/Federated-authentication-in-development-environment) |
| CRLF line ending errors (Windows) | Open the file in VS Code → bottom-right → change `CRLF` to `LF` |
| `Permission denied (publickey)` on git clone | [Add your SSH key to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) |
