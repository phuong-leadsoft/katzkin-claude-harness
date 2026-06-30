---
name: kpattern-dkpattern
description: 'Domain knowledge về mối quan hệ giữa K-pattern (Katzkin pattern) và DK-pattern (DK/Malaysia pattern), logic mapping qua StylesColorsXRefs, và cách kiểm tra tồn kho cho từng loại. Use when: xử lý logic liên quan đến pattern, stock check, SP query cho K vs DK, StylesColorsXRefs, Productions_TV_StockDK, Productions_TV_StockByItem, StockByItemOrDKforSales.'
---

# K-Pattern và DK-Pattern: Logic và Mối Quan Hệ

## Hai loại pattern

### K-Pattern (Katzkin Pattern)
- Pattern gốc của Katzkin, dùng để đặt hàng sản xuất nội bộ
- Ví dụ: `S2FO17`, `AAG04`, `T1234`
- Tồn kho nằm trong bảng `Productions`, identify qua `Items.Description = @Pattern`

### DK-Pattern (DK/Malaysia Pattern)
- Pattern của nhà máy DK (subsidiary ở Malaysia)
- Ví dụ: `F398K`, `DK001`
- Cũng nằm trong bảng `Productions`, identify tương tự qua `Items.Description`
- Được **map** với K-pattern tương ứng qua bảng `StylesColorsXRefs`

---

## Bảng mapping: StylesColorsXRefs

```sql
StylesColorsXRefs
  IdKItem  → FK → Items.IdItem  (K-pattern side)
  IdDKItem → FK → Items.IdItem  (DK-pattern side)
```

**Đọc:** Một K-pattern có thể được fulfill bằng một hoặc nhiều DK-pattern tương ứng.

**Query để tìm DK items từ K-pattern:**
```sql
SELECT DISTINCT DkItems.IdItem
FROM StylesColorsXRefs
JOIN Items KItems  ON KItems.IdItem  = StylesColorsXRefs.IdKItem
JOIN Items DkItems ON DkItems.IdItem = StylesColorsXRefs.IdDKItem
WHERE KItems.Description = @KPattern
```

**Query để tìm K-pattern từ DK-pattern:**
```sql
SELECT DISTINCT KItems.Description
FROM StylesColorsXRefs
JOIN Items KItems  ON KItems.IdItem  = StylesColorsXRefs.IdKItem
JOIN Items DkItems ON DkItems.IdItem = StylesColorsXRefs.IdDKItem
WHERE DkItems.Description = @DKPattern
```

---

## Logic kiểm tra tồn kho

### Điều kiện chung cho Productions stock (available inventory)

```sql
Productions.IdOrder IS NULL                          -- chưa được gán cho order
AND (Productions.ShipDate IS NULL OR YEAR(Productions.ShipDate) < 1971)   -- chưa ship
AND NOT (Productions.InventoryDateIn IS NULL OR YEAR(Productions.InventoryDateIn) < 1971)  -- đã nhận vào kho
AND Productions.IdPart IS NULL                       -- không phải part
AND LEFT(UPPER(Productions.Bin), 3) <> 'TRN'        -- không phải transferring
AND LEFT(UPPER(Productions.Bin), 2) <> 'CN'         -- không phải cancelled bin
AND Productions.OutTrack = 0                         -- chưa xuất kho
```

### SP: Productions_TV_StockByItemforSales
- **Input:** K-pattern hoặc DK-pattern
- **Logic:** Chỉ check tồn **trực tiếp** của pattern đó
- **Dùng khi:** Cần biết có item đúng pattern này trong kho không

### SP: Productions_TV_StockDK
- **Input:** K-pattern (luôn treat input như K-pattern)
- **Logic:** Tìm DK items được map từ K-pattern qua `StylesColorsXRefs.IdKItem`, rồi check tồn của các DK items đó
- **Returns:** `count(*)` (integer, không phải SUM của qty)
- **Lưu ý:** Nếu truyền DK-pattern vào → subquery rỗng → trả về 0

### SP: Productions_TV_StockByItemOrDKforSales (mới)
- **Input:** K-pattern hoặc DK-pattern
- **Logic:** UNION ALL của hai phần:
  1. Tồn trực tiếp của pattern (giống `StockByItemforSales`)
  2. Tồn của tất cả DK items được map từ pattern qua `StylesColorsXRefs`
- **Returns:** `SUM(qty)` dạng VARCHAR
- **Dùng khi:** Cần biết tổng tồn khả dụng bất kể K hay DK

---

## Hành vi theo loại input

| Input | StockByItemforSales | StockDK | StockByItemOrDKforSales |
|-------|---------------------|---------|------------------------|
| K-pattern có direct stock | > 0 | 0 | > 0 |
| K-pattern chỉ có DK stock | 0 | > 0 | > 0 |
| K-pattern có cả hai | > 0 | > 0 | > 0 (tổng cộng) |
| DK-pattern có direct stock | > 0 | 0 | > 0 |
| DK-pattern không có direct | 0 | 0 | 0 |

---

## Parsing kết quả

- `Productions.qty` là kiểu `numeric(10,2)` → SUM trả về dạng `"1.00"` (có dấu thập phân)
- **Dùng `ToDouble()` thay vì `ToInt()`** khi parse kết quả từ các SP trả về SUM(qty)
- `StockDK` trả về `count(*)` (integer thuần) → `ToInt()` OK

---

## Quy tắc chung khi viết logic

1. **Không assume input là K hay DK** — cần test cả hai trường hợp
2. Để check "có tồn kho không" cho cả K và DK: dùng `StockByItemOrDKforSales`
