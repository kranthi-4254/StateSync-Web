# StateSync Web

A cross-device working-state recovery demo built with React, Express, MongoDB, Socket.IO and IndexedDB.

## Features
- Register/login with JWT authentication
- Save a dashboard workspace including title, notes, workflow stage, selected widget, scroll position and temporary calculation
- Local IndexedDB persistence for offline work
- Automatic retry/sync when the browser comes online
- Server-side snapshots and restore across devices
- Basic conflict handling using revision numbers: the server rejects stale updates and returns the latest state
- Live update notification through Socket.IO

## Requirements
- Node.js 18+
- MongoDB running locally or a MongoDB Atlas connection string

## 1. Start the backend
```bash
cd backend
cp .env.example .env
# Edit .env and set MONGO_URI and a long JWT_SECRET
npm install
npm run dev
```
Backend runs at http://localhost:5000.

## 2. Start the frontend
Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open the Vite URL (normally http://localhost:5173).

## Cross-device demo
1. Register an account in one browser/device.
2. Edit the workspace. Changes are saved locally and synchronized to the server while online.
3. Sign in with the same account on another browser/device.
4. The latest saved workspace loads from MongoDB.
5. Disconnect the first device from the internet, make edits, then reconnect. The app retries syncing.
6. If two devices edit the same revision, the later stale update is rejected; refresh/reload to use the server's latest version before editing again.

## Notes / limitations
This is a functional educational prototype, not a production-grade session recorder. Browsers intentionally restrict capture of arbitrary tabs, passwords, permissions, and actions in other websites. This app restores the state of its own workspace only. For production, add HTTPS, rate limiting, email verification, refresh-token rotation, audit logs, stronger merge UX, automated tests and encrypted sensitive data handling.

Never commit `.env` or real credentials. `.gitignore` excludes it.
