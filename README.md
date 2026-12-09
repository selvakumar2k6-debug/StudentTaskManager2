# Student Task Manager

A full-stack task manager for students. Add, edit, delete, search, filter, and complete tasks, with a live progress bar.

**Tech stack:** React.js (Vite), Java 17, Spring Boot 3, Spring Data JPA, MySQL, REST API

## Run it

**Prerequisites:** Java 17+, Maven, Node 18+, MySQL running locally.

### 1. Backend (port 8080)

```bash
cd backend
export DB_USERNAME=root          # your MySQL user
export DB_PASSWORD=your_password # your MySQL password
mvn spring-boot:run
```

The `student_task_manager` database and the `tasks` table are created automatically on first run.

### 2. Frontend (port 5173)

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. Vite proxies `/api` calls to the Spring Boot server.

## REST API

| Method | Endpoint                         | Description                                        |
|--------|----------------------------------|----------------------------------------------------|
| GET    | `/api/tasks?search=&status=`     | List tasks. `status` is `all`, `pending`, `completed` |
| GET    | `/api/tasks/stats`               | `{ total, completed }` for the progress bar        |
| GET    | `/api/tasks/{id}`                | Get one task                                       |
| POST   | `/api/tasks`                     | Create a task                                      |
| PUT    | `/api/tasks/{id}`                | Update title, notes, priority, due date            |
| PATCH  | `/api/tasks/{id}/toggle`         | Toggle completed                                   |
| DELETE | `/api/tasks/{id}`                | Delete a task                                      |

Example request body for `POST /api/tasks`:

```json
{ "title": "Finish DBMS assignment", "description": "Normalisation questions", "priority": "HIGH", "dueDate": "2026-12-15" }
```

## Project structure

```
backend/   Spring Boot API (controller, service, repository, model, config)
frontend/  React UI (components, api client, styles)
```

## Resume bullets

> **Student Task Manager** | React.js, Spring Boot, Java, MySQL, REST API
> - Built a full-stack task management app with a React.js frontend and a Spring Boot backend exposing REST APIs for task CRUD, keyword search, and status filtering.
> - Persisted data in MySQL using Spring Data JPA, with request validation and centralized error handling.
> - Designed a responsive UI with a live progress tracker, priority levels, and due-date/overdue indicators.
