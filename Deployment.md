# Deployment

## Docker

### Building the Image

```bash
docker build -t tylerconlee/ticketpulse:latest .
```

The Dockerfile uses a multi-stage build:

1. **Builder stage** (`golang:1.25`): Compiles a statically linked binary with `CGO_ENABLED=0` and stripped debug symbols (`-ldflags="-s -w"`).
2. **Runtime stage** (`alpine:3.22`): Minimal image with `ca-certificates` and `wget` for health checks. Runs as a non-root `appuser`.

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
