---
name: katzkin-oloe
description: "OLOE (Online Order Entry) / Koloe wholesale dealer portal. Use when asking about OLOE, Koloe, KoloeNew, online ordering, dealer portal, wholesale ordering, dealer đặt hàng online, web order, cart, order confirmation, OLOE price list, ItemPrices, OLOE→MainShell sync, dealer login, order submission."
metadata:
  version: "1.0.0"
  languages: "sql, vb.net, asp.net"
---

# OLOE (Online Order Entry) — Domain Knowledge

## Overview
OLOE (internally "Koloe") is the web-based portal where wholesale dealers place orders for Katzkin leather kits. Located at `/source/Koloe/KoloeNew` (ASP.NET VB.NET). It's the primary B2B order channel — dealers browse available patterns for vehicles, configure options, check pricing, add to cart, and submit orders that sync to MainShell for production.

## Architecture
- **Source**: `/source/Koloe/KoloeNew` — ASP.NET WebForms + VB.NET
- **Old version**: `/source/Koloe/Koloe` — deprecated, replaced by KoloeNew
- **KatScanner**: `/source/Koloe/KatScanner` — barcode scanning (warehouse)
- **KatReceive**: `/source/Koloe/KatReceive` — receiving/shipping
- **ControlPanel**: `/source/Koloe/ControlPanel` — internal admin

## Key Modules (sub-folders in KoloeNew)
- **AutoNation/** — AutoNation-specific ordering flow
- **Carmax/** — Carmax-specific ordering flow
- **Chrysler/** — Chrysler/Mopar ordering flow
- **Enterprise/** — Enterprise rental car ordering
- **Hertz/** — Hertz rental car ordering
- **Mopar/** — Mopar program ordering
- **Retail/** — Retail/consumer order flow
- **DK/** — DK (Malaysia) style ordering integration

## Order Flow (Dealer Perspective)
1. Dealer logs in with account credentials
2. Selects vehicle (Year/Make/Model/Trim)
3. System shows available patterns and options
4. Dealer configures kit: color, leather content, stitching, logos, accessories
5. Pricing displayed per `ItemPrices` table (NewRegular/NewDeluxe columns)
6. Add to cart → submit order
7. Order syncs to MainShell → enters production pipeline

## OLOE Pricing (ItemPrices Table)
- Price list maintained in `dbo.ItemPrices`
- Key columns: `NewRegular`, `NewDeluxe` — per-style pricing
- Price list downloadable from Customer Account page → Tab #2
- Separate from MainShell internal pricing (customer-specific pricing overrides)

## VIS Code Integration
- Customer provides VIS code from Visualizer site
- OLOE looks up pattern → if VIS code matches, auto-populates all options
- If VIS code not found for pattern → CSR enters options manually
- MNGR Tab → Find → enter VIS code to see all available patterns for that design

## Key Business Rules
- OLOE orders sync to MainShell (dbo.Orders) — not independent
- Customer must have active account and valid terms
- Pricing shown in OLOE = what's in ItemPrices, not MainShell internal pricing
- Special programs (Carmax, AutoNation, etc.) have separate order entry flows

## Key Tables
- `dbo.ItemPrices` — OLOE price list per style
- `dbo.Orders` — synced from OLOE submission
- `dbo.Customers` — account validation
- OLOE has its own DB tables for cart/session state (within KoloeNew)

## TODO — Needs Research
- [ ] OLOE→MainShell sync mechanism (real-time vs batch?)
- [ ] OLOE authentication/session management
- [ ] VIS code lookup stored procedure
- [ ] OLOE admin features (ControlPanel)
- [ ] Price list update process (how ItemPrices gets updated)
- [ ] OLOE-specific validation rules vs MainShell rules

## Related Skills
- `katzkin-order-entry` — MainShell order entry (the destination of OLOE orders)
- `katzkin-pricing` — how prices are calculated
- `katzkin-customers` — customer accounts and programs
- `katzkin-kit-types` — leather content, seat configs
