# Frontend Specification

## Overview

The Frontend is a browser-based application that provides the complete game interface for Reverse Wordle. It handles all user interaction, display, progress tracking, and sharing functionality.

## Functional Requirements

### Core Game Functionality
- Display the final word from yesterday's Wordle puzzle
- Display the original feedback patterns (green/yellow/gray squares) for each guess in the original solution
- Provide interface for players to enter deduction attempts (guesses for what the original solution was)
- Validate deduction attempts client-side before submission
- Display visual feedback for deduction attempts that is easily distinguishable from original feedback
- Track player progress through the puzzle
- Allow multiple attempts at deducing the original solution
- Generate and handle sharing of results

### Visual Requirements
- Must clearly distinguish between:
  - Original solution feedback (green/yellow/gray squares)
  - Player deduction attempt status (correct position/letter/incorrect/not attempted)
- Visual distinction must be intuitive and easy to understand
- Support for dark mode
- Responsive design for mobile and desktop

### Progress Tracking
- Track player's deduction attempts
- Track which guesses in the original solution have been correctly deduced
- Persist progress locally (client-side only, not persisted to database)
- Restore progress when player returns to the puzzle

### Settings
- Dark mode toggle
- "Show letter used in other guess" toggle

### Sharing
- Generate shareable results showing player performance
- Use rainbow color scheme to indicate number of deduction attempts per letter:
  - Purple/blue = few attempts
  - Red/orange = many attempts
- Format similar to Wordle's sharing mechanism (colored boxes)

## Non-Functional Requirements

### Performance
- Fast, responsive user interface
- Immediate feedback on deduction attempts (client-side validation)
- Efficient local storage usage for progress tracking

### Usability
- Clean, intuitive user interface
- Easy to understand visual distinctions
- Accessible design patterns

### Browser Compatibility
- Must work in modern web browsers
- No offline play capability required

## Component-Specific Priorities

*Priorities will be added here as design decisions are made.*

## Scoping Restrictions

- No user accounts/authentication (initially)
- No multiplayer features
- No leaderboards or scoring systems (initially)
- Web-browser only (no mobile app)
- Progress tracking is client-side only (localStorage or similar), not persisted to database

## Technology Choices and Rationale

*Technology choices will be documented here when decisions are made.*

## Component Architecture

The Frontend is composed of the following sub-components:

### Puzzle & Feedback Display
Combined component responsible for:
- Displaying the final word
- Displaying original feedback patterns (green/yellow/gray squares) from yesterday's Wordle solution
- Showing visual distinction for player's deduction attempt feedback
- Must clearly differentiate between original solution feedback and player deduction attempt status

### Deduction Input
Interface component responsible for:
- Accepting player input for deduction attempts
- Validating input format (5-letter words)
- Validating deduction attempts client-side using Game Logic Engine
- Providing input feedback and error handling

### Progress Tracker
Component responsible for:
- Displaying player's progress through the puzzle
- Tracking attempts and current state
- Handling local persistence of progress data (client-side only)
- Restoring progress on page load

### Settings
Component responsible for:
- Managing user preferences
- Dark mode toggle
- "Show letter used in other guess" toggle
- Persisting settings preferences locally
- Applying settings across all frontend components

### Share Component
Component responsible for:
- Generating shareable results showing player performance
- Creating rainbow color scheme visualization (purple/blue = few attempts, red/orange = many attempts)
- Formatting share output (colored boxes similar to Wordle)
- Handling share functionality (copy to clipboard, etc.)

### Game Logic Engine
Core validation logic component responsible for:
- Validating that deduction attempts match the feedback patterns (green/yellow/gray squares are already determined by the original solution and cannot be modified)
- Verifying that player's deduction attempts are consistent with the known feedback patterns
- Note: Does not calculate green/yellow/gray feedback - that is determined by the original solution setup and assumed to be correct
- All validation happens client-side; no server-side validation is performed

## Sub-Component Interactions

### Data Flow
- **Puzzle & Feedback Display** receives puzzle data from Backend API and displays it
- **Deduction Input** sends attempts to **Game Logic Engine** for validation
- **Game Logic Engine** validates attempts and returns validation results
- **Deduction Input** sends validated attempts to **Puzzle & Feedback Display** for visual feedback
- **Deduction Input** sends attempts to **Progress Tracker** for progress updates
- **Progress Tracker** monitors state changes from **Deduction Input** and **Puzzle & Feedback Display**
- **Progress Tracker** handles local persistence of progress data
- **Settings** provides preferences that affect display across all components
- **Share Component** aggregates data from **Progress Tracker** and **Puzzle & Feedback Display** to generate shareable output

### State Management
- Puzzle state flows from display components to input handlers
- Progress state is tracked and persisted locally
- Settings state affects display across components
- Share functionality aggregates game state from multiple sources

*See `docs/interactions/frontend-backend.md` for API contracts with Backend API.*

## Usage

*Usage patterns, invocations, and helper scripts will be documented here as the component is developed.*

## Testing Strategy and Conventions

### Unit Testing
- Test individual sub-components in isolation
- Test validation logic independently
- Test local persistence functionality

### Integration Testing
- Test sub-component interactions and data flow
- Test settings application across components
- Test progress tracking and persistence
- Test share component output generation

### Visual Testing
- Visual regression testing for feedback display
- Verify visual distinction between original feedback and deduction feedback
- Test responsive design across screen sizes
- Test dark mode display

### User Experience Testing
- Test intuitive visual distinctions
- Test progress restoration on page reload
- Test sharing functionality end-to-end

### Test Conventions
*Test conventions will be documented here when testing framework is chosen.*

## Code Conventions

*Code conventions (naming, file structure, style) will be documented here when technology choices are made.*

