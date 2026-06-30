---
name: katzkin-order
description: Domain knowledge for Katzkin Order. Use when user says "order", "invoice", "đơn hàng", "tra cứu đơn", "thông tin order", or provides an invoice number. Invoice (OrderNumber) is the primary order identifier. Covers dbo.Orders table, OrderDetails line items, financial info (price, amountPaid), order lifecycle, and related tables. NOTE: "tracking" alone is NOT an order — it refers to a production tracking (use katzkin-tracking skill instead).
version: 1.0.0
languages: sql, vb.net, csharp
---

# Katzkin Order — Domain Knowledge

## Overview

This skill provides domain knowledge about the structure of an **Order** in the Katzkin system: key fields, related tables, and commonly used queries.

Use when:
- Looking up, analyzing, or debugging a specific order
- Understanding how an order relates to production, installation, or rework
- Writing SQL queries for order data

---

## Main Table: `dbo.Orders`

One row = one order. PK: `IdOrder` (int, identity).

### Basic Info

| Column | Type | Description |
|--------|------|-------------|
| `IdOrder` | int | PK — unique order ID (internal key, used for joins) |
| `Invoice` | char | **Order Number (OrderNumber)** — the primary identifier used in everyday conversation, equivalent to OrderNumber |
| `InvoiceDate` | datetime | Date the order was created |
| `Status` | varchar | Order status |
| `ControlNo` | varchar | Control number (internal ref) |
| `OloeNumber` | varchar | OLOE number (online order ref) |
| `RANumber` | numeric | RA (Return Authorization) number |
| `InvoiceKey` | char | Invoice key |
| `Version` | varchar | Order version |
| `Deleted` | bit | Soft-delete flag |
| `Notes` | text | Free-form notes |
| `SpecialInstructions` | varchar | Special instructions |
| `LastUpdate` | datetime | Last updated timestamp |
| `WhoName` / `WhoDateTime` | varchar/datetime | Created by / created at |
| `WhoNameO` / `WhoDateTimeO` | varchar/datetime | Last modified by / modified at |

### Customer & Dealer

| Column | Type | Description |
|--------|------|-------------|
| `IdCustomer` | int | FK → `Customers.IdCustomer` |
| `CustomerName` | varchar | Customer name (snapshot at time of order) |
| `CustomerAddress1/2` | varchar | Customer address |
| `CustomerCity/State/ZipCode/Country` | varchar | Customer address |
| `Dealer` | varchar | Dealer name |
| `Installer` | varchar | Installer name |
| `IdCustomerType` | int | FK → `CustomerTypes.IdCustomerType` |
| `IdRetailCustomer` | int | FK → retail customer (if applicable) |
| `SFID` | varchar | Salesforce ID of the order in Salesforce |

### Retail Order Link

Retail orders are tied back to the consumer lead and CRM record so MainShell can keep the retail workflow aligned with Salesforce.

| Field | What it means |
|-------|---------------|
| `IdRetailCustomer` | The consumer record used when the order came from the retail channel |
| `SFID` | The Salesforce record ID that links the order back to the web lead / CRM flow |

### Ship-To

| Column | Type | Description |
|--------|------|-------------|
| `IdShiptoAddress` | int | FK → ship-to address |
| `ShiptoName` | varchar | Recipient name |
| `ShiptoAddress1/2` | varchar | Ship-to address |
| `ShiptoCity/State/ZipCode/Country` | varchar | Ship-to address |
| `IdShipVia` | int | FK → `ShipVia` — shipping method |
| `NoFreight` | bit | Free shipping flag |

### Financial & Billing

| Column | Type | Description |
|--------|------|-------------|
| `IdTerm` | int | FK → `Terms.IdTerm` — payment terms |
| `OnlineDiscount` | bit | Online discount applied |
| `PackageOrder` | bit | Package order flag |
| `Consigment` | bit | Consignment order flag |
| `CurrencyIsoCode` | varchar | Currency code (USD, CAD, …) |
| `ExchangeRate` | decimal | Exchange rate |
| `MoparInvoice` | varchar | Mopar invoice ref |
| `TaxName/Address/City/State/Zip/Country` | varchar | Tax information |

### Operational

| Column | Type | Description |
|--------|------|-------------|
| `IdSalesRep` | int | FK → `SalesReps.IdSalesRep` |
| `Printed` | bit | Whether the order has been printed |
| `PrintLab` | varchar | Print lab |
| `Warranty` | char | Warranty flag |
| `GoesToLimbo` | bit | Order is in limbo (on hold) |
| `Smart` | numeric | Smart order flag |
| `IsMainshell` | bit | Is a Mainshell order |
| `Edi` | int | EDI flag |
| `SideMark1/2/3` | varchar | Sidemark labels |
| `LabelsReference` | varchar | Label reference |
| `IdExternalOrder` | int | ID from external system |

---

## Key Child Tables

### `dbo.OrderDetails` — Order Line Items

One order has many line items. Join: `OrderDetails.IdOrder = Orders.IdOrder`

| Column | Type | Description |
|--------|------|-------------|
| `IdOrderDetail` | int | PK |
| `IdOrder` | int | FK → Orders |
| `Line` | int | Line sequence number |
| `IdItem` | int | FK → Items (product/kit ID) |
| `Description` | varchar | Item name — sourced from `Items.Description` |
| `IdColor` | int | FK → Colors |
| `Qty` | numeric | Quantity |
| `PO` | varchar | Purchase Order number |
| `Cost` / `Price` / `PriceSubstitute` | numeric | Cost / selling price |
| `AmountPaid` | numeric | **Amount already paid** |
| `Credit` | numeric | Credit amount |
| `ShippingCharges` | numeric | Shipping charges for this line |
| `Comm` / `Commision` | numeric | Commission |
| `DatePaid` | datetime | Date payment was received |
| `NoteToCustomer` | varchar | Note to customer |
| `ExoticDescription` | varchar | Exotic material description |
| `IdShipVia` | int | Per-line ship via |
| `WillCall` | varchar | Will-call pickup |

### `dbo.Productions` — Production Records

Each OrderDetail can have one or more production records. Join: `Productions.IdOrder = Orders.IdOrder`

| Column | Description |
|--------|-------------|
| `IdProduction` | PK |
| `IdItem` | Product |
| `IdPart` | Part number |
| `IdColor` / `IdColor2` | Primary / secondary color |
| `Tracking` | Tracking number |
| `Bin` | Bin location in warehouse |
| `IdLocation` | Production location |
| `IdSeatConfiguration/LeatherContent/Design/PerfOption/Finish` | Seat configuration |
| `Deleted` | Soft-delete |

### `dbo.Installations` — Installation History

Records when an order is installed. Has two FKs:
- `KitIdOrder` = order of the kit
- `InstallationIdOrder` = order of the installation

| Column | Description |
|--------|-------------|
| `IdInstallation` | PK |
| `KitTracking` / `InstallationTracking` | Tracking numbers |
| `Amount` | Dollar amount |
| `PmtNumber/Date` | Payment info |
| `CheckNumber/Date/Amount` | Check info |
| `Company` | Company code |
| `Comments` | Comments |

### Other Related Tables

| Table | Description |
|-------|-------------|
| `dbo.OrdersDataChanges` | Order-side change history (terms and schedule changes); supports the schedule-date audit flow from Terms Change |
| `dbo.ProductionsDataChanges` | Production-side schedule-date audit history; Lookup Tracking uses it to show old/new promised dates and who changed them |
| `dbo.OrderFors` | Vehicle info for the order |
| `dbo.OrdersChanges` | General change log |
| `dbo.OrderShipAddressHistory` | Shipping address history |
| `dbo.OrdersInstallerHistory` | Installer history |
| `dbo.OrdersXWarnings` | Warnings attached to an order |
| `dbo.Refunds` | Refund records |
| `dbo.Faxes` | Fax records (legacy) |

---

## Lookup Tables (Parent Tables)

| Table | FK in Orders | Description |
|-------|-------------|-------------|
| `Customers` | `IdCustomer` | Dealer/customer info |
| `CustomerTypes` | `IdCustomerType` | Customer type |
| `SalesReps` | `IdSalesRep` | Sales representative |
| `Terms` | `IdTerm` | Payment terms |
| `ShipVia` | `IdShipVia` | Shipping method |

---

## Common Queries

### View orders with full info
```sql
SELECT TOP 10
    o.IdOrder, o.Invoice, o.InvoiceDate, o.Status,
    o.CustomerName, o.Dealer, o.Installer,
    o.ControlNo, o.Notes, o.Deleted,
    o.WhoName, o.WhoDateTime
FROM dbo.Orders o
WHERE o.Deleted = 0
ORDER BY o.IdOrder DESC
```

### View line items of an order
```sql
SELECT od.Line, od.IdItem, i.Description, od.Qty,
       od.Price, od.Cost, od.AmountPaid, od.PO, od.NoteToCustomer
FROM dbo.OrderDetails od
INNER JOIN dbo.Items i ON od.IdItem = i.IdItem
WHERE od.IdOrder = <IdOrder>
ORDER BY od.Line
```

### Look up order by Invoice number
```sql
SELECT o.IdOrder, o.Invoice, o.InvoiceDate, o.Status,
       o.CustomerName, o.Dealer, o.Installer
FROM dbo.Orders o
WHERE o.Invoice = '<InvoiceNumber>'
  AND o.Deleted = 0
```

### View production records of an order
```sql
SELECT p.IdProduction, p.IdItem, i.Description, p.IdPart,
       p.IdColor, p.Tracking, p.Bin, p.Deleted
FROM dbo.Productions p
INNER JOIN dbo.Items i ON p.IdItem = i.IdItem
WHERE p.IdOrder = <IdOrder>
```

### View full lifecycle of an order
```sql
SELECT 'Order' AS Type, CAST(o.IdOrder AS varchar) AS Ref,
       o.InvoiceDate AS Date, o.Status AS Info
FROM dbo.Orders o WHERE o.IdOrder = <IdOrder>

UNION ALL
SELECT 'Detail', CAST(od.IdOrderDetail AS varchar),
       NULL, od.Description + ' x' + CAST(od.Qty AS varchar)
FROM dbo.OrderDetails od WHERE od.IdOrder = <IdOrder>

UNION ALL
SELECT 'Production', CAST(p.IdProduction AS varchar),
       NULL, 'Tracking: ' + CAST(p.Tracking AS varchar)
FROM dbo.Productions p WHERE p.IdOrder = <IdOrder>

UNION ALL
SELECT 'Rework', CAST(r.IdRework AS varchar),
       NULL, 'Tracking: ' + CAST(r.Tracking AS varchar)
FROM dbo.ReWorks r WHERE r.IdOrder = <IdOrder>

UNION ALL
SELECT 'Message', CAST(m.idMessage AS varchar),
       m.SendDate, m.KeyMessage
FROM dbo.Messages m WHERE m.IdOrder = <IdOrder>
```

---

## Relationship Diagram

```
Customers ──────────────────────────┐
SalesReps ───────────────────────┐  │
Terms ────────────────────────┐  │  │
ShipVia ──────────────────┐   │  │  │
CustomerTypes ──────────┐ │   │  │  │
                        │ │   │  │  │
                     dbo.Orders (IdOrder, Invoice)
                        │
         ┌──────────────┼──────────────────────┐
         │              │                      │
   OrderDetails    Productions            Installations
   (line items)    (manufacturing)        (KitIdOrder /
         │              │                  InstallationIdOrder)
         │              │
       IdItem         IdItem, IdPart, IdColor
       IdColor        IdSeatConfiguration...

         │
    ┌────┴────────────────────────────────┐
    │            │            │           │
  Messages   ReWorks    OrdersDataChanges  Faxes
  (internal)  (remake)   (change log)    (legacy)

    │
  OrderFors, OrdersChanges, OrderShipAddressHistory,
  OrdersInstallerHistory, OrdersXWarnings, Refunds,
  LimboHistory, LimboDetailsHistory, InventoryReturns
```


Skill này cung cấp kiến thức domain về cấu trúc một **Order (đơn hàng)** trong hệ thống Katzkin: các thông tin chính, bảng liên quan, và các query mẫu hay dùng.

Sử dụng khi:
- Cần tra cứu, phân tích, hoặc debug một order cụ thể
- Cần hiểu order liên kết với production, installation, rework như thế nào
- Cần viết SQL truy vấn dữ liệu order

---

## Bảng chính: `dbo.Orders`

Mỗi row = 1 đơn hàng. PK: `IdOrder` (int, identity).

### Nhóm thông tin cơ bản

| Column | Type | Ý nghĩa |
|--------|------|---------|
| `IdOrder` | int | PK — mã đơn hàng duy nhất (internal key, dùng để join) |
| `Invoice` | char | **Số invoice (OrderNumber)** — identifier chính dùng khi nói chuyện về order, tương đương OrderNumber |
| `InvoiceDate` | datetime | Ngày tạo đơn (invoice date) |
| `Status` | varchar | Trạng thái đơn hàng |
| `ControlNo` | varchar | Control number (ref nội bộ) |
| `OloeNumber` | varchar | OLOE number (online order ref) |
| `RANumber` | numeric | RA (Return Authorization) number |
| `InvoiceKey` | char | Key invoice |
| `Version` | varchar | Version của đơn |
| `Deleted` | bit | Soft-delete flag |
| `Notes` | text | Ghi chú tự do |
| `SpecialInstructions` | varchar | Hướng dẫn đặc biệt |
| `LastUpdate` | datetime | Lần cập nhật cuối |
| `WhoName` / `WhoDateTime` | varchar/datetime | Người tạo / thời điểm tạo |
| `WhoNameO` / `WhoDateTimeO` | varchar/datetime | Người sửa cuối / thời điểm |

### Nhóm khách hàng & dealer

| Column | Type | Ý nghĩa |
|--------|------|---------|
| `IdCustomer` | int | FK → `Customers.IdCustomer` |
| `CustomerName` | varchar | Tên customer (snapshot tại thời điểm order) |
| `CustomerAddress1/2` | varchar | Địa chỉ customer |
| `CustomerCity/State/ZipCode/Country` | varchar | Địa chỉ customer |
| `Dealer` | varchar | Tên dealer |
| `Installer` | varchar | Tên installer |
| `IdCustomerType` | int | FK → `CustomerTypes.IdCustomerType` |
| `IdRetailCustomer` | int | FK → retail customer (nếu có) |
| `SFID` | varchar | Salesforce ID của Order trên salesforce |

### Nhóm ship-to

| Column | Type | Ý nghĩa |
|--------|------|---------|
| `IdShiptoAddress` | int | FK → địa chỉ ship-to |
| `ShiptoName` | varchar | Tên người nhận |
| `ShiptoAddress1/2` | varchar | Địa chỉ ship-to |
| `ShiptoCity/State/ZipCode/Country` | varchar | Địa chỉ ship-to |
| `IdShipVia` | int | FK → `ShipVia` — phương thức vận chuyển |
| `NoFreight` | bit | Miễn phí vận chuyển |

### Nhóm tài chính & billing

| Column | Type | Ý nghĩa |
|--------|------|---------|
| `IdTerm` | int | FK → `Terms.IdTerm` — điều khoản thanh toán |
| `OnlineDiscount` | bit | Có áp dụng online discount |
| `PackageOrder` | bit | Order dạng package |
| `Consigment` | bit | Consignment order |
| `CurrencyIsoCode` | varchar | Mã tiền tệ (USD, CAD, ...) |
| `ExchangeRate` | decimal | Tỷ giá |
| `MoparInvoice` | varchar | Mopar invoice ref |
| `TaxName/Address/City/State/Zip/Country` | varchar | Thông tin tax |

### Nhóm operational

| Column | Type | Ý nghĩa |
|--------|------|---------|
| `IdSalesRep` | int | FK → `SalesReps.IdSalesRep` |
| `Printed` | bit | Đã in chưa |
| `PrintLab` | varchar | Lab in |
| `Warranty` | char | Warranty flag |
| `GoesToLimbo` | bit | Order đang ở limbo (tạm giữ) |
| `Smart` | numeric | Smart order flag |
| `IsMainshell` | bit | Là Mainshell order |
| `Edi` | int | EDI flag |
| `SideMark1/2/3` | varchar | Sidemark labels |
| `LabelsReference` | varchar | Tham chiếu label |
| `IdExternalOrder` | int | ID từ hệ thống ngoài |

---

## Bảng con trực tiếp (quan trọng nhất)

### `dbo.OrderDetails` — Line items của order

1 order có nhiều line items. Join: `OrderDetails.IdOrder = Orders.IdOrder`

| Column | Type | Ý nghĩa |
|--------|------|---------|
| `IdOrderDetail` | int | PK |
| `IdOrder` | int | FK → Orders |
| `Line` | int | Số thứ tự dòng |
| `IdItem` | int | FK → Items (mã sản phẩm/kit) |
| `Description` | varchar | Tên item — lấy từ `Items.Description` |
| `IdColor` | int | FK → Colors |
| `Qty` | numeric | Số lượng |
| `PO` | varchar | Purchase Order number |
| `Cost` / `Price` / `PriceSubstitute` | numeric | Giá vốn / giá bán |
| `AmountPaid` | numeric | **Số tiền đã được thanh toán** |
| `Credit` | numeric | Credit amount |
| `ShippingCharges` | numeric | Phí ship của line này |
| `Comm` / `Commision` | numeric | Hoa hồng |
| `DatePaid` | datetime | Ngày được thanh toán |
| `NoteToCustomer` | varchar | Ghi chú cho customer |
| `ExoticDescription` | varchar | Mô tả exotic material |
| `IdShipVia` | int | Ship via riêng của line |
| `WillCall` | varchar | Will-call pickup |

### `dbo.Productions` — Lệnh sản xuất

Mỗi OrderDetail có thể có 1+ production records. Join: `Productions.IdOrder = Orders.IdOrder`

| Column | Ý nghĩa |
|--------|---------|
| `IdProduction` | PK |
| `IdItem` | Sản phẩm |
| `IdPart` | Part number |
| `IdColor` / `IdColor2` | Màu chính / màu phụ |
| `Tracking` | Tracking number |
| `Bin` | Bin location trong kho |
| `IdLocation` | Vị trí sản xuất |
| `IdSeatConfiguration/LeatherContent/Design/PerfOption/Finish` | Cấu hình ghế |
| `Deleted` | Soft-delete |

### `dbo.Installations` — Lịch sử installation

Record khi order được install. Có 2 FK:
- `KitIdOrder` = order của kit
- `InstallationIdOrder` = order của installation

| Column | Ý nghĩa |
|--------|---------|
| `IdInstallation` | PK |
| `KitTracking` / `InstallationTracking` | Tracking numbers |
| `Amount` | Số tiền |
| `PmtNumber/Date` | Thông tin payment |
| `CheckNumber/Date/Amount` | Thông tin check |
| `Company` | Company code |
| `Comments` | Ghi chú |

### `dbo.OrdersDataChanges` — Lịch sử thay đổi

Track các thay đổi lịch sử trên order (schedule, terms, v.v.). Schedule-date history is split between the order-side audit rows (`OrdersDataChanges`) and the production-side rows (`ProductionsDataChanges`) so support can answer both invoice-level and tracking-level questions.

### `dbo.OrderFors` — Order for vehicle info
### `dbo.OrdersChanges` — Change log tổng quát
### `dbo.OrderShipAddressHistory` — Lịch sử địa chỉ ship
### `dbo.OrdersInstallerHistory` — Lịch sử installer
### `dbo.OrdersXWarnings` — Warnings gắn với order
### `dbo.Productions` — Production records (xem trên)
### `dbo.Refunds` — Hoàn tiền
### `dbo.Faxes` — Fax records (legacy)

---

## Bảng lookup (parent tables)

| Bảng | FK trong Orders | Mô tả |
|------|----------------|-------|
| `Customers` | `IdCustomer` | Thông tin dealer/customer |
| `CustomerTypes` | `IdCustomerType` | Loại customer |
| `SalesReps` | `IdSalesRep` | Sales representative |
| `Terms` | `IdTerm` | Điều khoản thanh toán |
| `ShipVia` | `IdShipVia` | Phương thức vận chuyển |

---

## Query mẫu hay dùng

### Xem order với đầy đủ thông tin
```sql
SELECT TOP 10
    o.IdOrder, o.InvoiceDate, o.Status,
    o.CustomerName, o.Dealer, o.Installer,
    o.ControlNo, o.Notes, o.Deleted,
    o.WhoName, o.WhoDateTime
FROM dbo.Orders o
WHERE o.Deleted = 0
ORDER BY o.IdOrder DESC
```

### Xem line items của một order
```sql
SELECT od.Line, od.IdItem, i.Description,, od.Qty,
       od.Price, od.Cost, od.PO, od.NoteToCustomer, od.AmountPaid
FROM dbo.OrderDetails od
inner join items i on od.IdItem = i.IdItem
WHERE od.IdOrder = <IdOrder>
ORDER BY od.Line
```

### Xem production records của một order
```sql
SELECT p.IdProduction, p.IdItem, i.Description, p.IdPart,
       p.IdColor, p.Tracking, p.Bin, p.Deleted
FROM dbo.Productions p
inner join items i on p.IdItem = i.IdItem
WHERE p.IdOrder = <IdOrder>
```

### Xem toàn bộ lifecycle của một order
```sql
SELECT 'Order' AS Type, CAST(o.IdOrder AS varchar) AS Ref,
       o.InvoiceDate AS Date, o.Status AS Info
FROM dbo.Orders o WHERE o.IdOrder = <IdOrder>

UNION ALL
SELECT 'Detail', CAST(od.IdOrderDetail AS varchar),
       NULL, od.Description + ' x' + CAST(od.Qty AS varchar)
FROM dbo.OrderDetails od WHERE od.IdOrder = <IdOrder>

UNION ALL
SELECT 'Production', CAST(p.IdProduction AS varchar),
       NULL, 'Tracking: ' + CAST(p.Tracking AS varchar)
FROM dbo.Productions p WHERE p.IdOrder = <IdOrder>

UNION ALL
SELECT 'Rework', CAST(r.IdRework AS varchar),
       NULL, 'Tracking: ' + CAST(r.Tracking AS varchar)
FROM dbo.ReWorks r WHERE r.IdOrder = <IdOrder>

UNION ALL
SELECT 'Message', CAST(m.idMessage AS varchar),
       m.SendDate, m.KeyMessage
FROM dbo.Messages m WHERE m.IdOrder = <IdOrder>
```

---

## Sơ đồ quan hệ tóm tắt

```
Customers ──────────────────────────┐
SalesReps ───────────────────────┐  │
Terms ────────────────────────┐  │  │
ShipVia ──────────────────┐   │  │  │
CustomerTypes ──────────┐ │   │  │  │
                        │ │   │  │  │
                     dbo.Orders (IdOrder)
                        │
         ┌──────────────┼──────────────────────┐
         │              │                      │
   OrderDetails    Productions            Installations
   (line items)    (manufacturing)        (KitIdOrder /
         │              │                  InstallationIdOrder)
         │              │
       IdItem         IdItem, IdPart, IdColor
       IdColor        IdSeatConfiguration...

         │
    ┌────┴────────────────────────────────┐
    │            │            │           │
  Messages   ReWorks    OrdersDataChanges  Faxes
  (internal)  (remake)   (change log)    (legacy)

    │
  OrderFors, OrdersChanges, OrderShipAddressHistory,
  OrdersInstallerHistory, OrdersXWarnings, Refunds,
  LimboHistory, LimboDetailsHistory, InventoryReturns
```
