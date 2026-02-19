# Realtime Chat

A full-stack real-time chat application with WebSocket messaging, JWT authentication, and room-based conversations.

## Tech Stack

- **Backend:** Go, Gorilla WebSocket, gorilla/mux
- **Frontend:** React, TypeScript, Tailwind CSS, Vite
- **Database:** PostgreSQL 16
- **Cache/PubSub:** Redis 7
- **Deployment:** Docker Compose, Nginx

## Features

- User registration and login with JWT tokens
- Real-time messaging via WebSocket
- Chat rooms (create, join, leave)
- Direct messages between users
- User presence tracking (online/offline via Redis)
- Message history with pagination
- Responsive UI with Tailwind CSS

## Quick Start

```bash
# Start everything with Docker
make up

# Frontend:  http://localhost:3000
# Backend:   http://localhost:8080
```

## Development

```bash
# Start Postgres + Redis only
make dev-deps

# Run backend (requires Go 1.22+)
make dev-backend

# Run frontend (requires Node 20+)
make dev-frontend
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login, get JWT |
| GET | `/api/auth/me` | Current user info |
| GET | `/api/rooms` | List rooms |
| POST | `/api/rooms` | Create room |
| POST | `/api/rooms/:id/join` | Join room |
| DELETE | `/api/rooms/:id/leave` | Leave room |
| GET | `/api/rooms/:id/messages` | Message history |
| POST | `/api/dm` | Start direct message |
| GET | `/api/dm` | List DM conversations |
| GET | `/ws` | WebSocket connection |

## Architecture

```
frontend/          React + TypeScript + Tailwind
backend/
├── cmd/server/    Entry point
├── internal/
│   ├── auth/      JWT auth, login/register handlers
│   ├── chat/      WebSocket hub, client, rooms
│   ├── database/  PostgreSQL connection + migrations
│   ├── handlers/  REST API handlers
│   ├── middleware/ CORS, request logging
│   ├── models/    Data structures
│   └── redis/     Presence tracking, pub/sub
```

## Testing

```bash
make test-backend
```
