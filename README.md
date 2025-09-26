# AI-Powered Educational Companion (Frontend)

A React + Vite + TailwindCSS frontend skeleton for an AI-assisted learning platform with Student and Teacher dashboards.

## Tech Stack
- React 18 + Vite
- TailwindCSS
- React Router
- Recharts (charts)
- Axios (API layer)
- Lucide React (icons)

## Features Implemented
- Authentication UI (Login/Signup) with role-based routing and protected routes.
- Student Dashboard with:
  - Chatbox (text input, voice input via Web APIs, TTS for AI messages)
  - Lessons & Quizzes sections
  - Progress charts (Line + Radar via Recharts)
  - Accessibility toggles (Dark mode, High contrast, Dyslexia-friendly font)
- Teacher Dashboard with:
  - Students list
  - Subject progress bars
  - Emotional confidence trend graph
- Offline-first storage helpers via `localStorage` wrappers.
- API service layer with axios for placeholders:
  - `/api/auth`
  - `/api/lessons`
  - `/api/quiz`
  - `/api/progress`
  - `/api/emotion`

## Getting Started

1. Prerequisites
   - Node.js 16+ and npm

2. Install dependencies
   On Windows PowerShell, if execution policy blocks npm, you can either use `npm.cmd` or adjust policy. Example:
   - Option A (temporary):
     - Run PowerShell as Administrator and execute:
       `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`
   - Option B: Use `npm.cmd` explicitly:
       `npm.cmd install`

3. Copy env example (optional)
   - Create `.env` from `.env.example` and set the API URL if you have a backend:
     `cp .env.example .env` (or create manually on Windows)

4. Run the dev server
   - `npm run dev`
   - Vite will start on http://localhost:3000

## Environment Variables
- `VITE_API_URL` — base URL for API requests (defaults to `http://localhost:5000/api` if not set)

## Project Structure
```
src/
  components/
    ChatBox.jsx
    Header.jsx
    LessonsSection.jsx
    ProgressChart.jsx
    ProtectedRoute.jsx
    QuizzesSection.jsx
  contexts/
    AccessibilityContext.jsx
    AuthContext.jsx
  pages/
    LoginPage.jsx
    StudentDashboard.jsx
    TeacherDashboard.jsx
  services/
    api.js
  utils/
    storage.js
  App.jsx
  index.css
  main.jsx
```

## Notes
- TailwindCSS is configured in `tailwind.config.js` and `postcss.config.js`. The CSS entry is `src/index.css`.
- Charts use mock data via the API layer until a real backend is connected.
- The voice recording and TTS use Web APIs; they require a secure context (https) in some browsers.

## Next Steps
- Wire real API endpoints in `src/services/api.js`.
- Add form validation and error handling.
- Persist chat history and lesson/quiz progress across sessions using the storage utility.
- Enhance Teacher analytics (filters, date ranges, exports).
