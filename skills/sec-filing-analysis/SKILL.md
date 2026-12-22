---
name: sec-filing-analysis
description: >-
  Analyze a public company from its SEC EDGAR XBRL filings on the RoboSystems `sec`
  graph: statements by ticker or CIK, cross-period and cross-company metric
  comparisons by plain concept name, one disclosure section read whole,
  and full-text search over 10-K/10-Q narrative and one filing's own text,
  8-K earnings releases included. Use for questions like "show me NVIDIA's
  income statement", "compare gross margin across the last eight quarters",
  "which filers mention goodwill impairment", or any request that names a
  ticker, CIK, 10-K, 10-Q, 8-K, or XBRL concept.
---

# SEC filing analysis on the `sec` graph

The `sec` graph is a curated, read-only knowledge graph of public-company XBRL
filings. There is no general ledger here and nothing to write; every tool is an
analytical read. Rate limits apply per plan, so prefer one well-chosen call over
many exploratory ones.

**On the every-graph connection** (`/v1/mcp/graphs`, one connection across
several graphs) the tools named here are not called by name: find one with
`get-tools`, run it with `call-read-tool` or `call-write-tool`, and name the
graph on every call. The `robosystems` skill says more.

## The ladder — cheapest tool that answers

1. **`financial-statement-analysis`** — a whole statement for one company.
   `ticker` is required on `sec`; `statement_type` is `income_statement`,
   `balance_sheet`, `cash_flow_statement` or `equity_statement`. Without
   `report_id` it auto-resolves the latest matching filing (`period_type`
   `annual` → 10-K/20-F/40-F; `quarterly` → 10-Q; `instant` for balance-sheet
   facts). Returns deduplicated consolidated facts ordered by period, plus the
   `resolved_report`. Start here for "show me X's statement".
2. **`build-fact-grid`** — *specific* metrics across any mix of periods and
   entities. For a statement line give plain names in `canonical_concepts`
   (`revenue`, `gross_profit`, `net_income`, `total_assets`); an unknown name
   returns the full list. Each is answered from the standardized row, whatever
   tag the company used, or from the company's own tag where it has no
   standardized value: `source` says which, and `filed_as` lists the tags behind
   a standardized value. For anything else, or a company the name returns
   nothing for, find the line in that company's `financial-statement-analysis`
   or `information-block` rows and pass its qname in `elements`.
   Set `period_type` for duration concepts, `entities` for multi-company
   comparisons, and raise `limit` when `truncated` comes back true. This is the
   tool for "compare A and B" and "trend over N periods".
3. **`disclosures`** → **`information-block`** — one section of a filing read
   whole. `disclosures` (by `ticker`) is the cheap map: one row per note or
   statement, or with `topic` one family's blocks and their ids.
   `information-block` reads one block: rows in filing order, the breakdowns
   by its own axes, the calculation footing, the text blocks. It is the
   expensive call — one block per call, found through `disclosures` first.
   Use it for "how does long-term debt break down" or "does the tax rate
   reconciliation foot".
4. **`search-documents`** — BM25 keyword search across filing narrative and
   iXBRL disclosure sections; `semantic: true` adds vector ranking. Filter with
   `entity`, `form_type`, `fiscal_year`, `section` (`item_1a`, `item_7`, …) or
   `element` (find disclosures carrying a given XBRL fact). Follow a hit with
   **`get-document-section`** for the full text; iXBRL hits carry
   `xbrl_elements` you can pass to `build-fact-grid` as `elements` — the bridge
   from narrative back to numbers. It finds *which* filings discuss something.
5. **`search-text`** → **`read-text`** — *where* one filing says something, in
   its whole text as filed: cover page, footnotes, exhibits. Give `ticker`
   (`form: '8-K'` for the latest earnings release with its exhibits, or
   `accession` for one filing); `read-text` pages on from a hit's `offset`.
   `describe-filing` maps the filing's Items with their offsets, to read a
   whole Item such as MD&A.
6. **`read-graph-cypher`** — when the shaped tools don't fit. Always run
   `get-example-queries` first; the patterns below are the ones that matter.

## Cypher patterns that work here

Annual revenue for one company, from the standardized rows — one element per
concept across US GAAP filers, one value per period. `fiscal_period` is `FY` or
`Q1` to `Q4`:

```cypher
MATCH (ent:Entity {ticker: 'NVDA'})<-[:FACT_HAS_ENTITY]-(f:Fact {has_dimensions: false})-[:FACT_HAS_ELEMENT]->(e:Element),
      (f)-[:FACT_HAS_PERIOD]->(p:Period)
WHERE e.qname = 'rs-gaap:Revenues' AND f.fiscal_period = 'FY'
RETURN DISTINCT f.fiscal_year AS fiscal_year, p.end_date AS period_end, f.value AS revenue
ORDER BY period_end DESC LIMIT 10
```

The same line as filed, under either revenue tag:

```cypher
MATCH (f:Fact {has_dimensions: false})-[:FACT_HAS_ELEMENT]->(e:Element),
      (f)-[:FACT_HAS_ENTITY]->(ent:Entity {ticker: 'NVDA'}),
      (f)-[:FACT_HAS_PERIOD]->(p:Period {duration_type: 'annual'})
WHERE e.qname IN ['us-gaap:Revenues', 'us-gaap:RevenueFromContractWithCustomerExcludingAssessedTax']
  AND f.numeric_value IS NOT NULL
RETURN ent.ticker, e.qname, p.end_date, f.value AS revenue
ORDER BY p.end_date DESC LIMIT 10
```

A whole statement via the presentation structure — anchor on the entity, reach
`Structure` last. A filing that presents one combined statement of operations
and comprehensive income classifies it `comprehensive_income`, so try that when
`income_statement` comes back empty:

```cypher
MATCH (ent:Entity {ticker: 'NVDA'})<-[:FACT_HAS_ENTITY]-(f:Fact {has_dimensions: false})-[:FACT_HAS_ELEMENT]->(e:Element),
      (f)-[:FACT_HAS_PERIOD]->(p:Period {duration_type: 'annual'}),
      (fs:FactSet)-[:FACT_SET_CONTAINS_FACT]->(f),
      (s:Structure {canonical_type: 'income_statement'})-[:STRUCTURE_HAS_FACT_SET]->(fs)
WHERE f.numeric_value IS NOT NULL
RETURN DISTINCT e.qname, f.value AS value, p.end_date
ORDER BY p.end_date DESC LIMIT 40
```

Segment breakdowns — flip the dimension flag:

```cypher
MATCH (f:Fact {has_dimensions: true})-[:FACT_HAS_ELEMENT]->(e:Element),
      (f)-[:FACT_HAS_DIMENSION]->(d:Dimension)
WHERE e.qname = 'us-gaap:Revenues' AND f.numeric_value IS NOT NULL
RETURN d.axis_uri, d.member_uri, f.value LIMIT 10
```

## Rules of the road

- **Consolidated vs dimensional.** `has_dimensions: false` is the consolidated
  total; `true` is a segment/geography/member breakdown. Mixing them double-counts.
- **Name each filer's elements.** Filers tag the same concept differently. In
  Cypher, read the standardized `rs-gaap` row, or take each filer's qnames from
  its `financial-statement-analysis` rows, filter `e.qname IN [...]` and return
  `e.qname` beside each value. IFRS filers and some US filers have no
  standardized rows, and segment breakdowns exist only on the filer's own tags.
- **Periods.** Income-statement and cash-flow facts are `duration` with a
  `duration_type`; balance-sheet facts are `instant`. Filter accordingly or you
  get an empty or mixed result.
- **Return `f.value`.** Read a fact's number from `f.value`, its exact text,
  and keep `f.numeric_value` for the `IS NOT NULL` filter. `RETURN DISTINCT`:
  a fact restated in later filings appears more than once.
- **Anchor selectively.** Lead every `MATCH` with an `Entity` or `Report`; never
  with `Structure`, `Element` or `Period` alone. Always `LIMIT`.
- **One `MATCH`, comma-separated patterns** for multiple relationships from the
  same node.
- **Numbers vs prose.** Cypher and the shaped tools answer with numbers;
  `search-documents` and `search-text` answer with prose, and
  `information-block` gives a section's numbers with its text beside them. A
  complete analysis usually needs both: the figure, then the disclosure that
  explains it.
- **Fiscal calendars vary.** NVIDIA's fiscal 2026 ended 2026-01-25. Use
  `fiscal_year` / `fiscal_period` filters from the report's own focus rather
  than calendar assumptions.

## Worked shape

"Compare NVIDIA's gross margin across its last eight quarters":

1. `build-fact-grid` with `entity: NVDA`,
   `canonical_concepts: ["revenue", "gross_profit"]`, `period_type: quarterly`,
   `limit: 40`.
2. Compute margin per period from the returned pairs. A fourth quarter is never
   filed on its own: its standardized value is the year less the first nine
   months. Where `source` is `filed`, the fourth quarter is missing — say so.
3. If the trend needs explanation, `search-documents` with `entity: NVDA`,
   `section: item_7`, query "gross margin" — and cite the section.
