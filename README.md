# DISPATCH — Structured Team Messaging

A high-performance, signal-over-noise team communication platform.

```
Every message has a type. Every stream has a purpose. No noise.
```

## Architecture

```
dispatch/
├── backend/            # FastAPI — Python 3.11+
│   ├── main.py         # Application entry point + WebSocket endpoint
│   ├── models.py       # SQLAlchemy ORM models
│   ├── schemas.py      # Pydantic v2 request/response schemas
│   ├── db.py           # Async SQLAlchemy engine
│   ├── config.py       # Settings via pydantic-settings
│   ├── utils.py        # JWT, password hashing, slug generation
│   ├── api/
│   │   ├── auth.py     # Register, login, /me
│   │   ├── streams.py  # Stream CRUD
│   │   ├── messages.py # Message CRUD + WebSocket broadcast
│   │   └── search.py   # Full-text search with filters
│   └── services/
│       ├── messaging.py    # WebSocket connection hub
│       └── notification.py # Priority routing by message type
└── frontend/
    └── index.html      # Zero-build-step React app (CDN imports)
```

## Quick Start

### 1. Backend

```bash
cd dispatch/backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

The server auto-creates the SQLite database and seeds demo data on first run.

### 2. Frontend

```bash
# Serve with any static file server
cd dispatch/frontend
python -m http.server 3000
# Then open http://localhost:3000
```

Or simply open `frontend/index.html` directly in a browser.

### Demo Credentials

| Username | Password   | Role  |
|----------|------------|-------|
| `demo`   | `demo1234` | Member |
| `alice`  | `password` | Owner  |
| `bob`    | `password` | Member |

---

## API Reference

### Auth
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Login → JWT |
| GET  | `/api/auth/me` | Current user |

### Streams
| Method | Path | Description |
|--------|------|-------------|
| GET    | `/api/workspaces/{slug}/streams` | List streams |
| POST   | `/api/workspaces/{slug}/streams` | Create stream |
| GET    | `/api/workspaces/{slug}/streams/{slug}` | Get stream |
| DELETE | `/api/workspaces/{slug}/streams/{slug}` | Delete stream |

### Messages
| Method | Path | Description |
|--------|------|-------------|
| GET    | `/api/workspaces/{slug}/streams/{slug}/messages` | List messages |
| POST   | `/api/workspaces/{slug}/streams/{slug}/messages` | Post message |
| PATCH  | `/api/workspaces/{slug}/streams/{slug}/messages/{id}` | Edit message |
| DELETE | `/api/workspaces/{slug}/streams/{slug}/messages/{id}` | Delete message |

### Search
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/workspaces/{slug}/search?q=&msg_type=&stream_id=&author_id=` | Search messages |

### WebSocket
```
ws://localhost:8000/ws/streams/{stream_id}?token={jwt}
```

**Events received:**
- `message.new` — a new message was posted
- `message.update` — a message was edited
- `message.delete` — a message was deleted
- `pong` — heartbeat response

**Client sends:**
- `ping` — heartbeat keepalive

---

## Message Types

| Type | Priority | Visual |
|------|----------|--------|
| `ALERT` | 5 (critical) | Red left border + red badge |
| `DECISION` | 4 | Amber left border + amber badge |
| `TASK` | 3 | Cyan left border + cyan badge |
| `UPDATE` | 2 | Slate badge |
| `DISCUSSION` | 1 | Grey badge |

---

## Production Notes

- Replace `SECRET_KEY` in `.env` before deploying
- Switch `DATABASE_URL` to PostgreSQL: `postgresql+asyncpg://user:pw@host/db`
- Set `DEBUG=false` in production
- Add Nginx/Caddy as reverse proxy for the FastAPI app
- Serve the frontend via a CDN or static file server

## Phase 2 (AI Features)

The architecture is ready for AI augmentation:
- **Daily summaries** — aggregate DECISION + TASK + ALERT messages per stream
- **Smart categorization** — suggest message type based on content
- **Unanswered questions** — detect DISCUSSION messages with no replies
- **Decision digest** — weekly export of all DECISION messages
