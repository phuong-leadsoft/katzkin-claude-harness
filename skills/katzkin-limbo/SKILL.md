---
name: katzkin-limbo
description: "Domain knowledge for the Katzkin Limbo order queue. Use when asking about why an order went to Limbo, how to release Limbo orders, whyLimbo codes, Limbo approval, Sonoma orders, RunOutOfLimbo, dbo.LimboOrders, dbo.LimboDetails, GoesToLimbo flag, LimboEsign credit card email, order held for approval, đơn hàng limbo, order bị giữ, duyệt limbo, release limbo, out of limbo, tại sao order vào limbo."
metadata:
  version: "1.0.0"
  languages: "vb.net, csharp, sql"
---

# Katzkin Limbo — Domain Knowledge

## Overview

**Limbo** is a hold queue in Katzkin MainShell. When an order is placed but cannot go directly to production, it lands in Limbo and must be reviewed and released by a supervisor or CS manager before it is processed.

Limbo orders are stored in `dbo.LimboOrders` (header) + `dbo.LimboDetails` (line items) — separate tables from `dbo.Orders`.

**→ Related skills:**
- `katzkin-order-entry` — order creation flow and mode flags
- `katzkin-order` — `dbo.Orders` schema (active orders, after Limbo is released)
- `katzkin-credit-memo` — credit card holds on Limbo orders

---

## 1. When Does an Order Go to Limbo?

Logic from `OrderLogic.SaveOrder()`:

```
ThisOrderGoesToLimbo = TRUE when:
    (customer.Approved = FALSE)
    OR  (customer.Approved = TRUE AND IsSonomaOrder)
    OR  (customer.Approved = TRUE AND IsTekMultiSitchOrder)

AND NOT (EditMode OR RAMode OR OutOfLimbo OR ThisOrderCameFromLimbo)
```

| Trigger | whyLimbo Code | Description |
|---------|--------------|-------------|
| Customer not approved | — | Customer account is not yet approved to order directly |
| Sonoma product | `7` | DK Sonoma style requires approval before production |
| TekMultiStitch product | — | TekMultiStitch style requires approval |
| CopyFromLimbo = true | — | Explicitly flagged to hold in Limbo |

> **IsSonomaOrder** = `oCart.IsDKSonomaCarts` — at least one cart item is a DK Sonoma style.
> **IsTekMultiSitchOrder** = `oCart.IsTekMultiStitchCarts`.

---

## 2. `dbo.LimboOrders` Table

Mirrors `dbo.Orders` structure almost exactly. Key field differences:

| Field | Description |
|-------|-------------|
| `IdLimboOrder` | PK — Limbo order ID (NOT the same as `IdOrder`) |
| `Invoice` | Invoice number (same format as Orders) |
| `GoesToLimbo` | Bool — was this flagged to go to Limbo |
| `Status` | Limbo order status |
| `IsMainshell` | Whether created via MainShell or KFileProcessor |
| `IdCustomerCreditCardNumber` | CC used (if Limbo requires e-sign/CC) |
| `SelectedCCAmount` | CC amount on hold |

All other fields (CustomerName, ShipTo, Terms, SalesRep, etc.) are identical to `dbo.Orders`.

---

## 3. `dbo.LimboDetails` Table

Mirrors `dbo.OrderDetails`. Line items for a Limbo order.

Key extra fields vs. OrderDetails:
- `whyLimbo` — reason code (e.g., `7` = Sonoma)
- `isOrdConfReq` — order confirmation required
- `Tracking` — binary-encoded reason flags (from `Order_Confirmation_BinaryReason()`)

---

## 4. OrderToLimbo Flow

When `ThisOrderGoesToLimbo = true`:

```
Limbo.OrderToLimbo(order) — copies all Order fields → Limbo object
Limbo.Save()              — writes to dbo.LimboOrders
LimboDetails.Save()       — writes each cart unit to dbo.LimboDetails
(No dbo.Orders row is created yet — order is NOT in production)
```

The `Order.Invoice` is still allocated (from `MasterNumbers`), but the invoice is "pending" in Limbo.

---

## 5. Limbo Release (RunOutOfLimbo)

### Initiated by:
- Supervisor manually reviews Limbo queue in MainShell → clicks "Release"
- Automated: `Limbo.RunOutOfLimbo()` / `OrderLogic.RunOutOfLimbo()` called programmatically

### Flow:
```
Limbo.RunOutOfLimbo()
    │
    ├─ Load LimboOrder + LimboDetails
    ├─ Convert to OrderData (ThisOrderCameFromLimbo = true, OutOfLimbo = true)
    ├─ Call SaveOrder() with RunOutOfLimbo = true
    │       → Creates dbo.Orders row
    │       → Creates dbo.OrderDetails rows
    │       → Creates dbo.Productions rows (tracking numbers)
    │       → Fires NewOrderSaved consumer
    └─ Soft-delete LimboOrder (Deleted = true in dbo.LimboOrders)
```

### Key `RunOutOfLimbo` sub (`Limbo.vb` line ~620):
```vb
Public Sub RunOutOfLimbo()
    ' Loads this limbo order, calls OrderLogic.SaveOrder() with OutOfLimbo=True
    ' and ThisOrderCameFromLimbo=True
End Sub
```

---

## 6. Limbo E-Sign / Credit Card Email

For some customers (especially Retail/Sonoma), a Limbo order requires the customer to sign off via e-sign email before it can be released.

| Table | Purpose |
|-------|---------|
| `dbo.LimboEsigns` | Tracks e-sign emails sent for a Limbo order (by `IdLimbo`) |
| `dbo.LimboCcardEmails` | Tracks credit card authorization emails for Limbo |

Access via Limbo functions:
```vb
Limbo.SentEmailsDetail()      ' e-sign emails
Limbo.SentCcardEmailsDetail() ' CC auth emails
Limbo.CcardEmail_OK()         ' Returns true if CC auth email was approved
```

---

## 7. Debugging Queries

### Find all active Limbo orders for a customer
```sql
SELECT lo.IdLimboOrder, lo.Invoice, lo.InvoiceDate,
       lo.Status, lo.CustomerName, lo.GoesToLimbo,
       lo.WhoName, lo.WhoDateTime
FROM   dbo.LimboOrders lo
WHERE  lo.IdCustomer = <idcustomer>
  AND  lo.Deleted    = 0
ORDER  BY lo.InvoiceDate DESC
```

### Find Limbo line items and why-limbo reason
```sql
SELECT ld.IdLimboDetail, ld.Line, ld.Tracking AS BinaryReason,
       ld.whyLimbo, ld.isOrdConfReq,
       i.Style, ld.Qty, ld.ScheduledDate
FROM   dbo.LimboDetails ld
JOIN   dbo.Items i ON i.IdItem = ld.IdItem
WHERE  ld.IdLimboOrder = <idlimboorder>
ORDER  BY ld.Line
```

### Count current Limbo queue
```sql
SELECT COUNT(*) AS LimboCount
FROM   dbo.LimboOrders lo
WHERE  lo.Deleted = 0
```

---

## 8. Source Code Locations

| Component | Path |
|-----------|------|
| Limbo entity | `source/MainShell/KatzkinBOs/Limbo.vb` |
| Limbo detail (line items) | `source/MainShell/KatzkinBOs/LimboDetail.vb` |
| Limbo changes audit | `source/MainShell/KatzkinBOs/LimboChanges.vb` |
| Limbo → Order conversion | `source/MainShell/KatzkinBOs/LimboToOrder.vb` |
| OrderLogic.RunOutOfLimbo | `source/MainShell/KatzkinBOs/OrderLogic.vb` (~line 11900+) |
| Limbo screen (UI) | `source/MainShell/OrderEntry/OrderEntry/Limbo.cs` |

---

## 9. CSR Limbo Handling Procedures (CSR Training Manual 2017)

### Ask/AR Extension

- **Ask** (also written as `AR` or `Ask/AR`) = "Accounts Receivable hold" — order went to Limbo because the customer's AR balance is over their credit limit.
- CSR procedure:
  1. Pull up the customer in Customer Master → check current balance vs. credit limit.
  2. Contact the customer to arrange payment or get authorization from the accounting manager.
  3. Once cleared, accounting manager approves in Limbo screen → order releases automatically.
- CSR **cannot self-approve** an AR Limbo — must be accounting-team approval.

### Credit Limit (CrLim) Rule

- If `whyLimbo` contains `CrLim` or `OverCreditLimit`, the order exceeded the customer's credit limit on the account.
- Approval required: **accounting department only**.
- CSR can expedite by calling the customer to take a credit card payment or get a written promise to pay.
- After payment is received, accounting updates the credit limit or confirms the balance, then approves Limbo.

### Cutoff Timing Impact

- If a Limbo order is released **before the shipping cutoff** for the day, it ships same-day (if stock is available or production already cut).
- If released **after cutoff**, the ship date shifts to the next business day.
- CSR should communicate this to the customer proactively when approving late in the day.
- Shipping cutoffs vary by location (see `katzkin-shipping` skill for exact cutoff times per warehouse).

### Sonoma Limbo

- Sonoma is a premium program requiring special upcharge confirmation.
- Sonoma orders go to Limbo automatically until a Sonoma-authorized CSR or manager confirms the upcharge.
- CSR with Sonoma approval rights can self-approve Sonoma Limbo.

### CSR Cannot Release These Limbo Types

| `whyLimbo` Code | Approver Required |
|-----------------|-------------------|
| `CrLim` / `OverCreditLimit` | Accounting manager |
| `Ask` / `AR` | Accounting team |
| `NewAccount` | Sales manager |
| `Fraud` / `FraudFlag` | IT Security + manager |
| `Manual` (manually placed) | Original placer or manager |
