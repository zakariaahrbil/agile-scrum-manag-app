# Agile Scrum Management App

A web application for managing Agile Scrum projects, built with Spring Boot, MySQL, and JWT-based authentication. The app supports product backlogs, sprints, user stories, tasks, epics, acceptance criteria, and user management with roles (Product Owner, Scrum Master, Developer).

## Features

- **User Authentication** (JWT-based)
- **Role Management**: Product Owner, Scrum Master, Developer
- **Product Backlog**: CRUD operations
- **Sprint Management**: Create, update, and track sprints
- **User Stories & Epics**: Organize and manage user stories and epics
- **Task Management**: Assign, estimate, and track tasks
- **Acceptance Criteria**: Define and validate criteria for user stories
- **Status Tracking**: For tasks, stories, sprints (TODO, IN_PROGRESS, DONE)
- **MySQL & H2 Support**: MySQL for production, H2 for testing
- **Spring Security**: Secure endpoints with JWT

## Tech Stack

- Java 17
- Spring Boot 3.4.3
- Spring Security
- Spring Data JPA
- MySQL (default) / H2 (test)
- Lombok
- JUnit 5, Mockito
- JWT (io.jsonwebtoken)

## Getting Started

### Prerequisites

- Java 17+
- Maven
- MySQL (or use H2 for tests)

### Setup

1. **Clone the repository**
   ```sh
   git clone <repo-url>
   cd agile-scrum-manag-app-final
   ```
2. **Configure Database**
   - Edit `src/main/resources/application.properties` for MySQL settings:
     ```properties
     spring.datasource.url=jdbc:mysql://localhost:3306/scrum
     spring.datasource.username=root
     spring.datasource.password=yourpassword
     ```
   - For testing, H2 is pre-configured in `applicationTest.properties`.
3. **Build & Run**
   ```sh
   ./mvnw spring-boot:run
   ```
   Or on Windows:
   ```sh
   mvnw.cmd spring-boot:run
   ```

## API Overview

- **Auth**: `/api/auth/login`, `/api/auth/register`
- **Product Backlog**: `/api/backlogs`
- **Sprints**: `/api/sprints`
- **User Stories**: `/api/userStories`
- **Tasks**: `/api/tasks`
- **Epics**: `/api/epics`
- **Acceptance Criteria**: `/api/acceptanceCriterias`
- **Users**: `/api/users`

## Entity Relationships

- **ProductBacklog** → _Epics_ → _UserStories_ → _Tasks_ → _AcceptanceCriteria_
- **Sprint** → _SprintBacklog_ → _UserStories_
- **User**: Has a role (Product Owner, Scrum Master, Developer)

## Example Entities

- **Task**: name, description, status, userStory
- **UserStory**: title, description, priority, status, epic, tasks
- **Epic**: name, description, productBacklog, userStories
- **Sprint**: name, startDate, endDate, status, sprintBacklog

## Testing

- Run tests with:
  ```sh
  ./mvnw test
  ```

## License

MIT
