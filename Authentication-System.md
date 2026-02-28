# Overview

This project uses JWT (JSON Web Tokens) for authentication.

## Users can:

- Register with email and password  
- Log in and receive an access token  
- Access protected routes using the token  

## The authentication system is structured using:

- models (database tables)  
- schemas (request/response validation)  
- repositories (database queries)  
- services (business logic)  
- routers (API endpoints)  
- core/security (password hashing and JWT handling)  

repositories (database queries)

services (business logic)

routers (API endpoints)

core/security (password hashing + JWT logic)
------

## Endpoint

POST /auth/register

## What it does

- Takes email and password  
- Hashes the password before storing it  
- Saves the user in the database  
- Returns the user's id and email  

## Example Request

```json
{
  "email": "user@example.com",
  "password": "StrongPass1$"
}
```

## Notes

Currently registration only requires:
- Email  
- Password  

In the future, we can add:

- First name  
- Last name  
- Phone number  
- Date of birth  
- Passport number (for flight booking use case)  

---
#  Login

## JSON Login

Endpoint: POST /auth/login

- Verifies email and password  
- Returns a JWT access token  

Example Response:

```json
{
  "access_token": "your_token_here",
  "token_type": "bearer"
}
```

---
## OAuth2 Login (Swagger UI)

Endpoint: POST /auth/token

Used by Swagger's Authorize button.

Accepts:
- username (email)  
- password  

as form data.

---
#  JWT Token

When a user logs in successfully:

- A JWT token is created  
- The token includes:
  - sub → the user's email  
  - exp → expiration time (1 hour)  

The token is signed using:

- HS256 algorithm  
- A secret key stored in .env  

If the token is modified, the signature will fail and access will be denied.

---
#  Protected Routes

Example: GET /auth/me

This route:

- Reads the JWT from the Authorization header  
- Decodes and validates the token  
- Retrieves the user from the database  
- Returns user information  

If the token is invalid, expired, or user not found:

401 Unauthorized is returned.

---
# Password Security

Passwords are:

- Hashed using pbkdf2_sha256  
- Never stored in plain text  

During login:

- The entered password is verified against the stored hashed password  

---
# How to Run the Backend

1. cd backend  
2. python3 -m venv venv  
3. source venv/bin/activate  
4. pip install -r requirements.txt  
5. cp .env.example .env  
6. python -m uvicorn app.main:app --reload  

Open:

http://127.0.0.1:8000/docs

---
#  Future Improvements

- Password reset via email  
- Email verification  
- Role-based access (admin / customer)  
