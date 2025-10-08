## 1. User Authentication

### Description
Handles user registration, login, password management, and authentication for secure access to the platform.

### API Endpoints
| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | Login a user |
| POST | /api/auth/logout | Logout the current session |
| POST | /api/auth/forgot-password | Request password reset link |
| POST | /api/auth/reset-password | Reset password using token |

---

### Input/Output Specifications

#### Register
**Input**
```json
{
  "username": "string",
  "email": "string",
  "password": "string"
}
**Output**
```json
{
  "message": "User registered successfully",
  "user_id": "uuid"
}
{
  "email": "string",
  "password": "string"
}
{
  "access_token": "jwt_token",
  "refresh_token": "jwt_token"
}

