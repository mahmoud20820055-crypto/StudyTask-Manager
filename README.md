# StudyTask Manager

A small web application that helps university students keep track of their
coursework: assignments, lab reports and exams. Each task has a title, a
course, a priority and an optional due date, and can be marked as done.

The project ships as a single Docker image that contains a JSON REST API and a
simple web UI. Data is stored in SQLite inside a Docker volume, so tasks
survive container restarts.

## Production URL

The application is deployed on a remote Ubuntu 24.04 cloud server (GitHub
Codespaces) and runs inside Docker:

**<https://glowing-space-memory-5vqp669rwv7wfvpx-8000.app.github.dev>**

| Endpoint     | URL |
|--------------|-----|
| Web UI       | <https://glowing-space-memory-5vqp669rwv7wfvpx-8000.app.github.dev/> |
| Health check | <https://glowing-space-memory-5vqp669rwv7wfvpx-8000.app.github.dev/health> |
| API stats    | <https://glowing-space-memory-5vqp669rwv7wfvpx-8000.app.github.dev/api/stats> |

> **Note:** the first time you open the link in a browser, GitHub shows a
> short notice page for forwarded ports. Click **Continue** to reach the app.
> The server stops automatically after a period of inactivity; if the link does
> not respond, it has to be started again from
> [github.com/codespaces](https://github.com/codespaces). The container uses
> `--restart unless-stopped`, so the app comes back up on its own.

See [Deploying to a VPS](#deploying-to-a-vps) for the full steps.

## Tech stack

| Layer      | Technology                         |
|------------|------------------------------------|
| Language   | Python 3.12                        |
| Framework  | Flask 3                            |
| Server     | Gunicorn                           |
| Database   | SQLite (stored in a Docker volume) |
| Front end  | HTML, CSS, vanilla JavaScript      |
| Container  | Docker (multi-stage build), Docker Compose |
| CI         | GitHub Actions                     |

## Project structure

```
StudyTask-Manager/
├── src/                    # application source code
│   ├── app.py              # Flask app: API routes + database access
│   ├── wsgi.py             # gunicorn entry point
│   ├── templates/          # HTML page
│   └── static/             # CSS and JavaScript
├── tests/                  # pytest test suite
├── docs/
│   ├── screenshots/        # assignment screenshots
│   └── notes.md            # short technical notes
├── .github/workflows/      # CI pipeline
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── .dockerignore
├── .gitignore
└── README.md
```

## Requirements

Only [Docker](https://docs.docker.com/get-docker/) is required. You do not
need Python installed on your machine.

## Build and run with Docker

```bash
# 1. Clone the repository
git clone https://github.com/mahmoud20820055-crypto/StudyTask-Manager.git
cd StudyTask-Manager

# 2. Build the image
docker build -t studytask-manager .

# 3. Run the container
docker run -d --name studytask-manager -p 8000:8000 -v studytask-data:/data studytask-manager
```

Open <http://localhost:8000> in your browser.

### Using Docker Compose

```bash
docker compose up -d --build
```

### Using Make

```bash
make build   # build the image
make run     # start the container
make logs    # follow the logs
make test    # run the test suite inside a container
make stop    # stop and remove the container
```

## Stop and clean up

```bash
# Stop and remove the container
docker stop studytask-manager
docker rm studytask-manager

# Optional: remove the image and the stored data
docker rmi studytask-manager
docker volume rm studytask-data
```

With Compose: `docker compose down` (add `-v` to delete the data volume too).

## Deploying to a VPS

These steps deploy the project on any Linux server (VPS) using the same Docker
workflow as on a local machine. They were used to deploy the
[production instance](#production-url).

### 1. Connect to the server

Open a terminal on the server: SSH (`ssh user@<server-ip>`), the provider's
web terminal, or for GitHub Codespaces:

```bash
gh codespace ssh -c <codespace-name>
```

### 2. Install Git and Docker (if not installed)

Check first:

```bash
git --version
docker --version
docker compose version
```

If something is missing on Ubuntu/Debian:

```bash
sudo apt update && sudo apt install -y git
curl -fsSL https://get.docker.com | sudo sh     # official Docker install script
sudo systemctl enable --now docker
sudo usermod -aG docker $USER                   # optional: run docker without sudo (log out and in again)
```

### 3. Clone the repository

```bash
mkdir -p ~/vps && cd ~/vps
git clone https://github.com/mahmoud20820055-crypto/StudyTask-Manager.git
cd StudyTask-Manager
```

### 4. Build and run the container

```bash
docker build -t studytask-manager .
docker run -d --name studytask-manager --restart unless-stopped \
  -p 8000:8000 -v studytask-data:/data studytask-manager
```

`--restart unless-stopped` starts the container again automatically after a
server reboot. Alternatively: `docker compose up -d --build`.

### 5. Verify the deployment

```bash
docker ps                                  # STATUS should show (healthy)
docker logs studytask-manager              # gunicorn is listening on 0.0.0.0:8000
curl http://localhost:8000/health          # {"service":"studytask-manager","status":"ok"}
```

### 6. Expose the port to the internet

- **Regular VPS:** allow TCP port `8000` in the provider's firewall / security
  group (and `sudo ufw allow 8000/tcp` if UFW is enabled), then open
  `http://<server-ip>:8000`.
- **GitHub Codespaces:** forward port 8000 and make it public:

  ```bash
  gh codespace ports forward 8000:8000 -c <codespace-name>    # registers the port
  gh codespace ports visibility 8000:public -c <codespace-name>
  ```

  The app is then available at `https://<codespace-name>-8000.app.github.dev`.

### Updating the deployment

```bash
cd ~/vps/StudyTask-Manager
git pull
docker build -t studytask-manager .
docker rm -f studytask-manager
docker run -d --name studytask-manager --restart unless-stopped \
  -p 8000:8000 -v studytask-data:/data studytask-manager
```

The tasks are kept because they live in the `studytask-data` volume.

Deployment screenshots are in
[`docs/screenshots/vps/`](docs/screenshots/vps/), and the problems I faced are
described in [`docs/notes.md`](docs/notes.md#deploying-to-a-vps-assignment-3).

## Configuration

| Variable        | Default          | Description                                   |
|-----------------|------------------|-----------------------------------------------|
| `PORT`          | `8000`           | Port the app listens on inside the container  |
| `DATABASE_PATH` | `/data/tasks.db` | Location of the SQLite database file          |
| `HOST_PORT`     | `8000`           | Host port used by `docker-compose.yml`        |

Example: run the app on host port 9000.

```bash
docker run -d --name studytask-manager -p 9000:8000 studytask-manager
```

## How to test it

**Web UI:** open <http://localhost:8000>, add a task, tick it as done, delete it.

**Health check:**

```bash
curl http://localhost:8000/health
# {"service":"studytask-manager","status":"ok"}
```

**API:**

```bash
# Create a task
curl -X POST http://localhost:8000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "OS Lab report", "course": "OS Lab", "priority": "high", "due_date": "2026-12-01"}'

# List tasks
curl http://localhost:8000/api/tasks

# Mark task 1 as done
curl -X PATCH http://localhost:8000/api/tasks/1 \
  -H "Content-Type: application/json" -d '{"done": true}'

# Statistics
curl http://localhost:8000/api/stats
```

### API reference

| Method | Endpoint              | Description                                      |
|--------|-----------------------|--------------------------------------------------|
| GET    | `/health`             | Service health status                            |
| GET    | `/api/tasks`          | List tasks (`?status=done` or `?status=pending`) |
| POST   | `/api/tasks`          | Create a task                                    |
| PATCH  | `/api/tasks/<id>`     | Update a task                                    |
| DELETE | `/api/tasks/<id>`     | Delete a task                                    |
| GET    | `/api/stats`          | Total / done / pending counters                  |

**Automated tests:** `make test`

## Troubleshooting

**`pip install` fails during the build with "Network is unreachable".**
This can happen on WSL2 when containers on the default bridge network have no
internet access. Build with the host network instead:

```bash
docker build --network=host -t studytask-manager .
# or: make build NET=--network=host
```

**Port 8000 is already in use.** Map another host port, for example
`-p 9000:8000`, and open <http://localhost:9000>.

More details are in [`docs/notes.md`](docs/notes.md).

## Screenshots

Screenshots of the build, the running container and the application are in
[`docs/screenshots/`](docs/screenshots/). Screenshots of the production
deployment (Assignment #3) are in
[`docs/screenshots/vps/`](docs/screenshots/vps/).

## Author

Mahmoud Basel Al-Juaidi (120230589) - OS Lab, Assignments #2 and #3.

This project was built from scratch for the assignment; it is not based on an
existing open-source project.
