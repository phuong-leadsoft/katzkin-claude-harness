---
name: katzkin-raw-materials
description: "Domain knowledge for Katzkin raw-material warehouse management (VPO app). Use when questions involve fabric stock, leather inventory, vinyl rolls, barcode scanning, Purchase Orders for raw materials, PPR (Pick/Pack/Receive), barcode checkout/return, inventory adjustments, leather stock cage, warehouse locations (CA/TJ/EN), quản lý kho nguyên vật liệu, kho vải/da, tồn kho NVL, xuất/nhập kho nguyên liệu, PPR, PO nguyên vật liệu, FabricsInventory, MaterialsPoHeader, or MaterialsPoDetail."
metadata:
  version: "1.0.0"
  languages: "csharp, sql, vb.net"
---

# Katzkin Warehouse / Inventory Management — Domain Knowledge

## Overview

Katzkin manages raw materials (leather hides, vinyl rolls, foam, piping) used on the factory floor to make custom automotive interiors. The core application is **VPO** (Vendor Purchase Order) — a C# WinForms desktop app (`source/VPO/Katzkin.VPO/`).

**Three main concerns:**
1. **Purchase Orders** — buying raw materials from vendors
2. **Fabric Inventory** — barcode-level stock tracking (receive → store → check-out → return)
3. **PPR (Pick/Pack/Receive)** — moving inventory between warehouse locations

---

## Warehouse Locations

| App Config | DB Value | Site |
|-----------|----------|------|
| `CA` | `""` (empty string) | Los Angeles, CA — main factory |
| `TJ` | `"TJ"` | Tijuana, Mexico |
| `EN` | `"EN"` | Ensenada, Mexico |
| — | `"X1"`, `"X2"`, `"X3"` | Special/secondary locations |

> **CRITICAL:** CA location is stored as **empty string** (`""`) in the DB, not `"CA"`. All queries must use `Location = ''` for CA items, not `Location = 'CA'`.

PPR Code prefixes used to identify the transfer route:
- `K` / `PPRCode.K` = CA (Katzkin main)
- `T` / `PPRCode.T` = TJ (PPRLocation: `"TJ"`)
- `E` / `PPRCode.E` = EN (PPRLocation: `"EN"`)

---

## 1. Purchase Orders (Raw Material PO)

### Tables

| Table | Description |
|-------|-------------|
| `MaterialsPoHeader` | One row per PO. PK: `IdPo`. Has `PoNumber`, `IdVendor`, `DateIssued`, `DateExpect`, `DateRcvd`, `Status`, `Reference`, `Comments`. |
| `MaterialsPoDetail` | Line items per PO. FK: `IdPo`. Has `PoLine`, `IdFabric`, `QtyOrdered`, `QtyReceived`, `Balance`, `PriceOrdered`, `DutyOrdered`, `Statusd`, `LotNumber`, `RepackCompleted`. |
| `MaterialsPoDetailHistory` | Audit trail for qty received changes. Columns: `IdMaterialsPoDetail`, `OldQtyReceived`, `NewQtyReceived`, `ChangeQtyReceived`, `ActionType`, `CreateDate`, `CreateBy`. |
| `MaterialsReceiptHistory` | Individual barcodes created during receiving. Columns: `IdMaterialsPoDetail`, `QtyReceived`, `InventoryToCreateQty`, `Location`, `ReceiveDate`, `Barcode`. |

### PO Status Values
- **OPEN** — created, items not yet fully received
- **CLOSED** — all line items received (row turns white in VPO)
- **VOID** — cancelled (shown red in grid)

### PO Workflow
```
Office creates PO (VPO → frmPurchases)
    │
    ▼
Vendor ships materials
    │
    ▼
Receiving clerk scans / enters qty for each line item
    → QtyReceived updated on MaterialsPoDetail
    → MaterialsPoDetailHistory records the change
    → FabricsInventory barcodes created (one barcode per roll/hide/box)
    → MaterialsReceiptHistory records each barcode
    │
    ▼
All lines fully received → PO Status = CLOSED
```

### Key Query — PO Header List
```sql
WITH PoHeaderData AS (
    SELECT p.IdPo, p.PoNumber, v.Code AS VendorCode, v.Name AS VendorName,
           p.DateIssued, p.DateExpect, p.DateRcvd, p.Status, p.Reference,
           t.Description AS Terms, p.LastUpdate,
           ROW_NUMBER() OVER (PARTITION BY p.IdPo ORDER BY mpd.IdItem) AS RowNo
    FROM MaterialsPoHeader p
    LEFT JOIN MaterialsPoDetail mpd ON p.IdPo = mpd.IdPo
    LEFT JOIN Vendors v ON v.IdVendor = p.Idvendor
    LEFT JOIN Terms t ON t.IdTerm = p.IdTerm
    WHERE p.Deleted = 0
)
SELECT * FROM PoHeaderData WHERE RowNo = 1
ORDER BY PoNumber, VendorCode
```

### Material Received (New) Report

This is the newer raw-material receipt audit used from **VPO > Purchases > Reports**. It is not just a PO summary; it is the business audit trail for what was physically received, when it was received, and how later barcode deletions or receipt edits changed the net quantity.

Key business rules:
- The report is **date-driven** because Finance and Warehouse reconcile receipts by period.
- The report is meant to be a **fixed audit list**, so sort/combo drill-down choices are hidden or not used on this path.
- **Category** comes from the fabric master (`Fabrics -> FabricCategories`), not from user input.
- **CA receipts display as MTB** in this report because that is the historical warehouse label users expect.
- **Voided POs can still appear** if material was actually received before the PO was cancelled.
- **Deleted barcodes are backed out** of the receipt total so a hard-deleted barcode does not keep inflating the net received quantity.
- **Quantity edits stay visible in the audit trail** so the report reflects the current audited truth instead of the original scan total.

Common uses:
- Compare what was purchased vs. what was received
- Review receipt activity by material family
- Reconcile inventory variances after barcode corrections or PO edits
- Support controller/audit reviews across CA, TJ, and EN in one consolidated view

---

## 2. Fabric Inventory (FabricsInventory)

Each barcode = one physical item in stock (a hide, roll, box, or bundle of raw material).

### Primary Table: `FabricsInventory`

| Column | Type | Description |
|--------|------|-------------|
| `IdFabricInventory` | int | PK |
| `IdFabric` | int | FK → `Fabrics.IdFabric` |
| `Barcode` | varchar(20) | **Unique barcode** for this physical item |
| `Quantity` | money | Quantity in appropriate unit (sq ft for vinyl, hide count for leather) |
| `Q` | varchar(1) | **Quality code** — see table below |
| `Destiny` | int | **0 = in stock**, non-zero = checked out to production |
| `Location` | varchar(2) | `""` = CA, `"TJ"` = Tijuana, `"EN"` = Ensenada |
| `Reference` | varchar(15) | Hide count for leather; blank for other materials |
| `ReceiveDate` | datetime | Date received into warehouse |
| `ReceiveTime` | char(10) | Time component (HH:mm:ss format) |
| `RcvName` | varchar(10) | Who received it |
| `Lot` | varchar(50) | Lot number |
| `InStock` | bit | True = currently in stock |
| `Printed` | bit | Barcode label printed flag |
| `Invoice` | numeric | Linked invoice/order number |
| `CreditMemo` | numeric | Linked credit memo number |
| `LastPPR` | varchar(6) | Last PPR code used for this barcode |
| `LastPackDT` | datetime | Last packed (sent) timestamp |
| `LastRCVDT` | datetime | Last received timestamp |
| `outRef` | varchar(10) | Reference when checked out |
| `Tracking` | numeric | Linked production tracking number |
| `OrderNum` | bigint | Linked sales order number |
| `Description` | varchar(40) | Item description snapshot |
| `Vendor` | varchar(6) | Vendor code |
| `Color` | varchar(20) | Color (for vinyl) |
| `Idcolor` | int | Color FK |
| `IdUnitMeasure` | int | FK → UnitMeasures |
| `Category` | varchar(20) | Category code |
| `Deleted` | bit | Soft-delete flag |

### Q (Quality) Code Values

| Q Value | Meaning | Notes |
|---------|---------|-------|
| `1` | Box (vinyl) | Container unit |
| `2` | Bundle | Bundled unit |
| `3` | — | — |
| `7` | Box (alternate) | Secondary box type |
| `8` | Bundle (alternate) | Secondary bundle type |
| `A` | Grade A leather | Highest quality |
| `B` | Grade B leather | |
| `C` | Grade C leather | |
| `D` | Grade D leather | |
| `E` | Grade E leather | |
| `F` | Grade F leather | Lowest usable grade |
| `X` | Deleted | Soft-deleted barcode — excluded from queries |

**Active inventory filter:** `Q IN ('1','2','3','A','B','C','D','E','F','7','8') AND Destiny = 0 AND Deleted = 0`

### Related Tables

| Table | Description |
|-------|-------------|
| `Fabrics` | Fabric catalog. PK: `IdFabric`. Key cols: `Code` (fabric style code), `Description`, `IdCategory`. |
| `FabricCategories` | Categories (leather, vinyl, etc.). Columns: `IdCategory`, `Code`, `Description`. |
| `FabricsInventoryAdj` | Adjusted barcodes (full copy of FabricsInventory schema, used for adjustments from split/merge). |
| `FabricsInventoryControls` | Control events per barcode (IdControlType 3 = OUTDATE for checkout). |
| `FabricsInventoryAudit` | Audit trail for deleted barcodes (`DeletedBy`, `DeletedDateTime`). |

### Legacy View: `RCV`
A SQL view that wraps `FabricsInventory` with FoxPro-compatible column names. Consumed by legacy FoxPro apps. Active items query: `WHERE OUTNUM = 0` (maps to `Destiny = 0`).

### Key Queries

**Active inventory for a fabric type:**
```sql
SELECT f.Code, fi.Q, fi.Barcode, fi.Quantity, fi.Reference AS Hides,
       fi.Lot, fi.Location, fi.Destiny, fi.LastPPR, fi.LastRCVDT
FROM FabricsInventory fi
JOIN Fabrics f ON f.IdFabric = fi.IdFabric
WHERE fi.IdFabric = @IdFabric
  AND fi.Q IN ('1','2','3','A','B','C','D','E','F','7','8')
  AND fi.Destiny = 0
  AND fi.Deleted = 0
```

**Inventory with last PPR pack location:**
```sql
WITH RankedBarcodes AS (
    SELECT Barcode, PackLocation,
           ROW_NUMBER() OVER (PARTITION BY Barcode ORDER BY IdPickPackReceiveBarcode DESC) AS rn
    FROM PickPackReceiveBarcodes
    WHERE Barcode IN (SELECT Barcode FROM FabricsInventory WHERE IdFabric = @IdFabric AND Deleted = 0)
)
SELECT fi.Barcode, fi.Quantity, fi.Location, ISNULL(pb.PackLocation, '') AS PackLocation
FROM FabricsInventory fi
LEFT JOIN RankedBarcodes pb ON pb.Barcode = fi.Barcode AND pb.rn = 1
WHERE fi.IdFabric = @IdFabric AND fi.Deleted = 0 AND fi.Destiny = 0
```

---

## 3. PPR — Pick/Pack/Receive (Inter-location Transfer)

PPR moves inventory **between warehouse locations** (e.g., CA → TJ, TJ → CA).

### Tables

| Table | Description |
|-------|-------------|
| `PickPackReceive` | PPR header. PK: `IdPickPackReceive`. Key cols: `Code` (PPR#), `IdPickPackReceiveStatus`, `PickDate`, `PackDate`, `ReceiveDate`, `Commentes`, `CreateWho`. |
| `PickPackReceiveDetails` | Line items per fabric type in the PPR. Cols: `IdPickPackReceive`, `IdFabric`, `PickQty`, `PackQty`, `ReceiveQty`, `TolBelowPc`, `TolAbovePc`. |
| `PickPackReceiveBarcodes` | Individual barcodes scanned. Cols: `IdPickPackReceiveDetail`, `Barcode`, `Qty`, `PackDate`, `PackLocation`, `ReceiveDate`, `ReceiveLocation`. |

### PPR Status Lifecycle

```
OPEN → LOADING → IN TRANSIT → UNLOADING → CLOSED
                                         ↘ RCVD SHORT (partial receive)
       ↘ CANCELED (at any point)
```

| Status | Meaning |
|--------|---------|
| `OPEN (1)` | Created, not yet being loaded |
| `CANCELED (2)` | Cancelled |
| `LOADING (3)` | Source warehouse is packing barcodes |
| `IN TRANSIT (4)` | Truck en route to destination |
| `UNLOADING (5)` | Destination warehouse receiving |
| `CLOSED (6)` | All barcodes received and confirmed |
| `RCVD SHORT (7)` | Received but with missing barcodes |

### RF Scanner — PPR Operations

The RF scanner terminal (physical handheld device connected via serial port) runs state machines in VPO. PPR scanner menu:

```
1. Pack     — scan barcodes at source; links barcode → PPR detail
2. UnPack   — undo a pack scan
3. Receive  — scan barcodes at destination after truck arrives
4. Close    — mark PPR as closed
```

**Pack flow:**
1. Enter PPR number
2. Enter transfer location (destination)
3. Scan barcodes one by one → calls `PickPackReceiveBarcodes_A_VPOSQL` stored procedure

**Receive flow:**
1. Enter PPR number
2. Scan each barcode → records `ReceiveDate` and `ReceiveLocation` in `PickPackReceiveBarcodes`
3. Updates `FabricsInventory.LastRCVDT` and `LastPPR`

**Close rules:** Cannot close PPR if any detail line has missing/unscanned barcodes (`CountMissingBarcode() > 0`).

### Key View: `PPRD`
```sql
SELECT p.idPickPackReceiveDetails,
       h.Code AS PPR,
       f.Code AS STYLE,
       p.PickQty AS PIKQTY, p.PackQty AS PAKQTY, p.ReceiveQty AS RCVQTY,
       f.Description AS DESCRIPTIO,
       p.TolBelowPc, p.TolAbovePc,
       p.idPickPackReceive, p.idFabric
FROM PickPackReceiveDetails p
JOIN PickPackReceive h ON h.IdPickPackReceive = p.IdPickPackReceive
LEFT JOIN Fabrics f ON f.IdFabric = p.IdFabric
```

### Stored Procedure: `PickPackReceiveBarcodes_A_VPOSQL`
```sql
EXEC PickPackReceiveBarcodes_A_VPOSQL
    @ppr      = 'K00123',    -- PPR code
    @style    = 'KL1023',    -- fabric style code
    @barcode  = '20240501A', -- barcode
    @Qty      = 12.5,
    @PackDate   = NULL,
    @ReceiveDate = NULL
```
Inserts into `PickPackReceiveBarcodes` only if this barcode is not already in the PPR. Otherwise does nothing.

---

## 4. RF Scanner Operations (VPO App)

The RF scanner terminal connects via serial port. VPO hosts multiple state machines:

| Scanner Menu | Class | Purpose |
|---|---|---|
| PPR | `StateMachinePPR` | Pack/UnPack/Receive/Close a PPR |
| Delivery | `StateMachineDelivery` | Receive items from Customer / Production / Miscellaneous delivery |
| Adjustment | `StateMachineAdjustment` | Adjust quantity of an existing barcode (uses `FabricsInventoryAdj`) |
| Check Inventory | `StateMachineCheckInventory` | Physical count — scan barcodes by category, submit vs system data |
| Return | `StateMachineReturn` | Return a checked-out barcode back to stock |
| QC | `StateMachineQC` | Quality control scanning |
| Report | `StateMachineReport` | Generate inventory reports directly from scanner |

### Checkout / Return (Destiny field)
- **Checkout** — `Destiny` changes from `0` → non-zero; `FabricsInventoryControls` records `IdControlType = 3` (OUTDATE)
- **Return** — `StateMachineReturn.CheckBarcode()` validates then calls `UpdateForReturn()`, creates a new barcode entry with `Destiny = 0`, old barcode kept with original destiny

**Return validation rules:**
- Barcode must exist (not null)
- Must be checked out (`Destiny != 0`)
- Must not be `Q = 'X'` (deleted)
- Must not be `Q = '1'` or `'7'` (Box) — cannot return a box directly
- Must not be `Q = '2'` or `'8'` (Bundle) — cannot return a bundle directly
- Must not already be returned

---

## 5. Inventory Adjustment

### `FabricsInventoryAdj` Table
A parallel table to `FabricsInventory` with the same schema. Used to record barcode splits and quantity adjustments. Repositories:
- `FabricsInventoryAdjDapperRepository` — CRUD against `FabricsInventoryAdj`
- `IFabricsInventoryAdjDapperRepository` — interface

### Adjustment Flow (Scanner)
1. Enter Ref# (8-char alphanumeric reference code)
2. Scan barcode to adjust
3. Enter "Adjust By" value (positive to add, negative to deduct)
4. System records in `FabricsInventoryAdj`

### VPO Inventory > Change Qty

When an operator corrects a barcode quantity from **Inventory > Change Qty**, VPO treats it as a correction to an existing receipt, not as a new receiving event.

Business flow:
1. VPO updates `FabricsInventory.Quantity`.
2. It reads the barcode's `Invoice` value.
3. If an invoice/PO link exists, VPO loads the matching PO header and runs the standard purchase-order recalculation so `MaterialsPoDetail.QtyReceived` stays aligned.
4. If no invoice exists, the quantity change still succeeds and PO recalculation is skipped.
5. If the PO recalculation fails after the inventory update, the barcode quantity stays changed and the operator must refresh the PO manually.

This keeps barcode-level stock and PO receiving totals synchronized, but the workflow is intentionally not transactional.

---

## 6. Leather Stock — Special Flow

Leather hides are expensive. Leather has its own sub-process before cutting:

1. Operator goes to **Leather Stock cage** (a secured area in CA)
2. Scans hides against the ticket/tracking number → recorded as checkout (`Destiny` updated)
3. Individual cow skins have natural blemishes → marks placed so cutter avoids blemished areas
4. After cutting, any unused hides are returned → `StateMachineReturn` (scanner)

Leather barcodes use **Q = A to F** (grade A=best, F=lowest usable). Vinyl uses Q = 1,2,3,7,8.

---

## 7. Inventory Reports (VPO)

| Report Class | Purpose |
|---|---|
| `RpInventory1` | Standard inventory report |
| `RpInventory1_CatA` | Category A only |
| `RpInventory1_Cat` | By category |
| `RpInventory1_Single` | Single barcode detail |
| `RpInventory2_05`, `RpInventory2_95` | Threshold-based (5%/95%) |
| `RpInventory3`, `RpInventory3A` | Alternate inventory format |
| `RpInventory4` | Format 4 |
| `RpInventory5` | Format 5 (likely full detail) |
| `RpLeatherDelivery` | Leather delivery tracking |
| `ReportInventoryVariance` | Compares scanned count vs system count |

**Variance Report** (`dbf_varianceinventoryreport`) — used for periodic physical counts. Loads CSV scan data, compares to `FabricsInventory`, produces discrepancy report.

---

## 8. Key Database Views

| View | Backed By | Description |
|------|-----------|-------------|
| `RCV` | `FabricsInventory` | FoxPro-compatible view (legacy column names). `OUTNUM` maps to `Destiny`. |
| `RCVADJ` | `FabricsInventoryAdj` | Adjustment barcodes view |
| `PPRD` | `PickPackReceiveDetails` | PPR detail lines with Fabric info |
| `PPRB` | `PickPackReceiveBarcodes` | PPR barcode scan records |
| `Inventory` | `Productions` | **Finished leather kits** in stock (different from raw material inventory); kits awaiting shipment |

> `Inventory` (capital I) = finished kit stock (from `Productions` table). `FabricsInventory` = raw material. Do not confuse.

---

## 9. Common Gotchas

| Pitfall | Correct Approach |
|---------|-----------------|
| CA location is `""` not `"CA"` | Always use `Location = ''` for CA queries |
| FabricsInventory.ReceiveDate + ReceiveTime are separate | Combine: `DATEADD(day, DATEDIFF(day,0,ReceiveDate), ReceiveTime)` |
| Barcode "Q = X" means deleted | Always add `Q != 'X'` or `Q IN (valid list)` to filter |
| Destiny != 0 means checked out | `Destiny = 0` = in stock. Filter `AND Destiny = 0` for active stock |
| FabricsInventoryAdj is NOT the same as FabricsInventory | Adj table holds adjustment records only; main stock is in FabricsInventory |
| Change Qty updates stock first | If PO recalculation fails, the barcode still stays changed and the PO must be refreshed manually |
| Missing invoice does not block Change Qty | The inventory correction still saves; only the PO refresh is skipped |
| `Inventory` view ≠ raw material stock | `Inventory` is finished kits from `Productions`; raw material is `FabricsInventory` |
| PPR cannot be closed if barcodes missing | Call `CountMissingBarcode(pprCode)` before allowing close |

---

## 10. Application Architecture

```
VPO (Windows Forms, C#)
├── frmMain         — main menu / navigation
├── frmPurchases    — Purchase Order management (MaterialsPoHeader / Detail)
├── frmInventory    — Fabric Inventory browser (FabricsInventory)
├── frmPOPart       — PO line item detail/edit
├── Inventory/UserControls/
│   ├── PprInventoryMain      — PPR list/management UI
│   ├── PprInventoryAddEdit   — PPR create/edit
│   ├── PprDeleteInventoryMain— PPR deletion
│   ├── ReportsInventoryMain  — Inventory report launcher
│   └── ReportInventoryVariance — Variance report UI
├── RFScanner/
│   ├── StateMachinePPR       — PPR scanner workflow
│   ├── StateMachineDelivery  — Delivery scanner workflow
│   ├── StateMachineAdjustment— Adjustment scanner workflow
│   ├── StateMachineCheckInventory — Check inventory scanner
│   ├── StateMachineReturn    — Return scanner workflow
│   ├── StateMachineQC        — QC scanner workflow
│   └── StationManager        — manages connected scanner terminals
└── DataAccess/ (Dapper + ADO.NET)
    ├── PORepository           — MaterialsPoHeader/Detail CRUD
    ├── FabricsInventoryRepository — FabricsInventory queries
    ├── FabricsInventoryDapperRepository — Dapper version
    ├── PickPackReceiveDapperRepository  — PPR header CRUD
    ├── PickPackReceiveDetailsDapperRepository — PPR detail CRUD
    └── PickPackReceiveBarcodesDapperRepository — PPR barcode CRUD
```

---

## Related Skills

| Skill | Connection |
|-------|----------|
| `katzkin-manufacturing` | How raw materials flow from inventory → cutting → sewing on the factory floor |
| `katzkin-tracking` | Production tracking numbers; each tracking may consume inventory barcodes |
| `dk-po` | DK (Malaysia) Purchase Order for pre-assembled kits; separate from raw material PO |
| `katzkin-order` | Orders that drive production demand |

---

## CSR — Raw Material Ordering Codes & Cutoff

*Source: CSR Training Manual 2017*

### Fabric / Material Type Codes

| Code | Material Description |
|------|---------------------|
| `L` | Leather |
| `V` | Vinyl |
| `F` | Foam (pre-cut panels) |
| `P` | Piping |
| `S` | Suede / Alcantara |
| `C` | Cloth / Fabric |

These codes appear in `FabricsInventory.FabricCode` and in material order lines to identify the raw material type being requested.

### Daily Raw Material Order Cutoff

- **Cutoff: 1:30 PM Pacific time** — raw material orders (requisitions from factory floor supervisors to purchasing) must be placed by 1:30 PM to be processed same-day.
- Orders placed after 1:30 PM are deferred to the next business day's morning run.
- This cutoff does **not** apply to emergency PO requests, which go through the purchasing manager directly.

### When a CSR is Asked About Materials

- Raw material stock questions go to the **warehouse supervisor**, not CSR.
- CSR cannot see real-time fabric inventory in MainShell — use VPO or contact warehouse directly.
- If a customer asks why their kit is delayed due to material shortage, CSR should check the production tracking in MainShell and escalate to the production manager for root cause.
