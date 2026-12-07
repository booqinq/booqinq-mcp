---
name: booqinq
description: Work in a Booqinq booking workspace through its remote MCP server or REST API. Read day briefings, search clients, inspect appointments and preview reschedules. Use when managing bookings, schedules, services, or customers for a salon, barbershop, spa, pet groomer, or service business on Booqinq.
---

# Booqinq Agent Skill

Connect an MCP client such as Claude, Cursor or Gemini CLI to a Booqinq workspace to read the schedule and clients and to prepare reschedules.

- **Website:** https://booqinq.com
- **Remote MCP Endpoint:** `https://mcp.booqinq.com/mcp` (Streamable HTTP, OAuth 2.1 PKCE)
- **Public REST API:** `https://api.booqinq.com`
- **MCP Guide (`llms.txt`):** https://mcp.booqinq.com/llms.txt
- **Integration Docs:** https://booqinq.com/integrations/api-webhooks-mcp

## Connect via Remote MCP (Recommended)

- **Claude (web and desktop):** Customize > Connectors, then + Add > Add custom connector, URL `https://mcp.booqinq.com/mcp`, then choose Register automatically as the sign-in method.
- **Claude Code:** `claude mcp add --transport http booqinq https://mcp.booqinq.com/mcp`, then run `/mcp` to sign in.
- **Cursor:** add to `~/.cursor/mcp.json`: `{"mcpServers": {"booqinq": {"url": "https://mcp.booqinq.com/mcp"}}}`.
- **Gemini CLI:** `gemini extensions install https://github.com/booqinq/booqinq-mcp`, then `/mcp auth booqinq`.

The owner tools need a Booqinq Core or Pro plan, or an active trial. When prompted, sign in to your Booqinq account, choose the workspace you own, and approve the requested permissions. Approving them is what gives the assistant access: read permissions expose the read tools, and the reschedule tool needs both the bookings read permission and the reschedule permission. To stop access later, choose Sign out other devices in the account's security settings. That ends every assistant connection you approved, along with your other sign-ins.

## Core Owner Workflows

Start with read-only inspection tools before proposing changes:

1. **Daily briefing:** `ownerGetDayBriefing` — check today's schedule, gaps, and items needing attention.
2. **Search clients:** `ownerSearchCustomers` — look up a client by name, phone, or email.
3. **Inspect client history:** `ownerGetCustomer` — view recent visits, preferences, and profile notes.
4. **List appointments:** `ownerListAppointments` — bookings by tab (`all`, `today`, `upcoming`, `past` or `recurring`), paged with `cursor` and `limit`.
5. **Reschedule preview:**
   - Call `internalRescheduleAppointment` with `dry_run: true` to check the new time for conflicts. A preview changes nothing.
   - Show the preview to the owner. A call without `dry_run` does not move the booking: Booqinq answers `approval_required` and records the request.
   - The owner makes the move in Booqinq. Read the appointment back afterwards to confirm the new time.

## Public REST API (API Key Auth)

Use `https://api.booqinq.com` with `Authorization: Bearer <BOOQINQ_API_KEY>` for programmatic integrations with services, availability, bookings, and webhooks.

## Guardrails

- Preview with `dry_run: true` before proposing any change.
- For REST writes, reuse the same `Idempotency-Key` when retrying.
- Only tools covered by the permissions the owner approved are listed.
