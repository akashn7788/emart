# e-MART: Requirements

**Version:** 1.0
**Last updated:** 5 Dec 2026
**Source:** e-MART BRD v1.2 and project synopsis, reviewed and refined for the MVP

## 1. Actors

| Actor | What they can do |
|---|---|
| **Visitor** (not logged in) | Browse categories, view products and both price tags, filter by brand and price, register, log in |
| **Member** (logged in) | Everything a Visitor can do, plus cart, checkout, payment at the member price, view and print the invoice |
| **Cardholder** (member with an e-MART loyalty card) | Everything a Member can do, plus the cardholder price, earning e-points and redeeming e-points on offers |
| Payment gateway (external system) | Approves or declines a payment. Simulated in the MVP. |
| Email service (external system) | Sends the invoice to the customer. Planned for after the MVP. |

> The e-MART card is a **loyalty card** issued by e-MART. It is not a payment card. Payment is done separately (card or internet banking, simulated in the MVP).

## 2. Business Rules

| ID | Rule |
|---|---|
| BR-1 | Every product has a **member price (MRP)** and a **cardholder price**. Members pay the MRP; cardholders pay the cardholder price. |
| BR-2 | Only logged-in users can add items to the cart and purchase. Visitors can browse only. |
| BR-3 | A cardholder earns e-points equal to **10% of the amount paid in money** on a purchase. |
| BR-4 | A product may have a cardholder **e-points offer**: partial (money + points, e.g. ₹8,000 + 600 points) or total (points only). |
| BR-5 | A member who is not a cardholder pays the MRP and cannot earn or redeem e-points. |
| BR-6 | e-points are deducted and credited **only when the payment succeeds**, in the same database transaction as the order. |
| BR-7 | A cardholder can choose an e-points offer only if their e-points balance covers the points required. |
| BR-8 | Prices are in Indian Rupees (₹) and are **inclusive of all taxes**, as MRP is in India. No separate tax line in the MVP. |

## 3. Design Decisions

| ID | Decision | Reason |
|---|---|---|
| D-1 | The cart requires login and is stored in the database, linked to the user. | Works across devices and keeps one source of truth. A guest cart in the browser would need merge logic on login, which is out of scope for the MVP. |
| D-2 | e-points have no fixed cash value. They can only be used through offers defined on a product. | Matches the BRD examples, where each product defines its own points offer, and avoids inventing a conversion rate. |
| D-3 | e-points are whole numbers. Points earned are rounded **down** (10% of ₹1,255 = 125 points). | Avoids fractional points and never over-credits. |

## 4. User Stories

### Browsing
**US-1:** As a visitor, I want to browse categories and subcategories, so that I can find products I'm interested in.

**US-2:** As a visitor, I want to see both the member price and the cardholder price on each product, so that I understand the benefit of an e-MART card.

**US-3:** As a visitor, I want to filter products by brand and price range, so that I find relevant products quickly.
- If no product matches the filter, a "No products found" message is shown.
- Only products of the current category that match **all** selected filters are shown.

### Account
**US-4:** As a visitor, I want to register with my details, so that I can become a member and buy products.
- Registration fails if the email is already registered.
- The password is never stored in plain text.

**US-5:** As a member, I want to log in with my email and password, so that I can access my cart and buy products.
- Wrong email or password shows one generic error, without revealing which one was wrong.

### Cart
**US-6:** As a member, I want to add a product to my cart, so that I can buy several items in one order.
- If I'm not logged in, I'm sent to the login page.
- A new item is added with quantity 1. The total item count and bill amount update immediately.

**US-7:** As a member, I want to change the quantity of an item or remove it from my cart, so that my order contains exactly what I want.
- Quantity must be at least 1. Setting it to 0 is not allowed; I use Remove instead.

### Checkout and payment
**US-8:** As a member, I want to check out and review my invoice before paying, so that I can confirm the items, prices and delivery address.
- My name and billing address are pre-filled from my profile; the shipping address can be changed.
- Cancel empties the cart and takes me to the home page.

**US-9:** As a member, I want to pay for my order, so that my purchase is completed.
- On success, the order is saved, the cart is emptied and a confirmation is shown.
- On failure, nothing is saved and my cart stays as it was.

**US-10:** As a member, I want to print my invoice, so that I have a record of my purchase.

### Cardholder
**US-11:** As a cardholder, I want the cardholder price applied automatically in my cart, so that I always get my loyalty discount.

**US-12:** As a cardholder, I want to buy a product using its e-points offer, so that I spend less money.
- The offer option is shown only on products that have an offer.
- I cannot choose the offer if my e-points balance is lower than the points required.

**US-13:** As a cardholder, I want to earn e-points on my purchases, so that I can use them on future offers.
- Points are credited only after a successful payment (BR-6).
- Points are calculated on the money paid, not on the points used (BR-3).

**US-14:** As a cardholder, I want my invoice to show my total savings and the e-points earned and used, so that I can see the value of my card.

## 5. Gaps Found in the BRD

| ID | Question the BRD doesn't answer | My assumption |
|---|---|---|
| G-1 | Are e-points earned on a purchase partly paid with points? On which amount? | Earned on the money part only (BR-3). |
| G-2 | What happens if the points balance is too low for an offer? | The offer cannot be selected (BR-7). |
| G-3 | Is 10% of an odd amount a fractional point? | Rounded down to a whole number (D-3). |
| G-4 | When are points credited and debited: at checkout or after payment? | Only after a successful payment, in one transaction (BR-6). |
| G-5 | Do e-points expire? | No expiry in the MVP. |
| G-6 | The DB design has a tax column, but the BRD defines no tax rule. | Prices are tax-inclusive (BR-8). |
| G-7 | The BRD examples use $, while the sample data looks like ₹ amounts. | ₹ (INR) is used throughout (BR-8). |

## 6. Out of Scope for the MVP

Store pickup and store search, emailed invoice, PDF invoice, e-MART card application form, admin panel, multilingual site, static pages, real payment gateway, legacy browser support.
