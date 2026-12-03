---
name: polecat-x-api
description: Query the PolecatX API (x.polecat.com) for risk and reputation event data — events, entities, companies, theme sets, read-only SQL over controversy events, and AI questions about events. Use when the user asks about PolecatX data, risk or reputation events for a company/person/topic, entity or company search, resolving external identifiers (LEI, ISIN, RepVault, Wikidata) to entities, or wants to call the PolecatX API directly.
---

# PolecatX API

Use this skill to query the PolecatX API for risk and reputation event data — events, entities, companies, theme sets, SQL queries over controversy events, and questions answered from events.

PolecatX identifies and scores real-world events (not just headlines), using source quality, spread, and contextual sentiment.

## Auth

Auth uses a short-lived API key minted through the **PolecatX MCP server** — do
not ask the user to store a key in local settings.

1. Check whether an auth file already exists from earlier in the session:
   `${TMPDIR:-/tmp}/polecatx_auth`. If it does, reuse it and skip minting.
2. Otherwise call the `create_api_key` MCP tool (PolecatX MCP server) with a
   descriptive label, e.g. `"claude-code api skill"`. It returns
   `{token, expires_at}` — keys expire after **1 hour**.
3. Save the token as a ready-made header line, owner-readable only:

```bash
umask 077 && printf 'Authorization: Bearer %s' '<token>' > "${TMPDIR:-/tmp}/polecatx_auth"
```

curl reads the header straight from this file (`-H @file`), so the token never
appears on a command line or in process listings.

If any API call returns `401`, the key has expired — mint a fresh one with
`create_api_key` and rewrite the auth file. When the job is done, delete the
file (`rm -f "${TMPDIR:-/tmp}/polecatx_auth"`) — the key expires on its own,
but there is no reason to leave it around.

The PolecatX MCP server ships with this plugin (`https://x.polecat.com/v1/mcp`)
and authenticates via OAuth. If its tools are unavailable, the user likely hasn't
logged in yet — tell them to run `/mcp` and authenticate the `polecatx` server,
then stop.

## Base variables

Define these in the same shell invocation as each command below (shell state
does not persist between commands):

```bash
BASE="https://x.polecat.com/v1"
AUTH_FILE="${TMPDIR:-/tmp}/polecatx_auth"
```

## Rate limit and errors

- **100 requests per 15 minutes** per token. Over the limit the API returns
  `429` with standard rate-limit headers that say how long to wait — wait, then
  retry. Batch entity IDs into one events call instead of one call per entity.
- `400` responses carry `{message}` with the reason (bad filter value, unknown
  location, invalid date, SQL error).
- `403` usually means an entity, theme set or report is not accessible to the
  caller, or the account lacks an entitlement (report publishing, SQL query).

## Endpoints

### Verify auth
```bash
curl -s -H @"$AUTH_FILE" "$BASE/whoami"
```
Returns `{id, label, created_at, user: {id, company, default_themeset}}`.
`user.default_themeset` is the theme set that `POST /events` uses when none is given.

### Search entities (preferred)

```bash
curl -s -X POST -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{"name": "Apple", "kind": "organization", "limit": 5}' \
  "$BASE/entities/search"
```

Body: at least one of `name` (min 2 chars, prefix and full-text match),
`ticker` (prefix match) or `identifiers`; optional `kind`
(`organization`/`person`/`topic`/`other`) and `limit` (default 10, **capped at 10**).

Returns `{data: [{id, name, type, ticker, isin, identifiers: [{system, id}]}]}`.
**Get entity IDs here before fetching events.** `identifiers` can be long (for
example one `wikipedia` entry per language), so do not print whole responses
into context — keep only the fields you need.

Resolve external identifiers to entities with `identifiers` (a map of
system → list of ids). Matching is exact, all identifiers are OR'd, at most 50
in total, and `limit` does not apply. It cannot be combined with `name` or
`ticker`. Systems include `repvault`, `lei`, `isin`, `wikipedia`, `wikidata`
(the set grows over time). An identifier can map to more than one entity; one
that matches nothing is just absent from the results.

```bash
curl -s -X POST -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{"identifiers": {"isin": ["US0378331005"], "lei": ["HWUPKR0MPOU8FGXBT394"]}}' \
  "$BASE/entities/search"
```

The `isin` body field is deprecated — search ISINs through `identifiers`.
`GET /entities/search` is deprecated (removal date 1 November 2026) — do not use it.

### Search companies
```bash
curl -s -H @"$AUTH_FILE" "$BASE/companies/search?name=Apple&limit=5"
```
Query params: `name` (min 2 chars), `ticker` (prefix), `isin` (exact), `limit`
(capped at 10). At least one is required; several are AND'd. Results include
public companies plus private entities accessible to the token.
Returns `{data: [{id, name, ticker, isin}]}`.

### Fetch events — POST (main endpoint)

`POST /events` triggers a scan and returns fresh data. Always prefer this over `GET /events` unless the same params were already scanned recently.

```bash
curl -s -X POST -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{
    "entity": ["entity-id-1", "entity-id-2"],
    "start": "2024-01-01T00:00:00Z",
    "end":   "2024-03-31T23:59:59Z"
  }' \
  "$BASE/events"
```

`entity` (array, min 1), `start` and `end` (UTC ISO 8601, both inclusive) are
required. All entity IDs must be accessible to the caller. The maximum date
span is set per account.

Optional body fields:

| Field | Values |
|---|---|
| `sentiment` | `positive`, `concerning`, `unclear` |
| `esg_controversies` | `environmental`, `social`, `governance` |
| `source_categories` | `international`, `national`, `industry`, `local`, `other` |
| `locations` | Country or region names, case-insensitive (see below). Invalid names return `400`. |
| `summary_include` / `summary_exclude` | Terms the event summary must / must not match |
| `source_allow` / `source_deny` | Source hostnames to keep / drop |
| `themeset` | Theme set ID to group events by. Defaults to the caller's default theme set, then the built-in controversies theme set. |
| `wait_for_completion` | Default `true`. If `false`, returns `202` at once with `{data: {status: "processing", requestId, entity, start, end, waitForCompletion}}`; read the results later with `GET /events`. |
| `entity_kb` | Advanced: a custom entity knowledge base (`{entries: {<key>: {entity_id, name, sector, description, country, aliases}}}`). Do not use unless the user asks. |

Filter fields take a string or an array of strings.

**Locations.** Regions: `Europe`, `Asia`, `North America`, `South America`,
`Africa`, `Oceania`, `EU27`, `Middle East` — a region expands to its
countries. Countries: Albania, Andorra, Argentina, Armenia, Australia,
Austria, Bangladesh, Belarus, Belgium, Belize, Brazil, Bulgaria, Cambodia,
Cameroon, Canada, China, Colombia, Costa Rica, Croatia, Cuba, Cyprus, Czech
Republic, Denmark, Ecuador, Egypt, Finland, France, Germany, Greece, Hong Kong
SAR China, Hungary, Iceland, India, Indonesia, Iran, Iraq, Ireland, Israel,
Italy, Japan, Jordan, Kenya, Latvia, Lebanon, Liechtenstein, Lithuania,
Macedonia, Malaysia, Malta, Mexico, Morocco, Netherlands, New Zealand,
Nigeria, North Korea, Norway, Pakistan, Palestinian Territories, Panama,
Philippines, Poland, Portugal, Puerto Rico, Qatar, Romania, Russia, Saudi
Arabia, Serbia, Singapore, Slovenia, South Africa, South Korea, Spain, Sri
Lanka, Sudan, Sweden, Switzerland, Syria, Taiwan, Tanzania, Thailand, Tunisia,
Turkey, Uganda, Ukraine, United Arab Emirates, United Kingdom, United States,
Uruguay, Uzbekistan, Zimbabwe.

Response shape: `{ data: { events: [...], timeSeries: [{date, score}] } }`

Event fields:

- `id`, `summary`, `score`
- `sentiment` — `positive`, `concerning` or `unclear`
- `scoringFactors` — `{credibility, traffic, tier, spread}`
- `entity` — `{id, name}`
- `entityRelevance` — `C` (Controversy: entity is central to a negative event),
  `P` (Primary: entity is the main subject, routine news) or `S` (Secondary:
  entity is mentioned but not the focus)
- `esgControversy` — set only for `C` events. Environmental: `Ecosystems & Natural Resource`,
  `Toxic Emissions & Waste`, `Energy & Climate Change`, `Water Stress`,
  `Environmental - Other`. Social: `Product Safety & Quality`,
  `Workforce Conflicts`, `Impact on Local Communities`, `Human Rights Concerns`,
  `Social - Other`. Governance: `Anticompetitive Practices`,
  `Privacy & Data Security`, `Bribery & Fraud`, `Controversial Governance`,
  `Governance - Other`. No category is `null`, or the literal string `"None"`
  on events created before December 2025 — treat both the same.
- `dateRange` — `{start, end}`
- `sources` — `[{label, hostname, url}]` (`url` can be null)
- `sampleLinks` — article URLs. Links to NLA-licensed articles are signed
  `/links/{token}` URLs instead of the original URL (see below).
- `themes` — `[{id, title}]`, the theme set groups the event matched.
  `theme` (single) is deprecated — use `themes`.

`POST /events` returns `502` when one or more providers failed, but the body
still holds partial results in the same shape — use them and tell the user the
data may be incomplete.

### Fetch events — GET (cache read)

Reads indexed data only (no scan). Use it when `POST /events` was already called with the same params, or to collect results after a `wait_for_completion: false` scan. Same filters as POST (except `themeset`, `wait_for_completion`, `entity_kb`); array params must be repeated:

```bash
curl -s -H @"$AUTH_FILE" \
  "$BASE/events?entity=id1&entity=id2&start=2024-01-01T00:00:00Z&end=2024-03-31T23:59:59Z&sentiment=concerning"
```

The GET response has no `themes` or `theme` fields.

### Ask a question about events

Answers a natural-language question from the events of the given entities.
The response is a Server-Sent Events stream — use `-N` so curl does not buffer it.

```bash
curl -sN -X POST -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{
    "question": "What are the main governance risks?",
    "entities": ["entity-id-1"],
    "start": "2025-01-01T00:00:00Z",
    "end":   "2025-06-30T23:59:59Z"
  }' \
  "$BASE/question"
```

All four fields are required (note: `entities`, not `entity`). The date span is
limited per account (default 366 days). Stream event types:

- `messagechunk` — `{content}`: a chunk of the answer text; join them in order
- `eventdetail` — `{reference, event}`: the event cited as `[reference]` in the answer (same shape as an Events API event)
- `warning` — `{message}`: a non-critical warning

`403` = one or more entity IDs are not accessible.

### Resolve a licensed article link

`GET /links/{token}` redirects (`302`) to the original article for an
NLA-licensed source. It takes **no** `Authorization` header — the signed token
identifies the licensee, and links do not expire. Give these links to the user
as they are; do not try to resolve them. `403` = the user the link was issued
to lacks the NLA content permission. `404` = invalid token or the article no
longer exists.

### SQL query over controversy events

Run one read-only `SELECT` (or `WITH ... SELECT`) over the controversy-events
dataset — use it for aggregations, trends and portfolio-scale questions that
would need many events calls. Requires the `query_access` entitlement
(`403` without it). The path holds the schema contract version, a whole number
(use `1`; an unknown version returns `404` listing the versions that exist).

Read the schema first:

```bash
curl -s -H @"$AUTH_FILE" "$BASE/query/1/schema"
```

Returns `{data: {rows: [{table_name, table_description, column_name, data_type, enum_values, column_description}]}}`, one row per column.

Then query:

```bash
curl -s -X POST -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{"sql": "SELECT count(*) FROM events"}' \
  "$BASE/query/1"
```

Returns `{data: {rows, rowCount, truncated}}`. For SQL that holds quotes, write
the request body (`{"sql": "..."}`, with the SQL as a JSON string) to `q.json`
with your file-writing tool, so the shell does not break it, then send it with
`--data-binary @q.json`.

**Views** (table names are unqualified, e.g. `FROM events`):

| View | Access | Holds |
|---|---|---|
| `events` | Any key | One row per controversy event: `description`, `first_reported` / `last_reported` (timestamps — use these for dates), `occurred_when` and `duration` (free text), `sample_links` (jsonb array of `{url, source}`) |
| `locations` | Any key | `event_id`, `country`, `text`, `context`. `country` is free text, mostly 2-letter codes (`US`, `GB`) with variants (`UK`) |
| `involved_parties` | Any key | `event_id`, `name`, `role`, `relationship`. `role` can hold several values separated by `;`, e.g. `regulator/investigator/enforcer;court/adjudicator` |
| `entities` | Granted + public | `id`, `name`, `industry`, `location`, `description`. `industry` is free text like `Banking \| Banking` — match it with `ILIKE` |
| `entity_isins` | Granted + public | `entity_id`, `isin` (one row per ISIN) |
| `perspectives` | Granted + public | One row per (event, entity): `entity_name`, `summary`, `sentiment`, `score` (0–100, 50 neutral, lower is more concerning), and the score parts `credibility`, `traffic`, `tier`, `spread` (each 1–5) |
| `categories` | Granted + public | (event, entity) → `category`, one of the 15 ESG categories listed under the events endpoint. There is no E/S/G pillar column — map the categories with `CASE` |
| `quantitative_impacts` | Granted + public | `metric`, `value`, `impact` — all free text (e.g. `"$2.5 billion"`), so parse before summing |
| `qualitative_impacts` | Granted + public | `description` |
| `remediations` | Granted + public | `action`, `status`, `cost_or_amount`, `timeframe` — free text |

The enrichment views join on `(event_id, entity_id)`.

**Writing queries that finish in 5 s:**

- `first_reported` is computed per event, so a date filter on `events` alone
  takes about 3 s. Start from the small set first (entities, a list of ISINs,
  one category), then filter `events` by id: use
  `WITH x AS MATERIALIZED (...)` or `event_id IN (SELECT ...)`.
- A plain `JOIN` from a large event set to `involved_parties` times out; use
  `ip.event_id IN (SELECT ...)` instead.
- Queries return at most 1000 rows (`truncated: true` when the cap is hit).
  Page with `ORDER BY` plus `LIMIT`/`OFFSET` or a keyset filter.
- `count(*)` and `round(numeric)` come back as JSON strings — cast with `::int`
  or `::float` if you need numbers. Subtract dates (`last_reported::date - first_reported::date`)
  to get whole days; an interval comes back as an object.
- Use ISO 8601 dates; ambiguous literals like `'05/07/2025'` are rejected.
- Database errors (syntax, unknown column, timeout) come back verbatim in the `400` body.
- Event IDs are not stable — superseded events are deleted and re-created.
  Re-run queries instead of caching ID lists.

**Examples.** `query-examples.md` (next to this file) has tested SQL for:
E/S/G breakdown by month for an industry, portfolio screening by ISIN, category
mix per company, controversy locations, which regulators act, fines and
penalties, remediation rate, an alert feed of low-score events, score
components, events that hit several companies, longest-running stories, and
sentiment trend per quarter. Read it before you write a query, and adapt the
closest example.

### Get entity by ID
```bash
curl -s -H @"$AUTH_FILE" "$BASE/entities/<id>"
```
Works for public entities and private entities you own. Returns
`{id, name, type, description, url, industry, identifiers}`. `404` = not found.

### Create entity

Entities created through the API are always private to the creating user.
`name` and `type` (`organization`/`person`/`topic`/`other`) are required.
`description` gives context for event matching, so write a specific one.

```bash
curl -s -X POST -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{"name": "Acme Corp", "type": "organization", "description": "...", "url": "https://acme.example.com", "industry": "Technology"}' \
  "$BASE/entities"
```
Returns `201` with `{id, name}`.

### Update entity

Only private entities you own can be changed (`403` otherwise). Send only the
fields to change; set `description`, `url` or `industry` to `null` to clear
them. A new description regenerates the search query and embedding used for
scanning.

```bash
curl -s -X PUT -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{"name": "Acme Corporation"}' \
  "$BASE/entities/<id>"
```

### Delete entity
```bash
curl -s -X DELETE -H @"$AUTH_FILE" "$BASE/entities/<id>"
```
Only private entities you own. Returns `204`; `403` = not owner; `404` = not found.

### Search theme sets
```bash
curl -s -X POST -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{"title": "ESG", "limit": 10}' \
  "$BASE/themesets/search"
```
Body: `title` and/or `theme` (case-insensitive substring, min 2 chars), `limit`
(default 10, max 50). Returns
`{data: [{id, title, multiTheme, themes: [{id, title, description}]}]}`.

### Create theme set
```bash
curl -s -X POST -H @"$AUTH_FILE" -H "Content-Type: application/json" \
  -d '{
    "title": "ESG Themes",
    "themes": [
      {"title": "Climate", "description": "Environmental and climate-related events."},
      {"title": "Governance", "description": "Corporate governance events."}
    ],
    "multi_theme": true
  }' \
  "$BASE/themesets"
```
`multi_theme: true` lets an event match more than one theme.
`should_be_default: true` makes it the default for new sessions — only set it
if the user asks. Returns `201` with `{id, title}`.

### Get / update / delete theme set
```bash
curl -s -H @"$AUTH_FILE" "$BASE/themesets/<id>"
curl -s -X PUT -H @"$AUTH_FILE" -H "Content-Type: application/json" -d '{"title": "Updated"}' "$BASE/themesets/<id>"
curl -s -X DELETE -H @"$AUTH_FILE" "$BASE/themesets/<id>"
```

- Update needs owner or editor access; delete needs owner access.
- On update, `themes` is a **full replacement** list: themes left out are
  removed. To keep a theme, include it with its existing `id`; a theme with no
  `id` (or `null`) is created new. Get the theme set first and edit its list.
- The built-in controversies theme set can be read but not updated or deleted.

### List reports
```bash
curl -s -H @"$AUTH_FILE" "$BASE/reports"
```
Returns `{data: [{id, slug, url, createdAt, updatedAt}]}`, newest first.

### Get report
```bash
curl -s -H @"$AUTH_FILE" "$BASE/reports/<id>"
```
Returns `{id, slug, url, createdAt, updatedAt}`. `403` = not owner; `404` = not found.

### Create report (publish)

`slug` is required: lowercase alphanumeric and hyphens only, max 100 chars (`^[a-z0-9]+(?:-[a-z0-9]+)*$`).

```bash
umask 077 && curl -s -o "${TMPDIR:-/tmp}/report_resp.json" -w "%{http_code}" \
  -X POST -H @"$AUTH_FILE" -H "Content-Type: text/html" \
  --data-binary @<report-file>.html \
  "$BASE/reports?slug=<slug>"
```

Returns `201` with `{id, slug, url, createdAt, updatedAt}`. Display the `url` to the user. Reports are served from a separate domain from the PolecatX app.

If the response is `403`, tell the user that publish access is restricted — they should contact Polecat to request it.

### Update report

Replaces the HTML content. `slug` is required: pass the existing slug to keep
the URL. A new slug changes the public URL — **old links break**.

```bash
curl -s -X PUT -H @"$AUTH_FILE" -H "Content-Type: text/html" \
  --data-binary @<report-file>.html \
  "$BASE/reports/<id>?slug=<slug>"
```

Returns `200` with updated `{id, slug, url, createdAt, updatedAt}`. `403` = not owner. `404` = report not found.

### Delete report
```bash
curl -s -X DELETE -H @"$AUTH_FILE" "$BASE/reports/<id>"
```
Returns `204` on success. `403` = not owner. `404` = report not found.

## Typical workflow

1. Find entity IDs: `POST /entities/search` (by name, ticker or external identifiers) or `GET /companies/search`
2. Fetch events: `POST /events` with entity IDs + date range
3. Optionally re-read cached data: `GET /events` with same params
4. For counts, trends or many entities at once, use `POST /query/1` instead of many events calls

## Notes

- Dates must be UTC ISO 8601: `2024-01-01T00:00:00Z`
- Array query params must be repeated: `?entity=id1&entity=id2` (not comma-separated)
- The maximum date span for events and questions is set per account
