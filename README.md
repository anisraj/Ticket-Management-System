# Ticket Management System

A full-stack ticket tracker. Users sign in with email and password or with Google, create and search tickets, and admins get a dashboard with live numbers and recent activity.

**Angular 22** (standalone components, signals) · **Spring Boot 4** · **MySQL** · **JWT**

## Features

**Accounts**
- Register, then sign in with email and password
- Sign in with Google (the ID token is verified on the server)
- Two roles, `USER` and `ADMIN`, with role-based routes in the app and role checks on the server

**Tickets**
- Paged list with search and sorting. The page, size, sort and search text live in the URL, so a link or the Back button restores the same view
- A second list with infinite scroll
- Ticket detail page that also shows the assignee when there is one
- Create-ticket form with:
  - rules that depend on the ticket type: a bug needs steps to reproduce, an access request needs a company manager email, and critical priority needs a justification
  - a check that the escalation date is not after the due date
  - a live "title already exists" check that waits until you stop typing
  - a list of watcher emails where rows can be added and removed

**Admin**
- Dashboard with ticket counts per status, an overdue count and a recent-activity feed

**App shell**
- Responsive header and side drawer, a user menu with the profile picture, loading spinner, toast messages, and 403 and 404 pages

## Tech stack

| Part | Tools |
|---|---|
| Frontend | Angular 22, TypeScript, RxJS, Tailwind CSS v4, Angular Material (snackbar) |
| Backend | Java 17, Spring Boot 4, Spring Security, Spring Data JPA, Bean Validation, MapStruct, Lombok |
| Database | MySQL, schema managed with Flyway migrations |
| Auth | JWT (jjwt), Google Identity Services, BCrypt password hashing |

## Project structure

```
Ticket-Management-System/
├── Backend/                         Spring Boot API (port 3000)
│   └── src/main/
│       ├── java/me/anis/ticketmanagement/
│       │   ├── config/              security, CORS, JWT and Google settings
│       │   ├── controllers/         REST endpoints and the global error handler
│       │   ├── services/            business logic, JWT, Google token check
│       │   ├── entities/ repositories/ mappers/ dtos/
│       │   ├── validation/          cross-field ticket rules
│       │   └── filters/             JWT authentication filter
│       └── resources/db/migration/  Flyway SQL migrations
└── Frontend/                        Angular app (port 4200)
    └── src/app/
        ├── core/                    auth, guards, interceptors, layout, config, services
        ├── features/                login, register, tickets, ticket-detail, dashboard, admin, reports
        └── shared/                  status badge, spinner, validators, directives, models
```

## Getting started

### Prerequisites

- **Java 17** or newer
- **Node.js** 22.22 or newer (or 24+), with npm
- **MySQL 8** running on `localhost:3306`

### 1. Backend

Create the file `Backend/.env` (it is git-ignored) with a long random secret:

```bash
cd Backend
echo "JWT_SECRET=$(openssl rand -base64 64 | tr -d '\n')" > .env
```

The default database settings are in `src/main/resources/application-dev.yaml` (user `root`, password `root`). Change them to match your MySQL. The database `ticket_management_system` and all tables are created automatically on the first start.

```bash
./mvnw spring-boot:run
```

The API runs at http://localhost:3000.

### 2. Frontend

```bash
cd Frontend
npm install
npx ng serve
```

Open http://localhost:4200 and register an account.

### 3. Make yourself an admin (optional)

New accounts start as normal users. To open the Dashboard and Reports pages, change the role in the database and log in again:

```sql
UPDATE users SET role = 'ADMIN' WHERE email = 'you@example.com';
```

### 4. Google sign-in (optional)

Without a Google client ID, the Google button shows "not set up" and the password login still works. To turn it on:

1. In the Google Cloud Console, create an **OAuth client ID** of type *Web application* and add `http://localhost:4200` as an authorised JavaScript origin.
2. Add `GOOGLE_AUTH_CLIENT_ID=<your-client-id>` to `Backend/.env`.
3. Put the same ID in `Frontend/src/app/core/config/google.config.ts`.

A Google client ID is not a secret. The server still checks every ID token for its signature, audience, expiry and verified email.

## Configuration

| Setting | Where | Default |
|---|---|---|
| `JWT_SECRET` | `Backend/.env` | none, required |
| `GOOGLE_AUTH_CLIENT_ID` | `Backend/.env` | empty (Google sign-in off) |
| Database URL, user, password | `application-dev.yaml` | local MySQL, `root` / `root` |
| Allowed browser origin (CORS) | `application.yaml` (`app.cors.allowed-origin`) | `http://localhost:4200` |
| Access token life | `application.yaml` (`spring.jwt.accessTokenExpiration`) | 30 seconds, short on purpose to test refresh |
| Refresh token life | `application.yaml` (`spring.jwt.refreshTokenExpiration`) | 7 days |
| Secure cookie flag | `application.yaml` (`spring.jwt.cookieSecure`) | `false` for local HTTP, set `true` behind HTTPS |
| API address | `Frontend/src/app/core/config/api.config.ts` | `http://localhost:3000` |

## How authentication works

1. **Login.** The server checks the password (or the Google token) and returns a short-lived **access token** in the response body. It also sets a **refresh token** in an `HttpOnly` cookie that JavaScript cannot read.
2. **Storing.** The app keeps the access token and user in `sessionStorage`. They survive a page refresh and disappear when the tab closes.
3. **Every request.** A token interceptor adds `Authorization: Bearer ...` to calls to the API. It skips the `/auth/*` endpoints.
4. **Expired token.** When a request gets a 401, a refresh interceptor asks the server for a new access token using the cookie. If several requests fail at the same moment, only one refresh is sent and the others wait and then retry.
5. **Refresh fails.** The user is logged out once and sent to the login page with one message.

Other interceptors give a global loading spinner (counter based, with a per-request opt-out through `HttpContext`) and a snackbar for server and network errors.

Route guards control what the user sees in the browser. Real access control is on the server: `/admin/**` requires the `ADMIN` role.

## API overview

| Area | Base path | What it does |
|---|---|---|
| Authentication | `/auth` | login, Google login, token refresh, logout |
| Users | `/users` | registration and user profile |
| Tickets | `/tickets` | list with paging, search and sort, details, title check, create |
| Admin | `/admin` | dashboard summary and recent activity (ADMIN only) |

Validation errors come back as a JSON object of `field: message`, which the forms show next to the right field.

## Running the tests

```bash
cd Backend  && ./mvnw test
cd Frontend && npx ng test
```

## Roadmap

- [ ] Change a ticket's status and assign it to a user
- [ ] Reports page (currently a placeholder)
- [ ] Refresh tokens that can be revoked on the server
- [ ] Docker Compose for the API, database and app
- [ ] More unit and end-to-end tests

## Author

Anis, [@anisraj](https://github.com/anisraj)
