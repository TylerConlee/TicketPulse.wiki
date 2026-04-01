# Slack Integration

## Overview

TicketPulse uses the Slack API for three purposes:

1. **Outbound alerts** -- Sending ticket alerts to Slack channels using Block Kit
2. **Interactive events** -- Handling "Acknowledge" button clicks via Socket Mode
3. **Direct messages** -- Sending daily summaries as DMs to individual users

## Slack App Setup

### 1. Create a Slack App

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and click **Create New App**
2. Choose **From scratch**
3. Name it (e.g., "TicketPulse") and select your workspace

### 2. Enable Socket Mode

1. Go to **Settings > Socket Mode**
2. Enable Socket Mode
3. Create an App-Level Token with the `connections:write` scope
4. Copy the token (starts with `xapp-`) -- this is your `slack_app_token`

### 3. Configure Bot Permissions

Go to **OAuth & Permissions** and add these Bot Token Scopes:

| Scope | Purpose |
|-------|---------|
| `chat:write` | Post messages to channels |
| `channels:read` | List public channels |
| `groups:read` | List private channels |
| `users:read` | Look up user information |
| `users:read.email` | Look up users by email |

### 4. Enable Interactivity

Go to **Interactivity & Shortcuts** and enable **Interactivity**. Since TicketPulse uses Socket Mode, no request URL is needed.

### 5. Install the App

Install the app to your workspace and copy the **Bot User OAuth Token** (starts with `xoxb-`) -- this is your `slack_bot_token`.

### 6. Invite the Bot

Invite the bot to any channels where you want alerts posted:

```
/invite @TicketPulse
```

## Configuration

Enter the tokens in the TicketPulse admin UI at `/admin/configuration`:

| Setting | Value |
|---------|-------|
| `slack_bot_token` | Bot User OAuth Token (`xoxb-...`) |
| `slack_app_token` | App-Level Token (`xapp-...`) |

Both tokens are encrypted at rest. See [[Configuration]] for details.

## Socket Mode

TicketPulse connects to Slack using Socket Mode, which means no public webhook URL is required. The connection is established when the Slack service initializes and runs continuously in a background goroutine.

Socket Mode handles:
- **Block action events** -- When a user clicks the "Acknowledge" button on an alert message

Setting `SLACK_DEBUG=true` in the environment enables verbose Slack client logging.

## Alert Messages

Alert messages use Slack's Block Kit format. Each message contains:

1. **Header section** -- Alert type icon and description
2. **Context section** -- Ticket priority (with color indicator image) and SLA expiration time
3. **Acknowledge button** -- Primary-style button with value `acknowledge_{ticketID}`

### Alert Types and Messages

| Alert Type | Header | Description |
|------------|--------|-------------|
| `new_ticket` | :admission_tickets: New Ticket Alert | Ticket was opened by requester from organization |
| `ticket_update` | :memo: Ticket Update Alert | Ticket was updated by requester from organization |
| `sla_reply` (warning) | :warning: Reply SLA Warning | Time remaining for Reply SLA |
| `sla_reply` (breach) | :rotating_light: Reply SLA BREACHED | Reply SLA has been breached |
| `sla_resolution` (warning) | :warning: Resolution SLA Warning | Time remaining for Resolution SLA |
| `sla_resolution` (breach) | :rotating_light: Resolution SLA BREACHED | Resolution SLA has been breached |

### Priority Color Indicators

Messages include small color-coded images to indicate ticket priority:

| Priority | Color |
|----------|-------|
| Low | Blue |
| Normal | Yellow |
| High | Orange |
| Urgent | Red |

## Acknowledge Flow

When a user clicks "Acknowledge" on an alert:

```mermaid
sequenceDiagram
    participant User as Slack User
    participant SM as Socket Mode
    participant Slack as Slack API
    participant ZD as Zendesk API
    participant DB as Database

    User->>SM: Click "Acknowledge" button
    SM->>SM: Parse ticket ID from button value
    SM->>Slack: Ack the Socket Mode event
    SM->>Slack: Get user info (email, name)
    SM->>ZD: Get Zendesk user by email
    SM->>ZD: Assign ticket to user
    SM->>ZD: Add internal note
    SM->>DB: Look up most recent alert log
    SM->>DB: Create acknowledgment log entry
    SM->>Slack: Update message (remove button, add ack footer)
    Note over SM: If any Zendesk step fails,<br/>a warning block is added
```

### What Happens

1. The Socket Mode event handler receives the interactive callback
2. The button value (`acknowledge_{ticketID}`) is parsed to extract the ticket ID
3. The Slack user's email is looked up to find their Zendesk user ID
4. The ticket is assigned to the acknowledging user in Zendesk
5. An internal note is added: `"{name} has acknowledged a TicketPulse alert for {alertType} at {time}"`
6. An acknowledgment log entry is created in the database
7. The original Slack message is updated: the action block (button) is removed, and a context block is added: `"Ticket acknowledged by @user at {time}"`
8. If any Zendesk operation fails, a warning block is appended instead of silently failing

## Daily Summary DMs

Daily summaries are sent as direct messages using `PostMessage` to the user's Slack user ID. The message uses Block Kit with sections for:

- Unread tickets
- Open tickets with active SLAs
- CSAT ratings

See [[Daily Summaries]] for configuration details.

## Daily Alert Log

The daily alert log is posted to a configured Slack channel using `PostBlockMessage`. See [[Daily Alert Log]] for details.

## Channel Discovery

When the Slack service initializes, it fetches all public and private channels (paginated, 100 per page) and stores them in memory. This channel list is used by the alerts UI for channel selection dropdowns.
