# Task Manager — Spring Boot

A small task management web app built with Spring Boot, with a full test suite and a CI/CD pipeline that builds, tests and deploys it as a Docker container.

![Task list](docs/screenshots/tasks.png)

## Features

- Create, edit and delete tasks (title and due date)
- Mark tasks as done, with a Done / Pending status for each one
- Server-rendered pages with Thymeleaf
- In-memory H2 database, with the H2 console at `/h2-console`

## Tech stack

Java 17 · Spring Boot 3.1 (Web, Data JPA) · Thymeleaf · H2 · JUnit 5 · Mockito · Maven · Docker · Jenkins · GitHub Actions

## Architecture

Layered design, with the repository behind an interface so the service can be tested with a mock:

```
controller/  TaskController      → HTTP routes under /tasks
service/     TaskService         → business logic
repository/  TaskRepositoryInterface + TaskRepository (Spring Data JPA)
model/       Task                → JPA entity
```

## Tests

9 tests in three levels:

| Test class | Type | What it checks |
|---|---|---|
| `TaskModelUnitTest` | Unit | The `Task` entity |
| `TaskServiceMockTest` | Unit, with Mockito | Service logic against a mocked repository |
| `TaskRepositoryIntegrationTest` | Integration | Save, find and delete against the H2 database |
| `TaskmanagerApplicationTests` | Smoke | The Spring context starts |

```bash
./mvnw test
```

## CI/CD

- **GitHub Actions** (`.github/workflows/ci.yml`): on every push, builds the project, runs the tests and builds the Docker image.
- **Jenkins** (`Jenkinsfile`): checkout → build → test → package → build the Docker image → replace the running container.

## Run it

With Maven (Java 17 or later):

```bash
./mvnw spring-boot:run
```

With Docker:

```bash
docker build -t task-manager .
docker run -p 8080:8080 task-manager
```

Then open http://localhost:8080.

| Create task |
|---|
| ![Create task](docs/screenshots/create.png) |
