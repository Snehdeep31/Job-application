# Job Application Portal

A full-stack job portal with a React frontend and a Java Spring Boot backend. The application is designed to connect job seekers, employers, and administrators through job discovery, company information, account access, and job-management workflows.

<p align="center">
  <strong>Job Application Portal</strong><br/>
  A full-stack job search and recruitment application
</p>

## Technology stack

| Area | Technologies |
|---|---|
| Backend | Java, Spring Boot 4.0.3, Spring MVC, Spring Security |
| Persistence | Spring Data JPA, Hibernate, MySQL |
| Authentication | JWT, BCrypt password hashing, Spring Security, CSRF |
| Frontend | React 19, Vite 7, JavaScript |
| Client-side routing | React Router 7 |
| HTTP | Axios |
| UI utilities | Tailwind CSS 4, Lucide React, Font Awesome, React Toastify |
| Build tools | Maven, npm |
| Containers | Docker, Docker Compose |

## Repository layout

```text
Job-application/
├── backend/
│   └── jobportal/
│       ├── src/main/java/com/eazybytes/jobportal/
│       ├── src/main/resources/
│       ├── pom.xml
│       ├── Dockerfile
│       └── compose.yml
└── frontend/
    └── job-portal-ui/
        ├── public/
        ├── src/
        │   ├── components/
        │   ├── context/
        │   ├── contexts/
        │   ├── pages/
        │   ├── services/
        │   └── config/
        ├── package.json
        └── vite.config.js
```

See [backend documentation](backend/README.md) and [frontend documentation](frontend/README.md) for component-specific instructions.

## Application capabilities

### User-facing frontend

The React application contains screens and routes for:

- Browsing jobs and viewing job details.
- Exploring companies and company details.
- Registering and logging in.
- Viewing and updating a user profile.
- Viewing applied jobs and saved jobs.
- Employer job posting and job management screens.
- Viewing applicants for an employer's job.
- Contact form and contact page.
- Admin dashboard, company management, employer management, and contact-message management.
- Protected routes that check the user's role before displaying restricted pages.

### Backend capabilities currently present in source

- User registration and login endpoints.
- JWT generation and JWT request validation.
- Password hashing with BCrypt.
- Role-aware request authorization.
- Company listing endpoint.
- Contact-message submission and admin retrieval.
- Sorting and pagination for contact messages.
- Centralized exception handling, validation, auditing, and logging aspects.
- JPA entities and repositories for users, roles, companies, contacts, and jobs.

> **Implementation note:** The frontend contains routes and API client definitions for job posting, applications, saved jobs, and employer/admin workflows. The current backend source tree should be checked before assuming every one of those API operations has a corresponding controller. The backend controllers currently present include authentication, companies, and contacts. Treat the other workflows as frontend/API-contract functionality until their backend endpoints are implemented and verified.

## Architecture

```mermaid
flowchart LR
    U[Job seeker / Employer / Admin] --> UI[React + Vite frontend]
    UI -->|HTTP / JSON| API[Spring Boot REST API]
    API --> SEC[Spring Security + JWT]
    API --> SVC[Controllers and services]
    SVC --> JPA[Spring Data JPA / Hibernate]
    JPA --> DB[(MySQL)]
```

The frontend uses a configurable API base URL. The default is `http://localhost:8080/api`.

## Prerequisites

Install the following before running the project:

- Git
- JDK 22 for the current Maven compiler and Docker build configuration. Review the Java version settings in `backend/jobportal/pom.xml` before choosing a different JDK.
- Maven (or use the included Maven Wrapper).
- Node.js and npm.
- Docker Desktop or a local MySQL server.

The POM declares Spring Boot 4.0.3 and `java.version=21`, while the Maven compiler plugin is configured with source/target 22 and the Dockerfile uses a Java 22 image. Align these settings if you standardize the project on a different Java release.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/Snehdeep31/Job-application.git
cd Job-application
```

### 2. Start MySQL

One option is to start a local MySQL container with a persistent named volume:

```bash
docker run --name Jobportaldb \
  -e MYSQL_DATABASE=jobportal \
  -e MYSQL_ROOT_PASSWORD=change-this-password \
  -p 3308:3306 \
  -v jobportal-data:/var/lib/mysql \
  -d mysql:8.4
```

If the container already exists, start it with:

```bash
docker start Jobportaldb
```

The backend's current `application.properties` expects MySQL at `localhost:3308`, database `jobportal`, username `root`, and a locally configured password. Update the datasource settings to match your database before starting the backend.

### 3. Configure and start the backend

Open a terminal in the backend project:

```bash
cd backend/jobportal
```

Check `src/main/resources/application.properties` and configure the database URL, username, and password for your local environment. Do not commit real credentials.

Build and run with the Maven Wrapper:

Windows:

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd spring-boot:run
```

macOS/Linux:

```bash
chmod +x ./mvnw
./mvnw clean package
./mvnw spring-boot:run
```

Spring Boot uses port `8080` by default unless configured otherwise.

### 4. Configure and start the frontend

Open a second terminal:

```bash
cd frontend/job-portal-ui
npm install
```

Create a `.env.local` file in `frontend/job-portal-ui` if you need to override the API URL:

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api
```

Start the Vite development server:

```bash
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Useful commands

### Backend

```bash
./mvnw clean package
./mvnw test
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` instead of `./mvnw`.

### Frontend

```bash
npm install
npm run dev
npm run build
npm run lint
npm run preview
```

## API configuration

The frontend centralizes API configuration in `frontend/job-portal-ui/src/config/api.js`.

- Default API base URL: `http://localhost:8080/api`
- Override with: `VITE_API_BASE_URL`
- Default API version header: `application/vnd.eazyapp+json;v=1.0`
- Supported version strings in the frontend configuration: `1.0`, `2.0`, and `3.0`

The backend controllers use versioned request mappings for some public endpoints. Confirm the endpoint path, HTTP method, role requirement, and API version when adding or changing frontend service calls.

## Security and configuration notes

- Never commit real database passwords, JWT signing keys, API keys, or production credentials.
- Replace development-only database credentials before deployment.
- Use HTTPS in production.
- Configure allowed CORS origins for the deployed frontend; the current backend configuration allows the local Vite origin.
- Keep JWT signing material outside source control and rotate exposed secrets.
- Review CSRF behavior when changing cookie-based authentication or frontend request handling.
- Do not expose admin endpoints to unauthenticated users.

## Current implementation considerations

- The backend database configuration currently points to a local MySQL instance on port 3308.
- The backend's CORS configuration currently allows `http://localhost:5173`.
- The frontend defaults to a backend URL on port 8080.
- The POM's Java version property, compiler source/target, and Docker base image should be made consistent.
- The checked-in Compose file contains a machine-specific Windows volume path. Replace it with a portable named volume or a local environment-specific path before using Compose on another machine.
- Verify that each frontend workflow has a matching backend endpoint before treating it as end-to-end functionality.

## Contributing

1. Create a feature branch.
2. Keep backend and frontend changes focused.
3. Run the relevant Maven tests and frontend lint/build commands.
4. Update documentation when configuration, endpoints, or workflows change.
5. Open a pull request with a clear summary and test results.

## License

No license file was present in the repository when this documentation was prepared. Add a license file if you intend to specify reuse and distribution terms.
