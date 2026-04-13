# User Management Service – Technical Specification

## Purpose
Provide secure, scalable, and compliant user identity, authentication, and authorization services for the banking web application.

---

### Requirement 1: User Registration and Authentication
- The service SHALL expose REST APIs for user registration, login, logout, and session validation.
- The service SHALL issue and validate OAuth2/JWT tokens for authenticated sessions.
- The service SHALL support integration with external identity providers and MFA.

#### Scenario: User Registration
- **Given** a new user submits registration details,
- **When** the details are validated and stored,
- **Then** the user SHALL receive a confirmation and be able to log in.

#### Scenario: User Login
- **Given** valid credentials,
- **When** the user attempts to log in,
- **Then** the service SHALL authenticate and issue a JWT token.

#### Scenario: Session Validation
- **Given** a JWT token,
- **When** the token is presented to a protected endpoint,
- **Then** the service SHALL validate the token and grant/deny access accordingly.

---

### Requirement 2: User Profile and Credential Management
- The service SHALL allow users to update profile information and reset passwords via secure endpoints.
- All sensitive data (passwords, PII) MUST be encrypted at rest and in transit.

#### Scenario: Password Reset
- **Given** a user requests a password reset,
- **When** the request is validated,
- **Then** the service SHALL trigger an OTP via the Notification Service and allow password update upon verification.

---

### Requirement 3: Authorization and Access Control
- The service SHALL enforce role-based access control (RBAC) for all endpoints.
- The service SHALL integrate with the BFF and Onboarding Service to provide user identity context.

---

### Requirement 4: Compliance and Security
- The service MUST comply with UAE PDPL and ISO 27001.
- All authentication flows SHALL be protected against OWASP Top 10 vulnerabilities.
- The service SHALL log authentication events for auditability.

---

### Technologies and Runtime Stack
- **Language/Framework**: Spring Boot (Java)
- **Database**: PostgreSQL
- **Protocols**: REST API, OAuth2/JWT
- **Security**: TLS, encrypted cookies, secure session management

---

### Components
- **Controllers/Handlers**: REST endpoints for registration, login, profile, password reset.
- **Domain Services**: User credential management, token issuance/validation.
- **Repositories**: PostgreSQL-backed user data storage.
- **Integration Clients**: Notification Service (for OTP), File Storage Service.
- **Security Layer**: OAuth2/JWT, encryption, RBAC enforcement.

---

### APIs (Endpoints)
- `POST /users/register` – Register a new user.
- `POST /users/login` – Authenticate user and issue token.
- `POST /users/logout` – Invalidate session/token.
- `GET /users/me` – Retrieve current user profile.
- `PUT /users/me` – Update user profile.
- `POST /users/password-reset` – Initiate password reset (OTP).
- `POST /users/password-update` – Complete password reset.

---

### Data Models (Fields, Types, Invariants)
- **User**: id (UUID), email (string, unique), password_hash (string), roles (array), created_at, updated_at, status (enum: active, locked, etc.)
- **Session/Token**: token (string), user_id (UUID), issued_at, expires_at

---

### Interactions with Dependencies
- **Notification Service**: REST call to send OTP for password reset/MFA.
- **File Storage Service**: (If user documents are managed) – REST or S3-compatible API.
- **BFF**: Receives and validates tokens for user context.
- **PostgreSQL**: CRUD operations for user and session data.

---

### Key Flows
#### User Registration Flow
1. User submits registration via `/users/register`.
2. Service validates input and stores user in PostgreSQL.
3. Sends confirmation (email/SMS) via Notification Service.
4. User can log in upon confirmation.

#### Login Flow
1. User submits credentials to `/users/login`.
2. Service authenticates and issues JWT token.
3. Token is returned to client for session management.

#### Password Reset Flow
1. User requests reset via `/users/password-reset`.
2. Service generates OTP and sends via Notification Service.
3. User submits OTP and new password to `/users/password-update`.
4. Service validates OTP and updates password.

---

### Error Handling and Resiliency
- All endpoints SHALL return appropriate HTTP status codes and error messages.
- Retry logic for Notification Service integration.
- Circuit breaker for external service failures.

---

### TODOs
- Feature IDs mapping to this service: TODO
- Detailed class/method breakdown (C4): TODO

---