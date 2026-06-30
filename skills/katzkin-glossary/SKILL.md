---
name: katzkin-glossary
description: "Katzkin terminology and abbreviations dictionary. Use when encountering unknown terms like LIOF, KPR, DK, OLOE, VIS, BARP, R4D, Ask/AR, COD, TJ, DInv, F7 Bible, YMM, CSR, RA, CVR, P2CH02, PBI, or any domain abbreviation. Covers both system terminology and automotive/industry terms."
metadata:
  version: "1.0.0"
  languages: "sql, vb.net, csharp"
---

# Katzkin Glossary — Domain Terminology

## Overview
Katzkin has ~20 years of accumulated terminology from automotive industry, ERP development, and internal jargon. This glossary enables AI to decode abbreviations and understand domain-specific language used in code, ADO, emails, and conversations.

## System / ERP Terms

| Term | Meaning |
|------|---------|
| **MainShell** | Primary ERP desktop application (WinForm, C#/VB.NET) |
| **OLOE / Koloe** | Online Order Entry — wholesale dealer portal (ASP.NET) |
| **VIS** | Visualizer — online design tool for customers to preview interiors |
| **VIS Code** | A design code from the visualizer that encodes all kit options (colors, perf, piping, logos) |
| **F2 Screen** | Order entry screen in MainShell |
| **F3 Screen** | Order details screen |
| **F7 Bible** | Pattern/style reference database screen in MainShell |
| **F11 Bible Details** | Detailed pattern info including TJ manufacturing flag |
| **R4D** | Request For Delete — cancellation request for in-production kit (Blue=pending, Green=approved, Red=denied) |
| **BARP** | Special custom order indicator — requires line art attached |
| **DInv** | Dealer-inventory / regional warehouse processing rows (CAI, TNI, CTI, etc.); not the DK Malaysia factory |
| **PBI** | Product Backlog Item (ADO work item type) |
| **ADO** | Azure DevOps — task/work item tracking system |

## Pricing / Financial Terms

| Term | Meaning |
|------|---------|
| **KPR** | Katzkin Price Route — Regular pricing code |
| **KRD** | Katzkin Regular-Deluxe pricing route |
| **KDD** | Katzkin Deluxe-Deluxe pricing route |
| **DKD** | DK Deluxe pricing route |
| **DED** | DK Enhanced Deluxe pricing route |
| **Ask/AR** (or Ask A/R) | Account needs terms verification from Accounting before order can proceed |
| **Ask A/R I** (86 of Ask A/R I) | Account is inactive — no pricing shown, refer to AR to reinstate |
| **COD Cash** | Payment by money order, certified check, cash, or credit card |
| **COD Check** | Payment by company check |
| **CrLim** | Credit Limit — limbo reason when customer near their credit limit |
| **Leather Sales** | Daily Activity revenue bucket for `*HIDE` sales. Shipping is included, and the bucket is removed when the report calculates Interiors Sales. |
| **Interiors Sales** | Remaining interior revenue after Leather Sales and other report deductions are removed. |
| **On Hold** | Account suspended — cannot place orders, transfer to AR |

## Manufacturing / Production Terms

| Term | Meaning |
|------|---------|
| **CA** | California production family — default/fallback routing |
| **Tracking** | Katzkin internal production tracking number (integer, NOT FedEx/UPS) |
| **DK** | DK Schweizer — manufacturing partner in Malaysia (acquired 2004). Factory-inspired kits produced in volume and stored in inventory. Lower pricing than Katzkin. Part# format: L## (3rd char is a number) |
| **DKZ** | DK-style kit manufactured in **Mexico** (NOT Malaysia). Same inventory-stocked model and lower pricing as DK. Part# = same DK format (L##) but with **"Z" at end**. `Productions.Dkz` column stores the suffix (e.g., `"DK3Z"`) |
| **DK Air** | Special ship-via used by Sonoma direct-ship orders |
| **Sonoma** | DK direct-ship/order program for select styles |
| **Zkintech** | Earlier/brand name for TekStitch interiors — a custom pattern-stitching technology. Distinct from DKZ (which is a manufacturing location variant, not a stitching product). |
| **TJ** | Tijuana — Katzkin's Mexico manufacturing facility (Katzkin-brand production, NOT DKZ) |
| **EN** | Ensenada — Katzkin Mexico manufacturing family |
| **CELL / TENN / CONN** | California / Tennessee / Connecticut warehouse location codes |
| **Cut-off time** | 1:30 PM for raw material orders; ~12:45 PM for stock order pull |
| **RA** | Return Authorization — process for returning/exchanging defective kits |
| **Rework** | Kit sent back to production floor for correction (not full return) |
| **Will Call** | Customer picks up order at warehouse instead of shipping |

> ⚠️ **Conflict note:** older shorthand sometimes used DInv loosely as "DK inventory". The warehouse docs now use DInv for dealer-inventory / regional processing rows, which is a different concept from the DK factory in Malaysia.

> **Program note**: Sonoma is not a separate manufacturing origin. It is a DK order/program flag layered on top of the DK style and ship-via rules.

## Kit / Product Terms

| Term | Meaning |
|------|---------|
| **LIOF** | Leather Insert Only Front (leather content type) |
| **LIOAR** | Leather Insert Only All Rows |
| **LIOFM / AVR** | Specific leather content configurations |
| **AVRR** | All-Vinyl Rear Row |
| **TekStitch** | Katzkin's custom designer stitching (pattern designs on seating surface). `$75/row` upcharge. Patterns end in "X". |
| **Zkintech** | Brand/earlier name for TekStitch-style orders processed through DK Malaysia. See `Zkintech` in Manufacturing terms above. |
| **Two-tone** | Interior with two different colors (wrap + insert) |
| **Perforation** | Perforated leather on seat surfaces (for ventilation/aesthetics) |
| **Piping** | Decorative cord trim along seams ($50 upcharge, perimeter only) |
| **Exotic** | Premium materials: Suede, Barracuda, Outlaw — restricted placement rules |

## Raw Material Codes (Style field in orders)

| Code | Material |
|------|----------|
| `*HIDE` | Leather — feeds the Leather Sales bucket in Daily Activity |
| `*VINYL` | Vinyl |
| `*SUEDEZKIN` | Suede |
| `*TUSCANYL` | Tuscany Leather |
| `*TUSCANYV` | Tuscany Vinyl |
| `*MAJILITE` | Majilite material |
| `*CUDA` | Barracuda material |
| `*EXLEATHER2` | Bayou leather |
| `*EXLEATHER` | Aussie Black, Everglades, Outlaw exotic leathers |
| `*KAMO` | Kamo (Real Tree) camouflage |

## Automotive Terms

| Term | Meaning |
|------|---------|
| **YMM** | Year-Make-Model — the standard vehicle identification |
| **Make** | Car brand (Ford, Chevy, Toyota, Honda...) |
| **Model** | Vehicle name (F150, Camry, Accord...) |
| **Trim** | Feature level (DX, LX, XLT, Lariat, Platinum...) |
| **Quad Cab** | Ram 4-door, rear doors slightly smaller, no rear armrest |
| **Crew Cab** | 4 full-size doors, all same size |
| **Mega Cab** | Largest Ram cab, 4 full doors, with rear armrest |
| **Slip Cover** | Cloth-back seat cover (vs. Open Back = hard plastic back) |
| **Child Tethers** | Anchor points for child seats |

## Katzkin vs DK vs DKZ — Quick Reference

| | Katzkin | DK | DKZ |
|--|---------|----|----|
| **Description** | Made-to-order, typically customized | Factory-inspired, produced in volume, stored in inventory | Same as DK, but made in Mexico |
| **Finished Inventory?** | Usually NO (made to order) | YES | YES |
| **Pricing** | Premium | Lower | Lower (same as DK) |
| **Where Made** | USA or Mexico (TJ — Katzkin brand) | Malaysia | Mexico |
| **Part# Format** | 3rd digit is a **letter** (L#L new, LLL old) | 3rd digit is a **number** (L##) | Same as DK (L##) + **"Z" at end** |
| **DB flag** | `IsDKStyle = 0` | `IsDKStyle = 1` | `IsDKStyle = 1`, `Dkz` column has suffix |

> **Key distinction**: DKZ = DK-format kit manufactured in Mexico (not Malaysia). The `Productions.Dkz` column stores the DK variant suffix (e.g., `"DK3"`, blank for non-DK). DKZ ≠ Zkintech (Zkintech is a stitching technology, not a manufacturing location).

> **Program note**: Sonoma is not a separate manufacturing origin. It is a DK order/program flag layered on top of the DK style and ship-via rules.

## Pattern Number Format
Katzkin pattern = 6 characters: `[2-char year][2-char make][2-char vehicle type]`

Example: `P2CH02` = P2 (year code) + CH (Chevy) + 02 (Truck/Silverado)

TekStitch patterns end in "X" (e.g., if base is `P2CH02`, TekStitch is `P2CH0X`)

## Customer Categories (A/B/C/D)

| Category | Description | Ship date impact |
|----------|-------------|-----------------|
| **A** | Large volume, priority dealers | Fastest scheduling, custom kit upcharge $100 |
| **B** | Regular high-volume | Same as A for most purposes |
| **C** | Standard dealers | Longer scheduling, custom kit upcharge $200 |
| **D** | Low-volume / new accounts | Same as C |

## Heater Product Codes

| Code | Description |
|------|-------------|
| `*Heaterres` | Small heaters (cannot be cut) |
| `*HeaterCf2` | Large heaters (can be cut) |
| **Degreez** | Brand name for seat heating/cooling system |

## Related Skills
- `katzkin-pricing` — pricing routes and calculation
- `katzkin-kit-types` — leather content, seat config details
- `katzkin-locations` — warehouse location IDs
- `katzkin-limbo` — limbo reasons including CrLim, Ask/AR
- `katzkin-order-entry` — F2/F3 screens, order flow
