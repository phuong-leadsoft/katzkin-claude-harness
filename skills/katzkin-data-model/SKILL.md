---
name: katzkin-data-model
description: "Katzkin ERP database schema overview — key tables, relationships, naming conventions. Use when asking about database schema, table relationships, ERD, foreign keys, which table stores what, bảng nào lưu gì, quan hệ giữa các bảng, database structure, column meaning, IdCustomer, OrderNumber vs Invoice, tracking vs productions."
metadata:
  version: "1.0.0"
  languages: "sql"
---

# Katzkin Data Model — Database Overview

## Overview
Katzkin's central database is SQL Server, shared by MainShell, OLOE, and all background services. The schema has evolved over 20+ years with some naming inconsistencies. This skill maps the key tables and relationships, including the separate retail consumer model that sits alongside the wholesale customer master.

## Naming Conventions (Historical)
- **Invoice / OrderNumber**: Same thing. "Invoice" is the primary order identifier displayed to users.
- **Tracking**: Katzkin internal production tracking number (integer). NOT a FedEx number.
- **Id prefix**: Primary keys use `Id` prefix (e.g., `IdCustomer`, `IdOrder`, `IdLocation`)
- **Date prefix**: Date columns start with `Date` (e.g., `DateShipped`, `DateOrdered`)
- **Is prefix**: Boolean flags (e.g., `IsDKStyle`, `IsBarp`, `IsActive`)
- **FK columns**: Often named same as target PK (e.g., `IdCustomer` in Orders = FK to Customers.IdCustomer)

## Core Tables & Relationships

```
┌─────────────┐       ┌──────────────┐       ┌──────────────┐
│  Customers  │──1:N──│    Orders    │──1:N──│ OrderDetails │
│  IdCustomer │       │  IdOrder     │       │ IdOrderDetail│
│  AcctNo     │       │  Invoice     │       │ IdOrder (FK) │
│  Category   │       │  IdCustomer  │       │ Style/Pattern│
│  Terms      │       │  DateOrdered │       │ Price        │
└─────────────┘       │  ShipDate    │       └──────────────┘
                      │  IdLocation  │
                      │  Status      │
                      └──────┬───────┘
                             │ 1:N
                      ┌──────▼────────┐
                      │  Productions  │──── "Tracking" table
                      │  IdProduction │
                      │  Tracking     │ ← the Katzkin tracking #
                      │  IdOrder (FK) │
                      │  Pattern      │
                      │  DateCut      │
                      │  DateSew      │
                      │  DateShipped  │
                      │  FedExTrackNo │
                      └───────────────┘
```

## Key Tables

### Orders Domain
| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `dbo.Orders` | Master order record | IdOrder, Invoice (=OrderNumber), IdCustomer, DateOrdered, ShipDate, Status, IdLocation, AmountPaid, TotalPrice |
| `dbo.OrderDetails` | Line items per order | IdOrderDetail, IdOrder, Style, Pattern, Color, LeatherContent, SeatConfig, Price, Qty |
| `dbo.Productions` | Production tracking per kit | Tracking, IdOrder, Pattern, Status, DateCut, DateSew, DateShipped, FedExTrackingNo, IdLocation, IdShipVia, IsSonoma, Dkz |
| `dbo.ProductionsControls` | QC/production stage control | IdProduction, Stage, DateCompleted |
| `dbo.ShipVia` | Shipping method master | IdShipVia, Description |

### Customer Domain
| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `dbo.Customers` | Customer master | IdCustomer, AcctNo, Name, Category, Terms, IsActive, NoTJ |
| `dbo.RetailCustomers` | Retail consumer master | IdRetailCustomer, CustCode, Name, Phone, BillingPostalCode, SFID |
| `dbo.RetailDealers` | Retail helper records | IdCustomer, IsStore, IsMobile, IsHideBillToAddress |
| `dbo.AutoAccessoryRetailStores` | Retail-store subset | IdCustomer, Active, Email |
| `dbo.CustomerShipTo` | Ship-to addresses | IdShipTo, IdCustomer, Address, City, State, Zip |
| `dbo.CustomerPricing` | Per-customer pricing | IdCustomer, PriceRoute, NewCA, NewTN |

### Inventory Domain
| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `dbo.Productions` (reused) | Also serves as inventory (when status = InStock) | InStock flag, InventoryDateIn, IdLocation, Bin |
| `dbo.Locations` | Warehouse locations | IdLocation, Name, CutOffTime, LocationType |
| `dbo.PatternInventory_DK` | DK stock per pattern | Pattern, CELL, TENN, CONN, TEXAS, NEWJE, BOSTN, INDI, TAMPA |

`dbo.Locations` stores the physical warehouse or processing site. CA / TJ / EN production-family routing is separate and comes from production-control data, not from this table.

`IsDKStyle` identifies the pattern channel. `IsSonoma` identifies the Sonoma order/program flag on the production row, which is why Sonoma can share DK pricing logic without behaving like a normal DK stock row.

### Returns & Credits
| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `dbo.RAs` | Return authorizations | RaNumber, IdOrder, Tracking, Reason, IsFinalRA |
| `dbo.CreditMemos` | Credit memos | IdCreditMemo, IdOrder, Amount, CreditCode, Status |
| `dbo.Reworks` | Rework records | IdReworks, Tracking, DateRework, Reason |

### Limbo
| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `dbo.LimboOrders` | Orders held for review | IdOrder, Reason, DateIn, DateOut, ApprovedBy |
| `dbo.LimboDetails` | Detail reasons | IdLimboOrder, WhyLimbo, Notes |

### Pricing
| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `dbo.ItemPrices` | OLOE price list | Style, NewRegular, NewDeluxe |
| `dbo.GlobalLibrary` | System-wide pricing config | Key, Value |

### Reporting & Finance
| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `dbo.DailyActivityReport` | Stored Daily Activity snapshot used by Finance and the F2 report | DarDate, BeginAR_Day, BeginAR_Month, BeginAR_Year, EndAR, Final, InternalError, ExternalError, Archive, TotalSales_Day, Parts_Day, Repairs_Day, Stock_Day |

`dbo.DailyActivityReport` stores the report result after the Daily Activity run finishes. Begin A/R is the opening balance for the selected period, and `EndAR` is the closing balance. Final runs should roll forward cleanly so today's `BeginAR_Day` matches yesterday's `EndAR`.

The report also stores the raw production buckets that roll into the kit total. **Total Kits Sold** is derived from those buckets in the report logic; it is a quantity total, not a revenue field.

### Salesforce Sync
| Table | Purpose | Key Columns |
|-------|---------|-------------|
| `dbo.SF_Lead` | Synced SF leads | Id, dbwebleadid__c, Email, Status |
| `dbo.SF_Account` | Synced SF accounts | Id, Name, AccountNumber |
| `dbo.SFOrdersSubmitHistory` | History of MainShell submits for Salesforce orders | Id, SFId, IdOrder, LimboInvoice |

The Salesforce mirror is broader than the two tables above. It covers the CRM objects MainShell depends on for retail order submission and post-save alignment, including accounts, opportunities, orders, order items, users, products, pricebook entries, and payment records.

The mirrored Salesforce order also carries automation flags that the CRM uses after an order enters the pre-operations stage, including the stage name, the pre-OP sent marker, the resend request flag, booking-time data, and the eCommerce source flag. Those values drive Salesforce behavior; they are not stored as SQL columns in the central ERP database.

## Salesforce Order Bridge

- Salesforce is the upstream CRM queue for retail orders.
- MainShell reads the mirrored Salesforce data, submits one selected order at a time, and writes the fulfillment result back to Salesforce.
- `SFOrdersSubmitHistory` protects against duplicate submits by preserving prior Salesforce-to-MainShell links, including Limbo history when applicable.
- A MainShell save can push invoice number, ship date, tracking number, ship via, and VIN back to Salesforce when the order is safe to update.
- Salesforce can also trigger the pre-OP customer email when the mirrored order reaches the ready-for-operations stage. That automation reads the CRM flags above and keeps the duplicate-suppression history on the Salesforce side.

## Important Relationships
- `Orders.IdCustomer` → `Customers.IdCustomer`
- `Orders.IdRetailCustomer` → `RetailCustomers.IdRetailCustomer`
- `Orders.IdLocation` → `Locations.IdLocation`  
- `OrderDetails.IdOrder` → `Orders.IdOrder`
- `Productions.IdOrder` → `Orders.IdOrder`
- `RAs.IdOrder` → `Orders.IdOrder`
- `LimboOrders.IdOrder` → `Orders.IdOrder`

## Common Gotchas
- **Invoice vs OrderNumber vs IdOrder**: Invoice = user-facing order number (the one everyone refers to). IdOrder = internal PK (auto-increment). They are NOT the same value.
- **Tracking = Productions**: The "Tracking" number IS the Productions record identifier. `dbo.Productions.Tracking` is the column.
- **Productions = Inventory**: Same table! When kit is InStock, it's inventory. When shipped, it's shipment history.
- **Retail is separate from wholesale**: Consumer leads belong in `RetailCustomers` and should not be treated as another row in the wholesale customer master.
- **IdLocation = 1**: Often excluded from queries (appears to be a default/null location)
- **IdLocation = 6**: From Order / special order-tied production row; not stock
- **CA / TJ / EN**: production-family routing comes from control data, not from `dbo.Locations`
- **DK vs Sonoma**: `IsDKStyle` is the pattern flag; `IsSonoma` is the order/program flag. They are related but not the same thing.
- **Begin A/R chain**: Daily Activity is a reconciliation report. If `BeginAR_Day` no longer matches the prior day's `EndAR`, support should rerun from the first affected date.
- **Total Kits Sold**: do not confuse the kit total with sales revenue. It is a unit count that rolls parts and repairs out of the production total before the report shows the final kit volume.

## TODO — Needs Research
- [ ] Full column list for key tables (exec sp_columns 'Orders')
- [ ] All status values for Orders and Productions
- [ ] Index structure for performance-critical queries
- [ ] Views: what key views exist (InventoryV, etc.)
- [ ] Stored procedures grouped by domain

## Related Skills
- `katzkin-order` — order lookup and lifecycle
- `katzkin-tracking` — production tracking details
- `katzkin-inventory` — inventory logic (using Productions table)
- `katzkin-locations` — IdLocation values
- `katzkin-customers` — wholesale vs retail customer model
- `katzkin-website-funnel` — retail lead generation
- `katzkin-order-entry` — order entry workflow
