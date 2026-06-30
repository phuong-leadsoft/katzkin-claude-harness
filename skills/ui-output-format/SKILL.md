---
name: ui-output-format
description: "Required output format for tabular UI rendering. Activate when responding with rows/columns data such as SQL results, lists, comparisons, rankings, or reports, and output <table-data> so the UI renders a table instead of plain text."
---

# UI Output Format

This skill defines how to format tabular responses so the UI renders a structured table instead of plain text or markdown.

---

## Table — `<table-data>`

**Trigger**: any response containing rows and columns — SQL results, order lists, comparisons, reports, rankings, any structured data.

**If you already output a markdown table or plain text list**: reformat it into `<table-data>` JSON instead. Never leave tabular data as markdown or plain text.

Wrap in `<table-data>` tags.

### Required JSON structure

```json
{
  "title": "Optional table title",
  "columns": ["Column 1", "Column 2", "Column 3"],
  "rows": [
    ["Row 1 Cell 1", "Row 1 Cell 2", "Row 1 Cell 3"],
    ["Row 2 Cell 1", "Row 2 Cell 2", "Row 2 Cell 3"]
  ],
  "caption": "Optional caption or notes"
}
```

**Rules:**
- `rows`: every inner array must match `columns` length
- All cell values must be **strings** — convert numbers/dates/nulls to strings (`"—"` for NULL)
- `rows` MUST be an array of arrays — **NOT** array of objects like `[{"col": "val"}]`. Always use `[["val1","val2"]]` format
- Include ALL rows — do not truncate

### Validation before outputting

Before wrapping in `<table-data>`, verify:
1. `columns` is a non-empty string array
2. `rows` is an array of **arrays** (not objects) — each inner array has same length as `columns`
3. All values are strings

If validation fails:
- Fix the format inline (convert object rows to array rows using column order)
- Only fallback to plain markdown table if you cannot fix it

### Example output

```
<table-data>{"title":"Top Orders","columns":["Invoice","Customer","Amount","Status"],"rows":[["INV-1001","Acme Corp","$4,200.00","Shipped"],["INV-1002","Beta LLC","$1,850.00","Processing"]],"caption":"2 orders shown."}</table-data>
2 orders found.
```
