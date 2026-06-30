---
name: katzkin-locations
description: "Domain knowledge for Katzkin's dbo.Locations table — warehouse and distribution center location IDs. Use when asking about IdLocation values, location codes, warehouse locations, CutOffTime cho OE, kho California/Tennessee/Connecticut/Texas/NewJersey/Boston/Indiana/Tampa/Malaysia, DInv locations, DInvoiceCA/TN/CT/TX/NJ/BO/IN/TA, Location.LocationType enum, KatReceivePrefix, PatternInventory_DK columns (CELL/TENN/CONN/TEXAS/NEWJE/BOSTN/INDI/TAMPA), vị trí kho, regional warehouse, distribution center, tại sao IdLocation = 1 bị exclude, IdLocation = 6 là gì, kho DInv khác gì Inv, cust field vs IdLocation."
metadata:
  version: "1.0.0"
  languages: "sql, vb.net, csharp"
---

# Katzkin Locations — Domain Knowledge

## Overview

`dbo.Locations` là bảng lookup defining every physical warehouse and processing location in the Katzkin system. `Productions.IdLocation` (FK → `Locations.IdLocation`) cho biết kit/part đang nằm ở location nào.

Katzkin also uses a separate **production-family routing** model for CA / TJ / EN. That routing comes from production control data, not from `dbo.Locations`. In other words: the warehouse location tells you **where the row physically sits**, while the production family tells you **which floor family owns the work**. They are related, but they are not the same thing.

**Hai loại location chính:**

| Loại | Đặc điểm | Dùng khi |
|------|----------|----------|
| **Inventory** (Inv) | Description = tên thành phố/bang, không có "DInv" | Kit nằm trong kho chờ ship |
| **DInv** (Dealer Inv) | Description bắt đầu bằng "DInv", có IpAddress + KatReceivePrefix | Regional DC đang xử lý ship đi dealer |

> ⚠️ **Conflict note:** some older shorthand used DInv to mean DK inventory, but the live warehouse model uses DInv for regional dealer-inventory / processing rows, not the DK factory in Malaysia.

---

## Bảng đầy đủ `dbo.Locations` (live data)

| IdLocation | Code | Description | DescriptionForOE | Loại | Khu vực | Timezone | CutOffTime |
|---|---|---|---|---|---|---|---|
| **1** | P | Production | Production * | ⚙️ Production floor | California | — | — |
| **2** | CA | Cell | CA Inv | 📦 Inventory | California | Pacific | 16:00 |
| **3** | TN | Tenn | TN Inv | 📦 Inventory | Tennessee | Central | — |
| **4** | CAI | DInv CA | DInv CA | 🚚 DInv | California | Pacific | — |
| **5** | TNI | DInv TN | DInv TN | 🚚 DInv | Tennessee | Central | 14:30 |
| **6** | FO | From Order | From Order | 🔒 Special | — | — | — |
| **7** | CTI | DInv CT | DInv CT | 🚚 DInv | Connecticut | Eastern | 14:30 |
| **8** | CT | Connecticus | CT Inv | 📦 Inventory | Connecticut | Eastern | — |
| **9** | TX | Texas | TX Inv | 📦 Inventory | Texas | Central | — |
| **10** | TXI | Dinv TX | DInv TX | 🚚 DInv | Texas | Central | 14:30 |
| **11** | NJ | New Jersey | NJ Inv | 📦 Inventory | New Jersey | Eastern | — |
| **12** | NJI | DInv NJ | DInv NJ | 🚚 DInv | New Jersey | Eastern | 14:30 |
| **13** | BO | Boston | BO Inv | 📦 Inventory | Boston (MA) | Eastern | — |
| **14** | BOI | DInv BO | DInv BO | 🚚 DInv | Boston (MA) | Eastern | 14:30 |
| **15** | IN | Indiana | IN Inv | 📦 Inventory | Indiana | Eastern | — |
| **16** | INI | DInv IN | DInv IN | 🚚 DInv | Indiana | Eastern | 15:30 |
| **17** | TA | Tampa | TA Inv | 📦 Inventory | Tampa (FL) | Eastern | — |
| **18** | TAI | DInv TA | DInv TA | 🚚 DInv | Tampa (FL) | Eastern | 14:30 |
| **20** | ML | Malaysia | Malaysia | 🌏 DK Factory | Malaysia | — | — |

> Data source: `SELECT * FROM dbo.Locations ORDER BY IdLocation`

---

## 1. Inventory Locations (📦) — Kit đang nằm trong kho

Đây là các location mà một kit **đã được nhập kho** (scanned in, `InventoryDateIn IS NOT NULL`) và đang chờ ship. Dùng trong `dbo.Inventory` view, `PatternInventory_DK`, báo cáo tồn kho DK.

### Mapping trong `PatternInventory_DK` (column name trong function):

```sql
CASE WHEN p.IdLocation = 2  THEN 1 ELSE 0 END AS CELL   -- California
CASE WHEN p.IdLocation = 3  THEN 1 ELSE 0 END AS TENN   -- Tennessee
CASE WHEN p.IdLocation = 8  THEN 1 ELSE 0 END AS CONN   -- Connecticut
CASE WHEN p.IdLocation = 9  THEN 1 ELSE 0 END AS TEXAS  -- Texas
CASE WHEN p.IdLocation = 11 THEN 1 ELSE 0 END AS NEWJE  -- New Jersey
CASE WHEN p.IdLocation = 13 THEN 1 ELSE 0 END AS BOSTN  -- Boston
CASE WHEN p.IdLocation = 15 THEN 1 ELSE 0 END AS INDI   -- Indiana
CASE WHEN p.IdLocation = 17 THEN 1 ELSE 0 END AS TAMPA  -- Tampa
```

### `dbo.Inventory` view — filter:

```sql
WHERE p.IdLocation <> 1   -- exclude Production floor
  AND p.IdLocation <> 6   -- exclude From Order (tied to specific order)
  AND p.InventoryDateIn IS NOT NULL
  AND p.ShipDate IS NULL
  AND p.IdOrder IS NULL
  AND p.Deleted = 0
  AND LEFT(p.Bin, 3) <> 'TRN'
  AND LEFT(p.Bin, 2) <> 'CN'
  AND (p.IdPart IS NULL OR p.IdPart = 0)
```

> Tất cả Inventory lẫn DInv locations (trừ 1 và 6) **đều có thể xuất hiện** trong Inventory. `FromStock = True` khi kit ở location = California, Tennessee, Connecticus, Texas, NewJersey, Boston, Indiana, **hoặc** bất kỳ DInv tương ứng.

---

## 2. DInv Locations (🚚) — Distribution Center processing

Mỗi kho DC ngoài CA đều có một cặp: **Inventory location** (kit đang giữ) và **DInv location** (đang xử lý/receive hàng từ CA).

| Inventory (kit shelf) | DInv (processing) |
|---|---|
| 2 = CA | 4 = DInv CA |
| 3 = TN | 5 = DInv TN |
| 8 = CT | 7 = DInv CT |
| 9 = TX | 10 = DInv TX |
| 11 = NJ | 12 = DInv NJ |
| 13 = BO | 14 = DInv BO |
| 15 = IN | 16 = DInv IN |
| 17 = TA | 18 = DInv TA |

**Các field trên DInv row:**
- `IpAddress`: IP của máy tính/printer tại DC đó — dùng để route print jobs (e.g., print packing lists, labels at remote site)
- `KatReceivePrefix`: Prefix gán cho tracking number khi DC nhận hàng từ CA (ví dụ: "CT", "TX", "NJ")
- `CutOffTime`: Giờ cut-off mà hệ thống OE dùng để tính xem có ship same-day không (hầu hết DInv là 14:30, Indiana là 15:30)

> DInv rows are part of the regional warehouse workflow. They are not the DK Malaysia factory and they are not the CA/TJ/EN production-family signal.

---

## 3. Special Locations

### `IdLocation = 1` — Production (⚙️)

**KHÔNG phải inventory.** Đây là default location khi một `Productions` row vừa được tạo ra (ticket mới in ra, đang chờ cut/sew trên production floor). Kit chưa nhập kho, **bị exclude** khỏi `dbo.Inventory` view.

```sql
-- Khi ticket mới được tạo:
Oproduction.IdLocation = 1   -- default, factory floor
```

### `IdLocation = 6` — From Order (🔒)

Kit này được sản xuất **gắn trực tiếp với một order cụ thể** (`IdOrder IS NOT NULL`). Đây không phải free-standing inventory — nó chỉ tồn tại để gắn vào order đó. **Bị exclude** khỏi `dbo.Inventory` view và thường xuất hiện như một special order-tied production row, không phải stock row.

### `IdLocation = 20` — Malaysia (🌏)

Kits đang nằm tại **DK factory ở Malaysia**. Dùng cho DK Purchase Orders (khi hàng chưa về US). Xem skill `katzkin-raw-materials` / `dk-po` để hiểu luồng DK import.

In the live Sonoma flow, this location value may appear together with `ShipVia = DK Air` and `IsSonoma = 1` on direct-ship orders. Do not treat it like a normal US warehouse stock location.

---

## 4. `Location.LocationType` Enum (VB.NET)

Enum trong `KatzkinBOs.Location`:

```vb
Public Enum LocationType As Integer
    Production   = 1
    California   = 2
    Tennesse     = 3   ' typo in code, chỉ có 1 's'
    DInvoiceCA   = 4
    DInvoiceTN   = 5
    FromOrder    = 6
    DInvoiceCT   = 7
    Connecticus  = 8   ' not "Connecticut"
    Texas        = 9
    DInvoiceTX   = 10
    NewJersey    = 11
    DInvoiceNJ   = 12
    Boston       = 13
    DInvoiceBO   = 14
    Indiana      = 15
    DInvoiceIN   = 16
    ' Tampa = 17, DInvoiceTA = 18 chưa có trong enum (added later)
End Enum
```

> ⚠️ Enum chỉ đến 16. **Tampa (17)** và **DInv Tampa (18)** được thêm vào DB sau, chưa có trong enum — code hardcode số 17 trực tiếp.

---

## 5. CutOffTime — Ý nghĩa

`CutOffTime` chỉ có giá trị trên các **DInv locations** (và CA Inv = 16:00). Đây là giờ deadline mà nếu order đặt trước giờ đó trong ngày thì **có thể ship same-day** từ DC đó.

| Location | CutOffTime | Timezone |
|---|---|---|
| CA (IdLocation = 2) | 16:00 | Pacific |
| DInv TN (5) | 14:30 | Central |
| DInv CT (7) | 14:30 | Eastern |
| DInv TX (10) | 14:30 | Central |
| DInv NJ (12) | 14:30 | Eastern |
| DInv BO (14) | 14:30 | Eastern |
| DInv IN (16) | **15:30** | Eastern |
| DInv TA (18) | 14:30 | Eastern |

---

## 6. Common Pitfalls

| Nhầm lẫn | Sự thật |
|---|---|
| `cust = "TENN"` = IdLocation 3 | **SAI.** `cust` là sub-zone label legacy từ FoxPro (CA internal bay). `IdLocation = 3` là kho TN thật, không liên quan `cust`. |
| CA/TJ/EN production family = `dbo.Locations` row | **SAI.** Production-family routing comes from production-control data; `dbo.Locations` only tells you the physical warehouse / processing location. |
| Inventory view trả về DInv rows | **Đúng.** DInv (4, 5, 7, 10...) **không bị exclude**, có thể có kit ở DInv location và vẫn là "in stock" |
| Tampa = 15 | **SAI.** Indiana = 15, Tampa = 17 |
| Enum `Tennesse` = Tennessee | **Đúng nhưng typo** — code viết `Tennesse` (thiếu e cuối) |

---

## 7. Query mẫu

### Tồn kho theo location:

```sql
SELECT 
    l.Description AS Location,
    l.Code,
    COUNT(*) AS KitCount
FROM dbo.Productions p
INNER JOIN dbo.Locations l ON l.IdLocation = p.IdLocation
WHERE p.Deleted = 0
  AND p.InventoryDateIn IS NOT NULL
  AND p.ShipDate IS NULL
  AND p.IdOrder IS NULL
  AND p.IdLocation NOT IN (1, 6)
  AND (p.IdPart IS NULL OR p.IdPart = 0)
GROUP BY l.Description, l.Code
ORDER BY l.Description
```

### Kiểm tra CutOffTime của một location:

```sql
SELECT IdLocation, Description, Code, CutOffTime, Timezone
FROM dbo.Locations
WHERE CutOffTime IS NOT NULL AND LTRIM(CutOffTime) <> ''
ORDER BY IdLocation
```

---

## Related Skills

- `katzkin-inventory` — inventory bins, InStock flag, InventoryDateIn, Outtrack, marry tracking, kit/part stock queries
- `katzkin-tracking` — Production tracking lifecycle, manufacturing flow
- `katzkin-manufacturing` — production floor, barcode scanning, AssignCut
- `dk-po` — DK kits từ Malaysia (IdLocation = 20), DK Purchase Orders
