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

### [POS Inventaris UMKM](https://github.com/meigiyanto/laravel-pos-inventory)

A point-of-sale (POS) and inventory application for small Indonesian
retail businesses (UMKM) with multiple branches, built with
**Laravel 13**: fast checkout, per-branch stock that decreases
automatically with every sale, cashier shifts, printable receipts, and
sales reports.

**Status:** finished as a portfolio/demo project with seeded demo data
and demo accounts. QRIS payments are recorded manually (the customer
pays the shop's static QR code; this is not a payment gateway and does
not generate dynamic QR codes), receipt printing is verified by PDF
rendering at 58mm/80mm/A4 but not yet on a physical thermal printer,
and it is not yet deployed for a real shop. The repository README
states these limits honestly.

**Highlights**

- **Owner/cashier roles with branch isolation** — the owner sees every
  branch; a cashier is bound to one branch, enforced server-side.
- **POS checkout** — product search and SKU/barcode entry, cart,
  percentage discount, cash payment with change calculation, and manual
  QRIS recording.
- **Safe checkout** — runs in a database transaction with row locking
  (`lockForUpdate`) so stock cannot go negative or oversell, plus an
  idempotency token so a double click cannot create a duplicate sale.
- **Cashier shifts** — open a shift with starting cash, checkout only
  while a shift is open, close with a physical cash count and variance.
- **Inventory** — stock-in from suppliers, stock adjustments with a
  required reason, inter-branch transfers, a full stock-movement
  ledger, and low-stock warnings.
- **Reports** — daily dashboard per branch, best sellers, and sales
  reports with CSV export.
- **23 automated tests** (133 assertions) against a real MariaDB 13
  database, run automatically by GitHub Actions CI on every push.

**Stack:** Laravel 13 · PHP 8.4 · Blade · Tailwind CSS 3 · MariaDB 13

### [LMS Mini](https://github.com/meigiyanto/07-learning-management-system)

A mini learning management system for small course providers and
communities, built with **Laravel 13**: a public course catalog, lessons
grouped into modules, multiple-choice quizzes graded on the server,
student progress tracking, and PDF certificates with a public
verification code.

**Status:** finished as a portfolio/demo project with seeded demo data
and demo accounts. Courses are free (no payments yet), lesson videos
are external URLs rather than self-hosted streaming, and it is not yet
deployed for a real course provider. The repository README states
these limits honestly.

**Highlights**

- **Admin/instructor/student roles** — public registration always
  creates a student; instructor and admin areas are guarded by role
  middleware, enforced server-side.
- **Instructor course builder** — CRUD for their own courses
  (draft/published), modules, lessons (text, optional video URL,
  validated material uploads), and per-course quizzes; another
  instructor's course cannot be viewed or edited (403, covered by
  tests), and drafts return 404 to the public.
- **Student learning flow** — free enrollment with duplicate
  prevention at the database level, mark lessons complete, progress
  percentage from completed/total lessons.
- **Server-side quiz grading** — correct answers are never sent to
  the HTML; attempts and scores are recorded and quizzes can be
  retaken.
- **Certificates** — a PDF certificate with a unique verification
  code is issued only at 100% progress with a passed quiz (when the
  course has one), verifiable on a public page.
- **21 automated tests** (98 assertions) against a real MariaDB 13
  database.

**Stack:** Laravel 13 · PHP 8.4 · Blade · Tailwind CSS 3 · MariaDB 13

### [NusaUI](https://github.com/meigiyanto/nusaui)

A UI framework built on **Tailwind CSS 3.4.19** with **vanilla
JavaScript**: 34 ready-to-use components with dark mode, Indonesian
documentation with live, copyable examples, and interactive behaviour
driven by data attributes — no JavaScript framework required.

**Status:** finished as a portfolio project. It is not yet published to
npm or a public CDN, so for now it is used from the local `dist` files
or built from source. The included dashboard demo stores dummy data in
the browser's localStorage; it is not a backend. The repository README
states these limits honestly.

**Highlights**

- **34 components** — layout (container, row/column, stack, cluster,
  app shell), buttons and button groups, cards, badges, alerts, forms,
  input groups, file upload with dropzone, navbar, sidebar, tables with
  sorting and row selection, modal, drawer, dropdown, tabs, accordion,
  toast, tooltip, search, and back-to-top, all with class-based dark
  mode.
- **Indonesian documentation** with a live example and copyable code
  for every component, plus component search (`Ctrl+K`).
- **Multi-page dashboard demo** — summary, products, orders, customers,
  stock, reports with CSV export, and shop settings, with dummy data
  persisted in localStorage and a demo-data reset.
- **Built-in dev server** — `npm run dev` serves the documentation and
  examples locally while watching Tailwind and JavaScript changes.
- **23 automated tests** covering the built assets, documentation
  sections, and dashboard pages.

**Stack:** Tailwind CSS 3.4.19 · JavaScript vanilla · PostCSS ·
Autoprefixer · HTML5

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
- **391 automated tests** (2,109 assertions) covering tenant isolation,
  credential encryption, and webhook/booking idempotency.

**Stack:** Laravel 13 · PHP 8.4 · Inertia · React 19 · MariaDB · Tailwind CSS

## Contact

- GitHub: [@meigiyanto](https://github.com/meigiyanto)
