---
name: dk-print-flow
description: 'Describes the flow and logic of the Main Ticket printing system for DK POs in Remote Print Manager (RPM). Use when: understanding the flow from RPM submit → DB → printer, debugging any layer in the pipeline, developing features related to DK receive/print, understanding why MainTicketPrinted is unreliable, or understanding how QueueName/RequestLocation work.'
---

# DK Print Flow — Logic & Architecture

## Overview

When the user clicks **Submit** on the **PO Shipping** tab of Remote Print Manager, the system executes this chain:

```
RPM (WinForms)
  └─► POST /DKReceive.aspx
        └─► DKReceive.ReceiveKits()
              ├─► INSERT Productions  (Location = ML)
              ├─► Commit transaction
              └─► PrintMainTicketAfterOrderCreated()
                    └─► Production.PrintAllMainTicketsForRangeTracking(isML=True)
                          └─► foreach Production:
                                ├─► INSERT KatzkinAutomaticTasks
                                └─► Productions.MainTicketPrinted = True  ← set HERE, before printer confirms

  (Async — PrintManager WinForms app running on printman server)
        └─► Poll KatzkinAutomaticTasks WHERE Processed = 0
              └─► INSERT PrintTasks
                    └─► Sato Printer at ML site
```

---

## Layer 1: RPM Client → API

**File:** `RemotePrintManager/View/MainScreen.vb` → `DoSubmitPOShipping()`

- Reads: `txtPONumber`, `txtJobNumber`, `txtPOLineNumber`, `txtQty`, `txtPackingListNumber`
- POSTs JSON to `DKReceiveUrl` (configured in `RPMData.xml`)
- Payload: `{ PONumber, JOBNumber, PackingListNumber, POLine, QtyReceived }`
- Response: `{ Status, PatternCode, Color }` → displays "Receive Successfully for PO# X, Line Y, Qty Z, for {Pattern + Color}"

---

## Layer 2: Web API — DKReceive.aspx

**File:** `Koloe/KatReceive/DKReceive.aspx.vb`

- Receives request, calls `DKReceive.ReceiveKits()`
- Query param `?printMT=1` (default) — printing can be disabled with `printMT=0`

---

## Layer 3: Business Logic — DKReceive.ReceiveKits()

**File:** `MainShell/KatzkinBOs/DKReceive.vb`

### Validation
1. `PONumber` must be numeric
2. `POLine` must be numeric
3. `JOBNumber` must not be empty
4. `QtyReceived > 0`
5. Not a Sonoma PO (checks `OrderDetails WHERE Tracking = PONumber AND IdLocation = 20`)
6. PO must exist and not be `CLOSED`
7. PO Line must exist and have an `IdItem`
8. `QtyOrdered >= previously_received + QtyReceived_this_time` (checked via `PODetailImport`)

### If valid:
1. `INSERT PODetailImport` — records this receive event
2. `Order.AutomaticallyCreateStockOrderFromAPI()` — creates Productions records with `Location = ML`
3. `sqlSrv.EndTransaccion()` — **commits DB**
4. `PrintMainTicketAfterOrderCreated(retValue)` — retValue is `"fromTracking@toTracking"`

---

## Layer 4: Create Print Jobs — PrintTicket()

**File:** `MainShell/KatzkinBOs/Production.vb` → `PrintAllMainTicketsForRangeTracking()` → `PrintTicket()`

```vb
' For each Production in tracking range:
INSERT KatzkinAutomaticTasks (
    TaskType       = "PrintManager",
    DocumentNumber = tracking,
    Type           = "1",           -- Main ticket
    Comments       = "ML",          -- Site identifier
    SystemName     = "PRINTMANAGER-M.ML",
    Processed      = False
)

Productions.MainTicketPrinted = True   ← ⚠️ set BEFORE printer confirms
Productions.Save()
```

**⚠️ Design issue:** `MainTicketPrinted = True` and `QtyMainTicketPrinted` in `PoDetail` are updated **when the task is created**, not when the printer actually prints. Do not use these fields to confirm actual printing.

---

## Layer 5: PrintManager → PrintTasks

**A WinForms app running on the server**, polls `KatzkinAutomaticTasks WHERE Processed = 0`:

1. Reads record, sets `Processed = 1`
2. `INSERT PrintTasks`:
   - `QueueName = "ml.maindesk"` — because `Comments = "ML"`
   - `RequestLocation = "ML"`
   - `PrinterName = "maindesk"`
   - `Type = "1"`
   - `Status = "Pending"`

---

## Layer 6: PrintTasks → Sato Printer

**Print Agent at ML site** polls queue `ml.maindesk`:
- Receives task → sends to Sato printer
- Updates `Status`:
  - `SendingToPrinter` → sending in progress
  - `WaitOnPrinter` → sent, waiting for confirmation
  - `Success` → printer confirmed print complete
  - `Error` → an error occurred

**`Status` is the ONLY reliable field to confirm whether a ticket was actually printed.**

---

## Key Tables

| Table | Role in flow |
|-------|--------------|
| `PoHeader` | PO master — `PoNumber`, `Status` (ISSUED/CLOSED) |
| `PoDetail` | Line items — `QtyOrdered`, `QtyMainTicketPrinted` ⚠️ unreliable |
| `PODetailImport` | History of each receive event — used to check over-receive |
| `Productions` | One row per kit — `Tracking`, `MainTicketPrinted` ⚠️ unreliable, `PO`, `IdLocation` |
| `KatzkinAutomaticTasks` | Intermediate queue — `Processed=0` waiting for PrintManager to process |
| `PrintTasks` | Actual print task — `Status` is the reliable field |

## Key Columns — PrintTasks

| Column | Meaning |
|--------|---------|
| `RequestLocation` | Print site: `ML` = Knoxville site, `NULL`/empty = CA |
| `QueueName` | Specific queue: `ml.maindesk` (ML site), `maindesk` (CA) |
| `Type` | `"1"` = Main ticket, `"FU"` = FedEx/UPS label |
| `Status` | `Success` = printed \| `SendingToPrinter`/`WaitOnPrinter` = not yet \| `Error` = failed |
