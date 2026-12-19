# scheduling-api
RESTful scheduling API built with Spring Boot, Spring Data JPA and PostgreSQL. Practice project covering layered architecture, unit testing, Docker and CI/CD.

**Status:** under development. Features marked as *planned* are not implemented yet.

## Tech stack

**Current**
- Java 21
- Spring Boot 4.2.1 (Web MVC, Validation, Actuator, DevTools)
- Maven (Maven Wrapper included, no local Maven installation needed)

**Planned**
- Spring Data JPA + PostgreSQL
- Flyway migrations
- JUnit 5 + Mockito
- Docker and Docker Compose
- GitHub Actions (CI)
- Monitoring with Actuator, Prometheus and Grafana

## Getting started

### Prerequisites

- JDK 21
- Git

### Run locally

```bash
git clone https://github.com/Davi-bit-source/scheduling-api.git
cd scheduling-api
```

On Windows (PowerShell):

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux/macOS:

```bash
./mvnw spring-boot:run
```

The application starts on port `8080`. To check that it is running, open:

```
http://localhost:8080/actuator/health
```

The response should contain `"status":"UP"`.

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
- [ ] PostgreSQL with Docker and database configuration
- [ ] Client CRUD
- [ ] Service and Appointment CRUD with business rules
- [ ] Unit and integration tests
- [ ] API documentation (OpenAPI/Swagger)
- [ ] CI with GitHub Actions
- [ ] Dockerfile and Docker Compose
- [ ] Monitoring

## Development workflow

- `main`: stable releases only
- `develop`: integration branch
- `feature/*`: one branch per Issue, merged into `develop` through Pull Requests
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, `docs:`, `test:`)

## License

This project is licensed under the [MIT License](LICENSE).
