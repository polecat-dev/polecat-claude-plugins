---
name: repvault-query
description: >-
  Query the public RepVault GraphQL API for reputation and
  media analytics — Impact over time, drivers, topics, headlines, documents,
  and stakeholder-group activity for a company, stakeholder or portfolio. Use
  when the user asks about RepVault data, a company's reputation or media
  performance over a date range, impact/driver/topic/sentiment breakdowns, top
  headlines, or wants to call the RepVault GraphQL API directly — even if they
  don't name the API. Covers both the polecat MCP server's graphqlQuery tool
  and curl with a short-lived API key. Also use when the user wants to build or
  edit a RepVault portfolio or taxonomy, e.g. a supply-chain portfolio from a
  list of companies.
---

# RepVault GraphQL API

The public RepVault API. Everything analytical takes the same input
(`InsightQuery`) and differs only in what it returns. Get the input right once
and the rest is picking fields.

## Two ways to call it

**1. The `polecat` MCP server's tools.** These need no API key and suit most
questions:

- `graphqlQuery` runs any query in the public schema. It also runs the
  mutations that build draft portfolios and taxonomies (see
  [Building portfolios and taxonomies](#building-portfolios-and-taxonomies)).
  An invalid query comes back with the reason, so you can fix it and retry.
- `graphqlSchema` returns one type at a time and defaults to `Query`.
  `Query.<fieldName>` (e.g. `Query.topDrivers`) returns that field's signature
  plus a worked example.
- `listOrganisations` names the organisations the account can act as. Pass one
  of those ids as `customerOrg` on `graphqlQuery` to act as that organisation.
  Most accounts have only one, so you can leave `customerOrg` off.

Every query in this skill works as a `graphqlQuery` call: pass the `query`
string and `variables` object as they are, without the curl wrapper.

**2. curl with a short-lived API key** (below). Use this when results are
large, or when a script will analyse them. The response goes to a file rather
than into the conversation. API keys are read-only.

Both routes hit the same schema, rate limit and data, so you can explore with
the MCP tools and switch to curl for the bulk pull. Both also start from the
MCP server, which authenticates via OAuth. If its tools aren't available, tell
the user to run `/mcp` and authenticate the `polecat` server, then stop.

## Auth (curl only)

Keys are minted through the **`polecat` MCP server** that ships with this
plugin. Do not ask the user to store a long-lived key.

1. If `${TMPDIR:-/tmp}/repvault_auth` already exists from earlier in the
   session, reuse it.
2. Otherwise call the `createApiKey` MCP tool. With no arguments it mints a key
   for the user's default organisation. Pass `customerOrg` to mint one for
   another organisation from `listOrganisations`. It returns
   `{apiKey, expiresAt, expiresIn, usage}`.
3. Save it as a ready-made header line, owner-readable only:

```bash
umask 077 && printf 'Authorization: Api-Key %s' '<apiKey>' > "${TMPDIR:-/tmp}/repvault_auth"
```

curl reads the header from the file (`-H @file`), so the key never appears on a
command line or in a process listing.

The scheme is **`Api-Key`**, not `Bearer` — the server strips a case-insensitive
`api-key` prefix and treats the remainder as the key, so `Bearer <key>` is read
as a key called `"Bearer <key>"` and fails to resolve.

Keys last **1 hour** and are returned once. Mint a fresh one and rewrite the
file when a call comes back unauthorized. Delete the file when the job is done.

## Base variables

Shell state doesn't persist between commands — define these in each invocation:

```bash
BASE="https://api.polecat.com"
AUTH="${TMPDIR:-/tmp}/repvault_auth"
```

A key is minted by one environment's MCP server and is only valid against that
same environment, so `BASE` must match the `polecat` MCP server's host in
`plugin.json`. Both point at production. If you change one, change the other
to match.

## Reading the schema

The schema is the source of truth. Fetch a type rather than guessing, either
with the `graphqlSchema` MCP tool or over HTTP:

```bash
curl -s "$BASE/api/schema.graphql?type=InsightQuery"
curl -s "$BASE/api/schema.graphql?type=DriverSentimentResult"
curl -s "$BASE/api/schema.graphql?type=Query"          # every root field, with worked examples
```

Unauthenticated, and it serves only the public, read-only schema — a type it
doesn't know is a 404 listing what does exist. Omit `?type=` for the whole
document.

Some of the schema is only visible when signed in: the `Mutation` type and
the fields used to build drafts, such as the `topics` query. The HTTP schema
leaves them out, so read them with the `graphqlSchema` MCP tool.

Most root fields carry an `@example` directive with a complete worked query,
its variables, and a sample result. When you need a field you haven't used
before, read its example first — it is usually enough to write the query
without looking up the return type separately.

`@cost` on each field is its rate-limit price (see Notes).

## Step 1 — resolve the focus and taxonomy

Every insight query needs a `focusId` and a `taxonomyId`. The organisation has
defaults for both:

```bash
curl -s -X POST "$BASE/api/graphql" -H @"$AUTH" -H "Content-Type: application/json" \
  -d '{"query":"{ myOrganisation { id name defaults { taxonomy { id name } company { id name } stakeholder { id name } portfolio { id name } } taxonomies { id name } portfolios { id name kind } } }"}'
```

Use the defaults unless the user asked for something specific. Say which
taxonomy you used — results differ substantially between taxonomies.

Any individual default may be `null` — an org commonly has a default taxonomy
and company but no default stakeholder or portfolio. Fall back to searching when
the one you need is missing.

`focusId` accepts a **company**, **stakeholder** or **portfolio** id. Search by
name for companies and stakeholders — both are paginated connections with the
same shape:

```bash
curl -s -X POST "$BASE/api/graphql" -H @"$AUTH" -H "Content-Type: application/json" \
  -d '{"query":"{ companies(first:5, search:\"SpaceX\"){ edges { node { id name } } } }"}'

curl -s -X POST "$BASE/api/graphql" -H @"$AUTH" -H "Content-Type: application/json" \
  -d '{"query":"{ stakeholders(first:5, search:\"Greenpeace\"){ edges { node { id name } } } }"}'
```

`search` matches loosely — `"WHO"` also returns `"Wholesome Wave"` — so check the
names you get back rather than taking the first edge.

Portfolios come back from `myOrganisation` — `kind` is `COMPANY` or
`STAKEHOLDER`, so stakeholder portfolios are reachable that way.

To confirm an id you already have, fetch it directly: `company(companyId:)`,
`stakeholder(stakeholderId:)`, `portfolio(portfolioId:)`,
`taxonomy(taxonomyId:)`.

If a name matches several entities, show the candidates and ask which one
rather than picking the first.

## Step 2 — build the InsightQuery

Required: `focusId`, `taxonomyId`, `fromDate`, `toDate`. Dates are
`DateISO8601` (`YYYY-MM-DD`) and **inclusive at both ends**.

Optional filters worth knowing: `sentimentFilters`, `languageFilters`,
`mediaFilters`, `driverIds`, `topicIds`, `minCompanyRelevance`, `minReach`,
`regionMentions`, `regionPublication`. Read the type for the full set.

Resolve relative dates ("last week", "Q2") to explicit dates and state the
range you used.

## Step 3 — run the query

Write the query to a file rather than fighting shell quoting, and send results
to a file rather than into the conversation:

```bash
umask 077
cat > "${TMPDIR:-/tmp}/rv_q.json" <<'EOF'
{"query":"query R($i: InsightQuery!){ topDrivers(insight:$i, size:8){ driver { id name } impact docCount healthySentiment { impact docCount } unhealthySentiment { impact docCount } } }",
 "variables":{"i":{"focusId":"<id>","taxonomyId":"<id>","fromDate":"2026-08-17","toDate":"2026-08-23"}}}
EOF

curl -s -X POST "$BASE/api/graphql" -H @"$AUTH" -H "Content-Type: application/json" \
  --data-binary @"${TMPDIR:-/tmp}/rv_q.json" -o "${TMPDIR:-/tmp}/rv_data.json" \
  -w "HTTP:%{http_code}\n"
```

Then analyse the file with a script you write for the job. Don't transcribe
result values by hand — read the file, compute from it, and report what the
numbers say.

GraphQL errors arrive as HTTP 200 with an `errors` key. Check for it.

To compare two periods, alias the same field twice in one query with two
variables — one round trip, and the numbers are guaranteed consistent.

## What's available

Orientation only; the schema is authoritative.

| Field | Returns |
|---|---|
| `subjectImpactOverTime` | Daily Impact series, with sentiment split and rolling averages |
| `topDrivers` | Highest-Impact drivers by sentiment, with topic drill-down |
| `topTopics` | Highest-Impact topics |
| `reputationDriverImpact` | Impact broken down by driver across the taxonomy |
| `reputationDriverRateOfChange` | Per-driver change in impact and volume vs the prior period |
| `driverImpactTrend` | Per-driver trends over time |
| `headlines` | Top headlines, with extracts and source domains |
| `documents` | Documents matching the query (paginated connection) |
| `events` | Events matching the query |
| `topCompanies` | Highest-Impact companies (experimental) |
| `topStakeholders` / `topStakeholderGroups` | Most strongly-connected stakeholders and groups |
| `stakeholderGroupActivityTrend` | Per-period activity per stakeholder group |
| `stakeholderGroupDriverShifts` | Per-driver activity shifts within one group |
| `stakeholderGroupMemberActivity` | Per-period activity per member of a group |
| `stakeholderGroupActivityDrivers` | Per-driver activity shifts across all visible groups |
| `companies` / `stakeholders` | Name search, paginated connections |
| `company` / `stakeholder` / `portfolio` / `taxonomy` | Fetch one by id |
| `myOrganisation` | Org defaults, taxonomies, portfolios |
| `resolveInsightQuery` | Resolves a query into the nodes it targets |

## Building portfolios and taxonomies

### Why build one

A **portfolio** is a named group of companies, or of stakeholders. Its id works
as a `focusId`, so any query in this skill can treat the whole group as one
subject. Build one when the user wants to keep watching a set together rather
than one name at a time. For example:

- **Supply chain:** key suppliers, to spot trouble upstream before it reaches
  the user's own name.
- **Peer group:** competitors or a sector, to benchmark the user's reputation
  against theirs.
- **Holdings:** companies in an investment or lending book, to monitor exposure.
- **Stakeholder map:** regulators, NGOs, campaign groups or media figures who
  shape a particular issue. This is a stakeholder portfolio.

A **taxonomy** is a named set of topics grouped into categories. It decides
which issues documents are measured against and how results are broken down.
Build one when the organisation's default is too broad or misses an issue, for
example:

- a cut of the Polecat taxonomy that covers only environmental or governance
  issues (`createTaxonomyFromCategories`);
- a narrow taxonomy for a single issue, such as AI governance or product
  safety, built from hand-picked topics (`createTaxonomyFromTopics`);
- a copy of the organisation's taxonomy with one more category added
  (`duplicateTaxonomy`, then `addCategory` and `addTopicToCategory`).

### Example requests

- "Build a portfolio of our main chip suppliers: TSMC, Samsung Electronics,
  Intel and GlobalFoundries."
- "Make a peer-group portfolio of the big five UK banks."
- "Add Rolls-Royce and BAE Systems to our Defence portfolio, and take Qinetiq
  out."
- "Create a stakeholder portfolio of the UK's financial regulators and the main
  consumer campaign groups."
- "Set up a taxonomy that covers only the environmental categories from the
  Polecat taxonomy."
- "Copy our main taxonomy and add a Data privacy category with the GDPR and
  data breach topics."

If a request names the purpose but not the members ("build me a supply-chain
portfolio"), ask the user for the list. Suggest candidates if that helps, but
don't invent the members and build without checking. A new portfolio or
taxonomy has no analytics until the user publishes it, so tell them to come
back for analysis once it's live.

### How

API keys can't change anything, but the same `graphqlQuery` MCP tool that runs
queries also runs the mutations that build **draft** portfolios and taxonomies —
`createPortfolioFromItems`, `addItemsToPortfolio`, `addTaxonomy`,
`addCategory`, `addTopicToCategory` and similar. Call `graphqlSchema` with
`typeName: "Mutation"` for the full list; it shows only what an agent may run.
Use the MCP tool for these, not curl.

- Resolve names to ids first (`companies`, `stakeholders` or `topics` with
  `search`). Only companies RepVault already tracks can be added.
- Every edit goes to an unpublished draft. Publishing and activation are not
  available to agents: read the result back through `draft { items issues }`,
  then ask the user to review and publish it in Polecat Hub → Settings. A
  published portfolio holds at most 100 items.
- The user needs the contributor role in the organisation. If a call comes back
  unauthorized, say so rather than retrying.
- Each change is recorded against the user and marked as made by an agent.

## Notes

- **Rate limiting.** Each field carries an `@cost` (most analytics fields are
  3500–5000; `stakeholderGroupActivityDrivers` is 10000). The budget is 20000
  points burst, refilling at 1000/second — so roughly four analytics fields per
  query. Split larger requests rather than batching them.
- **`size` is a ceiling, not a target.** Asking for 8 drivers returns however
  many exist, often fewer.
- An empty result with HTTP 200 usually means the focus/taxonomy pairing has no
  coverage, not that the date range is wrong — try the organisation's default
  taxonomy before concluding there's no data.
