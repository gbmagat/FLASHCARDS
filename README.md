# Course Companion

[![CI](https://github.com/gbmagat/FLASHCARDS/actions/workflows/ci.yml/badge.svg)](https://github.com/gbmagat/FLASHCARDS/actions/workflows/ci.yml)

A React study app: read four short lessons on React basics, then test yourself with flashcards you can add, flip, and keep in your browser.

**Live demo:** [gbmagat.github.io/FLASHCARDS](https://gbmagat.github.io/FLASHCARDS/)

![Course Companion in a desktop browser: the lesson reader on the left, the flashcard deck below the lesson, with one card flipped to show its answer](docs/screenshots/desktop.png)

## Features

- **Lesson reader.** Four short lessons (React, the virtual DOM, components and props, state and hooks), picked from a topic navigation.
- **Flashcard deck.** Add a card with a question and an answer, flip it with a 3D animation to check your recall, and delete it when you are done. If a field is missing, the form says which one instead of ignoring the card.
- **Saved in your browser.** The deck is kept in `localStorage`, so it survives a reload. Nothing is sent to a server.
- **Sample cards.** An empty deck offers four sample cards drawn from the lessons, so a first visit can go straight to flipping.
- **Accessible.** Each card has a single Flip and Delete button that works from the keyboard. Focus moves to a sensible place after adding or deleting, and changes are announced to screen readers. Focus rings and text meet WCAG AA contrast, and the flip respects reduced-motion settings.
- **Responsive.** Laid out for phones from 320px wide up to desktops, without sideways scrolling.

<img alt="The flashcard deck on a phone, with the first card flipped to its answer" src="docs/screenshots/phone.png" width="300">

## Tech stack

React 19, Vite 8, CSS Modules, Vitest 5 with Testing Library, GitHub Actions, and GitHub Pages.

## Run it locally

You need Node.js 22.12 or later, or 24 or later.

```bash
npm install
npm run dev     # starts the app at http://localhost:5173
npm test        # runs the test suite
npm run build   # builds the site into dist/
```

## Project structure

```text
src/
├── main.jsx              # Mounts the app
├── App.jsx               # Page layout and the lesson reader
├── topics.js             # Lesson content
├── Flashcards.jsx        # Deck state: add, flip, delete, save, and focus
├── FlashcardCard.jsx     # One card: its two faces and its controls
├── deckStorage.js        # Loads and saves the deck in localStorage
├── sampleCards.js        # Starter cards for an empty deck
└── *.module.css          # Component styles (CSS Modules)
test/                     # Vitest and Testing Library tests
.github/workflows/ci.yml  # Tests, build, and deployment to GitHub Pages
```

## Testing and CI

The suite has 34 tests, written with Vitest and Testing Library and run in jsdom. They cover the lesson navigation and adding, flipping, and deleting cards. They also cover keyboard focus, screen reader announcements, form validation, and saving the deck, including corrupt or unavailable storage.

GitHub Actions runs the tests and a production build on every push and pull request, and a failing test shows up as an annotation on the commit. Every push to `main` is then deployed to GitHub Pages.

## Background

Course Companion started as a course activity on styling React apps. It has since gained accessible flashcards, a deck saved in the browser, sample cards, form validation, a test suite, and automated testing and deployment.
