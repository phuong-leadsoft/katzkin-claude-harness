---
name: katzkin-mainshell-order-return
description: "Overview index for the Katzkin MainShell order and return domain. Use when asking for an overview of the full order lifecycle in MainShell, or to navigate to the specific sub-skill for order entry, Limbo, return authorization, credit memo, or rework. For detailed domain knowledge, use the focused sub-skills listed below."
metadata:
  version: "2.0.0"
  languages: "vb.net, csharp, sql"
---

# Katzkin MainShell — Order & Return Process: Skill Index

> This is a **navigation index**. For detailed knowledge, go to the focused skill for each domain.

## Skill Map

| Domain | Skill Name | When to Use |
|--------|-----------|-------------|
| Creating / editing orders | `katzkin-order-entry` | How new orders are created, OrderData modes, F-screens, special customer validation, SaveOrder flow |
| Limbo (held orders) | `katzkin-limbo` | Why orders go to Limbo, whyLimbo codes, LimboOrders/LimboDetails tables, how to release (RunOutOfLimbo) |
| Return Authorization | `katzkin-return-authorization` | RA lifecycle, dbo.RAs fields, RA number format, KatScanner receive, XShip, CreditAction |
| Credit Memos | `katzkin-credit-memo` | dbo.CreditMemos fields, open/closed status, CAD currency, CanCancelOrder, HasCreditMemo |
| Reworks | `katzkin-rework` | Internal factory rework (kit remade, no customer return), dbo.Reworks, KatScanner scan |

## Related Cross-Domain Skills

| Skill | Connection |
|-------|-----------|
| `katzkin-order` | dbo.Orders / dbo.OrderDetails schema |
| `katzkin-tracking` | dbo.Productions tracking numbers |
| `katzkin-pricing` | Kit price calculation |
| `katzkin-kit-types` | Style and kit classification |
| `katzkin-manufacturing` | Production floor flow |
| `dk-po` | DK (Malaysia subsidiary) purchase orders |

---

## High-Level Lifecycle

```
Customer places order
    │
    ▼
[katzkin-order-entry] → OrderLogic.SaveOrder()
    │
    ├─ Goes to LIMBO [katzkin-limbo]  ← unapproved / Sonoma / TekMultiStitch
    │      └─ Released → production
    └─ Goes directly to production
           │
           ▼
        dbo.Orders + dbo.Productions (tracking numbers)
           │
           ▼
     Kit manufactured, shipped
           │
           ▼
     Dealer receives kit
           │
           ├─ Issue found → RA created [katzkin-return-authorization]
           │       └─ Kit received → CreditAction → Credit Memo [katzkin-credit-memo]
           │                                      → XShip (replacement order)
           └─ Factory defect found → Rework [katzkin-rework]
```

