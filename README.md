# elmah.io plugin for Claude Code

Error monitoring and log management for your production apps.

This plugin connects Claude Code to the [elmah.io MCP server](https://mcp.elmah.io), giving you and your AI agent direct access to production logs, error details, deployment history, and uptime monitors, without leaving your editor.

## Installation

Install the plugin from its marketplace:

```
/plugin marketplace add elmahio/elmah-io-claude-plugin
/plugin install elmah-io@elmah-io
```

Or add the MCP server on its own, without the skills and the agent.

**OAuth (recommended):**

```json
{
  "mcpServers": {
    "elmah.io": {
      "type": "http",
      "url": "https://mcp.elmah.io/mcp",
      "oauth": {
        "clientId": "ai-plugin"
      }
    }
  }
}
```

On first use, your editor will prompt you to sign in with your elmah.io account. Access tokens expire after 30 days; re-authenticate if you see auth errors.

**API key:**

```json
{
  "mcpServers": {
    "elmah.io": {
      "type": "http",
      "url": "https://mcp.elmah.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

## Skills

| Skill | Description |
|---|---|
| `debug-production-error` | Investigate a specific error by ID, message, or stack trace |
| `post-deployment-check` | Verify production health after shipping code |
| `investigate-frequent-errors` | Find and prioritize your highest-impact errors |
| `check-uptime-status` | Check monitor status and investigate downtime events |

### Usage examples

```
Debug this production error: NullReferenceException in OrderService
```

```
Run a post-deployment check after my latest deploy
```

```
What are the most frequent errors in my production log this week?
```

```
Is my site up? Check uptime status
```

## Agents

**`deployment-watchdog`** — An agent that monitors for regressions for 30 minutes after a deployment. Alerts immediately on fatal errors or downtime; otherwise reports back with a final HEALTHY / UNHEALTHY verdict.

```
Start the deployment watchdog for version 2.4.1
```

## MCP Tools Available

Once connected, the following elmah.io tools are available to your AI agent.

Claude Code asks before the first call to each elmah.io tool. Choose "Always allow" to skip the prompt from then on.

**Read-only**

- `organizations_list` / `organizations_get_details`: list organizations and get quota/stats
- `logs_list` / `logs_get_details`: list logs and get configuration details
- `messages_list_recent`: fetch recent log messages with filtering
- `messages_list_frequent`: get the most frequently occurring errors
- `messages_get`: fetch a single message with full details (stack trace, custom data, etc.)
- `messages_count`: count messages matching a query
- `messages_histogram`: count messages per hour, day or week, to see when errors started, spiked or stopped
- `deployments_list`: list deployments with timestamps and versions
- `uptime_list` / `uptime_get_details`: list uptime monitors and get incident history
- `heartbeats_list` / `heartbeats_get_details`: list heartbeat monitors and check health
- `recommendations_list` / `recommendations_get_details`: list and read automated suggestions for improving your monitoring setup, security and configuration
- `users_get_current`: get the authenticated user
- `system_get_context`: get system information like current date and time

**Change data**

These tools modify messages in your log. The server tells the agent to call them only when you have explicitly asked, and none of the plugin's skills or agents use them.

- `messages_fix` / `messages_open`: mark a message as fixed, or reopen it
- `messages_hide` / `messages_unhide`: hide a message, or unhide it
- `messages_bot` / `messages_unbot`: mark messages as bot traffic (1-500 per call), or undo it
- `messages_bot_by_query` / `messages_unbot_by_query`: mark every message matching a query as bot traffic, or undo it, without passing IDs

**Interactive views**

These tools show a view in the conversation, which needs an AI client that supports MCP Apps. Other clients get plain text.

- `stacktrace_render`: show a .NET or JavaScript stack trace as a formatted, syntax highlighted view

## Requirements

- An active [elmah.io](https://elmah.io) account
- At least one log configured in elmah.io

## License

Apache 2.0 — see [LICENSE](LICENSE)

---

The `skills/` and `agents/` folders in this repository are copied from [elmahio/elmah-io-ai-plugin](https://github.com/elmahio/elmah-io-ai-plugin). Change them there; edits made here are overwritten on the next sync. Everything else in this repository is edited here.
