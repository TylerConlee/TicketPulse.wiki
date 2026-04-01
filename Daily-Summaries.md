# Daily Summaries

## Overview

Daily summaries provide each user with a personalized Slack DM containing a snapshot of their ticket activity. Summaries include unread tickets, tickets with active SLAs, and recent CSAT ratings.

## Enabling Daily Summaries

Each user configures their own daily summary settings on the **Profile** page (`/profile`):

1. **Enable/Disable** -- Toggle the daily summary on or off
2. **Summary Time** -- The time of day to receive the summary (in the user's timezone)
3. **Work Day Settings** -- Start time, end time, timezone, and active work days
4. **Filter Settings** -- Tag filter mode and ticket filter mode

## Configuration Options

### Work Day Settings

| Setting | Description |
|---------|-------------|
| Work Day Start | Start of the work day (e.g., 09:00) |
| Work Day End | End of the work day (e.g., 17:00) |
| Timezone | User's timezone (e.g., `America/New_York`). Used for scheduling and work day calculations. |
| Work Days | JSON array of active work days (e.g., `["Monday","Tuesday","Wednesday","Thursday","Friday"]`) |

### Filter Settings

**Tag Filter Mode** (`summary_tag_filter`):
| Mode | Description |
|------|-------------|
| `all_tags` (default) | Include tickets with any tags |
| `configured_tags` | Only include tickets that match tags from the user's alert rules |

**Ticket Filter Mode** (`summary_ticket_filter`):
| Mode | Description |
|------|-------------|
| `assigned_tickets` (default) | Only include tickets assigned to the user |
| `all_tickets` | Include all tickets updated since the previous work day |

## Scheduling

The scheduler checks every 1 minute whether any user needs a summary:

1. Fetch all users with `daily_summary = true`
2. For each user, check if their configured summary time matches the current time (within 1 minute tolerance) in their timezone
3. Verify the user has complete work day settings (start time, end time, timezone)
4. Check the `daily_summary_log` table to ensure a summary hasn't already been sent today (prevents duplicates)
5. Send summaries concurrently with a cap of 3 simultaneous sends

## Summary Generation Process

```mermaid
flowchart TD
    Start[Scheduler Trigger] --> GetUsers[Get Users with Summary Enabled]
    GetUsers --> TimeCheck{Summary time matches<br/>current time?}
    TimeCheck -->|No| Skip[Skip user]
    TimeCheck -->|Yes| DedupCheck{Already sent today?}
    DedupCheck -->|Yes| Skip
    DedupCheck -->|No| CreateZD[Create Zendesk Client]
    CreateZD --> GetTags[Get User's Configured Tags<br/>if tag filter = configured_tags]
    GetTags --> CalcPrevDay[Calculate Previous<br/>Work Day End]
    CalcPrevDay --> FetchTickets[Fetch Tickets<br/>based on filter mode]
    FetchTickets --> FilterTags[Filter by Tags<br/>if configured_tags mode]
    FilterTags --> FetchSLA[Fetch Active SLA Data]
    FetchSLA --> FetchCSAT[Fetch CSAT Ratings]
    FetchCSAT --> FilterUnread[Identify Unread Tickets]
    FilterUnread --> FilterActiveSLA[Filter Tickets with<br/>Active SLAs]
    FilterActiveSLA --> Compile[Compile Summary Message]
    Compile --> SendDM[Send Slack DM]
    SendDM --> LogSent[Record in daily_summary_log]
```

### Previous Work Day Calculation

The summary covers activity since the end of the user's previous work day:

- If current time is **before** today's work day start: previous work day ended at yesterday's end time
- If current time is **during** today's work day: previous work day ended at today's start time
- If current time is **after** today's work day end: previous work day ended at today's end time

### Ticket Filtering

1. **By assignment** (`assigned_tickets` mode): Only tickets assigned to the user and updated since the previous work day end
2. **By update** (`all_tickets` mode): All tickets updated since the previous work day end
3. **By tags** (`configured_tags` mode): Results are further filtered to only include tickets with tags matching the user's alert rules

### Unread Ticket Detection

A ticket is considered "unread" if it was updated by someone other than the user (checked via the ticket's `Via.Source.From.address` field).

### Active SLA Detection

Tickets with at least one SLA policy metric in the `active` stage are included in the "Open Tickets with Active SLAs" section.

## Summary Message Contents

The Slack DM includes these sections:

1. **Unread Tickets** -- Tickets updated by others since the last work day, with subject and ticket ID
2. **Open Tickets with Active SLAs** -- Tickets with active SLA metrics, showing subject, ID, and SLA metric details
3. **CSAT Ratings** -- Recent customer satisfaction ratings for the user's tickets

## On-Demand Summary

Users can trigger an immediate summary via the Profile page using the "Send Summary Now" button, which calls `GET /profile/summary/now`. This bypasses the scheduler and sends the summary immediately.

## Deduplication

Each sent summary is logged in the `daily_summary_log` table with the user ID and the local date (in the user's timezone). The scheduler checks this table before sending to prevent duplicate summaries on the same day.
