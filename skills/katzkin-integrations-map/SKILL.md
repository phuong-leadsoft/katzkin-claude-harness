---
name: katzkin-integrations-map
description: "System integration map showing how MainShell, OLOE, Salesforce, katzkin.com, FedEx, DK API, wiki-worker, and AI platform connect. Use when asking about system architecture, integration, how systems connect, data flow, API endpoints, service dependencies, kiến trúc hệ thống, luồng dữ liệu, kết nối hệ thống, service nào gọi service nào."
metadata:
  version: "1.0.0"
  languages: "sql, csharp, typescript, php"
---

# Katzkin System Integrations Map

## Overview
Katzkin's IT ecosystem consists of a central ERP (MainShell), multiple web portals, background services, and third-party integrations. Understanding how data flows between these systems is critical for debugging cross-system issues.

## Integration Diagram

```
                    ┌──────────────────────────────────────┐
                    │          SALESFORCE (CRM)            │
                    │  Leads, Accounts, Opportunities     │
                    └───────────┬───────────▲──────────────┘
                                │           │
                    SF Sync     │           │ Lead create
                    (scheduled) │           │ (real-time)
                                ▼           │
┌─────────────────┐    ┌────────────────┐   │   ┌─────────────────────┐
│ OLOE (Koloe)    │    │  SQL Server    │   │   │  katzkin.com (PHP)  │
│ Dealer portal   │───▶│  (Central DB)  │   └───│  /choose-your-design│
│ B2B orders      │    │                │       │  Retail funnel      │
└─────────────────┘    └───────┬────────┘       └─────────────────────┘
                               │
                    ┌──────────▼─────────┐
                    │    MAINSHELL        │
                    │    (WinForm ERP)    │
                    │  Orders/Production  │
                    │  Pricing/Customers  │
                    └──┬────┬────┬───────┘
                       │    │    │
          ┌────────────┘    │    └────────────┐
          ▼                 ▼                 ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  FedexIo     │   │  DK API      │   │  KatScanner  │
│  Shipping    │   │  (Malaysia)  │   │  KatReceive  │
│  Labels/Track│   │  PO/Callback │   │  Warehouse   │
└──────────────┘   └──────────────┘   └──────────────┘
```

## Data Flows

### 1. Dealer Order Flow (OLOE → MainShell → Production)
```
Dealer → OLOE (web) → SQL Server (dbo.Orders) → MainShell processes → 
  Production (cut/sew/QC) → Ship (FedexIo label) → Deliver
```

### 2. Retail Consumer Flow (katzkin.com → Salesforce → Dealer)
```
Consumer → katzkin.com/choose-your-design → Lead form → Salesforce →
  Dealer contacted → Dealer places order on OLOE → (same as flow 1)
```

### 3. Salesforce Sync (SF → SQL Server)
```
SF objects → SalesforceSynchronizeService (scheduled) → SQL Server tables
Purpose: Reporting, analytics, AI queries on lead data
```

Salesforce is also the upstream CRM record for retail orders. MainShell uses the mirrored Salesforce data to review the queue, submit one selected order at a time into ERP production, and then send the fulfillment result back to Salesforce after save.

### 3b. Salesforce Order Bridge (SF mirror → MainShell → SF)
```
Salesforce order mirror → MainShell review/submit → MainShell order + production
  → completion consumer updates Salesforce invoice, ship date, tracking, ship via, VIN
```

This flow keeps the two systems aligned without treating Salesforce as the production system of record. Salesforce remains the CRM queue; MainShell remains the fulfillment system.

### 3c. Salesforce Pre-OP Email Automation
```
Salesforce order reaches "Paid - Ready for OP" →
  pre-OP email sends to the customer →
  sent/resend flags update on the CRM record →
  support is notified if the send fails
```

This automation is Salesforce-side, not a MainShell print or batch job. It is designed to send one customer-facing next-step email when the order first reaches the ready-for-operations stage, suppress repeats if the record bounces in and out of the stage, and allow an intentional resend when a rep needs to communicate a corrected order.

The key control fields live on the Salesforce order mirror:

| Field | Purpose |
|-------|---------|
| `Status` / stage | Tells Salesforce the order has reached the pre-OP checkpoint |
| `Pre_OP_Email_Sent__c` | Prevents duplicate sends after the first successful email |
| `Pre_OP_Email_Resend__c` | Lets a rep force one new message after data changes |
| `BookingTime__c` | Separately drives the booking-time email path for eCommerce orders |
| `Via_eCommerce__c` | Marks the retail/web-originated order path |

If the automation fails, Salesforce sends a failure notification to the support mailbox chain so the team can fix the sender identity, template, or data issue before the customer journey stalls.

### 4. DK Manufacturing Flow (MainShell → DK Malaysia → Callback)
```
DK style order in MainShell → PO sent to DK API → 
  DK manufactures → Packing slip callback → 
  .idk file processed → Inventory received at US warehouse
```

### 5. Shipping Flow (MainShell → FedexIo → Customer)
```
Order ready to ship → FedexIo generates label → 
  Package scanned (KatScanner) → Shipped → 
  FedEx tracking updated → Customer delivery
```

### 6. Print Pipeline (MainShell → PrintManager → RemotePrintManager)
```
MainShell / batch jobs / support tools → dbo.KatzkinAutomaticTasks →
  PrintManager server generates the document →
  Azure Service Bus queue →
  RemotePrintManager at the warehouse →
  physical printer
```

This flow covers packing lists, production tickets, labels, and reprints. MainShell can still use direct local printing for legacy paths, but newer work is routed through the queue so the app server and the floor printer can be separated.

### 7. AI Platform Flow
```
User → AI-Hub (Next.js) → katzkin-ai-api (Copilot SDK) →
  ├── Skills (.github/skills/) — domain knowledge
  ├── MCP Tools: execute_sql, db, cube, sf, ado, seq
  ├── wiki-worker → docs/wiki/ (auto-generated)
  └── gmail-sync → email context
```

## Service Registry

| Service | Location | Purpose | Runs on |
|---------|----------|---------|---------|
| MainShell | `/source/MainShell/MainShell` | ERP desktop | User workstations |
| PrintManager | `/source/Miscellaneous/PrintManager/PrintManager` | Print orchestration server | Katzkin app server |
| RemotePrintManager | `/source/Miscellaneous/PrintManager/RemotePrintManager` | Floor print agent | Warehouse workstations |
| OLOE | `/source/Koloe/KoloeNew` | Dealer portal | IIS |
| katzkin.com | `/source/KatzkinSiteB/katzkin.com` | Consumer site | WordPress + PHP |
| FedexIo | `/source/FedexIo` | Shipping integration | Windows service |
| SalesforceSyncService | `/source/src/SalesforceSynchronizeService` | SF→DB sync | Windows service |
| Salesforce message consumers | `/source/SalesforceService/MessageConsumers` | Post-save updates back to Salesforce | Windows service |
| KatzkinControlMonitor | `/source/KatzkinControlMonitor` | System monitoring | Windows service |
| KFileProcessor | `/source/KFileProcessor` | File processing | Windows service |
| Kfaxer | `/source/Kfaxer` | Fax automation | Windows service |
| VPO | `/source/VPO` | Raw material warehouse | Desktop app |
| AI-Hub | `/ai-platform/ai-hub` | AI chat interface | Docker (Linux) |
| katzkin-ai-api | `/ai-platform/katzkin-ai-api` | AI backend | Docker (Linux) |
| wiki-worker | `/ai-platform/wiki-worker` | Doc generation | Docker (Linux) |

## Database Connections

| System | Database | Purpose |
|--------|----------|---------|
| MainShell, OLOE, Services | SQL Server (production) | ERP data (Orders, Productions, Customers...) |
| AI-Hub, wiki-worker | PostgreSQL (aihub) | Chat history, wiki_chunks, embeddings, wiki_tasks |
| katzkin.com | MySQL | WordPress + funnel data |
| Salesforce | SF Cloud | CRM data (synced to SQL Server) |

## API Endpoints (External)

| API | Direction | Purpose |
|-----|-----------|---------|
| Salesforce REST API | Outbound | Sync objects, create leads |
| FedEx API | Outbound | Create shipments, get tracking |
| DK API | Bidirectional | Send POs (outbound), receive packing slips (inbound callback) |
| Google Analytics (GA4) | Read | Conversion rate, user metrics |
| Klarna | katzkin.com → Klarna | Payment processing for retail |

MainShell also has a Salesforce completion path that updates the CRM record after an ERP order is saved. That path is handled by Salesforce message consumers rather than by a separate public API.

## TODO — Needs Research
- [ ] Exact sync schedule for SalesforceSynchronizeService
- [ ] DK API endpoint details and authentication
- [ ] FedexIo webhook/callback mechanism
- [ ] OLOE→MainShell order sync mechanism (real-time vs scheduled)
- [ ] KFileProcessor: what files it processes and why

## Related Skills
- `katzkin-order` — order data model
- `katzkin-order-entry` — MainShell save and submit flow
- `dk-po` — DK integration details
- `katzkin-salesforce-sync` — SF sync specifics
- `katzkin-shipping` — shipping flow
- `katzkin-salesforce-sms-automation` — 5-Month Promotion SMS batch (stale Lead/Opp re-engagement via 360 SMS)
