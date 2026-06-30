---
name: katzkin-pricing
description: "Domain knowledge for Katzkin pricing engine and price configuration. Covers price route codes (KPR/KRD/KDD/DKD/DED), new vs legacy pricing algorithms, per-customer NewCA/NewTN pricing fields, system-wide price increases, upcharges (two-tone, exotic, Tuscany, Sonoma, perforation, TekStitch, etc.), promo pricing, DK pricing tables, Customer Master pricing setup, OLOE price list (ItemPrices table, NewRegular/NewDeluxe), Options and Accessories pricing, and OLOE pricing. Use when investigating giá bán, price calculation, wrong order price, upcharge not applied, discount, EndBy cap, promo price discrepancy, MS Pricing, OLOE price list update, ItemPrices, GlobalLibrary pricing, or configuring pricing in Customer Master."
metadata:
  version: "1.2.0"
  languages: "sql, vb.net"
---

# Katzkin Pricing — Domain Knowledge

## Overview

Katzkin has a **multi-layer, customer-specific pricing engine** implemented primarily in:
- **`source/MainShell/KatzkinBOs/GlobalLibrary.vb`** — core `PCDefault()` function and all sub-calculators
- **`source/Koloe/KoloeNew/App_Code/Cart.vb`** and `OrderSaving.vb` — OLOE (online order) pricing

The engine supports two modes: **legacy algorithm** (pre-2021) and **new algorithm** (post-2021 per PBI #1653). Most active customers now use the new algorithm.

MainShell calculates live order prices from customer setup, system defaults, and promo rules. OLOE/Koloe follows its own `ItemPrices` list and option-adjustment path, so the same style can price differently on each surface.

---

## Price Route Codes

Every order line is labeled with a route code indicating how the price was determined:

| Code | Meaning |
|------|---------|
| `KPR` | Katzkin Promo Pricing — promo table had a lower price |
| `DPR` | DK Promo Pricing — DK promo table had a lower price |
| `KRD` | Katzkin Regular Discount — standard new-algorithm regular price |
| `KDD` | Katzkin Deluxe Discount — standard new-algorithm deluxe price |
| `DKD` | DK Deluxe — new-algorithm DK-specific pricing |
| `DED` | DK Deluxe tier-2 (quantity-based) |

---

## New Pricing Algorithm (Post-2021, PBI #1653)

### Goal
Eliminate the old complex per-customer calculations. Replace with **direct input prices** stored on each customer record.

### When New Pricing Applies

Conditions for `useNewPricing = true` (from `PCDefault_IsDKStyle` / `PCDefault_DiscountableIsNotDKStyle`):
- Customer `IsSpecialPricing = false`
- Style `StyleDiscountable = true` OR seat configuration > CompleteInterior
- Direct customer prices (`NewCAxRows` or `NewTNxRows`) are populated

### New Customer Pricing Fields (`Customers` table)

**Katzkin (CA) Regular new pricing:**

| Field | Description |
|-------|-------------|
| `NewCA1RowRegularPrice` | 1-row regular kit price |
| `NewCA15RowsRegularPrice` | 1.5-row kit price |
| `NewCA2RowsRegularPrice` | 2-row regular kit price |
| `NewCA3RowsRegularPrice` | 3-row regular/complete interior price |

**DK/TN Deluxe new pricing:**

| Field | Description |
|-------|-------------|
| `NewTN1RowsDeluxePrice` | 1-row DK deluxe price |
| `NewTN2RowsDeluxePrice` | 2-row DK deluxe price |
| `NewTN3RowsDeluxePrice` | 3-row DK deluxe price (CompleteInterior) |

**Fallback:** If customer prices = 0, use generic prices from `Cost` table:
`GenericKZREG1`, `GenericKZREG2`, `GenericKZREG3`, `GenericDK2`, `GenericDK3`

> **Live schema note:** the current production schema does not expose a direct 1-row DK deluxe field. One-row deluxe falls back to the regular row-price path.

### Standard List Prices (New Account, 2026 — PBI #13529)

| Config | Price |
|--------|-------|
| 1-Row Regular | $1,008 |
| 2-Row Regular | $1,218 |
| 2-Row Deluxe | $1,108 |
| 3-Row Regular | $1,443 |
| 3-Row Deluxe | $1,333 |

---

## Legacy Pricing Algorithm (Pre-2021)

### General Formula (K-pattern baseline)

```
Final Price = (Input Price + System-Wide Increase) × Price Adjustment Factor + 2022-Price-Increase($50)
```

Example with defaults: `Final Price = (InputPrice + 146) × 1.04 + 50`

### Customer-Specific Legacy Parameters (Discount.1 Tab)

| Parameter | Description |
|-----------|-------------|
| **A** | `DeductFromBasePrice` — subtracted from input price |
| **B** | `PriceAdjustmentRate` — multiplied against adjusted price |
| **C** | `PriceCARegular2`/`3` — old 3-row or 2-row Regular price cap (EndBy) |
| **D** | `Discount` — discount percentage (e.g., 20% → multiply by 0.80) |
| **E** | `PriceCARegular1` — old 2-row cap |
| **F** | Base item price from `Items`/`Cost` table |

Full formula with customer overrides:
```
EndPrice = (InputPrice + 146 - A) × 1.04 × B + 50
```
Price capped to minimum of: { promo price, C (old row price), F × D (base × discount) }

### Price2016 Customers

Customers with `Price2016 = true` use a variant with `xcfactork` and `dfactork` multipliers. DK styles use separate `xcfactordk`/`dfactordk`.

---

## System-Wide Price Increases

Stored in the `SystemPriceIncreases` table (cumulative, applies to all customers unless excluded):

```sql
SELECT * FROM SystemPriceIncreases
-- Each row: name, Value ($), ExcludeCusts (comma-separated CustCodes to exclude)
```

`GlobalLibrary.SystemWideIncrease(custCode)` sums all rows where the customer is not excluded.

Notable increases:
- 2020 system-wide increase: $146 (embedded in formula)
- 2022 price increase: $50 (hardcoded in engine at time of introduction)
- Applies to patterns (styles) only — NOT parts (items starting with `*`)

---

## Customer Master Pricing Configuration

### Legacy Discount Fields (Discount.1 Tab in Customer Master)

| Field | Description |
|-------|-------------|
| `Discount` | KA/CA regular discount % |
| `DiscountTNRegular` | DK/TN regular discount % |
| `PriceCARegular1/2/3` | "EndBy" (cap) price for CA 1/2/3-row Regular |
| `PriceTNRegular1/2/3` | "EndBy" for TN 1/2/3-row Regular |
| `PriceTNDeluxe1/2/3` | DK Deluxe discount amount (subtracted from IPDeluxe) |
| `Price2TNDeluxe1/2/3` | Tier-2 DK Deluxe discount amount |
| `QtyTNForPrice2` | Quantity threshold for tier-2 pricing |

### Special Customer Flags

| Flag | Description |
|------|-------------|
| `IsSpecialPricing` | `true` = skip new pricing; use old legacy formulas |
| `Price2016` | Use Price2016 multiplier variant |
| `DoNotApplyBibleUpcharges` | Skip all Bible-defined upcharges |
| `DoNotApplyCCardFees` | No credit card surcharge |
| `FreeLogo999` | Free logo #999 |
| `NoRoyaltyFeeForLogo` | Skip logo royalty fees |

### Exotic Configuration (Customer Master)

Per PBI #13529: Exotic (Fancy Leather) upcharge behavior — enabled per customer in the **Exotic configuration** on Customer Master. Separate configurations may be set for:
- **Croc** material
- **Outlaw** material
- **XT / Exotic** (original)

Exotic upcharge **overwrites** (does not stack with) the Two-Tone upcharge in the price engine.

### NCMY (No Current Model Year) Pricing

Old patterns flagged `StyleNoCurrentModelYearPricing = true` trigger an extra NCMY charge:
- Amount configured in **MNGR – Defaults** screen
- Example: ~$30 for 2-row patterns
- Can be suppressed per customer via the **"NCMY Price Supplements do not Apply"** checkbox on the Promos screen

---

## Promotion Pricing (PBI #10719, 2024)

### New Algorithm (Current Behavior)

1. Calculate price using new pricing algorithm
2. Compare result against `Promos` table for this customer × style
3. If promo table has **lower** price → use promo → label `KPR` (or `DPR` for DK)
4. If promo table is **empty or higher** → use calculated price → label `KRD`/`KDD`

Promo is an override, not an extra layer: it replaces the computed price only when it is cheaper.

### Promo Fields on Customer Record

| Field | Description |
|-------|-------------|
| `CuspromoPrice` | Regular promo price |
| `CuspromoPrice2` | Tier-2 regular promo (activated at `CuspromoQty2`) |
| `CuspromoDeluxe` | Deluxe promo price |
| `CuspromoDeluxe2` | Tier-2 Deluxe promo |
| `CuspromoLiofAvr/2` | Leather-in-Face (LIOF_AVRR) promo |
| `CuspromoLiofLior/2` | LIOAR promo |
| `CuspromoLiofMAvr/2` | LIOFM_AVR promo |
| `CuspromoQty2` | Quantity threshold for tier-2 promo |

### Promo Route Logic (`PCDefault_CustomerPromo`)

Evaluated in priority order:
1. Deluxe at tier-2 quantity → `CuspromoDeluxe2`
2. Deluxe → `CuspromoDeluxe`
3. Rear-Vinyl tier-2 → `CuspromoDeluxe2 - 30`
4. Rear-Vinyl → `CuspromoDeluxe2 - 30`
5. LIOF_AVRR tier-2 → `CuspromoLiofAvr2`
6. LIOF_AVRR → `CuspromoLiofAvr`
7. LIOAR tier-2 → `CuspromoLiofLior2`
8. LIOAR → `CuspromoLiofLior`
9. LIOFM_AVR tier-2 → `CuspromoLiofMAvr2`
10. LIOFM_AVR → `CuspromoLiofMAvr`
11. Regular tier-2 → `CuspromoPrice2`
12. Regular → `CuspromoPrice`

---

## Upcharges (Applied After Base Price)

All upcharges are added on top of the base kit price:

| Upcharge | Field(s) | Notes |
|----------|----------|-------|
| Two-Tone | `TwoToneAmount` | Style flag `No2ToneUpcharges` suppresses it |
| Exotic Insert | `ExoticInsert` | Fancy leather (Croc, Outlaw, XT) — **overwrites** 2-tone, does NOT stack |
| Exotic Doors | `ExoticDoorPrice` | Exotic on door panels |
| Perforation | `PerfPrice` | Perf pattern add-on |
| Piping | `PipingPrice` | Piping color edge |
| ZigZag | `ZigZagPrice` | ZigZag stitch option |
| Seat Cooling | `SeatCoolingAmount` (`stcoolamt`) | Ventilated seat add-on |
| Tuscany | `TuscanySeatAmount` + `TuscanyDoorAmount` | Premium leather group; `NoTuscanyUpcharges` suppresses |
| Sonoma | `SonomaSeatAmount` + `SonomaDoorAmount` | DK program (PBI #10095); follows Tuscany structure |
| Logo Royalty | `LogoRoyalty` + `ExtraLogo` | Based on logo qty (1-2: `Logo12`; 3+: `Logo39`) |
| TekStitch | `TekAmount` | TEK Stitch Pattern Yd Pipeline option |
| ExpressSew/FirstPass/Signature | `ExpressewFPassSIGAmount` | **$700 × rows** surcharge |
| Bible Upcharge | `IPUpchargeAmount` | Applied if `IPApplyUpcharge = true` and `DoNotApplyBibleUpcharges = false` |
| Credit Card Fee | `CreditCardFee` | Percentage from Cost table, applied if `IdTerm = CR_CARD` |
| AutoNation Fee | `AutoNationFee` | AutoNation accounts |
| OldYear | `OldYearAmount` | Legacy old-year kit charge |
| OLOE Discount | `OnlineDiscount` (negative) | Discount for OLOE orders |

### OLOE Base Price Formula (`Cart.vb`)

```vb
BasePrice = price - (ExoticDoor + perf + piping + exoticins + zigzag + stcoolamt
          + twotoneamt + oldyearamt + xtralogo + tuscstamt + XtAmount + TekAmount)
```

---

## OLOE Price List (`ItemPrices` Table)

OLOE (Online Order Entry) uses a **separate price list table** (`ItemPrices`) — independent from the main `Customers`/`Cost` pricing engine. This table stores pre-computed kit prices per item/style.

### Table Structure

| Field | Description |
|-------|-------------|
| `IdItem` | FK to `Items` |
| `NewRegular` | Regular kit price shown in OLOE |
| `NewDeluxe` | Deluxe kit price shown in OLOE (0 = not applicable) |

Items appear in OLOE only when: `ShowInPriceList = 1` AND `Styles.Approved = 1` AND `Makes.Description <> 'KATZKIN'`

### Price History

| Year | 1-Row Regular | 2-Row Regular | 2-Row Deluxe | 3-Row Regular | 3-Row Deluxe |
|------|--------------|--------------|-------------|--------------|-------------|
| 2025 | $940 | $1,150 | $1,045 | $1,360 | $1,255 |
| 2026 | $1,008 | $1,218 | $1,108 | $1,443 | $1,333 |

**2026 increase deltas** (PBI #13524, deployed 2026-04-01):
- +$68 for 1-row, 2-row Regular
- +$63 for 2-row Deluxe
- +$83 for 3-row Regular
- +$78 for 3-row Deluxe

### Price Update SQL

```sql
-- Backup first (always before updating)
SELECT * INTO ItemPrices_bk<YYYYMMDD> FROM ItemPrices

-- Apply per-row increase
UPDATE d
SET NewRegular = d.NewRegular + CASE Styles.Rows WHEN 1 THEN 68 WHEN 2 THEN 68 WHEN 3 THEN 83 ELSE 0 END
  , NewDeluxe  = CASE WHEN d.NewDeluxe = 0 THEN 0
                      ELSE d.NewDeluxe + CASE Styles.Rows WHEN 2 THEN 63 WHEN 3 THEN 78 ELSE 0 END
                 END
FROM Items a
JOIN Models b ON a.IdModel = b.IdModel
JOIN Makes  c ON b.IdMake  = c.IdMake
JOIN ItemPrices d ON d.IdItem = a.IdItem
LEFT JOIN Styles ON Styles.IdItem = a.IdItem
WHERE ShowInPriceList = 1
  AND ISNULL(Styles.Approved, 0) = 1
  AND c.Description <> 'KATZKIN'

-- Rollback script (restore from backup)
UPDATE a SET NewRegular = b.NewRegular, NewDeluxe = b.NewDeluxe
FROM ItemPrices a
JOIN ItemPrices_bk<YYYYMMDD> b ON b.IdItem = a.IdItem
```

> **UAT requirement (PBI #13524):** Any OLOE price list change MUST be UAT-tested by Karina/Janae before deploying to production. A bad deploy in Feb 2026 caused orders to sell at incorrect prices (deluxe showing $734, regular $1,208 instead of correct values) until reverted.

### Options and Accessories Pricing

OLOE has a separate **"Options and Accessories Pricing" tab** in the price list (updated via PBI #13647, deployed 2026-04-01). This covers add-on/accessory prices displayed in OLOE, separate from the main kit `NewRegular`/`NewDeluxe` prices.

---

## All-Leather / All-Vinyl Price Adjustments

Applied after base price calculation, before upcharges:

| Leather Content | Multiplier (New) | Multiplier (Legacy) |
|----------------|-----------------|---------------------|
| All-Leather | `Cost.AllLeatherAdjust` | `× 1.30` (+30%) |
| All-Vinyl | `Cost.AllVinylAdjust` | `× 0.65` (-35%) |

Exception: 3-row rear-only seat configs treated like All-Vinyl.

---

## DK (Subsidiary) Pricing

### Structure (Post-2022, PBI #7553)

Replaced single negotiated price table with **two tables**:

**`DKPriceBasics`** — base DK kit price by rows
**`DKPriceCustomizations`** — addon prices:
- `PSP` = Pattern Stitch × Pattern Punch
- `PS` = Pattern Stitch only
- `PP` = Pattern Punch only

Bible record values (stitch, punch, seat config) are used as lookup keys.

### DK Sonoma Program (PBI #10095, 2023)

- New DK material group: **Sonoma** (follows Tuscany pricing structure)
- Sonoma orders are tagged separately from DK style itself; live flows commonly pair them with `IsSonoma = 1`, `IdLocation = 20`, and `ShipVia = DK Air`.
- Sonoma is customized/direct-ship work, not ordinary DK stock movement.
- DK Air freight is configuration, not a fixed constant. Early launch work requested a $150 freight charge, but later Sonoma pricing changed it to $0 because freight is already included in the kit cost.
- DK Kit Cost now includes `MaterialType` variable
- `UpchargeTuscanyDoors` also used for Sonoma door upcharge on All-Leather orders
- New DK price table effective **7/1/2024**

### DK Customer Pricing Fields

| Field | Description |
|-------|-------------|
| `NewTN2RowsDeluxePrice` | Direct DK 2-row deluxe pricing |
| `NewTN3RowsDeluxePrice` | Direct DK 3-row deluxe pricing |
| `DiscountTNRegular` | DK regular discount % |
| `PriceTNDeluxe1/2/3` | DK Deluxe discount amount (subtracted from `IPDeluxe`) |

> **Conflict note:** older pricing docs reference a 1-row DK deluxe direct field, but the live code/schema currently falls back to the regular path for one-row deluxe pricing.

### IsDKStyle Routing Logic  

In `PCDefault_IsDKStyle()`:
- If not `IsSpecialPricing` and no promo and rows 1-3:
  - Deluxe + `isCustomerSpecific` and not `DeluxeDiscountDoNotApply`: use `NewTNxRowsDeluxePrice` → route `DKD`
  - Otherwise: `CalcRegularPrice()` → `NewCAxRowsRegularPrice` → route `DKD`
- Quantity tier 2: route changes to `DED`

`IsDKStyle` chooses the DK pricing path, but Sonoma is still a separate program flag. A DK-style line can exist without being Sonoma.

---

## Price Calculation Entry Points (Code)

```vb
' Main pricing entrypoint
Dim useNewPricing As Boolean = GlobalLibrary.PCDefault(
    nPrice, olodiscount, PStyle, bIS_warranty, oCust, ...)

' Sub-functions called by PCDefault:
PCDefault_CustomerPromo(...)          ' Step 1: Check promo table
PCDefault_IsDKStyle(...)              ' Step 2a: DK style path
PCDefault_DiscountableIsNotDKStyle(...)  ' Step 2b: Non-DK discountable path
CalcRegularPrice(...)                 ' Used by both 2a and 2b for new pricing

' System-wide increase
GlobalLibrary.SystemWideIncrease(custCode)  
' → SELECT * FROM SystemPriceIncreases (excluding custCode in ExcludeCusts)
```

---

## Key Database Tables

| Table | Purpose |
|-------|---------|
| `Customers` | Per-customer pricing: `NewCAxRows`, `NewTNxRows`, `Discount`, `PriceCARegularx`, promo fields |
| `Cost` | Generic prices, adjustments: `GenericKZREG1/2/3`, `GenericDK2/3`, `AllLeatherAdjust`, `AllVinylAdjust`, `CreditCardFee`, `OnlineDiscount`, `PriceIncrement`, `MixMatch1/2/3` |
| `Items`/`Styles` | Pattern prices: `IPRegular`, `IPDeluxe`, `IPNewRegular`, `IPNewDeluxe`; flags: `StyleDiscountable`, `No2ToneUpcharges`, `NoTuscanyUpcharges` |
| `SystemPriceIncreases` | Cumulative system-wide price increases per-row with `Value` and `ExcludeCusts` |
| `Promos` | Customer-specific promo prices by style (CuspromoPrice, etc.) |
| `DKPriceBasics` | DK base pricing table (post-2022) |
| `DKPriceCustomizations` | DK customization upcharge table (PSP/PS/PP) |

---

## Common Diagnostic Queries

### Check customer pricing configuration

```sql
SELECT 
    CustCode, CustName,
    -- New pricing fields
    NewCA1RowRegularPrice,
    NewCA2RowsRegularPrice,
    NewCA3RowsRegularPrice,
    NewTN2RowsDeluxePrice,
    NewTN3RowsDeluxePrice,
    -- Legacy discount
    Discount,
    DiscountTNRegular,
    PriceCARegular1, PriceCARegular2, PriceCARegular3,
    -- Flags
    IsSpecialPricing,
    Price2016,
    DoNotApplyBibleUpcharges
FROM Customers
WHERE CustCode = '<customer_code>'
```

### Check promo prices for customer

```sql
SELECT 
    p.IdStyle, s.Description,
    p.CuspromoPrice, p.CuspromoPrice2,
    p.CuspromoDeluxe, p.CuspromoDeluxe2,
    p.CuspromoQty2
FROM Promos p
INNER JOIN Styles s ON s.IdStyle = p.IdStyle
WHERE p.IdCustomer = (SELECT IdCustomer FROM Customers WHERE CustCode = '<code>')
```

### Check system-wide price increases

```sql
SELECT * FROM SystemPriceIncreases ORDER BY Id
-- ExcludeCusts: comma-separated CustCodes excluded from this increase
```

Observed live defaults in `Costs`:

| Setting | Observed value | What it does |
|---------|----------------|--------------|
| `PriceIncrement` | `146` | Base increment added by the pricing engine |
| `PriceIncrementFactorK` | `0.04` | K-path factor applied in the live formula |
| `AllLeatherAdjust` | `1.35` | Multiplier for all-leather kits |
| `AllVinylAdjust` | `0.65` | Multiplier for all-vinyl kits |
| `OptionsAdjustment` | `true` | Enables OLOE options/accessories adjustment handling |

Observed live `SystemPriceIncreases` row:

- `Event = 2022New`
- `Value = 50`

### Check order price breakdown (invoice)

```sql
SELECT
    od.Price AS TotalPrice,
    od.PriceRoute,
    p.Price AS BasePrice,
    p.ExoticDoorPrice, p.PerfPrice, p.PipingPrice,
    p.ExoticInsert, p.ZigZagPrice, p.SeatCoolingAmount,
    p.TwoToneAmount, p.TuscanySeatAmount, p.TuscanyDoorAmount,
    p.ExtraLogo, p.TekAmount
FROM OrderDetails od
INNER JOIN Productions p ON p.IdOrder = od.IdOrder AND p.IdItem = od.IdItem
WHERE od.IdOrder = (SELECT IdOrder FROM Orders WHERE Invoice = '<invoice>')
```

---

## Known Issues & Fixes

### PBI #13529 (Feb 2026): Second Tone + Fancy Leather Upcharge Bug
**Symptom:** Adding a 2nd tone with fancy leather (Croc, Outlaw, XT) subtracts from base price instead of adding.

**Root Cause:**
1. Display issue: Two-Tones amount appeared as a base-price deduction (cosmetic bug)
2. Logic: Per original price engine, Exotic upcharge **overwrites** Two-Tone upcharge (does not stack)
3. Final Price only included `BasePrice + Exotic upcharge`, excluding Two-Tone amount

**Fix:** Add separate customer-level configurations for **Croc** and **Outlaw** (like the existing Exotic setup), allowing per-customer control of the price structure.

### PBI #10719 (2024): Promo Price Discrepancy
**Symptom:** Promo price entered in Promos screen doesn't match actual order price.

**Root Cause:** Old algorithm involved many customer-specific parameters (A, B, C, D, E, F) that transform the input before comparing with promo. The displayed promo price ≠ the calculated end price unless all parameters are aligned.

**Fix:** New algorithm — new pricing runs first, then promo is applied as override if lower. Old participating parameters no longer involved in promo comparison.

### Operational Notes

- Do not reprice pre-effective-date orders. The 2026 increase request said orders placed before 02/01/2026 must keep their original price even if they ship later.
- Tek is not one flat add-on. Tek Body is a different quote value from Tek Insert/Wings and should not be treated as the same upcharge.
- TekStitch on Sonoma is a separate option. It is a feature enablement request, not the same thing as the Tek per-row pricing rule.
- Promo code support is checkout logic. It belongs to OLOE navigation/checkout behavior, not the base kit price formula.
- OptionsAdjustment changes the extras math. OLOE extras are not just displayed; they feed a separate adjustment path in `ApplyFactorRule()`.

---

## PBI History (Pricing)

| PBI | Date | Summary |
|-----|------|---------|
| #1653 | Feb 2021 | New per-customer direct input pricing; eliminates legacy formulas for new accounts |
| #7553 | Jun 2022 | DK Pricing new table structures (Basics + Customizations); 6-seater upcharge |
| #10095 | Oct 2023 | DK Sonoma program, material type variable in DK Kit Cost, new DK prices 7/1/2024 |
| #10719 | Feb 2024 | New promo algorithm — use new pricing first, compare against Promo table |
| #12967 | Sep 2025 | Factory Tone configuration — price engine extended for new factory tone/perf |
| #13524 | Feb–Apr 2026 | Hotfix: 2026 OLOE price list update (+$68/+$63/+$83/+$78 by row/tier); UAT process mandated |
| #13529 | Feb 2026 | Hotfix: Fix Second Tone + Fancy Leather upcharge logic; Croc/Outlaw per-customer configs |
| #13647 | Apr 2026 | OLOE Options and Accessories Pricing tab update (deployed 2026-04-01) |

---

## CSR Fee & Upcharge Quick Reference (CSR Training Manual 2017)

*Use these values when quoting upcharges to dealers or verifying order pricing.*

| Upcharge Type | Amount | Notes |
|--------------|--------|-------|
| **Piping** | $50.00 | Per-order flat fee for adding piping trim |
| **TekStitch** | $75.00 per row | E.g., 2-row kit = $150 TekStitch upcharge |
| **Custom Logo (Category A/B customer)** | $100.00 | Per logo panel |
| **Custom Logo (Category C/D customer)** | $200.00 | Per logo panel; higher rate for smaller accounts |
| **Logo Setup Fee** | $85.00 | One-time fee for digitizing a new logo; waived if logo already on file |
| **Two-Tone** | See two-tone upcharge table | Varies by leather content |
| **Exotic Leather** | See exotic upcharge table | Per-panel add-on; varies by exotic type |
| **Sonoma Program** | Program-specific | Set in Customer Master for eligible accounts |
| **Perforation** | Config-dependent | See `katzkin-pricing` engine — varies by style |

### Notes

- **TekStitch** is priced per row of seating (front row = 1 row, rear = 1 row, 3rd row = 1 row).
- **Logo fees**: A/B customers = high-volume dealers; C/D = lower-volume. Check `Customers.CustomerCategory` for A/B/C/D assignment.
- **Logo setup ($85)** is charged only on the *first* order using a new logo. Subsequent orders with the same logo waive the setup fee.
- CSR must confirm the customer's category before quoting logo pricing.
- These are base rates as of the 2017 Training Manual. Current rates may differ — always verify in `dbo.Upcharges` or the pricing engine config before quoting.
