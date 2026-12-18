# Weight Tracker

A personal weight-tracking dashboard fed by Apple Health (where OMRON Connect writes its
readings) via an iOS Shortcuts automation — no app store submission, no OMRON developer
account needed. Also tracks Tirzepatide injection dates, logged manually from the
**Tirzepatide** tab on the site itself.

**Live site:** https://health.monbons.xyz

The dashboard asks for the private health access code when it opens. It uses the same
`VACCINATION_SECRET` as the encrypted vaccination records and remembers successful access only
for the lifetime of the current browser tab.

## How it works

**Weight** (automated):
1. An iOS Shortcuts automation reads your latest weight from Apple Health on a schedule
   and POSTs it to `/api/log-weight` on this site.
2. That serverless function (`api/log-weight.js`) verifies a shared secret, then commits
   the new reading into `data/weight-history.json` in this GitHub repo via the GitHub API —
   the same "GitHub file as database" pattern used by the `ph-typhoon-watch` project.
3. `index.html` fetches `data/weight-history.json` straight from
   `raw.githubusercontent.com` and renders the trend chart + stat tiles, refreshing every
   5 minutes and whenever the tab regains focus.

**Tirzepatide injections** (manual):
1. On the **Tirzepatide** tab, pick a date, optionally select an injection site, and click "Log injection" — POSTs straight to
   `/api/log-injection`. The dashboard entry screen limits casual access to this control, while
   the endpoint itself remains unauthenticated for compatibility.
2. That function commits the entry into `data/injections.json`, same GitHub-as-database
   pattern as weight. Entries can be removed from the same tab (`DELETE /api/log-injection`).
3. The tab shows the last injection date, days since, and the next expected date
   on the fixed every-Monday schedule.

**Vaccination records** (manual and encrypted):
1. Open the **Vaccination Records** tab and unlock it with the private vaccination access code
   (`VACCINATION_SECRET`).
2. Add the vaccine, administration date, and optional dose, provider, lot number, next due date,
   and notes. Records can also be removed from the tab.
3. The API encrypts each complete record with AES-256-GCM before committing it to
   `data/vaccinations.json`. The repository is public, but vaccine details are not readable there;
   both read and write APIs require the access code.

## Why this exists instead of a "real" OMRON integration

OMRON does have a data API (Omron Wellness API / OMRON Connect Create), but it's a
B2B partner program requiring an approved developer/organization account — not a
self-serve personal API key. Since OMRON Connect on iPhone syncs into Apple Health,
and Apple Health has no server-side API at all (HealthKit is on-device only), the
practical path to automation is an on-device Shortcuts automation pushing to a webhook,
which is what this repo implements.

## Environment variables (set in Vercel)

| Variable | Purpose |
|---|---|
| `GH_TOKEN` | GitHub token with contents write access to this repo, used by the serverless function to commit new readings |
| `GH_REPO` | `monalizabonita/omron-weight-tracker` |
| `WEBHOOK_SECRET` | Shared secret the Shortcut must send as `Authorization: Bearer <secret>` (not required by the Tirzepatide tab's manual entry — that endpoint is unauthenticated) |
| `VACCINATION_SECRET` | Separate access code for reading and changing encrypted vaccination records |

`VACCINATION_SECRET` also unlocks the dashboard entry screen. If it is not configured, the site
falls back to `WEBHOOK_SECRET` for backward compatibility. The entry screen protects the website
UI, but weight history stored in a public GitHub repository remains publicly retrievable there.

The browser can remember `VACCINATION_SECRET` on the current device; choosing **Lock** removes the
saved copy from browser storage. If the dedicated secret is not configured, the API falls back to
`WEBHOOK_SECRET` for backward compatibility.

## Request format

```
POST /api/log-weight
Authorization: Bearer <WEBHOOK_SECRET>
Content-Type: application/json

{ "weight": 61.4, "unit": "kg", "date": "2026-07-04" }
```

`unit` is `"kg"` or `"lb"` (converted to kg for the chart). One entry per `date` —
logging the same date again overwrites that day's value rather than duplicating it.

```
POST /api/log-injection
DELETE /api/log-injection
Content-Type: application/json

{ "date": "2026-07-13" }
```

`POST` accepts an optional `site` of `Left arm`, `Right arm`, `Left abdomen`, or `Right abdomen`.
Logging the same date updates its entry and preserves the existing site if omitted. `DELETE`
removes that date's entry.
