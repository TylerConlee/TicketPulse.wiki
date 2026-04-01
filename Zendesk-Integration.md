# Zendesk Integration

## Overview

TicketPulse connects to Zendesk using API token authentication and monitors tickets through two mechanisms:

1. **Polling** -- Every 5 minutes, queries Zendesk's Search API for tickets with active SLAs and recently updated tickets.
2. **On-demand** -- The daily summary feature queries Zendesk for per-user ticket data.

## Credentials

Zendesk credentials are stored in the database and managed through the admin UI at `/admin/configuration`:

| Setting | Description |
|---------|-------------|
| `zendesk_subdomain` | Your Zendesk subdomain (e.g., `mycompany` for `mycompany.zendesk.com`) |
| `zendesk_email` | Agent email address for API authentication |
| `zendesk_api_key` | Zendesk API token (encrypted at rest) |

Authentication uses Basic Auth with `email/token` as the username and the API token as the password.

### Generating a Zendesk API Token

1. In Zendesk Admin Center, go to **Apps and integrations > APIs > Zendesk API**
2. Click **Add API token**
3. Give it a description (e.g., "TicketPulse")
4. Copy the token and enter it in the TicketPulse configuration page

## Polling Cycle

The `PollingService` runs a continuous loop with a 5-minute interval:

```mermaid
flowchart TD
    Start[Poll Starts] --> CreateClient[Create Zendesk Client]
    CreateClient --> Parallel[Parallel API Calls]
    Parallel --> SLA[Search: Active SLA Tickets]
    Parallel --> Updated[Search: Updated Tickets]
    SLA --> Merge[Merge & Deduplicate]
    Updated --> Merge
    Merge --> Process[Process Tickets]
    Process --> ClearCache[Clear Expired SLA Cache]
    ClearCache --> UpdatePoll[Update lastPollTime]
    UpdatePoll --> Wait[Wait 5 minutes]
    Wait --> Start
```

### Parallel Ticket Fetching

Each poll cycle makes two API calls in parallel using `errgroup`:

1. **Active SLA tickets**: `type:ticket status<pending` with `include=tickets(slas)` -- returns all non-pending tickets along with their SLA policy metrics.
2. **Updated tickets**: `type:ticket updated>{lastPollTime}` -- returns tickets updated since the last successful poll.

Results are merged and deduplicated by ticket ID before processing.

### Initial State

When the polling service starts, `lastPollTime` is set to 5 minutes before the current time. This ensures the first poll picks up recently active tickets without generating alerts for the entire ticket backlog.

## SLA Monitoring

### How SLA Data Is Extracted

The Search API with `include=tickets(slas)` returns embedded SLA policy metrics for each ticket. Each metric includes:

- `metric` -- The SLA metric name (e.g., `first_reply_time`, `resolution_time`)
- `stage` -- Current stage (`active`, `paused`, `completed`)
- `breach_at` -- ISO 8601 timestamp when the SLA will breach

### Metric Classification

Zendesk SLA metric names are classified into two types:

| Metric Type | Zendesk Metric Names |
|-------------|---------------------|
| **Reply** (`reply_time`) | `reply_time`, `first_reply_time`, `next_reply_time` |
| **Resolution** (`resolution_time`) | `resolution_time`, `full_resolution_time`, `total_resolution_time` |

### Alert Thresholds

SLA alerts are triggered at escalating thresholds based on time remaining until breach:

| Threshold | Label | Color |
|-----------|-------|-------|
| 2h - 3h remaining | Less than 3 hours remaining | Blue (#3498DB) |
| 1h - 2h remaining | Less than 2 hours remaining | Yellow (#F1C40F) |
| 30m - 1h remaining | Less than 1 hour remaining | Orange (#FFA500) |
| 15m - 30m remaining | Less than 30 minutes remaining | Dark Orange (#FF8C00) |
| 0 - 15m remaining | Less than 15 minutes remaining | Red (#FF0000) |
| Breached (within 24h) | BREACHED | Red (#FF0000) |

The `MaxBreachAge` constant (24 hours) prevents alerts for long-standing breaches. If a ticket has been breached for more than 24 hours, no alert is generated.

Only metrics in the `active` stage are evaluated. Metrics in `paused` or `completed` stages are skipped.

## New Ticket Detection

A ticket is considered "new" if it was created within the last 5 minutes (`time.Now() - 5 minutes`). This window aligns with the polling interval to ensure new tickets are caught in the first poll cycle after creation.

Tickets outside this window trigger a `new_ticket_outside_window` skip reason.

## Ticket Update Detection

For `ticket_update` alerts, three conditions must all be met:

1. The ticket's `UpdatedAt` timestamp is after the `lastPollTime`
2. The ticket has a public comment posted after `lastPollTime`
3. The comment was made by an **end-user** (not an agent)

If any condition fails, the update is skipped with one of these reasons:
- `update_not_modified` -- Ticket wasn't modified since last poll
- `update_no_end_user_comment` -- No recent public comment from an end user

## Additional API Operations

### Ticket Comments

The `GetLastPublicCommentTime` method uses the `GetTicketCommentsIterator` to paginate through a ticket's comments and find the most recent public comment. It checks the author's role to determine if the comment was made by an end user.

### User & Organization Lookup

The Zendesk client caches user and organization lookups for the lifetime of the client instance:

- `GetRequesterByID(userID)` -- Fetches user details via `GET /api/v2/users/{id}.json`
- `GetOrganizationByID(orgID)` -- Fetches organization details via `GET /api/v2/organizations/{id}.json`
- `BatchGetRequesters(userIDs)` -- Parallel fetches with a semaphore (max 10 concurrent)
- `BatchGetOrganizations(orgIDs)` -- Same parallel pattern

### Tag Listing

`ListAllTags()` paginates through `GET /api/v2/tags` to fetch all tags in the Zendesk account. Results are stored in the `zendesk_tag_cache` database table and refreshed every 6 hours by the scheduler.

### Ticket Assignment

`AssignTicket(ticketID, assigneeID)` updates a ticket's assignee via the Zendesk API. Used by the acknowledge flow.

### Internal Notes

`AddInternalNote(ticketID, body)` adds a private comment to a ticket. Used by the acknowledge flow to record the acknowledgment.

### Search API

The `GetUserByEmail(email)` and `GetCSATRatingsForUser(userID, since)` methods use the Search API for daily summary generation. `GetTicketsAssignedToUser(userID, since)` retrieves tickets assigned to a specific user.
