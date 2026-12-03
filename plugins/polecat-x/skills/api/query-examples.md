# PolecatX SQL query examples

Examples for `POST /query/1`. Each one ran against the live API in under 5 s.
Run time depends on the account's entitlements and on how much data matches,
so a wider industry, a longer period or a larger ISIN list can still time out.
If one does, narrow the scope first (fewer companies, a shorter period).

The pattern that keeps queries fast: pick the small set first (companies by
industry or ISIN, one category), then filter `events` by id. Do not filter the
whole `events` view by date and then join.

The 15 ESG categories map to pillars as follows. There is no pillar column.

```sql
CASE WHEN category IN ('Ecosystems & Natural Resource','Toxic Emissions & Waste','Energy & Climate Change','Water Stress','Environmental - Other') THEN 'E'
     WHEN category IN ('Product Safety & Quality','Workforce Conflicts','Impact on Local Communities','Human Rights Concerns','Social - Other') THEN 'S'
     ELSE 'G' END
```

## 1. E/S/G breakdown by month for an industry

`industry` is free text (e.g. `Telecommunications | Telecommunications`), so match it loosely.

```sql
WITH tc AS MATERIALIZED (
  SELECT c.event_id, c.category
  FROM categories c JOIN entities en ON en.id = c.entity_id
  WHERE en.industry ILIKE '%telecom%'
)
SELECT date_trunc('month', e.first_reported) AS month,
       CASE WHEN tc.category IN ('Ecosystems & Natural Resource','Toxic Emissions & Waste','Energy & Climate Change','Water Stress','Environmental - Other') THEN 'E'
            WHEN tc.category IN ('Product Safety & Quality','Workforce Conflicts','Impact on Local Communities','Human Rights Concerns','Social - Other') THEN 'S'
            ELSE 'G' END AS pillar,
       count(DISTINCT e.id)::int AS events
FROM tc JOIN events e ON e.id = tc.event_id
WHERE e.first_reported >= now() - interval '2 years'
GROUP BY 1, 2 ORDER BY 1, 2
```

## 2. Screen a portfolio by ISIN

Rank companies by number of concerning events, with their worst and average score.

```sql
SELECT p.entity_name,
       count(*) FILTER (WHERE p.sentiment = 'concerning')::int AS concerning,
       min(p.score) AS worst_score,
       round(avg(p.score)::numeric, 1) AS avg_score
FROM perspectives p
WHERE p.entity_id IN (SELECT entity_id FROM entity_isins
                      WHERE isin IN ('GB0007980591','US0378331005'))
  AND p.event_id IN (SELECT id FROM events WHERE first_reported >= now() - interval '1 year')
GROUP BY 1 ORDER BY concerning DESC
```

## 3. Category mix per company (pivot)

One column per category, to compare peers side by side.

```sql
WITH bc AS MATERIALIZED (
  SELECT en.name, c.event_id, c.category
  FROM categories c JOIN entities en ON en.id = c.entity_id
  WHERE en.industry ILIKE '%bank%'
)
SELECT bc.name,
       count(*) FILTER (WHERE bc.category = 'Bribery & Fraud')::int          AS bribery_fraud,
       count(*) FILTER (WHERE bc.category = 'Privacy & Data Security')::int  AS privacy_data,
       count(*) FILTER (WHERE bc.category = 'Workforce Conflicts')::int      AS workforce,
       count(*) FILTER (WHERE bc.category = 'Controversial Governance')::int AS governance,
       count(*)::int AS total
FROM bc JOIN events e ON e.id = bc.event_id
WHERE e.first_reported >= now() - interval '1 year'
GROUP BY bc.name ORDER BY total DESC LIMIT 20
```

## 4. Where controversies happen

`country` is free text, mostly 2-letter codes (`US`, `GB`), with variants such
as `UK` next to `GB`. Merge variants before you report totals.

```sql
WITH hr AS MATERIALIZED (
  SELECT DISTINCT c.event_id FROM categories c WHERE c.category = 'Human Rights Concerns'
)
SELECT l.country, count(DISTINCT l.event_id)::int AS events
FROM locations l
WHERE l.event_id IN (SELECT e.id FROM events e
                     WHERE e.id IN (SELECT event_id FROM hr)
                       AND e.first_reported >= now() - interval '1 year')
GROUP BY l.country ORDER BY events DESC LIMIT 25
```

## 5. Which regulators are acting

Use `IN (SELECT ...)` for `involved_parties` — a plain `JOIN` times out.
Party names are as extracted, so the same body can show as `ASIC` and
`Australian Securities and Investments Commission`.

```sql
WITH be AS MATERIALIZED (
  SELECT DISTINCT e.id
  FROM events e
  WHERE e.id IN (SELECT p.event_id FROM perspectives p JOIN entities en ON en.id = p.entity_id
                 WHERE en.industry ILIKE '%bank%')
    AND e.first_reported >= now() - interval '1 year'
)
SELECT ip.name, count(DISTINCT ip.event_id)::int AS events
FROM involved_parties ip
WHERE ip.role ILIKE '%regulator%' AND ip.event_id IN (SELECT id FROM be)
GROUP BY ip.name ORDER BY events DESC LIMIT 20
```

## 6. Fines and penalties

`metric ILIKE '%fine%'` also matches mining metrics such as "iron ore fines
production", so match whole words and exclude those. `value` is free text
(e.g. `Up to A$109 million (US$75.1 million)`): list it, but parse it before
you add values up.

```sql
SELECT e.first_reported::date AS date, en.name, q.metric, q.value
FROM quantitative_impacts q
JOIN events e ON e.id = q.event_id
JOIN entities en ON en.id = q.entity_id
WHERE q.metric ~* '\m(fine|fines|penalty|penalties)\M'
  AND q.metric !~* 'production|ore|pellet'
  AND e.first_reported >= now() - interval '6 months'
ORDER BY e.first_reported DESC LIMIT 50
```

## 7. Remediation rate

The share of concerning events with at least one `remediations` row, per
company. Grouping by `industry` also works, but the industry strings are long
and inconsistent.

```sql
WITH ce AS MATERIALIZED (
  SELECT p.event_id, p.entity_id, p.entity_name
  FROM perspectives p JOIN entities en ON en.id = p.entity_id
  WHERE p.sentiment = 'concerning' AND en.industry ILIKE '%bank%'
)
SELECT ce.entity_name,
       count(*)::int AS concerning,
       round(100.0 * count(*) FILTER (WHERE EXISTS (
         SELECT 1 FROM remediations r
         WHERE r.event_id = ce.event_id AND r.entity_id = ce.entity_id)) / count(*), 1) AS pct_remediated
FROM ce JOIN events e ON e.id = ce.event_id
WHERE e.first_reported >= now() - interval '1 year'
GROUP BY ce.entity_name HAVING count(*) >= 20
ORDER BY pct_remediated DESC LIMIT 25
```

## 8. Alert feed

Recent events with a low score (0–100 scale, 50 neutral, lower is more
concerning). `sample_links` is a JSON array of `{url, source}`; NLA-licensed
links are signed `x.polecat.com/v1/links/...` URLs — give them to the user
as they are.

```sql
SELECT p.entity_name, p.score, e.first_reported::date AS date, p.summary, e.sample_links
FROM perspectives p
JOIN events e ON e.id = p.event_id
WHERE e.first_reported >= now() - interval '7 days' AND p.score < 20
ORDER BY p.score ASC LIMIT 50
```

## 9. Why an event scored as it did

The score parts are in `perspectives`, each 1–5:

- `credibility`: best reporting quality among the sources
- `traffic`: highest audience traffic among the sources
- `tier`: widest reach (1 other, 2 local, 3 industry, 4 national, 5 international)
- `spread`: number of distinct sources (1 = one source, 5 = more than 10)

This example separates wide, low-quality coverage from single-source international coverage.

```sql
SELECT p.entity_name, p.score, p.credibility, p.traffic, p.tier, p.spread,
       left(p.summary, 100) AS summary
FROM perspectives p
JOIN events e ON e.id = p.event_id
WHERE e.first_reported >= now() - interval '30 days' AND p.score IS NOT NULL
  AND ((p.spread >= 4 AND p.credibility <= 2) OR (p.spread = 1 AND p.tier = 5))
ORDER BY p.spread DESC, p.score ASC LIMIT 50
```

## 10. Events that hit several companies

Supply-chain, sector-wide or macro stories. This takes about 4 s for three
months, so do not make the period longer — restrict to an industry or ISIN list instead.

```sql
SELECT p.event_id, count(DISTINCT p.entity_id)::int AS companies,
       string_agg(DISTINCT p.entity_name, ', ') AS names,
       left(min(e.description), 120) AS event
FROM perspectives p
JOIN events e ON e.id = p.event_id
WHERE e.first_reported >= now() - interval '3 months'
GROUP BY p.event_id HAVING count(DISTINCT p.entity_id) > 1
ORDER BY companies DESC LIMIT 25
```

## 11. Longest-running stories

Subtract dates to get whole days. This scans `events` by date, so keep the
period at one year or less.

```sql
SELECT e.id, e.first_reported::date AS first, e.last_reported::date AS last,
       e.last_reported::date - e.first_reported::date AS days_running,
       left(e.description, 120) AS event
FROM events e
WHERE e.first_reported >= now() - interval '1 year'
ORDER BY days_running DESC NULLS LAST LIMIT 20
```

## 12. Sentiment trend per quarter for a peer group

```sql
SELECT p.entity_name, date_trunc('quarter', e.first_reported) AS quarter,
       count(*) FILTER (WHERE p.sentiment = 'positive')::int   AS positive,
       count(*) FILTER (WHERE p.sentiment = 'concerning')::int AS concerning
FROM perspectives p
JOIN entity_isins i ON i.entity_id = p.entity_id
JOIN events e ON e.id = p.event_id
WHERE i.isin IN ('GB0007980591','US0378331005')
  AND e.first_reported >= now() - interval '2 years'
GROUP BY 1, 2 ORDER BY 1, 2
```
