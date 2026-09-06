# PixlForge Pulse - Setup & Deployment

This guide covers (1) running the portal locally, (2) wiring it to n8n + Claude, and (3) deploying it for a client.

---

## 1. Run the portal

The portal is a single self-contained `index.html` - no build step, no dependencies.

```bash
# easiest
double-click index.html

# or serve (avoids any browser file:// restrictions)
python -m http.server 8080      # http://localhost:8080
# or
npx serve .
```

Everything works out of the box with built-in demo data: charts, onboarding, the AI report,
the automation monitor (click **Run Now**) and the white-label studio.

---

## 2. Wire it to your own n8n workflow

1. **Import the workflow**
   - n8n → *Workflows* → *Import from File* → `n8n-workflow/pixlforge-pulse-weekly-report.json`.

2. **Add credentials** (in n8n → *Credentials*)
   - Google (GA4 + Google Ads + Sheets) - OAuth2.
   - Gmail - for sending the branded report.
   - Slack (optional) - for the error-alert lane.
   - Anthropic - set `ANTHROPIC_API_KEY` as an environment variable (the Claude node reads `{{ $env.ANTHROPIC_API_KEY }}`).

3. **Activate** the workflow. It runs every Monday 8 AM, and also exposes an on-demand
   webhook at `/webhook/pulse-report`.

4. **Connect the portal**
   - Quick demo: in the portal click **Load Webhook**, paste the workflow's JSON response, **Rebuild Report**.
   - Live: have your front-end fetch the webhook and pass the JSON into `hydrateFromTextarea()`'s
     logic, or set `DATA = <payload>; renderReport();`.

---

## 3. Map any webhook shape → `CONFIG.webhookMap`

Open `index.html`, find `CONFIG.webhookMap`. Each value is a dot-path into your JSON:

```js
webhookMap: {
  client:        "client.name",
  summary:       "report.executive_summary",
  kpis:          "report.kpis",
  trafficLabels: "charts.traffic.labels",
  // ...
}
```

If your workflow returns `{ data: { account: "...", ... } }`, just change the paths
(`"data.account"`, etc.). No other code changes needed. The canonical shape is in
`sample-data/webhook_payload.example.json`.

---

## 4. White-label for a client (the 2-minute custom build)

Either edit `CONFIG.brand` in `index.html`:

```js
brand: { name:"Acme", product:"Insights", tagline:"...", supportEmail:"...", accent:"#10B981", accent2:"#22D3EE" }
```

…or just open the **White-Label** tab in the running portal, set the brand/colors live, and
copy the exported theme. Ship the client their own branded URL.

---

## 5. Deploy (static hosting)

The portal is static - host it anywhere:

```bash
# Netlify (drag-and-drop the folder at app.netlify.com/drop) - or:
netlify deploy --prod --dir .

# Vercel
vercel --prod

# GitHub Pages
#   push to a repo → Settings → Pages → deploy from /(root)
```

n8n runs separately (n8n Cloud, Railway, Render, Docker, or your own VPS).

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Charts blank | Open via `http://localhost` (not `file://`) so the Chart.js CDN loads, or check your network. |
| Icons missing | Lucide loads from CDN - confirm internet access; `lucide.createIcons()` runs on render. |
| "Invalid JSON" in Load Webhook | Your payload isn't valid JSON - validate it; the modal shows the parse error. |
| PDF looks dark | Use the print dialog's "Background graphics" off; the print stylesheet already switches to a light theme. |

---

Developed by **Naman Jain** · PixlForge · Powered by Claude AI + n8n
