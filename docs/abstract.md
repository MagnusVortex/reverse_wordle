# Project Abstract

## Goal

Create a reverse Wordle game where players start with yesterday's solved Wordle puzzle and work backwards to deduce the sequence of guesses that led to the solution, eventually determining the starting word.

## Core Concept

Unlike traditional Wordle where players guess the solution, this game presents players with:
- The final word (the solution word from yesterday's Wordle)
- The feedback pattern (green/yellow/gray squares) for each guess in the original solution
- The challenge: determine what the original solution was (what original guesses 
were made and in what order)

Players must reason backwards from the final word and feedback to reconstruct the original solution.

## Basic Needs

- Game must be playable in a web browser
- Must use real Wordle final words (from actual Wordle history)
- Must accurately represent Wordle's feedback rules (green = correct position, yellow = wrong position, gray = not in word)
- An easy and intuive way to know which letters of the user's deduction attempts are in the correct spot/ correct guess/incorrect guess/not guessed. Must be easily distinguishable from the green/yellow squares of the original solution's feedback.
- Must track player progress and allow multiple attempts
- Ability to share results

## Basic Wants

- Clean, intuitive user interface
- Responsive website design for mobile and desktop
- Daily puzzle format (one puzzle per day)
- Ability for a user to deduce a friend's original solution (a later phase)

## Don't Needs

- User accounts/authentication (initially)
- Multiplayer features
- Leaderboards or scoring systems (initially)
- Offline play capability
- An app! (keep it web-browser only)

## Terminology

- **Final word**: The solution word from yesterday's Wordle puzzle (the word that was being guessed)
- **Original solution**: All the original guesses from yesterday's Wordle puzzle, including the starting word and the final word
- **Starting word**: The first guess in the original solution (the opening word used in yesterday's puzzle)
- **Deduction attempts**: The guesses made by the player trying to deduce what the original solution was

