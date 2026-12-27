# Booth6: real phone calls for AI agents

**Give your AI agent a phone.** Booth6 lets Claude, Cursor, Claude Code, ChatGPT, OpenClaw, and any MCP client make real outbound phone calls for the user: book or move appointments, get through phone menus, wait on hold, and ask businesses questions, in Hebrew, English, and other languages. The agent gets back a transcript and a structured JSON outcome.

- Website and free signup: https://booth6.dev
- Remote MCP endpoint: `https://booth6.dev/mcp` (Streamable HTTP, JSON-RPC 2.0)
- REST API: `https://booth6.dev/api/v1`
- Agent reference: https://booth6.dev/llms.txt
- OpenClaw skill on ClawHub: https://clawhub.ai/getlake/skills/booth6

Pay as you go. **$1.00 of free credit when you verify your phone. No credit card.**

## What an agent can do with Booth6

- Book, move, or cancel an appointment at a clinic, salon, garage, or office.
- Reserve a restaurant table and confirm the time.
- Get through an IVR phone menu and wait on hold until a person answers.
- Ask a business about opening hours, availability, prices, or order status.
- Pause mid-call and ask the agent or the user when an unplanned choice comes up (hybrid mode).
- Speak Hebrew, English, and other languages, with the right gendered wording in Hebrew when the callee is known.

### דוגמאות בעברית

- "תתקשר למרפאה ותקבע לי תור לבדיקה ביום שלישי בבוקר."
- "תזמין שולחן לארבעה ביום חמישי ב־20:00, ואם אין, תשאל על 20:30."
- "תבדוק מול המוסך אם הרכב מוכן ומתי אפשר לאסוף."
- "תברר בחנות אם יש להם את הדגם במלאי."

### English examples

- "Call the dentist and move my appointment to next week."
- "Call the restaurant and book a table for 4 on Friday at 8 pm."
- "Call the hotel and ask if early check-in is possible."

## 1. Get an API key

1. Sign up free at https://booth6.dev/#/signup and verify your phone number to get $1.00 of free credit.
2. Open https://booth6.dev/#/dashboard and create an API key.
3. Keep the key secret. Store it as `BOOTH6_API_KEY`. Never commit it to a repository.

Every request sends `Authorization: Bearer <BOOTH6_API_KEY>`.

## 2. Connect over MCP

### Cursor

Add to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "booth6": {
      "url": "https://booth6.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${env:BOOTH6_API_KEY}"
      }
    }
  }
}
```

Guide: https://booth6.dev/setup/cursor

### Claude Code

```bash
claude mcp add --transport http booth6 https://booth6.dev/mcp \
  --header "Authorization: Bearer $BOOTH6_API_KEY"
```

Guide: https://booth6.dev/setup/claude-code

### Claude Desktop

Claude Desktop connects to remote servers through `mcp-remote`. Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "booth6": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://booth6.dev/mcp",
        "--header",
        "Authorization: Bearer ${BOOTH6_API_KEY}"
      ],
      "env": {
        "BOOTH6_API_KEY": "your-booth6-api-key"
      }
    }
  }
}
```

On Windows, if `${BOOTH6_API_KEY}` is not expanded, write the header as `"Authorization:${AUTH_HEADER}"` and set `"AUTH_HEADER": "Bearer your-booth6-api-key"` in `env`.

Guide for ChatGPT and other MCP clients: https://booth6.dev/setup/chatgpt

### OpenClaw

Install the `@getlake/booth6` skill from its ClawHub page, https://clawhub.ai/getlake/skills/booth6, or copy [`SKILL.md`](./SKILL.md) from this repository into your agent skills folder. Autonomous agents can also read https://booth6.dev/skill.md directly. The skill uses the same MCP endpoint or the REST API with `BOOTH6_API_KEY`.

Guide: https://booth6.dev/setup/openclaw

## 3. MCP tools

| Tool | Purpose |
| --- | --- |
| `place_call` | Dial a number with a goal. Args: `to` (E.164), `goal`, `context`, `mode` (`hybrid` or `autonomous`), `language`, `max_duration_sec`, `caller_id`, `callee_name`, `callee_gender` |
| `get_call` | Status, live transcript, pending question, structured outcome, cost |
| `list_calls` | Recent calls |
| `respond_to_call` | Answer a question when the call is waiting for the agent |
| `hangup_call` | End an active call |
| `get_balance` | Balance, remaining minutes, top-up link |
| `verify_my_number`, `caller_id_status`, `set_caller_id_preference`, `remove_my_number` | Manage the number calls go out from |

Full reference, REST endpoints, caller ID, privacy, and billing responses: [`SKILL.md`](./SKILL.md).

## Pricing

Pay as you go, no subscription. $1.00 free credit after phone verification. Credit packs of $10, $25, or $50 that never expire. $0.45 per minute of talk, $0.25 per minute on hold.

## Responsible use

Only call numbers the user asked you to call. Do not use Booth6 for spam or robocalls.

## Contact

Booth6: https://booth6.dev · hello@booth6.dev

## License

MIT-0
