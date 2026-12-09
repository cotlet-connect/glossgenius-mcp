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

## What you can ask your AI to do in GlossGenius

These are real jobs GlossGenius users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in GlossGenius account.

### Accounting and tax

#### How do I get my GlossGenius sales, card fees and expenses into QuickBooks without retyping them?

Yes. GlossGenius says it has no accounting integration. With Cotlet, your agent reads the sales and expenses in your GlossGenius account and enters them in QuickBooks, both signed in in your Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Take last month's GlossGenius sales, card fees and expenses and enter them in QuickBooks. Show me the list before you enter anything."

As an API endpoint: Yes. Save the monthly read as an endpoint in Cotlet that returns sales and expenses as JSON, and call it from n8n, Make or Zapier on the first of the month.

#### Can an AI agent pull the GlossGenius reports my accountant needs at month end and export my transactions for taxes?

Yes. GlossGenius has Sales, Sales Tax, Transaction Detail and Expenses reports. With Cotlet, your agent opens your signed-in account, generates the ones you name for the month and saves them as files for your accountant.

Ask your agent: "Generate the GlossGenius Sales, Sales Tax, Transaction Detail and Expenses reports for last month and save each as a file for my accountant."

As an API endpoint: Yes. Save the month-end run as an endpoint in Cotlet and call it from n8n, Make or Zapier on the first of each month.

#### Can AI check why my GlossGenius payout is late and write the support message for me?

Yes. GlossGenius has a standard payment transfer schedule and instant payouts. With Cotlet, your agent reads your payouts and recent sales in the account, shows which payout is behind and drafts the message to GlossGenius support. You send it yourself.

Ask your agent: "Check my GlossGenius payouts against the transfer schedule, tell me which one is late and draft a short message to support with the dates and amounts."

#### How do I connect GlossGenius to Gusto or QuickBooks Payroll to pay my team on commission?

Yes. GlossGenius has built-in payroll and a Commission Earnings report on Gold and Platinum. With Cotlet, an automation reads the report each pay period in the cloud and enters each person's pay in Gusto or QuickBooks Payroll, in the same Cloud Browser. Nothing is submitted until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read this period's GlossGenius Commission Earnings report and fill each stylist's pay into Gusto. Stop before submitting."

As an API endpoint: Yes. Save the commission read as an endpoint in Cotlet that returns pay per person as JSON, and pass it to your payroll tool from n8n or Make.

#### How do I split payments and payroll between booth renters and commission stylists in one GlossGenius account?

Yes. GlossGenius has payroll for 1099 and W2 staff and a Commission Earnings report. With Cotlet, your agent reads each person's sales from your signed-in account and works out the split for renters and commission stylists, as a table or Google Sheet. It changes nothing in GlossGenius.

Ask your agent: "From last month's GlossGenius sales, work out what each commission stylist earns and what each booth renter owes, with the numbers used."

### Clients and rebooking

#### Can ChatGPT or Claude read my GlossGenius sales and tell me which clients have not rebooked in 60 days?

Yes. With Cotlet, ChatGPT or Claude reads your appointments and most valuable clients in the signed-in GlossGenius account and lists clients whose last visit was over 60 days ago with nothing booked, with their last service.

Ask your agent: "List my GlossGenius clients whose last visit was more than 60 days ago and who have nothing booked, with their last service and spend."

As an API endpoint: Yes. Save the lapsed-client list as an endpoint in Cotlet and call it every month from n8n, Make or Zapier.

#### How do I automate review requests and rebooking reminders in GlossGenius?

Yes. GlossGenius sends reminders, rebooking notifications and a Google review request with each receipt on its own. With Cotlet, an automation checks daily in the cloud and sends a personal note to yesterday's finished clients and clients due for a rebook. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List yesterday's GlossGenius clients with a finished service and draft a short thank-you with a Google review request for each."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### How do I connect GlossGenius to GoHighLevel so a Google review request goes out as soon as a client is checked out?

Yes. GlossGenius has no API or Zapier app. With Cotlet, your agent reads today's checked-out clients in GlossGenius and adds them to GoHighLevel, both signed in in your Cloud Browser, so its review request starts. Nothing is added until you say yes.

Ask your agent: "Add today's checked-out GlossGenius clients to GoHighLevel as contacts with name, phone and service, so the review request starts."

As an API endpoint: Yes. Save the checked-out read as an endpoint in Cotlet and call it every hour from n8n or Make to push clients to GoHighLevel.

#### Can AI manage my waitlist and fill last-minute openings in GlossGenius?

Yes. GlossGenius has an automatic waitlist on the Gold plan. With Cotlet, an automation reads tomorrow's calendar every morning in the cloud, finds the gaps, sends an offer to clients who want an earlier slot and books those who accept. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Find tomorrow's open slots in my GlossGenius calendar and draft a short offer for clients who have asked for an earlier time."

As an API endpoint: Yes. Save the gap check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### Can an AI agent send the right GlossGenius intake and consent form to each new client before the first appointment?

Yes. GlossGenius sends its Genius Form with intake questions and waivers after booking on its own. With Cotlet, an automation checks tomorrow's new clients daily in the cloud, finds who has no form on file and sends the form with a reminder. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List tomorrow's new GlossGenius clients who have no completed intake or consent form and draft a short reminder for each."

#### How do I export my full client list with notes from GlossGenius into a spreadsheet?

Yes. GlossGenius's own export gives name, email, phone, birth date and banned status, and leaves out client notes. With Cotlet, your agent opens each client in your signed-in account, copies the notes and gives you one spreadsheet with everything.

Ask your agent: "Export my GlossGenius clients with name, email, phone and client notes into one CSV file."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet and call it from n8n, Make or a script whenever you need a fresh copy.

### Payments and no-shows

#### Can an AI agent chase a no-show fee and retry the card for me when GlossGenius says insufficient funds?

Partly. Cotlet does not charge cards, so the retry stays with you in GlossGenius. With Cotlet, an automation checks every day in the cloud, finds the no-shows and failed charges in your account and sends a polite message to each client. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List my GlossGenius no-shows and failed card charges from the last 14 days and draft a polite message for each client."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can an AI agent write and send my text and email campaigns from GlossGenius to the right clients?

Yes. GlossGenius has its own writing assistant and campaigns filtered by visit and purchase history, with text credits. With Cotlet, your agent builds the campaign in your signed-in account and sends it with the filter and wording you approve. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Draft a text campaign in GlossGenius for clients who visited in the last 90 days and have no booking. Show me the wording and the client count first."

#### How do I get the list of clients who received a marketing campaign out of GlossGenius?

Yes. GlossGenius lets you view a campaign's client list but has no export for it. With Cotlet, your agent opens the campaign in your signed-in account, reads the clients and gives you the list as a spreadsheet.

Ask your agent: "Open my last GlossGenius text campaign, read the list of clients who received it and give me a CSV with name and phone."

### Calendar and other tools

#### Does GlossGenius have an API or a Zapier app? How can I send new clients and bookings to my CRM or a Google Sheet automatically?

Yes. GlossGenius has no public API and no Zapier app. With Cotlet, your agent reads new clients and bookings in your signed-in account and adds them to your Google Sheet or CRM. Nothing is added until you say yes.

Ask your agent: "Add this week's new GlossGenius clients and bookings to my Google Sheet, one row each with name, phone, service and date."

As an API endpoint: Yes. Save the weekly read as an endpoint in Cotlet and call it every day from n8n, Make or Zapier to fill the sheet or your CRM.

#### How do I keep GlossGenius and my Google or iPhone calendar in sync without double bookings?

Yes. GlossGenius has two-way calendar sync under Settings > Preferences for Google, Outlook and iCal. With Cotlet, an automation compares your GlossGenius week with your Google Calendar every hour in the cloud and fixes clashes and missing events. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Compare next week's GlossGenius appointments with my Google Calendar and list any double bookings or missing events."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### How do I connect GlossGenius to Mailchimp or Klaviyo so I can send newsletters with real templates?

Yes. GlossGenius has no Mailchimp or Klaviyo link. With Cotlet, your agent reads your clients and adds them to your Mailchimp or Klaviyo list, both signed in in your Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Add my GlossGenius clients created this month to my Mailchimp audience with name and email."

As an API endpoint: Yes. Save the new-client read as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to update the list.

#### How do I connect an AI phone receptionist like Smith.ai to my GlossGenius calendar?

Yes. GlossGenius sells its own Reception add-on that reads your calendar, services and policies. For Smith.ai, your agent with Cotlet can read your services, hours and policies in GlossGenius and enter them in Smith.ai's setup, signed in to both in the same browser. Nothing is entered until you say yes.

Ask your agent: "Read my GlossGenius services, prices, hours and cancellation policy and write them up so I can enter them in Smith.ai. Change nothing."

### Moving data and stock

#### How do I import my clients, services and past appointments from Vagaro or Square into GlossGenius without doing it by hand?

Yes. GlossGenius's own team does a free data transfer of clients, services, products and appointments. With Cotlet, your agent adds the rest one by one in GlossGenius from your old system or export, then does the whole list on its own. Nothing is created until you say yes.

Ask your agent: "Take the clients in this spreadsheet and add each to GlossGenius with phone and email. Show me the first five before you start."

#### How do I move my calendar and clients out of GlossGenius to another booking app when I leave?

Yes. GlossGenius exports clients as a CSV and its reports cover sales and appointments. With Cotlet, your agent saves them, adds the client notes and upcoming appointments, and enters them in your new booking app, both signed in in your Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Save my GlossGenius clients with notes and my upcoming appointments as files, then show me what to add to my new booking app."

#### How do I track color inventory and product use in GlossGenius and get reorder alerts?

Yes. GlossGenius keeps product quantities under Product > Inventory and updates them with sales. With Cotlet, your agent reads the inventory and the Inventory report and lists products below the level you give it, so you know what to reorder. An automation can send the list every Friday in the cloud.

Ask your agent: "Read my GlossGenius inventory and list every product with fewer than 3 left, with last month's use."

As an API endpoint: Yes. Save the stock check as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get the reorder list.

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
