---
name: katzkin-shipping
description: "Katzkin shipping, ship dates, FedEx labels, freight, packing lists, ship-via codes, cutoff times, Will Call. Use when asking about shipping, ship date, giao hàng, vận chuyển, FedEx, tracking (courier), California On, Goldenstate, transit time, packing slip, ship from location, ship-to, cutoff time, ABCD customer ship schedule, tàu hàng, lịch ship."
metadata:
  version: "1.0.0"
  languages: "sql, vb.net, csharp"
---

# Katzkin Shipping — Domain Knowledge

## Overview
Katzkin ships finished leather kits from multiple regional warehouses to dealers/customers across the US and Canada. Ship scheduling is determined by customer category (A/B/C/D), pattern manufacturing location (CA/TJ), warehouse stock availability, and daily production capacity limits.

## Key Business Rules

### Ship Date Scheduling
- Daily production load is system-determined, with **extra spots on whiteboard** — CSRs must not exceed whiteboard numbers
- During busy season, Montebello (CA) fills up first → overflow goes to Tijuana (TJ)
- To check if pattern is made in TJ: F7 Bible → type pattern → F11 Bible Details → check TJ checkbox
- To check if customer allowed TJ production: F2 → Ord Oview → F6.Cust Mst → check "NO TJ" box (if checked = NOT allowed for TJ)

### Cutoff Times
| Location | Cutoff | Impact |
|----------|--------|--------|
| Raw material orders | 1:30 PM | Orders after cutoff processed next day |
| Stock order pull (Limbo release) | ~12:45 PM | If released after cutoff, ship date auto-changes |
| Warehouse shipping | Varies by location (see `Locations.CutOffTime`) | |

### Ship-From Location Selection
- Consider shipping time to customer destination
- Add one day if cutoff time is missed
- System determines optimal ship-from based on stock availability + proximity

### Will Call Orders
- Customer picks up kit at warehouse (no shipping)
- CSR runs daily "WILL CALL" report: MNGR Tab → WILL CALLS → select location (CA) → Print
- Print invoice, customer signs 2 copies (1 for AP, 1 for customer to give shipping dept)
- Stamps: Cash / Check / Received on Account depending on terms
- Carmax/Mopar/Ford invoices: REMOVE price from invoice before giving to customer

## Carriers & Tracking
- **FedEx**: Primary carrier, integrated via FedexIo service (`/source/FedexIo`)
- In Lookup Tracking, the **Delivery Date** field is FedEx-only carrier arrival data. It comes from the carrier response, not from `ShipDate`, so CSRs should use it when answering "when will it arrive?" questions.
- For **UPS**, the same screen slot is reused for **Transportation** charges instead of an ETA. That legacy layout means the label changes by carrier, and users should not treat UPS values as a delivery date.
- **DK Air**: Special ship-via used by Sonoma orders. Treat it as a Sonoma/direct-ship flow rather than a normal warehouse carrier run.
- Sonoma rows are typically tagged `IsSonoma = 1` and may use `IdLocation = 20` while the order is handled through the DK program.
- **California On (CalifOn)** / **Goldenstate**: Regional carrier — tracking requires: copy tracking number from top of website → paste into "Package Tracking" field → click Go
- **Scan to Print**: On-demand single-tracking route for shipping staff — it queues one packing-list job through PrintManager, and the same accepted print can still fork a separate shipping-label job when the site routing calls for it.
- Tracking lookup: F2 → ADV. Search → search by any field → click Katzkin tracking number → opens courier website

## Package Dimensions

FedEx and UPS shipment records include box measurements used for dimensional weight and label troubleshooting.

| Field | Meaning |
|-------|---------|
| Length | Package length from the carrier shipment row. |
| Width | Package width from the carrier shipment row. |
| Height | Package height from the carrier shipment row. |
| Weight | Carrier-reported shipment weight. |

- These values are displayed read-only in Lookup Tracking.
- Length is a box dimension, not a product or vehicle-part length.
- If a dimension is missing or wrong, support must correct the shipment setup upstream; the lookup screen is not the place to edit it.
- When a shipment is split into multiple parcels, the support view may only show the first carrier row returned.

## Key Tables
- `dbo.Orders` — `ShipDate`, `ShipVia`, `IdShipTo`, `IdLocation` (ship-from)
- `dbo.Productions` — `FedExTrackingNo`, `ShipDate`, `DateShipped`
- `dbo.Locations` — `CutOffTime`, `LocationType`
- `dbo.ShipVia` — carrier codes

## Gotchas / Edge Cases
- Releasing stock orders from Limbo after 12:45 PM auto-changes ship date — verify with customer
- "NO TJ" flag on customer master overrides system assignment even if TJ has capacity
- Will Call for Carmax/Mopar/Ford must always hide price on invoice
- California On/Goldenstate tracking requires extra manual step (copy-paste to different field)

## TODO — Needs Research
- [ ] Ship-via code mappings (what each code means)
- [ ] FedexIo integration flow (label printing, webhook callbacks)
- [ ] Freight calculation logic
- [ ] Canadian shipping specifics
- [ ] Transit time matrix by location pair

## Related Skills
- `katzkin-locations` — warehouse IDs and locations
- `katzkin-order-entry` — order placement including ship date
- `katzkin-limbo` — cutoff time interaction
- `katzkin-inventory` — stock availability affects ship-from
