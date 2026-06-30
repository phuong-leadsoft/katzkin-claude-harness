---
name: katzkin-tracking
description: Domain knowledge for Katzkin Tracking. In this system, "tracking" always means a Katzkin production tracking number (integer) — NOT a FedEx/UPS number. Use this skill whenever the user says "tracking", "tracking number", "cho tôi tracking", "thông tin tracking", "tra cứu tracking", or provides a bare integer that is a tracking ID. Covers dbo.Productions table, production controls (QC/cut/sew/pack), shipment info, change requests, kit details. The stored procedure is Productions_TX_LookupTracking.
version: 2.0.0
languages: sql
---

# Katzkin Tracking — Domain Knowledge

## Overview

In the Katzkin system, **"tracking"** always refers to a **Katzkin internal production tracking number** (an integer, e.g. `7065396`). It identifies one kit (leather set for one vehicle) going through the factory. It is **not** a FedEx/UPS carrier tracking number — `ShippingTracking` is the carrier number.

When support asks who moved a promised date, MainShell reads `dbo.ProductionsDataChanges` for the current tracking and shows the old date, new date, who made the change, and the audit timestamp in the Lookup Tracking schedule-date popup.

Lookup Tracking also has a **Hides** action for raw hide usage on the same tracking. It opens a read-only summary that combines the production row with the attached hide inventory and control history, so support can see which hide barcodes were used, how much square footage was issued, who inspected the hide, and when it was assigned to cutting. If no hides are attached, the dialog shows `Hides : NONE`.

Use this skill when:
- User says "tracking", "tracking number", or provides a bare integer in tracking context
- "cho tôi thông tin tracking \<number\>", "tra cứu tracking", "tìm tracking", "check tracking"
- Looking up production status, schedule, shipment, or kit details
- Reviewing QC, cut, sew, packing steps for a kit
- Reviewing hide usage, hide inspection history, or cutter issue history for one tracking
- Finding the linked invoice/order for a tracking

**→ See also:** `katzkin-order` skill for linked order/invoice details.

**Always use:** `EXEC dbo.Productions_TX_LookupTracking @tracking = <number>`

> **Database**: Always query against the **`katzkin`** database. When using `execute_sql`, always prefix with `USE katzkin;` or ensure the connection targets the `katzkin` database.

---

## Primary Query

```sql
USE katzkin;
EXEC dbo.Productions_TX_LookupTracking @tracking = <number>
```

Returns one row with full kit details. If no rows returned → tracking does not exist.

---

## Field Logic & Interpretation

### Customer Display

```
CustCode + " " + CustName
```

- If `CustCode` is blank → use `location + " " + CustName`
- **CustCode = "19606"** = AutoNation dealer (special — has DesignYourOwn codes)
- Customer is the dealer who placed the order, not the end vehicle owner

### Style / Kit Description

Display as: `Style + dkz + "   " + PartComponentFull`

Example: `KA-1016DK3   Full Set`

- `Style` = leather style code (e.g. `KA-1016`)
- `dkz` = DK-style suffix appended directly (e.g. `DK3`), blank if not a DK kit
- `PartComponentFull` = component description (e.g. `Full Set`, `Front Only`)
- `ItemCarType` = vehicle make + model (e.g. `Toyota Camry`)
- `rows` = number of seat rows (1, 2, or 3)

### Colors

| Field | Description |
|-------|-------------|
| `color` (→ `Color`) | **Main leather color** — display value adjusted by SpecialPerfColor() based on LeatherContent + PerfStyle + Tones. May include perf suffix. |
| `Color2` | Secondary leather color (2-tone kits) |
| `Color3` | 3-tone wing/door color |
| `DoorColor` | Door panel leather color (separate from seat color) |
| `PipingColor` | Piping color — show if not blank |
| `StitchColor` | Stitch color — show only if PipingColor is blank |
| `ContrastStitch` | Contrast stitch description |

> **Piping vs Stitch rule:** Show `PipingColor` if it has a value; otherwise show `StitchColor`. Never show both. Label the field accordingly ("Piping Color" or "Stitch Color").

### Design (DesignCode + PerfStyle)

Composite computed field from two columns:

| DesignCode | PerfStyle | Display |
|------------|-----------|---------|
| `G` | any | `Gath No Perf` |
| `F` | any | `Flat No Perf` |
| `P` | `2` | `Perf Inserts` |
| `P` | `3` | `Perf Centers` |
| `P` | `4` | `Perf Body` |
| `P` | `5` | `Perf Combo` |
| `P` | `6` | `Perf Wings` |
| `P` | other | `Flat Perf` |
| `Q` | `2` | `Perf Inserts` |
| `Q` | `3` | `Perf Centers` |
| `Q` | `4` | `Perf Body` |
| `Q` | `5` | `Perf Combo` |
| `Q` | `6` | `Perf Wings` |
| `Q` | other | `Perf` |
| any | `8`–`11` | Use `SeatPerfOption` description directly |
| — | — | blank |

If `W3Perf = 1` → append ` / Perf Wings` to the design label.
If `SeatPerfOption` is blank → treat as `No Perf`.

### Logo

- Display: `"<IdLogoQuantity> <Logo> <ThreadColor>"` — e.g. `2 K-101 Black`
- If `Logo` is blank → display `NONE`

### Carpet Logic (cascade priority)

1. `carpetCode` not blank → `<carpetCode> <carpetColor2> (ACTUAL)` — actual carpet ordered
2. Else `carpetColor` not blank → `<carpetColor> (OE)` — OE/original equipment color
3. Else → look up item's default carpet from Bible → `<carpet> (BIBLE)`
4. If style has no carpets → blank

### Door Design (IdDoorDesign)

| Value | Display |
|-------|---------|
| `-1` | blank |
| `2` or `5` | `Regular` |
| `6` | `No Doors` |
| other | blank |

### Ship Date Logic

The actual ship date uses this cascade (year 2000 = sentinel/placeholder = treat as empty):

```
1. Shipdate not NULL AND Shipdate.year >= WhoDateTime.year AND Shipdate >= ScheduledDate
   → Show Shipdate + ShipTime
2. Else WiPoutDate not NULL AND WiPoutDate.year >= WhoDateTime.year AND WiPoutDate >= ScheduledDate
   → Show WiPoutDate (no time)
3. Else → Not shipped yet
```

### Inventory Date

`inventorydatein` = date kit arrived in factory inventory. Only valid if `inventorydatein.year >= WhoDateTime.year`.

### From Stock / OutTrack

- `OrderFromStock = 1` → kit fulfilled from stock (not custom-manufactured)
- `outtrack > 0` → kit was pulled from another tracking; `outtrack` = source tracking number
  - Look up source tracking to get its `LocCode` → display as `Y LOC: <LocCode>`

### Limbo (WhyLimbo)

`WhyLimbo > 0` → kit is blocked in limbo, cannot proceed to production.

Simple values (1–6):

| Value | Reason |
|-------|--------|
| `0` | Not in limbo |
| `1` | Terms Limbo — dealer payment terms issue |
| `2` | Credit Limit Limbo — dealer over credit limit |
| `3` | Credit Card Limbo — credit card problem |
| `4` | Bible Question Limbo — order config question |
| `5` | Carpets Limbo — carpet spec missing |
| `6` | Duplicate OLOE# |

Values ≥ 50 are **bitmask** (`value − 50`), encoding multiple simultaneous reasons:

| Bit | +Value | Reason |
|-----|--------|--------|
| 0 | +1 | Terms |
| 1 | +2 | CrLim (Credit Limit) |
| 2 | +4 | CrCard (Credit Card) |
| 3 | +8 | Bible |
| 4 | +16 | Carpet |
| 5 | +32 | Dupl OLOE# |

Example: `WhyLimbo = 53` → `53 − 50 = 3` → bit0 + bit1 → "Terms, CrLim"

### Tek Stitch (IdTekStitchPYP > 0)

- `TekPYPProcess` = process name
- `TekPYPDescription` = design name
- `TekSLocDescription` = stitch location (e.g. "Center", "Wings")
- `Tek3TStitchColor/2/3` = 3-tone Tek stitch colors
- `TekCombineWing = 1` → wings share same Tek design as seats

---

## Production Steps

```sql
SELECT pc.ControlType, pc.employee, pc.ControlDate, pc.ControlTime, pc.EmployeeCode
FROM dbo.ProductionsControls pc
JOIN dbo.Productions p ON p.IdProduction = pc.IdProduction
WHERE p.tracking = <number>
ORDER BY pc.ControlDate, pc.ControlTime
```

> Dates with year = 2000 are sentinel values — treat as not yet completed.

| ControlType | Step | Notes |
|-------------|------|-------|
| `1` | QC2 Approval | Red flag if `partcount = true` (part count mismatch) |
| `3` | Leather Cutter assigned | Code "T0000"=TJ pre-assigned, "E0000"=EN pre-assigned, "T9999"=MainTkt |
| `4` | Vinyl Cutter assigned | |
| `5` | Additional Leather Cutter | |
| `6` | Additional Vinyl Cutter | |
| `8` | QC1 Approval | Red flag if `countpass = false` |
| `16` | Main Ticket printed | Valid only if ControlDate.year >= WhoDateTime.year |
| `17` | Cutting Assigned | Valid only if ControlDate.year >= WhoDateTime.year |
| `28` | Packing complete | Valid only if year check passes |
| `29` | Leather Cut complete | EmployeeCode "M" prefix = machine cut, "T" = table cut |
| `30` | Vinyl Cut complete | EmployeeCode "G" prefix = Gerber cutter |
| `31` | Foam Dept | Date "01/01/2000" = not yet |
| `66` | Bundle Complete (Leather) | |
| `67` | Bundle Complete (Vinyl) | |
| `69` | QC1 In | |
| `70` | QC2 In | |
| `71` | Perf Complete | |
| `72` | Carpet Complete | |
| `90` | Foam Approval | |
| Logo | Logo operator | From `LOGOOPER` + `LogoDt` in main SP result (not in controls table) |

---

## Change & Delete Requests

```sql
-- Change requests for this order
SELECT ChangeRequestDetail, RequestedBy, RequestedDate, ApprovedBy, ApprovedDate
FROM dbo.OrdersChanges
WHERE IdOrder = <IdOrder from tracking result>

-- Delete requests for this tracking
SELECT RequestedBy, RequestedDateTime, ApprovedBy, ApprovedDateTime, Result
FROM dbo.ProductionsRequestForDelete
WHERE tracking = <number>
-- Result: 2 = Approved, 3 = Denied
```

---

## Shipment Detail (FedEx / UPS)

Carrier is determined by `ShipVia` containing "FEDX" or "UPS":

```sql
-- FedEx
SELECT ServiceType, R_Company, R_Address1, R_City, R_State, R_PostalCode,
       Tracking AS CarrierTracking, DeliveryDate, NetCharge, Weight, Status, [Error]
FROM dbo.FX_ShipmentRequestDetailWSResult
WHERE TrackingKatzkin2 = <tracking>

-- UPS
SELECT ServiceType, R_Company, R_Address1, R_City, R_State, R_PostalCode,
       Tracking AS CarrierTracking, TransportationCharges, TotalCharges, BillingWeight, Status
FROM dbo.Ups_ShipmentRequestDetailWSResult
WHERE TrackingKatzkin2 = <tracking>
```

### Delivery Date vs Transportation

- On **FedEx** rows, the Lookup Tracking support view shows **Delivery Date** as the carrier's arrival estimate/response value. It is carrier-supplied, so it may change if the carrier updates the shipment.
- On **UPS** rows, that same screen position is reused for **Transportation** charges. It is a legacy UI compromise, so users should not read the UPS value as an arrival date.
- The value is not derived from `ShipDate`. `ShipDate` is the warehouse/shipping milestone; `Delivery Date` is the carrier's arrival information.
- If the carrier row is missing, the screen cannot populate either value.

### Package dimensions in Lookup Tracking

Lookup Tracking shows the raw carrier dimensions alongside the shipment details when the carrier response includes them.

| Field | Meaning |
|-------|---------|
| Length | Package length from the FedEx/UPS shipment row. |
| Width | Package width from the FedEx/UPS shipment row. |
| Height | Package height from the FedEx/UPS shipment row. |
| Weight | Carrier-reported shipment weight. |

- These values are read-only on the support screen.
- Length is part of the carrier's box-size record, not a vehicle-part length or style length.
- If Length is blank or wrong, the fix belongs in the shipping-dimension setup or the shipment creation flow that produced the carrier label.
- Dimensional weight and label troubleshooting depend on the full package size, not just the scale weight.

---

## Common Queries

### Full tracking lookup
```sql
EXEC dbo.Productions_TX_LookupTracking @tracking = 7065396
```

### All trackings for an invoice
```sql
SELECT p.tracking, p.ScheduledDate, p.shipdate, p.ShippingTracking,
       i.description AS Style, l.code AS Location, p.ProductionNotes
FROM dbo.Productions p
JOIN dbo.Orders o ON o.IdOrder = p.idorder
JOIN dbo.Items i ON i.iditem = p.iditem
JOIN dbo.Locations l ON l.idlocation = p.idlocation
WHERE o.Invoice = '3196868'
ORDER BY p.tracking
```

### Unshipped trackings overdue
```sql
SELECT p.tracking, p.ScheduledDate, o.Invoice, l.code AS Loc,
       DATEDIFF(day, p.ScheduledDate, GETDATE()) AS DaysLate
FROM dbo.Productions p
JOIN dbo.Locations l ON l.idlocation = p.idlocation
LEFT JOIN dbo.Orders o ON o.IdOrder = p.idorder
WHERE p.shipdate IS NULL
  AND p.WiPoutDate IS NULL
  AND p.ScheduledDate < GETDATE()
ORDER BY p.ScheduledDate
```

### Find by carrier tracking number
```sql
SELECT p.tracking, p.ShippingTracking, p.shipdate, o.Invoice
FROM dbo.Productions p
LEFT JOIN dbo.Orders o ON o.IdOrder = p.idorder
WHERE p.ShippingTracking = '<fedex_or_ups_number>'
```

---

## Linked Skill

When the user also asks about order-level info (price, customer address, order status, line items), pivot to the **`katzkin-order`** skill using the `Invoice` from the tracking result:

```sql
SELECT * FROM dbo.Orders WHERE Invoice = '<Invoice>'
SELECT * FROM dbo.OrderDetails WHERE IdOrder = <IdOrder>
```

---

## Output Format

Always use markdown tables. Never bullet lists for structured data.

### Single tracking — header

| Field | Value |
|-------|-------|
| Tracking | 7065396 |
| Invoice | 3196868 |
| Scheduled Date | April 10, 2026 |
| Original Sched. | March 28, 2026 |
| Customer | 12345 ACME MOTORS |
| Vehicle | Toyota Camry |
| Style | KA-1016DK3 · Full Set · 2 rows |
| Main Color | Black Perf Inserts |
| Door Color | Black |
| Piping Color | Red |
| Design | Perf Inserts |
| Logo | 2 K-101 Black |
| Carpet | PT-200 Gray (ACTUAL) |
| Carrier | FedEx |
| Carrier Tracking | 794644774276 |
| Inventory In | April 3, 2026 |
| Ship Date | April 5, 2026 |
| Location | TX |
| From Stock | N |
| Limbo | — |
| Last Updated | Jorge A. · Apr 3, 2026 08:15 |

### Production steps (when requested or relevant)

| Step | Completed By | Date | Time |
|------|-------------|------|------|
| Main Ticket | — | — | — |
| Cutting Assigned | — | — | — |
| Leather Cutter | Maria G. | Apr 3, 2026 | 09:30 |
| QC1 Approval | — | — | — |
| Packing | — | — | — |

### Production steps (when requested or relevant)

| Step | Completed By | Date | Time |
|------|-------------|------|------|
| Main Ticket | — | — | — |
| Cutting Assigned | — | — | — |
| Leather Cutter | Maria G. | Apr 3, 2026 | 09:30 |
| QC1 Approval | — | — | — |
| Packing | — | — | — |

### Display rules
- `ShippingTracking` (carrier number) → label as **"Carrier Tracking"**, never "tracking"
- `tracking` (Katzkin internal) → label as **"Tracking"**
- Year-2000 sentinel dates → display as `—`
- NULL ship date → `Not shipped yet`
- `WhyLimbo = 0` → `—`; else show decoded reason string
- `outtrack > 0` → add note `from stock tracking <outtrack>`
- `OrderFromStock = 1` → note "Fulfilled from stock"

---

## Rich UI Output — `<tracking-card>`

Use `<tracking-card>` to display full production kit details in a rich card UI. Always prefer this over plain tables for single-tracking lookups.

### Format

```
<tracking-card>
{
  "tracking": 7065396,
  "invoice": "3196868",
  "po": "PO-1234",
  "location": "TX",
  "scheduledDate": "Apr 10, 2026",
  "originalScheduledDate": "Mar 28, 2026",
  "inventoryDate": "Apr 3, 2026",
  "shipDate": "Apr 5, 2026",

  "customer": "12345 ACME MOTORS",
  "shipVia": "FEDEX GROUND",
  "carrierTracking": "794644774276",

  "style": "KA-1016DK3   Full Set",
  "vehicle": "Toyota Camry 2024",
  "wrapColor": "Black Perf Inserts",
  "doorColor": "Black",
  "kitTones": "",
  "pipingLabel": "Piping Color",
  "pipingColor": "Red",
  "contrastStitch": "",
  "design": "Perf Inserts",
  "tek": "TEK-5 Standard Center",
  "leatherContent": "100% Leather",
  "seatSpecials": "Heated Seats",
  "logos": "2 K-101 Black",
  "doors": "Regular",
  "carpet": "PT-200 Gray (ACTUAL)",
  "seatCool": "No",

  "stock": "N",
  "bin": "A-23",
  "limbo": "",
  "walkThrough": false,
  "doneBy": "JORGE · Apr 3, 2026 08:15",
  "mnfgNotes": "Rush order",
  "productionNotes": "",

  "controls": [
    {"step": "Main Ticket",      "date": "Mar 28 10:00", "employee": "JORGE",   "status": "done"},
    {"step": "Cutting Assigned", "date": "Mar 28 11:00", "employee": "MIKE",    "status": "done"},
    {"step": "Leather Cutter",   "date": "Mar 29 09:00", "employee": "MARIA G.","status": "done"},
    {"step": "Vinyl Cutter",     "date": "Mar 29 10:00", "employee": "BOB",     "status": "done"},
    {"step": "Count / QC1",      "date": "Mar 29 14:00", "employee": "LISA",    "status": "done"},
    {"step": "Leather Bundle",   "date": "Mar 30 09:00", "employee": "TOM",     "status": "done"},
    {"step": "Main Sew / QC2",   "date": "Mar 30 14:00", "employee": "ANNA",    "status": "done"},
    {"step": "Packing",          "date": "Apr 3 08:00",  "employee": "DAVID",   "status": "active"},
    {"step": "Shipped",          "date": "",             "employee": "",         "status": "pending"}
  ],

  "shipping": {
    "carrier": "FedEx",
    "serviceType": "FEDEX_GROUND",
    "status": "OK",
    "shipDate": "Apr 5, 2026",
    "deliveryDate": "Apr 8, 2026",
    "netCharge": "$18.50",
    "recipient": {
      "company": "ACME MOTORS",
      "address": "123 Main St",
      "city": "Dallas",
      "state": "TX",
      "zip": "75201"
    }
  }
}
</tracking-card>
```

### Field mapping from SP result to tracking-card JSON

| JSON field | Source column | Notes |
|---|---|---|
| `tracking` | `tracking` | always an integer |
| `invoice` | `Invoice` | from Orders via IdOrder |
| `po` | `po` | customer PO number |
| `location` | `LocCode` | 2-letter location code |
| `scheduledDate` | `ScheduledDate` | formatted "Mon D, YYYY" |
| `originalScheduledDate` | `OriginalScheduledDate` | omit if same as scheduledDate |
| `inventoryDate` | `inventorydatein` | omit if year=2000 or NULL |
| `shipDate` | Ship date cascade result | omit if not shipped |
| `customer` | `CustCode + " " + CustName` | use `location + " " + CustName` if CustCode blank |
| `shipVia` | `ShipVia` | carrier name only (no tracking#) |
| `carrierTracking` | `ShippingTracking` | the FedEx/UPS number |
| `style` | `Style + dkz + "   " + PartComponentFull` | |
| `vehicle` | `ItemCarType` | e.g. "Toyota Camry 2024" |
| `wrapColor` | `Color` | main leather color (SpecialPerfColor adjusted) |
| `doorColor` | `DoorColor` | omit if same as wrapColor |
| `kitTones` | From Tones table | omit if blank |
| `pipingLabel` | `"Piping Color"` or `"Stitch Color"` | use Piping if PipingColor present, else Stitch |
| `pipingColor` | `PipingColor` or `StitchColor` | precedence rule applies |
| `contrastStitch` | `ContrastStitch` | omit if blank |
| `design` | Computed design string | from DesignCode + PerfStyle table |
| `tek` | From Teks table | TEK process + description + stitch location |
| `leatherContent` | `SeatLeatherContent` | |
| `seatSpecials` | `SeatCoolType` + `SeatCoolingSystem` | seat config description |
| `logos` | `IdLogoQuantity + " " + Logo + " " + ThreadColorCode` | "NONE" if Logo blank |
| `doors` | IdDoorDesign decoded | "Regular"/"No Doors" |
| `carpet` | Carpet cascade result | |
| `seatCool` | `SeatCoolingSystem` | omit or "No" if false |
| `stock` | `orderfromstock`/`outtrack` | "Y LOC: TX", "N", or blank |
| `bin` | `bin` | |
| `limbo` | WhyLimbo decoded | omit if 0 |
| `walkThrough` | `WalkThrough` | boolean |
| `doneBy` | `Whoname + " · " + Whodatetime` | formatted |
| `mnfgNotes` | `MnfgNotes` | |
| `productionNotes` | `ProductionNotes` | |
| `editRequest` | `ChangeRequestDetail` from OrdersChanges | if exists |
| `requestedBy` | `RequestedBy` from OrdersChanges | |
| `approvedBy` | `ApprovedBy` from OrdersChanges | |
| `controls[].step` | ControlType label | see mapping table above |
| `controls[].date` | `ControlDate + " " + ControlTime` | format "Mon D HH:MM"; omit if year=2000 |
| `controls[].employee` | `employee` | |
| `controls[].status` | derived | "done" if date valid; "active" if latest done step; "pending" if no date |
| `shipping.carrier` | from `ShipVia` | "FedEx" or "UPS" |
| `shipping.*` | From FX_/Ups_ shipment tables | only if joined data available |

### Step status rules

1. A step is **"done"** if its `ControlDate.year ≠ 2000` AND date is valid
2. The **latest** completed step before any pending → **"active"** (currently in progress)
3. All future steps → **"pending"**
4. Use **"error"** only if there is an explicit QC fail or limbo related to that step

### When to use `<tracking-card>` vs plain table

- Single tracking lookup → **always use** `<tracking-card>`
- Multiple trackings (list/comparison) → use `<table-data>`
- "Show me the production steps" only → use `<timeline>` embedded in text, or include in tracking-card controls array

---

## CSR — CalifOn / Goldenstate Carrier Lookup (CSR Training Manual 2017)

### Background

- **California On** (CalifOn) and **Goldenstate** are regional California-based shipping carriers used for local deliveries within Southern California.
- These carriers are used for orders shipping to dealers in the LA/SoCal region when standard FedEx Ground is not the preferred method.
- They appear in `Orders.ShipVia` as values like `CALIFON`, `GOLDST`, or similar short codes.

### How to Look Up a CalifOn / Goldenstate Shipment

1. In MainShell, pull up the order/tracking number.
2. Check `ShipVia` field — if it shows `CALIFON` or `GOLDST`, the kit was shipped via one of these regional carriers.
3. For tracking status, contact the carrier directly — these carriers do **not** integrate with FedEx API or the automated tracking system.
4. The CSR must look up the **bill of lading** or **manifest number** from the packing list, then call the carrier's dispatch line.
5. Typical CalifOn phone: check the `CarrierContacts` internal reference sheet (maintained by shipping department).

### Key Rules

- Regional carriers only used for CA-to-CA shipments (dealer is in California).
- If the dealer is outside CA, FedEx or UPS is always used.
- `Orders.ShipVia` is set by the shipping clerk at the time of packing — CSR cannot override it after shipment.
- If a customer reports non-delivery on a CalifOn/Goldenstate shipment, escalate to the CA shipping manager immediately (do not attempt to resolve via FedEx tools).

### DB Lookup

```sql
SELECT o.OrderNumber, o.ShipVia, o.DateShipped, o.TrackingNumber
FROM Orders o
WHERE o.ShipVia IN ('CALIFON', 'GOLDST', 'CALI-ON')
  AND o.DateShipped >= DATEADD(day, -30, GETDATE())
ORDER BY o.DateShipped DESC
```
