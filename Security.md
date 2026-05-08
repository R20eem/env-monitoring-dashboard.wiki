# Security Policy

## What is a Security Policy

A security policy is a set of criteria used to provide security services. 
It defines what those services should provide and constrains how they should 
be implemented (University of Leeds, COMP2860, 2026). For example, a password 
policy defines how many and what characters must be used, and an access policy 
defines what resources certain users can view or edit.

For Eco Leaf, the security policy covers how we protect user data, how we 
control access to different parts of the system, and how we validate input 
to prevent misuse.

---

## 1. Authentication and Access Control

Users must register with a valid email address and a password that meets the 
following requirements:

- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character

These rules were enforced in the backend and tested with automated tests. 
Attempting to register with a weak password returns a 422 error with a specific 
message explaining which requirement was not met.

Role-based access control is enforced at every protected endpoint. Farmers and 
researchers are stored in separate tables and given different permissions:

- Farmers can access the scanner, farmer dashboard, blog, and profile
- Researchers can access the researcher dashboard, blog, and profile
- Researchers cannot use the scanner — attempting to do so returns 403 Forbidden
- Unauthenticated users can only access the public dashboard

All protected routes require a valid JWT token. Missing or invalid tokens return 
401 Unauthorised. This was tested across all protected endpoints.

---

## 9. Hashing Algorithm: pbkdf2_sha256

We used **pbkdf2_sha256** (Password-Based Key Derivation Function 2) to hash 
passwords before storing them in the database. This was implemented using the 
`passlib` library in Python.

PBKDF2 was chosen because it is a key derivation function specifically designed 
to produce a cryptographic key from a password. It applies a hashing function 
many times in sequence, which makes it computationally expensive to crack 
through brute force. This is important because even if an attacker gained access 
to the database, recovering the original passwords would require significant 
computational effort.

We chose pbkdf2_sha256 specifically because it is widely used, well documented, 
and suitable for API authentication. It could be swapped for a stronger algorithm 
such as bcrypt or argon2 in a future version if higher security requirements 
were needed.

Passwords are never stored or logged in plain text anywhere in the system. 
The hash_password function is called before any password reaches the database, 
and verify_password is used at login to compare the submitted password against 
the stored hash without ever reversing it.

---

## 10. JWT: JSON Web Token Authentication

After a successful login, the system issues a JSON Web Token (JWT) signed using 
the **HS256** algorithm (HMAC with SHA-256).

HS256 was chosen because it is simple, fast, and the most commonly used algorithm 
for API authentication. It uses a shared secret key to sign the token, meaning 
any attempt to modify the token payload will cause the signature to fail 
verification and the request will be rejected.

Each token contains:

- **sub** the user's email address, used to identify who the token belongs to
- **role** farmer or researcher, used to enforce role-based access control
- **exp** the expiration time, set to 60 minutes from login

We use tokens instead of sessions because the system is stateless. The user 
sends the token with every request to a protected endpoint. The server decodes 
and verifies the token on every request without needing to store session data. 
If the token has expired or been tampered with, the request is rejected with 
a 401 response.

This approach means the system scales well and does not require server-side 
session management, which aligns with our decision to use a lightweight FastAPI 
backend.

---

## 4. Input Validation

All incoming data is validated before being processed or stored. This includes:

- Email format validation at registration
- Password strength validation at registration
- Sensor data range validation before storing readings
- Date format validation on researcher dashboard filters
- Status value validation on export endpoints

Invalid inputs are rejected with appropriate error codes (400 or 422) and clear 
error messages. This prevents corrupted or malicious data from entering the system.

---

## 5. Researcher Access Expiry

Researchers are linked to an organisation through an access expiry date set at 
registration. If a researcher's connection end date has passed, their login 
attempt is rejected with a 401 response and a clear expiry message. This reflects 
real-world scenarios where researcher access depends on being part of an active 
organisation.

---

## 6. Duplicate and Abuse Prevention

The system prevents the following actions:

- Registering with an email that already exists; returns 400
- Liking the same post more than once; returns 400
- Unauthenticated users posting, liking, or commenting; returns 401
- Researchers accessing farmer-only endpoints; returns 403

---

## 7. Data Privacy

User data is stored with the minimum information required for the system to 
function. Sensor readings are stored at site level, not linked to individual 
users. UX testing participants were anonymised using codes (P1 through P6) 
and no personally identifying information was recorded or stored.

---

## 8. Test Coverage

Security criteria were tested as part of our automated test suite. The following 
scenarios were specifically tested:

| Scenario | Expected Behaviour | Test |
|---|---|---|
| Register with duplicate email | Returns 400 | test_register_farmer_duplicate_email |
| Register with weak password | Returns 422 | test_register_farmer_weak_password_no_uppercase |
| Login with wrong password | Returns 401 | test_login_farmer_wrong_password |
| Expired researcher login | Returns 401 | test_login_researcher_expired_connection |
| Access protected route without token | Returns 401 or 403 | test_me_requires_token |
| Researcher accessing scanner | Returns 403 | test_upload_scan_researcher_not_allowed |
| Invalid token submitted | Returns 401 | test_me_rejects_invalid_token |
| Like same post twice | Returns 400 | test_like_post_twice |
| Export with invalid date format | Returns 400 | test_researcher_data_invalid_date |

---

## References

Dr James Dyer, (2026) *COMP2860 Beyond the Core: Advanced Hardware, Operating Systems and Parallelism: Lecture 1.7.1*. 
University of Leeds, School of Computing.