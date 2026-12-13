---
name: self-explanatory-figures
description: >
  Rules to make a figure self-explanatory: descriptive titles, units on every axis, named
  statistics, defined CIs, and legends below the axes. Use whenever you create or change a plot
  or figure (matplotlib, seaborn, notebooks, analysis modules, reports, Notion or Slack figures),
  and before you show a figure to Aviv.
---

# Self-explanatory figures

A reader must understand a figure without the code, the notebook text or the chat. Apply all the
rules below to every figure, then render it and look at it.

## Choose the plot

- Choose the plot for the question. Compare values: bars with uncertainty. Compare
  distributions: violins, box plots or ECDFs, with points (not bars of means). Show a relation
  between two variables: scatter. This list is not complete. Do not use a scatter plot to
  compare groups. Small multiples instead of many overlaid lines.
- One topic per figure. Show the pooled value next to the groups.
- Mention the unit of analysis and data size.
- Show uncertainty (CIs) and say how it was computed.
- Show the raw data when N is small.
- Same quantity, same axis range across panels, unless stated.
- Colorblind-safe colors. One entity, one color, in all figures of a document. A difference or
  derived quantity gets its own color, not the color of one input.
- One direction for "better" or "closer" on all axes of a document. If the raw quantity runs the
  other way (distance and similarity), convert it, and say so.
- Mark reference values (chance, null, pooled) with labeled lines.

## Rules

1. **Descriptive title.** Give the metric, the data and the model (or method).
   - Good: "task decoding accuracy per recording device (test segments)".
   - Bad: "t", "scores", "game_id".
   - Format: the figure title is bold, left-aligned, in a larger font (about 14 pt), and says what
     is shown. Panel titles are small (about 10-11 pt).
   - Below it, 1-2 short plain (not bold) lines say how to read the figure (what the number
     is, which direction is better, what a marker position, a color or 0 means). The title and these lines have no conclusions and no
     observations. Never use the words "how to interpret". Keep them concise.
   - **Short title.** Only the key details of what is shown: the quantity, the data, the
     model or method. About 8 words; never more than one line.
     - Method details go in the reading lines or the panel titles.
     - Leave out run details (fold, seed, dose, run id, config name): they go in a small
       gray footnote at the bottom left of the figure, below the legend (about 7 pt,
       e.g. "fold 0, seed 1234, run abc123").
   - **The title and the reading lines are not wider than the axes.** A text that is wider than
     the axes makes `bbox_inches="tight"` extend the figure, which leaves a large empty space at
     the right. Shorten the text; break a reading line into 2 lines only if it is still too
     long. Do not make the font smaller to fit.
   - **Every panel has a title** that says what that panel shows: the specific quantity (e.g.
     "ratio: trained rows / untrained rows", "difference: model A - model B"), the subset, or the
     comparison. The figure title gives the general meaning; the panel title gives the specific
     meaning. Put the panel title above the panel, horizontal.

2. **Short axis labels, with units.** An axis label gives a short name of the quantity and its
   unit or range. It does not carry the meaning of the panel.
   - Crucial information must never go only in a vertical label: what the quantity is, what it is relative to, which data or model.
   - Put crucial information in the figure title (general) and the panel title (specific).
   - Good y labels: "ratio (1 = same)", "RMS (embedding units)", "ROC AUC (0.5 =
     chance)", "age (years)", "share of sessions (0-1)", "Cohen's d (pooled SD units)".
   - Example: panel title "ratio: model A / model B"; y label "ratio (1 = same)".
   - The same applies to x labels. 
   - Keep axis labels under 3 words plus the unit, on one line. If a label needs 2 lines
     or a full sentence, move the meaning to the panel title.
   - Categorical axes also get a label, e.g. "headset (serial)", "true class (decoder label)".

3. **No bare symbols.** Never label an axis, color bar or legend entry only "t", "z", "d", "T"
   or "p". Name the statistic in words and define it once in the figure (title, reading lines
   or panel title; a short axis label can then use the name).
   - Example: axis "z (T in null SDs)"; suptitle "z = (T - null mean) / null SD, T =
     score(headset) - score(all other headsets); null from permutations of the headset labels over
     subjects".

4. **Name every interval.** Say what an error bar, band or interval is, and how it was computed.
   - Example: "95% CI (bootstrap over the subjects of the headset)", "95% range of the
     permutation null".

5. **Label the reference lines with their values.** A pooled, chance or threshold line gets a
   legend entry with its value, e.g. "all headsets pooled (0.796)", "|z| = 3 (effect-size gate)",
   "chance (0.5)".

6. **Legend below the axes, in one horizontal row.** Do not put the legend on top of the data.
   The legend explains every mark: points, error bars, dashed lines, colors, highlighted points,
   bold tick labels, box plots ("box: median and quartiles; whiskers: 1.5 IQR"). Name colors in
   the legend, not in text below the figure.
   - **One shared legend only when the panels share the marks and their meaning** (small
     multiples: the same line, color or marker means the same thing in each panel).
   - **If the panels show different things** (a different quantity, a different plot type, or
     a mark that means one thing in panel A and another in panel B), do not use one shared
     legend. A legend entry that describes two panels ("left: X; right: Y") is long and makes
     the reader read text about another panel first. Instead, do one of these:
     - Give each panel its own legend, in an empty area of the panel (not on the data) or
       below that panel.
     - Split the panels into separate figures.
   - Each legend entry describes one mark in one meaning. Keep it short (a few words).

7. **Explain encodings that are not marks.** If tick labels are bold, starred or colored, say
   why (in the legend or the title), e.g. "bold: QC-flagged headset".

8. **Color bars have a label** with the quantity and unit, and say what the center or sign
   means for a diverging map, e.g. "recall difference (> 0: better than pooled)".

9. **Render and look.** Save the figure with `bbox_inches="tight"` (so legends below the axes
   are kept), open the image, and check for overlap, cut labels, empty panels, unreadable tick
   labels and legends that hide data.

## Matplotlib patterns

Legend below one axes (all entries in one row):

```python
ax.legend(
    loc="upper center",
    bbox_to_anchor=(0.5, -0.1),  # below the x label; lower it if the x label has 2 lines
    ncol=len(handles),
    frameon=False,
    fontsize=8,
)
```

Legend below all panels of a figure (call after `fig.tight_layout()`):

```python
fig.legend(handles, labels, loc="upper center", bbox_to_anchor=(0.5, 0.0),
           ncol=len(handles), frameon=False, fontsize=8)
fig.savefig(path, dpi=110, bbox_inches="tight")
```

Legend entries for marks that have no label (proxy artists):

```python
from matplotlib.lines import Line2D
from matplotlib.patches import Patch

handles = [
    Line2D([], [], marker="o", linestyle="", color="#2a78d6"),  # a point
    Line2D([], [], color="#52514e", linewidth=1),  # an error bar
    Line2D([], [], color="#52514e", linestyle="--"),  # a reference line
    Patch(fill=False, edgecolor="black"),  # an outlined cell
]
```

Bold left title and 1-2 reading lines above all axes (call after `fig.tight_layout()`):

```python
inv = fig.transFigure.inverted()
x0 = min(ax.get_position().x0 for ax in fig.axes)  # leftmost axes edge
y1 = max(ax.get_tightbbox().transformed(inv).y1 for ax in fig.axes)  # top, with panel titles
sub = fig.text(x0, y1 + 0.02, "How the marks read.\nSecond line.", ha="left", va="bottom", fontsize=9)
sub_top = sub.get_window_extent().transformed(inv).y1
title = fig.text(x0, sub_top + 0.01, "What is shown", ha="left", va="bottom", fontsize=14,
                 fontweight="bold")
fig.canvas.draw()
x1_axes = max(ax.get_position().x1 for ax in fig.axes)  # rightmost axes edge
for text in (title, sub):
    x1_text = text.get_window_extent().transformed(inv).x1
    assert x1_text <= x1_axes, f"text wider than the axes, shorten it: {text.get_text()!r}"
fig.savefig(path, dpi=110, bbox_inches="tight")
```

Run details as a small gray footnote below the legend (call after the legend):

```python
y0 = min(a.get_tightbbox().transformed(inv).y0 for a in [*fig.axes, *fig.legends])  # bottom
fig.text(x0, y0 - 0.01, "fold 0, seed 1234, run abc123", ha="left", va="top", fontsize=7,
         color="gray")
```

When a module draws many figures, keep the shared texts (the definition of a statistic, the CI
text, the meaning of bold labels) as constants, so all figures use the same words.

## Checklist (before you show a figure)

- Title: metric, data, model or method.
- Title bold, left, about 14 pt; 1-2 plain lines below say how to read the figure; no conclusions.
- Title short (about 8 words, one line), no run details (fold, seed, run id); those are in
  a small gray footnote at the bottom left. Title and
  reading lines not wider than the axes; no empty space at the right of the saved image.
- Each panel has a title with its specific meaning (ratio of what, difference of what, subset).
- Each axis (x and y): short name and unit (or range), one line; categorical axes labeled. No
  crucial meaning only in an axis or color-bar label.
- No bare symbol; each statistic named and defined.
- Each interval named, with its method.
- Reference lines in the legend, with values.
- Legend below the axes, one row, explains every mark and encoding.
- One shared legend only if all panels share the marks and their meaning; else one legend per
  panel or separate figures. No legend entry of the form "left: X; right: Y".
- Chart type fits the question; same color for the same entity as in the other figures; same
  direction of "better" on all axes.
- Color bars labeled.
- Rendered and looked at.
