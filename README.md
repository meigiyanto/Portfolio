# Mei Giyanto — Portfolio

Web development portfolio by [Mei Giyanto](https://github.com/meigiyanto).
This page lists projects I can walk through in detail. Each project states
its real status honestly: finished, or verified in sandbox but not yet
production-ready.

## Completed projects

### [Employee Management System](https://github.com/meigiyanto/php-native-employee-management)

A web application for managing employees, departments, and job positions,
built with **native PHP** (no framework) and **MariaDB**, structured with a
simple controller/model pattern, routing, middleware, and views.

**Highlights**

- **Dashboard** — total employees, active-employee statistics, department and
  position counts, and the five most recently added employees.
- **Employee management** — full CRUD with search, department/position
  filters, pagination, bulk delete, CSV export, and CSV import with a
  downloadable template.
- **Organization management** — departments and positions with validation of
  the relationships between departments, positions, and employees.
- **Authentication & security** — login/logout, PHP password hashing, role
  checks (`admin` and `hr`), CSRF protection on forms, PDO database access,
  input validation, and HTML output escaping.
- **Responsive UI** built with Bootstrap 5 and Bootstrap Icons.

**Stack:** PHP Native · MariaDB · PDO · HTML5 · CSS3 · JavaScript ·
Bootstrap 5

### [StockPilot](https://github.com/meigiyanto/stockpilot)

A multi-tenant SaaS inventory management system built with **Laravel 13**:
each workspace (tenant) manages its own branches, warehouses, locations,
product catalog, and stock, with a platform-admin area for subscription
plans.

**Status:** finished as a portfolio project, with an explicit demo seeder
and demo accounts. Subscription billing is proven in the Midtrans sandbox
(checkout, sandbox card payment, and webhook signature verification);
live webhook delivery to a public URL and Midtrans Production are not yet
proven, and it is not yet deployed as a paid production service. The
repository README states these limits honestly.

**Highlights**

- **Tenant isolation with owner/member roles** — owners manage master
  data, members, and billing; members run day-to-day operations
  (inventory, purchase/sales orders, transfers, adjustments, reports),
  enforced server-side.
- **Stock ledger** — stock only changes through documents (purchase order
  receipts, sales order fulfilment, transfers, and posted adjustments),
  recorded per warehouse location with an audit trail.
- **Subscription plans and billing** — Free/Pro/Business plans with usage
  limits, expiry handling, and Midtrans Snap checkout.
- **Responsive UI** — collapsible desktop sidebar, mobile drawer, and
  responsive tables.
- **137 automated tests** (682 assertions) covering tenant isolation,
  role permissions, inventory movements, and billing behaviour.

**Stack:** Laravel 13 · PHP 8.4 · Blade · Livewire 4 · Tailwind CSS 3 ·
SQLite/MySQL

## Sandbox-verified project

### [Multi-Tenant E-Commerce](https://github.com/meigiyanto/multi-tenant-e-commerce)

A multi-tenant e-commerce platform where teams own stores, and each store
gets its own storefront on a subdomain or verified custom domain, catalog,
customers, orders, and payment/shipping credentials.

**Status:** the order → payment → shipment → delivered flow is verified end
to end in sandbox (live RajaOngkir shipping rates, Midtrans Snap sandbox
payment confirmed via reconciliation, shipment tracking). Courier booking
automation and per-merchant credentials are implemented and covered by
automated tests with HTTP fakes, but have not yet been exercised against a
real merchant account. Not yet production-ready; the repository README
lists the remaining gaps explicitly.

**Highlights**

- **Hand-rolled tenancy** (no tenancy package) — single database, tenant
  identity resolved from the storefront domain, `store_id` isolation
  enforced by composite foreign keys, and a Team layer above stores.
- **Driver-based integrations** — payment gateways (Midtrans), shipping
  rates (RajaOngkir/Komerce), and courier fulfillment (Komerce Delivery
  API) behind separate contracts.
- **Per-merchant encrypted credentials** with an explicit, warned platform
  fallback — never silent, never shown back in the UI.
- **Idempotent courier booking**, scheduled pickup issuing the AWB, private
  label PDF, and status sync via webhook plus polling reconciliation.
- **376 automated tests** (2,001 assertions) covering tenant isolation,
  credential encryption, and webhook/booking idempotency.

**Stack:** Laravel 13 · PHP 8.4 · Inertia · React 19 · MariaDB · Tailwind CSS

## Contact

- GitHub: [@meigiyanto](https://github.com/meigiyanto)
