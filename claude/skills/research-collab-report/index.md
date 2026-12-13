# Index page structure (one analysis)

The index holds the parts at project level, and links the reports of the analysis. Same
principles, HTML layout and writing rules as `report.md`.

Template: `template/index.html`. Its comments say what each section holds.

## Outline

1. **Provenance** (gray, first line): "Maintained by Claude from the reports below. Analysis
   folder `<repo>:<path>` at `<sha>`. Last update `<date>`."
2. **Background and motivation:** the research question, why it matters, what we know. For
   the whole project, from the spec or plan (link it).
3. **Hypotheses:** one line each, with a stable id (H1, H2) and the plan step that tests it.
4. **Inputs:** the models (runs) and the data that the reports use, in tables.
5. **Reports:** a table grouped by plan step, always one row per report.
6. **Main conclusions:** numbered, only as agreed with Aviv, each with links to the report
   steps that support it. Else "Not yet discussed".

Other findings, caveats and open questions stay in the reports, not on the index.

## Rules

- No new results on the index: each claim links the report step that holds it.
- When a report changes, update its row, and every conclusion that cites a changed step.
- Each report links back to the index (its provenance line).
- A project with several analysis folders can have one more index that links the analysis
  indexes, with relative links between folders.
