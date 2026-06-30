---
name: katzkin-manufacturing
description: >-
  Domain knowledge about Katzkin's manufacturing lifecycle — from raw material
  procurement through cutting, sewing, QC, shipping, and returns. Use when
  answering questions about production flow, tracking numbers, ticket scanning,
  AssignCut, AssignSew, QCRCV, Lectra cutter, leather stock, DK kits, Returns/RA,
  or any manufacturing floor process at Katzkin. Covers FoxPro legacy apps,
  barcode-driven workflow, and database tables (Productions, ProductionsControls).
---

# Katzkin Manufacturing Lifecycle

## Overview

Katzkin manufactures custom leather/vinyl automotive interiors. The production
process is heavily barcode-driven — minimal typing, mostly print + scan to move
orders through the floor. Most floor software is legacy FoxPro applications.

One important distinction: **saving an order does not start production**. The save path persists the order, while **AssignCut** is what turns that saved order into floor work by printing the Main Ticket and routing the tracking to the right production family.

The production family itself is determined by the type-3 control row employee-code prefix:

- `T...` → TJ
- `E...` → EN
- anything else → CA

That routing is separate from the physical warehouse location stored in `dbo.Locations`.

---

## 1. Material Procurement (Purchase Order)

- Office purchases raw materials via a **Purchase Order (PO)**.
- **VPO** (FoxPro app) is used by the Clerk (Annando) to check and release raw
  materials from inventory.
- Clerk prints an order sheet with a barcode for every line item, then scans
  each barcode to record quantity received.
- A PO is **complete** when all quantities for every line item are received
  (the row turns white in VPO).
- Scanners are used to check out materials when taken out for use.

---

## 2. Production Ticket Creation

When an order is finished and ready for production, the system prints a
**MainTicket** (via **Mnfg** app). This starts the production process.

- **Custom-made seats** → ticket triggers cutting + sewing workflow.
- **DK kits** (pre-assembled kits from DK subsidiary in Malaysia) → ticket is
  used to pick the kit from stock instead.

**Ticket distribution:**
1. **Stephanie** distributes tickets to different warehouses.
2. Shipping/floor clerk uses **AssignCut** app to select tickets and print them.

When the Main Ticket prints, the system records that the ticket has been printed and writes the production-control event that the floor uses as its audit trail. The ticket can then flow into CA, TJ, or EN depending on the employee-code prefix attached to the control row.

A single order may generate **multiple tickets** — each covers different
components (e.g., headrests, seat backs, cushions). Components are assembled
together at the end.

Printed ticket contains: order details, vehicle info, style, colors, barcode
(Tracking number), customer info.

---

## 3. Ticket Assignment (Barcode Scan → Station)

Once a ticket is printed, the workflow is scan-driven:

1. Scan the **barcode on the ticket** → Tracking number is read into
   **AssignCut**.
2. Scan one of the **action/station barcodes** on the wall → routes the ticket
   to that station on the manufacturing floor.
3. Each station barcode represents a unit/area on the floor.

**Cancellation:** If a customer calls to cancel, Customer Service calls the
AssignCut station. The agent scans the ticket barcode, then scans the
**Cancellation code**, and physically runs to find the ticket on the floor to
pull it before it gets produced.

---

## 4. Cutting — Lectra Machine

Using info from the ticket, the cut operator goes to the **Lectra** automated
cutter machine and loads the appropriate cutter file.

**Material types:**
| Type | Handling |
|------|----------|
| Vinyl | Already staged on the main floor, ready to use |
| Leather | Must first check out from **Leather Stock** (expensive raw material) |

**Leather stock process:**
- Ticket goes to the Leather Stock area first.
- Dedicated software checks out cow skins against the order.
- Skins have natural blemishes — they are **marked** so the cut operator knows
  to avoid placing cut pieces over blemished areas.

---

## 5. Sewing / Assembly

- Sewers receive cut pieces and assemble seat components.
- Multiple tickets per order, distributed to individual sewers or teams.
- Final components from all tickets are assembled together at the end.

**Compensation model (affects QC data quality):**

| Model | QC scanning behavior |
|-------|---------------------|
| Individual-paid sewers | QC scans are attached to the individual sewer's name |
| Team-paid sewers | Sometimes skip scanning; write on paper → input into Excel separately |

---

## 6. QC — Quality Control

App used: **AssignSew** (from within the QC station's app icon panel) / **QCRCV**.

**QCRCV flow:**
1. QC person scans **QCRCV** barcode on the station → opens receive screen.
2. Scans barcode on the **finished product (seat)**.
3. Screen shows order details. If quality is acceptable → confirm.
4. If there is a defect → scan one of the **problem code barcodes**.

Barcodes also serve as **navigation** within the app (e.g., "Help", "Go Back"
barcodes navigate the screen without keyboard/mouse).

---

## 7. Shipping

After passing QC, the order moves to shipping.

1. Shipping clerk scans the shipping barcode.
2. **System automatically prints** Packing List + Shipping Label.
3. Clerk downloads data from scanner → finalizes the shipment.
4. System sends out **shipping alerts** (tracking notification to customer/dealer).

---

## 8. Returns (RA — Return Authorization)

**Process:**
1. Customer contacts Customer Service (CS) to request a return.
2. CS agent (in Karina's room, handled by Lopez) creates a **Return Authorization
   (RA)** in the system.
3. Customer ships product back with the RA document.
4. Returns are managed in **MainShell → Rtrns tab**.

**Receiving a return:**
- The receiving agent sees what the CS agent entered (read-only).
- Agent inspects the actual condition of the returned product — this may differ
  from the customer's stated reason.
- Agent records the **actual condition** on a note sheet.
- Note sheet is passed to **Laura in Engineering** and **Accounting** to
  determine how to credit the customer.

## Daily Activity Kit Totals

Daily Activity includes a production-volume line called **Total Kits Sold**.

| Bucket | Meaning |
|-------|---------|
| Total Kits Sold | Parent kit count for the day; quantity-based, not a money amount and not an order count. |
| Main Line | Kits sold that were fulfilled through the main production line. |
| From Stock | Kits sold that shipped from stock instead of being made to order. |

Business rules:
- The report builds the kit total from the production buckets and removes parts and repairs before it shows the final quantity.
- Parts and repairs are removed before the parent kit total is shown.
- Stock kits still count as sold kits because they are still fulfilled orders.
- `*HIDE` and `*VINYL` rows are filtered out upstream and do not belong in the kit total.
- If invoice dates or scheduled dates change later, the Daily Activity report may need to be rerun from the first affected day so the kit total stays aligned.

---

## Key Database Tables

| Table | Purpose |
|-------|---------|
| `dbo.Productions` | One row per production ticket; holds `tracking` (Katzkin integer tracking number), `ShippingTracking` (FedEx/UPS), `shipdate`, `ScheduledDate`, `idorder`, `Location` |
| `dbo.ProductionsControls` | Production step log — `Type` (QC, Cut, Sew, Pack), `WhoName`, `WhenDateTime`, linked via `IdProduction` |
| `dbo.ProductionsDataChanges` | Audit history for production schedule-date changes; support reviews these rows from the Lookup Tracking popup |
| `dbo.Orders` | Order header — `Invoice`, customer, vehicle info |
| `dbo.OrderDetails` | Line items for an order |

**Tracking number** in this system = Katzkin integer production tracking number
(e.g., 7065396) — NOT a FedEx/UPS tracking number.

Schedule-date changes are audited separately from the production control steps. The history is read-only for support; the actual date changes happen in the maintenance workflows that write the audit row.

### Standard lookup queries

```sql
-- Look up by Katzkin tracking number
EXEC dbo.Productions_TX_LookupTracking @tracking = <number>

-- Production control steps
SELECT pc.Type, pc.WhoName, pc.WhenDateTime
FROM dbo.ProductionsControls pc
JOIN dbo.Productions p ON p.IdProduction = pc.IdProduction
WHERE p.tracking = <number>
ORDER BY pc.WhenDateTime

-- Look up by carrier tracking number
SELECT p.tracking, p.ShippingTracking, p.shipdate, o.Invoice, p.ScheduledDate
FROM dbo.Productions p LEFT JOIN dbo.Orders o ON o.IdOrder = p.idorder
WHERE p.ShippingTracking = '<carrier_number>'
```

---

## Key Applications

| App | Role |
|-----|------|
| VPO | Clerk checks/releases raw materials from PO |
| Mnfg | Prints MainTickets to start production |
| AssignCut | Select + print tickets; assign tickets to floor stations via scan |
| AssignSew | Assign finished components to sewing/QC steps |
| QCRCV | QC receive screen — scan finished products, record defects |
| Lectra | Automated cutting machine (third-party hardware/software) |
| MainShell | Central management shell — includes Rtrns tab for returns |

Most apps are **legacy FoxPro** applications running on the manufacturing floor.
Barcode scanners (handheld) are the primary input device throughout.

---

## DK Kits

DK is a Katzkin-acquired subsidiary based in Malaysia that manufactures pre-cut
kits. When an order uses a DK kit:
- No cutting/sewing needed at the Katzkin factory.
- Ticket is used to pick the correct kit from DK stock.
- DK POs and inventory are tracked via separate `.idk` files and the
  `katzkin-dk-po` skill/process.
