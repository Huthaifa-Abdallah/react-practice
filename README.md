# Learnify · React Practice

A learning dashboard built to practice React components and state. It displays a collection of courses and lets you search and track completion during a session.

## Features

- Search courses by title or category.
- Toggle a course's completion state.
- View total, completed, and in-progress counts.
- Display an empty state when a search has no results.

Course data and completion state live in React state, so changes reset when the page reloads.

## Stack

React · JavaScript · Vite · CSS · ESLint

## Run locally

Install a Node.js version supported by the Vite version in `package.json`, then run:

```sh
git clone https://github.com/Huthaifa-Abdallah/react-practice.git
cd react-practice
npm ci
npm run dev
```

Open the local URL printed by Vite.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

`src/App.jsx` holds the course data and state, and `src/assets/CourseCard.jsx` renders individual course cards.
