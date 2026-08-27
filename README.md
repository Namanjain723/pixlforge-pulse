<!-- PixlForge Pulse â€” README -->

<p align="center">
  <img src="assets/github_banner.png" alt="PixlForge Pulse" width="100%">
</p>

<h1 align="center">PixlForge Pulse</h1>
<p align="center"><b>An autonomous AI reporting agent that turns raw marketing data into branded, client-ready reports â€” written, visualized and delivered 24/7.</b><br>
Pulls GA4 Â· Google Ads Â· Shopify â†’ <b>Claude</b> writes the analysis â†’ branded report emailed every Monday.</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-self--hosted-EA4B71?logo=n8n&logoColor=white">
  <img src="https://img.shields.io/badge/Claude_AI-Sonnet_4-D97757?logo=anthropic&logoColor=white">
  <img src="https://img.shields.io/badge/Tailwind_CSS-38BDF8?logo=tailwindcss&logoColor=white">
  <img src="https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/White--Label-Ready-A855F7">
  <img src="https://img.shields.io/badge/License-Portfolio_Demo-6366F1">
</p>

---

## ðŸ“Œ Overview

Marketing agencies and freelancers lose **hours every week** building the same client reports by hand â€”
exporting GA4, screenshotting ad dashboards, writing the "what it means" summary, formatting a deck, sending the email.

**PixlForge Pulse** is the client-facing half of an AI reporting system. A self-hosted **n8n** workflow pulls the
data and orchestrates the integrations; [Anthropic **Claude**](https://www.anthropic.com) writes the executive
summary, insights and action plan; and this **premium portal** is what the client actually sees â€” a branded,
interactive report that rebuilds itself from the agent's webhook output.

> ðŸ’¡ **The business case:** `4 hrs/report Ã— 6 clients Ã— 4 weeks â‰ˆ 96 hours/month` of reporting work â€” gone.
> The agent runs every Monday at 8 AM and the client gets a better report than you used to build by hand.

<p align="center">
  <img src="assets/thumbnail_main.png" alt="PixlForge Pulse dashboard" width="82%">
</p>

---

## âœ¨ What it does

| | Feature |
|---|---|
| ðŸ§  | **AI executive summaries** â€” Claude reads the week's numbers and writes a sharp, specific summary + 3 insights + an action plan. |
| ðŸ“Š | **Stunning visuals** â€” Chart.js traffic trends, channel ROAS and source breakdowns, all themed to the brand. |
| ðŸ¤ | **Client onboarding portal** â€” business details, target KPIs, OAuth data-source connect and an API-config panel provision a new client's agent in ~3 minutes. |
| ðŸ›°ï¸ | **Live automation monitor** â€” a real-time terminal + n8n pipeline visualization shows the agent fetching, reasoning and sending. Makes the AI *tangible* to buyers. |
| ðŸŽ¨ | **White-label in seconds** â€” change brand name, tagline, support email and accent palette **live**; the entire portal re-skins instantly. Deliver a "custom" build in minutes. |
| ðŸ”Œ | **Webhook-driven** â€” paste your n8n workflow's JSON response and the whole report rebuilds. One `CONFIG.webhookMap` object maps any payload shape onto the UI. |
| ðŸ“„ | **PDF + email delivery** â€” one-click branded PDF export and an "Email to Stakeholders" flow. |
| ðŸ“± | **Fully responsive** â€” desktop, tablet and mobile layouts with a collapsing sidebar. |

---

## ðŸ“¸ Screenshots

> Live captures from the running portal â€” not mockups.

<table>
  <tr>
    <td width="50%"><img src="assets/screenshot_01_overview.png"><br><sub><b>Command Center</b> â€” KPIs, traffic, ROAS & live agent feed</sub></td>
    <td width="50%"><img src="assets/screenshot_02_report.png"><br><sub><b>Live AI Report</b> â€” Claude-written summary, charts & action plan</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshot_03_monitor.png"><br><sub><b>Automation Monitor</b> â€” n8n pipeline + streaming execution log</sub></td>
    <td width="50%"><img src="assets/screenshot_04_onboard.png"><br><sub><b>Client Onboarding</b> â€” KPIs, data sources & API config</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshot_05_whitelabel.png"><br><sub><b>White-Label Studio</b> â€” re-brand the whole portal live</sub></td>
    <td width="50%"><img src="assets/screenshot_06_mobile.png"><br><sub><b>Mobile</b> â€” fully responsive layout</sub></td>
  </tr>
</table>

---

## ðŸ—ï¸ How it works

```
                â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€  n8n workflow  â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
  Mon 8:00 AM â”€â–¶â”‚ Schedule â”€â–¶ Fetch GA4 + Ads + Shopify â”€â–¶ Aggregate KPIs â”€â–¶ Claude   â”‚
   (or webhook) â”‚            (HTTP nodes)                  (code node)      analysis  â”‚
                â”‚                                                              â”‚       â”‚
                â”‚   Email branded report â—€â”€â”€ Build Pulse payload â—€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜       â”‚
                â”‚   Log to Google Sheets        â”‚  (JSON)                             â”‚
                â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                                 â–¼
                                   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                                   â”‚   PixlForge Pulse portal    â”‚  â—€â”€â”€ this repo
                                   â”‚  (renders the JSON payload) â”‚
                                   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

The contract between the two halves is one JSON object â€” see
[`sample-data/webhook_payload.example.json`](sample-data/webhook_payload.example.json).

---

## ðŸš€ Quick start

**The portal is a single self-contained file â€” no build step.**

```bash
# Option A â€” just open it
double-click index.html        # opens in any modern browser

# Option B â€” serve locally (recommended)
python -m http.server 8080     # then visit http://localhost:8080
```

**Try the full loop in 30 seconds:**
1. Open the portal â†’ **Command Center** loads with live demo data.
2. Click **Load Webhook** (top right) â†’ the sample n8n payload is pre-filled â†’ **Rebuild Report**.
3. Go to **Automation Monitor** â†’ **Run Now** to watch the agent pipeline stream.
4. Go to **White-Label** â†’ pick a palette or type a brand name â†’ the whole app re-skins live.

**Wire it to your own n8n:**
1. Import [`n8n-workflow/pixlforge-pulse-weekly-report.json`](n8n-workflow/pixlforge-pulse-weekly-report.json) into n8n.
2. Add your Google + Anthropic + Gmail credentials.
3. Point the portal at your webhook (or paste the response) â€” done.

---

## âš™ï¸ Configuration â€” everything lives at the top of `index.html`

```js
const CONFIG = {
  brand: { name, product, tagline, supportEmail, website, accent, accent2 },
  palettes: [ ... ],          // accent presets in the White-Label studio
  webhookMap: {               // map YOUR n8n JSON â†’ the report (dot paths)
    client:  "client.name",
    summary: "report.executive_summary",
    kpis:    "report.kpis",
    // ...edit these to match your workflow's output shape
  },
};
```

Change `CONFIG.brand` to re-brand. Change `CONFIG.webhookMap` to accept any JSON shape your workflow returns.
That's the whole integration surface.

---

## ðŸ§° Tech stack

| Layer | Tool |
|---|---|
| Automation engine | n8n (self-hosted) |
| AI / reasoning | Anthropic Claude (`claude-sonnet-4`) |
| UI | HTML5 + Tailwind CSS (CDN) |
| Charts | Chart.js 4 |
| Icons / fonts | Lucide Â· Inter Â· Sora Â· JetBrains Mono |
| Data sources | GA4 Â· Google Ads Â· Shopify Â· Klaviyo (demo mocks) |
| Delivery | Gmail node Â· Google Sheets log Â· PDF export |

No framework, no bundler, no `node_modules`. Opens instantly, hosts anywhere static.

---

## ðŸ“‚ Project structure

```
pixlforge-pulse-ai-reporting/
â”œâ”€â”€ index.html                 the entire portal (self-contained SPA)
â”œâ”€â”€ n8n-workflow/              importable n8n workflow JSON
â”œâ”€â”€ sample-data/               example webhook payload (the JSON contract)
â”œâ”€â”€ assets/                    README visuals + screenshots
â”œâ”€â”€ fiverr/                    gig copy, FAQ, tags, LinkedIn post
â”œâ”€â”€ README.md Â· SETUP.md Â· LICENSE Â· .gitignore
```

---

## ðŸ† Why this is best-in-class

- âœ… **Runs with zero setup** â€” one HTML file, full demo data, no API key needed to explore.
- âœ… **Real integration, not a mockup** â€” ships with an importable n8n workflow and a documented JSON contract.
- âœ… **White-label is a feature, not a promise** â€” re-brand the whole portal live, in front of the buyer.
- âœ… **AI where it matters** â€” Claude does the reasoning; n8n does the plumbing; the portal does the polish.
- âœ… **Complete deliverable** â€” portal, workflow, sample data, gig assets and docs.

---

## ðŸ‘‹ About PixlForge

PixlForge designs production-grade AI automation for marketing, finance and operations teams.

- ðŸ“§ **Email:** [info@pixlforgestudio.in](mailto:info@pixlforgestudio.in)
- 📬 **Direct:** [namancric18@gmail.com](mailto:namancric18@gmail.com)
- ðŸŒ **Portfolio:** [pixlforgestudio.in](https://pixlforgestudio.in/)

> ðŸ’¬ Want this for your agency? **Message me for a free reporting-automation audit** â€” I'll map your current
> process and show exactly which reports your AI agent can take over first.

---

## ðŸ“œ License

See **[LICENSE](LICENSE)**. This is a portfolio / demo project â€” free to view and evaluate, not for
redistribution or resale. Commercial deployment is available as a service engagement.

---

<p align="center">
  <sub>âš¡ Built with full focus and production discipline Â· <b>Developed by Naman Jain</b> Â· Â© PixlForge</sub>
</p>
