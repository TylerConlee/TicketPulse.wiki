# Authentication and Security

## Google OAuth

TicketPulse uses Google OAuth 2.0 for user authentication. There is no username/password login.

### OAuth Flow

```mermaid
sequenceDiagram
    participant Browser
    participant TicketPulse
    participant Google

    Browser->>TicketPulse: GET /login
    TicketPulse-->>Browser: Login page with "Sign in with Google"
    Browser->>TicketPulse: GET /auth/google/login
    TicketPulse->>TicketPulse: Generate random state, set oauthstate cookie
    TicketPulse-->>Browser: Redirect to Google
    Browser->>Google: Authorize
    Google-->>Browser: Redirect to /auth/google/callback
    Browser->>TicketPulse: GET /auth/google/callback?code=...&state=...
    TicketPulse->>TicketPulse: Validate state against cookie
    TicketPulse->>Google: Exchange code for token
    TicketPulse->>Google: Fetch user info (email, name)
    TicketPulse->>TicketPulse: Look up or create user
    TicketPulse->>TicketPulse: Create session
    TicketPulse-->>Browser: Redirect to /dashboard
```

### OAuth Scopes

- `https://www.googleapis.com/auth/userinfo.email`
- `https://www.googleapis.com/auth/userinfo.profile`

### First User Bootstrap

The first person to sign in when the database has zero users is automatically created as an **admin**. All subsequent users must be pre-created by an admin before they can log in. Unregistered users are redirected to `/unauthorized`.

## Session Management

Sessions are managed using `gorilla/sessions` with a cookie store:

| Setting | Value |
|---------|-------|
| Cookie Name | `session-name` |
| Max Age | 7 days (`86400 * 7` seconds) |
| HttpOnly | `true` |
| Secure | `true` when `BASE_URL` starts with `https://` |
| SameSite | Lax |
| Path | `/` |

Session values stored:
- `user_id` -- Database user ID
- `user_email` -- User's email address
- `role` -- User's role as a string (`admin` or `agent`)

### Session Fixation Prevention

When a user logs in, any existing session is explicitly invalidated (MaxAge set to -1) before creating a new one.

## CSRF Protection

CSRF protection is provided by `gorilla/csrf` on all protected routes:

- A 32-byte CSRF key is derived from the `SESSION_KEY` using HKDF with a distinct info string (`ticketpulse-csrf-key`).
- CSRF tokens are injected into every form via the `CSRFField` template variable.
- The `Secure` flag follows the HTTPS status of `BASE_URL`.
- `SameSite` is set to Lax.
- Trusted origins are extracted from `BASE_URL`.
- Logout is a POST-only endpoint to prevent logout CSRF.

### OAuth State Validation

The Google OAuth flow uses a separate CSRF mechanism: a random state parameter is generated, stored in an `oauthstate` cookie, and validated against the `state` query parameter on callback.

## Authorization

### Auth Middleware

All protected routes pass through `AuthMiddleware`, which:
1. Loads the session from the cookie store
2. Checks that `user_id` exists and is non-zero
3. If not authenticated, redirects to `/login`
4. Stores the user ID in the request context

### Admin Middleware

Admin routes (`/admin/*`) additionally pass through `AdminMiddlewareWithDB`, which:
1. Loads the user from the database by their session user ID
2. Checks that the user's role is `admin`
3. Returns HTTP 403 Forbidden if the user is not an admin

### Roles

| Role | Permissions |
|------|-------------|
| `admin` | Full access: all user-facing pages plus admin pages (user management, tag management, configuration) |
| `agent` | Standard access: dashboard, profile, alerts, and alert history |

## Security Headers

The `SecurityHeadersMiddleware` is applied to all routes and sets the following headers on every response:

| Header | Value |
|--------|-------|
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |
| `Content-Security-Policy` | See below |

### Content Security Policy

A strict CSP is set with a per-request nonce for inline scripts:

```
default-src 'self';
script-src 'self' 'nonce-{random}' https://cdn.tailwindcss.com https://cdn.jsdelivr.net;
style-src 'self' 'unsafe-inline';
img-src 'self' data: https://singlecolorimage.com;
connect-src 'self';
font-src 'self';
form-action 'self' https://accounts.google.com;
frame-ancestors 'none'
```

The nonce is generated per-request using 16 bytes of crypto/rand and stored in the request context. Templates access it via `GetCSPNonce(r)`.

## Rate Limiting

A per-IP token bucket rate limiter protects the OAuth endpoints:

| Setting | Value |
|---------|-------|
| Rate | 1 request/second |
| Burst | 10 requests |
| Applied to | `/auth/google/login`, `/auth/google/callback` |

When `TRUSTED_PROXY_CIDRS` is configured, the rate limiter extracts the client IP from the `X-Forwarded-For` header (using the first IP in the list) for requests originating from trusted proxy ranges.

Visitors are cleaned up after 5 minutes of inactivity.

## Sensitive Configuration Encryption

Configuration values for `zendesk_api_key`, `slack_bot_token`, and `slack_app_token` are encrypted at rest in the database using AES-256-GCM:

1. An encryption key is derived from the `SESSION_KEY` using HKDF (SHA-256) with a salt that includes a hash of the session key.
2. Each value is encrypted with a random 12-byte nonce.
3. Encrypted values are stored with an `enc:` prefix followed by base64-encoded `nonce + ciphertext`.
4. Values without the `enc:` prefix are treated as plaintext (for backward compatibility or when encryption is not initialized).

If the `SESSION_KEY` changes, existing encrypted values cannot be decrypted and must be re-entered.
