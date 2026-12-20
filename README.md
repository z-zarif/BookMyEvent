<div align="center">

# 🎟️ BookMyEvent

### Discover events. Book tickets. Pay with your wallet.

A full-stack, transaction-safe event booking platform built for **CSE-216 (Database Sessional)**.

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

[![Vercel](https://img.shields.io/badge/Frontend-Vercel-000000?style=flat-square&logo=vercel)](https://book-my-event-eosin.vercel.app/)
[![Render](https://img.shields.io/badge/API-Render-46E3B7?style=flat-square&logo=render&logoColor=white)](https://bookmyevent-api-y3je.onrender.com)
[![Neon](https://img.shields.io/badge/Database-Neon-00E599?style=flat-square)](https://neon.tech/)

**[🌐 Customer Site](https://book-my-event-eosin.vercel.app/)** · **[🛠️ Admin Panel](https://book-my-event-ijcj.vercel.app/)** · **[⚙️ REST API](https://bookmyevent-api-y3je.onrender.com)**

</div>

---

## 📖 About

BookMyEvent connects **customers**, **organizers**, and **administrators** in one database-driven system.

- 🙋 **Customers** discover events, reserve tickets, pay through a wallet, use promo codes, save events, and track bookings.
- 🎤 **Organizers** publish and manage events and their ticket categories.
- 🛡️ **Administrators** approve wallet top-ups and view revenue and business reports.

Every money or inventory operation runs inside a database transaction, so a failure never leaves half-finished data behind.

---

## 🚀 Live Demo

| App | Link |
|---|---|
| 🌐 **Customer site** | https://book-my-event-eosin.vercel.app/ |
| 🛠️ **Admin panel** | https://book-my-event-ijcj.vercel.app/ |
| ⚙️ **REST API** | https://bookmyevent-api-y3je.onrender.com |

> ⏳ **Heads up:** the API is on Render's free tier and sleeps when idle. The first request can take **30-60 seconds** to wake it up.

### 🔑 Admin Access

| | |
|---|---|
| **Login page** | https://book-my-event-ijcj.vercel.app/ |
| **Password** | `123123` |

Customers can create their own account from the customer site.

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🙋 For Customers
- Register and log in with JWT authentication
- Browse and discover events (public)
- Reserve tickets with live inventory
- Pay with an in-app wallet
- Apply promo codes
- Save events to a wishlist
- Track bookings and cancel with automatic refunds
- Request wallet top-ups

</td>
<td width="50%" valign="top">

### 🎤 For Organizers & Admins
- Create, publish, and cancel events
- Multiple ticket categories per event
- Event lifecycle tracking (auto-completes after the event time)
- Admin approval workflow for wallet requests
- Dashboards for revenue, occupancy, customers, promos, and wishlists
- Separate admin JWT, issued from the admin password

</td>
</tr>
</table>

### 🔒 Reliability by design
- Concurrency-safe ticket reservation (row locking)
- Transactional rollback for failed bookings, refunds, and admin actions
- Audit log for ticket changes
- Events with booking history can only be cancelled, never deleted, so refund history is preserved

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| 🎨 Customer interface | React, React Router, Tailwind CSS, Vite |
| 🖥️ Admin interface | React, React Router, Tailwind CSS, Vite |
| ⚙️ Backend | Node.js, Express |
| 🗄️ Database | PostgreSQL (hosted on Neon) |
| 🔐 Authentication | JWT and bcrypt |
| 🔌 Database access | `pg` connection pool |
| ☁️ Hosting | Vercel (frontends), Render (API), Neon (database) |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    C[👤 Customer Site<br/>React + Vite<br/>Vercel] -->|HTTPS + JWT| API
    A[🛡️ Admin Panel<br/>React + Vite<br/>Vercel] -->|HTTPS + Admin JWT| API
    API[⚙️ Express REST API<br/>Render] -->|pg pool| DB[(🗄️ PostgreSQL<br/>Neon)]
    DB --- T[Triggers & PL/pgSQL<br/>procedures]
```

---

## 🗂️ Project Structure

```
BookMyEvent/
├── 🗄️  database/        PostgreSQL schema, triggers, procedures, queries, and seed data
├── ⚙️  server/          Express REST API
├── 🎨 frontend-react/  Customer-facing React application
└── 🛠️  admin-panel/     Admin dashboard
```

---

## 🗃️ Database Design

The database is the heart of the project.

| Area | Tables |
|---|---|
| **People & events** | `USERS`, `ORGANIZERS`, `EVENTS` |
| **Tickets** | `TICKET_TYPE`, `TICKETS`, `TICKET_AUDIT_LOG` |
| **Orders & money** | `BOOKINGS`, `PAYMENTS`, `WALLETS`, `WALLET_TRANSACTIONS`, `ADD_MONEY_REQUESTS` |
| **Extras** | `PROMO_CODES`, `PROMO_REDEMPTIONS`, `WISHLIST` |

**Database features demonstrated**

- 🔑 Primary, composite, and foreign keys, unique and check constraints, defaults
- 🔁 Transaction control with `BEGIN`, `COMMIT`, and `ROLLBACK`
- 🧩 PL/pgSQL functions and procedures
- ⚡ Triggers for inventory, booking totals, wallet balances, refunds, approvals, audit logging, and event completion
- 📊 CTEs, joins, aggregation, ranking, and reporting queries

---

## 🔄 Key Workflows

```text
Booking
  lock ticket type → create booking → reserve tickets → charge wallet → confirm

Booking cancellation
  lock booking → delete tickets → release inventory → refund wallet

Event cancellation
  cancel + refund every eligible booking → mark event cancelled → commit once

Admin approval
  approve request → create deposit transaction → update wallet balance
```

All related writes use explicit transactions, so partial changes roll back if anything fails.

---

## 🛡️ Access Rules

- 🌍 Event browsing is **public**.
- 🔐 Booking, wallet, wishlist, profile, and organizer actions require a **customer JWT**.
- 🎤 Organizer actions verify organizer membership and event ownership.
- 🛡️ Admin routes use a **separate admin JWT** issued from `ADMIN_PASSWORD`.
- 🚫 Events with booking history cannot be deleted, only cancelled.
- 🎫 An event can contain each ticket category only once.

---

## 💻 Run Locally

<details>
<summary><b>1️⃣ Configure PostgreSQL</b></summary>

Create a PostgreSQL database and add `server/.env`:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
JWT_SECRET=replace-with-a-long-random-secret
ADMIN_PASSWORD=choose-an-admin-password
PORT=5000
```

</details>

<details>
<summary><b>2️⃣ Initialize the database</b></summary>

Run the scripts in this order:

```text
database/schema.sql
database/add-photo-url-migration.sql
database/add-event-lifecycle-migration.sql   # existing databases only
database/triggers.sql
database/procedure.sql
database/seed.sql                            # optional demo data
database/regression-tests.sql                # optional verification
```

`database/triggers.sql` is the authoritative trigger and helper-function setup. `database/functions.sql` is kept only as a compatibility no-op.

</details>

<details>
<summary><b>3️⃣ Install dependencies</b></summary>

```bash
cd server && npm install
cd ../frontend-react && npm install
cd ../admin-panel && npm install
```

</details>

<details>
<summary><b>4️⃣ Start the apps</b></summary>

```bash
# Terminal 1 - backend (http://localhost:5000)
cd server
npm run dev

# Terminal 2 - customer frontend
cd frontend-react
npm run dev

# Terminal 3 - admin panel
cd admin-panel
npm run dev
```

Vite prints the frontend URLs in the terminal. Both frontends read the API address from `VITE_API_URL` and fall back to `http://localhost:5000`.

</details>

---

## ☁️ Deployment

| Part | Host | Root directory | Settings |
|---|---|---|---|
| 🗄️ Database | Neon | n/a | Run the SQL scripts against the Neon connection string |
| ⚙️ API | Render (Web Service) | `server` | Build: `npm install`, Start: `npm start` |
| 🎨 Customer site | Vercel | `frontend-react` | Vite, output `dist` |
| 🛠️ Admin panel | Vercel | `admin-panel` | Vite, output `dist` |

**Backend environment variables (Render)**

```env
DATABASE_URL=<Neon connection string>
JWT_SECRET=<long random secret>
ADMIN_PASSWORD=<admin password>
```

**Frontend environment variable (both Vercel projects)**

```env
VITE_API_URL=https://bookmyevent-api-y3je.onrender.com
```

> 💡 Use **no trailing slash**. Each frontend has a `vercel.json` that rewrites all routes to `index.html` so React Router works on refresh, and the backend's CORS `origin` list must include both Vercel URLs.

---

## ✅ Validation

```bash
cd frontend-react && npm run build
cd ../admin-panel && npm run build
```

The SQL regression script `database/regression-tests.sql` verifies cancellation rollback, approval protection, and ticket reactivation without leaving test data behind.

---

<div align="center">

**BookMyEvent** · making event booking reliable, organized, and database-driven. 🎉

</div>