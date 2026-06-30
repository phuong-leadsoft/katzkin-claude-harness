---
name: katzkin-credit-memo
description: "Domain knowledge for Katzkin credit memos and WOFF write-offs. Use when asking about credit memo, refund, write-off, dbo.CreditMemos, CreditCode, AFCO, Videx, credit action, tín dụng, hoàn tiền, ghi nhận công nợ, credit memo là gì, cấp credit, hủy đơn, open credit memo, closed credit memo, CreditMemos.Status, SearchCriteria, foreign currency CAD, Canadian order credit, CanCancelOrder, HasCreditMemo, AccountingService."
metadata:
  version: "1.0.0"
  languages: "vb.net, csharp, sql"
---

# Katzkin Credit Memo — Domain Knowledge

## Overview

A **Credit Memo** is a financial record in Katzkin that reduces a customer's account balance. Credit memos are issued:
- As part of a **Return Authorization (RA)** — when a kit is returned
- Manually by accounting for billing adjustments
- Automatically triggered within certain programs (Retail, AutoNation)

Credit memos live in `dbo.CreditMemos`.

Write-offs are a special cleanup path that also uses `dbo.CreditMemos`, but they are posted as `CreditCode = 'WOFF'` so Finance can distinguish loss recognition from a normal customer credit or refund. A write-off closes an open receivable balance and usually carries a reconciliation record back to the source invoice or memo.

**→ Related skills:**
- `katzkin-return-authorization` — RA is the most common trigger for a credit memo
- `katzkin-order-entry` — `CanCancelOrder()` checks if a credit memo exists
- `katzkin-order` — `dbo.Orders` and order invoice tying
- `katzkin-pricing` — pricing basis for credit calculations

---

## 1. `dbo.CreditMemos` Table Fields

Class: `source/MainShell/KatzkinBOs/CreditMemo.vb` (class name: `CreditMemos`)

### Identity & Reference

| Field | Type | Description |
|-------|------|-------------|
| `IdCreditMemo` | int | PK — credit memo ID |
| `Invoice` | varchar | Invoice number of the **source order** (FK → `Orders.Invoice`) |
| `AFCO` | int | Account for (customer code or account number) |
| `IdCustomer` | int | FK → `Customers` |
| `IdRetailCustomer` | int? | FK → `RetailCustomers` — nullable (used when retail customer is endpoint) |
| `OrdDate` | datetime | Date of the original order (copied at memo creation) |
| `IdCreditMemoItem` | int? | FK → credit memo item — nullable |
| `IdPart` | int? | FK → `Parts` — specific kit piece — nullable |

### Credit Detail

| Field | Type | Description |
|-------|------|-------------|
| `Problem` | varchar | Description of the issue / reason for credit |
| `Qty` | int | Quantity credited |
| `CreditCode` | int | FK → `dbo.CreditCodes` — category of credit action |
| `CheckNumber` | varchar | Check number if refund by check |
| `Message` | varchar | Internal note / message on credit memo |
| `Action` | varchar | Action description |
| `ApplyToInventory` | bit | Whether to apply the credit toward new inventory |
| `SF` | bit | SalesForce flag — synced to SF |
| `Cost` | money | Cost of the credited item |
| `Price` | money | Original sale price |
| `Credit` | money | Credit amount authorized |
| `Sale` | money | USD sale amount credited |
| `ShippingCharges` | money | USD shipping charges credited |

### Payment Tracking

| Field | Type | Description |
|-------|------|-------------|
| `DatePaid` | datetime? | Date the credit was applied/paid — nullable |
| `AmountPaid` | money | Amount actually paid out |
| `Videx` | bit? | Videography exchange flag — nullable. Used for Videx program orders |

### Canadian CAD Currency Fields

| Field | Type | Description |
|-------|------|-------------|
| `CurrencyIsoCode` | varchar | ISO code: `USD` or `CAD` |
| `ExchangeRate` | float | Exchange rate at time of credit |
| `FSale` | money | CAD foreign-currency sale amount |
| `FShippingCharges` | money | CAD foreign-currency ShippingCharges |
| `FAmountPaid` | money | CAD foreign-currency AmountPaid |

### Admin Fields

| Field | Type | Description |
|-------|------|-------------|
| `Printed` | bit | Whether the memo has been printed to PDF |

---

## 2. `GetTotalAmount()` Property

```vb
Public ReadOnly Property GetTotalAmount() As Decimal
    Get
        If Me.CurrencyIsoCode = "CAD" Then
            Return FSale + FShippingCharges
        Else
            Return Sale + ShippingCharges
        End If
    End Get
End Property
```

---

## 3. `Status` Enum

| Value | Meaning |
|-------|---------|
| `Open = 1` | Credit memo issued but **not yet applied** to an invoice / not paid |
| `Closed = 2` | Credit memo has been **applied and paid** (`DatePaid` is set, `AmountPaid > 0`) |
| `All = 3` | Used in queries to return both Open and Closed |

---

## 4. `SearchCriteria` Enum

Used for searching in the Credit Memo screen:

| Value | Search by |
|-------|-----------|
| `Invoice = 1` | Source invoice number |
| `OrdDate = 2` | Order date range |
| `CustCode = 3` | Customer code |
| `RefTracking = 4` | Reference tracking number |
| `CustName = 5` | Customer name |

---

## 5. Cancellation Guard: `CanCancelOrder()`

Located in `OrderDetail.vb`. Returns `true` (order **can** be cancelled) only when:

1. `Orders.Printed = 0` — order hasn't been printed/committed to production
2. `CreditMemos for this order = 0` — no credit memos have been issued for any line item on this order
3. `HasCreditMemo() = false` for the specific `OrderDetail` line

```sql
-- Check if any credit memo blocks cancellation
SELECT TOP 1 cm.IdCreditMemo
FROM   dbo.CreditMemos cm
WHERE  cm.Invoice = '<invoice>'
```

---

## 6. `HasCreditMemo()` — On OrderDetail

```vb
Public Function HasCreditMemo() As Boolean
    Return CreditMemos.HasByInvoiceAndLine(Me.Invoice, Me.Line)
End Function
```

Used anywhere the system needs to prevent modification of a line that already has a credit.

---

## 7. Net Positive Refund Guard (PBI #2719)

When issuing a credit as part of an RA, the system checks:

```
refundAmount = (original order line amount) - (sum of all existing credits for same tracking)
If refundAmount <= 0 THEN block credit issuance → "Credit already fully issued"
```

This prevents double-crediting in bulk RA scenarios.

---

## 8. DBF Sync Removal (PBI #6922)

In a prior version, `CreditMemo.Save()` also wrote to FoxPro `.dbf` files for legacy accounting. Per PBI #6922, all DBF sync code was commented out. Credit memos now live only in SQL Server.

---

## 9. Related Tables

| Table | Purpose |
|-------|---------|
| `dbo.CreditCodes` | Lookup: categories of credit reason (FK `CreditCode`) |
| `dbo.CreditMemoItems` | Sub-items tied to a credit memo (FK `IdCreditMemoItem`) |
| `dbo.CreditActions` | Lookup for RA credit action types (used at RA level, not memo level) |
| `dbo.Reconciliations` | Links a write-off or credit back to the source invoice/memo |
| `dbo.DailyActivityReport` | Receivable close snapshot that includes write-off totals |

---

## 10. Debugging Queries

### Find all credit memos for an invoice
```sql
SELECT cm.IdCreditMemo, cm.Invoice, cm.OrdDate,
       cm.Sale, cm.ShippingCharges, cm.Credit,
       cm.AmountPaid, cm.DatePaid,
       cm.CurrencyIsoCode, cm.FSale,
       cc.Description AS CreditCode,
       cm.Videx, cm.AFCO, cm.Problem, cm.Printed
FROM   dbo.CreditMemos cm
LEFT   JOIN dbo.CreditCodes cc ON cc.IdCreditCode = cm.CreditCode
WHERE  cm.Invoice = '<invoice>'
ORDER  BY cm.OrdDate DESC
```

### Find all open credit memos for a customer
```sql
SELECT cm.IdCreditMemo, cm.Invoice, cm.Sale, cm.Credit,
       cm.AmountPaid, cm.DatePaid, cm.Problem
FROM   dbo.CreditMemos cm
WHERE  cm.IdCustomer = <idcustomer>
  AND  cm.DatePaid   IS NULL
ORDER  BY cm.OrdDate DESC
```

### Total credit exposure per customer
```sql
SELECT cm.IdCustomer,
       SUM(cm.Sale) AS TotalCreditSale,
       SUM(cm.AmountPaid) AS TotalPaid,
       SUM(cm.Sale) - SUM(cm.AmountPaid) AS BalanceDue
FROM   dbo.CreditMemos cm
WHERE  cm.DatePaid IS NULL
GROUP  BY cm.IdCustomer
ORDER  BY BalanceDue DESC
```

---

## 11. Source Code Locations

| Component | Path |
|-----------|------|
| Credit memo entity | `source/MainShell/KatzkinBOs/CreditMemo.vb` |
| Credit codes lookup | `source/MainShell/KatzkinBOs/CreditCode.vb` |
| Credit memo item | `source/MainShell/KatzkinBOs/CreditMemoItem.vb` |
| HasCreditMemo check | `source/MainShell/KatzkinBOs/OrderDetail.vb` |
| Accounting service | `source/MainShell/KatzkinBOs/Services/AccountingService.vb` |
| Credit memo screen (UI) | `source/MainShell/OrderEntry/OrderEntry/CreditMemos.cs` |
