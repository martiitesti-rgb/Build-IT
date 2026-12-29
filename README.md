# Build-IT

A web app for managing construction sites. It replaces scattered spreadsheets, emails and shared folders with one place for schedules, teams, documents and payments, and gives clients a read-only view of their own sites.

University project for the Software Engineering course at the University of Bologna (2025/26), built by a team of three.

> **Status:** academic prototype. The online demo is currently paused.

## Features

- **Construction sites:** create, start, update and close sites, each with a status (planned, in progress, overdue, completed).
- **Overdue check:** a scheduled job runs every night and flags sites that have passed their deadline.
- **Work phases:** plan the phases of each site and assign teams. Updating a phase is blocked if its team is already busy in that period.
- **Documents:** upload technical documents, quotes and invoices, and mark invoices as paid.
- **Statistics:** charts on sites, teams and revenue.
- **Three roles:** administrator, employee and client, each with a different interface.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Recharts |
| Backend | Java 21, Spring Boot 3.5, Spring Data JPA (Hibernate) |
| Database | PostgreSQL (hosted on Supabase) |
| Testing | JUnit |
| Deployment | Vercel (frontend), Railway (backend) |

## Architecture

```
React single-page app  →  Spring Boot REST API  →  PostgreSQL
```

The backend is one Spring Boot application, split into packages by responsibility:

| Package | Responsibility |
|---|---|
| `autenticazione` | Login and registration |
| `gestioneCantieri` | Construction sites and overdue check |
| `gestioneFase` | Work phases and team assignment |
| `gestioneDocumentazione` | Technical and accounting documents |
| `gestioneAmministratore` | Employees, teams and statistics |
| `dominio` | Domain model |
| `repository` | Data access |

Code and design documents use Italian names, because the project was developed in Italian. The full analysis and design documentation, with UML diagrams, is in [`docs/BuildIT.pdf`](docs/BuildIT.pdf).

## Running locally

You need Java 21, Node.js and a PostgreSQL database.

**Backend**

```bash
cd backend
export DB_URL='jdbc:postgresql://localhost:5432/buildit'
export DB_USERNAME='your_username'
export DB_PASSWORD='your_password'
sh mvnw spring-boot:run
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

The API address and the allowed origin currently point to the online deployment. To run everything locally, change `BASE_URL` and `FILE_BASE_URL` in `frontend/src/services/api.ts`, and the allowed origin in `SecurityConfig.java`.

**Tests**

```bash
cd backend
sh mvnw test
```

The tests cover the domain model and the REST controllers. The application context test also needs the database variables above.

## Known limitations

- **Authorisation is enforced only in the interface.** API endpoints do not check the user's role on the server, so the app is not ready for production.
- **Session data is kept in the browser** (`localStorage`) and does not expire.

The next step would be token-based authentication, with role checks on every endpoint. Passwords are already hashed with BCrypt.

## Team

- Martina Testi ([@martiitesti-rgb](https://github.com/martiitesti-rgb))
- Francesco Amichetti ([@fra-amichetti](https://github.com/fra-amichetti))
- Sofia Torzolini

**My contribution (Martina Testi):** I took part in every stage, from requirements and UML design to development, testing and deployment. In the code, I worked mainly on the frontend API layer and app structure, and on the backend controllers for construction sites, work phases and documents.

This is my fork of the [original team repository](https://github.com/fra-amichetti/Build-IT).

## License

[MIT](LICENSE)
