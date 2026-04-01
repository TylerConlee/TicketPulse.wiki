# Daily Alert Log

## Overview

The daily alert log is an admin-configured feature that posts a comprehensive digest of the previous day's alert activity to a Slack channel. Unlike per-user daily summaries, this is a single team-wide report.

## Configuration

The daily alert log is configured through the admin UI at `/admin/configuration`:

| Setting | Description |
|---------|-------------|
| `daily_alert_log_enabled` | Set to `on` to enable |
| `daily_alert_log_channel_id` | Slack channel ID where the digest is posted |
| `daily_alert_log_channel_name` | Display name of the channel (for UI reference) |
| `daily_alert_log_time` | Time to send the digest in `HH:MM` format (e.g., `09:00`) |
| `daily_alert_log_timezone` | Timezone for scheduling (e.g., `America/New_York`). Defaults to `UTC`. |

## Scheduling

The scheduler checks every 1 minute whether the daily alert log should be sent:

1. Verify `daily_alert_log_enabled` is `on`
2. Verify `daily_alert_log_channel_id` is configured
3. Verify `daily_alert_log_time` is configured
4. Check if the current time (in the configured timezone) matches the target time within 1 minute
5. Check the `daily_alert_log_sent` table to ensure it hasn't already been sent for the previous day's date

## Report Contents

The digest covers the **previous calendar day** (based on the configured timezone) and includes:

### Summary Line

- **Total Alerts** -- Count of all alerts sent
- **Acknowledged** -- Count of acknowledged alerts
- **Skipped** -- Count of skipped alerts
- **Trend** -- Percentage change vs. the day before (e.g., "+15% vs previous day (42 alerts)")

### Alerts by Type

Breakdown of alert counts by type (e.g., `new_ticket: 12`, `sla_reply: 8`).

### Alerts by Channel

Breakdown of alert counts by Slack channel.

### Alerts by Tag

Top 10 tags by alert count.

### Top Tickets

Top 5 tickets by alert count, with links to Zendesk.

### Acknowledgment Stats

- Number of acknowledged alerts out of total
- Percentage acknowledged
- Average time to acknowledge (formatted as minutes/hours)

### Skipped Alerts

Grouped by skip reason with human-readable labels:

| Skip Reason | Display Label |
|-------------|--------------|
| `sla_duplicate` | SLA Alerts Already Received (Deduplicated) |
| `new_ticket_outside_window` | New Ticket Alerts Skipped (Outside Window) |
| `update_no_end_user_comment` | Update Alerts Skipped (No End-User Comment) |
| `update_not_modified` | Update Alerts Skipped (Not Modified) |
| `sla_metric_mismatch` | SLA Alerts Skipped (Metric Mismatch) |
| `sla_stage_inactive` | SLA Alerts Skipped (Inactive Stage) |

Each group shows the count and links to the affected tickets (up to 20).

## Deduplication

The `daily_alert_log_sent` table records which dates have already had a log sent. This prevents duplicate sends if the scheduler fires multiple times within the 1-minute window.

## Data Sources

The daily alert log queries:

- `alert_logs` -- For total alerts, by-type, by-channel, by-tag, and top ticket breakdowns
- `skipped_alerts` -- For skipped alert groups and ticket details
- `acknowledgment_logs` joined with `alert_logs` -- For acknowledgment count and average response time
- `user_tag_alerts` -- For mapping alerts to channel names
