# GlossGenius API integration and MCP server: connect GlossGenius to ChatGPT, Claude and any AI agent

GlossGenius API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in GlossGenius account: appointments, clients, payments, deposits and no-show fees, marketing, reports and payroll, on the same screens your login opens. No developer and no GlossGenius API key needed. Cotlet is independent and is not affiliated with GlossGenius.

**Does GlossGenius have an API or an MCP server?** GlossGenius has no public API and no Zapier app (glossgenius.com/api and the Zapier app page return 404, checked 23 Nov 2026). Its help center says it has no direct integration with accounting tools such as QuickBooks, and its client export is a CSV with name, email, phone and birthday, without notes. GlossGenius has no MCP server and no ChatGPT or Claude app; its own AI tools (Growth Analyst, Marketer, Reception) work inside GlossGenius.

## What salon owners and beauty pros ask their AI to do in GlossGenius

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Month end for your accountant | "Download this month's sales, card fees, tips and expenses and put them in one spreadsheet for my accountant." | Monthly |
| Clients who have not rebooked | "List clients who have not rebooked in 60 days, with their last service, and draft a text for each. Send nothing yet." | Weekly |
| Client list with notes | "Export my full client list with phone, email and the notes on each client to a spreadsheet." | When you need it |
| Review requests after checkout | "List today's checked-out clients and draft a Google review request with my review link for each." | Daily |
| No-show fees | "List this week's no-shows and late cancellations with the fee that applies, and draft a message to each client." | Weekly |
| Fill last-minute openings | "Tomorrow at 2 pm opened up. List waitlist clients who want that service and draft a text to the first one." | When a slot opens |
| Campaign to the right clients | "Draft a text campaign for clients who booked color in the last 3 months and show me the list first." | Monthly |
| Commission and booth rent | "Total each stylist's services, product sales and tips last week for payroll and commission." | Weekly |
| New clients to your CRM | "Add this week's new clients to GoHighLevel with phone, email and first service." | Your own endpoint, called from GoHighLevel or Zapier |
| Import from Square or Vagaro | "Import the clients and services in this export from Square into GlossGenius. Show me before you save." | Once |
| Leaving GlossGenius | "Download my clients, appointments, transactions and notes before I move to another app." | Once |

Your AI asks you before it sends, books or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own GlossGenius API, built with Cotlet

GlossGenius gives you no API and no Zapier app. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, QuickBooks, GoHighLevel, Mailchimp, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `appointments-for-day` | appointments for a date with client, service, staff and price |
| `lapsed-clients` | clients with no booking for the days you name, with their last service |
| `sales-for-period` | sales, card fees, tips and refunds for a period |
| `clients-export` | clients with contact details, birthday and notes |
| `no-shows` | no-shows and late cancellations in a period, with the fee that applies |
| `staff-totals` | services, product sales and tips per staff member for a period |
| `add-client` | adds a client with phone, email and a note (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/appointments-for-day \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=glossgenius

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to GlossGenius once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its GlossGenius tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"glossgenius":{"command":"uvx","args":["glossgenius-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t glossgenius-mcp .
docker run -i --rm -e COTLET_API_KEY glossgenius-mcp
```

Tools: `glossgenius_guide`, `glossgenius_status`, `glossgenius_open`, `glossgenius_read`, `glossgenius_click`, `glossgenius_type`, `glossgenius_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install glossgenius-mcp        # or run it once: uvx glossgenius-mcp connect
glossgenius-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 glossgenius_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 glossgenius_agent.py status    # is GlossGenius ready in your Cotlet.dev account
python3 glossgenius_agent.py guide     # GlossGenius screens and sign-in link
python3 glossgenius_agent.py read      # open GlossGenius, read the page, close the browser
python3 glossgenius_agent.py tools     # list Cotlet.dev tools
python3 glossgenius_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from GlossGenius beauty pros
**Does GlossGenius have an API or a Zapier app?**

No. GlossGenius has no public API and no Zapier app (checked 23 Nov 2026). With Cotlet you build your own endpoints in your signed-in GlossGenius account and call them from Zapier, Make, n8n or Google Sheets.

**How do I connect GlossGenius to QuickBooks?**

GlossGenius's help center says it has no direct integration with accounting tools. Your AI downloads the month's sales, card fees, tips and expenses into one spreadsheet that your bookkeeper or QuickBooks import can take.

**Is there an official GlossGenius MCP server or ChatGPT app?**

No. GlossGenius's own AI tools work inside GlossGenius. Cotlet is an unofficial MCP server for the ChatGPT and Claude apps and any MCP client.

**Can ChatGPT or Claude tell me which GlossGenius clients have not rebooked?**

Yes. Your AI reads your appointments and lists clients with no booking for the days you choose, with their last service, and drafts a message for each.

**How do I export my GlossGenius client list with notes?**

GlossGenius's own export is a CSV without notes. Your AI reads each client's notes from the screens your login opens and adds them to the spreadsheet.

**How do I send GlossGenius clients to GoHighLevel or Mailchimp?**

Build an endpoint with Cotlet that returns new clients, and call it from GoHighLevel, Mailchimp, Zapier or Make on a schedule.

**Can AI fill last-minute openings from my GlossGenius waitlist?**

It lists waitlist clients who want the service in the open slot and drafts a text to the first one. Nothing goes out until you say yes.

**How do I move my clients and calendar out of GlossGenius?**

Your AI downloads clients, appointments, transactions and notes from the screens your login opens, so you keep everything when you switch.

## Find it on

- [GlossGenius MCP server on Cotlet.dev](https://cotlet.dev/integrations/glossgenius-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=glossgenius&utm_content=find)
- [GlossGenius API with Cotlet](https://cotlet.dev/integrations/api/glossgenius?utm_source=github&utm_medium=readme&utm_campaign=glossgenius&utm_content=find)
- [Does GlossGenius have an API or MCP server?](https://cotlet.dev/api-mcp-status/glossgenius?utm_source=github&utm_medium=readme&utm_campaign=glossgenius&utm_content=find)
- [PyPI package glossgenius-mcp](https://pypi.org/project/glossgenius-mcp/)

## More beauty and wellness apps on Cotlet

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Squire MCP](https://github.com/cotlet-connect/squire-mcp)
- [StyleSeat MCP](https://github.com/cotlet-connect/styleseat-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
