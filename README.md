# Mei Giyanto — Portfolio

Web development projects by [Mei Giyanto](https://github.com/meigiyanto), with a
focus on Laravel/PHP backends, transactional business logic, and tested,
demo-ready applications.

## Featured project

### 🍽️ [Restaurant Reservation System — “Dapur Senja”](https://github.com/meigiyanto/06-restaurant-reservation-system)

A Laravel 13 table-reservation system for a fictional Indonesian restaurant.
Guests pick a date, seating time, and party size; the system only offers
tables that are active, large enough, and genuinely free for the whole
2-hour seating window.

**Highlights**

- **Double-booking prevention** — reservation creation runs inside a database
  transaction that locks the table row (`lockForUpdate`) and re-checks for
  overlapping bookings before inserting.
- **Full reservation lifecycle** — pending → confirmed → checked-in →
  completed, plus cancelled and no-show, with only valid status transitions
  allowed.
- **Admin dashboard** — today's reservations, pending approvals, table
  occupancy report, table CRUD, reservation filters, and waitlist management.
- **Waitlist** for fully booked slots, guest checkout without an account, and
  customer accounts that can cancel their own reservations.
- **Tested and seeded** — 18 automated feature tests (73 assertions) covering
  availability, overlap rejection, capacity limits, and role authorization,
  plus demo seeders (8 tables, sample reservations, demo admin/customer
  accounts).

**Stack:** Laravel 13 · PHP 8.3 · Blade · Tailwind CSS 4 · Vite · SQLite
(MySQL-ready) · PHPUnit

## More projects

| Project | Description | Stack |
| --- | --- | --- |
| [multi-tenant-e-commerce](https://github.com/meigiyanto/multi-tenant-e-commerce) | Multi-tenant e-commerce application | Laravel / PHP |
| [laravel-cms](https://github.com/meigiyanto/laravel-cms) | Content management system | Laravel / PHP |
| [react-laravel-cms](https://github.com/meigiyanto/react-laravel-cms) | CMS with a React frontend and Laravel backend | TypeScript / PHP |
| [nexa-admin](https://github.com/meigiyanto/nexa-admin) | Admin panel application | PHP |
| [php-native-employee-management](https://github.com/meigiyanto/php-native-employee-management) | Employee management built with native PHP | PHP |
| [01-personal-finance-tracker](https://github.com/meigiyanto/01-personal-finance-tracker) | Personal finance tracker | JavaScript |
| [02-project-management-app](https://github.com/meigiyanto/02-project-management-app) | Project management application | TypeScript |
| [04-ai-resume-builder](https://github.com/meigiyanto/04-ai-resume-builder) | AI-assisted resume builder | JavaScript |

## Contact

- GitHub: [@meigiyanto](https://github.com/meigiyanto)
