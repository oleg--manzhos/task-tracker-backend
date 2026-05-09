# Task Tracker Backend

Demo backend for the Angular + Spring Boot + H2 "From Click to Database" project.
This project was created to support https://www.youtube.com/watch?v=kwuNsfEQIQI

## Requirements

- Java 21
- Maven 3.9+

## Run

```bash
mvn spring-boot:run
```

Backend starts here:

```text
http://localhost:8080
```

## API

```text
GET    /api/tasks
GET    /api/tasks/{id}
POST   /api/tasks
PUT    /api/tasks/{id}
DELETE /api/tasks/{id}
```

## Create task example

```json
{
  "title": "Learn REST",
  "description": "Understand frontend, backend, API and DB"
}
```

The backend creates the task with status:

```text
TODO
```

## Update task example

```json
{
  "title": "Learn REST",
  "description": "Understand frontend, backend, API and DB",
  "status": "IN_PROGRESS"
}
```

Allowed statuses:

```text
TODO
IN_PROGRESS
DONE
```

## H2 Console

Open:

```text
http://localhost:8080/h2-console
```

Use:

```text
JDBC URL: jdbc:h2:mem:tasks-db
User Name: sa
Password: leave empty
```

Check table:

```sql
SELECT * FROM TASKS;
```
