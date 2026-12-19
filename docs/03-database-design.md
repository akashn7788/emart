# e-MART: Database Design

**Version:** 1.0
**Last updated:** 5 Dec 2026
**Database:** Microsoft SQL Server, managed with EF Core Code First migrations

## 1. ER Diagram

```mermaid
erDiagram
    Users ||--o{ CartItems : "has"
    Users ||--o{ Orders : "places"
    Categories ||--o{ Categories : "parent of"
    Categories ||--o{ Products : "contains"
    Brands ||--o{ Products : "makes"
    Products ||--o{ CartItems : "added as"
    Products ||--o{ OrderItems : "sold as"
    Orders ||--|{ OrderItems : "contains"

    Users {
        int UserId PK
        nvarchar FullName
        nvarchar Email UK
        nvarchar PasswordHash
        nvarchar PhoneNumber
        nvarchar Address
        bit IsCardholder
        int EPointsBalance
        datetime2 CreatedAt
    }
    Categories {
        int CategoryId PK
        nvarchar Name
        int ParentCategoryId FK "NULL for top level"
        nvarchar ImageUrl
    }
    Brands {
        int BrandId PK
        nvarchar Name UK
    }
    Products {
        int ProductId PK
        int CategoryId FK
        int BrandId FK
        nvarchar Name
        nvarchar ShortDescription
        nvarchar LongDescription
        nvarchar ImageUrl
        decimal Mrp
        decimal CardholderPrice
        decimal OfferPrice "NULL if no offer"
        int OfferPoints "NULL if no offer"
        bit IsActive
    }
    CartItems {
        int CartItemId PK
        int UserId FK
        int ProductId FK
        int Quantity
        bit UseEPointsOffer
        datetime2 AddedAt
    }
    Orders {
        int OrderId PK
        int UserId FK
        datetime2 OrderDate
        nvarchar ShippingAddress
        decimal TotalMrp
        decimal TotalAmountPaid
        decimal TotalSavings
        int EPointsRedeemed
        int EPointsEarned
        nvarchar Status
    }
    OrderItems {
        int OrderItemId PK
        int OrderId FK
        int ProductId FK
        nvarchar ProductName
        int Quantity
        decimal Mrp
        decimal UnitPricePaid
        int EPointsPerUnit
        decimal LineTotal
    }
```

## 2. Tables

### Users
Members and cardholders. Visitors are anonymous and not stored.

| Column | Type | Constraints |
|---|---|---|
| UserId | int | PK, identity |
| FullName | nvarchar(100) | NOT NULL |
| Email | nvarchar(256) | NOT NULL, **UNIQUE** |
| PasswordHash | nvarchar(500) | NOT NULL |
| PhoneNumber | nvarchar(15) | NULL |
| Address | nvarchar(500) | NULL (used as billing address) |
| IsCardholder | bit | NOT NULL, default 0 |
| EPointsBalance | int | NOT NULL, default 0, **CHECK ≥ 0** |
| CreatedAt | datetime2 | NOT NULL, default UTC now |

### Categories
One self-referencing table for the whole tree (Electronics → Cameras → DSLR).

| Column | Type | Constraints |
|---|---|---|
| CategoryId | int | PK, identity |
| Name | nvarchar(100) | NOT NULL |
| ParentCategoryId | int | NULL, FK → Categories.CategoryId |
| ImageUrl | nvarchar(500) | NULL |

Unique index on (ParentCategoryId, Name): no two subcategories with the same name under one parent.

### Brands

| Column | Type | Constraints |
|---|---|---|
| BrandId | int | PK, identity |
| Name | nvarchar(100) | NOT NULL, **UNIQUE** |

### Products

| Column | Type | Constraints |
|---|---|---|
| ProductId | int | PK, identity |
| CategoryId | int | NOT NULL, FK → Categories |
| BrandId | int | NOT NULL, FK → Brands |
| Name | nvarchar(200) | NOT NULL |
| ShortDescription | nvarchar(500) | NULL |
| LongDescription | nvarchar(max) | NULL |
| ImageUrl | nvarchar(500) | NULL |
| Mrp | decimal(10,2) | NOT NULL, CHECK > 0 |
| CardholderPrice | decimal(10,2) | NOT NULL, CHECK > 0 and ≤ Mrp |
| OfferPrice | decimal(10,2) | NULL. Money part of the e-points offer; 0 for a points-only offer |
| OfferPoints | int | NULL. Points part of the offer |
| IsActive | bit | NOT NULL, default 1 |

CHECK: either both offer columns are NULL (no offer), or OfferPoints > 0 and 0 ≤ OfferPrice < CardholderPrice.

### CartItems
One row per product in a user's cart. No separate Cart table: each user has exactly one cart, so the user *is* the cart (decision D-1).

| Column | Type | Constraints |
|---|---|---|
| CartItemId | int | PK, identity |
| UserId | int | NOT NULL, FK → Users |
| ProductId | int | NOT NULL, FK → Products |
| Quantity | int | NOT NULL, CHECK ≥ 1 |
| UseEPointsOffer | bit | NOT NULL, default 0 |
| AddedAt | datetime2 | NOT NULL, default UTC now |

Unique index on (UserId, ProductId): adding the same product again increases the quantity instead of creating a second row.

### Orders
One row per successful purchase. The invoice page is a view of an order.

| Column | Type | Constraints |
|---|---|---|
| OrderId | int | PK, identity |
| UserId | int | NOT NULL, FK → Users |
| OrderDate | datetime2 | NOT NULL, default UTC now |
| ShippingAddress | nvarchar(500) | NOT NULL |
| TotalMrp | decimal(10,2) | NOT NULL. What the items would cost at MRP |
| TotalAmountPaid | decimal(10,2) | NOT NULL. Money actually paid |
| TotalSavings | decimal(10,2) | NOT NULL. TotalMrp − TotalAmountPaid |
| EPointsRedeemed | int | NOT NULL, default 0 |
| EPointsEarned | int | NOT NULL, default 0 |
| Status | nvarchar(20) | NOT NULL, default 'Paid' |

### OrderItems
Line items of an order. Prices and the product name are **snapshots** copied at purchase time, so old invoices never change when a product is edited.

| Column | Type | Constraints |
|---|---|---|
| OrderItemId | int | PK, identity |
| OrderId | int | NOT NULL, FK → Orders |
| ProductId | int | NOT NULL, FK → Products |
| ProductName | nvarchar(200) | NOT NULL (snapshot) |
| Quantity | int | NOT NULL, CHECK ≥ 1 |
| Mrp | decimal(10,2) | NOT NULL (snapshot) |
| UnitPricePaid | decimal(10,2) | NOT NULL. Money charged per unit |
| EPointsPerUnit | int | NOT NULL, default 0 |
| LineTotal | decimal(10,2) | NOT NULL. UnitPricePaid × Quantity |

## 3. Delete Behaviour

| Relationship | On delete | Why |
|---|---|---|
| Users → CartItems | Cascade | A cart has no meaning without its user |
| Orders → OrderItems | Cascade | Line items belong to their order |
| Users → Orders | Restrict | Order history must never disappear silently |
| Categories → Products, Brands → Products | Restrict | Can't delete a category or brand that still has products |
| Products → CartItems, Products → OrderItems | Restrict | Products are deactivated (IsActive = 0), never deleted |
| Categories → Categories (parent) | Restrict | Can't delete a category that has subcategories |

## 4. Design Decisions

| ID | Decision | Reason |
|---|---|---|
| D-4 | Money columns use `decimal(10,2)`, never `float` | `float` is binary floating point: 0.1 + 0.2 ≠ 0.3. Money needs exact values. |
| D-5 | All keys are `int identity` surrogate keys | Natural values (email, codes) can change; a surrogate key never needs to. |
| D-6 | Categories use a `ParentCategoryId` FK instead of text codes | The database enforces that a parent exists; text codes can't be enforced. |
| D-7 | Brand is a separate table | Gives a clean brand dropdown for filtering and prevents spelling variants ("Pentex" vs "Pentax"). |
| D-8 | Cardholder data (IsCardholder, EPointsBalance) lives in Users | It's a 1:1 attribute of the user. A separate table would add a join with no benefit in the MVP. |
| D-9 | One e-points offer per product, stored as columns on Products | The BRD describes at most one offer per item. A separate Offers table can come later if needed. |
| D-10 | No stock tracking in the MVP | The BRD doesn't mention stock. Listed as a future improvement. |
| D-11 | Text columns use `nvarchar` | Supports Unicode, e.g. names in Hindi or Marathi. |
| D-12 | Dates are stored in UTC (`datetime2`) | Avoids time-zone bugs when the server (Azure) and users are in different zones. |

## 5. Changes from the Original CDAC Design

| Original design | Problem | My design |
|---|---|---|
| Category Master stores categories, products ("Canon D100 DSLR") and offers ("Sp offer on SONY Bravia") in one table | Mixes three different kinds of data | Separate Categories and Products; offers are columns on Products |
| Hierarchy built with 3-letter text codes (Cat-id, SubCat-id) | The DB can't enforce codes; sample data already has `SubCat-id = "Home Theatre"` instead of a code | Integer `ParentCategoryId` FK |
| No brand anywhere | The BRD requires a brand filter | Brands table + FK on Products |
| "Points 2b redm" only | Can't express "₹8,000 + 600 points" | OfferPrice + OfferPoints |
| No users or cart tables | Login, e-points balance and cart have nowhere to live | Users, CartItems |
| Invoice has a separate tax column | No tax rule in the BRD | Prices are tax-inclusive (BR-8) |
| Invoice has no points earned, ship-to address or status | Required by the BRD's invoice page | Added to Orders |
| Config Master and Prod-Dtl (product specifications) | Not needed for any MVP story | Left out; LongDescription holds the specs |
