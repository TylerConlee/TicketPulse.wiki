# Troubleshooting

## Readiness Check Failures

**Symptom:** `/readyz` returns `{"status": "not_ready"}`

The readiness endpoint checks three things:

1. **Database connectivity** -- Can the app ping the SQLite database?
2. **Zendesk configuration** -- Are `zendesk_subdomain`, `zendesk_email`, `zendesk_api_key`, and `slack_bot_token` configured?
3. **Slack configuration** -- Are `slack_bot_token` and `slack_app_token` configured?

**Fix:** Complete the setup wizard at `/setup` or configure the required settings at `/admin/configuration`.

## Services Not Starting

**Symptom:** Logs show "Waiting for complete Zendesk configuration..." or "Waiting for complete Slack configuration..." repeatedly.

The polling service, scheduler, and Socket Mode only start after both Zendesk and Slack credentials are configured. The app checks every 30 seconds and also reacts to configuration changes made through the admin UI.

**Fix:** Configure Zendesk and Slack credentials via `/admin/configuration` or the setup wizard.

## Zendesk API Errors

### Authentication Failures

**Symptom:** Logs show `zendesk returned status 401 Unauthorized`

**Causes:**
- Incorrect API token
- Wrong email address (must be an agent email)
- API token has been revoked

**Fix:** Verify credentials in Zendesk Admin Center under **APIs > Zendesk API** and update in `/admin/configuration`.

### Rate Limiting

**Symptom:** Logs show `zendesk returned status 429 Too Many Requests`

Zendesk imposes rate limits on API calls. TicketPulse polls every 5 minutes, which should stay within limits for most accounts.

**Fix:** If you have a large number of tickets, consider adjusting the `ZENDESK_RATE_LIMIT_MS` environment variable to add delays between API calls.

### Search API Errors

**Symptom:** Logs show `failed to search tickets: received status 422`

**Cause:** Invalid search query syntax.

**Fix:** Check the Zendesk API status page and logs for more details. This usually indicates a Zendesk-side issue.

## Slack Connection Issues

### Socket Mode Not Connecting

**Symptom:** Logs show `Socket mode: RunContext exited with error`

**Causes:**
- Invalid App-Level Token (`xapp-...`)
- Socket Mode not enabled in the Slack app settings
- Network connectivity issues

**Fix:**
1. Verify the App-Level Token in your Slack app settings under **Settings > Socket Mode**
2. Ensure Socket Mode is enabled
3. Ensure the token has the `connections:write` scope

### Messages Not Posting

**Symptom:** Logs show `failed to send Slack message`

**Causes:**
- Bot not invited to the target channel
- Invalid Bot Token
- Missing `chat:write` scope

**Fix:**
1. Invite the bot to the channel: `/invite @YourBotName`
2. Verify bot token scopes include `chat:write`
3. Check the Slack app configuration under **OAuth & Permissions**

### Acknowledge Button Not Working

**Symptom:** Clicking "Acknowledge" does nothing or shows an error

**Causes:**
- Interactivity not enabled in Slack app settings
- Socket Mode event handler not receiving events

**Fix:**
1. Enable **Interactivity** in the Slack app under **Interactivity & Shortcuts**
2. Check logs for `Socket mode event:` messages -- if these aren't appearing, the Socket Mode connection may be down
3. Verify the app tokens are correct

## Session Problems

### Sessions Not Persisting Across Restarts

**Symptom:** Users are logged out every time the application restarts.

**Cause:** `SESSION_KEY` is not set, so a random key is generated on each restart.

**Fix:** Set a persistent `SESSION_KEY` in your `.env` file:

```bash
SESSION_KEY=$(openssl rand -base64 32)
```

### "CSRF Error" on Form Submission

**Symptom:** Form submissions return "CSRF error: ..."

**Causes:**
- Session expired (older than 7 days)
- `SESSION_KEY` changed between page load and form submission
- `BASE_URL` mismatch (trusted origins check)
- Browser blocking cookies

**Fix:**
1. Clear cookies and log in again
2. Ensure `BASE_URL` matches the actual URL you're accessing
3. Check that the browser isn't blocking third-party cookies

### Encrypted Config Values Lost

**Symptom:** After changing `SESSION_KEY`, Zendesk/Slack credentials stop working.

**Cause:** Encrypted configuration values (API keys, tokens) are encrypted with a key derived from `SESSION_KEY`. Changing the session key means existing encrypted values can't be decrypted.

**Fix:** Re-enter the Zendesk API key, Slack bot token, and Slack app token through `/admin/configuration`.

## Database Issues

### Database Locked

**Symptom:** Logs show `database is locked` or `SQLITE_BUSY`

**Cause:** Multiple processes or connections trying to write simultaneously. SQLite uses a single-writer model.

**Fix:** Ensure only one instance of TicketPulse is running against the same database file. The app already sets `MaxOpenConns(1)` to prevent internal contention.

### Migration Failures

**Symptom:** App crashes on startup with `Error running migrations`

**Cause:** Database schema is in an unexpected state, or a migration file is corrupt.

**Fix:**
1. Back up the database file
2. Check the `goose_db_version` table for the current migration version
3. If needed, recreate the database (the app will apply all migrations on a fresh database)

## Debug Logging

For any issue, enable verbose debug logging to get more details:

```env
# Enable all debug areas
DEBUG_AREAS=all

# Or enable specific areas
DEBUG_AREAS=zendesk,sla,polling,slack
```

### Useful Area Combinations

| Issue | Areas |
|-------|-------|
| Alerts not firing | `polling,tags,sla` |
| SLA alerts duplicating or missing | `sla,cache` |
| Slack messages not sending | `slack` |
| Daily summaries not working | `scheduler` |
| Zendesk API issues | `zendesk` |
| Tag matching problems | `tags,polling` |

See [[Logging]] for the full list of debug areas and their coverage.

## Common Misconfigurations

| Issue | Likely Cause | Fix |
|-------|-------------|-----|
| No alerts for new tickets | Tag not matching, or ticket created >5 min ago | Verify the Zendesk tag is on the ticket; check timing |
| No alerts for ticket updates | No end-user comment | Only end-user public comments trigger update alerts |
| SLA alerts not firing | SLA metric in wrong stage or outside threshold | Enable `DEBUG_AREAS=sla` to see metric evaluation |
| Daily summary empty | Wrong filter mode or no matching tickets | Check tag/ticket filter settings on the profile page |
| Can't log in | User not pre-created by admin | Admin must create the user before they can authenticate |
