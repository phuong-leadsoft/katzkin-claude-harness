---
name: data-visualization-plotly
description: "Generate charts for ALL chart requests and for analytical outputs where charts clarify trends or comparisons. Decide format by scenario: return <chart-data> for lightweight inline charts, or generate Plotly PNG + interactive HTML + CSV for advanced/large charts."
version: 1.0.0
languages: python, sql
---

# Data Visualization (Plotly) — Skill

## Overview

Use this skill when the user asks to visualize data with charts, graphs, trends, or reports.

Also use this skill when the user asks for analysis and the result naturally contains trends, rankings, comparisons, grouped metrics, or time-series data where a chart materially improves comprehension.

Plotly, Kaleido, Pandas, Matplotlib, and Chromium are preinstalled in the runtime image. Do not start by creating a virtualenv or installing packages unless execution actually fails and proves a missing dependency.

## Decision: Apply this skill for every chart-capable analysis

Always use this skill to decide between inline chart JSON and Plotly file generation.

Do not stop at tables alone when the data clearly benefits from a chart. Unless the user explicitly says not to, include at least one chart for:
- daily, weekly, monthly, quarterly, or yearly trends
- carrier, dealer, status, region, product, or owner comparisons
- top-N or bottom-N rankings
- grouped metrics where visual comparison is easier than reading rows

| Condition | Action |
|-----------|--------|
| Single-series bar/line, lightweight response desired | Output `<chart-data>` tag |
| Small comparative/trend analysis that should render directly in chat | Output `<chart-data>` tag |
| Any chart needing richer visuals, interactivity, exported assets, larger data, or multi-series | Run Python/Plotly script → output PNG + HTML + CSV |

Use inline `<chart-data>` when quick in-chat rendering is best.

---

**For Plotly charts, workflow:**
1. Query data from the database (use `db` MCP tool)
2. Write a Python script using Plotly
3. Execute script via bash → files saved to `SESSION_DIR`
4. Return markdown with inline PNG + links to HTML + CSV

---

## Session Context

The system prompt injects a `<session_context>` block with:

```
SESSION_DIR  = /app/output/{sessionId}       ← writable folder
SESSION_URL  = https://ai-api.volt.vn/output/{sessionId}
```

Always use these variables when generating files.

---

## Output Format in Responses

### Inline charts: `<chart-data>`

Use this format when returning chart data directly in chat:

```
<chart-data>
{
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

**`<chart-data>` rules (MUST follow exactly):**
- `data` MUST be an array of `{"label": string, "value": number}` — value is always a number, never a string
- `title` — recommended
- `unit` — optional, shown on tooltip (e.g. `"đơn"`, `"USD"`, `"%"`)
- `color` — optional hex color (default: brand blue)
- Do not wrap `<chart-data>` in markdown fences
- Do not emit alternative JSON shapes when inline chart rendering is sufficient

### Advanced charts: Plotly PNG + HTML + CSV

For advanced chart rendering, generate files and embed:

```markdown
![Revenue by Month 2025](https://ai-api.volt.vn/output/{sessionId}/revenue_2025.png)

[Open interactive chart →](https://ai-api.volt.vn/output/{sessionId}/revenue_2025.html)  
[Download CSV](https://ai-api.volt.vn/output/{sessionId}/revenue_2025.csv)
```

Rules:
- **ALWAYS** use `![alt](url)` for PNG — never a plain link
- Always offer the HTML interactive link below the PNG
- Always offer the CSV download link

---

## Tables Alongside Charts

If the response also needs tabular data, follow the separate `ui-output-format` skill and emit `<table-data>` for tables. Do not use markdown tables.

### Rules
- **Monetary values**: `$` prefix, 2 decimal places — e.g. `$1,234.56`
- **Dates**: human-readable — e.g. `April 2025`, `2025-04-01`
- **NULL values**: display as `—`
- **Percentages**: 1 decimal place — e.g. `12.3%`
- **Large numbers**: use comma separator — e.g. `1,234,567`

---

## Plotly Style Defaults

Apply these defaults to all charts for consistent, clean aesthetics:

```python
BRAND_COLOR   = '#2563eb'   # primary blue
BRAND_LIGHT   = '#93c5fd'   # light blue (secondary series)
GRID_COLOR    = '#f0f0f0'
FONT_FAMILY   = 'Inter, system-ui, sans-serif'
BG_COLOR      = 'white'
PLOT_BG       = '#fafafa'

LAYOUT_BASE = dict(
    font=dict(family=FONT_FAMILY, size=13),
    plot_bgcolor=PLOT_BG,
    paper_bgcolor=BG_COLOR,
    xaxis=dict(showgrid=False, linecolor='#e5e7eb', ticks='outside'),
    yaxis=dict(gridcolor=GRID_COLOR, linecolor='#e5e7eb', ticks='outside'),
    margin=dict(l=60, r=30, t=60, b=50),
    hovermode='x unified',
    hoverlabel=dict(bgcolor='white', bordercolor='#e5e7eb', font_size=12),
)
```

---

## Chart Types

### Bar Chart — compare categories

Use for: revenue by month, orders by status, top dealers.

```python
import os, sys
import plotly.graph_objects as go
import pandas as pd

SESSION_DIR = os.environ.get('SESSION_DIR', '/tmp')
SESSION_URL = os.environ.get('SESSION_URL', '')

# ── Data (replace with actual query results) ─────────────────────────
data = {
    'Month': ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun'],
    'Revenue': [85000, 92000, 78000, 105000, 98000, 115000],
}
df = pd.DataFrame(data)

# ── Chart ─────────────────────────────────────────────────────────────
fig = go.Figure(go.Bar(
    x=df['Month'],
    y=df['Revenue'],
    marker_color='#2563eb',
    marker_line_width=0,
    text=[f'${v:,.0f}' for v in df['Revenue']],
    textposition='outside',
    hovertemplate='%{x}: <b>$%{y:,.0f}</b><extra></extra>',
))

fig.update_layout(
    title=dict(text='Revenue by Month 2025', font_size=16, x=0),
    yaxis=dict(tickprefix='$', tickformat=',.0f', gridcolor='#f0f0f0'),
    xaxis=dict(showgrid=False),
    plot_bgcolor='#fafafa', paper_bgcolor='white',
    font=dict(family='Inter, system-ui, sans-serif', size=13),
    margin=dict(l=70, r=30, t=60, b=50),
    showlegend=False,
    height=480,
)

# ── Export ────────────────────────────────────────────────────────────
png_path  = f'{SESSION_DIR}/revenue_2025.png'
html_path = f'{SESSION_DIR}/revenue_2025.html'
csv_path  = f'{SESSION_DIR}/revenue_2025.csv'

fig.write_image(png_path, width=960, height=480, scale=2)
fig.write_html(html_path, include_plotlyjs=True, full_html=True)
df.to_csv(csv_path, index=False)

print(f'PNG:  {png_path}')
print(f'HTML: {html_path}')
print(f'CSV:  {csv_path}')
```

---

### Line Chart — trends over time

Use for: order volume over months, growth rate, time-series data.

```python
import os
import plotly.graph_objects as go
import pandas as pd

SESSION_DIR = os.environ.get('SESSION_DIR', '/tmp')

data = {
    'Month': ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun'],
    'Orders': [1200, 1350, 1100, 1500, 1420, 1600],
}
df = pd.DataFrame(data)

fig = go.Figure()

# Filled area under line
fig.add_trace(go.Scatter(
    x=df['Month'], y=df['Orders'],
    fill='tozeroy', fillcolor='rgba(37, 99, 235, 0.08)',
    line=dict(color='#2563eb', width=2.5),
    mode='lines+markers',
    marker=dict(size=7, color='#2563eb', line=dict(color='white', width=2)),
    hovertemplate='%{x}: <b>%{y:,.0f} orders</b><extra></extra>',
    name='Orders',
))

fig.update_layout(
    title=dict(text='Order Volume Trend 2025', font_size=16, x=0),
    yaxis=dict(tickformat=',.0f', gridcolor='#f0f0f0'),
    xaxis=dict(showgrid=False),
    plot_bgcolor='#fafafa', paper_bgcolor='white',
    font=dict(family='Inter, system-ui, sans-serif', size=13),
    margin=dict(l=70, r=30, t=60, b=50),
    showlegend=False,
    hovermode='x unified',
    height=480,
)

fig.write_image(f'{SESSION_DIR}/orders_trend.png', width=960, height=480, scale=2)
fig.write_html(f'{SESSION_DIR}/orders_trend.html', include_plotlyjs=True, full_html=True)
df.to_csv(f'{SESSION_DIR}/orders_trend.csv', index=False)
print('Done')
```

---

### Pie / Donut Chart — proportions

Use for: order status breakdown, revenue share by region or dealer group.

```python
import os
import plotly.graph_objects as go
import pandas as pd

SESSION_DIR = os.environ.get('SESSION_DIR', '/tmp')

labels  = ['Shipped', 'In Production', 'Pending', 'Cancelled']
values  = [62, 20, 12, 6]
colors  = ['#2563eb', '#16a34a', '#f59e0b', '#dc2626']

fig = go.Figure(go.Pie(
    labels=labels,
    values=values,
    hole=0.45,              # donut style
    marker=dict(colors=colors, line=dict(color='white', width=2)),
    textinfo='label+percent',
    textfont=dict(size=13),
    hovertemplate='<b>%{label}</b>: %{value} (%{percent})<extra></extra>',
    pull=[0.03] * len(labels),
))

fig.update_layout(
    title=dict(text='Orders by Status', font_size=16, x=0),
    legend=dict(orientation='v', x=1.02, y=0.5),
    paper_bgcolor='white',
    font=dict(family='Inter, system-ui, sans-serif', size=13),
    margin=dict(l=20, r=120, t=60, b=20),
    height=460,
)

fig.write_image(f'{SESSION_DIR}/orders_by_status.png', width=800, height=460, scale=2)
fig.write_html(f'{SESSION_DIR}/orders_by_status.html', include_plotlyjs=True, full_html=True)
df = pd.DataFrame({'Status': labels, 'Count': values})
df.to_csv(f'{SESSION_DIR}/orders_by_status.csv', index=False)
print('Done')
```

---

### Multi-Series Bar Chart — compare two metrics or periods

Use for: revenue YoY comparison, orders vs. shipments side by side.

```python
import os
import plotly.graph_objects as go
import pandas as pd
import numpy as np

SESSION_DIR = os.environ.get('SESSION_DIR', '/tmp')

months        = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun']
revenue_2024  = [72000, 80000, 69000, 91000, 85000, 99000]
revenue_2025  = [85000, 92000, 78000, 105000, 98000, 115000]

fig = go.Figure()

fig.add_trace(go.Bar(
    x=months, y=revenue_2024,
    name='2024',
    marker_color='#93c5fd', marker_line_width=0,
    hovertemplate='2024 %{x}: <b>$%{y:,.0f}</b><extra></extra>',
))
fig.add_trace(go.Bar(
    x=months, y=revenue_2025,
    name='2025',
    marker_color='#2563eb', marker_line_width=0,
    hovertemplate='2025 %{x}: <b>$%{y:,.0f}</b><extra></extra>',
))

fig.update_layout(
    barmode='group',
    bargap=0.15, bargroupgap=0.05,
    title=dict(text='Revenue Comparison 2024 vs 2025', font_size=16, x=0),
    yaxis=dict(tickprefix='$', tickformat=',.0f', gridcolor='#f0f0f0'),
    xaxis=dict(showgrid=False),
    plot_bgcolor='#fafafa', paper_bgcolor='white',
    font=dict(family='Inter, system-ui, sans-serif', size=13),
    legend=dict(orientation='h', x=0, y=1.08),
    margin=dict(l=70, r=30, t=80, b=50),
    hovermode='x unified',
    height=480,
)

df = pd.DataFrame({'Month': months, 'Revenue_2024': revenue_2024, 'Revenue_2025': revenue_2025})
fig.write_image(f'{SESSION_DIR}/revenue_comparison.png', width=960, height=480, scale=2)
fig.write_html(f'{SESSION_DIR}/revenue_comparison.html', include_plotlyjs=True, full_html=True)
df.to_csv(f'{SESSION_DIR}/revenue_comparison.csv', index=False)
print('Done')
```

---

### Multi-Metric Line Chart (dual Y-axis)

Use for: revenue + order count on same chart with different scales.

```python
import os
import plotly.graph_objects as go
from plotly.subplots import make_subplots
import pandas as pd

SESSION_DIR = os.environ.get('SESSION_DIR', '/tmp')

months   = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun']
revenue  = [85000, 92000, 78000, 105000, 98000, 115000]
orders   = [1200, 1350, 1100, 1500, 1420, 1600]

fig = make_subplots(specs=[[{"secondary_y": True}]])

fig.add_trace(go.Bar(
    x=months, y=revenue,
    name='Revenue', marker_color='#93c5fd', marker_line_width=0,
    hovertemplate='Revenue: <b>$%{y:,.0f}</b><extra></extra>',
), secondary_y=False)

fig.add_trace(go.Scatter(
    x=months, y=orders,
    name='Orders', line=dict(color='#2563eb', width=2.5),
    mode='lines+markers', marker=dict(size=7, color='#2563eb', line=dict(color='white', width=2)),
    hovertemplate='Orders: <b>%{y:,}</b><extra></extra>',
), secondary_y=True)

fig.update_layout(
    title=dict(text='Revenue & Orders 2025', font_size=16, x=0),
    plot_bgcolor='#fafafa', paper_bgcolor='white',
    font=dict(family='Inter, system-ui, sans-serif', size=13),
    legend=dict(orientation='h', x=0, y=1.08),
    margin=dict(l=70, r=70, t=80, b=50),
    hovermode='x unified',
    height=480,
)
fig.update_yaxes(tickprefix='$', tickformat=',.0f', gridcolor='#f0f0f0', secondary_y=False)
fig.update_yaxes(tickformat=',', showgrid=False, secondary_y=True, title_text='Orders')

df = pd.DataFrame({'Month': months, 'Revenue': revenue, 'Orders': orders})
fig.write_image(f'{SESSION_DIR}/revenue_orders.png', width=960, height=480, scale=2)
fig.write_html(f'{SESSION_DIR}/revenue_orders.html', include_plotlyjs=True, full_html=True)
df.to_csv(f'{SESSION_DIR}/revenue_orders.csv', index=False)
print('Done')
```

---

## CSV Export (standalone)

Always offer a CSV alongside any chart:

```python
import pandas as pd
df.to_csv(f'{SESSION_DIR}/data.csv', index=False)
```

---

## Execution

Write script to `/tmp/chart.py` then execute:

```
# 1. Write script content to /tmp/chart.py  (use filesystem MCP write_file)
# 2. bash: SESSION_DIR=/app/output/{sessionId} SESSION_URL=https://ai-api.volt.vn/output/{sessionId} python3 /tmp/chart.py
# 3. bash: rm /tmp/chart.py
```

---

## Common SQL Queries to Drive Charts

### Revenue by month (current year)
```sql
SELECT
    MONTH(InvoiceDate) AS MonthNum,
    DATENAME(MONTH, InvoiceDate) AS MonthName,
    COUNT(*) AS OrderCount,
    SUM(Price) AS Revenue
FROM dbo.Orders
WHERE YEAR(InvoiceDate) = YEAR(GETDATE())
  AND Deleted = 0
GROUP BY MONTH(InvoiceDate), DATENAME(MONTH, InvoiceDate)
ORDER BY MonthNum;
```

### Orders by status
```sql
SELECT Status, COUNT(*) AS OrderCount
FROM dbo.Orders
WHERE Deleted = 0
GROUP BY Status
ORDER BY OrderCount DESC;
```

### Top 10 dealers by revenue (YTD)
```sql
SELECT TOP 10
    d.DealerName,
    COUNT(o.IdOrder) AS Orders,
    SUM(o.Price) AS Revenue
FROM dbo.Orders o
JOIN dbo.Dealers d ON o.IdDealer = d.IdDealer
WHERE YEAR(o.InvoiceDate) = YEAR(GETDATE())
  AND o.Deleted = 0
GROUP BY d.DealerName
ORDER BY Revenue DESC;
```

### Monthly order volume trend (last 12 months)
```sql
SELECT
    FORMAT(InvoiceDate, 'yyyy-MM') AS YearMonth,
    COUNT(*) AS OrderCount,
    SUM(Price) AS Revenue
FROM dbo.Orders
WHERE InvoiceDate >= DATEADD(MONTH, -12, GETDATE())
  AND Deleted = 0
GROUP BY FORMAT(InvoiceDate, 'yyyy-MM')
ORDER BY YearMonth;
```
