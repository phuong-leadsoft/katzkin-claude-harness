---
name: katzkin-inventory
description: "Domain knowledge for Katzkin finished-goods inventory management — kit and part stock. Use when asking about kit inventory, part inventory, inventory bins, stock locations, tồn kho thành phẩm, inventory check, InStock flag, Outtrack, InventoryDateIn, marry tracking, order from stock, OrderFromStock, inventory available, shipping from stock, PartShippingFromStocks, DK inventory, DK stock report, DkSopInventory, inventory adjustment, inventory backup, InventoryControlList, cust field (CELL/TENN/CONN), warehouse locations for kits, Locations table, IdLocation, Bin field, inventory view, InventoryV, tồn kho theo style, tìm kit trong kho, check xem kit có trong kho không, giao hàng từ kho. NOTE: This covers finished kit/part inventory from the Productions table — NOT raw material inventory (use katzkin-raw-materials skill for leather/vinyl/foam)."
metadata:
  version: "1.0.0"
  languages: "sql, vb.net"
---

# Katzkin Kit & Part Inventory — Domain Knowledge

## Overview

Katzkin maintains a **finished-goods inventory** of pre-made kit sets and individual kit parts (components). When a DK kit or a custom-made kit is built ahead of a specific order, it goes "into stock." When an order comes in matching that stock, the kit is shipped directly from inventory rather than from new production — this is called **"Order from Stock"** (ship from stock).

Inventory is a physical-stock concept. Do not confuse it with the CA / TJ / EN production-family routing used on the manufacturing side. A kit can belong to a warehouse location in `dbo.Locations` without that location telling you which floor family produced it.

**Two categories of inventory:**

| Type | Description | `IdPart` |
|------|-------------|----------|
| **Kit inventory** | Full kit (complete leather set) sitting in stock | `NULL` or `0` |
| **Part inventory** | Individual kit component (headrest, seat back etc.) in stock | Non-null FK → `Parts` |

**Core insight:** Inventory is NOT a separate table. **Inventory = rows in the `dbo.Productions` table** where `InventoryDateIn IS NOT NULL` and `IdOrder IS NULL` and `ShipDate IS NULL`. The `dbo.Inventory` view encapsulates this filter.

> **This skill covers kit/part finished-goods inventory only.**
> For raw materials (leather hides, vinyl rolls), see `katzkin-raw-materials`.
> For DK purchase orders (importing DK kits from Malaysia), see `katzkin-dk-po`.

---

## 1. Core Table: `dbo.Productions`

Every inventory item is a record in `dbo.Productions`. Key inventory-relevant columns:

| Column | Type | Description |
|--------|------|-------------|
| `IdProduction` | int | PK |
| `Tracking` | numeric(7,0) | **Tracking number** — unique identifier for this unit. Used for all operations. |
| `IdItem` | int | FK → `Items.IdItem` — the kit style (item/pattern) |
| `IdPart` | int? | FK → `Parts.IdPart` — NULL/0 for full kits, non-null for individual kit parts |
| `IdColor` | int? | FK → `Colors` — primary leather color |
| `IdColor2` | int? | FK → `Colors` — secondary color (two-tone kits) |
| `IdSeatLeatherContent` | int? | FK → `LeatherContents` — Regular/Deluxe/AllLeather etc. See `katzkin-kit-types` |
| `IdSeatConfiguration` | int? | FK → `SeatConfigurations` |
| `IdSeatDesign` | int? | FK → `Designs` |
| `IdLocation` | int | FK → `Locations.IdLocation` — warehouse/stock location |
| `Bin` | varchar | Physical bin/shelf in that location |
| `InventoryDateIn` | datetime? | **Date entered into stock.** NULL = not yet in inventory |
| `ShipDate` | datetime? | Date shipped out. NULL = still in stock |
| `Outtrack` | bigint | 0 = standalone inventory; non-zero = married to another tracking (packing list link) |
| `InStock` | bit | `1` if currently in stock |
| `IdOrder` | int? | NULL if unassigned to any order; filled when sold/assigned |
| `OrderFromStock` | bit | `1` if this production was fulfilled from stock (not freshly produced) |
| `Dkz` | varchar | DK suffix (e.g., `"DK3"`, `" "` for regular) — appended to style code |
| `cust` | varchar | Warehouse sub-location: `"CELL"`, `"TENN"`, `"CONN"` (or blank for CA main) |
| `Deleted` | bit | Soft-delete flag |
| `WhoName` / `WhoDateTime` | | Record creation info |

---

## 2. `dbo.Inventory` View — "Kit in Stock" Filter

```sql
-- Source: source/SQLScript/ddl/Views/Inventory.sql
SELECT p.*, i.Description
FROM dbo.Productions p
INNER JOIN dbo.Items i ON p.IdItem = i.IdItem
WHERE p.Deleted = 0
  AND LEFT(p.Bin, 3) <> 'TRN'         -- exclude in-transit
  AND LEFT(p.Bin, 2) <> 'CN'          -- exclude cancelled
  AND (p.IdPart IS NULL OR p.IdPart = 0)  -- full kits only (no parts)
  AND p.ShipDate IS NULL               -- not yet shipped
  AND p.InventoryDateIn IS NOT NULL    -- has been received into stock
  AND p.IdLocation <> 1               -- exclude location 1 (production floor)
  AND p.IdLocation <> 6               -- exclude location 6 (special)
  AND p.IdOrder IS NULL               -- not assigned to an order
```

> The `Inventory` view excludes parts (`IdPart IS NULL`). To query part inventory, query `Productions` directly filtering on `IdPart IS NOT NULL`.

---

## 3. `dbo.InventoryV` View — Aggregated Stock

```sql
-- Source: source/SQLScript/ddl/Views/InventoryV.sql
SELECT
    MIN(IdProduction) AS idProductionreference,
    SUM(Qty) AS qty,
    IdItem, IdLocation, IdColor, IdColor2, BIN,
    IdSeatTone, IdSeatLeatherContent, IdSeatDesign, ...
FROM (
    SELECT *, CASE bin WHEN '30' THEN 'TLC' ELSE 'K' END AS BIN, ...
    FROM dbo.Inventory
) sub
WHERE Outtrack = 0
GROUP BY IdItem, IdLocation, IdColor, IdColor2, BIN, ...
```

`InventoryV` groups by style + color + location to show total quantity per SKU. Used by the OE (order entry) system to check if a DK kit is available.

---

## 4. Locations (`dbo.Locations`)

Kit inventory exists at multiple physical warehouses:

| `IdLocation` | Code | Site | `Is_Stock()` |
|-------------|------|------|-------------|
| 1 | CA / FLOOR | LA factory floor (production) | No |
| 2 | CA / CELL | CA warehouse cell storage | Yes |
| 3 | TN | Tennessee distribution | Yes |
| 4 | CA main | CA main warehouse | Yes |
| 5 | CN | Connecticut | Yes |
| 6 | (special) | Special/staging | No |
| 7–18 | various | Other stock locations | Yes |

**`Is_Stock()` logic** (from `Production.vb`):
```
IdLocation IN (2,3,4,5,7,8,9,10,11,12,13,14,15,16,17,18) → True (stock)
IdLocation = 1 → False (factory floor)
IdLocation = 6 → False (special)
```

**`Is_Ca()` logic:**
```
IdLocation IN (1,2,4,6) → True (LA/CA)
```

### `cust` Field (Sub-warehouse)

Within a location, the `cust` column identifies the sub-zone. Valid values:
| Value | Meaning |
|-------|---------|
| `""` (blank) | CA main (default) |
| `"CELL"` | CA cell storage |
| `"TENN"` | Tennessee |
| `"CONN"` | Connecticut |

> This field is used for inventory adjustments and reports (see `InventoryAdjustments`).

> `cust` is not the same thing as `IdLocation`. Users often mix up `TENN` in the legacy `cust` field with the Tennessee warehouse row; they are separate concepts.

### Bin Field Prefixes

| Prefix | Meaning |
|--------|---------|
| `TRN*` | In-transit — excluded from inventory view |
| `CN*` | Cancelled — excluded from inventory view |
| `30` | Maps to `TLC` in `InventoryV` |
| other | Standard bin label (up to 4 chars, digits + CAPS) |

---

## 5. Inventory Lifecycle

### 5a. How a Kit Enters Inventory

**Path 1 — DK Kit received from DK Malaysia:**
```
DK sends packing slip (.idk file or API callback)
    │
    ▼
KFileProcessor / DK callback processes file
    → Productions record created with InventoryDateIn = NOW
    → IdOrder = NULL (no order)
    → Tracking = assigned
    → IdLocation = CA (or TN/other DK destination)
    → IsDKStyle = 1 on Items/Styles
```

**Path 2 — Custom-made kit produced ahead of order (pre-stock):**
```
Mnfg/QC completes kit → QCRCV scan
    │
    ▼
Kit scanned into stock bay (IdLocation = 2/4/etc.)
    → InventoryDateIn = scan date
    → ShipDate = NULL
    → IdOrder = NULL
```

### 5b. How a Kit Is Sold from Stock (Order from Stock)

When order entry is processing a new order, `Inventory_Available()` checks stock:

```
Inventory_Available(Pattern, Color, Color2, ...) → Boolean
    │
    ├─ Query Productions with "Inventory3" filter
    │    (InventoryDateIn NOT NULL, ShipDate NULL, IdOrder NULL,
    │     Outtrack = 0, not TRN/CN, matching style/color)
    │
    ├─ If match found → TRUE
    │
    └─ If not found → check StylesColorsXRefs (DK cross-reference)
         → try DK equivalent pattern/color
         → If DK match found → TRUE (updates Pattern/Color to DK equivalent)
```

When kit is assigned to an order (Order Entry flow):
- `Productions.IdOrder` = new `IdOrder`
- `Productions.OrderLine` = order detail line number
- `OrderFromStock = True`
- `InStock` remains `True` until shipped

### 5c. Shipping from Stock

When the kit is actually shipped:
- `Productions.ShipDate` = ship date
- `Productions.ShippingTracking` = FedEx/UPS carrier tracking number
- The tracking is then removed from the `Inventory` view (ShipDate IS NOT NULL)

For part-level ships from stock, a `PartShippingFromStocks` record is inserted:
```sql
-- dbo.PartShippingFromStocks
StockTracking     -- tracking of the inventory part being shipped
PLTracking        -- packing list tracking it ships on
IdPart            -- which part
ShipDate
IdLocation
L_LV              -- leather/vinyl indicator
Cust              -- CELL/TENN/CONN/etc.
WhoName / WhoDateTime
```

---

## 6. "Marry Trackings" (Packing List Marriage)

An inventory item can be **"married"** to a packing list tracking. This links a stock kit to its outgoing shipment:

- **Stock tracking** (inventory): `cust = ""` (blank) — standalone inventory item
- **Packing list tracking**: `cust = location code` (CELL/TENN/CONN) — the outgoing shipment

Marriage sets:
- Inventory's `Outtrack` = packing list tracking number
- Inventory's `ShipDate` = packing list's date
- Packing list's `Outtrack` = inventory tracking number

> Married inventory is excluded via `Outtrack = 0` filter in inventory reports.

App: `MainShell/OEManager/Inventory/InventoryMarryTrackings.vb`

---

## 7. DK Kit Inventory

DK kits (pre-assembled kits from DK Malaysia — `IsDKStyle = 1` on `Styles`) have additional inventory concerns:

Sonoma rows are different: they are direct-ship DK orders, not stock replenishment rows. They may still appear in `Productions`, but they should be excluded from normal DK inventory planning and S&OP totals.

### DK Inventory Stock Query

```sql
-- Source: productions_TX_DkInventoryReport
SELECT
    Items.description + Productions.Dkz AS Item,
    Colors.description AS Color,
    Locations.Code AS Location,
    COUNT(productions.Tracking) AS Stock
FROM productions
JOIN Items ON Items.IdItem = Productions.IdItem
JOIN Locations ON Locations.IdLocation = Productions.IdLocation
LEFT JOIN Colors ON Colors.IdColor = Productions.IdColor
LEFT JOIN Styles ON Styles.IdItem = Items.IdItem
WHERE IdOrder IS NULL
  AND YEAR(InventoryDateIn) > 1971
  AND ShipDate IS NULL
  AND (Outtrack = 0 OR Tracking = Outtrack)
  AND (IdPart IS NULL OR IdPart = 0)
  AND NOT LEFT(Items.description, 1) = '*'
  AND Styles.IsDKStyle = 1
  AND NOT (LEFT(UPPER(Bin), 3) = 'TRN' OR LEFT(UPPER(Bin), 2) = 'CN')
GROUP BY Items.description + Productions.Dkz, Colors.description, Locations.Code
```

### DK Inventory + On-Order + ETA Report (`Orders_TX_DkInventoryReport`)

Combines:
1. **Current stock** — Productions with InventoryDateIn and no ShipDate/Order
2. **Pending orders** — OrderDetails for DK styles within a date range
3. **Incoming POs** — `PoDetail`/`PoHeader` with ETA dates (QtyReceived = 0)

Useful for planning DK replenishment.

### `DkSopInventoryHistory` Table

Tracks when DK items are "claimed" (matched to orders in SOP system):

```sql
-- dbo.DkSopInventoryHistory
Id, IdItem, Claim, LastModifiedUser, LastModifiedTime
```

### DK Inventory File Processing (`DKInventoryActivity.vb`)

Reads `.laf` / DK upload files from `F:\Kqc\dk_uploads\`. File types:
- `Final Inventory` — final count of DK items
- `Final` — final confirmation file

Used to reconcile DK deliveries against the Productions inventory records.

---

## 8. Inventory Reports & Tools

### `InventoryControlList` (MainShell)

UI grid listing all inventory for a given location/item type/style. Backed by:
- `Production.GetInventory()` → `"Inventory"` filter
- `Production.GetInventory2()` → `"Inventory2"` filter (with tracking)
- `Production.GetInventoryByStyle()` → `"InventoryByStyle"` filter
- `Production.GetInventoryByTracking()` → `"InventoryByTracking"` filter
- `Production.GetReportInventory()` → `"ReportInv"` filter (for Excel reports)

### `InventoryAdjustments` (MainShell)

Bulk adjust inventory via Excel upload. Template columns:
- `Tracking` (mandatory)
- Optional: `OUTTRACK`, `DATEIN`, `SHIPDATE`, `CUST`, `BIN`

Rules:
- `CUST` must be `CELL`, `TENN`, or `CONN`
- `BIN` max 4 chars, uppercase letters/digits
- Dates in `mm/dd/yy` format

### `InventoryMarryTrackings` (MainShell)

Links a packing list tracking to an inventory tracking manually.

### `InventoryReports` (MainShell)

Generates Excel inventory reports by location, date range, kit-or-part flag.

### `InventoryGetByIdItem` (Production.vb BO)

Used by order entry to find available inventory for a specific item:
```
InventoryGetByIdItem(IdItem, IdCustomer, Cell, Tenn, Dinv, Conn, Texas, NewJersey, Boston, Indi, Tampa, CalculatePrices, ZipCodeTo)
```
- Boolean params (`Cell`, `Tenn`, `Conn`, etc.) specify which locations to include
- Returns matching inventory rows with pricing when `CalculatePrices = True`

---

## 9. Key Inventory Status Checks

### Is this tracking in inventory?

```sql
-- A kit is "in inventory" when:
SELECT *
FROM Productions
WHERE Tracking = @tracking
  AND InventoryDateIn IS NOT NULL
  AND ShipDate IS NULL
  AND IdOrder IS NULL
  AND (IdPart IS NULL OR IdPart = 0)
  AND Deleted = 0
```

### Count stock by style/color at a location

```sql
SELECT
    i.description AS Style,
    c.description AS Color,
    l.Code AS Location,
    COUNT(p.Tracking) AS QtyInStock
FROM Productions p
JOIN Items i ON i.IdItem = p.IdItem
JOIN Locations l ON l.IdLocation = p.IdLocation
LEFT JOIN Colors c ON c.IdColor = p.IdColor
WHERE p.InventoryDateIn IS NOT NULL
  AND p.ShipDate IS NULL
  AND p.IdOrder IS NULL
  AND (p.IdPart IS NULL OR p.IdPart = 0)
  AND p.Deleted = 0
  AND LEFT(UPPER(p.Bin), 3) <> 'TRN'
  AND LEFT(UPPER(p.Bin), 2) <> 'CN'
  AND p.Outtrack = 0
  AND p.IdLocation = @IdLocation  -- e.g. 3 for TN
GROUP BY i.description, c.description, l.Code
ORDER BY i.description, c.description
```

### Has a kit been shipped from stock?

```sql
SELECT ShipDate, ShippingTracking
FROM Productions
WHERE Tracking = @tracking
  AND ShipDate IS NOT NULL  -- shipped
  AND OrderFromStock = 1    -- was from stock
```

---

## 10. Common Confusion Points

| Confusion | Clarification |
|-----------|--------------|
| `InStock` vs. `InventoryDateIn IS NOT NULL` | `InStock` is a bit flag set manually/programmatically. The definitive "in inventory" check requires `InventoryDateIn IS NOT NULL AND ShipDate IS NULL AND IdOrder IS NULL`. |
| `Inventory` view includes parts? | **No.** The `Inventory` view filters `IdPart IS NULL OR IdPart = 0`. Part inventory must be queried from `Productions` directly. |
| `cust` vs. `IdLocation` | `IdLocation` is the warehouse (CA, TN, CN). `cust` is a sub-zone label within CA (CELL/TENN/CONN). They are not the same — TN stock has `IdLocation = 3`, not `cust = "TENN"`. |
| Production family vs. warehouse location | The CA / TJ / EN routing family comes from production-control data, not from the inventory location row. |
| DK inventory vs. regular inventory | Both live in `Productions`. DK = `Styles.IsDKStyle = 1`. The `Dkz` suffix distinguishes DK variants of the same base style. |
| `Outtrack = 0` filter | `Outtrack <> 0` means the item is married to a packing list. Use `Outtrack = 0 OR Tracking = Outtrack` to include all valid unshipped stock. |
| `IdLocation = 6` | Special order-tied production row ("From Order"), not free-standing stock. |
| Raw materials | NOT covered here — see `katzkin-raw-materials`. |

---

## 11. Related Skills

| Skill | Relationship |
|-------|-------------|
| `katzkin-tracking` | Every inventory item has a Tracking number. That skill covers `Productions_TX_LookupTracking` SP. |
| `katzkin-kit-types` | Explains ItemType, LeatherContent, SeatConfiguration used in inventory |
| `katzkin-manufacturing` | How kits are produced and eventually enter inventory (QCRCV step) |
| `katzkin-raw-materials` | Raw material inventory (leather, vinyl) — totally separate system (VPO app, `FabricsInventory` table) |
| `katzkin-order` | When `IdOrder` is populated on a Productions row, it links to the order that consumed the inventory |
| `katzkin-order-entry` | Order entry checks `Inventory_Available()` to route order → stock vs. production |
