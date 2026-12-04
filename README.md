<div align="center">

<img src="assets/readme-cover.webp" alt="Task Management System cover" width="100%" />

# Task Management System

**Secure Spring Boot REST API for tasks: JWT auth, assignment, search, history and e-mail notifications.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/MapStruct-B03A2E?style=for-the-badge" alt="MapStruct" />
</p>

<a href="https://github.com/KhaledAshrafH/Task-Management-System/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Task Management System** is a production-style REST backend built for the **Banque Misr** backend challenge. Users can create, assign, track and search tasks. Every change is audited, users get in-app and e-mail notifications, and access is secured with JWT and role-based authorisation.

## ✨ Features

- **Authentication**: register, log in and log out with JWT. Tokens are persisted and revoked on logout.
- **Roles**: `ADMIN` and `USER`. Admins can assign tasks to anyone and list all users. Regular users only see tasks assigned to them.
- **Task CRUD**: title, description, **status** (`TODO`, `IN_PROGRESS`, `DONE`), **priority** (`LOW`, `MEDIUM`, `HIGH`) and due date, with **soft delete**.
- **Search and filtering** with JPA Specifications: by title, description, status, priority and a due-date range.
- **Pagination** for "created by me", "assigned to me" and admin listings.
- **Task history**: every create, update and delete is logged and can be queried per task or per user.
- **Notifications**: stored in-app (mark as read, delete) and also sent by **HTML e-mail**. For now every e-mail goes to a fixed test address (`// for test only` in `NotificationServiceImpl`). Switch to the commented-out line above it to e-mail each user.
- **Validation and global exception handling** with clear error messages.
- **Unit tests** for the auth and task controllers and services with JUnit 5 and Mockito.
- **Swagger UI** documentation.

## 🔌 API Overview

<details>
<summary><b>Authentication</b></summary>

| Method | Endpoint |
|---|---|
| `POST` | `/api/v1/auth/register` |
| `POST` | `/api/v1/auth/login` |
| `POST` | `/api/v1/auth/logout` |

</details>

<details>
<summary><b>Tasks</b></summary>

| Method | Endpoint | Notes |
|---|---|---|
| `POST` | `/api/v1/tasks` | Create a task |
| `POST` | `/api/v1/tasks/assign` | Admin: create and assign to a user |
| `GET` | `/api/v1/tasks` | All tasks (paginated) |
| `GET` | `/api/v1/tasks/{id}` | Task details |
| `PUT` | `/api/v1/tasks/{id}` | Update |
| `DELETE` | `/api/v1/tasks/{id}` | Soft delete |
| `GET` | `/api/v1/tasks/created` | Tasks I created |
| `GET` | `/api/v1/tasks/assigned` | Tasks assigned to me |
| `GET` | `/api/v1/tasks/assigned/{userId}` | Tasks assigned to a user |
| `GET` | `/api/v1/tasks/search` | Search and filter |
| `GET` | `/api/v1/tasks/{taskId}/history` | Audit trail |

</details>

<details>
<summary><b>Users and notifications</b></summary>

| Method | Endpoint |
|---|---|
| `GET` | `/api/v1/admin/users` |
| `GET` | `/api/v1/users/me/history` |
| `GET` | `/api/v1/users/me/notifications` |
| `GET` | `/api/v1/users/{userId}/notifications` |
| `PUT` | `/api/v1/users/me/notifications/{notificationId}` |
| `DELETE` | `/api/v1/users/me/notifications/{notificationId}` |

</details>

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 17 |
| **Framework** | Spring Boot 3.3 (Web, Validation, Mail) |
| **Security** | Spring Security, JWT (jjwt), Role-based access (ADMIN / USER) |
| **Persistence** | Spring Data JPA, JPA Specifications, Hibernate, MySQL |
| **Mapping** | MapStruct, Lombok |
| **Testing** | JUnit 5, Mockito, Spring Security Test |
| **API docs** | springdoc-openapi (Swagger UI) |
| **Build** | Maven (wrapper included) |

## 📁 Project Structure

```text
src/main/java/banquemisr/challenge05/taskmanagementsystem
├── config/        # application beans
├── controller/    # Auth, Task, User controllers
├── domain/
│   ├── dto/       # request / response DTOs
│   ├── entity/    # User, Task, TaskHistory, Notification, Token
│   ├── enums/     # TaskStatus, TaskPriority, UserRole, ActionType, …
│   └── mapper/    # MapStruct mappers
├── exception/     # custom exceptions + GlobalExceptionHandler
├── repository/    # Spring Data JPA (+ Specifications)
├── security/      # JWT filter & service, logout, SecurityConfig
├── service/       # business logic (+ impl/)
└── util/
src/test/java/...  # controller & service unit tests
```

## 🚀 Getting Started

### Prerequisites

- JDK 17+
- MySQL 8
- Maven 3.6+ (or the bundled `./mvnw`)

### Setup

```bash
git clone https://github.com/KhaledAshrafH/Task-Management-System.git
cd Task-Management-System
```

Create the database `task_management_system_db`, then configure your credentials (environment variables are recommended):

```properties
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
security.jwt.secret-key=${JWT_SECRET}
spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_APP_PASSWORD}
```

### Run and test

```bash
./mvnw spring-boot:run    # http://localhost:8083
./mvnw test               # unit tests
```

The 26 controller and service unit tests run without a database. `TaskManagementSystemApplicationTests` loads the full Spring context, so it needs MySQL running.

Swagger UI: <http://localhost:8083/swagger-ui.html>

> [!TIP]
> To create an admin, register a user and then set their `role` to `ADMIN` in the `users` table.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
