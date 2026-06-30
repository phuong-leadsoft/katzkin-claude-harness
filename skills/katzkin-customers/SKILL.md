---
name: katzkin-customers
description: "Katzkin customer types, customer master, account categories (A/B/C/D), special programs (AutoNation, Carmax, Chrysler/Mopar, Ford, Hertz, Enterprise, Retail/Consumer). Use when asking about customer, account, dealer, restyler, customer terms, payment terms, customer category, đại lý, loại khách hàng, tài khoản, A/B/C/D customer, inactive account, account on hold, customer master, Cust Mst."
metadata:
  version: "1.0.0"
  languages: "sql, vb.net, csharp"
---

# Katzkin Customers — Domain Knowledge

## Overview
Katzkin sells through two customer channels: a B2B dealer/restyler network and a B2C retail consumer flow. Wholesale dealers and special-program accounts live in MainShell's Customer Master, while retail consumers come from katzkin.com and Salesforce and are handled through a separate retail record set. Customer configuration drives pricing, ordering rules, limbo behavior, and production routing.

## Business Model at a Glance

| Segment | System of record | What it means |
|---------|------------------|---------------|
| **Wholesale dealer/restyler** | `dbo.Customers` | Main B2B account base for production, pricing, credit, and shipping |
| **Special program account** | `dbo.Customers` | Large managed accounts such as CarMax, AutoNation, Ford, Hertz, Enterprise, and Mopar |
| **Retail consumer** | `dbo.RetailCustomers` + Salesforce | End-consumer leads from katzkin.com that follow a separate retail workflow |

## Customer Categories (A/B/C/D)

| Category | Volume | Impact |
|----------|--------|--------|
| **A** | Highest volume / strategic partners | Priority scheduling, lower custom kit upcharge ($100), fastest ship dates |
| **B** | High volume | Similar to A, standard priority |
| **C** | Standard volume | Longer scheduling, higher custom upcharge ($200) |
| **D** | Low volume / new | Same as C, may have tighter credit limits |

## Payment Terms

| Term | Description |
|------|-------------|
| **Ask/AR** | Must call Accounting (x134 Virgie or x110 Lisa) for terms before processing |
| **Ask A/R I** (86) | Account INACTIVE — can tell customer if pattern exists but NO price, refer to AR to reinstate |
| **On Hold** | Cannot place orders — transfer to AR |
| **COD Cash** | Money order, certified check, cash, or credit card |
| **COD Check** | Company check |
| **Credit Card** | Must match: name of business, address, OR name of owner |
| **Net terms** | Standard credit terms (Net 30, etc.) |

## Customer Master Key Fields (F6.Cust Mst)
- Account Number — unique customer ID
- Customer Category (A/B/C/D)
- Payment Terms
- "NO TJ" flag — if checked, production NOT routed to Tijuana
- Ship-to addresses (multiple per customer)
- Special pricing flags (NewCA, NewTN, IsSpecialPricing)
- Program affiliation (AutoNation, Carmax, Mopar, etc.)

## Special Customer Programs

### Carmax
- Large auto retailer chain
- Special invoice rules: price MUST be removed from printed invoice
- Has dedicated ordering flow in OLOE
- Separate training document exists

### Mopar / Chrysler
- OEM program — Dodge/Ram/Jeep/Chrysler vehicles
- Uses dealer codes (e.g., "Southside DC 67213")
- VIN used as P.O. number for Zkintech orders
- Account number 12294 for Mopar orders
- Special invoice rules: price removed from invoice

### Ford
- OEM program
- Special invoice rules: price removed from invoice

### AutoNation
- Large dealership group
- Has dedicated ordering flow in OLOE

### Hertz / Enterprise
- Rental car companies
- Fleet orders

### Retail / Consumer
- End consumers (B2C)
- Orders come through katzkin.com → Salesforce lead → retail workflow in MainShell
- Retail consumers are not treated like wholesale AR accounts; they use their own record set and search flow
- Custom logo requests go through Karina

## Business Rules
- Wholesale is the default operating model for production and shipping.
- Retail consumers are handled separately so consumer leads do not inherit wholesale credit, pricing, or approval behavior.
- Special program accounts stay in the customer master, but their pricing and routing rules may be allowlisted and account-specific.
- Before processing an Ask/AR order, CSR must call Accounting (DO NOT transfer customer directly)
- Credit card payment: at minimum one of (business name, address, owner name) must match
- Past-dated invoice with credit card payment → give to Karina or Linda to charge manually
- Inactive accounts: can confirm if pattern exists, but cannot give price or place order
- Cash payment → give to Angelica Maciel (Accounts Payable); need change? also call Angelica

## Key Tables
- `dbo.Customers` — master customer record
- `dbo.RetailCustomers` — retail consumer records from Salesforce / web leads
- `dbo.RetailDealers` — retail helper records used by retail workflows
- `dbo.AutoAccessoryRetailStores` — retail-store subset used by auto-accessory logic
- `dbo.CustomerShipTo` — ship-to addresses per customer
- `dbo.CustomerPricing` — per-customer pricing overrides
- `dbo.Orders.IdCustomer` — links order to customer

## TODO — Needs Research
- [ ] Full list of Customer Master fields and their meanings
- [ ] Customer pricing setup (NewCA/NewTN flags, IsSpecialPricing)
- [ ] Customer auto-approve vs manual-approve workflows
- [ ] Customer inactive/reinstate process details
- [ ] Program-specific ordering rules (detailed)

## Related Skills
- `katzkin-pricing` — per-customer pricing routes
- `katzkin-limbo` — Ask/AR and CrLim limbo reasons
- `katzkin-order-entry` — customer validation during order
- `katzkin-website-funnel` — retail consumer lead flow
- `katzkin-data-model` — customer and retail table relationships
- `katzkin-integrations-map` — Salesforce / website / MainShell handoff
- `katzkin-billing` — payment processing, AR/AP
