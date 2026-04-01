# Logging

## Overview

TicketPulse uses Go's `log/slog` structured logging with an area-based debug logging system that allows fine-grained control over verbose output.

## Log Format

Set the `LOG_FORMAT` environment variable:

| Value | Output |
|-------|--------|
| `json` | Structured JSON log entries |
| (anything else / empty) | Plain text (default) |

## Log File

Set `LOG_FILE` to a file path to enable dual output:

- Logs are written to **both stdout and the file** simultaneously using `io.MultiWriter`
- The file is opened in **append mode** (`O_CREATE|O_WRONLY|O_APPEND`)
- Log rotation is not handled by TicketPulse -- use an external tool like `logrotate`
- If the file cannot be opened, logging falls back to stdout only

## Debug Areas

TicketPulse uses an area-based system for debug logging. Each area can be independently enabled or disabled.

### Configuration

Set `DEBUG_AREAS` in the environment (or `.env` file):

```env
# Enable specific areas (comma-separated)
DEBUG_AREAS=zendesk,sla,polling

# Enable all areas
DEBUG_AREAS=all

# Disable all debug logging (default)
DEBUG_AREAS=
```

### Available Areas

| Area | Constant | Covers |
|------|----------|--------|
| `zendesk` | `AreaZendesk` | Zendesk API calls, search results, comment fetching, user/org lookups |
| `sla` | `AreaSLA` | SLA condition matching, metric evaluation, threshold checks |
| `cache` | `AreaCache` | SLA alert cache operations (create, lookup, clear, dedup) |
| `slack` | `AreaSlack` | Slack message sending, channel operations |
| `scheduler` | `AreaScheduler` | Daily summary scheduling, time matching |
| `polling` | `AreaPolling` | Polling loop, ticket processing decisions, skip reasons |
| `tags` | `AreaTags` | Tag index building, tag matching against tickets |
| `db` | `AreaDB` | Database operations (alert log creation) |

### How It Works

1. On startup, `DEBUG_AREAS` is read from the environment
2. If set to `all`, every area is enabled
3. If set to specific areas (comma-separated), only those areas are enabled
4. Unknown area names produce a warning log with the list of valid areas
5. Debug messages are emitted via `logging.Debug(area, format, args...)` which only outputs if the specified area is enabled
6. Debug output uses `slog.Debug` with an `area` attribute

### Runtime Control

Areas can be toggled at runtime via the `logging` package API (not exposed through the web UI):

```go
logging.Enable(logging.AreaSLA)
logging.Disable(logging.AreaZendesk)
logging.EnableAll()
logging.DisableAll()
```

### Example Output

With `LOG_FORMAT=json` and `DEBUG_AREAS=sla`:

```json
{"time":"2024-01-15T09:00:01.234Z","level":"DEBUG","msg":"SlaConditionMatches: evaluating metric=\"first_reply_time\" stage=\"active\" breach_at=2024-01-15T11:00:00Z","area":"sla"}
{"time":"2024-01-15T09:00:01.235Z","level":"DEBUG","msg":"SlaConditionMatches: MATCHED - less than 2 hours remaining (1h59m58s)","area":"sla"}
```

With plain text:

```
time=2024-01-15T09:00:01.234Z level=DEBUG msg="SlaConditionMatches: evaluating metric=\"first_reply_time\" stage=\"active\" breach_at=2024-01-15T11:00:00Z" area=sla
```

## Standard Log Output

In addition to debug logging, TicketPulse uses standard `log.Printf` and `slog.Info`/`slog.Warn`/`slog.Error` for operational messages:

- **Info:** Server start, service initialization, polling results, configuration status
- **Warn:** Missing SESSION_KEY, short session key, non-HTTPS BASE_URL
- **Error:** Service initialization failures, API errors, database errors
- **Fatal:** Missing required env vars, database open failures, key derivation failures
