# Jarvis — High Tide Ops dashboard

Static, no-build web app (`index.html` + `config.js`). Deploy the folder as-is to Cloudflare Pages, or open locally.

## Data
All data comes from n8n webhooks at `https://ops.hightidewash.net/webhook` (edit `config.js`). If an endpoint fails, its panel keeps the last real data (tagged OFFLINE, read-only) or says it could not load. The dashboard never shows made-up data. The header badge shows live / partial / offline. No credentials are stored in this repo.

| Endpoint | Method | Response / body |
|---|---|---|
| `/jarvis/pipeline` | GET | `{stages:[{name, cards:[{id, title, sub}]}]}` (from Pipeline DB). **`id` = the Notion page id of the job; the Board view needs it** (cards without `id` render but cannot be moved) |
| `/jarvis/pipeline/move` | POST | body `{id, status}` (`status` one of Booked, In Progress, Awaiting Invoice, Paid, Flagged) → `{ok, id, from, to}`. Dashboard moves the card optimistically and reverts unless `ok === true` |
| `/jarvis/agents` | GET | `[{name, status: active\|idle\|waiting\|error, detail}]` (the 11 agents in docs/AGENT-WORKFLOW.md; old names Estimate/Content/Integrator map to Estimator/Marketer/Conductor) |
| `/jarvis/estimate-rules` | GET | `[{service, category, base, unit, min, notes}]` (Estimate Rules DB) |
| `/jarvis/approvals` | GET | `[{id, title, agent, type, qa: Pass\|Fail\|Not checked, related_job, created, preview}]` (Approvals DB, Awaiting Approval only, oldest first, max 25) |
| `/jarvis/approvals/decide` | POST | body `{id, decision: approve\|reject, decided_by}` → `{ok, id, status}`. Cards are removed only after `ok: true`. Two-step in-page confirmation; "Decided by" is remembered in localStorage |
| `/jarvis/weekly-report` | GET | `{week_start, week_end, runs_by_agent:{agent:{runs,errors}}, approvals:{created,approved,rejected,sent,awaiting}, qa:{pass,fail,not_checked}, jobs:{by_status:{}, flagged}, generated_at}`; shown in the REPORT view (header button) |
| `/jarvis/etsy-sales` | GET | `{generated_at, currency, totals:{orders_7d, revenue_7d, orders_30d, revenue_30d, avg_order_30d}, by_status:{New,Packed,Shipped,Delivered,Issue}, to_ship:[{order, buyer_first_name, items, ship_by, overdue}], recent:[{order, date, total, status}], issues}` for store TheLuminousFairy; shown in the SALES view (header button), read-only. Money uses `Intl.NumberFormat` with `currency`; `"MIXED"` shows raw numbers with a note. Says it could not load if the endpoint fails. Fetched once at load, then polled on the refresh cycle only while the Sales view is open; the header "Etsy to ship" count is `to_ship.length` |
| `/jarvis/war-mode` | GET | `{enabled: bool}` (System Flags DB) |
| `/jarvis/war-mode` | POST | body `{enabled: bool}`; n8n writes the Notion System Flag so agents and dashboard share one source |
| `/jarvis/activity-log` | GET | `[{t, text}]` (Agent Activity Log DB, newest last) |
| `/jarvis/chat` | POST | body `{message}` → `{reply}` |

The browser calls these cross-origin, so enable CORS on the n8n Webhook nodes (allowed origin = the Pages domain), and protect the endpoints at the n8n/Caddy side. Do not put tokens in `config.js`.

## Interactions
- While n8n is unreachable, deciding and moving are disabled and say so ("offline: cannot decide" / "cannot move jobs"); nothing is POSTed.
- Chat is the centre panel (first on a phone). It shows "Thinking…" while waiting, blocks a second send, and says what failed (signed out, workflow not published, workflow error, timeout).
- Jobs: toggle Pipeline list / Board (choice remembered in localStorage). Move a card by dragging it to a column or with its keyboard-accessible Move select.
- Endpoint paths live in `config.js` as `ENDPOINTS.decide`, `ENDPOINTS.moveJob`, `ENDPOINTS.weeklyReport`. No `_headers` change was needed (same `connect-src`). The n8n Webhook nodes for the two POST endpoints need CORS (allowed origin = the Pages domain, never `*`).
- Phone: below 900px the page is a single scrolling column (Chat first, then War Mode, Approvals, Pipeline), tap targets are at least 40px. At 900px and wider the fixed desktop layout (min width 1200px) is unchanged.

## Notes
- The Estimate Rules panel is hidden until the Notion DB has rows. Agents that have never run are counted, not listed.
- The wave background is a lightweight canvas stand-in; the planned React + Three.js scene can replace it.

## Deploy to Cloudflare Pages (needs your Cloudflare account)
1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → `joshspicy2/jarvis-llm-connector`.
2. Production branch `main` (after the PR merges). Framework preset: None. Build command: *(empty)*. Build output directory: `dashboard`.
3. `_headers` is applied automatically: strict CSP (only this origin and `https://ops.hightidewash.net` for data), no framing, no referrer.
   If you change the n8n hostname, update `connect-src` in `_headers` and `N8N_BASE` in `config.js`.
4. Protect it: Zero Trust → Access → Applications → add the Pages domain (and `ops.hightidewash.net/webhook/jarvis/*`) with an allow-list policy for your email(s).
   Then set the n8n Webhook nodes' Allowed Origins to the Pages domain.
**Important:** Access cannot protect cross-origin calls the way this page makes them. Serve the dashboard at `jarvis.hightidewash.net` (same site as `ops.hightidewash.net`), sign in to Access once, and set `credentials:"include"` plus a specific allowed origin (not `*`) on the n8n side before turning Access on. Until then, treat the endpoints as unprotected. The desktop layout is fixed at min width 1200px; below 900px it switches to the single-column phone layout.
