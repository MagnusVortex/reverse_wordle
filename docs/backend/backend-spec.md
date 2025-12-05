# Backend Specification

## Overview

The Backend API is a simple server that handles puzzle data serving for Reverse Wordle. It provides puzzle data to the frontend and manages access to puzzle history. The backend serves as the authoritative source for puzzle data, ensuring data integrity and availability. All validation logic is handled client-side by the frontend; the backend focuses solely on serving puzzle data.

## Functional Requirements

### Core API Functionality
- Serve daily puzzle data (puzzleId containing encoded puzzle information)
- Provide puzzle history/access (ability to retrieve puzzles by date or puzzle identifier)
- Return appropriate error responses for invalid requests or missing puzzles

### Puzzle Data Serving
- Serve puzzle data in encoded format (puzzleId) that contains all information needed for client-side validation
- Support retrieval of current day's puzzle via `GET /puzzle`
- Support retrieval of historical puzzles via `GET /puzzle/{id}` where id is a date (ISO 8601) or puzzle identifier
- Include optional date field for official puzzles (ISO 8601 date string)
- Ensure puzzle data is properly formatted according to API contract (see `docs/interactions/frontend-backend.md`)
- Handle puzzle identifier encoding/decoding (base62 encoding of guesses and final word)

### Data Access
- Query puzzle data from database (when database phase is implemented)
- Handle cases where puzzle data may not be available
- Provide appropriate error responses for missing or unavailable puzzles
- Support optional authentication for future phases (when user accounts are implemented)
- Store deduction attempts in database for logged-in users (future phase - associate with user account and puzzle identifier)
- Retrieve stored progress data for logged-in users when requested (future phase)

## Non-Functional Requirements

### Performance
- Fast response times for puzzle data requests
- Low latency for API endpoints
- Efficient puzzle data encoding/decoding operations

### Reliability
- High availability for serving puzzle data
- Graceful handling of database unavailability (when database is implemented)
- Proper error handling and error response formatting

### Security
- Input validation and sanitization for all API requests
- Protection against common web vulnerabilities (e.g., injection attacks)
- CORS configuration appropriate for frontend access
- Rate limiting considerations (if needed in future phases)

### Scalability
- Ability to handle concurrent requests from multiple frontend clients
- Efficient data retrieval patterns
- Consideration for future growth in puzzle history size

### Maintainability
- Clean separation of concerns (API endpoints, data access, caching)
- Code that is easy to test and modify
- Clear error messages and logging for debugging

## Component-Specific Priorities

- **Availability over consistency**: It's more important to keep the service available and responding to requests than to ensure perfect data consistency across all operations.
- **Simplicity over premature optimization**: Prefer straightforward, readable implementations over complex optimizations unless performance issues are proven. Choose standard patterns and clear code over micro-optimizations. Optimize only when there's a measurable performance problem.
- **Standard patterns over custom solutions**: Prefer well-established frameworks, libraries, and patterns over custom implementations. Use standard HTTP status codes and REST conventions. Choose battle-tested solutions over building from scratch.
- **Clear error messages over generic responses**: Provide specific, actionable error messages that help with debugging. Include relevant context in error responses (e.g., which validation failed, what data was expected). Prioritize developer experience and debugging ease over hiding implementation details.
- **Testability over convenience**: Design code to be easily testable, even if it requires more setup or abstraction. Prefer dependency injection and interfaces over tightly coupled implementations. Structure code so that individual components can be tested in isolation.
- **Stateless design over session state**: Prefer stateless API design where possible. Avoid storing session state on the server when client-side storage is sufficient. Design endpoints to be idempotent and independent when possible.
- **Security by default over convenience**: Apply security best practices by default (input validation, sanitization, secure headers). Don't sacrifice security for developer convenience. Assume all inputs are untrusted and validate accordingly.
- **Logging and observability over silent failures**: Prefer explicit logging of errors, warnings, and important events over silent failures. Include sufficient context in logs for debugging (request IDs, user context, etc.). Make system behavior observable through logs and metrics.
- **API versioning readiness over immediate versioning**: Design APIs with versioning in mind, even if not implemented initially. Use clear, consistent naming that won't require breaking changes. Structure endpoints to allow future versioning without major refactoring.

## Scoping Restrictions

- No user accounts/authentication (initially) - though the backend should be designed to support optional authentication and logged-in users storing progress data in future phases
- No multiplayer features or real-time communication (no WebSockets, server-sent events, etc.)
- No leaderboards (initially)
- Simple caching strategies only (initially)
- No background job processing or scheduled tasks (initially - Wordle Fetcher will be a separate component)
- No file upload/download functionality
- No email or notification services
- Logging done via telemetry only.

## Technology Choices and Rationale

### Deployment Platform: Google Cloud Run

**Choice:** Google Cloud Run (containerized serverless platform)

**Rationale:**
- **Cost-effective**: Pay-per-request pricing with scale-to-zero capability, ideal for a simple read-heavy API
- **Simple deployment**: Standard container (Docker) patterns, easy to develop and test locally
- **Auto-scaling**: Handles traffic spikes automatically without manual configuration
- **Low latency**: Can keep instances warm to minimize cold starts; most requests will hit cache/CDN anyway
- **Standard patterns**: Uses standard HTTP server patterns, compatible with common web frameworks
- **Stateless design**: Fits well with stateless API architecture (no session state required)

**Considerations:**
- Traffic pattern: ~99% of requests are for the current puzzle (highly cacheable)
- Historical puzzle requests are infrequent, making cold starts acceptable for those edge cases
- Can optionally configure minimum instances to keep service warm if needed

### Language: Go

**Choice:** Go (Golang)

**Rationale:**
- **Performance**: Fast compilation and runtime performance, low memory footprint
- **Simplicity**: Simple language with standard library HTTP server, minimal dependencies
- **Concurrency**: Excellent built-in concurrency primitives for handling concurrent requests
- **Deployment**: Single binary deployment, easy to containerize for Cloud Run
- **Standard patterns**: Standard library `net/http` is sufficient for simple APIs
- **Type safety**: Strong typing helps catch errors at compile time

**Considerations:**
- Well-suited for simple, performant APIs
- Standard library HTTP server is sufficient for MVP (no framework required initially)
- Easy to add framework later if needed (Gin, Echo, etc.)

### Data Storage: Hardcoded (MVP)

**Choice:** Hardcoded puzzle data in code (no database initially)

**Rationale:**
- **Simplicity**: Fastest path to MVP, no database setup or migrations needed
- **Sufficient for MVP**: Single puzzle ("Blink, islet, tulip") is enough to validate the system
- **Easy migration**: Can migrate to database later without changing API contract
- **No external dependencies**: Reduces operational complexity for initial development

**Initial Puzzle Data:**
- Solution: "Blink, islet, tulip" (hardcoded as the current puzzle)

**Future Migration Path:**
- Will migrate to database when multiple puzzles or historical access is needed
- Data access layer abstraction allows swapping storage without changing service layer

### HTTP Framework: Standard Library

**Choice:** Go standard library `net/http`

**Rationale:**
- **No dependencies**: Keeps the project lightweight and simple
- **Sufficient for MVP**: Standard library HTTP server handles routing, middleware patterns, and request/response
- **Standard patterns**: Idiomatic Go, well-documented
- **Easy migration**: Can add framework (Gin, Echo, etc.) later if needed without major refactoring

**Considerations:**
- Simple routing with `http.ServeMux` or manual path handling
- Middleware can be implemented as wrapper functions
- JSON handling via standard library `encoding/json`

### Testing: Standard Library

**Choice:** Go standard library `testing` package

**Rationale:**
- **No dependencies**: Built-in testing framework
- **Sufficient for MVP**: Covers unit tests, table-driven tests, benchmarks
- **Standard patterns**: Idiomatic Go testing approach

### Base62 Encoding: Custom Implementation

**Choice:** Custom base62 encoder/decoder implementation

**Rationale:**
- **No dependencies**: Keeps project lightweight
- **Simple requirement**: Base62 encoding is straightforward to implement
- **Full control**: Can optimize for specific use case (encoding puzzle data)
- **Easy to test**: Custom implementation can be thoroughly tested

**Considerations:**
- Will implement base62 encoding/decoding for puzzleId format
- Character set: 0-9, a-z, A-Z (62 characters total)

### Infrastructure as Code: OpenTofu

**Choice:** OpenTofu (Terraform fork) for infrastructure provisioning

**Rationale:**
- **Infrastructure as Code**: Version-controlled, repeatable infrastructure setup
- **Cloud Run support**: Good support for Google Cloud Run resources
- **Free tier**: Works with GCP free tier for cost-effective deployment
- **Declarative**: Infrastructure defined in code, easy to review and modify

**Considerations:**
- Will define Cloud Run service, IAM roles, and related GCP resources
- Supports GCP free tier limits and configurations

### Cloud Provider: Google Cloud Platform (Free Tier)

**Choice:** Google Cloud Platform using free tier

**Rationale:**
- **Cost-effective**: Free tier provides sufficient resources for MVP and initial development
- **Cloud Run**: Free tier includes Cloud Run usage (with limits)
- **Integration**: Works seamlessly with OpenTofu for infrastructure management
- **Scalability**: Can scale beyond free tier as needed

**Considerations:**
- Free tier limits: 2 million requests/month for Cloud Run, 360,000 GB-seconds memory
- Sufficient for MVP and early development phases

### Logging: Structured Logging with slog

**Choice:** Go standard library `log/slog` (Go 1.21+)

**Rationale:**
- **Structured logging**: Key-value pairs for better log parsing and filtering
- **Cloud Logging integration**: JSON output integrates seamlessly with GCP Cloud Logging
- **Standard library**: No external dependencies
- **Context-aware**: Supports adding context to log entries
- **Log levels**: Debug, Info, Warn, Error levels for better observability

**Configuration:**
- Use JSON handler for Cloud Logging compatibility
- Tag all logs with `project: reverse-wordle` for multi-project GCP account filtering
- Include request context (request ID, path, method) in log entries

### CORS: Cross-Origin Resource Sharing

**Choice:** CORS headers required (frontend and backend on different origins)

**Rationale:**
- **Different origins**: Frontend served from Cloud Storage/Cloud CDN, backend API on Cloud Run
- **Browser security**: Browsers block cross-origin requests without CORS headers
- **Required for API access**: Frontend must be able to call backend API from browser

**Implementation:**
- Add CORS middleware to handle preflight OPTIONS requests
- Set appropriate `Access-Control-Allow-Origin` header (specific frontend domain or configurable)
- Set `Access-Control-Allow-Methods: GET` (only GET requests needed initially)
- Set `Access-Control-Allow-Headers` if needed for future authentication

### Error Response Format: Standardized JSON

**Choice:** Consistent JSON error response format

**Rationale:**
- **Consistency**: Predictable error format for frontend error handling
- **Debugging**: Clear error messages with context
- **API contract**: Part of API contract with frontend

**Error Response Format:**
```json
{
  "error": {
    "code": "PUZZLE_NOT_FOUND",
    "message": "Puzzle with identifier '2024-01-15' not found",
    "details": "The requested puzzle does not exist or is not available"
  }
}
```

**HTTP Status Codes:**
- `400 Bad Request`: Invalid request format or parameters
- `404 Not Found`: Puzzle not found
- `500 Internal Server Error`: Server errors
- `401 Unauthorized`: Invalid authentication (future phase)

### Docker: Multi-Stage Builds

**Choice:** Multi-stage Docker builds

**Rationale:**
- **Smaller images**: Final image only contains compiled binary, not Go toolchain (~20-50MB vs ~800MB+)
- **Security**: Use distroless base image (no shell, minimal attack surface)
- **Faster deployments**: Smaller images deploy faster to Cloud Run
- **Cost**: Smaller images reduce storage and transfer costs

**Build Strategy:**
- Stage 1: Build stage with `golang:1.21` image
- Stage 2: Runtime stage with `gcr.io/distroless/base-debian12` (or similar minimal base)
- Copy only compiled binary to final stage

## Component Architecture

The Backend API is a simple server with minimal sub-components:

**Note:** The Game Logic Engine (validation logic for deduction attempts) is not part of the backend. All validation logic is implemented client-side in the frontend. The backend focuses solely on serving puzzle data.

### Data Access Layer
Component responsible for:
- Abstracting data source access (database queries, in-memory lookups initially)
- Retrieving puzzle data by date or identifier
- Handling data source unavailability gracefully
- Encoding puzzle data into puzzleId format (base62 encoding)
- Decoding puzzle identifiers when retrieving puzzles by ID
- Determining current day's puzzle

### Cache (Optional)
Component responsible for:
- Caching puzzle data to improve response times
- Simple caching strategies (initially)
- Cache invalidation when puzzle data is updated

### Authentication (Future Phase)
Component responsible for:
- Validating Bearer tokens (when authentication is implemented)
- Extracting user context from tokens
- Supporting optional authentication for all endpoints

## Sub-Component Interactions

### Request Flow
1. HTTP request arrives at API endpoint
2. Authentication is validated (if provided, future phase)
3. Cache is checked for puzzle data (if cache is implemented)
4. If cache miss, **Data Access Layer** retrieves puzzle data from data source
5. Puzzle data is encoded into response format (puzzleId)
6. Response is returned to client

### Data Flow
- **Data Access Layer** retrieves puzzle data from data source (database or in-memory storage)
- **Cache** (if implemented) stores frequently accessed puzzle data
- **Authentication** (future phase) validates optional Bearer tokens and extracts user context

*See `docs/interactions/frontend-backend.md` for API contracts with Frontend.*

## Usage

*Usage patterns, invocations, and helper scripts will be documented here as the component is developed.*

## Testing Strategy and Conventions

### Unit Testing
- Test data access layer with mocked data sources
- Test puzzle encoding/decoding logic independently
- Test cache behavior (if cache is implemented)
- Test authentication logic (when implemented)

### Integration Testing
- Test complete request/response flow
- Test data access layer with actual data source
- Test cache integration with data access layer
- Test authentication flow (when implemented)

### API Contract Testing
- Test all endpoints with valid requests
- Test authentication requirements (valid tokens, missing tokens, invalid tokens)
- Test error responses for invalid requests
- Verify request/response formats match schemas defined in `docs/interactions/frontend-backend.md`
- Test edge cases in request data (empty strings, invalid formats, malformed dates, etc.)
- Test puzzle identifier validation and parsing

### Data Access Testing
- Test puzzle retrieval by date
- Test puzzle retrieval by identifier
- Test current puzzle retrieval
- Test handling of missing puzzles
- Test database unavailability scenarios (when database is implemented)
- Test data source fallback mechanisms

### Performance Testing
- Test response times for puzzle data requests
- Test concurrent request handling
- Test puzzle encoding/decoding performance
- Identify performance bottlenecks

### Test Conventions
*Test conventions will be documented here when testing framework is chosen.*

## Code Conventions

*Code conventions (naming, file structure, style) will be documented here when technology choices are made.*
