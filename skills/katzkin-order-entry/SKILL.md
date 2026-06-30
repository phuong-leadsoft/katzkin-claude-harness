---
name: katzkin-order-entry
description: "Domain knowledge for creating and editing orders in Katzkin MainShell. Use when asking about how to place a new order, edit an order, order screens (F2/F3/F4/F5/F6/F7/F8/F9), SaveOrder flow, OrderData flags (InsertMode/EditMode/RAMode/ReplaceMode/CopyMode), order cancellation rules, special customer validation (Carmax/AutoNation/Mopar/Retail/Hertz/Enterprise), WalkThrough validation, scheduled date validation, ShoppingCart, CartUnit, order detail line items, đặt hàng mới, tạo order, chỉnh sửa order, sao chép order, hủy order, invoice mới, F3 F4 F5 screen."
metadata:
  version: "1.0.0"
  languages: "vb.net, csharp, sql"
---

# Katzkin Order Entry — Domain Knowledge

## Overview

Order entry in MainShell is the process of creating or modifying an order for the right customer channel. Most work is wholesale dealer/restyler business, but retail consumer orders and special program accounts follow their own validation paths. The entry point is **`OrderLogic.SaveOrder()`** in `source/MainShell/KatzkinBOs/OrderLogic.vb`.

**→ Related skills:**
- `katzkin-order` — `dbo.Orders` table schema, invoice/order number meaning
- `katzkin-limbo` — when/why an order goes to Limbo instead of production
- `katzkin-pricing` — how kit prices are calculated during order entry
- `katzkin-kit-types` — kit classification (item type, leather content, seat config)
- `katzkin-return-authorization` — what happens after an order is returned

---

## 1. MainShell Screens (F-Key Layout)

| Key | Screen | File | Purpose |
|-----|--------|------|---------|
| F2 | Order Overview | `F2OrderOverview.cs` | Search orders — starting point |
| F3 | Order Header | `F3OrderHeader.cs` | Invoice date, ship-to, terms, sales rep, PO#, status |
| F4 | Order Detail | `F4OrderDetailb.cs` | Add/edit line items (kits, parts, accessories) |
| F5 | Customer History | `F5CustomerHistory.cs` | Previous orders; RA entry |
| F6 | Customer Master | `F6CustomerMaster.cs` | Customer configuration and pricing |
| F7 | Bible | `F7Bible.cs` | Vehicle + style lookup |
| F8 | Customer Overview | `F8CustomerMasterOverview.cs` | Customer account summary |
| F9 | Customer Details | Multiple `F9*.cs` files | Ship-To, Discounts, Notes, Credit Cards, Royalties |

### Salesforce Order Bridge

MainShell also has a Salesforce order queue inside Order Entry. CSR and support staff use it to review retail orders mirrored from Salesforce, confirm they are ready to submit, and push one selected order into the MainShell order flow.

Key rules:

- Salesforce is the CRM queue, not the production system.
- Submit is one order at a time and is guarded by status, payment, duplicate-history, and customer-setup checks.
- If the order already exists as a MainShell invoice or Limbo record, the bridge warns before allowing another submit.
- If the save succeeds, MainShell records the submit history and later writes the invoice, shipping, and tracking result back to Salesforce.
- Salesforce also runs the separate pre-OP customer email when a retail order reaches **Paid - Ready for OP**. That email is not triggered by the MainShell submit button; it is a Salesforce-side stage automation that uses the mirrored order status and resend flags.

### Customer Channel Handling

| Channel | What the user sees | What MainShell does |
|---------|--------------------|---------------------|
| Wholesale dealer/restyler | Standard order entry screens | Uses the normal account master, credit, pricing, and production routing |
| Retail consumer | Retail queue / retail lookup flow | Resolves the consumer from the retail record set and submits through the Salesforce bridge |
| Special program account | Program-specific validation or warnings | Applies account rules for CarMax, AutoNation, Ford, Hertz, Enterprise, Mopar, and similar allowlisted accounts |

The important distinction is that retail is not just another wholesale flag. It is a separate consumer workflow so web leads do not inherit wholesale AR handling.

---

## 2. `OrderData` — Order Save Mode Flags

`OrderData` (`source/MainShell/KatzkinBOs/OrderData.vb`) is the bag object passed into `SaveOrder()`. The flags control what path the save takes:

| Flag | Meaning |
|------|---------|
| `InsertMode = true` | Creating a brand-new order |
| `EditMode = true` | Editing an existing order |
| `RAMode = true` | Saving a replacement/return order (linked to an RA) |
| `ReplaceMode = true` | This order is an exchange replacement |
| `OutOfLimbo = true` | Releasing a Limbo order to production |
| `CopyMode = true` | Copying from an existing order |
| `CopyFromLimbo = true` | Copying from a Limbo order |
| `ThisOrderGoesToLimbo` | **Computed** — order will go to Limbo queue, not directly to production |
| `ThisOrderCameFromLimbo` | Order was released from Limbo |
| `AutomaticOutOfLimbo` | Release from Limbo without user prompt |

> **Key rule:** `ThisOrderGoesToLimbo` is `true` when:
> - Customer is NOT approved (`customer.Approved = false`), OR
> - Order is a Sonoma product (`IsSonomaOrder = true`), OR
> - Order contains TekMultiStitch items (`IsTekMultiSitchOrder = true`)
>
> AND NOT (`EditMode` OR `RAMode` OR `OutOfLimbo` OR `ThisOrderCameFromLimbo`)

---

## 3. `SaveOrder()` Flow — New Order (InsertMode)

```
SaveOrder() called with InsertMode = true
    │
    ├─ 1. Validate OLOE enablement for customer
    ├─ 2. Compute ThisOrderGoesToLimbo
    ├─ 3. Special program check per customer code:
    │       Mopar (IdCatalogDetail > 0) → CheckDChrysler()
    │       Carmax (14772/15062)        → CheckCarmax()
    │       AutoNation (19606)          → CheckAutoNation()
    │       Retail (RETAIL_CUSTCODE)    → CheckRetail()
    │       Hertz (19305)               → CheckHertz()
    │       Enterprise (21511)          → CheckEnterprise()
    │       AutoAccessRetail            → CheckAutoAccessoryRetail()
    ├─ 4. Validate WalkThrough qty per scheduled date
    ├─ 5. Validate ExternalOrder qty (Mopar/AutoNation POs open qty)
    ├─ 6. Load cart unit objects (Style, Logo, ShipVia, CatalogDetail, ...)
    ├─ 7. Per cart unit: CheckCartUnitRestrictions()
    │       → Validates scheduled date, shipping, freight, exclusions
    ├─ 8. (If ThisOrderGoesToLimbo) → Save to dbo.LimboOrders + dbo.LimboDetails
    │       → OrderToLimbo() copies Order → Limbo
    ├─ 9. (Else) → Save to dbo.Orders + dbo.OrderDetails + dbo.Productions
    │       → Assigns tracking numbers
    ├─ 10. Sync to legacy FoxPro DBF (MigrateToFox always = true)
    └─ 11. Fire event consumers: NewOrderSaved / EditOrderSaved
            → Avalara, SalesForce, etc.
```

### Key constants (special customer codes)
| Code | Customer |
|------|----------|
| `19556` | Retail (`RETAIL_CUSTCODE`) |
| `14772` / `15062` | Carmax |
| `19606` | AutoNation |
| `12294` | Mopar |
| `15503` | Ford |
| `19305` | Hertz |
| `21511` | Enterprise |

---

## 4. ShoppingCart / CartUnit

A `ShoppingCart` contains `CartUnit` objects — one per order line item.

Each `CartUnit` carries:
- `IdItem` — FK → `Items` (the style/part)
- `IdShipVia` — shipping method
- `ScheduledDate` — production date
- `Qty` — quantity
- `ShippingCharges`
- `Tracking` — assigned after save
- `whyLimbo` — reason code if going to Limbo (e.g., `7` = Sonoma)
- `isOrdConfReq` — requires order confirmation
- `OCREQ_*` flags — order confirmation binary reason flags:
  - `OCREQ_RECCOLOR_FLAG`, `OCREQ_YEAR_FLAG`, `OCREQ_MIXMATCH_FLAG`
  - `OCREQ_PARTIALKIT_FLAG`, `OCREQ_LEATHERCONTENT_FLAG`
  - `OCREQ_COLORHISTORY_FLAG`, `OCREQ_TWOTONE_FLAG`, `OCREQ_LOGO_FLAG`
- `WalkThrough` — flag for same-day rush walk-through orders

---

## 5. Order Cancellation Rules

An order can be cancelled only if ALL three conditions are true:
1. **Not printed** — `dbo.Orders.Printed = 0`
2. **No payment applied** — `dbo.CreditMemos` count for this order = 0
3. **No credit memo issued** — `OrderDetail.HasCreditMemo()` returns `false`

```sql
-- Check if order can be cancelled
SELECT o.Invoice,
       o.Printed,
       (SELECT COUNT(*) FROM dbo.CreditMemos cm WHERE cm.IdOrder = o.IdOrder) AS CreditMemoCount
FROM   dbo.Orders o
WHERE  o.Invoice = '<invoice>'
```

---

## 6. SaveOrderSource Enum

Defined in `source/MainShell/KatzkinBOs/Dto/NewOrderSaved.vb`:

| Value | Meaning |
|-------|---------|
| `None = 0` | Default — not specified |
| `Mainshell = 1` | Saved directly from MainShell UI |
| `KFileProcessor = 2` | Saved by the KFileProcessor batch job (OLOE, Limbo releases, AN orders) |

---

## 7. Debugging Queries

### Find an order and its line items
```sql
SELECT o.IdOrder, o.Invoice, o.InvoiceDate, o.Status,
       o.CustomerName, o.IsMainshell, o.GoesToLimbo, o.Deleted,
       od.Line, p.Tracking, i.Style, p.IdSeatLeatherContent,
       p.ScheduledDate, p.ShippingDate
FROM   dbo.Orders o
JOIN   dbo.OrderDetails od ON od.IdOrder = o.IdOrder
JOIN   dbo.Productions p   ON p.IdOrderDetail = od.IdOrderDetail
JOIN   dbo.Items i         ON i.IdItem = od.IdItem
WHERE  o.Invoice = '<invoice>'
ORDER  BY od.Line
```

### Find recent orders for a customer
```sql
SELECT TOP 20 o.Invoice, o.InvoiceDate, o.Status, o.CustomerName,
              o.IsMainshell, o.GoesToLimbo
FROM   dbo.Orders o
WHERE  o.IdCustomer = <idcustomer>
  AND  o.Deleted = 0
ORDER  BY o.InvoiceDate DESC
```

---

## 8. Source Code Locations

| Component | Path |
|-----------|------|
| Save order logic | `source/MainShell/KatzkinBOs/OrderLogic.vb` |
| Order entity | `source/MainShell/KatzkinBOs/Order.vb` |
| Order data flags | `source/MainShell/KatzkinBOs/OrderData.vb` |
| Order detail entity | `source/MainShell/KatzkinBOs/OrderDetail.vb` |
| F2 screen | `source/MainShell/OrderEntry/OrderEntry/F2OrderOverview.cs` |
| F3 screen | `source/MainShell/OrderEntry/OrderEntry/F3OrderHeader.cs` |
| F4 screen | `source/MainShell/OrderEntry/OrderEntry/F4OrderDetailb.cs` |
| F5 screen | `source/MainShell/OrderEntry/OrderEntry/F5CustomerHistory.cs` |
| Save order event | `source/MainShell/KatzkinBOs/Dto/NewOrderSaved.vb` |

---

## 9. R4D — Request For Delete (CSR Training Manual 2017)

### Overview

**R4D** (Request for Delete) is the CSR process for requesting that an invoice be voided/deleted after it has already been saved in the system but before it ships.

### Submission Flow

1. CSR identifies an order that needs to be cancelled (e.g., customer changed mind, wrong style ordered).
2. CSR submits an R4D request in MainShell via the F2 screen → "Request Delete" action.
3. The request enters a queue with one of three statuses:

| Status | Color Code | Meaning |
|--------|-----------|---------|
| Pending | **Blue** | Request submitted, awaiting review |
| Approved | **Green** | Approved by manager — order will be voided |
| Rejected | **Red** | Rejected — order proceeds normally |

4. A manager reviews the R4D queue and approves or rejects each request.
5. If **approved (Green)**: the order is cancelled and the invoice is voided. Any credit card charge is reversed.
6. If **rejected (Red)**: the order proceeds. CSR must inform the customer the cancel was not possible.

### Cancel Rules — When R4D Cannot Be Approved

- If the kit is already **cut** (production step `AssignCut` has a date), R4D is typically rejected — material has been consumed.
- If the order is already **shipped** (`DateShipped` is set), R4D is rejected — must use RA (Return Authorization) instead.
- If the order is in **Limbo**, cancel it via the Limbo screen instead (no R4D needed).
- **DK style orders**: R4D can only be approved before the DK PO is sent to Malaysia. Once the PO is dispatched, cancellation requires DK Malaysia coordination.

### CSR Notes

- R4D is not the same as a cancellation in OLOE — OLOE orders must be voided before they sync to MainShell.
- If a customer calls to cancel and the order is already cut, CSR should offer an RA (return after delivery) instead.
- The R4D queue is visible to managers in MainShell's order management section.
