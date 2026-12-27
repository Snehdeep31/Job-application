# Backend — Job Application Portal

This directory contains the Java Spring Boot REST API for the Job Application Portal.

## Stack

- Java (see the Java version note below)
- Spring Boot 4.0.3
- Spring MVC
- Spring Security
- Spring Data JPA and Hibernate
- MySQL Connector/J
- JSON Web Tokens (JJWT 0.13.0)
- Bean Validation
- Lombok
- Maven

## Project structure

```text
backend/jobportal/
├── src/main/java/com/eazybytes/jobportal/
│   ├── aspects/       # Logging, auditing, validation, performance aspects
│   ├── audit/         # JPA auditing support
│   ├── auth/          # Authentication and registration controller
│   ├── company/       # Company controller and service
│   ├── config/        # Web configuration
│   ├── constants/     # Application constants
│   ├── contact/       # Contact-message controller and service
│   ├── dto/           # Request and response DTOs
│   ├── entity/        # JPA entities
│   ├── exception/     # Global exception handling
│   ├── repository/    # Spring Data repositories
│   ├── security/      # Security configuration and JWT filter
│   └── util/          # Shared utilities
├── src/main/resources/
│   ├── application.properties
│   ├── logback.xml
│   └── sql/
├── Dockerfile
├── compose.yml
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## Prerequisites

- JDK 22 is required by the current Maven compiler source/target configuration.
- MySQL reachable at the configured JDBC URL.
- Docker is optional if you use a local MySQL installation instead.

The POM declares `java.version=21`, but configures Maven compiler source/target as 22 and the Dockerfile uses Eclipse Temurin 22. These settings are inconsistent; align them before changing the build JDK or container base image.

## Database configuration

The current `src/main/resources/application.properties` contains these local development defaults:

| Setting | Current value |
|---|---|
| JDBC URL | `jdbc:mysql://localhost:3308/jobportal` |
| Username | `root` |
| Password | `root` |
| Hibernate DDL mode | `update` |
| SQL logging | Enabled |

Change the datasource values to match your local MySQL instance. The checked-in credentials are development defaults only; do not use them in production or commit real credentials.

Example local MySQL container:

```bash
docker run --name Jobportaldb \
  -e MYSQL_DATABASE=jobportal \
  -e MYSQL_ROOT_PASSWORD=change-this-password \
  -p 3308:3306 \
  -v jobportal-data:/var/lib/mysql \
  -d mysql:8.4
```

Make sure the password in `application.properties` matches the container configuration.

## Build and run

From this directory:

Windows PowerShell:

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

Run tests:

```bash
./mvnw test
```

The application uses Spring Boot's default HTTP port 8080 unless another port is configured.

## Implemented API areas

The following controller areas are present in the current Java source:

| Area | Base path / example | Purpose |
|---|---|---|
| Authentication | `/api/auth` | Public login and registration endpoints |
| Companies | `/api/companies` | Public company listing |
| Contacts | `/api/contacts` | Public contact submission and admin contact-message operations |

Examples visible in the source:

- `POST /api/auth/login/public` — authenticate and return a JWT response.
- `POST /api/auth/register/public` — register a job-seeker account.
- `GET /api/companies/public` — retrieve companies.
- `POST /api/contacts/public` — submit a contact message.
- `GET /api/contacts/admin` — retrieve contact messages for administrators.
- `GET /api/contacts/sort/admin` — retrieve sorted contact messages.
- `GET /api/contacts/page/admin` — retrieve paginated and sorted contact messages.
- `PATCH /api/contacts/{id}/status/admin` — update a contact-message status.

Some endpoints use Spring's API version mapping. Check the controller annotations and request headers when calling them.

> The repository also contains Job, Company, User, and Role entities and frontend API definitions for job-related workflows. At the time this README was prepared, the Java source tree did not contain dedicated job, saved-job, or job-application controllers. Verify or implement those backend endpoints before describing those flows as fully operational end to end.

## Security implementation

- Spring Security request authorization using public, secured, and admin path lists.
- JWT validation filter for incoming requests.
- JWT creation through the authentication controller's utility.
- BCrypt password encoding.
- CSRF token repository backed by a cookie.
- CORS configuration currently permits the local Vite origin `http://localhost:5173`.
- A compromised-password checker is registered.

Review `security/PathsConfig.java`, `security/JobPortalSecurityConfig.java`, and the JWT filter when changing access rules.

## Docker

The backend Dockerfile expects a prebuilt artifact at `target/job-portal.jar` and uses Eclipse Temurin 22. Confirm that the Maven build produces that exact JAR name before building the image; otherwise adjust the Dockerfile copy path or the Maven artifact name.

The checked-in `compose.yml` uses a machine-specific Windows host volume path. Replace it with a named volume for a portable setup before sharing or deploying the Compose configuration.

## Configuration checklist before deployment

- Move database credentials and JWT signing secrets out of source files.
- Use a least-privileged database account.
- Disable SQL statement logging where it could expose sensitive data.
- Configure production CORS origins.
- Use HTTPS and secure cookie settings.
- Set an appropriate Hibernate schema-management strategy for production rather than blindly using `update`.
- Align Java versions across Maven, compiler plugin, and Docker.
- Add integration tests for authentication, authorization, and each exposed REST endpoint.
