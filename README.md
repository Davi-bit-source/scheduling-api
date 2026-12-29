# scheduling-api

RESTful scheduling API built with Spring Boot, Spring Data JPA and PostgreSQL. Practice project covering layered architecture, unit testing, Docker and CI/CD.

**Status:** under development. Features marked as *planned* are not implemented yet.

## Tech stack

**Current**
- Java 21
- Spring Boot 4.2.1 (Web MVC, Validation, Actuator, DevTools, Data JPA)
- PostgreSQL 18, running in a container with Docker Compose
- Maven (Maven Wrapper included, no local Maven installation needed)
- Flyway migrations

**Planned**
- JUnit 5 + Mockito
- Dockerfile for the API and a complete Docker Compose setup (API + database)
- GitHub Actions (CI)
- Monitoring with Actuator, Prometheus and Grafana

## Getting started

### Prerequisites

- JDK 21
- Git
- Docker, with Docker Compose

### Run locally

Run all commands from the project root.

**1. Clone the repository**

```bash
git clone https://github.com/Davi-bit-source/scheduling-api.git
cd scheduling-api
```

**2. Create your `.env` file**

Copy the example file and fill in the values (use a development-only password).

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

| Variable | Description |
|---|---|
| `POSTGRES_DB` | Name of the database created on the first startup |
| `POSTGRES_USER` | Database user |
| `POSTGRES_PASSWORD` | Password of the database user |

The `.env` file is ignored by Git and must never be committed.

**3. Start the database**

```bash
docker compose up -d
```

**4. Run the application**

```bash
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

**5. Check that it is running**

Open:

```
http://localhost:8080/actuator/health
```

The response should contain `"status":"UP"`.

### Database notes

- PostgreSQL is exposed on port **5433** of your machine (port 5432 inside the container), to avoid conflicts with a PostgreSQL installed locally. If you change the port, update both `docker-compose.yml` and the datasource URL in `src/main/resources/application-dev.yml`.
- Data is stored in the named volume `postgres_data`, so it survives container restarts and `docker compose down`.
- The `POSTGRES_*` variables only take effect the first time the database is created. To start from scratch (this **deletes all data**), run `docker compose down -v`.
- Stop the database without removing it: `docker compose stop`.

### Database migrations

The schema is versioned with Flyway. Migrations live in `src/main/resources/db/migration` and run automatically on application startup.

- Never edit a migration that has already been applied. Create a new one (`V2__...`) instead.
- Hibernate runs with `ddl-auto: validate`: it checks the entities against the schema and never changes it.

### Configuration

The application uses the `dev` profile by default. The datasource credentials are read from the `.env` file through `spring.config.import`, so no credentials are stored in the repository.

| File | Purpose |
|---|---|
| `src/main/resources/application.yml` | Common settings, default profile and `.env` import |
| `src/main/resources/application-dev.yml` | Datasource and JPA settings for development |
| `docker-compose.yml` | PostgreSQL service and volume |
| `.env.example` | Template for the required environment variables |

### Tests

```bash
./mvnw test
```

The tests load the Spring context with the `dev` profile, so **the database must be running** (`docker compose up -d`). Test isolation (a dedicated test profile or Testcontainers) is planned.

## Project structure (planned)

The project follows a layered architecture. Packages are created as the first class of each layer is added.

```
src/main/java/com/davi/scheduling
├── controller   # REST endpoints
├── service      # business rules
├── repository   # data access (Spring Data JPA)
├── model        # JPA entities
├── dto          # request/response objects
└── exception    # custom exceptions and global error handling
```

## Domain (planned)

- **Client:** name, email, phone
- **Service:** name, description, duration, price
- **Appointment:** client, service, start/end time, status (`SCHEDULED`, `COMPLETED`, `CANCELED`)

Business rules:
- Active appointments cannot overlap in time
- Appointments cannot be scheduled in the past
- Canceling an appointment frees its time slot
- Client email must be unique

## Roadmap

- [x] Project setup (Spring Boot + Maven)
- [x] PostgreSQL with Docker and database configuration
- [x] Flyway migrations and clients table
- [ ] Client CRUD
- [ ] Service and Appointment CRUD with business rules
- [ ] Unit and integration tests
- [ ] API documentation (OpenAPI/Swagger)
- [ ] CI with GitHub Actions
- [ ] Dockerfile and Docker Compose for the API
- [ ] Monitoring

## Development workflow

- `main`: stable releases only
- `develop`: integration branch (default branch)
- `feature/*`: one branch per Issue, merged into `develop` through Pull Requests
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, `docs:`, `test:`)

## License

This project is licensed under the [MIT License](LICENSE).