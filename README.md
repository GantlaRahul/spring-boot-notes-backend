# Spring Boot Crash Course - Notes Backend

A REST API for a notes app, built with **Kotlin** and **Spring Boot 3**. It has JWT authentication (access and refresh tokens), MongoDB persistence and request validation.

## Features

- User registration and login with email and password
- Short-lived JWT access tokens (15 minutes) and long-lived refresh tokens (30 days)
- Refresh tokens stored hashed in MongoDB with automatic expiry
- Create, list and delete notes, scoped to the logged-in user
- Input validation with clear error messages
- Stateless Spring Security configuration
- Example Nginx and systemd files in `deployment/`

## Tech Stack

| Area | Technology |
|------|------------|
| Language | Kotlin 1.9.25 |
| Framework | Spring Boot 3.4.3 (Web, Security, Validation) |
| Database | MongoDB (Spring Data MongoDB) |
| Auth | JWT (jjwt 0.12.6) |
| Build | Gradle (Kotlin DSL), Gradle Wrapper 8.13 |
| Java | JDK 17 |

## Getting Started

### Prerequisites

- JDK 17
- A MongoDB instance (local or MongoDB Atlas)

### Environment variables

| Variable | Description |
|----------|-------------|
| `MONGODB_CONNECTION_STRING` | MongoDB URI, e.g. `mongodb://localhost:27017/notes` |
| `JWT_SECRET_BASE64` | Base64-encoded secret of at least 32 bytes |

Generate a JWT secret: `openssl rand -base64 64`

### Run locally (Windows PowerShell)

```powershell
$env:MONGODB_CONNECTION_STRING = "mongodb://localhost:27017/notes"
$env:JWT_SECRET_BASE64 = "<your-generated-secret>"
.\gradlew.bat bootRun
```

On Linux/macOS use `export VAR=value` and `./gradlew bootRun`.

The server starts on http://localhost:8085.

### Run tests

```
./gradlew test
```

## API Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | No | Health check |
| POST | `/auth/register` | No | Register a new user |
| POST | `/auth/login` | No | Log in, returns access and refresh tokens |
| POST | `/auth/refresh` | No | Exchange a refresh token for a new token pair |
| POST | `/notes` | Bearer token | Create or update a note |
| GET | `/notes` | Bearer token | List the current user's notes |
| DELETE | `/notes/{id}` | Bearer token | Delete one of your notes |

Passwords must be at least 9 characters and contain an uppercase letter, a lowercase letter and a digit.

Example request body for `/auth/register` and `/auth/login`:

```json
{ "email": "user@example.com", "password": "Password123" }
```

Example request body for `POST /notes` (send the header `Authorization: Bearer <accessToken>`):

```json
{ "title": "Shopping", "content": "Milk, eggs", "color": 4294967295 }
```

## Credits

Based on the Spring Boot crash course by Philipp Lackner (PL Coding).
