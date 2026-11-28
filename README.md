# Joist API integration and MCP server: connect Joist to ChatGPT and Claude

<!-- mcp-name: dev.cotlet/joist -->

**Yes, ChatGPT, Claude and other AI agents can work in your Joist account.** That includes Cursor, Codex, OpenClaw and any MCP client, plus automations in n8n, Make and Zapier. Ask in plain words, and the AI creates customers, writes estimates, turns them into invoices, records payments and lists what is unpaid. It shows you what it will do first and sends nothing to other people until you say so.

As of November 2026, this repo is the missing piece: 20 Joist tools for AI assistants and scripts.

## What you can ask

> *Write an estimate for Maple Street Dental: 120 sq ft of drywall repair at $4.50 and two coats of paint for $380, 7.25% tax, valid 30 days.*
>
> *Which approved estimates have no invoice yet? Generate the invoices and show me before you send any.*
>
> *Record the $390.93 check from Maple Street Dental on invoice 1042, dated yesterday.*
>
> *List overdue invoices, oldest first, and draft a short reminder for each.*
>
> *What did I take in last month, and how much sales tax did I collect?*

## Two ways to get it

| | [Ready to use, at Cotlet](https://cotlet.dev/integrations/joist-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=two-ways) | Run it yourself, this repo |
|---|---|---|
| For | contractors and trades business owners | developers |
| Setup | sign in to Joist once, about 5 minutes, nothing to install | Python and a terminal |
| Works in | ChatGPT and Claude apps, on your phone too, Cursor, Codex, OpenClaw, any MCP client, n8n, Make, Zapier, your own API endpoints (Custom API) | Claude Code, Claude Desktop, Cursor, Codex on your computer |
| Runs | 24/7, your computer can be off | while your computer is on |
| Price | 7 days free, no card | free |

Cotlet is best for contractors and trades business owners who want ChatGPT, Claude or another AI agent to work in Joist for them, with nothing to install.

**[Start free at cotlet.dev →](https://cotlet.dev/signup?app=joist&utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=top-button)**

## What contractors ask their AI to do in Joist

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Estimates from a description | "Write an estimate for repainting a 3-bedroom interior from my notes and save it as a draft. Show me first." | When a job comes in |
| Invoices from notes or photos | "Turn these job notes into invoice line items for the Smith job and save the invoice as a draft." | After each job |
| Unpaid invoices | "List unpaid invoices older than 14 days, total them per client and draft a reminder for each. Send nothing yet." | Weekly |
| Estimate follow-ups | "Which estimates sent this month have no answer? Draft a short follow-up for each." | Weekly |
| Find everything for one client | "Find every estimate and invoice for 42 Oak Street, newest first." | When a client calls |
| QuickBooks gaps | "List this month's Joist invoices that are not in QuickBooks, including the ones still marked Draft." | Before month end |
| Full export with line items | "Export all estimates and invoices from this year with their line items to a spreadsheet." | Monthly |
| Saved items export | "Export my saved items and prices to a spreadsheet." | When prices change |
| Clients from a spreadsheet | "Import the clients in this spreadsheet into Joist. Show me before you save." | Once |
| Estimate versions | "Save a copy of this estimate's lines before I change it, so I can compare later." | Before each change |
| Leaving Joist | "Download all clients, items, estimates and invoices before I move to another app." | Once |

Your AI asks you before it sends an estimate or invoice, or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Joist API, built with Cotlet (hosted)

Joist gives you no public API. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, GoHighLevel, QuickBooks, n8n, Make, Zapier, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `unpaid-invoices` | client, invoice number, total, amount due and days overdue |
| `open-estimates` | estimates with no answer, with client, total and date sent |
| `client-history` | every estimate and invoice for a client or address |
| `invoices-export` | invoices with line items for a period |
| `estimates-export` | estimates with line items for a period |
| `saved-items` | saved items with price and description |
| `not-in-quickbooks` | invoices of a period that are still Draft or not synced |
| `draft-estimate` | saves a draft estimate from the lines you send (writes only after you allow it) |
| `add-client` | adds a client with name, phone, email and address (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/unpaid-invoices \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=joist

## Find it on Cotlet.dev

- [Joist MCP server on Cotlet.dev](https://cotlet.dev/integrations/joist-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=old-repo)

## What you can ask your AI to do in Joist

These are real jobs Joist users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Joist account.

### QuickBooks and your books

#### Why are some of my Joist invoices missing in QuickBooks, and how do I get them in?

Partly. Joist's QuickBooks Sync copies issued estimates and invoices to QuickBooks Online once a night, one way, and does not sync payments. With Cotlet, your agent compares your Joist invoices with QuickBooks, both signed in in your Cloud Browser, and lists the missing ones. Nothing is entered until you say yes.

Ask your agent: "List Joist invoices from the last 30 days that are not in QuickBooks Online, with number, client and total. Enter nothing yet."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every week from n8n, Make or a script to catch missing invoices early.

#### Does Joist work with QuickBooks Desktop or Enterprise, or only QuickBooks Online?

Not on its own. Joist's QuickBooks Sync copies to QuickBooks Online only. QuickBooks Desktop is a program on your computer, so Cotlet's Cloud Browser cannot work in it. Your agent can read your Joist invoices into a spreadsheet that your bookkeeper imports into Desktop.

Ask your agent: "Read my Joist invoices for last month and put them in one spreadsheet with number, client, date, subtotal, tax and total for my bookkeeper."

#### Can I send my Joist estimates and invoices to my bookkeeper or Google Sheets automatically every month?

Yes. Joist has no Zapier app and its own export is one CSV a month by hand. With Cotlet, your agent reads the month's estimates and invoices in your signed-in Joist account and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Add last month's Joist invoices and estimates to my Google Sheet, one row each with client, number, total and paid amount."

As an API endpoint: Yes. Save the monthly read as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier to fill the sheet or email your bookkeeper.

### Exports and imports

#### How do I export all my Joist estimates and invoices with the line items, not only the monthly totals?

Yes. Joist's own export is one CSV per month with totals, tax and dates but no line items. With Cotlet, your agent opens each estimate and invoice in your signed-in Joist account and saves every line item to one file you keep.

Ask your agent: "Open every Joist invoice from this year and save one CSV with a row per line item: invoice number, client, item, quantity, price and total."

As an API endpoint: Yes. Do the export once with your agent in Cotlet and save it as an endpoint, then call it from n8n, Make or a script when you need a fresh copy.

#### How do I export my saved items (price list) from Joist?

Yes. Joist's help centre shows no export for saved items. With Cotlet, your agent opens the Items page in your signed-in Joist account and saves each item with its name, description, price and unit as a CSV.

Ask your agent: "Read all my saved items in Joist and give me one CSV with name, description, price and unit."

#### How do I import my client list into Joist from Excel, Outlook or QuickBooks?

Partly. Joist imports clients from a CSV file on the web, or from your phone's address book, on its own. With Cotlet, your agent can also add clients one by one from an Outlook or QuickBooks list, or add saved items. Nothing is created until you say yes.

Ask your agent: "Take the clients in this spreadsheet and add each to Joist with name, email, phone and address. Show me the first five before you start."

#### How do I move everything from Joist to Jobber or another app without retyping clients, items and old invoices?

Partly. Joist exports totals by month only, with no line items. With Cotlet, your agent reads clients, items and invoices in Joist and adds them in Jobber, both signed in in your Cloud Browser. It works one record at a time, so a long history takes a while. Nothing is created until you say yes.

Ask your agent: "Read my Joist clients and saved items and add them to Jobber. Show me the first five clients before you start."

### Estimates and job notes

#### Can ChatGPT or Claude write a full Joist estimate from my description of the job, so I only paste it in?

Partly. Joist has its own AI Estimate that drafts from a description. With Cotlet, ChatGPT or Claude writes the estimate in your chat, using your saved Joist items and rates, and fills it in as a draft in your signed-in account. Nothing is sent until you say yes.

Ask your agent: "Make a Joist estimate for the Whitfield kitchen: 120 sq ft of drywall repair at my saved rate, 7.25% tax, 25% deposit. Do not send it."

As an API endpoint: Yes. Save the estimate step as an endpoint in Cotlet and call it from n8n, Make or a script with the job description as input.

#### Can an AI turn my voice note or job photos into the line items of a Joist invoice?

Partly. Joist's AI Invoice drafts from a description you give it. With Cotlet, ChatGPT or Claude turns your dictated note or job photos into line items and enters them in a draft invoice in your Joist account. Photos are not attached to the invoice. Nothing is sent until you say yes.

Ask your agent: "Turn this note about today's job into line items and enter them as a draft Joist invoice for Mark Ruiz. Do not send it."

#### Can AI compare the versions of an estimate I sent to a client when Joist does not keep history?

Not on its own. Joist's help centre shows no version history for estimates. With Cotlet, your agent can compare the current estimate in your signed-in Joist account with an earlier copy you give it, such as an emailed PDF, and list every changed line. It cannot see versions Joist did not keep.

Ask your agent: "Compare the current Joist estimate for the Henderson family with this earlier PDF and list every line that changed."

#### How do I add a job or project name to Joist estimates and invoices and find them again later?

Partly. Joist has no job name field. Its staff say users work around it with the document title or notes. With Cotlet, your agent adds the job name to the title or notes of each estimate and invoice in your account, so you can search for it later. Nothing changes until you say yes.

Ask your agent: "Add the job name Oak Street Deck to the title of every Joist estimate and invoice for the Oak Ridge HOA. Show me the list first."

#### Can AI find all estimates and invoices for one client or address in Joist, since search is weak?

Yes. With Cotlet, your agent opens the Estimates, Invoices and Clients pages in your signed-in Joist account, collects every document for one client or address and gives you one list with number, date, total and status.

Ask your agent: "Find every Joist estimate and invoice for the Henderson family or for 14 Oak Street and list them with number, date, total and status."

As an API endpoint: Yes. Save the search as an endpoint in Cotlet that takes a client name or address and returns the documents as JSON, then call it from n8n, Make or a script.

### Leads and follow-ups

#### How do I connect Joist to GoHighLevel so a new lead becomes an estimate without retyping the customer?

Yes. Joist has no Zapier app or API. With Cotlet, your agent reads new leads in GoHighLevel, adds each as a client in Joist and starts a draft estimate, both signed in in your Cloud Browser. Nothing is created until you say yes.

Ask your agent: "Take today's new GoHighLevel leads, add each to Joist as a client and start a draft estimate with the job they asked about."

As an API endpoint: Yes. Save the lead-to-client step as an endpoint in Cotlet and call it from n8n or Make whenever GoHighLevel gets a new lead.

#### Can an AI answer my missed calls and turn them into Joist estimates or clients?

Partly. Joist's AI Receptionist add-on answers missed calls and captures leads on its own. Cotlet does not answer calls. With Cotlet, your agent takes the leads you give it, adds each as a client in your Joist account and starts a draft estimate. Nothing is created until you say yes.

Ask your agent: "Take these missed-call leads, add each to Joist as a client with phone and job, and start a draft estimate for each."

As an API endpoint: Yes. Save the lead step as an endpoint in Cotlet and call it from n8n or Make whenever your phone tool logs a new lead.

#### Can I connect Joist to my email or text tool so customers get automatic follow-ups after I send an estimate?

Partly. Joist has no Zapier app for follow-up emails. With Cotlet, your agent lists the estimates you sent that have no answer, drafts a follow-up for each client and can send it from your signed-in Gmail. Cotlet does not send texts itself. Nothing is sent until you say yes.

Ask your agent: "List Joist estimates sent more than 5 days ago with no answer and draft a short follow-up email for each client."

As an API endpoint: Yes. Save the open-estimate list as an endpoint in Cotlet and call it every two days from n8n, Make or Zapier to send the follow-ups.

#### How do I stop my customer's email from blocking my Joist estimate link, or make sure the email arrived?

Partly. Joist shows whether a client viewed or signed an estimate, and its help centre has a guide for emails that do not arrive. With Cotlet, your agent lists the sent estimates still not viewed and drafts a message for each client, so you can send the link from your own email. Nothing is sent until you say yes.

Ask your agent: "List Joist estimates sent in the last week that the client has not viewed and draft a short message with the link for each."

### Getting paid

#### Can an AI agent chase my unpaid Joist invoices and message the customer for me?

Yes. Joist can send auto-reminders on its own. With Cotlet, your agent lists the overdue invoices in your signed-in Joist account with the balance left, oldest first, and drafts a reminder for each client, including one client with many invoices. Nothing is sent until you say yes.

Ask your agent: "List overdue Joist invoices with the balance left, oldest first, grouped by client, and draft one reminder per client. Send nothing yet."

As an API endpoint: Yes. Save the overdue list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it by email or Slack.

#### How do I set up deposits, payment schedules or recurring invoices in Joist for repeat customers?

Partly. Joist has deposits and payment schedules on estimates and invoices on its own, and its help centre shows no recurring invoice. With Cotlet, your agent sets the deposit or schedule on each document, and on a date you give it, copies last month's invoice for a repeat customer as a draft. Nothing is sent until you say yes.

Ask your agent: "Copy last month's Joist invoice for Oak Ridge HOA as a new draft with today's date. Do not send it."

As an API endpoint: Yes. Save the copy step as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### How do I stop PayPal fee surprises in Joist and get past the card limit my clients hit?

Not on its own. Fees and card limits come from PayPal and Stripe, and Cotlet cannot change your payment settings. With Cotlet, your agent reads this year's payments in your signed-in Joist account and lists each with its method, so you see which invoices came through which route.

Ask your agent: "List this year's payments on my Joist invoices with invoice number, client, amount and payment method, grouped by method."

### Calendar and plan

#### Can I show my Joist jobs on Google Calendar or sync them to my crew's phones?

Partly. Joist has job scheduling on its Run plan, and its help centre shows no Google Calendar sync. With Cotlet, your agent reads your scheduled jobs and invoice due dates in Joist and adds them as events to your Google Calendar, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Add my Joist jobs and invoice due dates for the next month to my Google Calendar, one event each with client name."

As an API endpoint: Yes. Save the schedule read as an endpoint in Cotlet and call it daily from n8n or Make to update Google Calendar.

#### How do I cancel or downgrade my Joist plan after the price increase, and what do I lose?

Not on its own. Plans and cancelling are set in Joist's own plan settings, and Cotlet does not change your subscription. Before you downgrade, your agent can save your estimates, invoices, clients and items to files you keep, so you can see what you would lose.

Ask your agent: "Save all my Joist clients, saved items, estimates and invoices to separate CSV files before I downgrade my plan."

## Run it yourself

A **Joist API** and a **Joist MCP server** you run on your own computer, in Python, on the session of your own Google Chrome. All 20 Joist tools we run in production at [Cotlet](https://cotlet.dev/integrations/joist-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=intro): clients, saved items and tax rates, estimates, invoices from estimates, estimate and invoice email, recorded payments, the monthly CSV export and the Reports page.

Joist has no public API, no webhooks and no official MCP server. Its only link out is QuickBooks Sync on Joist Pro, which copies estimates and invoices one way, once a night, without payments. This repo gives you:

- **MCP server** for Claude Code, Claude Desktop, Cursor, Codex and any MCP client, over stdio or HTTP. [Setup](#mcp-server)
- **REST API** on `http://127.0.0.1:8787/api/v1/joist`, with OpenAPI docs at `/docs`. [Setup](#rest-api-local-this-repo)
- **Python**: `call("list_invoices", view="overdue")`, plus 9 ready scripts in [`examples/`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/).

Free for your own use, your own business included ([license](#license)).

[![Joist MCP server](https://img.shields.io/badge/Joist%20MCP-20%20tools-6d4aef)](#all-20-tools)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-141318)](#requirements)
[![License: Elastic 2.0](https://img.shields.io/badge/license-Elastic%202.0-141318)](https://github.com/cotletdev/joist-api-mcp-server/blob/main/LICENSE)

Also on Odel: https://odel.app/modules/cotlet/joist and mcpbeat: https://mcpbeat.com/mcp-servers/cotlet/joist/

```bash
uv tool install joist-api-mcp                  # or: pip install joist-api-mcp
joist-mcp connect                                  # reads your Joist session from Chrome
joist-mcp call list_invoices view=overdue
claude mcp add joist -- uvx joist-api-mcp mcp
```

## Contents

- [Questions from Joist users](#questions-from-joist-users)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install](#install)
- [Connect your Chrome](#connect-your-chrome)
- [MCP server](#mcp-server)
- [REST API](#rest-api-local-this-repo)
- [Python and the example scripts](#python-and-the-example-scripts)
- [All 20 tools](#all-20-tools)
- [Configuration](#configuration)
- [Security and your Joist account](#security-and-your-joist-account)
- [Errors](#errors)
- [Self-hosted or hosted](#self-hosted-or-hosted)
- [FAQ](#faq)
- [License](#license)

## Questions from Joist users

**Does Joist connect to ChatGPT or Claude?**

Not from Joist. Its own AI tools work inside Joist. With Cotlet, ChatGPT and Claude work in your own Joist account and read your estimates, invoices and clients.

**Is there a Joist app in Zapier or Make?**

No. Joist has no Zapier app and no public API. With Cotlet you build your own Joist endpoints, such as `unpaid-invoices` or `invoices-export`, and call them from Zapier, Make or n8n.

**How do I connect Joist to GoHighLevel?**

Call your own `add-client` or `draft-estimate` endpoint from a GoHighLevel workflow, so a new lead becomes a Joist client or a draft estimate without retyping.

**Why are some Joist invoices missing in QuickBooks?**

Invoices sent as a PDF can stay marked Draft and then do not sync. Your AI lists the invoices of a month that are still Draft or missing in QuickBooks, so you fix them in one go.

**How do I export all Joist estimates and invoices with line items?**

Joist's own export is a monthly CSV without line items. Your AI opens each estimate and invoice and builds one spreadsheet with every line, or your `invoices-export` endpoint does it on a schedule.

**Can ChatGPT write a full Joist estimate from my description?**

Yes. Describe the job or paste your notes, and your AI saves a draft estimate with line items. You check it and send it from Joist.

**Can an AI chase my unpaid Joist invoices?**

Your AI lists the unpaid invoices and drafts a message for each client, and sends nothing until you say yes.

**Can AI find all estimates for one client when Joist search is weak?**

Yes. It looks through your estimates and invoices and lists everything for the client or address you name.

**How do I move everything from Joist to another app?**

Your AI downloads clients, saved items, estimates and invoices with line items as spreadsheets, ready to import into the next app.

**Is Cotlet affiliated with Joist?**

No. Cotlet is independent and not affiliated with Joist.

**Does Joist have an API?**
No. Joist publishes no API, developer docs or webhooks (checked 26 Oct 2026). QuickBooks Sync on Joist Pro copies issued estimates and invoices to QuickBooks Online once a night, one way and without payments, and the web app exports a monthly CSV without line items. This repo and [Cotlet](https://cotlet.dev/integrations/joist-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=faq-api) give you 20 Joist tools as a REST API and an MCP server.

**Can I get a Joist API key?**
Not from Joist for your own account. With Cotlet you get your own API key that works with your Joist account, for scripts, n8n, Make, Zapier or any HTTP client. This repo needs no key: it runs on your computer, on your own Joist session.

**Is there an official ChatGPT integration for Joist?**
No. Joist has no official ChatGPT or Claude connector. Cotlet is an unofficial one that works today, in the ChatGPT and Claude apps and in any AI agent that takes an MCP server.

**How do I connect Joist to ChatGPT?**
Sign up at [cotlet.dev](https://cotlet.dev/signup?app=joist&utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=faq-chatgpt), sign in to Joist once in your Cloud Browser there, and add Cotlet to ChatGPT, following the steps in your account. Then ask ChatGPT about your Joist like you would ask an assistant. ChatGPT needs a server on the internet, so this repo alone, running on your computer, does not connect to ChatGPT.

**Can ChatGPT create estimates and invoices in Joist?**
Yes, with Cotlet. Give it your notes, and it writes the estimate with line items, turns an approved estimate into an invoice and records the payment. It sends nothing to your client without your OK.

**Can I automate Joist with Zapier, Make or n8n?**
Joist has no Zapier or Make app. With Cotlet, n8n, Make and Zapier can create clients, estimates and invoices in Joist, for example from a web form or an email.

**Can I use it from my phone?**
Yes, with Cotlet: once it is set up, the ChatGPT and Claude apps on your phone can use Joist for you.

**Do I need to be technical?**
For Cotlet, no: you sign in to Joist and add Cotlet to ChatGPT or Claude, with step-by-step instructions in your account. This repo is for people who are fine with Python and a terminal.

**Is my Joist account safe?**
Yes. Neither Cotlet nor this repo sees or stores your Joist password. You sign in yourself, the way you always do, and the AI works on that signed-in session. Anything that reaches other people asks for your OK first: in Cotlet by default, here through your MCP client.

**Is it free?**
This repo is free, also in your own business. Cotlet is free for 7 days with no card, then one-time credit packs from $29, no subscription. [Pricing](https://cotlet.dev/pricing?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=faq-price).

**I manage Joist for several accounts or clients. Does that work?**
Yes, with Cotlet. Each Joist login gets its own connection. Write to [contact@cotlet.dev](mailto:contact@cotlet.dev) and tell us how many accounts you manage.

## How it works

```text
AI agent (MCP) / script (REST, Python) ──▶ joist-mcp on your computer ──your Joist session──▶ joistapp.com
                                                  ▲
                         joist-mcp connect ───────┘ reads it once from your Chrome (DevTools Protocol)
```

1. You sign in to Joist on the web at pro.joistapp.com in your own Chrome, the way you always do.
2. `joist-mcp connect` attaches to that Chrome through the Chrome DevTools Protocol, reads the joistapp.com cookies and your browser's time zone, and saves them to `~/.config/joist-api-mcp/session.json`, readable by your user only. It never sees or stores your password.
3. Every tool call is a request to the endpoints the Joist web app calls (`gateway.prd.joistapp.com`), with the token from the `auth:production` cookie, sent with [curl_cffi](https://github.com/lexiforest/curl_cffi), which copies Chrome's TLS fingerprint. No headless browser runs.

Dates such as "today" and an estimate's last valid day follow the time zone of the Chrome you connected.

## Requirements

- Python 3.11 or newer.
- Google Chrome 144 or newer, signed in at pro.joistapp.com. Any Chrome or Chromium works with a [debugging port](#option-b-a-chrome-with-a-debugging-port).
- macOS, Linux or Windows.
- A Joist account. A Joist company has one user, so the tools act as that user. `get_report` reads the Reports page, which Joist sells on Elite and opens during the 14-day trial. Everything else works on Pro.

## Install

From [PyPI](https://pypi.org/project/joist-api-mcp/):

```bash
uv tool install joist-api-mcp       # or: pipx install joist-api-mcp, or: pip install joist-api-mcp
joist-mcp --version
```

MCP clients can also run it with no install: `uvx joist-api-mcp mcp`.

From source:

```bash
git clone https://github.com/cotletdev/joist-api-mcp-server.git
cd joist-api-mcp-server
python3 -m venv .venv
. .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -e .
joist-mcp --version
```

With [uv](https://docs.astral.sh/uv/): `uv venv && uv pip install -e .`, then `uv run joist-mcp ...`.

Setting it up with an AI agent (Claude Code, Codex, Cursor)? Open it in this folder and ask it to set up the repo: [`AGENTS.md`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/AGENTS.md) tells it every step, and it asks you only for the steps in Chrome.

To update: `uv tool upgrade joist-api-mcp` (or `pip install -U joist-api-mcp`), from source `git pull && pip install -e .`. We copy every change of the hosted Joist tools into this repo.

## Connect your Chrome

### Option A: your everyday Chrome (recommended)

1. Open `chrome://inspect/#remote-debugging` in Chrome and switch **remote debugging** on. Chrome then accepts DevTools connections from programs on this computer, and asks you before each one.
2. Make sure you are signed in at [pro.joistapp.com](https://pro.joistapp.com).
3. Run:

   ```bash
   joist-mcp connect
   ```

4. Chrome asks whether to allow the connection. Click **Allow**.

```text
Saved 35 Joist cookies to /Users/you/.config/joist-api-mcp/session.json
Signed in to Joist as Sam Rivera
```

You can switch remote debugging off again afterwards. Leave it on if you want the server to pick up a new session by itself after Joist signs you out.

`connect` looks for Chrome's `DevToolsActivePort` file in the default profile folder. For Chrome Beta, Canary or a custom profile folder, pass `--profile-dir "<folder>"`.

### Option B: a Chrome with a debugging port

Chrome does not open a debugging port on your default profile, so start a separate one, sign in to Joist there once, and connect to it:

```bash
# macOS
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9222 --user-data-dir="$HOME/.chrome-joist"
# Linux
google-chrome --remote-debugging-port=9222 --user-data-dir="$HOME/.chrome-joist"
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%USERPROFILE%\.chrome-joist"

joist-mcp connect --cdp http://127.0.0.1:9222
```

`--cdp` also takes a `ws://` DevTools URL, for example of a Chrome on another machine reached over an SSH tunnel.

### Option C: paste the cookie by hand

For a server with no Chrome: in Chrome open DevTools on pro.joistapp.com, **Application > Cookies > https://pro.joistapp.com**, copy the value of `auth%3Aproduction` (it looks like `1234567%3Aabc...`), then:

```bash
joist-mcp connect --token          # paste it, input is hidden
# or, without a session file:
export JOIST_AUTH_TOKEN=...
```

A pasted token is not refreshed on its own, and dates then use this computer's time zone. Paste a new one when Joist signs you out.

Check the session at any time:

```bash
joist-mcp status
```

## MCP server

The MCP server lists every tool with its input schema, a description written for agents, and hints: read tools are marked read-only, and tools that email a client, record a payment or delete are marked so your client asks before running them.

### Claude Code

```bash
claude mcp add joist -- uvx joist-api-mcp mcp
# read only:
claude mcp add joist -- uvx joist-api-mcp mcp --read-only
```

### Claude Desktop

`~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "joist": {
      "command": "uvx",
      "args": ["joist-api-mcp", "mcp"]
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json`, the same block as Claude Desktop. A ready copy is in [`mcp.json`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/mcp.json).

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.joist]
command = "uvx"
args = ["joist-api-mcp", "mcp"]
```

### Over HTTP

`joist-mcp serve` also serves MCP over streamable HTTP at `http://127.0.0.1:8787/mcp`, for clients that take a URL:

```bash
joist-mcp serve
claude mcp add --transport http joist http://127.0.0.1:8787/mcp
```

Then ask your agent things like:

> *Write an estimate for Maple Street Dental: 120 sq ft of drywall repair at $4.50 and two coats of paint for $380, 7.25% tax, valid 30 days.*
>
> *Which approved estimates have no invoice yet? Generate the invoices and show me before you send any.*
>
> *Record the $390.93 check from Maple Street Dental on invoice 1042, dated yesterday.*
>
> *List overdue invoices, oldest first, and draft a short reminder for each.*
>
> *What did I take in last month, and how much sales tax did I collect?*

## REST API (local, this repo)

```bash
joist-mcp serve                    # http://127.0.0.1:8787, MCP at /mcp, docs at /docs
```

Each tool has its own route under `/api/v1/joist`, the same paths as the hosted API at cotlet.dev, so code written against one works with the other. Path parts and the query string are arguments, and a JSON body adds the rest.

```bash
curl 'http://127.0.0.1:8787/api/v1/joist/clients?search=dental'
curl 'http://127.0.0.1:8787/api/v1/joist/invoices?view=overdue'
curl -X POST http://127.0.0.1:8787/api/v1/joist/clients/56285802/estimates \
  -H 'Content-Type: application/json' \
  -d '{"line_items": [{"name": "Drywall repair (per sq ft)", "quantity": 120, "rate": 4.5}], "tax_rate": 7.25}'
```

Any tool by name, body as its arguments:

```bash
curl -X POST http://127.0.0.1:8787/api/v1/joist/tools/get_report -d '{"report": "revenue", "from": "2026-10-01", "to": "2026-10-31"}'
```

- `GET /api/v1/joist/tools`: every tool with its route, input schema and an example answer.
- `GET /docs`: interactive OpenAPI docs, `GET /openapi.json` the schema, for n8n, Postman or a generated client.
- Answers are JSON. Lists return `next_cursor`; pass it back as `cursor` for the next page.

The server listens on `127.0.0.1` only. To reach it from another device of yours, set a token, and every request then needs `Authorization: Bearer <token>`:

```bash
JOIST_MCP_TOKEN=$(openssl rand -hex 24) joist-mcp serve --host 0.0.0.0
```

## Python and the example scripts

Straight from Python, no server needed:

```python
from joist_api_mcp import call
from joist_api_mcp.scripting import paginate, write_rows

overdue = list(paginate("list_invoices", {"view": "overdue"}, "invoices"))
write_rows(overdue, "overdue.csv")
client = call("list_clients", search="Maple Street")["clients"][0]
call("create_estimate", client_id=client["client_id"], line_items=[{"name": "Deck stain", "rate": 650}])
```

Or one tool from the shell: `joist-mcp call list_estimates approval=pending`, or with a JSON object.

Ready scripts in [`examples/`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/). Each prints JSON, takes `--out file.csv` or `--out file.json` where it makes sense, and `--help`. The ones that write show what they would do first:

| Script | What it does |
|---|---|
| [`export_clients.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/export_clients.py) | Clients to CSV or JSON: name, email, phone, address, notes, last payment. `--search`. |
| [`estimate_from_job.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/estimate_from_job.py) | An estimate from a job description: finds the client by name or adds it, lines as `name:quantity:rate`, saved items matched by name. `--dry-run`. |
| [`list_estimates.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/list_estimates.py) | Estimates by approval: pending, approved, declined or all. |
| [`invoice_approved_estimates.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/invoice_approved_estimates.py) | Approved estimates without an invoice. `--convert` makes the invoices, `--send` emails them. |
| [`record_payment.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/record_payment.py) | A check, cash, card or bank transfer payment on an invoice found by its number. |
| [`overdue_invoices.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/overdue_invoices.py) | Overdue invoices with balance due, oldest first. |
| [`remind_overdue.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/remind_overdue.py) | Lists overdue invoices; `--send` emails each one again with your message. `--days`. |
| [`export_month.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/export_month.py) | Joist's monthly invoice or estimate CSV, the file for your accountant. |
| [`monthly_report.py`](https://github.com/cotletdev/joist-api-mcp-server/blob/main/examples/monthly_report.py) | Revenue, invoices, estimates or sales tax for one month, with the total. |

```bash
python examples/overdue_invoices.py --out overdue.csv
python examples/export_month.py --month 2026-10 --out invoices-2026-10.csv
```

On a schedule, cron on your own computer works while it is on: `0 8 * * 1 cd ~/joist-api-mcp-server && .venv/bin/python examples/overdue_invoices.py --out ~/overdue.csv`.

## All 20 tools

Ids come from the list tools: `client_id` from `list_clients`, `estimate_id` from `list_estimates`, `invoice_id` from `list_invoices`. `joist-mcp tools` prints this list, `joist-mcp tools --json` adds the input schemas.

### Clients

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_clients` | read | `GET /clients` | Clients in your account with name, email, phone and address. |
| `get_client` | read | `GET /clients/{client_id}` | One client card: every email and phone, billing and service address, notes and tags. |
| `add_client` | write | `POST /clients` | New client in your Clients list, ready for estimates and invoices. |

### Items and tax rates

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_items` | read | `GET /items` | Saved items from your Items list with rate and description, plus your tax rates. |
| `add_item` | write | `POST /items` | Save a service or material to your Items list. |

### Estimates

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_estimates` | read | `GET /estimates` | Estimates with number, client, total, expiry, status, approval, and whether it was emailed or signed. |
| `get_estimate` | read | `GET /estimates/{estimate_id}` | Full estimate: client, line items, tax, discount, deposit, expiry, approval and signature. |
| `create_estimate` | write | `POST /clients/{client_id}/estimates` | New saved estimate with line items, tax, discount, deposit and expiry. Nothing is sent to the client. |
| `update_estimate` | write | `PATCH /estimates/{estimate_id}` | Change an estimate's lines, tax, discount, deposit, expiry, notes or PO number. Nothing is sent. |
| `delete_estimate` | write | `DELETE /estimates/{estimate_id}` | Delete an estimate for good. |
| `send_estimate` | write | `POST /estimates/{estimate_id}/send` | Email the estimate to the client from Joist with its link and PDF. |
| `convert_estimate_to_invoice` | write | `POST /estimates/{estimate_id}/convert` | Generate an invoice with everything from the estimate. Nothing is sent to the client. |

### Invoices and payments

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `list_invoices` | read | `GET /invoices` | Invoices with client, total, amount paid, balance due, due date and overdue. Active, paid or all. |
| `get_invoice` | read | `GET /invoices/{invoice_id}` | Full invoice: client, line items, tax, discount, deposit, due date, balance and every payment. |
| `create_invoice` | write | `POST /clients/{client_id}/invoices` | New saved invoice for a client without an estimate. Nothing is sent to the client. |
| `delete_invoice` | write | `DELETE /invoices/{invoice_id}` | Delete an invoice that has no payments, for good. |
| `send_invoice` | write | `POST /invoices/{invoice_id}/send` | Email the invoice to the client from Joist with its link and PDF. |
| `record_payment` | write | `POST /invoices/{invoice_id}/payments` | Record a cash, check, credit card or bank transfer payment on an invoice; paid in full moves to Paid. |

### Export and reports

| Tool | Access | REST route | What it does |
|---|---|---|---|
| `export_documents` | read | `GET /documents/export` | Joist's monthly CSV of estimates or invoices: number, client, subtotal, tax, total, dates, payments. |
| `get_report` | read | `GET /reports/{report}` | A Joist report for a date range: revenue, invoices, estimates or sales tax, with the period total. |

Nothing reaches your client until `send_estimate` or `send_invoice`. Creating, converting and changing a document saves it in Joist only. `record_payment` writes down money you already received and charges no card.

Not in this version: editing an invoice after it is made, editing or deleting clients and items, Joist Payments (online card payments), change orders, work orders, jobs and attachments.

Never built, on purpose: your Joist sign-in, email and password, and your Joist plan and billing. Every request passes a guard that refuses changes to sign-in, password and account paths.

## Configuration

| Variable | Default | What it does |
|---|---|---|
| `JOIST_MCP_HOME` | `~/.config/joist-api-mcp` | Folder of `session.json`. |
| `JOIST_AUTH_TOKEN` | | The `auth%3Aproduction` cookie value, instead of `joist-mcp connect`. |
| `JOIST_PROXY` | | Proxy for every request to Joist, e.g. `http://user:pass@host:port`. |
| `JOIST_MCP_READ_ONLY` | | `1` hides and refuses every tool that changes Joist (same as `--read-only`). |
| `JOIST_MCP_TOKEN` | | Bearer token required by `serve`; needed to listen beyond `127.0.0.1`. |
| `JOIST_MCP_HOST`, `JOIST_MCP_PORT` | `127.0.0.1`, `8787` | Address of `serve`. |

## Security and your Joist account

- **Your password never reaches this code.** Only cookies are read, and only those of joistapp.com.
- **The session file is yours.** `session.json` is created with mode 0600. Anyone who has it can act as you in Joist, so keep it out of git and shared folders.
- **Local by default.** `serve` binds to `127.0.0.1` and refuses another address without `JOIST_MCP_TOKEN`.
- **joistapp.com only.** Requests and redirects outside joistapp.com are refused.
- **Read-only mode.** `--read-only` or `JOIST_MCP_READ_ONLY=1` exposes the 9 read tools only.
- **Emails reach real clients.** `send_estimate` and `send_invoice` email your client from Joist under your company name. MCP clients ask before running them. A script does not, so run it without `--send` first.
- **Deletes are for good.** Joist has no trash for a deleted estimate or invoice.

## Errors

The REST API answers `{"error": "<code>", "message": "..."}`. The MCP server returns the same code and message as a tool error.

| Status | Code | What to do |
|---|---|---|
| 401 | `auth_required`, `auth_expired` | No session, or Joist signed you out. Sign in at pro.joistapp.com in Chrome and run `joist-mcp connect`. |
| 403 | `scope_denied` | The server runs read-only. |
| 403 | `target_blocked` | Joist refused the request, or says the account is suspended. Open pro.joistapp.com in Chrome to see why. |
| 422 | `invalid_input` | An argument is missing or wrong, or the id is not in your account; the message says which. |
| 429 | `rate_limited` | Joist is limiting the account. Wait a few minutes. |
| 502 | `target_error` | Joist answered with an error (a report on a plan without Reports, too), or changed its web app. `git pull` for the latest tools, or [open an issue](https://github.com/cotletdev/joist-api-mcp-server/issues). |

## Self-hosted or hosted

| | This repo | [Cotlet, hosted](https://cotlet.dev/integrations/joist-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=compare) |
|---|---|---|
| Tools | the same 20 | the same 20 |
| Runs | on your computer, while it is on | in the cloud, 24/7 |
| Joist session | your Chrome, saved in a local file | your own Cloud Browser in the EU, profile encrypted with AES-256-GCM |
| When Joist changes its web app | `git pull` once we have fixed it | fixed for you, every tool tested daily |
| Approvals | your MCP client asks per call | estimate and invoice email and recorded payments wait for your OK, switchable per tool |
| Works with | MCP clients on your machine, local scripts | Claude.ai and ChatGPT connectors, n8n, Make, Zapier, any HTTP client through your own endpoints (Custom API) |
| Who may use it | you and your own business | you, teams, businesses, agencies |
| Price | free | free 7-day trial, no card; then one-time packs from $29 for 5,000 credits |

On the hosted version a successful call uses 10 credits, failed calls are free, and the Cloud Browser uses 50 credits a day while it has an app enabled for agents. [Full pricing](https://cotlet.dev/pricing).

## FAQ

**Is there a Joist MCP server for Claude, ChatGPT or Cursor?**
Yes, this one runs on your machine: `joist-mcp mcp` for Claude Code, Claude Desktop, Cursor and Codex. ChatGPT and Claude.ai connectors need a public HTTPS URL, which the [hosted Joist MCP server](https://cotlet.dev/integrations/joist-api-mcp-server) gives you.

**Does my client get an email when a tool makes an estimate or invoice?**
No. `create_estimate`, `create_invoice`, `update_estimate` and `convert_estimate_to_invoice` save the document in Joist. Your client gets mail only from `send_estimate` or `send_invoice`, with the subject and message from your Joist settings unless you pass your own.

**Can I export my Joist invoices with line items?**
`get_invoice` and `get_estimate` return every line, tax, discount, deposit and payment of one document. `export_documents` gives Joist's own monthly CSV, which has totals but no lines.

**Which Joist plan do I need?**
The tools do what your plan lets you do in Joist. Pro covers estimates, invoices, clients and payments. Reports (`get_report`) need Elite or the 14-day trial. Joist updates report numbers once a day, so today's payments show up tomorrow.

**Why does it need my Chrome?**
To read your Joist session without your password. Chrome is used once per sign-in, not for each call.

**What happens when Joist signs me out?**
Calls fail with `auth_expired`. With Chrome remote debugging on, the server reads the new session on the next call (click Allow when Chrome asks). Otherwise run `joist-mcp connect` again.

**Can it run on a VPS or in Docker?**
Technically yes, with `JOIST_AUTH_TOKEN` or a `session.json` copied from your computer. Joist then sees your session from a datacenter IP, and in our experience it suspends accounts it does not trust fast. For an always-on setup the hosted version keeps your session in your own Cloud Browser on a fixed IP.

**Will my Joist account get banned?**
Requests carry Chrome's fingerprint and go out one at a time, as you would click. Nobody can promise a platform never acts. Keep to your normal use.

**Can I change the code or offer it to my clients?**
You may change it and use it in your own business. You may not offer it to others as a hosted or managed service. For client work, use [Cotlet](https://cotlet.dev?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=faq-clients) or write to [contact@cotlet.dev](mailto:contact@cotlet.dev).

**A tool broke or I need another one.**
[Open an issue](https://github.com/cotletdev/joist-api-mcp-server/issues) with the tool name and the error message.

## License

[Elastic License 2.0](https://github.com/cotletdev/joist-api-mcp-server/blob/main/LICENSE). In short:

- **Allowed:** using it for yourself and in your own business, free. Changing the code and sharing it under the same license.
- **Not allowed:** offering it to others as a hosted or managed service, removing the license notices, getting around its limits.

---

<p>
  <a href="https://cotlet.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.svg">
      <img src="https://raw.githubusercontent.com/cotletdev/joist-api-mcp-server/main/assets/logo.svg" alt="Cotlet" width="120">
    </picture>
  </a>
</p>

Maintained by [Cotlet](https://cotlet.dev?utm_source=github&utm_medium=readme&utm_campaign=joist&utm_content=footer) ([@cotletdev](https://x.com/cotletdev)). Joist is a trademark of its owner. This project is unofficial and not affiliated with, endorsed or sponsored by Joist.
