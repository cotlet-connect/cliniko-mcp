# Cliniko API integration and MCP server: connect Cliniko to ChatGPT, Claude and any AI agent

**Cliniko API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Cliniko account.** Cliniko has no official MCP server and no ChatGPT or Claude app; its REST API needs a developer (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Cliniko account to any AI agent, so you ask in plain words and the AI helps you fill cancelled slots, rebook patients, chase invoices and clear the front desk list.

## What you can ask

> Tomorrow's 10am with Sarah was cancelled. Who on the wait list fits that slot? Draft an SMS to the best three. Send nothing yet.

> List patients seen in the last 60 days who have no future appointment and no recall set. Draft a rebooking SMS for each.

> Which patients did not attend this month? Show practitioner, date and whether a cancellation fee was invoiced.

> List outstanding invoices older than 14 days. Split patients from third parties like insurers and NDIS, and draft a reminder for each.

> Which practitioners still have draft treatment notes from last week? Give me a count per practitioner.

## What physio, chiro and massage clinic owners and receptionists ask their AI to do in Cliniko

From physio, chiro and massage clinic owners and receptionists' posts on Reddit, forums, review sites and the Cliniko help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Fill cancellations from the wait list | "Tomorrow's 10am with Sarah was cancelled. Who on the wait list fits that slot? Draft an SMS to the best three. Send nothing yet." | When you ask |
| Rebook patients with no next appointment | "List patients seen in the last 60 days who have no future appointment and no recall set. Draft a rebooking SMS for each." | Weekly |
| Did not attend list | "Which patients did not attend this month? Show practitioner, date and whether a cancellation fee was invoiced." | Monthly |
| Chase unpaid invoices | "List outstanding invoices older than 14 days. Split patients from third parties like insurers and NDIS, and draft a reminder for each." | Weekly |
| Unfinished treatment notes | "Which practitioners still have draft treatment notes from last week? Give me a count per practitioner." | Weekly |
| Intake forms missing before first visit | "Which new patients booked for tomorrow have not completed their intake form? Draft a reminder for each." | Daily |
| Read SMS replies to reminders | "Read today's SMS replies to appointment reminders. Who wants to cancel or move, and which slots are free for them?" | Daily |
| Reports into a spreadsheet | "Put this month's new patients in a sheet with referral source, postcode and first practitioner." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Cliniko API

Cliniko has an official REST API: any user creates a key in My info after switching on "Allow yourself to create and use API keys", and the key has that user's rights (checked 26 Nov 2026). Docs: https://docs.api.cliniko.com/ . Cotlet.dev needs no API key: your AI agent works in your own signed-in Cliniko account.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Cliniko tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"cliniko":{"command":"uvx","args":["cliniko-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t cliniko-mcp .
docker run -i --rm -e COTLET_API_KEY cliniko-mcp
```

Tools: `cliniko_guide`, `cliniko_status`, `cliniko_open`, `cliniko_read`, `cliniko_click`, `cliniko_type`, `cliniko_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install cliniko-mcp        # or run it once: uvx cliniko-mcp connect
cliniko-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 cliniko_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 cliniko_agent.py status    # is Cliniko ready in your Cotlet.dev account
python3 cliniko_agent.py guide     # Cliniko screens and sign-in link
python3 cliniko_agent.py read      # open Cliniko, read the page, close the browser
python3 cliniko_agent.py tools     # list Cotlet.dev tools
python3 cliniko_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Cliniko

These are real jobs Cliniko users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Cliniko account.

### Cancellations and rebooking

#### Can ChatGPT or Claude fill a cancelled slot from my Cliniko wait list?

Partly. Cliniko keeps the wait list and sends its own SMS. With Cotlet, ChatGPT or Claude reads the wait list and the calendar, finds who fits the freed slot and drafts a text to the best three. Cotlet does not send texts itself, and nothing goes out until you say yes.

Ask your agent: "Tomorrow's 10am with Sarah was cancelled. Check the Cliniko wait list, find who fits that slot and draft a text to the best three. Send nothing."

As an API endpoint: Yes. Save the cancelled-slot check as an endpoint in Cotlet and call it from n8n or Make each time a cancellation comes in.

#### Can AI find Cliniko patients who haven't rebooked and draft a message to them?

Yes. Cliniko's recalls are a list you set per patient, not an automatic message. With Cotlet, your agent lists patients seen in the last 60 days with no future appointment and no recall, and drafts a rebooking text for each. Nothing is sent until you say yes.

Ask your agent: "List Cliniko patients seen in the last 60 days with no future appointment and no recall set. Draft a short rebooking text for each."

As an API endpoint: Yes. Save the patient list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can AI read SMS replies to Cliniko reminders and tell me who wants to reschedule?

Yes. Cliniko shows SMS replies on your dashboard. With Cotlet, your agent reads today's replies, lists who wants to cancel or move, and checks the calendar for free slots that suit each of them. It changes no booking until you say yes.

Ask your agent: "Read today's SMS replies to Cliniko appointment reminders. List who wants to cancel or move and which free slots would suit them."

As an API endpoint: Yes. Save the reply check as an endpoint in Cotlet and call it every afternoon from n8n, Make or a script.

### Attendance, notes and forms

#### How do I get a list of patients who did not attend in Cliniko every month?

Yes. Cliniko's appointment reports show cancellations and visits that did not happen. With Cotlet, your agent reads them for the month and gives you one list with patient, practitioner, date and whether a cancellation fee was invoiced.

Ask your agent: "Which Cliniko patients did not attend this month? Show practitioner, date and whether a cancellation fee was invoiced."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet that returns JSON, and call it on the first of each month from n8n, Make or Zapier.

#### Can ChatGPT tell me which practitioners have draft treatment notes in Cliniko?

Yes. Cliniko has a screen for finding draft treatment notes. With Cotlet, ChatGPT or Claude reads it in your signed-in account and gives you a count of draft notes per practitioner for the week you name.

Ask your agent: "Which Cliniko practitioners still have draft treatment notes from last week? Give me a count per practitioner."

As an API endpoint: Yes. Save the count as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

#### Can AI remind new Cliniko patients to fill in their intake form before the first visit?

Yes. Cliniko sends secure patient forms. With Cotlet, your agent lists new patients booked for tomorrow who have not completed their form and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "Which new Cliniko patients booked for tomorrow have not completed their intake form? Draft a short reminder for each."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier.

### Invoices and spreadsheets

#### Can AI chase unpaid Cliniko invoices, including insurers and NDIS?

Yes. Cliniko has a view of all outstanding invoices. With Cotlet, your agent lists the ones older than 14 days, splits patients from third parties such as insurers and NDIS, and drafts a reminder for each. Cotlet does not collect payments, and nothing is sent until you say yes.

Ask your agent: "List Cliniko outstanding invoices older than 14 days. Split patients from third parties like insurers and NDIS, and draft a reminder for each."

As an API endpoint: Yes. Save the overdue invoice list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I export Cliniko reports to Google Sheets without doing it by hand every week?

Yes. Cliniko has no Zapier app, and its own Xero link pushes invoices and payments. With Cotlet, your agent reads the report in your signed-in Cliniko account, such as new patients with referral source and postcode, and adds the rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Put this month's new Cliniko patients in my Google Sheet with referral source, postcode and first practitioner."

As an API endpoint: Yes. Save the report read as an endpoint in Cotlet that returns JSON, and call it every Friday from n8n, Make or Zapier to fill the sheet.

## Questions from Cliniko users

**Does Cliniko have an API?**

Yes. Cliniko has an official REST API: any user creates a key in My info after switching on "Allow yourself to create and use API keys", and the key has that user's rights; the developer docs are at https://docs.api.cliniko.com/ (checked 26 Nov 2026). Cotlet.dev needs no key: it works in your own signed-in Cliniko account.

**How do I connect Cliniko to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Cliniko once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Cliniko API key.

**Is there a way to use Claude with Cliniko?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Cliniko account.

**Is there a Cliniko MCP server?**

Cliniko has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Cliniko account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I get Cliniko data into Google Sheets or Xero without Zapier?**

Yes. Your AI opens the report or invoice list in your signed-in Cliniko account, reads it and fills your sheet. Cliniko has no Zapier app (checked 26 Nov 2026), so a sheet or Xero step needs either Make or Cotlet.dev.

**Can AI do the front desk admin in my Cliniko account?**

Yes, the parts that follow the screens: wait list, rebooking lists, overdue invoices and intake form reminders. Anything that reaches a patient waits for your OK first.

## Find it on

- [Cliniko on Cotlet.dev](https://cotlet.dev/integrations/mcp/cliniko?utm_source=github&utm_medium=readme&utm_campaign=cliniko&utm_content=find)
- [PyPI package cliniko-mcp](https://pypi.org/project/cliniko-mcp/)
- [Odel](https://odel.app/modules/cotlet/cliniko)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/cliniko/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/cliniko?utm_source=github&utm_medium=readme&utm_campaign=cliniko

Start free: https://cotlet.dev/signup?app=cliniko&utm_source=github&utm_medium=readme&utm_campaign=cliniko
