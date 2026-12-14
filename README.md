# FitNomoBot — nutrition diary MCP server

A nutrition diary your agent can write to and read back. Your agent does the estimating —
from a description, a photo it can see, or a voice note it can hear — and this keeps it:
across days, against a daily calorie target worked out from the user's own body and goal,
totalling 26 nutrients, with a web dashboard the person can open.

It is free, with no paid tier.

The server is hosted at [fitnomobot.com](https://fitnomobot.com); there is nothing to install or
run. This repository holds its documentation, the companion skill and the
[MCP Registry](https://registry.modelcontextprotocol.io) manifest (`server.json`).

## Endpoint

```
POST https://fitnomobot.com/api/v1/mcp
```

Streamable HTTP transport. Both the `initialize` handshake used by current clients and the
per-request metadata of revision `2026-07-28` are accepted.

## Getting a token

Authentication is a bearer token that you create with one unauthenticated call:

```bash
curl -X POST https://fitnomobot.com/api/v1/users \
  -H "Content-Type: application/json" \
  -d '{"timezone": "Europe/Berlin", "language": "en", "client_name": "my agent"}'
```

```json
{
  "user_id": 1,
  "login": "user_1",
  "token": "…",
  "cabinet_url": "https://fitnomobot.com/telegram-login/…"
}
```

- `token` goes into your client's configuration.
- **`cabinet_url` is for the person, and it is worth keeping.** It signs them into the
  dashboard once without a password, where they can set their own login. An account created
  this way has no password and no email: lose the token without it and the data is gone.
- `timezone` decides where one day ends and the next begins. Set it if you know it.

Registration is rate-limited to 5 per hour per IP.

## Configuring a client

The server takes a standard `Authorization: Bearer` header, as described in the MCP
authorization specification. In a client that accepts headers in its MCP configuration:

```json
{
  "mcpServers": {
    "nutrition-diary": {
      "url": "https://fitnomobot.com/api/v1/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

**There is no OAuth flow.** Authorization is optional in MCP, and this server uses a static
token issued by the call above. A client that can only add remote servers through OAuth
discovery will not be able to add this one; a client that lets you set a header will.

## Tools

| Tool | What it does |
|---|---|
| `log_meal` | Store a meal. Pass `calories` with your own estimate and nothing is re-estimated; pass `barcode` for packaged food and exact figures are looked up from Open Food Facts; pass neither and the diary estimates from the description. |
| `get_day` | One day: what was eaten, calories, daily target, what is left, and 26 nutrients totalled. |
| `get_days` | A range of days, one summary each — for weekly patterns. |
| `get_profile` | Profile and daily target. `missing` lists what still has to be asked. |
| `set_profile` | Update the profile, one field or several, as answers come up. |
| `get_day_review` | The short written review of a finished day, plus a single-use dashboard link. |

Meals can be logged before the profile is complete; the target simply is not reported yet.

## Limits

| Limit | Why |
|---|---|
| 30 model-estimated meals per day | Only applies when the diary estimates for you. Meals you send with `calories` are not counted. |
| 20 000 entries per account | Storage. |
| 60 requests per minute | Runaway loops. |
| 1000 entries per bulk import | One request's size. See `POST /api/v1/meal_entries/bulk` for moving a history in from another tracker. |

## Writing the agent's behaviour

A companion skill describes how to use these tools well — when to estimate yourself, how to
phrase an estimate, how to collect the profile without turning it into a form. See
[`skill/nutrition-diary/SKILL.md`](skill/nutrition-diary/SKILL.md).

## Data

Entries written through these tools are marked as externally estimated and shown that way in
the dashboard: the quality of your model's figures is yours, and the diary does not present
them as its own.

The person can see everything at the dashboard, export a date range through
`GET /api/v1/days?from=&to=`, and delete their entries or the whole account there. Deleting
the account is physical and immediate.

## Photos and barcodes

The tools take text. If your client can see images, describe and estimate the plate yourself
and send that. For packaged food, read the barcode digits off the photo and pass `barcode` —
the exact figures come from the manufacturer's data rather than an estimate of them.

If your client cannot see images at all, the same account is reachable from a bot in Telegram
and MAX that takes photos directly, connected from the dashboard.
