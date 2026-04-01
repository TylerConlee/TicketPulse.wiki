# Web Dashboard

## Overview

TicketPulse provides a browser-based web UI built with Go's `html/template` and styled with Tailwind CSS. The UI uses a shared layout template with a sidebar, header, and content area. All pages require authentication via Google OAuth.

## Pages

### Dashboard (`/dashboard`)

The main dashboard displays alert statistics for the current user over the last 14 days. Data is retrieved from the `alert_logs` table and grouped by date, alert type, and tag.

The dashboard shows:
- Alert volume over time (by day)
- Breakdown by alert type
- Breakdown by tag

Charts are rendered using data provided to the template.

### Profile (`/profile`)

The profile page allows users to configure their personal settings:

**Profile Settings:**
- View email and name (from Google OAuth)
- Set Slack User ID for direct message delivery

**Daily Summary Settings:**
- Enable/disable daily summary
- Set delivery time

**Work Day Settings:**
- Work day start and end times
- Timezone selection
- Active work days (checkboxes for each day of the week)

**Summary Filter Settings:**
- Tag filter mode: All tags or configured tags only
- Ticket filter mode: All tickets or assigned tickets only

**On-Demand Summary:**
- "Send Summary Now" button triggers an immediate summary via `GET /profile/summary/now`

### Alerts (`/alerts`)

The alerts page manages tag alert rules for the current user.

**Create Alert:**
- Select a Zendesk tag (autocomplete from cached tags via `GET /alerts/tags`)
- Choose a Slack channel (dropdown populated from the Slack channel list)
- Select an alert type (new ticket, ticket update, SLA reply, SLA resolution)

**Manage Alerts:**
- View all configured alerts in a table
- Edit existing alerts (tag, channel, alert type)
- Delete individual alerts
- Bulk delete with checkboxes

### Alert History (`/alerts/history`)

Paginated view of all alerts that have been sent for the current user:
- Ticket ID, tag, alert type, and timestamp for each entry
- Aggregate statistics: total alerts, alerts today, top tags, top alert types
- Pagination with page navigation

### Setup Wizard (`/setup`)

A multi-step wizard shown on first run (before `setup_complete` is set):

1. **Step 1: Zendesk Configuration** -- Enter subdomain, email, API key. Test connection.
2. **Step 2: Slack Configuration** -- Enter bot token and app token. Test connection.
3. **Completion** -- Marks setup as complete, redirects to dashboard.

Test endpoints return JSON with success/failure status:
- `POST /setup/test-zendesk` -- Validates Zendesk credentials by making an API call
- `POST /setup/test-slack` -- Validates Slack tokens by checking the API connection

### Login (`/login`)

Standalone page (no layout template) with a "Sign in with Google" button.

### Unauthorized (`/unauthorized`)

Shown when a user authenticates with Google but is not pre-registered in the system.

## Admin Pages

Admin pages are available only to users with the `admin` role. They are accessible from the sidebar under the "Admin" section.

### User Management (`/admin/users`)

- List all users with email, name, role, and daily summary status
- Create new users (`/admin/users/new`): email, name, role (admin/agent), daily summary toggle
- Edit users (`/admin/users/edit/{id}`): update name, role, daily summary
- Delete users (`/admin/users/delete/{id}`)

### Tag Management (`/admin/tags`)

- View all tag alert rules across all users
- See which user owns each rule, along with tag, channel, and alert type
- Delete individual tag alerts

### Configuration (`/admin/configuration`)

- View and edit all application settings
- **Zendesk section:** subdomain, email, API key
- **Slack section:** bot token, app token
- **Daily Alert Log section:** enabled toggle, channel selection, time, timezone
- Sensitive values are masked in the UI (showing only a prefix like `xoxb-****...`)
- Saving invalidates the config cache and notifies background goroutines of the change

## Real-Time Updates

The dashboard receives real-time updates via Server-Sent Events (SSE) at `/events`. The SSE server broadcasts:

- **Connection status updates** -- Zendesk and Slack connection status changes
- **Global notifications** -- Ticket processing completion messages, errors, and warnings

The JavaScript client at `/static/js/main.js` handles these events and updates the UI accordingly.

## Template System

All pages (except login and unauthorized) use a shared layout:

- **`layout.html`** -- Base template with sidebar navigation, header, and content block
- **Page templates** -- Define the `content` block and are parsed together with `layout.html`

The layout includes:
- Sidebar with navigation links (Dashboard, Profile, Alerts, and admin links when the user has the admin role)
- CSRF token injection for all forms
- CSP nonce on inline scripts
- Logout form (POST-only for CSRF protection)
