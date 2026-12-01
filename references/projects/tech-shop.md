# Tech Shop (Computer Equipment Web Shop) — Project Reference

**Type:** E-commerce platform for computer components (full-stack)

## Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | React.js, Bootstrap 5 |
| **Backend** | Node.js, Express.js |
| **Database** | MySQL |
| **Authentication** | JWT, bcrypt |
| **Payments** | Stripe API |

## What It Does

Modern e-commerce solution for selling computer components. Addresses gaps in local online stores: user reviews and data security.

## Features

**User side:** registration/login (bcrypt + JWT), product search by keyword, shopping cart (add/modify quantities, auto total), checkout with shipping info, Stripe online payment, product reviews & ratings (1–5 stars after purchase), order history, profile management.

**Admin side:** product CRUD (create/read/update/delete catalog), user management (view all, manage admin privileges, delete accounts), order monitoring with delivery status tracking.

## Implicit Skills & Concepts Demonstrated

- **MySQL** — relational database (different from PostgreSQL/MSSQL used in other projects)
- **Stripe API** — third-party payment integration, secure credit card processing
- **Bootstrap 5** — CSS component framework for responsive UI
- **JWT** — session management via JSON Web Tokens
- **bcrypt** — password hashing and verification
- **E-commerce patterns** — shopping cart state, order lifecycle, product catalog CRUD
- **Role-based access control** — USER vs ADMIN permissions enforced server-side
- **Product reviews & ratings** — post-purchase review system with star ratings (1–5)
- **Order management** — full order history per user, admin-level order monitoring with delivery status
- **REST API design** — full CRUD for products, user management, order handling
- **React.js** — component-based frontend
- **Node.js + Express** — async backend, efficient request handling
- **Third-party API integration** — Stripe for payment processing
- **Keyword search** — product lookup by keyword

## Architecture Notes

- Asynchronous Node.js backend for efficient concurrent request handling
- JWT for stateless session management
- Stripe handles payment security (PCI compliance offloaded to Stripe)
- Admin cannot create another admin via normal user flow (privilege escalation control)
