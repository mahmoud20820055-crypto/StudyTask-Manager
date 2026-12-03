# Technical notes

## Environment

- Windows 11 with WSL2 (Ubuntu), Docker Engine 29 installed inside WSL
- Docker Compose v2 and Buildx plugins

## The biggest Docker problem I faced

**Problem:** `docker build` failed at the `pip install` step. The base image
`python:3.12-slim` was pulled without any issue, but inside the build
container every request to PyPI ended with:

```
Failed to establish a new connection: [Errno 101] Network is unreachable
ERROR: No matching distribution found for Flask==3.0.3
```

**Cause:** the problem was not in the Dockerfile. My WSL2 distribution had no
internet access in the default NAT mode, so I switched WSL to
`networkingMode=mirrored` in `.wslconfig`. After that the WSL host itself
could reach the internet (this is why the image pull worked, since the pull is
done by the Docker daemon on the host), but containers attached to Docker's
default bridge network still had no route to the outside.

**Solution:** build using the host network stack, so the build container uses
the same network as WSL:

```bash
docker build --network=host -t studytask-manager .
# or
make build NET=--network=host
```

After this the build finished in a few seconds. I added the `NET` variable to
the Makefile and a troubleshooting section to the README so that anyone with
the same setup can solve it quickly.

**What I learned from it:** an image pull and a `RUN` step use different
network paths. The pull is done by the daemon, while `RUN` executes inside a
container on the bridge network, so one can work while the other fails.

A second, smaller issue: the SQLite file must be writable by the non-root user
that runs the app. I solved it by creating `/data` and giving ownership to
`appuser` in the Dockerfile *before* declaring the volume, so the named volume
inherits the correct ownership.

## The most important Git/GitHub lesson

Small commits with a clear prefix (`feat:`, `docker:`, `docs:`, `fix:`) make
the history readable as a story of the project. When the Docker build broke,
it was easy to see that the Dockerfile commit was not the cause, because each
commit contained only one kind of change. I also learned to prepare
`.gitignore` before the first commit, so local files such as the database and
`__pycache__` never enter the history, and to use a feature branch with a
Pull Request instead of pushing everything directly to `main`.

## Deploying to a VPS (Assignment #3)

**Final setup:** Ubuntu 24.04.5 LTS cloud server (GitHub Codespaces, 2-core),
Git 2.56, Docker 29.9, Docker Compose v5.6. The app runs in the same Docker
image as locally and is public at
<https://glowing-space-memory-5vqp669rwv7wfvpx-8000.app.github.dev>.

### Challenge 1: the recommended provider was unavailable

**Problem:** I started with Claw Cloud (`run.claw.cloud`), the recommended
provider. The console did not load at all and `claw.cloud` answered with
`503 Service Unavailable`, so I could not create a server there.

**What I tried:** Azure for Students, which gives a real VM with free credit
and no credit card. Its academic verification sends a code to the university
e-mail address, which I did not have access to at that moment, so I could not
finish the sign-up.

**Solution:** I used GitHub Codespaces, which runs on my existing GitHub
account. It gives a remote Ubuntu server with Git and Docker already
installed. The deployment steps (connect, verify Git/Docker, clone, build,
run, verify) are exactly the same as on a normal VPS, and the README explains
the extra firewall step needed on a classic VPS.

### Challenge 2: the browser terminal did not work

**Problem:** the browser-based editor of the codespace opened, but the
terminal stayed blank and the file list stayed empty, even after trusting the
folder and reloading the page. The desktop VS Code connection also stayed on
"Connecting to codespace...".

**Solution:** I connected over SSH from my own PowerShell with the GitHub CLI:

```bash
gh auth refresh -h github.com -s codespace   # give the CLI the codespace permission
gh codespace ssh -c glowing-space-memory-5vqp669rwv7wfvpx
```

This gave a normal Linux shell on the server, and every deployment command
and screenshot was done from there.

**What I learned:** the GitHub CLI needs an extra OAuth scope (`codespace`)
for these commands. The first attempt failed with
`HTTP 403 ... needs the "codespace" scope`, and the error message itself
showed the command to fix it.

### Challenge 3: making the app reachable from the internet

**Problem:** the container was `healthy` and `curl localhost:8000/health`
worked on the server, but the public URL returned `404`. Changing the port to
public failed with:

```
error getting tunnel port: ... 404 Not Found
```

**Cause:** in Codespaces a port is only registered on the public tunnel after
a client forwards it. Normally the VS Code editor does this automatically when
it sees a listening port, but my editor connection never finished, so port
8000 was never registered.

**Solution:** forward the port once with the CLI, then change its visibility:

```bash
gh codespace ports forward 8000:18000 -c glowing-space-memory-5vqp669rwv7wfvpx
gh codespace ports visibility 8000:public -c glowing-space-memory-5vqp669rwv7wfvpx
```

After that `https://glowing-space-memory-5vqp669rwv7wfvpx-8000.app.github.dev/health`
returned `{"service":"studytask-manager","status":"ok"}` from outside the
server. On a classic VPS the equivalent step is opening TCP port 8000 in the
provider's firewall.

### Small things that made the deployment easier

- The Dockerfile from Assignment #2 worked on the server without any change.
  The `--network=host` workaround was not needed, because that problem was
  specific to my WSL2 setup.
- `--restart unless-stopped` brings the container back after the server
  restarts, so the app does not need to be started by hand.
- The named volume `studytask-data` keeps the tasks when the container is
  rebuilt or replaced.
- The `/health` endpoint and the Docker `HEALTHCHECK` made it easy to confirm
  the deployment both inside the server and through the public URL.
