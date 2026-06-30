---
name: data-visualization
description: "Generate charts, tables, KPI cards, progress rankings, timelines, and period comparisons from AI analytical output. Primary: ECharts inline tags. Advanced: full echart-option JSON. Fallback: Python/Plotly for exports."
version: 3.0.0
languages: python, sql
---

# Data Visualization Skill

## Overview

Use this skill when the user asks to visualize data, view trends, rankings, comparisons, metrics, timelines, or reports.

Choose the **most appropriate component** for the data shape — do not always default to chart or table.

## Quick Decision Matrix

| Data shape | Best component |
|-----------|---------------|
| Time-series, trend, distribution | `<chart-data>` (single-series) or `<echart-option>` (multi-series) |
| Rows & columns, query results | `<table-data>` |
| 3–8 KPI numbers with optional % change | `<metric-cards>` |
| Ranked items with magnitude comparison | `<progress-list>` |
| Events ordered in time, workflow steps | `<timeline>` |
| Two periods side-by-side (YoY, MoM) | `<stat-compare>` |
| Needs download / export | Plotly → PNG + HTML + CSV |

**All tags are rendered inline in the UI with an "Open as HTML" button. Never use markdown tables or ASCII art.**

---

## Method 1 — Inline ECharts: `<chart-data>`

Output `<chart-data>` JSON — renders as interactive ECharts chart.

```
<chart-data>
{
  "type": "bar",
  "title": "Số đơn hàng Q1 2026",
  "data": [
    {"label": "Jan", "value": 312},
    {"label": "Feb", "value": 287},
    {"label": "Mar", "value": 354}
  ],
  "unit": "đơn"
}
</chart-data>
```

**Fields:** `type` (`"bar"` | `"line"` | `"pie"` | `"area"` | `"scatter"`), `data` (array of `{label, value}`), `title`, `unit`, `color` (hex).

---

## Method 2 — Advanced ECharts: `<echart-option>`

For multi-series, dual-axis, stacked, heatmap. Output raw ECharts option JSON:

```
<echart-option>
{
  "title": {"text": "Revenue vs Orders 2025"},
  "tooltip": {"trigger": "axis"},
  "legend": {"data": ["Revenue", "Orders"]},
  "xAxis": {"type": "category", "data": ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]},
  "yAxis": [
    {"type": "value", "name": "Revenue ($)"},
    {"type": "value", "name": "Orders", "position": "right"}
  ],
  "series": [
    {"name": "Revenue", "type": "bar", "data": [85000, 92000, 78000, 105000, 98000, 115000]},
    {"name": "Orders", "type": "line", "yAxisIndex": 1, "data": [1200, 1350, 1100, 1500, 1420, 1600]}
  ]
}
</echart-option>
```

---

## Method 3 — KPI Cards: `<metric-cards>`

Use when returning 3–8 summary metrics with optional trend.

```
<metric-cards>
[
  {"label": "Total Revenue", "value": "$1.24M", "change": "+12.3%", "trend": "up", "detail": "vs last quarter"},
  {"label": "Orders", "value": "3,847", "change": "+5.1%", "trend": "up"},
  {"label": "Avg Order Value", "value": "$322", "change": "-2.1%", "trend": "down"},
  {"label": "Active Dealers", "value": "284", "trend": "flat"}
]
</metric-cards>
```

**Or with title wrapper:**
```
<metric-cards>{"title": "Q1 2026 Summary", "items": [...]}</metric-cards>
```

**Fields per item:** `label` (required), `value` (required, string), `change` (optional, e.g. `"+12%"`), `trend` (`"up"` | `"down"` | `"flat"`), `detail` (optional subtext).

---

## Method 4 — Ranked Progress List: `<progress-list>`

Use for top-N rankings, market share, production by location, etc.

```
<progress-list>
{
  "title": "Top Dealers by Revenue",
  "unit": "orders",
  "items": [
    {"label": "AutoNation Dallas", "value": 847, "detail": "$284K"},
    {"label": "Katzkin Chicago", "value": 712, "detail": "$241K"},
    {"label": "Premier Auto TX", "value": 634, "detail": "$198K"},
    {"label": "SoCal Leather", "value": 521, "detail": "$165K"}
  ]
}
</progress-list>
```

**Fields:** `title` (optional), `unit` (optional suffix), `items[]` with `label`, `value` (number), `max` (optional, defaults to max of all values), `unit` (item-level override), `detail` (optional right-side text), `color` (hex, optional).

---

## Method 5 — Timeline: `<timeline>`

Use for order history, production steps, event logs, workflow status.

```
<timeline>
{
  "title": "Order #KZ-48291 History",
  "items": [
    {"date": "Apr 1, 2026", "event": "Order Placed", "detail": "Via dealer portal", "status": "done"},
    {"date": "Apr 3, 2026", "event": "Materials Allocated", "status": "done"},
    {"date": "Apr 8, 2026", "event": "In Production", "detail": "Plant 2 — Line 4", "status": "active"},
    {"date": "Apr 14, 2026", "event": "Quality Check", "status": "pending"},
    {"date": "Apr 18, 2026", "event": "Shipped", "status": "pending"}
  ]
}
</timeline>
```

**Fields:** `title` (optional), `items[]` with `date`, `event`, `detail` (optional), `status` (`"done"` | `"active"` | `"pending"` | `"error"`).

---

## Method 6 — Period Comparison: `<stat-compare>`

Use for YoY, MoM, QoQ comparisons of a single metric.

```
<stat-compare>
{
  "title": "Revenue — April YoY",
  "format": "currency",
  "current":  {"label": "Apr 2026", "value": 1240000},
  "previous": {"label": "Apr 2025", "value": 1105000}
}
</stat-compare>
```

**Fields:** `title` (optional), `format` (`"number"` | `"currency"` | `"percent"`, default `"number"`), `current` and `previous` each with `label` and `value` (number), optional `unit` string.

---

## Method 7 — Plotly Export (PNG + HTML + CSV)

Use when: user explicitly requests download, needs to share externally, or dataset >500 rows.

### Session Context

```
SESSION_DIR  = /app/output/{sessionId}
SESSION_URL  = https://ai-api.volt.vn/output/{sessionId}
```

### Output format

```markdown
![Chart Title](SESSION_URL/name.png)

[Open interactive chart →](SESSION_URL/name.html) | [Download CSV →](SESSION_URL/name.csv)
```

### Plotly Style Defaults

```python
BRAND_COLOR  = '#2563eb'
BG_COLOR     = 'white'
PLOT_BG      = '#fafafa'
FONT_FAMILY  = 'Inter, system-ui, sans-serif'
```

```python
fig.write_image(f'{SESSION_DIR}/chart.png', width=960, height=480, scale=2)
fig.write_html(f'{SESSION_DIR}/chart.html', include_plotlyjs=True, full_html=True)
df.to_csv(f'{SESSION_DIR}/chart.csv', index=False)
```

---

## Tables: `<table-data>`

Follow the `ui-output-format` skill. Emit for any query result with rows/columns. Never markdown tables.

### Formatting rules
- **Monetary values**: `$` prefix, 2 decimal places — `$1,234.56`
- **Dates**: human-readable — `April 2025`
- **NULL**: `—`
- **Percentages**: 1 decimal — `12.3%`
- **Large numbers**: comma separator — `1,234,567`

---

## Statistical Output Sequence

For any statistical, analytical, trend, or reporting question:

1. **Query** — fetch data using the appropriate tool
2. **Table** — `<table-data>` for raw results
3. **Visualization** — choose the best component from the matrix above
4. **Analysis** — notable patterns, peaks/dips, outliers, actionable recommendations

Skip steps 2–3 only if user says "just text" or result is a single scalar.

---

## Method 1 — Inline ECharts: `<chart-data>`

Output `<chart-data>` JSON — the UI renders it immediately as an interactive ECharts chart.

### Format

```
<chart-data>
{
  "type": "bar",
  "title": "Số đơn hàng Q1 2026",
  "data": [
    {"label": "Jan", "value": 312},
    {"label": "Feb", "value": 287},
    {"label": "Mar", "value": 354}
  ],
  "unit": "đơn"
}
</chart-data>
```

**Fields:**
- `type`: `"bar"` | `"line"` | `"pie"` | `"area"` | `"scatter"` — default: `"bar"`
- `data`: array of `{"label": string, "value": number}` — value must be a number
- `title` — optional display title
- `unit` — optional suffix/prefix (e.g. `"đơn"`, `"$"`, `"%"`)
- `color` — optional hex color (default: brand blue `#2563eb`)

**Rules:**
- Do NOT wrap `<chart-data>` in markdown fences
- `value` must always be a number, never a string
- Use this for any single-series bar, line, pie, area, or scatter chart

---

## Method 2 — Advanced ECharts: `<echart-option>`

For multi-series, dual-axis, stacked charts, heatmaps, or complex layouts. Output the raw ECharts option JSON:

```
<echart-option>
{
  "title": {"text": "Revenue vs Orders 2025"},
  "tooltip": {"trigger": "axis"},
  "legend": {"data": ["Revenue", "Orders"]},
  "xAxis": {
    "type": "category",
    "data": ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
  },
  "yAxis": [
    {"type": "value", "name": "Revenue ($)"},
    {"type": "value", "name": "Orders", "position": "right"}
  ],
  "series": [
    {
      "name": "Revenue",
      "type": "bar",
      "data": [85000, 92000, 78000, 105000, 98000, 115000]
    },
    {
      "name": "Orders",
      "type": "line",
      "yAxisIndex": 1,
      "data": [1200, 1350, 1100, 1500, 1420, 1600]
    }
  ]
}
</echart-option>
```

Use for: YoY comparison, grouped bars, multi-metric dashboards, heatmaps.

---

## Method 3 — Plotly Export (PNG + HTML + CSV)

Use when: user explicitly requests download, needs to share externally, or dataset is too large for inline rendering (>500 rows).

### Session Context

The system prompt injects a `<session_context>` block with:
```
SESSION_DIR  = /app/output/{sessionId}
SESSION_URL  = https://ai-api.volt.vn/output/{sessionId}
```

### Output format

```markdown
![Chart Title](SESSION_URL/name.png)

[Open interactive chart →](SESSION_URL/name.html) | [Download CSV →](SESSION_URL/name.csv)
```

### Plotly Style Defaults

```python
BRAND_COLOR  = '#2563eb'
BRAND_LIGHT  = '#93c5fd'
GRID_COLOR   = '#f0f0f0'
FONT_FAMILY  = 'Inter, system-ui, sans-serif'
BG_COLOR     = 'white'
PLOT_BG      = '#fafafa'
```

### Example: Bar Chart

```python
import os
import plotly.graph_objects as go
import pandas as pd

SESSION_DIR = os.environ.get('SESSION_DIR', '/tmp')
SESSION_URL = os.environ.get('SESSION_URL', '')

data = {'Month': ['Jan','Feb','Mar'], 'Revenue': [85000,92000,78000]}
df = pd.DataFrame(data)

fig = go.Figure(go.Bar(
    x=df['Month'], y=df['Revenue'],
    marker_color='#2563eb', marker_line_width=0,
    text=[f'${v:,.0f}' for v in df['Revenue']],
    textposition='outside',
    hovertemplate='%{x}: <b>$%{y:,.0f}</b><extra></extra>',
))

fig.update_layout(
    title=dict(text='Revenue by Month', font_size=16, x=0),
    yaxis=dict(tickprefix='$', tickformat=',.0f', gridcolor='#f0f0f0'),
    xaxis=dict(showgrid=False),
    plot_bgcolor='#fafafa', paper_bgcolor='white',
    font=dict(family='Inter, system-ui, sans-serif', size=13),
    margin=dict(l=70, r=30, t=60, b=50),
    showlegend=False, height=480,
)

fig.write_image(f'{SESSION_DIR}/chart.png', width=960, height=480, scale=2)
fig.write_html(f'{SESSION_DIR}/chart.html', include_plotlyjs=True, full_html=True)
df.to_csv(f'{SESSION_DIR}/chart.csv', index=False)
print('Done')
```

---

## Tables Alongside Charts

Follow the `ui-output-format` skill — emit `<table-data>` for tabular data. Never use markdown tables.

### Formatting rules
- **Monetary values**: `$` prefix, 2 decimal places — e.g. `$1,234.56`
- **Dates**: human-readable — e.g. `April 2025`
- **NULL values**: `—`
- **Percentages**: 1 decimal — e.g. `12.3%`
- **Large numbers**: comma separator — e.g. `1,234,567`

---

## Statistical Output Sequence

For any statistical, analytical, trend, or reporting question, follow ALL steps:

1. **Query** — fetch data using the appropriate tool
2. **Table** — output `<table-data>` (follow `ui-output-format` skill)
3. **Chart** — output `<chart-data>` or `<echart-option>` (ECharts inline) or Plotly export
4. **Analysis** — notable patterns, peaks/dips, outliers, recommendations

Skip steps 2–3 only if user says "just text" or result is a single scalar.
