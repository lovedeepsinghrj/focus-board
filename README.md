# Focus Board

A responsive, accessible task manager built with vanilla HTML, CSS
and JavaScript.

## Features

- Add, complete, reopen and delete tasks
- Filter by All, Active or Completed
- Automatic localStorage persistence
- Completion percentage and progress bar
- Keyboard navigation and screen reader announcements
- Responsive layout and reduced-motion support
- No dependencies, external assets or network requests

## Getting started

1. Save the application as index.html.
2. Open index.html directly in a modern browser.
3. Start adding tasks.

No installation, build process or server is required.

## Usage

- Enter a task and press Enter or select Add task.
- Select a checkbox to complete or reopen a task.
- Select Delete to remove a task permanently.
- Use the filter buttons to change the visible tasks.

## Storage

Tasks are stored under the key `focus-board.tasks.v1` in localStorage.

Storage is specific to the browser and its storage context.
Direct-file storage behavior can vary between browsers.

If storage is unavailable, the application displays a warning
and continues working in memory for the current session.

## Accessibility

The application uses native controls, accessible labels, visible
focus indicators, keyboard navigation and live status announcements.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Web Storage API