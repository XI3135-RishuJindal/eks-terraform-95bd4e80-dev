# User Management Service – Design

## Technical Approach
- Implemented as a Spring Boot microservice with RESTful APIs.
- Uses PostgreSQL for persistent user and session data.
- OAuth2/JWT for authentication and session management.
- Integrates with Notification Service for OTP/MFA via REST.
- Exposes endpoints for registration, login, profile management, and password reset.
- All sensitive operations require TLS and secure cookie/session handling.

## Architecture Decisions
- Chose Spring Boot for robust security and enterprise support.
- PostgreSQL selected for ACID compliance and scalability.
- OAuth2/JWT standardizes authentication across services.
- RBAC implemented for fine-grained access control.
- All external integrations (Notification, File Storage) are decoupled via REST clients.

## Data Flow
1. API request received (e.g., registration, login).
2. Controller validates and delegates to domain service.
3. Domain service interacts with repository (PostgreSQL) and external services as needed.
4. Responses are returned with appropriate status and tokens.

## APIs and File/Component Changes
- Controllers: UserController (handles all user-related endpoints).
- Services: UserService, AuthService, PasswordResetService.
- Repositories: UserRepository, SessionRepository.
- Integration: NotificationClient, FileStorageClient.
- Security: OAuth2Config, JwtTokenProvider, RBAC middleware.

---