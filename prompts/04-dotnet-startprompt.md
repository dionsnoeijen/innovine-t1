Build a "Quote Tool" following the in-house .NET conventions
(reference: AGENTS.md from the team's reference solution).

**Deliberate deviation:** dev and runtime fully dockerized on Linux.
No local .NET install, no Visual Studio.
Architecture stays one-to-one as in AGENTS.md.

Respect `DESIGN.md` for all visual choices.

## Solution structure
- QuoteTool.UI — MVC web app (controllers, views, Program.cs)
- QuoteTool.UI.Core — processors, commands, queries, EF context, validators
- QuoteTool.UI.Domain — interfaces, models, constants
- (QuoteTool.Database — leave out of the demo)

## Stack
- .NET 10
- ASP.NET Core MVC (no Web API + SPA)
- ASP.NET Core Identity with Guid keys, local only
- EF Core + SQL Server (in containers)
- Frontend: simple — MVC views + Bootstrap 5 via CDN
  (Vite + ClientApp deliberately omitted for demo scope)

## Dockerization
- Multi-stage `Dockerfile` for the UI:
  - build stage on `mcr.microsoft.com/dotnet/sdk:10.0`
  - runtime stage on `mcr.microsoft.com/dotnet/aspnet:10.0`
- `docker-compose.yml` with two services:
  - `app` (built from Dockerfile) — listens internally on port 8080
  - `db` on `mcr.microsoft.com/mssql/server:2022-latest`,
    SA password via `.env`, named volume for data
- Both on external network `host-traefik`
- Traefik labels on `app`:
  - `traefik.enable=true`
  - `traefik.docker.network=host-traefik`
  - Router name `quote-net`,
    rule `Host(\`quote-net.demo.home\`)`,
    entrypoint `web`, service port 8080
- `ASPNETCORE_URLS=http://+:8080` in the container
- Connection string via env: `ConnectionStrings__DefaultConnection`

## Architecture
- Layered: Controller → Processor → Command/Query → DB
- Thin controllers — only route, auth, model prep, processor call
- Processors hold use-case logic, NEVER DbContext
- Commands for mutations, Queries for reads (CQRS-lite)
- Microsoft DI with naming convention `I{ClassName}` ↔ `{ClassName}`
- Domain assembly holds interfaces, Core the implementations

## Validation & mutations
- FluentValidation, `AbstractValidator<T>` derived classes
- Validators in Core, abstractions in Domain
- Mutations return `ValidatedResult<T>`
- Audit extensions: `SaveAsync()` / `Save()` set `CreatedBy`,
  `CreatedOnUtc`, `LastModifiedBy`, `LastModifiedOnUtc`

## Identity
- `AddIdentity<ApplicationUser, ApplicationRole>().AddEntityFrameworkStores<QuoteToolContext>()`
- Permission-based authorization via `[Authorize(...)]` with constants
- Migrations via `IdentityMigrationContext` per the reference solution

## Domain logic (processors)
- Quote-number generator: year + incrementing (2026-0001)
- Total calculation: lines → subtotal → discount → VAT → total
- Status workflow: draft → sent → accepted | rejected
- Discount strategies: Strategy pattern with `IDiscountStrategy`
  in Domain, implementations in Core, via DI

## Entities
- ApplicationUser : IdentityUser<Guid> — name, role
- Customer: company_name, contact_person, email, phone, address
- Product: name, description, unit_price, vat_rate
- Quote: number, customer_id, user_id, date, expiration_date,
  status, discount_pct, note
- QuoteLine: quote_id, product_id, quantity,
  unit_price_snapshot, discount_pct

## Seed (idempotent)
- Two test users via `IdentitySeeder` with permissions
- 6 customers, varied across sectors
- 15 products with realistic prices
- 5 sample quotes spread across all statuses

## Run instructions (include in the README)
- `docker compose up -d` starts app + db
- App reachable at `http://quote-net.demo.home`
  via Tailscale (Traefik routes it)
- `docker compose logs -f app` for logs
- `docker compose exec app dotnet ef database update` for migrations
