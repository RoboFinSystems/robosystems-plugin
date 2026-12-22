---
name: robosystems
description: >-
  Orientation for the RoboSystems MCP server, the open-source knowledge graph for
  finance: accounting and financial-reporting
  knowledge graphs (SEC EDGAR XBRL filings, RoboLedger general ledgers, RoboInvestor
  portfolios). Use whenever "RoboSystems", "RoboLedger", "RoboInvestor", the `sec`
  graph, or a `kg…` graph id is mentioned, to understand what the connection is
  scoped to, which tool family answers an intent, and how to explore a graph
  (schema → example queries → Cypher, plus GraphQL on ledger graphs). For SEC company analysis use the
  sec-filing-analysis skill; for a month-end close use roboledger-close; to load a
  portfolio company's report from a file use roboinvestor-receive-report.
---

# RoboSystems

RoboSystems turns financial data into knowledge graphs that an agent can query
directly over MCP. Every graph is a LadybugDB property graph carrying XBRL-grade
financial semantics, with read-only Cypher on every graph and a typed GraphQL surface on ledger and
investor graphs.

## What you are connected to

One authorization is **one graph**. The consent screen picks it, and the server's
`instructions` field tells you which kind you got:

| Graph | What it is | Tools |
|---|---|---|
| `sec` (shared repository) | Public-company XBRL filings from SEC EDGAR. Read-only. | analytical set; Cypher, no GraphQL |
| A RoboLedger graph (`kg…`) | A customer's general ledger — one reporting group: the group parent and any subsidiaries, each with its own books, chart, calendar and close. Fiscal calendar, journal entries, schedules, reports, forecasts, documents, memory. Reads and role-gated writes. | full set |
| A RoboInvestor graph | Portfolios, securities, positions, and the reports portfolio companies send (shared from RoboLedger, or loaded from a file with `ingest-report`). | portfolio tools, `create-issuer`, `ingest-report` and the report reads; the ledger set too when the graph also carries RoboLedger |
| A subgraph (`kg…_name`) | A workspace hanging off a parent graph; writable Cypher lives here. | parent's set, no memory |

To work on a different graph, reconnect and pick it — there is no switch tool.

**One connection across several graphs.** With an API key, a client can connect
`/v1/mcp/graphs` instead. Its own tools are four: `list-graphs`, `get-tools`,
`call-read-tool` and `call-write-tool`. Every tool this plugin's skills name is
reached through them: `get-tools` with `graph` alone returns that graph's
instructions and tool index, with `names` the full definitions, and the call
tools run one by name with its arguments. There is no current graph: name
`graph` on every call. Calling a graph tool directly on that connection is
refused; go through `call-read-tool` or `call-write-tool`.
Shared repositories never accept writes; on a customer's graph, writes are limited
by the role the user already holds.

A ledger graph is one **reporting group**. The handshake's `instructions` name
the group parent and each subsidiary with its id, and `get-graph-info` lists
them. Every ledger tool takes `entity_id`; omitted, it acts on the group parent,
so a graph with one company needs no entity at all. A subsidiary's books, chart,
calendar and close are its own — name its `entity_id` on every call about it.
`create-entity` adds one. Counterparties, documents and memory are the group's.

Connection is OAuth 2.1 at `https://api.robosystems.ai/v1/mcp`; the client runs
the consent flow the first time a tool is called. A client that sends an API key
in a header connects a graph's own URL, or the every-graph route above. Either
way the connection carries the credential: no skill asks for one. An account with no graph yet is
told to create one at robosystems.ai first.

## Which tool family, given an intent

- **A company's financial statements** → `financial-statement-analysis` (SEC:
  by ticker; a ledger graph after materialization: by report). Current books on
  a ledger graph → `live-financial-statement` — `entity_id` for a subsidiary;
  `scope: consolidated` on the group parent for the whole group (the members
  plus the consolidation entity's eliminations and noncontrolling interest);
  `scope: combined` is the members summed with nothing eliminated.
- **Compare specific metrics across periods or companies** → `build-fact-grid`.
  SEC: plain names (`revenue`, `total_debt`) in `canonical_concepts`, no qname
  needed; a ledger graph: qnames in `elements`.
- **Find the XBRL element a company uses for a line** → read it in that company's
  `financial-statement-analysis` or `information-block` rows.
- **One section of a report read whole** (a note, a details table, its
  breakdowns and footing) → `disclosures` for the map, then `information-block`
  for the one block. SEC: by ticker; a ledger graph: by report.
- **One SEC filing's own text** (cover page, an Item, an exhibit, an 8-K
  earnings release) → `search-text`, then `read-text` from a hit's offset;
  `describe-filing` maps its Items. `sec` only.
- **Narrative: MD&A, risk factors, policies, the tenant's own procedure docs** →
  `search-documents`, then `get-document-section` / `get-document`.
- **Typed reads of ledger data** (fiscal calendar, entries, agents, mappings) →
  `query-graphql` after `get-graphql-schema`. Ledger and investor graphs only —
  shared repositories such as `sec` expose no GraphQL tools.
- **Anything the typed surface doesn't cover** → `read-graph-cypher` after
  `get-graph-schema` and `get-example-queries`.
- **Month-end close** → call `get-close-playbook` first, then follow the
  roboledger-close skill.
- **A portfolio company's report from a PDF or a spreadsheet** → follow the
  roboinvestor-receive-report skill (`create-issuer`, then `ingest-report`).
- **Chart-of-accounts mapping** → `get-unmapped-elements`, `suggest-mapping`,
  `list-mapping-structures`, `get-mapping-summary`.
- **Durable notes across sessions** → `recall` before re-deriving context;
  `remember` to persist a fact or decision; `forget` to retire one.

## Exploring a graph

1. `get-graph-schema` — node labels, relationship types, properties.
2. `get-example-queries` — working Cypher for *this* graph's schema. Copy and
   adapt; don't write a traversal from scratch.
3. `read-graph-cypher` for raw traversal on any graph; `query-graphql` for typed
   reads where the graph offers it (ledger and investor graphs).

Cypher rules that matter on these graphs:

- `read-graph-cypher` is read-only; `CREATE`/`SET`/`DELETE`/`MERGE` are refused.
  `write-graph-cypher` exists only on writable subgraphs, never a parent graph or
  a shared repository.
- Put every relationship from one node in a **single** `MATCH` with comma-separated
  patterns. Chained `MATCH` clauses on the same node can time out.
- **Anchor on the selective node first** (an `Entity`, a `Report`) and reach broad
  nodes like `Structure` last — tens of thousands of filings share a
  `Structure.canonical_type`, and leading with it scans them all.
- Consolidated totals are `Fact {has_dimensions: false}`; segment and geography
  breakdowns are `has_dimensions: true`.
- `Period.period_type` is `instant` / `duration` / `forever`; for durations,
  `duration_type` is `quarterly` / `semi_annual` / `nine_months` / `annual` / `other`.
  `Element.period_type` is the *expected* type for that concept — a different thing.

## Costs and limits

Database reads — Cypher, GraphQL, schema, search, statements, fact grids — consume
no credits. Only server-side AI operations do. Shared repositories carry per-plan
rate limits on MCP calls; batch your questions rather than polling.
