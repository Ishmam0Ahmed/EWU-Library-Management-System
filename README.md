# EWU Library Management System

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![XAMPP](https://img.shields.io/badge/XAMPP-ready-FB7A24?logo=xampp&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

A web-based library management system for the Dr. S. R. Lasker Library at East West University, built with PHP and MySQL. Students search the catalogue, borrow and reserve books; librarians manage stock, loans, reservations and fines; admins oversee everything.

> **Repository contents:** this repository holds the public pages (home, search, login, registration, dashboard) and the complete database schema. The admin/librarian modules, the user pages and the shared `includes/` and `assets/` folders from the full project are not included yet.

---

## Features

### Roles

| Role | What they can do |
|---|---|
| **User** (student) | Search the catalogue, borrow and reserve books, view their own loans and reservations |
| **Librarian** | Manage books, issue and return loans, handle reservations and fines, view reports |
| **Admin** | Everything a librarian can do, plus user management |

### Highlights

- **Catalogue search** across title, author, ISBN and category
- **Loans** with checkout, due and return dates, and available-copy tracking
- **Reservations** with a `pending → available → fulfilled / cancelled` lifecycle
- **Fines** of 5 taka per overdue day, calculated on return: `max(0, return_date − due_date) × 5`, with paid/unpaid tracking
- **Activity log** of important actions
- **Security basics:** passwords hashed with `password_hash()` (bcrypt), prepared statements for all user-supplied input, session-based role checks

## Database design

Six tables in the `ewu_lms` database (see [`database.sql`](database.sql)):

| Table | Purpose | Key relations |
|---|---|---|
| `users` | Accounts with role `user` / `librarian` / `admin` | — |
| `books` | Catalogue entries with total and available copies | — |
| `loans` | Checkout, due and return dates, fine amount | → `users`, `books` |
| `reservations` | Holds on books with a status lifecycle | → `users`, `books` |
| `fines` | Fine records with payment status | → `users`, `loans` |
| `activity_logs` | Audit trail of user actions | → `users` |

Foreign keys use `ON DELETE CASCADE`, so removing a user or book cleans up related records.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP (sessions, `mysqli` prepared statements) |
| Database | MySQL / MariaDB |
| Frontend | HTML and CSS |
| Local server | XAMPP (Apache + MySQL) |

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Copy the project folder into XAMPP's `htdocs` as `ewu_lms`:
   - Windows: `C:\xampp\htdocs\ewu_lms`
   - macOS: `/Applications/XAMPP/htdocs/ewu_lms`
3. Open **phpMyAdmin** and import [`database.sql`](database.sql). It creates the `ewu_lms` database, all tables and sample books.
4. Visit **http://localhost/ewu_lms/** in your browser.

Always open the site through Apache (`http://localhost/...`). Opening `index.php` directly from the file system, or through a static server such as VS Code Live Server, shows the page without running any PHP.

The sample data includes an admin account, `admin@ewu.edu`. Change its password before using the system anywhere other than your own machine.

## Project structure

```
ewu_lms/
├── index.php        # Home page
├── search.php       # Public catalogue search + borrow / reserve actions
├── login.php        # Sign in
├── register.php     # Create an account
├── dashboard.php    # Role-based dashboard
├── logout.php
└── database.sql     # Schema and sample data
```

## Notes

Email/SMS notifications are placeholders; no mail server is configured.

## Author

**Ishmam Ahmed** — B.Sc. in Computer Science and Engineering, East West University, Dhaka

## License

Released under the [MIT License](LICENSE).
