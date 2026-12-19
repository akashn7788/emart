# e-MART

An online store where customers browse products by category, filter by brand and price, and check out with a cart. Members pay the MRP; e-MART loyalty cardholders get a lower price and earn and redeem e-points.

> **Status: in progress.** Built step by step as a full-stack learning project. MVP target: 31 Dec 2026.
> See the [project plan](docs/01-project-plan.md) for the current milestone.

## Features (MVP)

- [ ] Registration and login with JWT
- [ ] Category and subcategory browsing
- [ ] Product list with brand and price-range filters
- [ ] Cart stored in the database
- [ ] Checkout with member price vs cardholder price
- [ ] e-points earned and redeemed in one database transaction
- [ ] Simulated payment and printable invoice
- [ ] Deployed to Microsoft Azure with CI/CD

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (JavaScript, Vite) |
| Backend | ASP.NET Core Web API (.NET 10), C# |
| Data access | Entity Framework Core 10 |
| Database | Microsoft SQL Server |
| Auth | JWT |
| Testing | xUnit, Postman |
| Hosting | Microsoft Azure |

## Repository Structure

```
emart/
├── backend/     ASP.NET Core Web API (Api → Business → Data)
├── frontend/    React app
└── docs/        Plan, requirements, database design, architecture
```

## Documentation

- [Project plan](docs/01-project-plan.md)
- [Requirements](docs/02-requirements.md)
- [Database design](docs/03-database-design.md)

## Getting Started

Setup instructions will be added once the backend and frontend are in place.

## Author

Aakash Nerkar
