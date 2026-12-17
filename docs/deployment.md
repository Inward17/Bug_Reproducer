# Deployment

The production setup is two images and one Compose file at the repository root:

- `Dockerfile` builds the API (Python 3.11, uvicorn on port 8000).
- `autorepro/sandbox/Dockerfile` builds the sandbox image the API starts for every attempt.
- `docker-compose.prod.yml` runs the API with the host's Docker socket mounted, so it can start sandbox containers, and a health check on `/health`.

## Docker Compose

```bash
git clone https://github.com/Inward17/Bug_Reproducer.git
cd Bug_Reproducer

cp .env.production.template .env.production   # then fill in your provider and API_KEY
mkdir -p data
echo "HOST_DATA_DIR=$(pwd)/data" >> .env

docker build -t autorepro-sandbox:latest ./autorepro/sandbox
docker compose -f docker-compose.prod.yml up -d --build
```

The app is then on port 8000.

### Why `HOST_DATA_DIR` is required

The API asks the **host's** Docker daemon for sandbox containers, so the folders it bind-mounts into them must be host paths, not paths inside the API container. `HOST_DATA_DIR` is the absolute host path of `./data`, read from a `.env` file next to the Compose file. Compose refuses to start without it. If it's wrong, the API detects that the sandbox can't see the script and fails the job with a message naming `HOST_DATA_DIR`, instead of running blind.

### Everyday commands

```bash
docker compose -f docker-compose.prod.yml logs -f        # follow logs
docker compose -f docker-compose.prod.yml restart
docker compose -f docker-compose.prod.yml down
git pull && docker compose -f docker-compose.prod.yml up -d --build   # update
```

## One-command EC2 setup

`setup.sh` provisions a fresh **Ubuntu 24.04** instance (`t3.medium` or larger; open TCP 22 and 8000 in the security group):

```bash
ssh -i your-key.pem ubuntu@<public-hostname>
curl -O https://raw.githubusercontent.com/Inward17/Bug_Reproducer/main/setup.sh
bash setup.sh
```

It installs Docker and the Compose plugin, clones the repository, creates `.env.production` from the template and asks you to fill it in, writes `HOST_DATA_DIR`, builds both images and starts the stack. It prints the public URL when it finishes. Docker commands in the script run through `sudo`; log out and back in afterwards to use Docker without it.

## Production checklist

AutoRepro runs code written by an LLM and fetches URLs chosen by its callers. Before anyone else can reach it:

| Setting | Why |
|---|---|
| `API_KEY=<long random value>` | Otherwise anyone who finds port 8000 can spend your LLM budget, start containers and read every job |
| `ALLOW_PRIVATE_TARGETS=false` | Stops the inspect step and the sandbox being pointed at services inside your network |
| `CORS_ORIGINS` | Leave empty unless you host a separate frontend; then list only its origin |
| TLS in front (a reverse proxy) | The app speaks plain HTTP |
| IMDSv2 on EC2 | Defence in depth for instance credentials; metadata addresses are already refused |
| A dedicated host | The API holds the Docker socket, which is root-equivalent on that host |

Replacing the Docker socket mount with a socket proxy limited to container create, start, wait and remove is the next hardening step; see [the roadmap](analysis/03-upgrade-roadmap.md).
