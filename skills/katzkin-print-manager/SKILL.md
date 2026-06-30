---
name: katzkin-print-manager
description: >
  Domain knowledge for Katzkin's PrintManager + RemotePrintManager (PrintAgent) print system.
  Use when asking about printing production tickets, packing lists, shipping labels, Sato labels,
  Mopar labels, KatzkinAutomaticTasks table, print queue, stuck print jobs, PrintSettings config,
  KLocalPrinter, queue-to-printer mapping, print agent not printing, in vé sản xuất, in danh sách đóng gói,
  hàng hóa không in được, print queue bị kẹt, máy in không in, print job bị stuck.
triggers:
  - "printmanager"
  - "print manager"
  - "remote print manager"
  - "print agent"
  - "klocal printer"
  - "production ticket"
  - "main ticket"
  - "packing list"
  - "sato"
  - "mopar label"
  - "KatzkinAutomaticTasks"
  - "stuck job"
  - "print queue"
  - "in vé"
  - "in packing list"
  - "in ticket"
  - "máy in"
  - "print không được"
  - "PrinterToQueueMapping"
  - "QueueToPrinterMapping"
  - "PrintSettings"
---

# Katzkin Print System — PrintManager + RemotePrintManager (PrintAgent)

## Architecture Overview

Katzkin's production floor uses a **two-component distributed print system**:

```
MainShell / KFileProcessor / BatchJob
    │
    │  INSERT job into dbo.KatzkinAutomaticTasks
    │  (TaskType='PrintManager', Type=<doc type>)
    ▼
dbo.KatzkinAutomaticTasks  ← Central job queue (SQL Server)
    │
    │  SELECT FOR UPDATE (via TX stored procedures)
    ▼
PrintManager.exe  ← Server-side orchestrator (runs on Katzkin app server)
    │  Generates PDF / renders report
    │  Publishes Print message to Azure Service Bus queue
    ▼
Azure Service Bus (per-location queues: CA_PackingList, TN_SATO, TX_FEDEX…)
    │
    │  Consumer picks up message
    ▼
RemotePrintManager.exe  ← Print agent (runs on floor workstation at each location)
    │  Maps queue name → physical printer via QueueToPrinterMapping.json
    │  Calls Windows print API
    ▼
Physical Printer (Sato, HP laser, FedEx thermal, Mopar label printer…)
```

**Key insight**: PrintManager is a *server* that orchestrates; RemotePrintManager is a *client* (agent) that actually drives the printer. They communicate through **Azure Service Bus**.

**Transport rule**: the code uses `PrintMessageTransportType.OldWay` for direct local printing and `MessageQueue` for queue-based handoff. That split lets older sites keep printing locally while newer sites route through the server/agent pipeline.

---

## Component 1: PrintManager (Server)

**Location**: `source/Miscellaneous/PrintManager/PrintManager/`  
**Runs on**: Katzkin application server  
**Technology**: VB.NET WinForms, .NET Framework, MassTransit, Azure Service Bus, Quartz

### What it does
1. Polls `dbo.KatzkinAutomaticTasks` using `WITH (TABLOCKX)` stored procedures to claim jobs
2. For each job, generates the document (PDF via KatzkinReports, SATO ZPL, etc.)
3. Uploads document data to Azure Blob Storage
4. Publishes a `Print` message to the target Azure Service Bus queue
5. Tracks print status as a state machine, not a simple success/failure flag
6. Updates `KatzkinAutomaticTasks.Processed = 1` and `ReportResult`

### Print status lifecycle

The queue state moves through operational steps such as `New`, `DownloadFile`, `SendingToPrinter`, and `WaitOnPrinter` before it ends in `Success` or `Error`. Printer-health states like `Offline`, `OutOfPaper`, `PaperJammed`, `Blocked`, and `Busy` are also surfaced so support can tell whether the file is ready, the queue is waiting, or the physical printer is the problem.

### Key message consumers (server side)
| Consumer | Purpose |
|----------|---------|
| `GetPrintTaskConsumer` | Returns pending tasks by queue name — used by print agents to ask "what should I print?" |
| `PrintReportPrinterJobConsumer` | Picks up a claimed `KatzkinAutomaticTasks` row and renders the report |
| `PrintStatusUpdatedConsumer` | Receives status callbacks from agents, updates `PrintTask` record |
| `PrintPickupConsumer` | Records which agent picked up which job |
| `LocalPrintEventConsumer` | Handles print completion/error events from agents |
| `EmailReportPrinterJobConsumer` | Handles email-based report printing (for sites without on-site agents) |

### Scheduled jobs (Quartz)
| Job | Schedule | Purpose |
|-----|----------|---------|
| `PLB_Canada_Job` | Every minute, 7AM–11PM | Auto-batch packing list for Canada (EN location) |

### PDF print methods (configurable via `App.config / DirectPrintMode`)
| Mode | Value | Notes |
|------|-------|-------|
| Adobe Acrobat | `ACROBATREADER` | Default, sends to Acrobat for printing |
| PDFtoPrinter | `PDFtoPrinter` | Uses `PDFtoPrinter.exe` (fast, no GUI) |
| Spire | `SPIRE` | Spire.PDF library — no Acrobat dependency |
| Foxit | `FOXIT` | Foxit reader |

---

## Component 2: RemotePrintManager (PrintAgent)

**Location**: `source/Miscellaneous/PrintManager/RemotePrintManager/`  
**Runs on**: Floor workstation at each warehouse/distribution location  
**Technology**: VB.NET WinForms, MassTransit, Azure Service Bus, SQLite (local), Quartz

### What it does
1. Listens on its assigned Azure Service Bus queue(s)
2. Receives `Print` messages from PrintManager server
3. Maps the message queue name → physical printer via `QueueToPrinterMapping.json`
4. Calls the appropriate print service based on `PrintType` (PDF, Sato ZPL, CombineSato, PackingListXml)
5. Stores message history in local SQLite DB (prevents duplicate prints, see ADO #7832)
6. Sends status callbacks (`LocalPrintEvent`, `PrintPickup`) back to server

Only monitorable queues are shown in the RPM UI so operators do not have to sift through transient or internal queues.

### Print type routing in RemotePrintManager
| `PrinterType` (message field) | Handler | Use Case |
|-------------------------------|---------|---------|
| `Pdf` | `PrintPdfMessageAsync` | Packing lists, white invoices, FedEx labels |
| `Sato` | `PrintSatoMessageAsync` | Sato ZPL production tickets, barcodes |
| `CombineSato` | `PrintCombineSatoMessageAsync` | Combined Sato jobs |
| `PackingListXml` | `PrintPackingListWithXmlAsync` | Packing list from XML data (CA location uses XML path) |

### Queue-to-printer mapping: `QueueToPrinterMapping.json`
Maps Azure Service Bus queue name → Windows printer name on that workstation.

```json
{ "FromQueueName": "TN_SATO", "ToPrinterName": "TN_SATO", "Active": true }
```

**Key queue name pattern**: `{LOCATION}_{DOC_TYPE}`

| Location prefix | Site |
|-----------------|------|
| `CA` | California (main) |
| `TN` | Tennessee |
| `TX` | Texas |
| `TJ` | Tijuana/Mexico |
| `EN` | Indiana/Connecticut |
| `NJ` | New Jersey |
| `BO` | Boston |
| `TA` | Tampa |

### Duplicate-prevention (ADO #7832)
RemotePrintManager records each processed `messageId` in local SQLite. If a message arrives twice (Azure Service Bus retry), the second delivery is silently discarded.

This is necessary because queue retries and replays would otherwise create duplicate paper output for labels and packing lists.

---

## dbo.KatzkinAutomaticTasks — The Job Queue

Central table where **all print jobs are queued**. Server-side code uses `TABLOCKX` to claim jobs atomically (no duplicate processing).

### Key columns
| Column | Type | Purpose |
|--------|------|---------|
| `IdJob` | INT PK | Auto-increment job ID |
| `TaskType` | VARCHAR | Always `'PrintManager'` for print jobs |
| `DocumentNumber` | VARCHAR | Tracking number or invoice number |
| `Type` | CHAR(1–3) | Document type (see table below) |
| `Processed` | BIT | 0 = pending, 1 = claimed/done |
| `UserName` | VARCHAR | Who triggered the print |
| `SystemName` | VARCHAR | Which component created the job (e.g. `PRINTMANAGER-4.0`, `KFP`) |
| `FunctionName` | VARCHAR | Source function (e.g. `Production.vb`) |
| `IdPrinter` | INT | Printer ID (21 = None/default) |
| `Priority` | INT | Higher = claimed first |
| `Comments` | VARCHAR | Extra context (e.g. `'PLB'` for packing list batch) |
| `ReportResult` | VARCHAR | Result/error text after processing |
| `JobDate` | CHAR(10) | Date in `dd/MM/yyyy` format — jobs only valid **today** |

### Job `Type` values
| Type | Document |
|------|---------|
| `P` | Packing list (original) |
| `Q` | Packing list (reprint) |
| `ML2` | Mopar Label 2 |
| `1` | Production ticket type 1 (main ticket) |
| `2` | Production ticket type 2 |
| `3` | Production ticket type 3 |
| `^` | Production ticket special type |
| `F` | FedEx/UPS label |

### Claim stored procedures
| SP | Use | Notes |
|----|-----|-------|
| `KatzkinAutomaticTasks_TX_OnePendingJobByKey` | Claim 1 job matching a specific JobKey | `@JobKey = Type_UserName_SystemName_FunctionName` |
| `KatzkinAutomaticTasks_TX_OnePendingJobByKey2` | Alternate version with extra filters | Includes `PLB` and `PLB2` filter logic |
| `KatzkinAutomaticTasks_TX_MultiPendingJob` | Claim multiple jobs at once | `@NumTask` controls batch size |
| `KatzkinAutomaticTasks_TX_PendingType` | Get list of pending `Type` values today | Used for display / monitoring |
| `KatzkinAutomaticTasks_TX_CheckPLPrinting` | Check packing list print status | Used by K Local Printer queue check |
| `KatzkinAutomaticTasks_TX_ReturnLabelPrinted` | Mark return label as printed | Used in return flow |

**Important filter**: `left(systemname,1)<>'M'` — jobs with SystemName starting with `M` (usually manual/test jobs) are **excluded** from automatic processing.

**Job expiry**: `JobDate = convert(char(10),getdate(),103)` — all SPs only process jobs created today. Tomorrow = ignored.

---

## dbo.PrintSettings — Per-Location Feature Flags

Single-row config table (`IdSetting = 1`) controlling which document types are enabled per site.

### Key flags
| Column | Meaning |
|--------|---------|
| `IN_NewPrintMan` | Enable the newer PrintManager flow for Indiana-related output |
| `TJ_PackingByEmails` | Route TJ packing lists by email |
| `TX_FdxUpsByEmails` | Route TX FedEx/UPS output by email |
| `Npm_PackingListCA/TN/TX/TJ/CT/EN/NJ/BO/TA` | Enable packing list printing for that site via PrintManager |
| `Npm_MainTicketCA/TJ/EN` | Enable main ticket auto-print for that site |
| `Npm_CutTicketCA/TJ/EN` | Enable cut ticket auto-print |
| `Npm_SewTicketCA/TJ/EN` | Enable sew ticket auto-print |
| `Npm_ProductionTicketTestMode` | Send production tickets to test path |
| `Npm_ShippingApp` | Route shipping jobs through `PrintMngr.Net` |
| `Npm_ProductionLabelCheck` | Enable label validation during production |

**Managed via**: MainShell → MNGR → Print Settings → "New PrintMan" section.

---

## How Print Jobs Are Created

### Packing lists — automatic (batch mode)
1. Kit completes QC (passes through production stages → `QCRCV`)
2. `KFileProcessor` or `PLB_Canada_Job` (Quartz) calls `Productions_TX_PackingListInBatch` SP
3. SP selects kits that are ready to ship but not already queued (`NOT IN KatzkinAutomaticTasks WHERE TaskType='PrintManager' AND Comments='PLB'`)
4. For each kit: `INSERT INTO KatzkinAutomaticTasks` with `Type='P'`, `Comments='PLB'`
5. PrintManager server picks up and routes to correct location queue

Packing-list reprints stay separate from originals: a first-time print is treated as the original packet, while a later request for the same tracking follows reprint handling so support can recover a missed document without confusing it with the original batch.

### Main tickets — manual range
1. User opens MNGR → Print Main Tickets → K Local Printer
2. Enters tracking range → clicks Print
3. `KatzkinReports.Sato.PrintMainTicket()` renders and prints locally via `KLocalPrinter/Main.vb`
4. **No** `KatzkinAutomaticTasks` row — K Local Printer prints directly to the local Sato

### Production tickets (cut/sew) — automatic  
1. `AssgnSewLogic` or `Kqc2Logic`/`Kqc4Logic` creates job in `KatzkinAutomaticTasks`
2. `TaskType = 'PrintManager'`, `SystemName = 'PrintManager-<version>'`
3. PrintManager routes to site-specific Sato printer

### Reprint packing lists — manual
1. User opens MNGR → Reprint Packing Lists
2. Enters tracking number (or file)
3. Selects route: **PrintManager** (inserts `Type='Q'` into KatzkinAutomaticTasks) or **Printinv** (legacy)
4. `TaskType = 'PrintManager'`, `SystemName = 'PrintManager'`, `FunctionName = 'MainShell.PrintPackingList'`, `IdPrinter = 21`

### Packing list layout and handoff rules
- `KatzkinReports.Reports.PackingListInPDF()` chooses the report layout from the production location. California, production floor, From Order, and Indiana use the standard layout; Tennessee and Malaysia use the DK layout; Connecticut, Texas, New Jersey, Boston, and Tampa use their own site layouts.
- Packing-list queue rows use `Type='P'` for the first print and `Type='Q'` for reprints. That keeps support history clean and lets the pipeline recover a missed document without treating it as a new original.
- A successful packing-list job can also create a separate `EmailReports` row with `ReportType='FU'` for the shipping label. That is a second job, not part of the PDF, and it may follow after the packing list is accepted.
- The `PrintSettings` packing-list flags (`Npm_PackingListCA/TN/TX/TJ/CT/EN/NJ/BO/TA`) decide which sites are allowed to use the PrintManager route.

--- 

## PrintManager Viewer (legacy queue health check)

**MNGR → PrintManager Viewer** — shows state of the legacy print queue file (NOT `KatzkinAutomaticTasks`).

Four counters:
- **Printed**: marked printed + server field filled
- **Pending**: not printed + no server
- **Stuck**: marked printed but server field blank ← this is the problem state
- **Total**: all rows

**Reprint button** resets stuck rows (clears `Printed` flag) so the pipeline picks them up again.

The viewer exists because legacy print rows can show `Printed = 1` while the server handoff is still missing. That is the stuck state support needs to recover.

---

## PrintManager Server Config: `PrinterToQueueMapping.json`

On the **server** side, `PrinterToQueueMapping.json` maps a "virtual printer name" (from MainShell) → Azure Service Bus queue name.

```json
{ "ToQueueName": "CA_PackingList", "FromPrinterName": "CA_PackingList", "Active": true }
```

Active locations (verified from config): CA, CT, EN, IN, NJ, BO, TA, TN, TX, TJ + Canada (PLB_Canada_Job).

---

## Monitoring and Auto-Restart

`PrintManagerMonitorProcess` (in `source/Miscellaneous/AppsRestart/`) monitors the PrintManager process and auto-restarts it if:
1. **Crashed process detected** (`CheckPrintManagerProcessHasProblemAndRestartIfNeeded`)
2. **No completed tasks in too long** — checks if `KatzkinAutomaticTasks` has unprocessed pending jobs but no completions in `PrintTaskQueueIntervalCheckInSeconds` seconds for two consecutive checks

Logs to Serilog → Seq server at `192.168.100.252:5341`.

---

## Common Support Scenarios

### "Packing list didn't print at CA warehouse"
1. Check `KatzkinAutomaticTasks`: `SELECT * FROM KatzkinAutomaticTasks WHERE DocumentNumber = '<tracking>' AND TaskType='PrintManager' ORDER BY IdJob DESC`
2. If `Processed=0` → PrintManager hasn't picked it up → is PrintManager running? check Seq logs
3. If `Processed=1` + `ReportResult` shows error → routing issue or queue config
4. Check `PrintSettings.Npm_PackingListCA = 1`
5. Check CA RemotePrintManager is running and connected to service bus
6. Check `QueueToPrinterMapping.json` on CA workstation has `CA_PackingList` mapped and `Active: true`

### "Main tickets not printing"
- Main tickets use K Local Printer (direct local print), NOT the PrintManager queue
- Check if Sato printer driver is installed on that workstation
- Check K Local Printer settings (MNGR → Print Main Tickets → right-click → Sato Test)

### "Duplicate tickets being printed" (ADO #7832)
- Fixed in RemotePrintManager: checks SQLite for `messageId` before printing
- If duplicates reappear: check if agent was restarted mid-message (retry scenario)
- SQLite DB path: `DailyDataFiles/` in RemotePrintManager app folder

### "Print job stuck in queue"
- Old/legacy path: MNGR → PrintManager Viewer → Refresh → if Stuck > 0 → Reprint
- New path: check `KatzkinAutomaticTasks` for `Processed=0` rows older than expected
- Restart PrintManager.exe on app server if needed (or use AppsRestart monitor)

### "PrintManager not picking up jobs"
- Check `left(systemname,1)<>'M'` — jobs with `SystemName` starting with M are excluded
- Check `JobDate` — jobs older than today are never processed
- Check `Priority` field — higher priority jobs are picked first
- User filters: `@Jon` / `@Clara` params in SP can exclude specific users' jobs

---

## Key Source Files

| File | Role |
|------|------|
| `source/Miscellaneous/PrintManager/PrintManager/` | PrintManager server app |
| `source/Miscellaneous/PrintManager/RemotePrintManager/` | PrintAgent (floor workstation app) |
| `source/MainShell/KatzkinBOs/KatzkinAutomaticTasks.vb` | BO class for queue table |
| `source/SQLScript/StoreProcedure/KatzkinAutomaticTasks_TX_*.sql` | Queue claim SPs |
| `source/SQLScript/ddl/KatzkinAutomaticTasks.sql` | Table index DDL |
| `source/MainShell/Production/Kqc2Logic/BussinessLogic/Logic/PrintManager.vb` | QC2 PM logic |
| `source/MainShell/AssgnSewLogic/BussinessLogic/Logic/PrintManager.vb` | Sew PM logic |
| `source/src/Katzkin.Services.Implementation/Configs/PrintManagerConfig.cs` | Server config loader |
| `source/src/Katzkin.Services.Implementation/RemotePrintManagerBootstrapper.cs` | Agent DI setup |
| `source/Miscellaneous/AppsRestart/PrintManagerMonitorProcess.vb` | Auto-restart watchdog |
| `source/MainShell/KLocalPrinter/` | K Local Printer (main tickets, runs locally) |

## Related Skills
- `katzkin-manufacturing` — production flow that triggers ticket printing
- `katzkin-shipping` — FedEx/UPS label printing via print queue
- `katzkin-locations` — location codes used in queue name routing (CA, TN, TX, TJ…)
- `katzkin-tracking` — tracking numbers are the `DocumentNumber` in print jobs

## Open Questions / TODOs
- [ ] Confirm exact Azure Service Bus namespace and queue naming convention in production
- [ ] Verify which locations have RemotePrintManager deployed (EN/BO/TA may use email route)
- [ ] `EmailReportPrinterJobConsumer` — which doc types use email route instead of agent?
- [ ] What is `IdPrinter = 21` specifically mapped to in any printer config table?
- [ ] Confirm `PrintManager.exe` auto-restart is via `AppsRestart` or separate watchdog
