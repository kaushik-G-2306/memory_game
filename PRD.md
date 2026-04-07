# Product Requirements Document (PRD)

## Project Overview

A responsive memory matching game built using HTML, CSS, and JavaScript.

Players flip cards to reveal symbols and must match all card pairs using as few moves as possible. The game supports multiple grid sizes, tracks time and moves, evaluates performance with a star rating, saves best scores locally, and includes a dark mode theme.

## Purpose

Provide a lightweight, accessible browser game that is easy to play and visually engaging. The game should work on desktop and mobile browsers without external dependencies.

## Goals

- Deliver a fun, quick-play memory game for casual players.
- Support both light and dark visual themes.
- Maintain accessible controls for keyboard and screen reader users.
- Persist performance data locally for replay value.

## Target Users

- Casual players seeking a simple browser game.
- Users who prefer lightweight, offline-friendly web experiences.
- Accessibility-conscious players using keyboard and assistive technology.
- Players who want to track and improve their matching performance.

## Key Features

### Core Gameplay

- `4x4` grid mode with 8 matching pairs.
- `6x6` grid mode with 18 matching pairs.
- Flip cards by clicking or pressing `Enter` / `Space`.
- Cards stay revealed when matched.
- Non-matching cards flip back automatically after a short delay.

### Game Metrics

- Move counter increments each time the player reveals a second card.
- Timer starts on the first card flip and updates every second.
- Performance rating uses a 3-star system based on move efficiency.
- Win modal displays summary stats when all pairs are matched.

### Persistence & Leaderboard

- Best scores are saved to localStorage.
- Top 5 scores are displayed in the best scores section.
- Score entries include grid size, moves, time, and rating.

### UI / UX

- Responsive layout using CSS Grid.
- 3D card flip animations.
- Dark mode toggle with preference persistence.
- Clear visual contrast in both light and dark themes.
- Accessible keyboard navigation and focus styling.

## Functional Requirements

### Gameplay Flow

- When the page loads, the game initializes in `4x4` mode by default.
- The player may toggle between `4x4` and `6x6` modes before or during gameplay.
- Flipped cards are tracked and compared for matching symbols.
- If the two selected cards match, they remain flipped and receive a matched state.
- If the cards do not match, they flip back after 1 second.
- The game ends when all pairs are matched and displays the completion modal.

### Theme & Display

- The UI must support a light theme and a dark theme.
- Dark mode preference persists across page reloads.
- Panels, cards, modal overlays, and text colors should adapt to the selected theme.

### Local Storage

- Persist best scores in browser localStorage.
- Persist dark mode preference in localStorage.
- Load persisted data when the page loads.

## Non-functional Requirements

- No external dependencies or libraries.
- Must work in modern browsers (Chrome, Firefox, Edge, Safari).
- Responsive design for desktop and mobile screen sizes.
- Provide descriptive ARIA roles and keyboard support.
- Maintain a clean, accessible visual design.

## Accessibility Requirements

- All cards should be focusable and operable via keyboard.
- Use `role="grid"` and `role="gridcell"` for the card layout.
- Use `aria-live="polite"` for dynamic stats updates.
- Use `aria-label` and `aria-pressed` states on cards.
- Ensure sufficient contrast for text and interactive elements in both themes.

## Success Metrics

- Users can start a game and complete it without errors.
- Dark mode toggles correctly and persists across reloads.
- Best scores list updates and persists locally.
- The interface remains usable on mobile and desktop.
- Keyboard controls function reliably.

## Future Enhancements

- Add sound effects for flips and matches.
- Add a restart button without opening the win modal.
- Add theme auto-detection based on system preference.
- Add difficulty levels beyond grid size.
- Add animations or visual themes for matched cards.
- Add a shareable score or timed challenge mode.

## Notes

- This project is ideal for learning frontend fundamentals and building a polished interactive game with no external framework.
- The current implementation is self-contained and easy to extend.
