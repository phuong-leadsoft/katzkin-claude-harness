---
name: dk-po
description: Domain knowledge for the Katzkin DK Purchase Order system. DK is a Katzkin-acquired subsidiary based in Malaysia. Covers full lifecycle: PO creation and sending to DK API, packing slip receipt callbacks, inventory processing via .idk files (DK1-DK5), manual warehouse receipt, freight cost calculation, and all related database tables. Use when debugging DK PO issues, investigating kit quantity mismatches, tracing API callback flows, or developing features that touch DK PO data.
version: 1.0.0
languages: csharp, vb.net, sql
---

# DK PO System

Complete domain reference for the DK Purchase Order lifecycle in the Katzkin codebase.

## Katzkin vs DK vs DKZ — Background

Katzkin acquired DK's US business in **2004**. Three product lines now co-exist:

| | Katzkin | DK | DKZ |
|--|---------|----|----|
| **Made-to-order?** | Yes, typically | No — produced in volume | No — produced in volume |
| **Finished Inventory?** | Usually no | Yes | Yes |
| **Pricing** | Premium | Lower | Lower (same as DK) |
| **Manufactured in** | USA or Tijuana Mexico (TJ) | Malaysia (DK Schweizer) | Mexico |
| **Part# format** | 3rd digit = **letter** (L#L new, LLL old) | 3rd digit = **number** (L##) | DK format + **"Z" at end** |
| **DB flag** | `IsDKStyle = 0` | `IsDKStyle = 1` | `IsDKStyle = 1`, `Dkz` suffix |

- **DKZ ≠ DK Malaysia** — DKZ is Mexico-manufactured, DK is Malaysia-manufactured.
- **DKZ ≠ Zkintech** — Zkintech is a stitching technology brand, not a manufacturing location.
- Katzkin and DK use separate color lines (from their competitive years pre-2004). The system links Katzkin↔DK colors automatically. Colors introduced after 2004 share the same names.

## System Overview

DK is a Katzkin-acquired subsidiary based in Malaysia. The system spans:
- **`src/AzureActiveDirectoryService/Clients/DKClient.cs`** — API integration layer (outbound send + inbound callbacks)
- **`MainShell/KatzkinBOs/DKReceive.vb`** — Business logic (packing slip processing, confirmation, reprint)
- **`Koloe/KatReceive/DKReceive.aspx.vb`** — HTTP endpoint for warehouse manual receipt
- **`Mnfg/DK.Net/DKNet.cs`** — Windows service processing `.idk` files from DK warehouse
- **`src/MngrForm/DKFreightCost/`** — Freight cost calculation UI

**PO Types:**
- **Standard** — regular DK orders (`IsSonoma = 0`)
- **Customized** (Sonoma) — Sonoma market orders; have extra confirmation workflow, tracking-based receipt, `IsSonoma = 1`, and usually ship via `DK Air` as direct-ship work

---

## Phase 1: Send PO to DK

**Entry:** `DKClient.SendDKPO(idPOHeader)`

1. `POHeaderForDKAsync(idPO)` → IdPo, PoNumber, ShipTo, ShipDate, ShipVia, Type (Standard/Customized), LineArtFilePath, Remark
2. Per header: load LineArt file → Base64 into `header.LineArt`
3. `PODetailForDKAsync(idPO)` → style/color/qty/price/tek per line
4. Customized POs: set `POLines.First().Remark` from Remark (normalize `\r\n` → `\n`)
5. POST `DKSendPO` JSON to `api/services/DAXServices/KTZ/POIntegration` via AzureADService
6. Log to `DKIntegrationLogs` (ActionType = `SendDKPOs`)
7. On Status = `Received`/`Warning`: `UpdatePOReceived()` → sets `POHeader.ReceivedByDK = 1`

**DK Response Statuses** — `src/Katzkin.Interface/DKConstants.cs`:
- `Received` — PO submitted successfully
- `Warning` — Submitted, some line prices differ from DK's
- `Error` — Submission failed

---

## Phase 2: DK PO Confirmation Callback

**Entry:** DK calls `api/PoConfirm` → `DKClient.POConfirm(DKPOConfirm)`

**DKPOConfirm:** PONumber, ConfirmStatus, ErrorMessage

**Valid ConfirmStatus values** (`DKConfirmStatusConstants`):
- `Accepted` — PO successfully created by DK
- `UpdateRequired` — needs update (DK provides ErrorMessage)
- `Rejected` — rejected (DK provides ErrorMessage)

Calls `DKReceive.UpdatePOConfirmation()` → stores on POHeader. **Sonoma POs only.**

---

## Phase 3: Packing Slip Callback

**Entry:** DK calls `api/PackingSlip` → `DKClient.PackingSlip(DKPackingSlip)`

**DKPackingSlip:** PackingSlipNo, PackingSlipDate, SailingOnOrAbout, ETA, OurReference, DestinationAgentDetails, Vessel1, Vessel2, Lines[]

**Lines:** PONumber, JONumber, LineNumber, Quantity, PatternCode, Color, Color2, Color3

Per line: calls `DKReceive.UpdatePOStatusFromPackingSlip(...)` → logs to `DKIntegrationLogs`.

### UpdatePOStatusFromPackingSlip (DKReceive.vb)

**Validations:** PO exists and not CLOSED, JONumber not already in PoDetailPackingSlips (dedup), PoLine exists, Qty > 0

**On success:**
1. Status: totalShipped < QtyOrdered → `PARTIAL SHIPPED`, else → `SHIPPED`
2. Update `PoDetail.Status` and `PoDetail.Eta` (latest for partial, MAX for shipped)
3. INSERT into `PoDetailPackingSlips` — one row per JONumber: PackingSlipNo, IdPo, PoLine, JONumber, Quantity=qtyReceived, Eta, PackingSlipDate, SailingOnOrAbout, OurReference, DestinationAgentDetails, Vessel1, Vessel2, CreatedTime
4. Sonoma: also update `Productions.ShippingTracking`, ShipDate, ShipTime

---

## Phase 4: DK.Net Windows Service

**File:** `Mnfg/DK.Net/DKNet.cs` — scans DKFolder for `.idk` files on timer, processes in parallel, archives.

### File Types

| Type | Enum | Determined By | Processor |
|------|------|--------------|-----------|
| DK1 | InventoryUpload | BIN field in first line | report only |
| DK2 | InventoryAcknowledge | UploadNum field | `ProcessInventoryAcknowledge()` |
| DK3 | Shipping | PACK LIST line type | `ProcessShipping()` + `UpdateShippingInfo()` |
| DK4 | LostFound | LostAFound field | `ProcessLostFound()` |
| DK5 | FinalInventory | Final field | `ProcessFinalInventory()` |

Line types in `.idk` files: `BIN`, `REPORT`, `LOST&FOUND`, `FINAL`, `SHIPPER`, `PACK LIST`, `STOCK ITEM`

### Key Processors

**DK2 — ProcessInventoryAcknowledge:**
- Updates `Productions`: Location, Bin, InventoryDateIn, Outtrack
- Malaysia POs: `UpdatePOQtyReceived()` → increments `PoDetail.QtyReceived`; when complete sets Status=`RECEIVED`; `CheckReceivedAllLinesPos()` → if all lines done, closes `POHeader.Status = CLOSED`

**DK3 — ProcessShipping/UpdateShippingInfo:**
- Sets `Productions.ShipDate`, `Productions.Outtrack` per STOCK ITEM
- Special customers (12294, 12361, 15503/Ford): generates EDI files

**DK4 — ProcessLostFound:** Creates `DKLaf` records for lost items

**DK5 — ProcessFinalInventory:** Resolves DKLaf records, updates Production records for found items

Each file type triggers `KatzkinAutomaticTasks` entry → PrintManager prints corresponding report.

---

## Phase 5: Manual Receipt — KatReceive

**Endpoint:** `Koloe/KatReceive/DKReceive.aspx.vb`

### ReceiveKits(poNumber, jobNumber, packListNumber, poLine, qtyReceived, style, color)
- **Blocks Sonoma POs** (must use packing slip path)
- Validates PO not CLOSED, style/color match, cumulative qty ≤ QtyOrdered
- Inserts `PODetailImport` → `Order.AutomaticallyCreateStockOrderFromAPI()` → prints label

### RePrint(fromTracking, toTracking, joNumber)
- Validates trackings in DK (Malaysia/ML) location and not yet received
- Updates `Productions.ProductionNotes`, creates `KatzkinAutomaticTasks` print entries

---

## Phase 6: Freight Cost Calculation

**Files:** `src/MngrForm/DKFreightCost/EnterDKShippingCost.cs`, `DKFreightCost.cs`

**3-step wizard:**
1. Enter PackingSlipNo → SP `Podetail_TX_PackingSlips` → `totalKits = SUM(PackingSlipQuantity)` from PoDetailPackingSlips
2. Enter total shipping cost → `perUnitShippingCost = Round(totalShippingCost / totalKits, 2)`
3. Confirm → upsert `DKFreightCostLogs`, update `DKProductionFreightCosts` per kit

**Root cause of kit qty mismatch:** `totalKits` = SUM of `Quantity` in `PoDetailPackingSlips` for that PackingSlipNo. If total is wrong, missing rows or wrong Quantity values in that table.

---

## Key Database Tables

| Table | Purpose |
|-------|---------|
| `POHeader` | PO master — Status, ReceivedByDK, ConfirmStatus, ErrorMessage |
| `PoDetail` | PO lines — Status, QtyOrdered, QtyReceived, Eta |
| `PoDetailPackingSlips` | Packing slip data — one row per JO per slip (Quantity is INT, Eta is char(10)) |
| `Productions` | Individual kit records — Location, Bin, ShipDate, Outtrack, IsSonoma |
| `DKInd` | DK inventory items (from DK2) |
| `DKLaf` | Lost-and-found items (DK4 creates, DK5 resolves) |
| `DKFreightCostLogs` | Freight cost per packing slip |
| `DKProductionFreightCosts` | Per-kit freight cost |
| `DKIntegrationLogs` | API audit log — ActionType, Endpoint, PostData, Result |
| `KatzkinAutomaticTasks` | PrintManager job queue |
| `PODetailImport` | Manual receipt staging |

---

## API Endpoints

**Katzkin → DK:**
- `api/services/DAXServices/KTZ/POIntegration` — send PO

**DK → Katzkin:**
- `api/PackingSlip` — DK sends packing slip
- `api/PoConfirm` — DK sends PO confirmation

---

## Full Lifecycle

```
PO created (POHeader + PoDetail)
  → SendDKPO() → DK API → ReceivedByDK=1
  → DK confirms via api/PoConfirm → POHeader.ConfirmStatus (Sonoma only)
  → DK manufactures → drops .idk files
  → DK.Net DK2: Productions updated, QtyReceived incremented
  → DK ships → api/PackingSlip callback
    → PoDetailPackingSlips row per JO, PoDetail.Status updated
  → DK.Net DK3: Productions.ShipDate/Outtrack set
  → Warehouse: ReceiveKits() → PODetailImport → stock order → label
  → Manager: Freight Cost wizard
    → totalKits = SUM(PoDetailPackingSlips.Quantity)
    → PerUnitCost = TotalCost / totalKits → DKFreightCostLogs
```

---

## Debugging Queries

```sql
-- Check packing slip totals (freight cost mismatch)
SELECT PackingSlipNo, JONumber, PoLine, Quantity, Eta, CreatedTime
FROM PoDetailPackingSlips
WHERE REPLACE(PackingSlipNo,' ','') = 'DKLS3184/25'
ORDER BY CreatedTime

SELECT SUM(Quantity) AS TotalQty, COUNT(*) AS Rows
FROM PoDetailPackingSlips
WHERE REPLACE(PackingSlipNo,' ','') = 'DKLS3184/25'

-- Check PO status
SELECT ph.PoNumber, ph.Status, ph.ReceivedByDK, ph.ConfirmStatus,
       pd.PoLine, pd.Status, pd.QtyOrdered, pd.QtyReceived
FROM POHeader ph
JOIN PoDetail pd ON ph.IdPo = pd.IdPo
WHERE ph.PoNumber = 6474

-- API audit log
SELECT TOP 20 ActionType, Endpoint, SubmitStatus, CreatedTime, CreatedUser
FROM DKIntegrationLogs
ORDER BY CreatedTime DESC

-- Manual insert into PoDetailPackingSlips (fix missing data)
-- Quantity=INT, Eta=char(10) YYYY-MM-DD, IdPo=integer from POHeader
INSERT INTO PoDetailPackingSlips
  (PackingSlipNo, IdPo, PoLine, JONumber, Quantity, Eta,
   PackingSlipDate, SailingOnOrAbout, OurReference,
   DestinationAgentDetails, Vessel1, Vessel2, CreatedTime)
VALUES
  ('DKLS 3184/25', <IdPo>, '<PoLine>', '<JONumber>', <Qty>, '<YYYY-MM-DD>',
   '<YYYY-MM-DD>', '<YYYY-MM-DD>', '<OurRef>',
   '<DestAgent>', '<Vessel1>', '<Vessel2>', GETDATE())
```

---

## Unresolved

- `IDKItemSOPRepository` — SOP inventory integration not fully explored
- `InventoryAgent/` in Mnfg/ — relationship to DK.Net unclear
- EDI file generation (DK3) for customers 12294, 12361, 15503/Ford — customer-specific logic not documented

---

## DK Background & History (CSR Training Manual 2017)

### Acquisition

- **DK** stands for **Design Kitchens** (later rebranded internally) — a Malaysia-based manufacturer acquired by Katzkin in **2004**.
- DK specializes in pre-assembled automotive seat kits using Katzkin-approved leathers and cut patterns, manufactured offshore to reduce lead time and cost on high-volume dealer styles.

### Katzkin ↔ DK Color Linking

- Katzkin uses its own internal color/material codes (e.g., `BLK`, `MED-BRN`, `SAND`).
- DK uses separate DK color codes.
- A **mapping table** links Katzkin color codes to DK color codes so that when a DK-style order is placed, the correct DK material code is sent in the PO.
- Table: `DkColorMap` (or similar — exact name may vary; check `DKClient.cs` for the join).
- If a Katzkin color has no DK mapping, the order cannot be placed as a DK style and must be flagged for CSR review.

### DKZ / Zkintech Relationship

- **DKZ** = the extended DK product line sold through **Zkintech**, a Katzkin-affiliated brand.
- Zkintech orders follow the same DK PO flow but use a different customer segment and style prefix.
- DKZ styles have `IsDKStyle = 1` in the `Items` table, same flag as regular DK styles.
- In the CSR UI, DKZ orders are identified by the style code prefix (e.g., `DKZ-` or per a lookup table).
- Lead time for DKZ is the same as DK: typically 3–4 weeks from PO issuance to receipt.

### CSR: When a DK Order Is Placed

1. CSR enters the order in MainShell; system detects `IsDKStyle = 1`.
2. System auto-generates a DK PO and sends via API to DK Malaysia within the nightly batch.
3. CSR communicates lead time to dealer: standard 3–4 weeks.
4. When DK ships, a packing slip callback arrives — CSR can see the tracking in `dbo.PoDetailPackingSlips`.
5. If DK ships partial, the balance remains open — CSR checks `DkSopInventory` for backorder status.
