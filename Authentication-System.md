# Authentication System - Overview & Setup

This project uses **JWT (JSON Web Tokens)** for authentication.

The goal was to build a backend login and registration system that supports **two different types of users**:

- Farmers
- Researchers

Users can create an account, log in, and then access protected routes using the token they receive after login.

---

## What users can do

Users can:

- Register as a **farmer** or a **researcher**
- Log in using their credentials
- Receive a **JWT access token**
- Use that token to access protected routes
- Retrieve their user information

---

## Backend structure

The authentication system is organized into different parts to keep the code clean and easier to maintain.

- **models** → database tables (Farmer, Researcher)
- **schemas** → request and response validation
- **repositories** → database queries
- **services** → authentication logic (register, login)
- **routers** → API endpoints
- **core/security** → password hashing and JWT creation/verification

the flow looks like this:
Request → Router → Service → Repository → Database

---

# Farmer Registration

## Endpoint

POST /auth/farmers/register


## What it does

This endpoint creates a new farmer account.

Steps:

- takes farmer information from the request
- checks if the email already exists
- hashes the password before saving
- stores the farmer in the database
- returns the farmer's id, email, and role

## Example Request
```json
{
  "first_name": "Alice",
  "last_name": "Bob",
  "email": "farmer@example.com",
  "experience": "3-5 years",
  "location": "South Africa",
  "password": "Pass1234@"
}
```
---

# Farmer Login

## Endpoint

POST /auth/farmers/login

### What It Does

This endpoint logs a farmer into the system.

Steps performed:

* Finds the farmer using the email

* Verifies the password

* If the credentials are correct, generates a JWT token

* Returns the token

Example Response
```json
{
  "access_token": "your_token_here",
  "token_type": "bearer"
}
```
--------
# Researcher Registration

## Endpoint

POST /auth/researchers/register

### What It Does

This endpoint creates a new researcher account.

Steps performed:

* Receives researcher information from the request

* Checks if the email is already registered

* Validates the organization code

* Validates the date format for the connection end date

* Hashes the password before storing it

* Saves the researcher in the database

* Returns the researcher's id, email, and role

### Example Request
```json
{
  "email": "researcher@example.com",
  "first_name": "Alice",
  "last_name": "Smith",
  "org_code": "1234",
  "connection_end": "2026-12-31",
  "password": "StrongPass1$"
}
```

-----
# Researcher Login
## Endpoint

POST /auth/researchers/login

What It Does

This endpoint logs a researcher into the system.

Steps performed:

* Finds the researcher by email

* Verifies the organization code

* Verifies the password

* Checks if the organization connection has expired

* If everything is valid, generates a JWT token

* Returns the token

Example Response
```json
{
  "access_token": "your_token_here",
  "token_type": "bearer"
}
```
-----
# JWT Token

When a user logs in successfully, the system generates a JWT token.

### The token contains the following information:

sub → the user's email

role → the user's role (farmer or researcher)

exp → expiration time (1 hour)

### The token is signed using:

HS256 algorithm

A secret key stored in .env

If the token is modified or expired, access will be denied.
---
# Protected Routes

Example:

GET /auth/me

This route returns information about the currently authenticated user.

Steps performed:

* Reads the JWT token from the request header

* Verifies and decodes the token

* Retrieves the user from the database

* Returns the user's information

Example Response
```json
{
  "id": 1,
  "email": "farmer@example.com",
  "role": "farmer"
}
```
If the token is invalid, expired, or the user is not found, the API returns:

401 Unauthorized
-----
# Password Security

Passwords are never stored as plain text.

Instead:

* Passwords are hashed using pbkdf2_sha256

* The hashed password is stored in the database

During login:

* The password entered by the user is verified against the stored hashed password.

This helps prevent password leaks if the database is compromised.
----
# Testing the Authentication UI

A simple UI page was added to make testing authentication easier during development.

Open:

http://127.0.0.1:8000/ui

From this page you can:

* Register farmers

* Register researchers

* Log in

* Test token authentication

This UI is only for development/testing purposes.
The real frontend will be built separately.
----
## How to Run the Backend

### 1. Navigate to the backend folder
```bash
cd backend
```
### 2. Create a virtual environment
```bash
python3 -m venv venv
```
### 3. Activate the virtual environment
```bash
source venv/bin/activate
```
### 4. Install dependencies
```bash
pip install -r requirements.txt
```
### 5. Copy the environment file
```bash
cp .env.example .env
```
### 6. Run the server
```bash
python -m uvicorn app.main:app --reload
```
After starting the server, open:
```bash
http://127.0.0.1:8000/docs
```
This page shows all the available API endpoints and allows you to test them.
-----
# API Documentation

FastAPI automatically generates interactive API documentation.

Open:
```bash
http://127.0.0.1:8000/docs
```
You can test all endpoints directly from this page
----
## What the Frontend Team Can Do Next

Now that the backend login and registration system is finished, the frontend team can start building the user interface that connects to these endpoints.

Some things that can be built next:

- Login page  
- Registration page  
- Farmer dashboard  
- Researcher dashboard  

The frontend will also need to handle the authentication token.

After a user logs in, the backend returns a **JWT token**. The frontend should store this token (for example in localStorage or a state manager) and send it with requests that require authentication.

Example header:

Authorization: Bearer <token>

Then the frontend can call this endpoint:

GET /auth/me

This endpoint returns the current user's information and role (farmer or researcher).  
The frontend can use this to decide which dashboard or page the user should be redirected to.

--

# Authentication System - Implementation Details
 
One of the early decisions we made was to keep farmers and researchers as two separate user types. Different roles on the same account as well as separate database tables, separate registration flows, and separate login endpoints. It felt like the cleanest approach given how different they are. Farmers carry fields like experience and location that a researcher would not use. Researchers have org-level access controls that farmers don't need to know about.
 
On the farmer side, the model, `backend/app/models/farmer.py` stores the basics. First name, last name, email, location, hashed password, and an experience field that's constrained to either one of four string literals: `"0-1 years"`, `"1-3 years"`, `"3-5 years"`, or `"5+ years"`. We used Pydantic's `Literal` type for this so no freeform value can make its way through to the database unknowingly. Researchers in `backend/app/models/researcher.py` swap experience and location for their `org_code` and `connection_end` values. The org code has to be exactly four digits as there's a regex validator `(^\d{4}$)` on both the registration and login schemas to enforce it.
 
Password hashing is in `backend/app/core/security.py`. It uses passlib with `pbkdf2_sha256`. Plain-text passwords should never touch the database. The service layer will always hash before storing and calls `verify_password` on login. JWT tokens are generated with `python-jose` using `HS256` with a one-hour expiry. Each token has three claims: `sub` (the user's email), `role` (either `"farmer"` or `"researcher"`), and `exp`. The secret key is read from the `JWT_SECRET` environment variable, with a fallback to `"CHANGE_ME"` if it's not set.
 
Farmer registration and login are in `/auth/farmers` in `backend/app/routers/farmer_auth.py`. Registration first checks for a duplicate email and then raises an `AuthError` if it exists. Login returns a signed JWT in a `TokenResponse`.
 
The researcher login is where it gets a slightly more complicated. Beyond the email and password, researchers also need to provide a four-digit org code. The `login_researcher` service checks all three in a sequence: email lookup, org code match, then password verification. After that it does a date check. It parses `connection_end` and compares it to today's date. If the researcher's association to their organisation has expired, they get a `401` with the message `"Your organization connection has ended"`, even if their password is correct. Since the whole point of the connection end date is to time-limit institutional access, this felt like a good choice.
 
The shared router, `backend/app/routers/me_router.py` handles the endpoints both user types use. `GET /auth/me` decodes the Bearer token, checks out the role, and returns a role-specific JSON object. Farmers will get a location and experience, researchers will get an `org_code` and `connection_end`. `PUT /auth/update-profile` allows either user type to update their name, and researchers can also update their `connection_end` here, which means you can extend access without making them re-register. `PUT /auth/change-password` endpoint will verify the current password before doing anything, and returning a `400` if it's wrong.