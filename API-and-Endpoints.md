# API and Endpoints

## Overview

All routes are defined in `main.go` using Gorilla Mux. Routes are organized into three groups: public, protected (requires authentication), and admin (requires admin role).

## Public Endpoints

These endpoints do not require authentication.

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/healthz` | `healthHandler` | Liveness probe. Pings the database and returns JSON `{"status": "ok"}` or `{"status": "unhealthy"}` with 503. |
| GET | `/readyz` | `readyHandler` | Readiness probe. Checks database, Zendesk config, and Slack config. Returns `{"status": "ready"}` or `{"status": "not_ready"}` with 503. |
| GET | `/login` | `serveLoginPage` | Serves the login page with Google sign-in button. |
| GET | `/auth/google/login` | `GoogleLoginHandler` | Initiates Google OAuth flow. Rate limited (1 req/s, burst 10). |
| GET | `/auth/google/callback` | `GoogleCallbackHandler` | Handles Google OAuth callback. Rate limited. |
| GET | `/unauthorized` | `serveUnauthorizedPage` | Shown when an unregistered user tries to log in. |
| GET | `/static/*` | File server | Static assets (CSS, JS, images). Directory listing is disabled. |

## Protected Endpoints

These endpoints require an authenticated session. They are additionally protected by CSRF validation and the setup middleware (redirects to `/setup` if setup is incomplete).

### Dashboard

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/dashboard` | `DashboardHandler` | Main dashboard with 14-day alert statistics and charts. |

### Profile

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/profile` | `ProfileHandler` | View profile and settings. |
| POST | `/profile` | `ProfileHandler` | Update profile (routes by form action). |
| POST | `/profile/update-summary-settings` | `ProfileHandler` | Update daily summary enabled/time. |
| POST | `/profile/update-work-day-settings` | `ProfileHandler` | Update work day start/end, timezone, work days. |
| POST | `/profile/update-summary-filters` | `ProfileHandler` | Update tag and ticket filter modes. |
| POST | `/profile/update-profile` | `ProfileHandler` | Update Slack user ID. |
| GET | `/profile/summary/now` | `OnDemandSummaryHandler` | Trigger immediate daily summary. Returns JSON `{"message": "..."}`. |

### Alerts

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/alerts` | `AlertsPageHandler` | View and manage tag alert rules. |
| POST | `/alerts/add` | `AlertsAddHandler` | Create a new tag alert rule. |
| POST | `/alerts/update/{id}` | `AlertsUpdateHandler` | Update an existing tag alert rule. |
| POST | `/alerts/delete/{id}` | `AlertsDeleteHandler` | Delete a tag alert rule. |
| POST | `/alerts/bulk-delete` | `AlertsBulkDeleteHandler` | Delete multiple tag alert rules. |
| GET | `/alerts/tags` | `AlertsTagsJSONHandler` | Returns cached Zendesk tags as JSON array. Used by autocomplete. |
| GET | `/alerts/history` | `AlertsHistoryHandler` | Paginated alert history with statistics. Query param: `page`. |

### Setup

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/setup` | `SetupHandler` | Multi-step setup wizard (Zendesk, then Slack). |
| POST | `/setup` | `SetupHandler` | Submit setup wizard step. |
| POST | `/setup/test-zendesk` | `TestZendeskHandler` | Test Zendesk credentials. Returns JSON with success/failure. |
| POST | `/setup/test-slack` | `TestSlackHandler` | Test Slack tokens. Returns JSON with success/failure. |

### Other

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| ANY | `/events` | `SSEServer` | Server-Sent Events endpoint for real-time updates. |
| POST | `/logout` | `LogoutHandler` | Invalidates session and redirects to `/login`. POST-only for CSRF safety. |

## Admin Endpoints

These endpoints require the `admin` role in addition to authentication.

### User Management

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/admin/users` | `UserManagementHandler` | List all users. |
| GET | `/admin/users/new` | `NewUserHandler` | New user form. |
| POST | `/admin/users/new` | `NewUserHandler` | Create a new user. |
| GET | `/admin/users/edit/{id}` | `EditUserHandler` | Edit user form. |
| POST | `/admin/users/edit/{id}` | `EditUserHandler` | Update a user. |
| POST | `/admin/users/delete/{id}` | `DeleteUserHandler` | Delete a user. |

### Tag Management

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/admin/tags` | `TagManagementHandler` | List all tag alert rules across all users. |
| POST | `/admin/tag/delete/{id}` | `DeleteTagAlertHandler` | Delete a tag alert rule (any user). |

### Configuration

| Method | Path | Handler | Description |
|--------|------|---------|-------------|
| GET | `/admin/configuration` | `ConfigurationHandler` | View application configuration. Sensitive values are masked. |
| POST | `/admin/configuration` | `ConfigurationHandler` | Update configuration. Invalidates config cache and notifies background services. |

## Middleware Stack

### Global (all routes)

1. `SecurityHeadersMiddleware` -- CSP, X-Frame-Options, etc.

### Protected Routes

1. `AuthMiddleware` -- Session validation
2. `csrf.Protect` -- CSRF token validation
3. `SetupMiddleware` -- Redirect to `/setup` if not complete
4. `NotificationMiddleware` -- Inject global notifications into context

### Admin Routes

1. All protected middleware (above)
2. `AdminMiddlewareWithDB` -- Verify admin role

### Auth Rate Limiting

`/auth/google/login` and `/auth/google/callback` are wrapped with a per-IP rate limiter (1 req/s, burst 10).

## Response Formats

- **HTML pages:** Most endpoints render HTML templates.
- **JSON endpoints:** `/healthz`, `/readyz`, `/alerts/tags`, `/profile/summary/now`, `/setup/test-zendesk`, `/setup/test-slack`.
- **SSE:** `/events` streams Server-Sent Events.
- **Redirects:** Form submissions typically redirect via 303 See Other.
