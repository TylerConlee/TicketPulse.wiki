# Deployment

## Pre-Deployment Checklist

Before deploying TicketPulse, make sure you have the following ready:

- [ ] **Docker** and **Docker Compose** installed on the target host
- [ ] **Google OAuth credentials** (Client ID and Client Secret) from the [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
- [ ] **Authorized redirect URI** added in Google Cloud Console pointing to your production URL (e.g., `https://ticketpulse.example.com/auth/google/callback`)
- [ ] **Zendesk API credentials** (subdomain, agent email, API key) -- these can be configured after first launch via the setup wizard
- [ ] **Slack app** with Bot Token and App-Level Token (Socket Mode enabled) -- also configurable after first launch
- [ ] A **domain or hostname** for the application (TicketPulse binds to localhost by default and expects a reverse proxy for external access)
- [ ] A **reverse proxy** (nginx, Caddy, Traefik, etc.) configured for TLS termination if serving over HTTPS

## Step-by-Step Deployment

### 1. Prepare the host

Clone the repository or copy the deployment files to your server:

```bash
git clone https://github.com/TylerConlee/TicketPulse.git
cd TicketPulse
```

If you only need the deployment files (no source build), you just need `docker-compose.yml` and a `.env` file.

### 2. Create the environment file

Copy the example and fill in your values:

```bash
cp .env.example .env
```

At minimum, set the required variables:

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
SESSION_KEY=<generate with: openssl rand -base64 32>
BASE_URL=https://ticketpulse.example.com
```

Generate a strong session key:

```bash
openssl rand -base64 32
```

Paste the output as the `SESSION_KEY` value. See [[Configuration]] for the full list of environment variables.

### 3. Build or pull the image

**Option A: Pull the pre-built image from Docker Hub:**

```bash
docker pull tylerconlee/ticketpulse:latest
```

The CI pipeline automatically pushes `tylerconlee/ticketpulse:latest` to Docker Hub on every push to `main`.

**Option B: Build from source:**

```bash
docker compose build
```

Or directly:

```bash
docker build -t tylerconlee/ticketpulse:latest .
```

### 4. Start the application

```bash
docker compose up -d
```

This starts TicketPulse in the background with all the production-hardened settings from `docker-compose.yml`.

### 5. Verify the deployment

Check that the container is running and healthy:

```bash
docker compose ps
```

The `STATUS` column should show `Up` and eventually `(healthy)` after the health check passes (up to 40 seconds after start).

Test the health endpoint directly:

```bash
curl http://localhost:8080/healthz
```

Expected response:

```json
{"status":"ok"}
```

Check application logs for any startup errors:

```bash
docker compose logs -f ticketpulse
```

### 6. Complete the setup wizard

Open your browser and navigate to your `BASE_URL` (e.g., `https://ticketpulse.example.com`). You will be prompted to sign in with Google OAuth.

The **first user to sign in** is automatically granted the admin role. After login, the setup wizard at `/setup` walks you through configuring:

1. **Zendesk credentials** -- subdomain, agent email, API key (use "Test Connection" to verify)
2. **Slack credentials** -- Bot Token and App-Level Token (use "Test Connection" to verify)

Once both integrations are saved, TicketPulse automatically starts Slack Socket Mode, Zendesk polling, and the daily summary scheduler. No restart is required.

### 7. Create additional users

Navigate to **Admin > User Management** to add other users. Users must be pre-created by an admin before they can log in via Google OAuth.

## Docker

### Building the Image

```bash
docker build -t tylerconlee/ticketpulse:latest .
```

The Dockerfile uses a multi-stage build:

1. **Builder stage** (`golang:1.25`): Compiles a statically linked binary with `CGO_ENABLED=0` and stripped debug symbols (`-ldflags="-s -w"`).
2. **Runtime stage** (`alpine:3.22`): Minimal image with `ca-certificates` and `wget` for health checks. Runs as a non-root `appuser`. The `/data` directory is pre-created with correct ownership for the database volume.

### Running with Docker

```bash
docker run -p 8080:8080 \
  -e GOOGLE_CLIENT_ID=your-client-id \
  -e GOOGLE_CLIENT_SECRET=your-client-secret \
  -e SESSION_KEY=$(openssl rand -base64 32) \
  -e DB_FILEPATH=/data/ticketpulse.db \
  -e GO_ENV=production \
  -e BASE_URL=https://ticketpulse.example.com \
  -v ticketpulse-data:/data \
  tylerconlee/ticketpulse:latest
```

### Pre-built Image

The CI pipeline automatically pushes `tylerconlee/ticketpulse:latest` to Docker Hub on every push to `main`.

## Docker Compose

The included `docker-compose.yml` provides a production-ready configuration:

```yaml
services:
  ticketpulse:
    build: .
    image: tylerconlee/ticketpulse:latest
    ports:
      - "127.0.0.1:8080:8080"
    env_file:
      - .env
    environment:
      - DB_FILEPATH=/data/ticketpulse.db
      - GO_ENV=production
    volumes:
      - ticketpulse-data:/data
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 128M
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1",
             "--spider", "http://localhost:8080/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    read_only: true
    tmpfs:
      - /tmp
    security_opt:
      - no-new-privileges:true

volumes:
  ticketpulse-data:
```

To start:

```bash
docker compose up -d
```

### Security Features in docker-compose.yml

| Feature | Purpose |
|---------|---------|
| `127.0.0.1:8080:8080` | Binds only to localhost; use a reverse proxy for external access |
| `read_only: true` | Root filesystem is read-only; the app writes only to `/data` (volume) and `/tmp` (tmpfs) |
| `no-new-privileges` | Prevents privilege escalation inside the container |
| Resource limits | Caps CPU at 1 core, memory at 512MB |
| Health check | Verifies the `/healthz` endpoint every 30 seconds |

## Updating TicketPulse

To update to a new version:

### Using a pre-built image

```bash
docker compose pull
docker compose up -d
```

### Building from source

```bash
git pull origin main
docker compose build
docker compose up -d
```

After updating, check the logs for any migration messages -- database migrations run automatically on startup:

```bash
docker compose logs -f ticketpulse
```

If the update includes a schema migration, it will be applied before the application begins serving requests. Existing data is preserved.

**Important:** Never change `SESSION_KEY` during an update. If the session key changes, all encrypted configuration values (Zendesk API key, Slack tokens) become undecryptable and must be re-entered through the admin UI.

## Backup and Restore

### Backing up the database

The SQLite database is stored in the `ticketpulse-data` Docker volume at `/data/ticketpulse.db`. To create a backup:

```bash
# Stop the container to ensure a consistent backup
docker compose stop ticketpulse

# Copy the database from the volume
docker run --rm \
  -v ticketpulse-data:/data \
  -v $(pwd)/backups:/backups \
  alpine cp /data/ticketpulse.db /backups/ticketpulse-$(date +%Y%m%d-%H%M%S).db

# Restart the container
docker compose start ticketpulse
```

Alternatively, if you want a backup without stopping the container (SQLite WAL mode supports this, though stopping is safer):

```bash
docker compose exec ticketpulse cp /data/ticketpulse.db /tmp/ticketpulse-backup.db
docker compose cp ticketpulse:/tmp/ticketpulse-backup.db ./backups/
```

### Restoring from a backup

```bash
# Stop the container
docker compose stop ticketpulse

# Copy the backup into the volume
docker run --rm \
  -v ticketpulse-data:/data \
  -v $(pwd)/backups:/backups \
  alpine cp /backups/ticketpulse-YYYYMMDD-HHMMSS.db /data/ticketpulse.db

# Restart the container
docker compose start ticketpulse
```

### Scheduled backups

For automated backups, add a cron job on the host:

```bash
# Daily backup at 2:00 AM, keeping the last 30 days
0 2 * * * cd /path/to/TicketPulse && docker run --rm -v ticketpulse-data:/data -v /path/to/backups:/backups alpine cp /data/ticketpulse.db /backups/ticketpulse-$(date +\%Y\%m\%d).db && find /path/to/backups -name "ticketpulse-*.db" -mtime +30 -delete
```

## Production Considerations

### SESSION_KEY

**Required in production.** Generate a strong key:

```bash
openssl rand -base64 32
```

The key must be at least 32 bytes. If the session key changes, all existing sessions are invalidated and encrypted configuration values must be re-entered.

### BASE_URL

Set `BASE_URL` to your production domain (e.g., `https://ticketpulse.internal.company.com`). This is used for:
- Google OAuth redirect URI
- Cookie `Secure` flag (enabled when BASE_URL starts with `https://`)
- CSRF trusted origins

### TLS / Reverse Proxy

TicketPulse does not terminate TLS itself. In production, place it behind a reverse proxy (nginx, Caddy, Traefik, etc.) that handles HTTPS. When doing so:

1. Set `BASE_URL` to the HTTPS URL.
2. Set `TRUSTED_PROXY_CIDRS` to the CIDR range of your proxy so rate limiting uses the real client IP from `X-Forwarded-For`.

Example nginx configuration:

```nginx
server {
    listen 443 ssl;
    server_name ticketpulse.example.com;

    ssl_certificate     /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /events {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
    }
}
```

Note the special handling for `/events` (SSE endpoint) which requires disabling buffering.

### Database Volume

The SQLite database must be persisted across container restarts. Mount a Docker volume or host directory to the path specified in `DB_FILEPATH`. The `docker-compose.yml` uses a named volume `ticketpulse-data` mounted at `/data`.

### Health Checks

Two health endpoints are available:

| Endpoint | Checks | Use Case |
|----------|--------|----------|
| `GET /healthz` | Database connectivity | Container/load balancer liveness probe |
| `GET /readyz` | Database + Zendesk config + Slack config | Readiness probe; returns `not_ready` until all integrations are configured |

Both return JSON:

```json
{"status": "ok"}
```

or:

```json
{"status": "unhealthy"}
```

### Graceful Shutdown

On receiving SIGINT or SIGTERM, TicketPulse:
1. Cancels the application context (stops polling, scheduler, Socket Mode)
2. Gracefully shuts down the HTTP server with a 30-second timeout
3. Closes the database connection

### Logging in Production

For production deployments, structured JSON logs are recommended:

```env
GO_ENV=production
LOG_FORMAT=json
```

To write logs to a file in addition to stdout:

```env
LOG_FILE=/tmp/ticketpulse.log
```

When running in Docker, logs are also available via `docker compose logs`. The `/tmp` directory is mounted as a `tmpfs` volume, so log files written there do not persist across restarts. For persistent log files, mount an additional volume or rely on `docker compose logs` and your container runtime's log driver.
