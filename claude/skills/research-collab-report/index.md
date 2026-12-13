# Index page structure (one project or version)

The index holds the parts at project level, and links the reports of the project. Same
principles, HTML layout and writing rules as `report.md`.

Template: `template/index.html`. Its comments say what each section holds.

## Parts

A project has one or more parts. Each report belongs to one part.

- An RQ: a research question (Q1, Q2), with its hypotheses.
- A part that is not an RQ: work the RQs need, with results to inspect, e.g. "Data and EDA",
  "Checks", "Methods".
- Notebook numbers follow the parts (01x = Data and EDA, 02x = Q1, ...).
- One RQ and no other part: drop the part headings. The page stays the same otherwise.

## Outline

1. **Provenance** (gray, first line): "Maintained by Claude from the reports below. Analysis
   folder `<repo>:<path>`, version `<vN>`, at `<sha>`. Last update `<date>`."
2. **Background and motivation:** why the project exists, why it matters, what we know. Then
   the list of parts. From the spec or plan (link it).
3. **Hypotheses:** grouped by RQ, one line each, with an id unique in the project (H1, H2)
   and the reports that test it.
4. **Inputs:** the models (runs) and the data that the reports use, in tables.
5. **Reports:** one table, one header row per part (with its anchor, e.g. `id="q1"`),
   always one row per report.
6. **Main conclusions:** grouped by part, numbered, only as agreed with Aviv, each with
   links to the report sections that support it. Else "Not yet discussed".

Other findings, caveats and open questions stay in the reports, not on the index.

## Rules

- No new results on the index: each claim links the report section that holds it.
- When a report changes, update its row, and every conclusion that cites a changed section.
- Each report links back to the index (its provenance line) and to its part (`index.html#q1`).
- Versions: each version has its own index. Do not link old versions.
