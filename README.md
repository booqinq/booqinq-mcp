# Booqinq MCP server

Booqinq runs booking, calendars and client records for salons, barbershops, spas, pet groomers and other appointment businesses. This repository holds the files that let AI assistants connect to a Booqinq workspace through the hosted MCP server at `https://mcp.booqinq.com/mcp`. The server itself runs in Booqinq's own infrastructure; there is nothing here to install or self-host.

An owner connects once, signs in to Booqinq and approves what the assistant may do. After that the assistant can read the day's schedule, look up clients and bookings, and preview a reschedule. The assistant does not move bookings itself; the owner makes the change in Booqinq.

- Website: https://booqinq.com
- What assistants can do: https://booqinq.com/ai
- Setup guide: https://booqinq.com/integrations/api-webhooks-mcp
- Guide for agents: https://mcp.booqinq.com/llms.txt
- Privacy policy: https://booqinq.com/legal/privacy
- Support: support@booqinq.com

## Connect

| Client                   | How                                                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Claude (web and desktop) | Customize > Connectors, + Add > Add custom connector, URL `https://mcp.booqinq.com/mcp`, then choose Register automatically |
| Claude Code              | `claude mcp add --transport http booqinq https://mcp.booqinq.com/mcp`, then `/mcp` to sign in                               |
| Cursor                   | Add `{"mcpServers": {"booqinq": {"url": "https://mcp.booqinq.com/mcp"}}}` to `~/.cursor/mcp.json`                           |
| Gemini CLI               | `gemini extensions install https://github.com/booqinq/booqinq-mcp`, then `/mcp auth booqinq`                                |

The server speaks Streamable HTTP and signs clients in with OAuth 2.1 (PKCE and dynamic client registration). Discovery metadata is at `https://mcp.booqinq.com/.well-known/oauth-protected-resource/mcp`.

## Permissions

The owner tools need a Booqinq Core or Pro plan, or an active trial. The sign-in screen lists the permissions the assistant asks for, and only the workspace owner can approve them. Read permissions give the assistant the read tools. The reschedule tool needs both the bookings read permission and the reschedule permission. To cut an assistant off, choose Sign out other devices in your Booqinq security settings. That ends every assistant connection you approved, and signs you out everywhere else too.

## Tools for owners

| Tool                            | What it does                                                   |
| ------------------------------- | -------------------------------------------------------------- |
| `ownerGetDayBriefing`           | Today's schedule, gaps and anything that needs attention       |
| `ownerSearchCustomers`          | Find a client by name, phone or email                          |
| `ownerGetCustomer`              | A client's profile and recent visits                           |
| `ownerListAppointments`         | Bookings by tab (all, today, upcoming, past, recurring), paged |
| `internalRescheduleAppointment` | Previews a move with `dry_run: true` and flags conflicts       |

## Files in this repository

- `server.json`: the entry in the official MCP Registry, as `com.booqinq/mcp-server`.
- `gemini-extension.json` and `GEMINI.md`: the Gemini CLI extension.
- `skills/booqinq/SKILL.md`: an agent skill describing the owner workflow.

These files are published from Booqinq's main repository. Changes made here directly will be overwritten on the next release, so please open an issue or email support instead.
