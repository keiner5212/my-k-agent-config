---
name: data-visualization
description: >-
  Choose the right chart for the data, encode color with intent, keep the figure accurate, and
  make it readable without color. Use for dashboards, reports, published figures, plots, and
  any dataset that has to be read as a decision, not decoration.
source: >-
  Adapted from anthropics/knowledge-work-plugins data-visualization (Apache-2.0) and Claus
  Wilke, Fundamentals of Data Visualization. Changes: house structure, color roles from Wilke,
  added critique rubric.
---

# Data Visualization

## Mental model

A chart answers one question. If it has no question, no comparison, and no next decision, it is
decoration with axes.

Three jobs of color, from Wilke: qualitative for finite distinct categories, sequential for
ordered magnitude, diverging for a meaningful center. A fourth, accent, desaturates the
baseline and saturates only the highlighted series.

Encode data, not decoration. Every visual decision must survive being printed in grayscale.

## Chart selection

| What you are showing | Best chart | Alternatives |
|---|---|---|
| Trend over time | Line | Area, when cumulative or composition matters |
| Comparison across categories | Vertical bar | Horizontal bar for many or long labels |
| Ranking | Horizontal bar | Dot plot, slope chart for two periods |
| Part to whole | Stacked bar | Treemap for hierarchy, waffle for shares |
| Composition over time | Stacked area | 100% stacked bar when proportion is the point |
| Distribution | Histogram | Box plot for groups, violin, strip plot |
| Correlation, two variables | Scatter | Bubble when a third variable carries size |
| Correlation, many variables | Heatmap | Pair plot |
| Geographic patterns | Choropleth | Bubble map, hex map |
| Flow between stages | Sankey | Funnel for sequential stages |
| Performance against a target | Bullet | Gauge, for a single KPI only |
| Many KPIs at once | Small multiples | Separate charts per KPI |

| Avoid | Why | Use instead |
|---|---|---|
| Pie beyond about 6 categories | Humans compare angles badly | Bar chart |
| 3D anything | Distorts perception, adds no information | Flat 2D with a clear baseline |
| Dual axis | Implies a correlation the axes do not prove | Two panels, or index both to a common base |
| Stacked bar with many categories | Middle segments are hard to compare | Small multiples or grouped bars |
| Donut for a single KPI | Weak at partial comparison | A number with a sparkline |

## Color rules

- Highlight the story: one saturated accent for the key series, everything else desaturated.
- Sequential data gets a single-hue ramp, light to dark.
- Diverging data gets two hues with a neutral midpoint, balanced so magnitude reads the same on
  both sides.
- Categorical data gets at most 6 to 8 clearly distinct hues, all with equal emphasis.
- Never encode with red and green alone. About 8% of men have a red-green deficiency. Use
  blue and orange as the primary pair, and pair color with shape, line style, pattern, or a
  direct label.
- Okabe-Ito is the safe categorical set; ColorBrewer Dark2 is the common alternative.
- A chart must work with the color removed.

## Typography and layout

- The title states the insight: "Revenue grew 23% YoY" beats "Revenue by Month".
- The subtitle carries context: date range, filters applied, data source.
- Label axes with units. Never rotate axis labels 90 degrees when a shorter label or a wrap
  will do.
- Label key points, not every bar.
- Remove chart junk: gridlines, borders, and backgrounds that carry no information.
- Sort categories by value, unless there is a natural order such as months or stages.
- Time series wants an aspect ratio between 3:1 and 2:1. Comparisons can be squarer.
- Give each figure room. Crammed charts read as one object.

## Accuracy rules

- Bar charts start at zero. A bar from 95 to 100 exaggerates a 5% difference.
- Line charts may use a non-zero baseline when the range of variation is the point.
- Use the same axis range across panels that will be compared.
- Show uncertainty: error bars, confidence intervals, or ranges.
- Label the axes. Never make the reader guess what the numbers mean.
- Keep proportional ink: the visual weight of a mark should match the value it encodes.
- Never use 3D, and never use a shadow or gradient that encodes nothing.

## Accessibility

- Never rely on color alone: add pattern fills, line styles, direct labels, or marker shape.
- Test with a colorblind simulator.
- Provide alt text that describes the key finding, plus a data table alternative for complex
  figures.
- Keep labels at a 10pt minimum and titles at 12pt.
- Do not convey information through spatial position alone.
- Check that the figure survives black and white printing.

## Python patterns

```python
import matplotlib.pyplot as plt
import matplotlib.ticker as mticker
import seaborn as sns

plt.style.use('seaborn-v0_8-whitegrid')
plt.rcParams.update({
    'figure.figsize': (10, 6),
    'figure.dpi': 150,
    'font.size': 11,
    'axes.titlesize': 14,
    'axes.titleweight': 'bold',
    'axes.labelsize': 11,
    'xtick.labelsize': 10,
    'ytick.labelsize': 10,
    'legend.fontsize': 10,
})

# Categorical set that survives deuteranopia and protanopia
PALETTE_CATEGORICAL = ['#4C72B0', '#DD8452', '#55A868', '#C44E52', '#8172B3', '#937860']
PALETTE_SEQUENTIAL = 'YlOrRd'
PALETTE_DIVERGING = 'RdBu_r'
```

Bar chart, sorted, with value labels and no chart junk:

```python
df_sorted = df.sort_values('metric', ascending=True)
bars = ax.barh(df_sorted['category'], df_sorted['metric'], color=PALETTE_CATEGORICAL[0])
for bar in bars:
    ax.text(bar.get_width() + 0.5,
            bar.get_y() + bar.get_height() / 2,
            f'{bar.get_width():,.0f}', ha='left', va='center', fontsize=10)
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
```

Histogram with mean and median reference lines:

```python
ax.hist(df['value'], bins=30, color=PALETTE_CATEGORICAL[0], edgecolor='white')
ax.axvline(df['value'].mean(), color='red', linestyle='--', linewidth=1.5, label='Mean')
ax.axvline(df['value'].median(), color='green', linestyle='--', linewidth=1.5, label='Median')
```

Heatmap and small multiples:

```python
sns.heatmap(pivot, annot=True, fmt=',.0f', cmap=PALETTE_SEQUENTIAL, linewidths=0.5)

fig, axes = plt.subplots(n_rows, n_cols, figsize=(5 * n_cols, 4 * n_rows), sharex=True, sharey=True)
```

Number formatting on an axis:

```python
def format_number(val, format_type='number'):
    if format_type == 'currency':
        if abs(val) >= 1e9:
            return f'${val / 1e9:.1f}B'
        if abs(val) >= 1e6:
            return f'${val / 1e6:.1f}M'
        if abs(val) >= 1e3:
            return f'${val / 1e3:.1f}K'
        return f'${val:,.0f}'
    if format_type == 'percent':
        return f'{val:.1f}%'
    if abs(val) >= 1e9:
        return f'{val / 1e9:.1f}B'
    if abs(val) >= 1e6:
        return f'{val / 1e6:.1f}M'
    if abs(val) >= 1e3:
        return f'{val / 1e3:.1f}K'
    return f'{val:,.0f}'

ax.yaxis.set_major_formatter(mticker.FuncFormatter(lambda x, p: format_number(x, 'currency')))
```

Interactive chart, when the reader needs to explore rather than read:

```python
import plotly.express as px

fig = px.line(df, x='date', y='value', color='category', hovermode='x unified')
fig.write_html('chart.html')
```

Prefer a static figure when the finding must survive being pasted into a document.

## Checklist before shipping a figure

- [ ] The chart type matches the data relationship.
- [ ] The title states the finding.
- [ ] The axes are labeled with units.
- [ ] Bars start at zero, or the reason is stated.
- [ ] The figure works without color.
- [ ] Categorical series use at most 6 to 8 hues.
- [ ] Uncertainty is shown where the data has it.
- [ ] The source and the date range are noted.
- [ ] A data table or text alternative exists for anything complex.
- [ ] Removing half the decoration would not improve clarity. If it would, remove it.

## Refs

- https://github.com/anthropics/knowledge-work-plugins
- https://clauswilke.com/dataviz/
- https://www.w3.org/WAI/WCAG22/quickref/
