# Authentication API Design

## 1. Overview
This document describes the API for user authentication, including request/response structures, database mappings, and error handling.

---

## 2. Endpoint: `POST /api/auth/login`

### Request
#### Request Body:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

#### Validation:
- **Email**:
  - Required
  - Must match regex: `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`
- **Password**:
  - Required
  - Minimum length: 8 characters

---

### Response
#### Success (200):
```json
{
  "token": "jwt-token",
  "user": {
    "id": "USER-001",
    "name": "John Doe",
    "role": "advisor"
  }
}
```

#### Error (401):
```json
{
  "error": "Invalid email or password"
}
```

#### Error (400):
```json
{
  "error": "Validation failed",
  "details": {
    "email": "Invalid email format",
    "password": "Password must be at least 8 characters long"
  }
}
```

---

## 3. Database Mapping
### Table: `accounts`
| Field          | Description               | Source Field |
|----------------|---------------------------|--------------|
| `user_id`      | Email address             | `email`      |
| `password_hash`| Hashed password           | `password`   |
| `status`       | Account status            | -            |
| `last_login_at`| Last login timestamp      | -            |

---

## 4. Error Handling
- **401 Unauthorized**: Invalid email or password.
- **400 Bad Request**: Validation errors in the request body.
- **500 Internal Server Error**: Unexpected server issues.

---

## 5. Security
- Use bcrypt for password hashing.
- Return JWT tokens with a 1-hour expiration time.
- Implement rate limiting to prevent brute force attacks.