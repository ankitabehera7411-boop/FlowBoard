# Flowboard — Work, in Motion

A personal Kanban task manager built with React, TypeScript, Vite, CSS and localStorage.

## Run it
Needs Node.js 20.19+ or 22.12+.

    npm install
    npm run dev      # open the URL it prints
    npm test         # unit tests
    npm run build    # type check and production build

## Features
- Create, edit and delete tasks (title, description, priority, category, due date)
- Move tasks between To Do, In Progress and Completed
- Search and priority filter
- Progress summary and overdue highlighting
- Light and dark themes
- Three columns on desktop, tabs on mobile
- Tasks and theme saved in the browser

## Structure
    src/types.ts            Task data model
    src/tasks.ts            Filtering, moving, progress (pure functions)
    src/useLocalStorage.ts  Persistent state hook
    src/App.tsx             State and layout
    src/components/         TaskCard, TaskModal
    tests/                  Unit tests for tasks.ts

## Design decisions
- Filtered lists and progress are derived from `tasks`, so they cannot drift out of sync.
- State updates create new arrays, so React can detect the change.
- Board logic is kept out of components so it can be tested without a browser.

## Limitations
No accounts, backend, sync, collaboration or drag-and-drop. Data stays in one browser.
Saved data is parsed but not validated against the Task type.
