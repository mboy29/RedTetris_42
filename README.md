<div align="center">

# Red Tetris

**A real-time multiplayer Tetris in the browser: join a room, play side by side, and bury your opponents under penalty lines.**

</div>

---

## Overview

Several players join the same room and play Tetris at the same time. Each player sees the opponents' boards update live, and clearing several lines at once sends penalty lines to everyone else. The last player standing wins.

The frontend is a **React** single-page application. The backend is a **Node.js / Express** server that exposes a REST API for accounts, rooms and scores, and a **Socket.IO** server that keeps every game in sync. Everything runs in **Docker** with a single command.

| Feature | Details |
|---|---|
| **Multiplayer** | Rooms with a host, live view of every opponent's board, penalty lines on multi-line clears |
| **Gameplay** | Gravity, movement, rotation, collision detection, line clearing, game-over detection |
| **Accounts** | Registration and login, passwords hashed with bcrypt, server-side sessions shared by Express and Socket.IO |
| **Scores** | Points per cleared line with bonuses for doubles, triples and Tetrises; leaderboard and podium |
| **Bonus** | Sprint mode (speed increases with the level) and training mode (no impact on rankings) |
| **Tests** | Jest unit tests and Supertest integration tests, with a coverage threshold enforced on every run |

<!-- A short GIF of a multiplayer game here is the first thing a visitor will look at: -->
<!-- <div align="center"><img src="docs/demo.gif" alt="Red Tetris gameplay" width="720"></div> -->

---

## Setup

You need **Docker**, **Docker Compose** and **make**.

```sh
git clone https://github.com/mboy29/RedTetris_42.git
cd RedTetris_42
cp .env.example .env    # then set SESSION_SECRET to a long random string
make start              # build and start the containers
```

The game is available at **http://localhost:3000** and the API at **http://localhost:8080**.

---

## Usage

| Command | Description |
|---|---|
| `make start` | Build and start the containers |
| `make logs` | Follow the containers' logs |
| `make stop` | Stop the containers |
| `make test` | Run the test suite with a coverage report |
| `make db` | Open a SQLite shell on the database |
| `make fclean` | Remove containers, volumes, images and local data |
| `make help` | List every command |

Create an account, start a room and share its name. To try multiplayer alone, open a second browser (or a private window), log in with another account and join the same room.

---

## Tech stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 17, React Router, React Context, Axios, Socket.IO client, Bootstrap |
| **Backend** | Node.js, Express, Socket.IO, express-session, bcrypt |
| **Database** | SQLite |
| **Tests** | Jest, Supertest, Sinon |
| **Infrastructure** | Docker, Docker Compose, Makefile |

---

## How it works

```mermaid
flowchart LR
    A[React SPA<br/>port 3000] -->|REST: auth, rooms, scores| B[Express API<br/>port 8080]
    A <-->|WebSocket: game events| C[Socket.IO server]
    B --> D[(SQLite)]
    C --> D
    C -->|broadcast new state| E[Other players<br/>in the room]
```

1. **Accounts and rooms**: the client registers, logs in and creates or joins a room through the REST API (`/auth`, `/session`, `/game`, `/player`). The session cookie is shared with Socket.IO, so every socket is tied to an authenticated player.
2. **Game sync**: once in a room, the client talks to the server through Socket.IO events: `joinGame`, `startGame`, `updatedGame` (board state), `scoreGame`, `lostGame`, `rematchGame`, `leaveGame`.
3. **Server as source of truth**: the server keeps the state of each room, validates every event and broadcasts the result to the other players, so every board shows the same game.
4. **Penalties and end of game**: clearing several lines sends penalty lines to the opponents; when a player tops out, the server marks them as lost, and the last player standing wins and is recorded in the rankings.

---

## Unit tests

```sh
make test
```

| Category | What is tested |
|---|---|
| **Models** | Game, Player and Piece logic |
| **Services** | Game service and Socket.IO handlers |
| **Database** | Database initialisation and SQL queries |
| **Routes** | REST endpoints, tested end to end with Supertest |
| **Config** | Environment and application configuration |

Jest fails the run if coverage drops below **70 %** of statements, functions and lines, or **50 %** of branches. An HTML coverage report is generated in `app/backend/__tests__/report`.

---

## Project structure

```
RedTetris_42/
├── Makefile
├── docker-compose.yml
├── .env.example
└── app/
    ├── backend/
    │   ├── src/
    │   │   ├── routes/        # REST endpoints: auth, session, game, player
    │   │   ├── services/      # game logic and Socket.IO handlers
    │   │   ├── models/        # Game, Player, Piece
    │   │   └── database/      # SQLite setup and queries
    │   └── __tests__/         # Jest + Supertest suite
    └── frontend/
        └── src/
            ├── components/    # auth, game, global and base components
            ├── contexts/      # session state (React Context)
            └── hooks/         # route guards and shared hooks
```

---

<div align="center">

Made by **Melody BOY** · 42 Nice · [GitHub](https://github.com/mboy29)

</div>
