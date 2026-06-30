---
name: katzkin-rework
description: "Domain knowledge for Katzkin reworks. Use when asking about rework, dbo.Reworks, kit rework, kit bị làm lại, sửa lại kit, rework là gì, KatScanner rework, Reworks table, IdReworks, Tracking, DateRework, how rework differs from return, rework vs RA, rework vs return authorization."
metadata:
  version: "1.0.0"
  languages: "vb.net, csharp, sql"
---

# Katzkin Rework — Domain Knowledge

## Overview

A **Rework** is a production issue where a kit must be remade or repaired **without** being returned by the customer. Unlike a Return Authorization (RA), a rework:
- Does **not** involve the dealer returning the kit
- Does **not** result in a credit memo or financial adjustment
- Is an **internal factory action** — the kit is flagged and sent back through manufacturing

Reworks are stored in `dbo.Reworks` and are primarily initiated via **KatScanner** by production floor staff.

**→ Related skills:**
- `katzkin-return-authorization` — RA is used when the customer returns a kit; rework is when the factory fixes it internally
- `katzkin-tracking` — the `Tracking` field on a Rework links it to the original production run
- `katzkin-manufacturing` — reworks are part of the manufacturing quality control loop

---

## 1. Rework vs. Return Authorization (RA)

| Aspect | Rework | Return Authorization (RA) |
|--------|--------|--------------------------|
| Kit physical location | Stays at factory / never shipped | Customer has it, ships back |
| Triggered by | Production floor / QC scan | CS Rep when dealer reports issue |
| Financial impact | None | May generate credit memo or exchange |
| Table | `dbo.Reworks` | `dbo.RAs` |
| KatScanner page | Rework scan page | `ra.aspx` |
| Result | Factory remakes the kit | Credit / replacement / no action |

---

## 2. `dbo.Reworks` Table Fields

Class: `source/MainShell/KatzkinBOs/Reworks.vb`

| Field | Type | Description |
|-------|------|-------------|
| `IdReworks` | int | PK — unique rework record ID |
| `Tracking` | int | FK → `dbo.Productions.Tracking` — the original kit's tracking number |
| `DateRework` | datetime | When the rework was logged |

> This is a minimal table. There is no damage code, no notes field, and no user field in the base class. Additional context is inferred from the `Productions` row via the `Tracking` FK.

---

## 3. How a Rework Is Created

1. Production or QC staff scans the kit barcode at a KatScanner terminal
2. KatScanner initiates the rework record: `dbo.Reworks` row inserted with `Tracking` + `DateRework`
3. The kit re-enters the factory queue for inspection / repair / remake

**No MainShell UI interaction is needed** — reworks are purely a scanning/production-floor workflow.

---

## 4. Relationship to Productions

Each rework ties back to a production tracking number:

```sql
SELECT r.IdReworks, r.Tracking, r.DateRework,
       p.ScheduledDate, p.ShippingDate, p.Status,
       i.Style, c.CustCode, c.Name AS CustomerName,
       o.Invoice
FROM   dbo.Reworks r
JOIN   dbo.Productions p ON p.Tracking = r.Tracking
JOIN   dbo.Items i       ON i.IdItem   = p.IdItem
JOIN   dbo.OrderDetails od ON od.IdOrderDetail = p.IdOrderDetail
JOIN   dbo.Orders o      ON o.IdOrder = od.IdOrder
JOIN   dbo.Customers c   ON c.IdCustomer = o.IdCustomer
WHERE  r.Tracking = <tracking_number>
```

---

## 5. Debugging Queries

### Find all reworks for a tracking number
```sql
SELECT r.IdReworks, r.Tracking, r.DateRework
FROM   dbo.Reworks r
WHERE  r.Tracking = <tracking_number>
```

### Count reworks in last 30 days
```sql
SELECT COUNT(*) AS ReworkCount
FROM   dbo.Reworks r
WHERE  r.DateRework >= DATEADD(DAY, -30, GETDATE())
```

### Reworks with full production context
```sql
SELECT r.IdReworks, r.Tracking, r.DateRework,
       i.Style, o.Invoice, c.CustCode, c.Name AS Customer,
       p.ScheduledDate, p.ShippingDate
FROM   dbo.Reworks r
JOIN   dbo.Productions p   ON p.Tracking = r.Tracking
JOIN   dbo.Items i         ON i.IdItem   = p.IdItem
JOIN   dbo.OrderDetails od ON od.IdOrderDetail = p.IdOrderDetail
JOIN   dbo.Orders o        ON o.IdOrder = od.IdOrder
JOIN   dbo.Customers c     ON c.IdCustomer = o.IdCustomer
ORDER  BY r.DateRework DESC
```

---

## 6. Source Code Locations

| Component | Path |
|-----------|------|
| Rework entity | `source/MainShell/KatzkinBOs/Reworks.vb` |
| KatScanner (rework scan) | Web app at `http://[server]/KatScanner/` |
