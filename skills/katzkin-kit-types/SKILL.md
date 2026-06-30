---
name: katzkin-kit-types
description: "Domain knowledge for classifying and understanding Katzkin kit types. Covers ItemType enum (Kit, KitPart, SpecialtySeats, FirstPass/Expresssew/SignatureCraft), LeatherContent grades (Regular, Deluxe, All-Leather, All-Vinyl, Rear Vinyl, LIOF/AVRR, LIOAR, LIOFM/AVR), SeatConfiguration (CompleteInterior, FrontSeatsOnly, RearSeatsOnly, etc.), row count (1-row, 1.5-row jump seat, 2-row, 3-row), IsDKStyle flag, and how kit type affects pricing route. Use when asking about loại kit, phân loại kit, leather content, seat config, kit là gì, Regular vs Deluxe, LIOF là gì, LIOAR là gì, 1-row 2-row 3-row kit, jump seat, CompleteInterior, FrontSeatsOnly, IsDKStyle, hay ItemType trong hệ thống."
metadata:
  version: "1.0.0"
  languages: "sql, vb.net"
---

# Katzkin Kit Types — Domain Knowledge

## Overview

A **kit** in Katzkin is a set of custom-cut and sewn leather/vinyl seat cover pieces for a specific vehicle. Every order line (Production) has a kit characterized by four dimensions:

1. **Item Type** — what kind of product is it? (code: `IdItemType`)
2. **Leather Content** — what mix of leather/vinyl? (code: `IdSeatLeatherContent`)
3. **Seat Configuration** — which rows/seats are covered? (code: `IdSeatConfiguration`)
4. **Row Count** — how many rows does the base pattern cover? (`Styles.Rows`)

---

## 1. Item Type (`ItemTypes` table, `ItemType.ItemType` enum)

Stored as `IdItemType` on the `Items`/`Styles` entity and `Productions` table.

| ID | Enum Name | Description |
|----|-----------|-------------|
| 12 | `Kit` | Standard leather/vinyl seat kit — main product |
| 13 | `KitPart` | Individual component of a kit (headrest, seat back, etc.) |
| 38 | `SpecialtySeats` | Specialty seat program (same pricing flow as Kit for seat configs)  |
| 35 | `FirstPass` | "First Pass" production service level — adds **$700 × rows** surcharge |
| 36 | `Expresssew` | "ExpressSew" service level — adds **$700 × rows** surcharge |
| 37 | `SignatureCraft` | "Signature Craft" service level — adds **$700 × rows** surcharge |
| 14 | `Leather` | Raw leather piece (not a full kit) |
| 28 | `Vinyl` | Vinyl piece |
| 15 | `Logo` | Logo embroidery |
| 17 | `Miscellanea` | Generic miscellaneous item |
| 32 | `MISCNORNDNODISC` | Misc, no round-up, no discount |
| 5 | `Exotic` | Exotic leather material |
| 4 | `Dash` | Dashboard cover kit |
| 6 | `FloorMats` | Floor mats |

> **Pricing note:** `Kit` and `SpecialtySeats` types are treated identically in the pricing engine. The `FirstPass`/`Expresssew`/`SignatureCraft` items are service upgrades that add a per-row surcharge on top of the kit price.

---

## 2. Leather Content / Kit Grade (`LeatherContents` table, `LeatherContent.SeatLeatherContentType` enum)

Stored as `IdSeatLeatherContent` on Productions. Controls the material mix used to build the kit and which pricing path is used.

| ID | Enum Name | Code | Display | Description |
|----|-----------|------|---------|-------------|
| 1 | `Regular` | N | Regular | Front seats: leather face + vinyl sides/back. Rear: vinyl. Standard grade. |
| 2 | `Deluxe` | Y | Deluxe | Front AND rear all-surface leather (no vinyl backing on visible areas). Premium grade. |
| 3 | `AllLeather` | L | All Leather | Entire kit — all pieces — in leather material. Applies `AllLeatherAdjust` multiplier (+30%). |
| 4 | `AllVinyl` | V | All Vinyl | Entire kit in vinyl. Applies `AllVinylAdjust` multiplier (−35%). |
| 5 | `RearVinyl` | R | Rear Vinyl | Front leather, rear in vinyl (partial leather content). |
| 6 | `LIOF_AVRR` | 6 | LIOF/AVRR | **Leather In-Face Only / All-Vinyl Rear Row** — leather only on seat face (bolster = vinyl), rear row fully vinyl. |
| 7 | `LIOAR` | 7 | LIOAR | **Leather In-Outside And Rear** — alternative reduced-leather configuration. |
| 8 | `LIOFM_AVR` | 8 | LIOFM/AVR | **Leather In-Face and Middle / All-Vinyl Rear** — leather on face + middle, rear in vinyl. |

### Door Leather Content (separate enum `DoorLeatherContentType`)

| ID | Name | Notes |
|----|------|-------|
| 1 | `Regular` | Standard door panel material |
| 2 | `Deluxe` | Premium door panel |
| 3 | `AllLeather` | Full leather door panels |
| 4 | `AllVinyl` | Vinyl door panels |
| 9 | `Exotic` | Exotic (fancy leather) door panels |
| 10 | `NoDoors` | No door panels in kit |

### Pricing Impact by Leather Content

| Content | Pricing Path | Price Adjustment |
|---------|-------------|-----------------|
| Regular, AllVinyl, AllLeather | `CalcRegularPrice()` → `NewCAxRows` | AllLeather ×`AllLeatherAdjust`; AllVinyl ×`AllVinylAdjust` |
| Deluxe (1-row seat config) | `CalcRegularPrice()` | Treated as Regular for price tier |
| Deluxe (2-row or 3-row) | DK/Deluxe price path → `NewTNxRowsDeluxePrice` | |
| RearVinyl | `CalcRegularPrice()` | Same as Regular tier |
| LIOF_AVRR, LIOAR, LIOFM_AVR | Dedicated promo fields: `CuspromoLiofAvr`, `CuspromoLiofLior`, `CuspromoLiofMAvr` | Special pricing — usually direct promo prices |

---

## 3. Seat Configuration (`SeatConfigurations` table, `SeatConfiguration.SeatConfigurationTypes` enum)

Controls **which rows/seats** are included in the kit. Stored as `IdSeatConfiguration` on Productions and referenced via `SEATSPECIAL` column.

| ID (Type) | ID (Code) | Name | Display | Rows counted |
|-----------|-----------|------|---------|--------------|
| 1 | 1 | `CompleteInterior` | Complete Interior | All rows (default) |
| 2 | 2 | `FrontSeatsOnly` | Front Seats Only | **1-row** |
| 3 | 6 | `RearSeatsOnly` | Rear Seats Only | **1-row** |
| 4 | 3 | `FrontAndRearOnly` | Front and Rear Only | **2-row** |
| 5 | 4 | `FrontAndMiddleOnly` | Front and Middle Only | **2-row** |
| 6 | 5 | `MiddleAndRearOnly` | Middle and Rear Only | **2-row** |
| 7 | 7 | `MiddleSeatsOnly` | Middle Seats Only | **1-row** |

> **Two IDs:** `SeatConfigurationTypes` (used in code logic) ≠ `SeatConfigurationCode` (stored in DB & used in some reports). Always check which one is being referenced.

### Helper Functions (from `GlobalLibrary.vb`)

```vb
' Returns True if kit covers only ONE row of seats
IsOneRowSeatConfiguration(id) 
' → FrontSeatsOnly OR RearSeatsOnly OR MiddleSeatsOnly

' Returns True if kit covers exactly TWO rows
IsTwoRowSeatConfiguration(id)
' → FrontAndMiddleOnly OR FrontAndRearOnly OR MiddleAndRearOnly

' Maps seat config + style rows → pricing row number (1, 2, or styleRows)
GetRowNumberBySeatConfiguration(idSeatConfig, sRows)
```

### Pricing Impact of Seat Configuration

- **Single-row config** + 3-row style → priced as **1-row** (`NewCA1RowRegularPrice`)
- **CompleteInterior** + 3-row style → priced as **3-row** (`NewCA3RowsRegularPrice`)
- **Any config** + 1-row style → priced as **1-row**
- **Two-row config** → priced as **2-row** (`NewCA2RowsRegularPrice`)
- **AllVinyl adjustment** also applies if `StyleRows = 3 AND config = RearSeatsOnly`

---

## 4. Row Count (`Styles.Rows` field)

The `Styles` table has a `Rows` field (1, 2, or 3). This is the **pattern's native row count** — how many rows the style was designed for.

### 1.5-Row Kits (Jump Seat)

A sub-category of 2-row styles for vehicles with jump seats. Detected in code by `Style.isOneAndAHalfRow(styleDescription)`:
- Matches a hardcoded list of style codes (`OneAndAHalfRowCodes` in `Item.vb`):
  `"VDO10", "EFO119", "EFO117", "IFO119", "IFO117", "ZFO119", "CFO119", "CFO117", "XYFO73", "PSFO10", "XYFO71", "XYMA71", "XYMA73", "DNI08", "INI08", "N2NI08", "ISZ08", "SVTO76", "STTO14", "VTO70", "VTO79", "HTO15", "K2TO15", "P2TO14", "T2TO14", "K2TO18", "HTO18", "CTO15", "CTO18", "STTO13", "ZTO18", "XYTO15", "STTO16"`
- **OR**: `Style.Rows = 2 AND Style.RearJumpSeat = true`

1.5-row kits use **`NewCA15RowsRegularPrice`** (or `Cost.GenericKZREG15` fallback) for pricing.

### Row Count → Pricing Tier Summary

| Rows | SeatConfig | Price Field Used |
|------|-----------|-----------------|
| 1 | Any | `NewCA1RowRegularPrice` / `GenericKZREG1` |
| 1.5 | Any | `NewCA15RowsRegularPrice` / `GenericKZREG15` |
| 2 | Any (not single-row) | `NewCA2RowsRegularPrice` / `GenericKZREG2` |
| 3 | CompleteInterior | `NewCA3RowsRegularPrice` / `GenericKZREG3` |
| 3 | FrontSeatsOnly/RearOnly/MiddleOnly | `NewCA1RowRegularPrice` / `GenericKZREG1` |

---

## 5. DK Kits (`IsDKStyle` Flag)

The `Styles` table has an `IsDKStyle` boolean flag. When `true`, the pattern was sourced from **DK** (Katzkin's Malaysian subsidiary) and uses the DK pricing path:
- Base price from `DKPriceBasics` table (not `Cost.GenericKZREGx`)
- Customization premium from `DKPriceCustomizations` (PSP/PS/PP)
- Pricing route codes `DKD` or `DED` (vs. `KRD`/`KDD` for Katzkin-made kits)

`IsDKStyle` is the actual business split between DK and Katzkin patterns; the shared `Items.IdItem` / `Styles.IdItem` key only links the master records together.

DK kits follow the same `IsDKStyle` flag logic in `PCDefault_IsDKStyle()`.

Sonoma is not a separate kit type. It is a DK order/program flag layered on top of the DK style record, pricing path, and shipping rules.

---

## 6. Style Flags Affecting Kit Behavior

Key flags on the `Styles`/`Items` table:

| Flag | Type | Description |
|------|------|-------------|
| `Discountable` | bool | Controls whether new pricing algorithm applies |
| `IsDKStyle` | bool | Routes to DK pricing path |
| `RearJumpSeat` | bool | Combined with `Rows=2` to detect 1.5-row |
| `No2ToneUpcharges` | bool | Suppresses two-tone upcharge for this style |
| `NoTuscanyUpcharges` | bool | Suppresses Tuscany upcharge for this style |
| `StyleNoCurrentModelYearPricing` | bool | Adds NCMY surcharge (~$30) |
| `ShowInPriceList` | bool | Included in OLOE price list (`ItemPrices` table) |
| `Approved` | bool | Style approved and visible in ordering |

---

## 7. OLOE Kit Classification

In OLOE (online order), leather content translates as:
- `"Y"` → Deluxe
- `"N"` → Regular
- `"L"` → All Leather
- `"V"` → All Vinyl
- `"R"` → Rear Vinyl
- `"6"` → LIOF/AVRR
- `"7"` → LIOAR
- `"8"` → LIOFM/AVR

The `SeatSpecial` (aka `SEATSPECIAL`) field on Productions stores the seat configuration code (1–7), displayed via `Translations.SpecialSeatConfiguration()`.

---

## 8. Service Level Upgrades

These are separate `ItemType` codes that appear as add-on line items on an order:

| Service | ItemType ID | Surcharge |
|---------|-------------|-----------|
| First Pass | 35 | $700 × row count |
| ExpressSew | 36 | $700 × row count |
| Signature Craft | 37 | $700 × row count |

Row count used = `GetRowNumberBySeatConfiguration(IdSeatConfiguration, StyleRows)`.

Ticket label printed for these: `OnlyMainTicketPrint = {"FIRST PASS", "EXPRESSSEW", "SIGNATURE CRAFT"}` — they generate only the main ticket, no sub-component tickets.

---

## Diagnostic Queries

### Check a style's classification

```sql
SELECT s.Description, s.Rows, s.IsDKStyle, s.Discountable,
       s.RearJumpSeat, s.No2ToneUpcharges, s.NoTuscanyUpcharges,
       s.StyleNoCurrentModelYearPricing, s.Approved, s.ShowInPriceList,
       it.Description AS ItemTypeName
FROM Items s
JOIN ItemTypes it ON it.IdItemType = s.IdItemType
WHERE s.Description = '<style_code>'
```

### Check leather content of a production

```sql
SELECT p.Tracking, p.IdSeatLeatherContent, lc.Description AS LeatherContent,
       p.IdSeatConfiguration, sc.Description AS SeatConfig,
       s.Rows, s.IsDKStyle,
       s.Description AS StyleCode
FROM Productions p
JOIN LeatherContents lc ON lc.IdLeatherContent = p.IdSeatLeatherContent
JOIN SeatConfigurations sc ON sc.IdSeatConfiguration = p.IdSeatConfiguration
JOIN Items s ON s.IdItem = p.IdItem
WHERE p.Tracking = '<tracking>'
```

### List all 1.5-row styles

```sql
SELECT s.Description, s.Rows, s.RearJumpSeat
FROM Items s
WHERE s.RearJumpSeat = 1 AND s.Rows = 2
ORDER BY s.Description
```

### Count orders by leather content type

```sql
SELECT lc.Description AS LeatherContent, COUNT(*) AS LineCount
FROM Productions p
JOIN LeatherContents lc ON lc.IdLeatherContent = p.IdSeatLeatherContent
JOIN Orders o ON o.IdOrder = p.IdOrder
WHERE o.OrderDate >= DATEADD(month, -1, GETDATE())
GROUP BY lc.Description
ORDER BY LineCount DESC
```

---

## Exotic Leather Rules (CSR Training Manual 2017)

Exotic leathers (Croc, Python, Ostrich, Shark, etc.) have special ordering restrictions:

### Insert / Wing Limits

| Kit Row Count | Max Exotic Inserts | Max Exotic Wings |
|--------------|-------------------|-----------------|
| 1-row | 2 | 2 |
| 2-row | 4 | 4 |
| 3-row | 6 | 6 |

- **Insert** = center cushion panel (front or rear)
- **Wing** = side bolster panel

### Row Limitations

- Exotic materials **cannot** cover the **entire rear seat** on a 2-row or 3-row kit.
- At least one non-exotic panel must be present per row if exotics are used.
- 1-row (front-only) kits: exotics may cover all panels.

### Two-Tone Restriction

- **Facing and center** panels **cannot both be exotic** — at least one must be standard leather or vinyl.
- Two-tone orders where both tones are exotic are rejected at order entry.

### Ordering Restrictions

- Exotic orders require **CSR supervisor sign-off** before submission.
- Exotic styles cannot be ordered through OLOE — must be entered manually in MainShell.
- Lead time for exotics is typically +5–7 business days over standard.

### CSR Handling

When a customer asks for exotic panels:
1. Verify the style supports exotics (check `Items.IsExotic` or equivalent flag).
2. Confirm panel count is within limits above.
3. Get supervisor approval, then enter in MainShell with notes.
