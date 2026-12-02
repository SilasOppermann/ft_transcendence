# ft_transcendence — Real-Time Multiplayer Pong Platform

My **graduation project at 42** (August–December 2025), built in a team of five.

A full-stack web app around a real-time Pong game. It has remote multiplayer, tournaments, an AI opponent, live chat, friends, profiles and two-factor authentication. Three TypeScript microservices run behind an Nginx reverse proxy, with centralised logging and monitoring.

**My role:** project manager and owner of the database & authentication backend. I planned and split the work, reviewed and merged the largest share of the team's pull requests, and ran the cleanup and hardening passes before submission.

---

## What I built

| Area | Details |
|---|---|
| **Database service** (`backend_database`) | Fastify 5 + TypeScript REST API for users, friends, matches, leaderboard, game invites and avatar uploads. Every route has a TypeBox schema and Swagger docs |
| **Authentication** | Short-lived JWT access tokens and refresh tokens in HttpOnly cookies. Refresh tokens are stored hashed, rotated inside a DB transaction and revoked on logout |
| **Two-factor auth** | TOTP with QR-code setup, built into the login flow |
| **Security hardening** | Rate limiting, bcrypt, XSS input sanitisation, generic login errors, and constant-time-checked service-to-service auth between the game and database services |
| **Data layer** | SQLite with versioned SQL migrations, foreign keys, cascading deletes and indexes |
| **Testing & reliability** | Vitest suites for every route group (about as many lines of tests as of source), a central error handler with request context, graceful shutdown |

## Project management & code quality

- Sprint planning and task ownership across five developers
- Pull-request workflow with mandatory review and CI checks (secret scanning, unit and integration tests, security analysis)
- Prettier and strict TypeScript across all services; ESLint on the database service
- Cleanup passes to remove dead code, unify the file structure and fix data-integrity issues before submission

## Team & stack

| Area | Tech | Owner |
|---|---|---|
| Database & auth service | Fastify, TypeScript, SQLite, JWT, speakeasy | Silas |
| Game engine, remote play, tournaments | Fastify, WebSockets | Ildi |
| Live chat, AI opponent | Fastify, WebSockets | Dimash |
| Frontend | TypeScript, HTML5 Canvas, Tailwind, i18next | Tim |
| DevOps, CI/CD, i18n | Docker, Nginx, ELK, Prometheus/Grafana, GitHub Actions | Daniel |

The full module list, database schema and individual contributions are in [42_README/README.md](42_README/README.md).

---

## Quick guide to running Transcendence

### 🚀 Running Modes

This project supports **three development modes**:

#### 1. **Production Mode (Docker Compose)** - All services together

**42 PCs (ports 8443/8080):**

```bash
make
```

**Privileged ports for VMs/Private Machines (ports 443/80):**

```bash
make ports=privileged up
```

This will automatically:

- Generate SSL certificates
- Build all containers
- Start all services (NGINX, frontend, backend_database, backend_gamelogic, live-chat)

**Access:**

- **42 PCs**: https://localhost:8443
- **Production**: https://localhost (port 443)

#### 2. **Dev Container Mode** - Single service in VS Code

1. Open a service folder in VS Code (e.g., `backend_database/` or `live-chat/`)
2. Click "Reopen in Container" when prompted
3. Run `npm run dev` inside the container

**Environment:** Automatically loads `.env.development` with localhost defaults

#### 3. **Local Dev Mode** - Single service on your machine

```bash
cd backend_database  # or live-chat, backend_gamelogic
npm install
npm run dev
```

**Environment:**

- Uses `.env.development` defaults (localhost URLs, local DB paths)
- Override with `.env.local` if needed (gitignored)

---

### 📊 ELK Stack - Log Management (Optional)

Want centralized log management with powerful search and visualization?

```bash
# Start application with ELK stack (any of these work)
make elk=true       # Full setup with ELK
make elk=true up    # Start with ELK
make elk-up         # Shortcut

# Configure Elasticsearch (first time only)
make elk-setup

# Access Kibana for log visualization
open http://localhost:5601
```

**Features:**
- Real-time log aggregation from all services
- Full-text search and filtering
- Pre-configured dashboards
- 90-day log retention
- Distributed tracing with request IDs

**💡 Pro Tip:** Add `elk=true` to any make command to include ELK stack:
- `make elk=true dev` - Development mode with ELK
- `make elk=true restart` - Restart with ELK

See the complete guide: **[elk/README.md](elk/README.md)**

---

### 📋 Environment Files

- **`.env`** - Created from `.env.example`, used by Docker Compose (production mode)
- **`.env.development`** - Tracked in git, defaults for local/devcontainer modes
- **`.env.local`** - Optional, gitignored, for personal overrides

### Other useful commands:

```bash
make help
```
