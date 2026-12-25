# e-MART: Project Plan

**Version:** 2.3
**Last updated:** 25 Dec 2026
**Status:** Phase 0 complete. Phase 1 Parts 1–2 complete (branch protection, PR workflow, backend solution). Phase 1 Part 3 (EF Core) next.

## 1. Goal

I am rebuilding e-MART, an online store originally built as a CDAC group project, as a solo full-stack application from scratch. The target is a functional, tested and deployed MVP by **4 Jan 2027**, where I can explain every layer from the React UI down to the database.

The repository is public from day one, so it can be linked on my resume while the work is in progress. The README always shows the current status honestly.

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React (JavaScript, Vite), HTML, CSS |
| Backend | ASP.NET Core Web API (.NET 10 LTS), C# |
| Data access | Entity Framework Core 10 (Code First, migrations) |
| Database | Microsoft SQL Server 2022 Express (local), Azure SQL (cloud) |
| Authentication | JWT |
| Testing | xUnit (backend), Postman (API) |
| Source control | Git and GitHub (monorepo, feature branches, pull requests) |
| Hosting | Microsoft Azure: App Service (API), Azure SQL, Static Web Apps (React) |
| CI/CD | GitHub Actions |

### Stack decisions

- **.NET 10 instead of .NET 8:** .NET 8 reached end of support on 10 Nov 2026. .NET 10 is the current LTS release.
- **Layered monolith instead of microservices:** a single deployable API with clear layers is the right size for this scope. Microservices would add network, deployment and data-consistency complexity without a real benefit.
- **Three backend projects (Api → Business → Data):** the compiler enforces the dependency direction, so a controller cannot use the DbContext directly. Clean Architecture was considered and rejected as overengineering for this MVP.
- **Monorepo:** one repository with `backend/`, `frontend/` and `docs/`. One history and one README for the whole application. Separate repositories make sense only when separate teams ship on separate schedules.
- **JavaScript instead of TypeScript:** keeps the frontend learning curve focused on React itself. TypeScript is a candidate for a later iteration.

## 3. Repository Structure

```
emart/
├── backend/
│   ├── src/
│   │   ├── EMart.Api/          controllers, middleware, Program.cs
│   │   ├── EMart.Business/     services, DTOs, validation, business rules
│   │   └── EMart.Data/         entities, DbContext, migrations
│   └── tests/
│       └── EMart.Tests/        xUnit tests
├── frontend/                   React + Vite
├── docs/                       plan, requirements, DB design, architecture, API, notes
├── .gitignore
├── .gitattributes
└── README.md
```

## 4. MVP Scope

### Must have
- User registration and login (JWT)
- Category and subcategory browsing
- Product list with brand and price-range filters
- Cart: add item, change quantity, remove item
- Checkout with member price vs cardholder price, and e-points (earn and redeem), executed in a database transaction
- Simulated payment
- Printable invoice page
- Deployment to Azure with CI/CD

### If time permits
- Invoice emailed to the customer
- Invoice as PDF
- Store pickup selection

### Out of scope
- Legacy browser support (IE6, Netscape) listed in the original BRD
- Multilingual site
- e-MART card application form
- Static pages (About, Careers, Partners, Contact)
- Admin panel
- Real payment gateway

## 5. Milestones

### Availability

- **22–23 Dec:** office days, about 5–6 hours per day on e-MART.
- **24 Dec – 4 Jan:** leave. About half of each day on e-MART; the other half on interview preparation and other learning.
- The learning notes in `docs/notes/` double as interview preparation, so the two halves support each other.

If a day runs short, scope is cut (fewer tests, simpler UI), never understanding.

Phase 0 took two days and 21 Dec was missed (MVP moved from 31 Dec to 2 Jan). Phase 1 then took until 25 Dec, so the 3–4 Jan buffer was used and the MVP moved to 4 Jan. **There is no buffer left:** if another day slips, Phases 4 and 5 (cart and checkout) are merged and the React styling is kept minimal.

| Date | Phase | Milestone | Status |
|---|---|---|---|
| Sat 19 – Sun 20 Dec | 0 | Local repository, docs, first commits, pushed to public GitHub repo | ✅ Done (3 commits) |
| Tue 22 – Wed 23 Dec | 1 | Part 1: branch protection, first feature branch, PR #1 | ✅ Done |
| Thu 24 – Fri 25 Dec | 1 | Part 2: solution and projects, transitive-reference experiment, PR #2 | ✅ Done |
| Fri 25 Dec | 1 | Part 3: entities, DbContext, Fluent API, migrations, seed data | |
| Sat 26 Dec | 2 | Catalog API: categories, products, brand and price filters | |
| Sun 27 Dec | 3 | Registration, password hashing, login, JWT | |
| Mon 28 Dec | 4 | Cart API | |
| Tue 29 Dec | 5 | Checkout API: pricing, e-points, simulated payment, order in one transaction | |
| Wed 30 Dec | 6 | Global exception handling, validation, logging, unit tests | |
| Thu 31 Dec | 7 | React setup, routing, category and product pages | |
| Fri 1 Jan | 7 | Login, registration and cart UI | |
| Sat 2 Jan | 7 | Checkout and invoice UI, end-to-end flow | |
| Sun 3 Jan | 8 | Azure deployment and GitHub Actions CI/CD | |
| Mon 4 Jan | 9 | README, architecture doc, screenshots. MVP complete | |

## 6. Working Method

Every phase follows the same loop: concept (why, what, how) → build together → assignment → review → commit → update docs → interview questions.

- `main` always builds and runs.
- Each phase is built on a feature branch (`feature/catalog-api`) and merged through a pull request.
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`).
- Secrets (connection strings, JWT key) never go into the repository: User Secrets locally, App Service configuration in Azure.

## 7. Documentation

| File | Content |
|---|---|
| `docs/01-project-plan.md` | This plan |
| `docs/02-requirements.md` | Actors, business rules, user stories, BRD gaps |
| `docs/03-database-design.md` | ER diagram, tables, constraints, design decisions |
| `docs/04-architecture.md` | Layers and the request flow from React to SQL Server (Phase 1) |
| `docs/05-api-reference.md` | Endpoints, requests, responses, status codes (from Phase 2) |
| `docs/notes/` | One learning note per phase, with interview Q&A (`phase-0-git-basics.md` done, `phase-1-backend-setup.md` Parts 1–2 done) |

## 8. Open Points in the Requirements

- **e-points:** the BRD says cardholders earn e-points equal to 10% of the purchase amount, but does not define whether points are earned on the part of a purchase paid with points. Decision: earned on the money part only (BR-3).
- **Invoice:** the BRD says the invoice should *preferably* be a PDF; the synopsis requires an emailed copy. Both are in "if time permits".

## 9. Development Environment (verified 19 Dec 2026)

| Tool | Version |
|---|---|
| OS | Windows 11 |
| .NET SDK | 10.0.400 (runtimes 8.0.30, 9.0.19, 10.0.11) |
| Node.js / npm | 26.13.1 / 11.20.0 |
| SQL Server | 2022 Express (16.0.1000.6), SSMS 22 |
| IDEs | Visual Studio 2026, VS Code 1.151.1 |
| Git | 2.54.0 |
