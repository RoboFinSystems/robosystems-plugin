# Deck contract

The deck is an outline before it is slides: one entry per slide, written from
the checked figures, shown to the user, then rendered in the form the client
makes. Whatever the form, the content follows this contract, so two packs built
in two different clients carry the same figures, the same sources and the same
discipline.

Every slide has a `kind` and, where the kind has a header, an **eyebrow** (a 2–4
word beat name, numbered), a **headline** (the point of the slide, as a
sentence), a **subhead** (period, scenario, unit) and a **source line** (the
tools the numbers came from).

The cover names the legal entity from the ledger, the title, the period ("Q3
FY2026 · quarter ended 31 August 2026") and the date prepared.

## Slide kinds

| Kind | Use it for | Holds |
|---|---|---|
| cover | Page 1. Carries the attestation. | headline, subhead, attestation lines (label and value) |
| section | A divider between parts of the pack. | number, headline, one-line lead |
| bullets | Executive summary, risks, the asks. | bullets, numbered or not, an optional rail of stats |
| kpi | The scoreboard. | cards: label, value, delta against the prior period or plan, tone, a note |
| statement | A financial statement with comparatives. | columns, rows, unit, footnote |
| table | Any other table (controls, provenance). | as statement |
| chart | A trend or a comparison. | categories, one or two series, unit, one takeaway line |
| split | An argument beside its evidence. | bullets on one side, a short table or KPI cards on the other |
| callout | One number that is the whole point. | label, value, tone, one line of context |

### Rows

A row has a label and one value per column. Indent sub-lines one or two levels.
Mark subtotals and totals, with a rule above a total. Colour positive green and
negative red only in a variance column, never in the statement body.

### Series

Two series at most: actuals and plan, or the plan before and after a revision.
A third series means small multiples, not a third colour. A period with no
value is left empty, which is how the seam between actuals and forecast is
drawn. Draw projected values dashed.

### Units

Say the unit in the subhead: dollars, thousands, millions. Keep raw figures in
base currency units and scale them once for display. **Several ledger reads
return minor units** — `openBalanceCents` is cents. Convert once, on the way in,
and never mix the two on one slide.

### Tone

Tone is positive, negative, warning or neutral. It colours a delta, a
highlighted row or a callout. **Set it deliberately**: a writedown, a missed
plan and a covenant breach all read as neutral emphasis unless you say
otherwise. Status colours are for tone only, never a series colour.

## Capacity

A slide that holds too much is a slide the board does not read. Stay inside
these, whatever the form:

| Rule | At most |
|---|---|
| statement or table rows | **9**, or 8 with a footnote |
| bullets | **8**, or 6 beside a rail of stats |
| KPI cards | **6** |
| chart categories | about **11** with full labels; more only with short ones |
| split slide | 5 bullets beside a table of up to 9 rows |
| chart series | **2** |

**When something does not fit, move it — never delete it.** A row that will not
fit rolls into an "All other (n)" line with the detail moved to an appendix
table; a figure that will not fit goes in the subhead or the footnote. The
board losing a number to a layout constraint is the one outcome this contract
exists to prevent.

## Check the render

Before handing the deck over, look at every rendered slide against the outline:

- nothing cut off or running over the footer
- no card, row or series dropped
- no axis labels colliding
- every figure the same as in the outline, in the same unit

Fix the content, not the layout, when something does not fit: split the slide or
move detail to the appendix.

## Revisions

A revision is a new version (`…-v2`). **Never overwrite a deck that has been
presented** — the record has to match what the board saw.
