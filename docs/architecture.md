# Architecture Design

## Overview

This document describes the high-level architecture of the Reverse Wordle application. It breaks down the system into major components and describes how they interact.

## Components

### Frontend
A browser-based application that provides the game interface. Responsibilities include:
- Displays the final word and original feedback patterns (green/yellow/gray squares) from yesterday's Wordle solution
- Provides interface for players to enter deduction attempts
- Shows visual distinction between original feedback and player deduction attempt feedback
- Tracks player progress with local persistence (client-side only, not persisted to database)
- Manages user settings (dark mode, show letter used in other guess toggle)
- Handles sharing functionality (generates shareable results with rainbow color scheme indicating attempt counts)

*See `docs/frontend/frontend-spec.md` for detailed sub-component breakdown and specifications.*

### Backend API
A simple server that handles puzzle data serving:
- Serves daily puzzle data (final word + feedback patterns encoded in puzzleId)
- Provides puzzle history/access
- All validation logic is handled client-side by the frontend

### Database
Data persistence layer (later phase):
- Stores Wordle puzzle history
- May store player progress/sessions (if needed in future phases)
- Word lists for validation

### Wordle Fetcher
A component that retrieves yesterday's Wordle puzzle data (web crawler/API integration) and determines the original solution sequence. Responsibilities include:
- Fetching yesterday's Wordle puzzle (final word + feedback patterns)
- Determining the original solution sequence (starting word + intermediate guesses + final word)
- Ensuring the starting word is from a common set (e.g., top 100 common starting words)
- Ensuring there are approximately 4 reasonable guesses before the final word is found
- This is one of the last components to be built, after the database phase

### Game Logic Engine
Core validation logic implemented in the frontend:
- Validates that deduction attempts match the feedback patterns (green/yellow/gray squares are already determined by the original solution and cannot be modified)
- Verifies that player's deduction attempts are consistent with the known feedback patterns
- Note: Does not calculate green/yellow/gray feedback - that is determined by the original solution setup and assumed to be correct
- All validation happens client-side; no server-side validation is performed

## Component Interactions

### Frontend ↔ Backend API
- Frontend requests daily puzzle data (puzzleId containing encoded puzzle information)
- Backend returns puzzle data (puzzleId and optionally date)
- Frontend decodes puzzleId and performs all validation client-side
- No API calls are made during gameplay; all validation happens client-side

*See `docs/interactions/frontend-backend.md` for detailed API contracts.*

### Backend API ↔ Database
- Backend queries puzzle history from database
- Backend may store/retrieve player session data (future phase)

*See `docs/interactions/backend-database.md` for detailed data models and queries.*

### Wordle Fetcher → Database
- Fetcher retrieves yesterday's Wordle puzzle and stores it in the database
- Runs on a schedule (daily) to populate puzzle data

*See `docs/interactions/fetcher-database.md` for detailed interaction patterns.*

### Frontend Internal Structure
The frontend sub-components interact to provide the complete game experience: puzzle state flows from display components to input handlers, progress is tracked and persisted locally, settings affect display across components, and share functionality aggregates game state.

*See `docs/frontend/frontend-spec.md` for detailed sub-component interactions and data flow.*

## Testing Strategy

### Client-Side Validation Testing
- Test Game Logic Engine validation rules independently
- Verify that deduction attempts are correctly validated against feedback patterns
- Test edge cases (duplicate letters, multiple yellows, etc.)

### Frontend Integration Testing
- Test sub-component interactions and data flow
- Verify visual distinction between original feedback and deduction feedback
- Test settings persistence and application across components
- Test share component output generation

*See `docs/frontend/frontend-spec.md` for detailed frontend testing strategy.*

### Backend API Testing
- Test puzzle data serving
- Verify puzzleId encoding/decoding
- Test error handling for invalid requests

### End-to-End Testing Opportunities
- **Full Game Flow**: Load puzzle → Make deduction attempts → Client-side validation → Track progress → Generate share
- **Validation Chain**: Client-side validation → Feedback display
- **Data Flow**: Wordle Fetcher → Database → Backend API → Frontend Display

### High-Value Testing Areas
- **Game Logic Engine**: Core validation logic is critical - must be thoroughly tested client-side
- **Frontend Visual Feedback**: Visual distinction between original and deduction feedback is a core requirement - needs visual regression testing
- **Client-Side Validation**: All validation logic must be thoroughly tested to ensure correctness
- **Frontend Local Persistence**: Progress tracking must work reliably across browser sessions

