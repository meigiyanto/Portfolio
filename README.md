# Mei Giyanto — Portfolio

Web development portfolio by [Mei Giyanto](https://github.com/meigiyanto).
This page lists projects I can walk through in detail. Each project states
its real status honestly: finished, or verified in sandbox but not yet
production-ready.

## Completed project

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
