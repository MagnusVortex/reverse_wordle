# Frontend-Backend Integration

## Overview

This document defines the API contract and interaction patterns between the Frontend and Backend API components. The frontend requests puzzle data, which includes all information needed for client-side validation. The backend serves puzzle data only; all validation logic is handled client-side.

## Authentication

The API supports optional authentication for all endpoints. When provided, authentication may enable additional features in future phases. All endpoints function without authentication.

**Authentication Method:**
- Authentication credentials are provided via HTTP headers
- Format: `Authorization: Bearer {token}` (standard Bearer token authentication)
- Token format and generation are implementation details handled by the backend

**Authentication Requirements:**
- `GET /puzzle`: Authentication optional
- `GET /puzzle/{id}`: Authentication optional

**Error Responses:**
- `401 Unauthorized`: Invalid authentication credentials (only returned if credentials were provided but are invalid)
- `403 Forbidden`: Valid credentials but insufficient permissions (if applicable in future phases)

## API Endpoints

### GET /puzzle

Retrieves the current day's puzzle data.

**Request:**
- Method: `GET`
- Path: `/puzzle`
- Headers:
  - `Authorization: Bearer {token}` (optional)

**Response:**
- Status: `200 OK` on success
- Body: Puzzle data object (see Shared Data Models)

**Error Responses:**
- `401 Unauthorized`: Invalid authentication credentials (if provided)
- `404 Not Found`: Current puzzle is not available
- `500 Internal Server Error`: Server error retrieving puzzle

### GET /puzzle/{id}

Retrieves a specific puzzle by identifier.

**Request:**
- Method: `GET`
- Path: `/puzzle/{id}`
- Path Parameters:
  - `id`: Puzzle identifier (string). For official puzzles, this is an ISO 8601 date (e.g., "2024-01-15"). For user-generated puzzles, this is a GUID, hash, or other unique identifier.
- Headers:
  - `Authorization: Bearer {token}` (optional)

**Response:**
- Status: `200 OK` on success
- Body: Puzzle data object (see Shared Data Models)

**Error Responses:**
- `401 Unauthorized`: Invalid authentication credentials (if provided)
- `400 Bad Request`: Invalid puzzle identifier format (e.g., malformed date or invalid identifier structure)
- `404 Not Found`: Puzzle with given identifier not found
- `500 Internal Server Error`: Server error retrieving puzzle

## Response Data Models

### Puzzle Data

Represents a puzzle response. All puzzle data is encoded in the `puzzleId`; the frontend decodes it to extract guesses and the final word.

```json
{
  "puzzleId": "string",
  "date": "string" // optional, only present for official puzzles
}
```

**Fields:**
- `puzzleId`: Unique identifier for the puzzle. This is a base62-encoded string containing all guesses and the final word (variable length, up to ~26 characters for 7 words). The puzzleId is self-contained and includes all data needed for client-side validation and display. The frontend decodes this to extract:
  - All guesses (up to 6 words, each 5 letters)
  - The final word (5 letters)
  - The frontend then calculates feedback patterns for each guess against the final word
- `date`: (Optional) ISO 8601 date string (e.g., "2024-01-15") representing the puzzle date. Only present for official puzzles; corresponds to the Wordle puzzle date. Not included for user-generated puzzles.

**Encoding/Decoding Requirements:**
- **Critical**: Both the backend and frontend must implement the same base62 encoding/decoding algorithm to ensure compatibility
- The backend encodes puzzle data (all guesses + final word) into the `puzzleId` format using base62 encoding
- The frontend decodes the `puzzleId` to extract the puzzle data using the same base62 decoding algorithm
- The encoding/decoding logic must be identical in both components - any mismatch will result in incorrect puzzle data being displayed
- Base62 character set: `0-9, a-z, A-Z` (62 characters total)
- Both components should use the same encoding format and byte-to-character mapping to ensure round-trip compatibility

## Data Flow

The API interaction is straightforward: the frontend requests puzzle data and receives a response containing the puzzleId (and optionally date for official puzzles).

1. Frontend requests puzzle: `GET /puzzle` or `GET /puzzle/{id}`
2. Backend encodes puzzle data (all guesses + final word) into puzzleId using base62 encoding
3. Backend returns puzzle data (puzzleId and optionally date for official puzzles)
4. Frontend decodes puzzleId using the same base62 decoding algorithm to extract all guesses and final word
5. Frontend calculates feedback patterns for each guess against the final word
6. Frontend displays puzzle data and initializes game state

**Important**: Steps 2 and 4 must use identical base62 encoding/decoding logic to ensure the frontend correctly extracts the puzzle data encoded by the backend.

All validation and game logic happens entirely client-side after receiving the puzzle data. There are no additional API calls needed during gameplay.

## Integration Testing Strategy

### API Contract Testing
- Test all endpoints with valid requests
- Test authentication requirements (valid tokens, missing tokens, invalid tokens)
- Test error responses for invalid requests
- Verify request/response formats match schemas
- Test edge cases in request data (empty strings, invalid formats, etc.)

### Data Flow Testing
- Test complete puzzle load flow
- Test historical puzzle retrieval
- Verify frontend handles all error responses appropriately
- **Encoding/Decoding Compatibility**: Verify that frontend correctly decodes puzzleId values encoded by backend (test round-trip encoding/decoding)
- Test that both components use the same base62 encoding/decoding algorithm

### End-to-End Scenarios
- **Complete Game Flow**: Load puzzle → Make deduction attempts → Client-side validation → Track progress
- **Error Recovery**: Handle network errors, invalid responses, missing puzzles gracefully
- **Progress Persistence**: Load puzzle → Make progress → Reload page → Restore progress from local storage → Continue with same puzzle
