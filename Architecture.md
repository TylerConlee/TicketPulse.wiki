# Architecture

## System Overview

TicketPulse is a single-binary Go application that bridges Zendesk and Slack. It runs an HTTP server for the web UI, a Zendesk polling loop for ticket monitoring, a Slack Socket Mode connection for interactive events, and a scheduler for daily summaries and maintenance tasks.

```mermaid
graph TB
    subgraph TicketPulse[TicketPulse Application]
        HTTP[HTTP Server :8080]
        Poller[Polling Service<br/>every 5 min]
        Scheduler[Scheduler Service<br/>1 min + 6 hr tickers]
        SocketMode[Slack Socket Mode]
        SSE[SSE Server]
        ConfigCache[Config Cache<br/>5 min TTL]
    end

    subgraph External[External Services]
        Zendesk[Zendesk API]
        SlackAPI[Slack Web API]
        Google[Google OAuth]
    end

    subgraph Storage[Storage]
        SQLite[(SQLite Database)]
    end

    HTTP --> SQLite
    HTTP --> ConfigCache
    HTTP --> Google
    Poller --> Zendesk
    Poller --> SlackAPI
    Poller --> SQLite
    Scheduler --> Zendesk
    Scheduler --> SlackAPI
    Scheduler --> SQLite
    SocketMode --> SlackAPI
    SocketMode --> Zendesk
    ConfigCache --> SQLite
    SSE --> HTTP
```

## Package Layout

```
main.go                   Application entry point, HTTP routing, startup orchestration
├── handlers/             HTTP handlers, authentication, middleware
│   ├── auth.go           Google OAuth login/callback, session management
│   ├── middleware.go      Auth middleware, admin middleware
│   ├── dashboard.go       Dashboard page with chart data
│   ├── profile.go         User profile and summary settings
│   ├── alerts.go          Alert rule CRUD, history, tags JSON
│   ├── admin.go           User management, tag management
│   ├── configuration.go   Admin configuration page
│   ├── setup.go           First-run setup wizard
│   └── handlers.go        AppHandler struct, shared helpers
├── services/
│   ├── zendesk.go         Zendesk client, SLA matching, ticket processing
│   ├── slack.go           Slack client, Block Kit messages, Socket Mode, acknowledge
│   ├── polling.go         Polling service (5-minute loop)
│   ├── scheduler.go       Daily summary scheduler, tag cache refresh
│   ├── summary.go         Zendesk search, daily summary generation
│   ├── daily_alert_log.go Daily alert digest builder
│   ├── dashboard.go       Dashboard statistics queries
│   ├── config_cache.go    In-memory TTL cache for configuration
│   ├── ticket_context.go  Ticket enrichment with requester/org data
│   ├── comment_fetcher.go Rate-limited comment fetching
│   └── clock.go           Clock interface for testable time
├── models/               Data models and database access
│   ├── users.go           User, Role, TagAlert CRUD
│   ├── alerts.go          SLA cache, alert logs, skipped alerts, acknowledgments
│   ├── configuration.go   Key-value configuration store
│   └── crypto.go          AES-GCM encryption for sensitive config values
├── db/
│   ├── database.go        Database interface, SQLite init, Goose migrations
│   └── migrations/        SQL migration files (001-006)
├── middlewares/
│   ├── security.go        CSP headers with per-request nonce
│   ├── ratelimit.go       Per-IP token bucket rate limiter
│   ├── setup.go           Redirect to /setup if not configured
│   ├── notification.go    Global notification context injection
│   └── sse.go             Server-Sent Events hub
├── logging/
│   └── logging.go         Area-based debug logging system
├── templates/             HTML templates (Go html/template + Tailwind CSS)
└── static/                CSS, JavaScript, images
```

## Startup Sequence

The application starts in `main()` and follows this sequence:

1. **Load environment** -- `godotenv.Load()` reads `.env`; falls back to requiring `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` from the environment.
2. **Initialize database** -- Opens SQLite at `DB_FILEPATH`, runs Goose migrations, sets the package-level database reference.
3. **Initialize logging** -- Sets up slog with the configured format (`LOG_FORMAT`), optional file output (`LOG_FILE`), and debug areas (`DEBUG_AREAS`).
4. **Initialize auth** -- Configures session store, CSRF key (derived via HKDF from `SESSION_KEY`), Google OAuth config, and AES encryption for sensitive config values.
5. **Create config cache** -- In-memory cache with 5-minute TTL over the database configuration table.
6. **Start config watchers** -- Two goroutines poll every 30 seconds (or react to config change notifications) waiting for Zendesk and Slack credentials to be configured.
7. **Start HTTP server** -- Gorilla Mux router on `:8080` with 15-second read/write timeouts.
8. **Initialize services** -- Once both Zendesk and Slack configs are present:
   - `SlackService` connects and loads channel list
   - `ZendeskClient` is created and attached to the Slack service
   - `DashboardService` and `SchedulerService` are created
   - Slack Socket Mode starts in a goroutine
   - `PollingService` starts polling every 5 minutes
   - `SchedulerService` starts its ticker loops
9. **Graceful shutdown** -- On SIGINT/SIGTERM: cancel context, shutdown HTTP server (30-second timeout), close database.

## Background Goroutines

| Goroutine | Interval | Purpose |
|-----------|----------|---------|
| Zendesk config watcher | 30s / on-demand | Waits for Zendesk credentials to be configured |
| Slack config watcher | 30s / on-demand | Waits for Slack tokens to be configured |
| Polling service | 5 minutes | Fetches SLA + updated tickets, processes alerts |
| Scheduler (summary) | 1 minute | Checks if any user needs a daily summary or alert log |
| Scheduler (maintenance) | 6 hours | Refreshes tag cache, cleans up old alert data |
| Slack Socket Mode | Continuous | Listens for interactive events (acknowledge buttons) |
| SSE server | Continuous | Broadcasts real-time status updates to connected browsers |

## Request Flow

```mermaid
sequenceDiagram
    participant Browser
    participant Router
    participant AuthMiddleware
    participant CSRFMiddleware
    participant SetupMiddleware
    participant Handler
    participant Database

    Browser->>Router: HTTP Request
    Router->>AuthMiddleware: Check session
    AuthMiddleware->>CSRFMiddleware: Validate CSRF token
    CSRFMiddleware->>SetupMiddleware: Check setup_complete
    SetupMiddleware->>Handler: Route to handler
    Handler->>Database: Query/Update
    Database-->>Handler: Result
    Handler-->>Browser: HTML/JSON Response
```
