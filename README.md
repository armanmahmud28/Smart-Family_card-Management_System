<div align="center">

<img src="frontend/assets/images/bd-logo.png" alt="Project logo" width="110">

# Smart Family Card Management System

A web application for applying for, reviewing and managing family welfare cards in Bangladesh.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-4479A1?logo=mysql&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-6-52B0E7?logo=sequelize&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-Vanilla%20JS-F7DF1E?logo=javascript&logoColor=black)

</div>

> **Academic project.** Built for a Database Management System (DBMS) lab course.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [How It Works](#how-it-works)
- [Database Design](#database-design)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Project Team](#project-team)
- [License](#license)

## Overview

Citizens register, submit a family card application and follow its progress online. Officers and administrators review applications, and a card is issued on final approval. All data is stored in a relational MySQL database.

The project aims to:

- replace paper applications with a structured digital process;
- score applications consistently, using income, family and location data;
- demonstrate relational design, constraints, authentication and CRUD operations in a complete system.

<!-- Screenshots: save images in docs/screenshots/, then uncomment this section.
## Screenshots

| Citizen dashboard | Admin dashboard |
| --- | --- |
| ![Citizen dashboard](docs/screenshots/user-dashboard.png) | ![Admin dashboard](docs/screenshots/admin-dashboard.png) |
-->

## Features

**Citizen portal**

- Registration and login
- Family card application
- Application status tracking
- Digital family card details
- Profile page

**Administrator portal**

- Login with role-based access
- Dashboard with application statistics
- Application approval and rejection
- Multi-level review by officers and district admins
- Automatic eligibility scoring
- Automatic family card issue on final approval

## Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Backend | Node.js, Express.js |
| Database | MySQL 8.0+ |
| ORM | Sequelize |
| Authentication | JWT access tokens, stored refresh tokens, bcrypt |
| Security | Helmet, CORS, express-rate-limit, Joi |
| Logging and jobs | Winston, node-cron |

## How It Works

### Application workflow

```mermaid
flowchart TD
    A[Citizen registers] --> B[Submits application]
    B --> C[Eligibility score calculated]
    C --> D[Submitted]
    D --> E{Officer review}
    E -->|Approve| F[Under review]
    E -->|Reject| R[Rejected]
    F --> G{District admin review}
    G -->|Approve| H[Approved]
    G -->|Reject| R
    H --> I[Family card issued for 2 years]
```

A district admin can also decide on an application before an officer has reviewed it.

### User roles

| Role | Access |
| --- | --- |
| `citizen`, `family_head` | Own profile, applications and card |
| `officer` | First review of applications listed for their upazila or district |
| `admin` | Final decision on applications listed for their district |
| `super_admin` | All applications |

### Eligibility score

Each application is scored out of 100:

| Factor | Rule | Maximum |
| --- | --- | :---: |
| Monthly income (BDT) | ≤ 3,000: 40 · ≤ 6,000: 30 · ≤ 10,000: 20 · ≤ 15,000: 10 | 40 |
| Family head | Female: 20 | 20 |
| Family size | 5 or more: 15 · 3–4: 10 | 15 |
| Special conditions | Disabled member: 8 · Orphan: 4 · Elderly member: 3 | 15 |
| Upazila poverty level | High: 10 · Medium: 6 | 10 |

A score of 70 or more suggests approval, 50–69 manual review, and below 50 likely rejection.

## Database Design

```mermaid
erDiagram
    DIVISIONS ||--o{ DISTRICTS : contains
    DISTRICTS ||--o{ UPAZILAS : contains
    DISTRICTS ||--o{ CITIZENS : "home of"
    UPAZILAS ||--o{ ADMINS : "assigned to"
    CITIZENS ||--o| FAMILIES : heads
    FAMILIES ||--o{ FAMILY_MEMBERS : includes
    CITIZENS ||--o{ APPLICATIONS : submits
    ADMINS ||--o{ APPLICATIONS : reviews
    CITIZENS ||--o| FAMILY_CARDS : holds
    FAMILIES ||--o{ PAYMENTS : receives
    CITIZENS ||--o{ INCOME_RECORDS : declares
    CITIZENS ||--o{ COMPLAINTS : files
    CITIZENS ||--o{ OTP_VERIFICATIONS : requests
```

The diagram shows the main relationships. The `refresh_tokens` and `audit_logs` tables are not linked by foreign keys in the Sequelize models.

**Concepts demonstrated**

- Primary, foreign and unique keys
- One-to-one and one-to-many relationships
- A normalized location hierarchy: division → district → upazila
- `ENUM`, `NOT NULL` and default constraints
- Indexes on frequently filtered columns
- JSON columns for flexible application details

See [`db/schema.sql`](db/schema.sql) for the SQL and [`db/database_schema.pdf`](db/database_schema.pdf) for the schema document.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- [MySQL](https://dev.mysql.com/downloads/) 8.0 or later
- A local web server, such as the VS Code Live Server extension

### 1. Clone the repository

```bash
git clone https://github.com/armanmahmud28/Smart-Family_card-Management_System.git
cd Smart-Family_card-Management_System
```

### 2. Create the database

Open a MySQL client from the project folder (`mysql -u root -p`) and run:

```sql
CREATE DATABASE family_card_system
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

source db/schema.sql
```

You can also import `db/schema.sql` with MySQL Workbench or phpMyAdmin.

### 3. Add location data

The application form needs these districts and upazilas. The IDs match the options in `frontend/apply.html`.

```sql
USE family_card_system;

INSERT INTO divisions (id, division_name) VALUES
  (1, 'Dhaka'), (2, 'Chattogram'), (3, 'Rajshahi');

INSERT INTO districts (id, district_name, division_id) VALUES
  (1, 'Dhaka', 1), (2, 'Chattogram', 2), (3, 'Rajshahi', 3);

INSERT INTO upazilas (id, upazila_name, district_id) VALUES
  (1, 'Demra', 1), (2, 'Savar', 1), (3, 'Keraniganj', 1);
```

### 4. Configure and install the backend

```bash
cd backend
npm install
cp .env.example .env
```

Edit `.env` and set your MySQL password and your own JWT secret. See [Environment Variables](#environment-variables).

### 5. Create the default administrator

```bash
node seedAdmin.js
```

| Phone | Password | Role |
| --- | --- | --- |
| `01700000001` | `admin123` | `super_admin` |

### 6. Start the backend

```bash
npm run dev
```

The API runs at `http://localhost:5000`. On startup, Sequelize also updates the tables to match the models.

### 7. Open the frontend

Open `frontend/index.html` with Live Server. If you change the backend port, update `API_URL` in `frontend/js/main.js`.

## Environment Variables

Set these in `backend/.env`:

| Variable | Description | Example |
| --- | --- | --- |
| `PORT` | Backend port | `5000` |
| `NODE_ENV` | `development` or `production` | `development` |
| `DB_HOST` | MySQL host | `localhost` |
| `DB_PORT` | MySQL port | `3306` |
| `DB_USER` | MySQL user | `root` |
| `DB_PASS` | MySQL password | `your_mysql_password` |
| `DB_NAME` | Database name | `family_card_system` |
| `JWT_SECRET` | Secret that signs access tokens | A long random string |

Access tokens last 15 minutes and refresh tokens last 7 days.

## API Reference

Base URL: `http://localhost:5000/api`

Protected endpoints need the header `Authorization: Bearer <accessToken>`.

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Public | Register a citizen |
| `POST` | `/auth/login` | Public | Citizen login |
| `POST` | `/auth/admin/login` | Public | Administrator login |
| `POST` | `/auth/refresh` | Public | Exchange a refresh token for new tokens |
| `GET` | `/auth/me` | Logged in | Current user profile |
| `POST` | `/applications` | Citizen | Submit an application |
| `GET` | `/applications/my` | Citizen | Own applications, card and profile |
| `GET` | `/admin/applications` | Officer, admin, super admin | List applications and statistics |
| `PUT` | `/admin/applications/:id` | Officer, admin, super admin | Approve or reject an application |
| `GET` | `/family/my` | Citizen | Own family details |
| `GET` | `/payments/my` | Citizen | Own payments |
| `GET` | `/payments` | Admin, super admin | All payments |
| `GET` | `/grievances/my` | Citizen | Own complaints |
| `GET` | `/grievances` | Officer, admin, super admin | All complaints |
| `PUT` | `/grievances/:id/resolve` | Officer, admin, super admin | Resolve a complaint |

**Example: citizen login**

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"phone": "01711111111", "password": "your_password"}'
```

```json
{
  "success": true,
  "accessToken": "<jwt>",
  "refreshToken": "<uuid>"
}
```

## Project Structure

```text
Smart-Family_card-Management_System/
├── backend/
│   ├── config/          # Database connection
│   ├── controllers/     # Request handlers
│   ├── jobs/            # Scheduled jobs
│   ├── middleware/      # Authentication, rate limiting, error handling
│   ├── models/          # Sequelize models and associations
│   ├── routes/          # API routes
│   ├── services/        # Business logic, including eligibility scoring
│   ├── utils/           # Validators, logger and helpers
│   ├── .env.example     # Environment variable template
│   ├── seedAdmin.js     # Creates the default administrator
│   └── server.js        # Backend entry point
├── db/
│   ├── schema.sql       # MySQL schema
│   └── *.pdf            # Schema documents
├── frontend/
│   ├── assets/          # Images
│   ├── css/             # Stylesheets
│   ├── js/              # Shared scripts
│   └── *.html           # Citizen and administrator pages
├── image/               # Logo
└── README.md
```

## Project Team

- **M. Arman Mahmud**
- **Shihab**
- **Badhan**
- **Ruhul**

## License

Developed for academic purposes as part of a Database Management System lab course. No open-source license has been applied.
