# Login Screen Design

## 1. Overview
This document describes the design of the login screen, including UI elements, validation rules, and API integration.

---

## 2. Screen Layout
![Login Screen](../assets/login_screen.png)  
*Note: Replace the above placeholder with an actual screenshot of the login screen.*

### UI Elements:
1. **Email Input Field**:
   - Placeholder: "Enter your email"
   - Validation:
     - Required
     - Must be a valid email format
     - Error Message: "Please enter a valid email address."

2. **Password Input Field**:
   - Placeholder: "Enter your password"
   - Validation:
     - Required
     - Minimum 8 characters
     - Error Message: "Password must be at least 8 characters long."

3. **Login Button**:
   - Label: "Login"
   - Disabled until all fields are valid.

4. **Forgot Password Link**:
   - Redirects to the password recovery screen.

5. **Error Message Area**:
   - Displays API error messages (e.g., "Invalid email or password").

---

## 3. API Integration
### Endpoint:
`POST /api/auth/login`

### Request Body:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

### Response:
- **Success (200)**:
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
- **Error (401)**:
  ```json
  {
    "error": "Invalid email or password"
  }
  ```

---

## 4. Validation Rules
- **Email**:
  - Must match regex: `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`
- **Password**:
  - Minimum length: 8 characters

---

## 5. Notes
- Ensure the screen is responsive for both desktop and mobile devices.
- Use the `created_at` and `updated_at` fields from the `accounts` table to track login timestamps.