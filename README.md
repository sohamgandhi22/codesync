# CodeSync 🚀

CodeSync is a lightweight real-time collaborative code editor with live code execution. It uses an Express + Socket.IO backend, a static HTML/JS frontend, and Redis for transient room state. Code execution is performed via the Judge0 API.

This repository contains the server (`app.js`) and a simple frontend in the `client/` folder.

## Features

- Real-time collaborative editing with Socket.IO
- Room management (secret key protected rooms)
- Live code execution using the Judge0 API
- Uses Redis for storing room state (Upstash or any Redis)

## Contents

- `app.js` — Express server, Socket.IO handlers, Redis client, and `/execute-code` API proxy.
- `client/` — static frontend (HTML, JS, CSS).
- `.env` — environment variables (not committed).

## 🌟 Features

- 👥 Multi-user collaborative editing via WebSockets
- 🖥️ Live code execution in C++, Python, JavaScript using Judge0 API
- ⚙️ MERN-based full-stack architecture
- 🐳 Dockerized for consistent development & deployment
- 🔁 CI/CD pipeline using GitHub Actions
- 🚀 Unified app runs on port 3000 via `npm start`

## 🧱 Tech Stack

- Frontend: React.js
- Backend: Node.js, Express.js
- Real-time: WebSockets
- Code Execution: Judge0 API
- Database: MongoDB (optional)
- DevOps: Docker, GitHub Actions

