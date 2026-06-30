---
name: katzkin-billing
description: "Katzkin billing, invoicing, payment processing, accounts receivable/payable, write-offs, daily activity, begin A/R, credit cards, payment terms. Use when asking about billing, invoice, payment, AR, AP, accounts receivable, accounts payable, write-offs, credit card, thanh toán, hóa đơn, công nợ, payment terms, COD, charging credit card, manual charge, past-dated invoice."
metadata:
  version: "1.0.0"
  languages: "sql, vb.net, csharp"
---

# Katzkin Billing — Domain Knowledge

## Overview
Katzkin's billing process spans from order invoice generation through payment collection, aging, and AR management. The Accounting department (extension 816) handles billing questions, credit cards, and payment processing.

## Accounting Department
- **Hunt Group extension**: 816
- **Closes at**: 3 PM
- **Handles**: Credit cards, invoices, accounts receivable, payments
- **Key contacts**: Virgie (x134), Lisa (x110) — account terms/reinstatement
- **Key contact**: Angelica Maciel — cash/check handling, change
- **Key contact**: Karina/Linda — manual credit card charges for past-dated invoices

## Invoice Flow
1. Order placed (OLOE or MainShell)
2. Kit produced and shipped
3. Invoice generated (tied to order/tracking)
4. Invoice printed:
   - Standard: includes price
   - Carmax/Mopar/Ford: price REMOVED from printed copy
5. Payment collected per customer terms

## Daily Activity / Begin A/R
- Begin A/R is the opening receivables balance shown in the Daily Activity Report for a selected business day, month, and year.
- MainShell calculates the value when the report is built, stores it in `dbo.DailyActivityReport`, and later displays the stored result on the detail view.
- The report treats Begin A/R as a reconciliation control, not a user-entered amount.
- If the opening balance chain breaks from one day to the next, Finance and support rerun the report from the first affected date so the close stays trustworthy.
- Day, month, and year opening balances are separate values and are calculated independently.
- Total Kits Sold is the matching production-volume line in Daily Activity. It counts kits, not dollars, so it should be read as a unit total rather than a sales amount.

## Write-Offs
- Write-offs are a deliberate AR cleanup action for balances Finance has approved to remove from open receivables.
- Users first review open invoice or memo balances, then post the selected items as write-offs; the posting creates a dedicated `WOFF` credit memo plus a reconciliation entry back to the source document.
- Write-offs are not the same as refunds or ordinary credits. They reduce ending AR and flow into the Daily Activity / Begin A/R close numbers.
- Use write-offs when the business has decided the balance is uncollectible or should no longer remain in the aging queue.

## Payment Terms (from Customer Master)

| Term | Collection Method |
|------|-------------------|
| Ask/AR | Call Accounting for terms first — DO NOT process until terms confirmed |
| COD Cash | Money order, certified check, cash, or credit card at pickup |
| COD Check | Company check at pickup |
| Credit Card | Must verify: name of business OR address OR name of owner matches |
| Net 30/60 | Standard credit terms — invoice and collect later |
| On Hold | CANNOT place orders — account issue, transfer to AR |

## Credit Card Rules
- Credit card name must match ONE of:
  - Name of business on account
  - Address on file
  - Name of owner
- Past-dated invoices (COD terms, customer wants to pay by CC): give invoice to **Karina or Linda** for manual charge
- Esign flow handles CC authorization for certain order types

## Will Call Payment
- Cash → give to Angelica Maciel (AP), need change? also call Angelica
- Checks → give to Accounts Payable with invoice copy
- Credit Card (past-dated) → Karina/Linda for manual processing

## Key Tables
- `dbo.Orders` — AmountPaid, TotalPrice, PaymentMethod, Terms
- `dbo.Customers` — Terms, CreditLimit
- `dbo.CreditMemos` — refunds/credits issued
- `dbo.DailyActivityReport` — stored Daily Activity snapshot, including Begin A/R and the internal/external error flags

## TODO — Needs Research
- [ ] Invoice number generation logic
- [ ] Aging report structure and thresholds
- [ ] AR/AP integration with MainShell
- [ ] ESign credit card authorization flow
- [ ] Payment gateway(s) used
- [ ] Canadian billing (CAD currency handling)
- [ ] Credit limit checking logic (CrLim limbo trigger threshold)

## Related Skills
- `katzkin-customers` — payment terms per customer
- `katzkin-credit-memo` — refunds, credits, and `WOFF` write-off cleanup
- `katzkin-limbo` — Ask/AR and CrLim limbo reasons
- `katzkin-order-entry` — order total calculation
