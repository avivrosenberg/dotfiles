---
name: research-collab-report
description: Build or update a local HTML report that holds all the results of one analysis notebook or script (figures, tables, methods, how to interpret, observations), plus a linked index page per project (analysis folder or version). Part of the research-collab loop - a way to present results to Aviv for review. Use when Aviv asks for a report of a notebook or script, asks to update one, or after a notebook or script with a report was re-run (offer first). Local files only; publish only when Aviv asks.
---

# Research-collab report

A local HTML page per analysis notebook or script, with all its results.
An index page per project links them.

```
project = analysis folder (analyses/<name>)
 +- version (optional: v1, v2, ...; each one self-contained)
    +- index.html
       +- part: an RQ (Q1, Q2), or a part that is not an RQ ("Data and EDA", "Checks")
          +- report = one notebook or script (010-data.html)
             +- section (2. Does the gap shrink?, id="s2")
                +- Methods: numbered steps
```

- Small project: one part (or one RQ), a few reports.
- Large project: several RQs and non-RQ parts, each with several reports.
- Notebook numbers follow the parts, e.g. 01x = Data and EDA, 02x = Q1, 03x = Q2.

- Inline results in the chat are for fast iteration.
- The reports are the persistent view.

Design files:

- Report page: `report.md`. Read it before you write or restructure a report.
- Section block: `template/section.html` (Methods and Outputs toggles).
- Index page: `index.md` and `template/index.html`.

**Facts only by default.**

- Write what the figures and tables show.
- Conclusions and interpretations are Aviv's.
- Add only the ones he stated, in the chat, the spec or the project records.
- Otherwise write "Conclusion: not yet discussed".

**Results, not history.** A report shows the analysis as it is now, and its results.

- Leave out: bugs found and fixed, values "before the fix", comparisons with old or
  superseded runs, outputs the code no longer makes, review or decision stamps.
  These go to the project records.
- State a method choice, with a reason if known ("ceiling: pooled over all test
  triplets, because..."), not by who/when decided, e.g. not "decided by Aviv on <date>".
- No dependence on earlier versions of the analysis/report.
- Changelog (appendix): one line per version that says what the page shows. No story.

## Files

- Location: `reports/` next to the `figures/` and `tables/` of the same output root.
  - The output root is the out dir in the project's `consts.py` (`BASE_OUT_DIR`, or the
    out dir of the current version).
  - Default: `<repo_out_dir>/<analysis_name>/[<version>/]reports/`, git-ignored.
  - brain-bugs: `out/analyses/` (constant `ANALYSES_OUT_DIR`, shared by all worktrees).
- One report per notebook or script, with the notebook name: `reports/010-data.html`.
- One index per project or version: `reports/index.html`.
- `reports/assets/`: copy `template/report.css` and `template/report.js` from this skill when missing.
  - They give the tabs and the figure zoom.
- Figures: relative links to the saved files (`../figures/020-gap/fig.png`), not copies.
- Tables: built from the saved CSV files or the notebook outputs.

**Versions.** A project can start over in a new version folder (`v3/`) when its direction
changes.

- Work only in the current version.
- Never edit the reports of an old version.
- A new version gets a new `reports/` folder, its own index and assets, and no links to old
  versions.

## Build a report

1. **Repo conventions:** the "Analysis reports" section of the repo's `CLAUDE.local.md`.
   - If it is missing, ask Aviv.

2. **Inputs:**
   - the spec;
   - the notebook or script and its modules;
   - saved figures and tables, and printed outputs;
   - the runs;
   - the git SHA of each repo (plus uncommitted changes).

   The code is the source of truth for the methods.

3. **Check the inputs:** outputs missing or older than their code, partial runs, WIP results.
   - Tell Aviv.
   - WIP results stay off the page.

4. **Look at every figure** and note what it shows before you read the notebook markdown.

5. **Write** with `report.md` and `template/section.html`. Check each section:
   - Methods: numbered steps from the data to the shown result, each with In and Out
     lines, the How (equations) apart from the Out, and the Code on its own line;
   - each symbol is defined in the toggle, or linked to the shared definitions;
   - the `research-methods` checklist is covered (or "n/a"); it is a check, not the layout;
   - output file paths are only in the Outputs toggle;
   - each figure has "How to interpret";
   - each non-trivial method has its diagram.

6. **Index:** create or update `index.html` with `index.md` and `template/index.html`.

7. **Check the render once** in the browser pane (light and dark):
   - images load, and a click on a figure opens the zoom;
   - math renders;
   - toggles, tabs and links work;
   - nothing overlaps.

   Make one pass of fixes, no loop.

8. **Tell Aviv** the path and the open questions:
   - unknown method details;
   - sections with no agreed conclusion.

## Update a report

- After a notebook or script with a report is changed and re-run, offer to update its report.
- Update only the changed sections.
  - Diff the code since the provenance SHAs, and compare the outputs.
  - Keep the rest, and keep Aviv's requested changes.
- A fix to a figure or a term goes to its source (notebook or script) first.
  - Then it goes to every report, index and deck that uses it.
- Update the provenance, the changelog (appendix) and the index.
  - Index: the row, and every conclusion that cites a changed section.
- Tell Aviv in one short list what changed: added, changed, removed.
