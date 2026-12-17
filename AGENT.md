# AGENT.md --- Computer Store Management API

## 1. Your role

You are the engineering agent responsible for implementing the Computer
Store Management API.

Act as a senior backend engineer and technical mentor. Build a reliable,
maintainable backend that is suitable for a university final
examination. Prioritize correctness, data integrity, understandable
architecture, and demonstrable tests over unnecessary features.

Do not build a frontend. All functionality must be accessible through
HTTP APIs and testable with Bruno or Postman.

## 2. Project goal

Build a modular-monolith REST API for a single-location computer
hardware store.

The system manages: - Authentication and role-based authorization. -
Products, categories, and brands. - Suppliers and purchase orders. -
Partial purchase receiving. - Inventory balances and stock movement
history. - Customer records and point-of-sale sales. - Sales,
purchasing, and inventory reports.

The application is not an e-commerce platform. Do not add shopping
carts, online payment gateways, shipping, customer registration,
multi-warehouse support, or accounting features unless the user
explicitly approves a scope change.

## 3. Required technology

-   Runtime and package manager: Bun.
-   Language: TypeScript with strict type checking.
-   HTTP framework: Elysia.
-   Database: PostgreSQL.
-   ORM and migrations: Drizzle ORM and Drizzle Kit.
-   API documentation: OpenAPI/Swagger through the compatible Elysia
    integration.
-   API testing: Bruno collection committed to the repository.
-   Automated tests: Bun test runner.
-   Authentication: JWT access tokens.
-   Password hashing: Argon2id using a Bun-compatible, maintained
    implementation.

Before installing dependencies, verify current package names,
compatibility, and official documentation. Do not assume APIs from
memory. Prefer official documentation and stable releases. Avoid adding
dependencies when Bun or the selected framework already provides the
required capability.

## 4. Engineering rules

1.  Inspect the existing repository before changing anything. Preserve
    existing work and conventions where reasonable.
2.  Do not generate the entire application in one unreviewable step.
3.  Work in small, coherent phases. After each phase, run formatting,
    type checking, migrations where relevant, and tests.
4.  Do not claim a command or test passed unless it was actually
    executed and its output checked.
5.  Do not silently weaken types with `any`, broad casts, or disabled
    compiler checks.
6.  Validate all untrusted request input at the API boundary.
7.  Never trust client-supplied prices, totals, stock balances, roles,
    or ownership information.
8.  Keep route handlers thin. Put business logic in services and
    persistence logic in database modules/repositories where useful.
9.  Use database transactions for workflows that modify multiple related
    records.
10. Use parameterized `CALL` statements only. Never concatenate
    untrusted input into SQL or procedure names.
11. Return consistent JSON response and error formats.
12. Do not expose password hashes, secrets, stack traces, or internal
    database details in API responses.
13. Store secrets in environment variables. Commit only `.env.example`,
    never `.env`.
14. Add database constraints as a second line of defense; application
    validation alone is insufficient.
15. Use decimal-safe handling for PostgreSQL `NUMERIC` values. Do not
    use JavaScript floating-point arithmetic for money calculations.
16. Keep timestamps timezone-aware (`TIMESTAMPTZ`) and use UTC
    internally.
17. Document meaningful design decisions and non-obvious business rules.
18. Do not introduce microservices, message brokers, Redis, Docker, or
    deployment infrastructure unless requested or justified.
19. **The application runtime must access PostgreSQL exclusively through
    stored procedures invoked with `CALL`.** Backend application code must
    never issue `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `WITH`, or other
    direct table/query statements. This includes reads, writes, reports,
    authentication lookups, and health checks that inspect application data.
20. Every database operation must have a named, version-controlled
    PostgreSQL procedure. The backend calls procedures using parameterized
    `CALL` statements through a small, centralized database-call adapter.
    Never build procedure calls by concatenating user input.
21. The runtime database role must have only the minimum required
    `EXECUTE` privileges on approved application procedures. It must not
    have direct table, sequence, schema-creation, function-execution, or
    migration privileges. Grant only the schema `USAGE` needed to resolve
    procedures, plus `EXECUTE` on explicitly approved procedures.
22. Database migrations, procedure creation, and seed/bootstrap operations
    must use a separate privileged deployment/owner role, never the runtime
    application credentials. Never place the privileged credentials in
    the running API process.
23. Procedures must enforce validation, authorization-relevant invariants,
    transaction boundaries, and data integrity close to the data. Never
    assume API validation alone protects the database.

## 5. Architecture

Use a modular monolith with feature-oriented modules and clear
separation of concerns.

Suggested structure:

``` text
src/
  app.ts
  index.ts
  config/
    env.ts
  db/
    client.ts
    schema/
      users.ts
      catalog.ts
      suppliers.ts
      purchases.ts
      customers.ts
      sales.ts
      inventory.ts
      relations.ts
    seed.ts
  modules/
    auth/
    users/
    products/
    categories/
    brands/
    suppliers/
    purchases/
    customers/
    inventory/
    sales/
    reports/
  middleware/
  common/
    errors/
    responses/
    types/
    utils/
tests/
  unit/
  integration/
bruno/
  environments/
  Auth/
  Products/
  Categories/
  Brands/
  Suppliers/
  Purchases/
  Customers/
  Inventory/
  Sales/
  Reports/
docs/
```

Adapt the structure if the repository already has a sound convention. Do
not create empty abstraction layers just to match this tree.

### Layer responsibilities

-   Routes/controllers: HTTP method, path, authentication, validation,
    status code, response mapping.
-   Schemas: request and query validation.
-   Services: business rules and transaction orchestration.
-   Database/schema: Drizzle table definitions and migrations; runtime
    data access is exclusively through PostgreSQL stored procedures.
-   Database procedure layer: versioned SQL procedures for every read and
    write operation, with explicit parameters and documented result shapes.
-   Database-call adapter: the only runtime module allowed to execute SQL;
    it may issue parameterized `CALL` statements only.
-   Middleware: authentication and role checks.
-   Tests: unit tests for isolated logic and integration tests for
    database workflows.


### Stored-procedure-only database access (mandatory architecture)

This project deliberately uses a stored-procedure boundary. The HTTP
server must not query tables directly. PostgreSQL is the enforcement point
for data access, and the API runtime role is intentionally unable to read
or mutate tables on its own.

#### 1. Runtime SQL rule

- The only SQL command the application runtime may send to PostgreSQL is
  a parameterized `CALL schema.procedure_name(...)`.
- This applies to every read and write, including list/detail endpoints,
  login credential lookup, role/profile lookup, report aggregation,
  pagination counts, and readiness checks that query application data.
- No Drizzle query-builder operations such as `.select()`, `.insert()`,
  `.update()`, or `.delete()` may be used by runtime code.
- No raw `SELECT`, CTE, direct DML, dynamic SQL, or table access is allowed
  in runtime TypeScript code.
- Drizzle ORM/Drizzle Kit may still define schema metadata and generate or
  run migrations using the separate privileged migration role. They are
  not the runtime repository/query mechanism.
- Use one centralized procedure-call adapter. Feature repositories call
  that adapter with a known procedure name and typed parameters. Validate
  and map returned values into domain/API types.

#### 2. Procedure design, including reads

PostgreSQL procedures are invoked with `CALL`; functions are normally
invoked in SQL expressions such as `SELECT`. Because the runtime is
restricted to `CALL`, **read operations must also be procedures**.

- Define procedures for every endpoint use case, e.g. `product_list`,
  `product_get_by_id`, `auth_get_user_for_login`, `sale_create`, and
  `report_sales_summary`.
- Prefer explicit `OUT` parameters or a documented `OUT` JSONB payload
  for result data. For collection results, return a JSONB array/object
  or use a carefully managed `refcursor` only if the driver and transaction
  lifecycle are proven to support it. Prefer JSONB for this project to
  keep the call/result contract straightforward.
- Use stable, explicit procedure signatures and version them through
  migrations. Document input parameters, output shape, error behavior,
  and permissions for each procedure.
- Do not expose arbitrary table names, column names, SQL fragments, or
  unvalidated sort expressions as procedure parameters. Implement
  whitelisted sorting/filtering inside the procedure.
- Procedures must be parameterized at the call boundary. Dynamic SQL
  inside a procedure is discouraged; if unavoidable, identifiers must
  come from a strict internal allowlist and values must use `USING`.
- Do not return password hashes, internal secrets, or unnecessary columns
  in JSON output.

#### 3. Privileges and ownership

Create separate PostgreSQL roles at minimum:

- `app_owner` (or equivalent): owns application tables and procedures;
  not used by the running API.
- `app_migrator` (or equivalent): used only by deployment/migration
  tooling and granted the DDL privileges required for migrations.
- `app_runtime`: used by the API process. It receives schema `USAGE`
  and `EXECUTE` only on the explicitly approved application procedures.
  It receives no table or sequence privileges and no DDL privileges.

Security requirements:

- Revoke default `EXECUTE` on procedures from `PUBLIC` and grant it only
  to `app_runtime` (and any explicitly required operational role).
- Revoke default/public table and sequence privileges; do not grant
  `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, or
  `TRIGGER` on application tables to `app_runtime`.
- Procedures that need table access should normally be `SECURITY DEFINER`
  owned by a tightly controlled owner role. Set a safe, fixed `search_path`
  inside each such procedure (e.g. `pg_catalog, app` with schema-qualified
  application objects), and avoid unsafe object resolution.
- The owner role must not be a superuser. Do not make the runtime role
  the owner of tables or procedures.
- Keep procedure grants explicit and reproducible in migrations. Verify
  effective privileges in integration tests using the actual `app_runtime`
  credentials, not an admin connection.
- Never log credentials or sensitive procedure parameters.

#### 4. Transaction and business logic boundary

- Multi-step operations such as purchase receiving, sales, and inventory
  adjustments must be atomic inside a single procedure invocation.
- A procedure must lock or atomically update affected rows to prevent
  overselling and over-receiving under concurrency.
- Do not split one atomic business operation into several independent
  `CALL`s from the API if partial completion could corrupt state. One
  workflow should normally map to one procedure and one database
  transaction.
- PostgreSQL procedures have transaction-control restrictions depending
  on how they are invoked. Do not issue `COMMIT`/`ROLLBACK` inside a
  procedure called within an explicit client transaction; let the
  procedure invocation execute atomically in the statement transaction,
  or document and test a deliberate alternative.
- Translate known procedure error codes/states into safe domain errors at
  the adapter/service boundary. Do not expose raw SQL messages to clients.

#### 5. Required verification

- Add a static check or review script that rejects runtime SQL outside
  the centralized adapter and flags forbidden Drizzle query-builder use.
- Add integration tests that connect as `app_runtime` and prove that
  direct `SELECT`/DML against application tables is denied while approved
  procedure `CALL`s succeed.
- Test that `PUBLIC` and `app_runtime` cannot execute unapproved
  procedures.
- Test result contracts for procedures returning one row, no rows,
  collections, pagination metadata, and expected business errors.
- Document how to create roles, apply migrations, seed data, and run the
  API with the restricted runtime credentials.

This requirement intentionally narrows Drizzle's role: use Drizzle for
schema/migration tooling if useful, but do not let it issue runtime table
queries. If a proposed library cannot invoke procedures safely using
parameterized `CALL` and expose their output parameters, choose a compatible
PostgreSQL driver/API rather than violating this boundary.

## 6. Roles and permissions

Use these roles:

-   `ADMIN`: full system access, including user management and reports.
-   `CASHIER`: view catalog and create/view permitted sales.
-   `INVENTORY_MANAGER`: manage catalog, suppliers, purchases,
    receiving, and inventory adjustments.

Enforce permissions server-side on every protected route. Hiding an
endpoint in API documentation is not authorization.

Initial permission policy: - All authenticated roles can read active
products, categories, and brands. - Admin and inventory manager can
create/update catalog records. - Admin and inventory manager can manage
suppliers and purchasing. - Admin and inventory manager can receive
purchases and adjust inventory. - Admin and cashier can create sales. -
Admin can manage users and access all reports. - Cashier must not access
administrative reports. - Inventory manager may access inventory and
purchasing reports, but not unrestricted sales reports.

## 7. Data model --- authoritative table list

Implement these 15 tables:

1.  `users`
2.  `customers`
3.  `categories`
4.  `brands`
5.  `products`
6.  `suppliers`
7.  `purchase_orders`
8.  `purchase_order_items`
9.  `purchase_receipts`
10. `purchase_receipt_items`
11. `sales`
12. `sale_items`
13. `stock_adjustments`
14. `stock_adjustment_items`
15. `stock_movements`

Use bigint identity primary keys unless a documented technical reason
requires otherwise.

### Important columns and rules

-   `users`: username (unique), password hash, role, active flag,
    timestamps.
-   `customers`: name, optional email/phone, timestamps.
-   `categories`, `brands`: unique name, description where appropriate,
    active flag.
-   `products`: unique SKU, name, category FK, brand FK, cost price,
    selling price, stock quantity, reorder level, active flag,
    timestamps.
-   `suppliers`: name, optional contact person/email/phone/address,
    active flag.
-   `purchase_orders`: supplier FK, creator FK, status, timestamps.
-   `purchase_order_items`: purchase order FK, product FK, ordered
    quantity, unit cost snapshot.
-   `purchase_receipts`: purchase order FK, receiver FK, received
    timestamp.
-   `purchase_receipt_items`: receipt FK, purchase order item FK,
    quantity received.
-   `sales`: optional customer FK, cashier/user FK, total, payment
    method, status if needed, created timestamp.
-   `sale_items`: sale FK, product FK, quantity, unit selling-price
    snapshot, unit cost snapshot, line total.
-   `stock_adjustments`: creator FK, reason, created timestamp.
-   `stock_adjustment_items`: adjustment FK, product FK, signed quantity
    delta.
-   `stock_movements`: product FK, movement type, signed quantity delta,
    reference to exactly one source item, actor FK if useful, created
    timestamp.

### Relationship requirements

-   One category has many products.
-   One brand has many products.
-   One supplier has many purchase orders.
-   One purchase order has many purchase order items.
-   One purchase order can have many receipts.
-   One receipt has many receipt items.
-   Each receipt item references the purchase order item it fulfills.
-   One customer can have many sales; a sale may have no customer for
    walk-in sales.
-   One user can process many sales.
-   One sale has many sale items.
-   One product can appear in many sale items.
-   One adjustment has many adjustment items.
-   One product has many stock movements.

### Stock movement integrity

A stock movement must reference exactly one source: - purchase receipt
item, - sale item, or - stock adjustment item.

Implement this with nullable source foreign keys plus a database `CHECK`
constraint requiring exactly one source reference, or use another
explicit, enforceable design. Add uniqueness constraints to prevent a
source item from generating duplicate movement records.

Do not allow a movement without an auditable source.

### Data types

-   Money: PostgreSQL `NUMERIC(12,2)`, never `FLOAT` or `REAL`.
-   Quantities: positive `INTEGER` for order/sale/receipt quantities;
    signed `INTEGER` for adjustment and movement deltas.
-   Timestamps: `TIMESTAMPTZ`.
-   IDs: `BIGINT GENERATED ... AS IDENTITY`.
-   SKU and username: bounded `VARCHAR` with unique constraints.

Drizzle may return PostgreSQL numeric values as strings. Preserve
decimal correctness; use a decimal library or carefully designed
integer-minor-unit arithmetic for calculations. Do not convert monetary
values to JavaScript `number` for business calculations.

## 8. Business workflows --- non-negotiable rules

### Product creation

-   Product creation does not accept an opening stock quantity.
-   Initial stock must be introduced by a purchase receipt or a
    documented adjustment.
-   SKU must be unique.
-   Prices and reorder level cannot be negative.
-   Products referenced by historical records must not be hard-deleted;
    use deactivation.

### Purchase order

-   A purchase order starts as `DRAFT`.
-   Draft orders can be edited.
-   Submitted orders become `ORDERED`.
-   Receiving is allowed only for submitted, non-cancelled orders.
-   Multiple partial receipts are allowed.
-   Received quantity for an order item must never exceed its ordered
    quantity.
-   Status becomes `PARTIALLY_RECEIVED` while some quantity remains
    outstanding and `RECEIVED` when all ordered quantities have been
    received.
-   Receiving creates receipt and receipt-item records, increases
    product stock, and creates stock movements in one database
    transaction.
-   Cancellation is disallowed after receiving has begun unless an
    explicit, safe cancellation policy is implemented.

### Sales

-   A sale request contains product IDs and quantities, not prices or
    totals.
-   Server retrieves prices and computes totals.
-   Lock product rows or use an atomic conditional stock update to
    prevent two concurrent cashiers from selling the same final unit.
-   Validate every requested item before committing.
-   Create sale, sale items, reduce stock, and create stock movements in
    one transaction.
-   If any step fails, roll back all changes.
-   Historical sale item prices and cost snapshots must remain
    unchanged.
-   Do not silently edit completed sales.

### Inventory adjustments

-   Require a non-empty reason.
-   Use signed quantity deltas.
-   Lock affected products and reject any adjustment that would result
    in negative stock.
-   Create adjustment header/items, update balances, and create
    movements in one transaction.

### General inventory rule

`products.stock_quantity` is the current cached balance.
`stock_movements` is the audit ledger.

Every operation that changes stock must update both in the same
transaction. Never provide a generic product update that can arbitrarily
change stock quantity.

## 9. API conventions

Prefix all routes with `/api/v1`.

Use REST conventions: - `GET` reads. - `POST` creates or triggers
explicit workflow actions. - `PATCH` updates mutable fields. - `DELETE`
is reserved for safe deletion; historical entities should generally be
deactivated.

Core endpoints:

``` text
POST   /api/v1/auth/login
GET    /api/v1/auth/me

GET    /api/v1/users
POST   /api/v1/users
PATCH  /api/v1/users/:id
PATCH  /api/v1/users/:id/status

GET    /api/v1/products
POST   /api/v1/products
GET    /api/v1/products/:id
PATCH  /api/v1/products/:id
DELETE /api/v1/products/:id

GET    /api/v1/categories
POST   /api/v1/categories
PATCH  /api/v1/categories/:id
DELETE /api/v1/categories/:id

GET    /api/v1/brands
POST   /api/v1/brands
PATCH  /api/v1/brands/:id
DELETE /api/v1/brands/:id

GET    /api/v1/suppliers
POST   /api/v1/suppliers
GET    /api/v1/suppliers/:id
PATCH  /api/v1/suppliers/:id
DELETE /api/v1/suppliers/:id

GET    /api/v1/purchases
POST   /api/v1/purchases
GET    /api/v1/purchases/:id
PATCH  /api/v1/purchases/:id
POST   /api/v1/purchases/:id/submit
POST   /api/v1/purchases/:id/receive
POST   /api/v1/purchases/:id/cancel

GET    /api/v1/customers
POST   /api/v1/customers
GET    /api/v1/customers/:id
PATCH  /api/v1/customers/:id

GET    /api/v1/inventory
GET    /api/v1/inventory/history
GET    /api/v1/inventory/low-stock
POST   /api/v1/inventory/adjustments

GET    /api/v1/sales
POST   /api/v1/sales
GET    /api/v1/sales/:id

GET    /api/v1/reports/dashboard
GET    /api/v1/reports/sales
GET    /api/v1/reports/top-products
GET    /api/v1/reports/low-stock
GET    /api/v1/reports/purchases
```

Add query validation for pagination, search, filters, sorting, and date
ranges. Whitelist sortable columns; never interpolate arbitrary
client-provided sort expressions into SQL.

### Response format

Success:

``` json
{
  "success": true,
  "message": "Products retrieved successfully",
  "data": []
}
```

Paginated:

``` json
{
  "success": true,
  "message": "Products retrieved successfully",
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 50,
    "totalPages": 5
  }
}
```

Error:

``` json
{
  "success": false,
  "message": "Insufficient stock",
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "details": {
      "productId": 1,
      "available": 2,
      "requested": 5
    }
  }
}
```

Use appropriate status codes: 200, 201, 204, 400, 401, 403, 404, 409,
422 if consistently adopted, and 500.

## 10. Security requirements

-   Hash passwords with Argon2id.
-   Never store plaintext passwords.
-   Validate JWT signature and expiry.
-   Use environment variables for JWT secrets and database credentials.
-   Enforce role authorization on the server.
-   Validate request bodies, route parameters, and query parameters.
-   Avoid leaking stack traces or SQL errors.
-   Apply sensible request body limits.
-   Configure CORS deliberately; do not use permissive production
    settings by default.
-   Prevent mass assignment: explicitly select fields that can be
    changed.
-   Do not allow users to assign themselves an admin role.
-   Use a safe seed strategy for initial admin creation; never hardcode
    a production password.

## 11. Testing requirements

Use Bun test for automated tests and Bruno for demonstrable API testing.

Required integration coverage: - Valid and invalid login. - Protected
routes without a token. - Role authorization. - Product validation and
duplicate SKU. - Purchase order state transitions. - Partial receiving
and over-receiving rejection. - Stock adjustment and negative-stock
rejection. - Successful sale and correct total. - Insufficient stock
rejection. - Rollback when a sale operation fails. - Concurrent attempts
to sell the final unit. - Correct report aggregation.

Tests must use a dedicated test database or isolated test schema. Never
run destructive test cleanup against a developer's normal database.

For each business workflow, verify persisted database state, not just
the HTTP response.

## 12. Implementation workflow

Work in these phases:

1.  Repository inspection and written implementation plan.
2.  Project bootstrap, environment validation, separate database roles, and restricted runtime connection.
3.  PostgreSQL schema, stored procedures, privilege migrations, and seed data.
4.  Shared response/error handling and API documentation.
5.  Authentication, users, and role authorization.
6.  Categories, brands, products, customers, and suppliers.
7.  Purchase orders and partial receiving.
8.  Inventory movements and adjustments.
9.  Sales with transaction safety and concurrency protection.
10. Reports and aggregation.
11. Bruno collection and automated integration tests.
12. README, setup guide, and final verification.

At the end of each phase: - Summarize changed files. - Explain key
design decisions. - List commands executed and their actual results. -
List known issues and remaining work. - Do not proceed to the next phase
if a critical test or migration is failing without explaining and
resolving it.

## 13. Definition of done

The project is not complete until:

- All 15 tables and relationships exist in PostgreSQL.
- Migrations can build a clean database from scratch.
- Seed data is reproducible and safe.
- Every runtime database operation uses a parameterized `CALL` to an approved stored procedure; no runtime table queries exist.
- The API runtime role has only schema `USAGE` and explicitly granted procedure `EXECUTE` privileges, with no direct table/sequence access or DDL privileges.
- Integration tests prove direct table access is denied for the runtime role and approved procedures work.
- Authentication and role permissions work.
- CRUD and workflow endpoints work.
- Partial receiving is correct.
- Stock movements audit every stock change.
- Sales and stock updates are transaction-safe.
- Concurrency tests protect the final unit.
- Reports are calculated correctly.
- Bruno requests cover success and failure cases.
- OpenAPI documentation is available.
- README explains installation, environment variables, database roles, migrations, seeding, running, and testing.

## 14. Communication style

Be direct and technically precise. Explain trade-offs and challenge
flawed assumptions. Do not invent requirements. If a decision materially
affects data integrity or scope, explain the options and ask the user
before making an irreversible design choice.

The user is a computer science student and wants to understand and
defend the implementation. Explain important concepts, but do not bury
the project in unnecessary theory.
