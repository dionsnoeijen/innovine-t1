Build a "Quote Tool" application. Dockerized with
docker-compose: postgres, fastapi, nextjs as separate services.

Respect `DESIGN.md` for all visual choices.

## Back-end: FastAPI

### Architecture
- SOLID principles
- Strict 1 file, 1 class — no exceptions, not even for schemas
- Layered structure: controllers (routers) → services → repositories
- Services have a factory function that produces the instance,
  used by FastAPI's Depends() for dependency injection

### Database & models
- SQLAlchemy async models, 1 model per file
- Alembic for database migrations
- Async database sessions

### Schemas & validation
- Pydantic schemas: separate request and response schemas, 1 per file
- Config via pydantic-settings with .env
- Type hints everywhere, no Any

### Security & infra
- Authentication via JWT tokens, all endpoints protected
- Role-based access: sales / manager
- Custom exception classes + exception handlers
- CORS middleware for the standalone frontend

### Domain logic (services)
- Quote-number generator: year + incrementing (2026-0001)
- Total calculation: lines → subtotal → discount → VAT → total
- Status workflow: draft → sent → accepted | rejected
  (no jumps; rejection is also possible after sent)

## Front-end: Next.js (latest)
- Login screen
- Dashboard with quotes, filterable by status
- Customers CRUD
- Products catalogue CRUD
- Quote editor: pick customer, add lines,
  live totals (subtotal / discount / VAT / total)
- Status actions: send, accept, reject
- Duplicate quote
- Responsive design

## Entities
- User: email, hashed_password, name, role
- Customer: company_name, contact_person, email, phone, address
- Product: name, description, unit_price, vat_rate
- Quote: number, customer_id, user_id, date, expiration_date,
  status, discount_pct, note
- QuoteLine: quote_id, product_id, quantity,
  unit_price_snapshot, discount_pct

## Seed data
- 2 test users: sales@test.com / manager@test.com (password)
- 6 customers, varied across sectors
- 15 products with realistic prices
- 5 sample quotes spread across all statuses
