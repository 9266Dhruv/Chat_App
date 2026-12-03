<div align="center">

<h1>💬 NexusChat</h1>

<p align="center">
  <strong>Real-Time Messaging Platform</strong><br>
  Event-Driven · Persistent · JWT-Secured · Optimistic UI
</p>

<p align="center">
  <a href="https://www.java.com"><img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21"></a>
  <a href="https://spring.io/projects/spring-boot"><img src="https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?style=flat-square&logo=spring-boot&logoColor=white" alt="Spring Boot"></a>
  <a href="https://react.dev"><img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19"></a>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://stomp.github.io"><img src="https://img.shields.io/badge/WebSocket-STOMP-475569?style=flat-square" alt="WebSocket STOMP"></a>
  <a href="https://www.h2database.com"><img src="https://img.shields.io/badge/Database-H2%20%2F%20PostgreSQL%2016-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="H2 / PostgreSQL"></a>
  <a href="https://www.docker.com"><img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"></a>
</p>

<p align="center">
  <a href="#quick-start"><strong>Quick Start</strong></a> ·
  <a href="#features"><strong>Features</strong></a> ·
  <a href="#architecture"><strong>Architecture</strong></a> ·
  <a href="#api--websocket-endpoints"><strong>API &amp; STOMP</strong></a> ·
  <a href="#project-structure"><strong>Structure</strong></a>
</p>

</div>

---

## What is NexusChat?

**NexusChat** is a full-stack real-time messaging platform built on a layered **Java 21 / Spring Boot** backend and a **React 19 / TypeScript** frontend. It pairs conventional REST endpoints for persistent operations with **STOMP over WebSocket (SockJS)** for sub-second event delivery — supporting direct and group chats, reply threading, emoji reactions, live typing indicators, file attachments, and a `Ctrl+K` / `Cmd+K` command palette.

> **Design Philosophy:** *Instant feedback over waiting. Optimistic client updates reconcile cleanly with persistent, idempotent backend storage.*

### Why Hybrid REST + STOMP?

Instead of relying purely on polling or duplicating persistence logic inside raw WebSocket frames, NexusChat uses **REST for durable state mutations** and **STOMP topics for real-time fan-out**:

- **Idempotent Delivery** — Every message carries a client-generated `clientMessageId` UUID to prevent duplicates on retries.
- **Persistent History** — Conversations, messages, replies, and reactions live in a relational database (H2 locally, PostgreSQL 16 ready).
- **Live Sync** — New messages, deletions, reaction toggles, and typing events broadcast immediately to `/topic/conv/{id}`.
- **Zero-Config Demo** — Ships with embedded H2 storage (`AUTO_SERVER=TRUE`) and `DataSeeder` demo accounts out of the box.

---

## Features

<table>
<tr>
<td width="50%">

### Real-Time Messaging
- **Direct &amp; Group Chats** — Create 1-on-1 conversations or multi-member groups (`CreateGroupModal`)
- **STOMP Broadcasts** — Live message delivery over SockJS with exponential-backoff reconnects
- **Optimistic UI** — Messages appear instantly on send and reconcile on server response
- **Live Typing Indicators** — Per-conversation typing status pushed via `/app/chat.typing`

</td>
<td width="50%">

### Rich Interactions
- **Reply Threading** — Quote and reference specific messages in a conversation
- **Emoji Reactions** — Hover reaction picker (`👍 ❤️ 😂 😮 🔥`) with live reaction badges &amp; counts
- **File Attachments** — Multipart uploads up to `10MB` with inline image previews &amp; downloads
- **Message Deletion** — Owners can delete their own messages with live removal broadcast

</td>
</tr>
<tr>
<td width="50%">

### Navigation &amp; UX
- **Command Palette** — Spotlight conversation switcher via `Ctrl+K` / `Cmd+K` (`useCommandPalette`)
- **Global User Search** — Search registered users by username, display name, or email
- **Dark Nexus Theme** — Bespoke dark interface (`#050505` / `#08090b`) with responsive chat layout
- **Sound &amp; Shortcuts** — Subtle Web Audio API tones (`useSound`) and keyboard shortcuts modal

</td>
<td width="50%">

### Security &amp; Reliability
- **JWT Authentication** — Stateless Spring Security + JJWT (`15 min` tokens) with BCrypt password hashing
- **Auto-Logout Guard** — Axios response interceptor handles `401` / `403` to clear stale sessions
- **Validation &amp; Errors** — Centralized `GlobalExceptionHandler` returning structured JSON messages
- **Auto-Seeded Data** — `DataSeeder` populates 4 demo accounts and sample conversations on first boot

</td>
</tr>
</table>

---

## Quick Start

### Option 1: One-Click Launcher (Windows)

```bat
:: Starts Spring Boot backend (:8080) and Vite frontend (:5173)
START.bat

:: Stops both servers cleanly
STOP.bat
```

### Option 2: Manual Terminal Setup

```bash
# 1. Clone the repository
git clone https://github.com/9266Dhruv/Chat_App.git
cd Chat_App

# 2. Start the Spring Boot backend (uses embedded H2 file DB by default)
cd backend
mvn spring-boot:run

# 3. In a new terminal, start the React frontend
cd frontend
npm install
npm run dev
```

| Service | URL | Description |
|---------|-----|-------------|
| Frontend | http://localhost:5173 | React 19 + Vite dev server (proxies `/api`, `/ws`, `/uploads`) |
| Backend API | http://localhost:8080 | Spring Boot REST API |
| WebSocket | http://localhost:8080/ws | STOMP over SockJS endpoint |
| H2 Console | http://localhost:8080/h2-console | Embedded database UI (`JDBC URL: jdbc:h2:file:./chatdb;AUTO_SERVER=TRUE`, user `sa`, blank password) |
| PostgreSQL | `localhost:5432/chatdb` | Optional container via `docker-compose up -d` (`chatapp` / `chatapp`) |

### Demo Credentials

On an empty database, [`DataSeeder`](backend/src/main/java/com/chatapp/config/DataSeeder.java) automatically seeds 4 accounts (all sharing password `password123`):

| Display Name | Username | Email | Password |
|--------------|----------|-------|----------|
| Alice Johnson | `alice` | `alice@demo.com` | `password123` |
| Bob Smith | `bob` | `bob@demo.com` | `password123` |
| Charlie Chen | `charlie` | `charlie@demo.com` | `password123` |
| Diana Ross | `diana` | `diana@demo.com` | `password123` |

> **Tip:** Open two browser sessions (e.g., regular + incognito), sign in as `alice@demo.com` and `bob@demo.com`, and watch real-time messages, reactions, and typing indicators sync live.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                   │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                       React 19 + TypeScript SPA                       │  │
│  │  ┌───────────┐  ┌────────────┐  ┌─────────────┐  ┌─────────────────┐  │  │
│  │  │ LoginPage │  │  ChatPage  │  │  Command    │  │  CreateGroup    │  │  │
│  │  │  (Auth)   │  │ (Messages) │  │  Palette    │  │     Modal       │  │  │
│  │  └─────┬─────┘  └──────┬─────┘  └──────┬──────┘  └────────┬────────┘  │  │
│  │        └───────────────┴───────────────┴──────────────────┘           │  │
│  │        Zustand (auth/chat state) · TanStack Query · Axios · STOMP     │  │
│  └────────────────────────┬──────────────────────────────┬───────────────┘  │
└───────────────────────────┼──────────────────────────────┼──────────────────┘
                            │ REST / JSON                  │ STOMP / SockJS
                            ▼                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              API &amp; MESSAGING LAYER                          │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                     Spring Boot 3.2.5 (Java 21)                       │  │
│  │  ┌──────────────┐  ┌──────────────────┐  ┌─────────────────────────┐  │  │
│  │  │ JwtAuthFilter│─▶│ REST Controllers │─▶│      Service Layer      │  │  │
│  │  │(Spring Sec.) │  │Auth/Conv/Msg/File│  │Auth · Conv · MessageSvc │  │  │
│  │  └──────────────┘  └──────────────────┘  └────────┬───────────┬────┘  │  │
│  │                                                   │           │       │  │
│  │  ┌──────────────────────┐                         │           ▼       │  │
│  │  │  STOMP Simple Broker │◀────────────────────────┘   Spring Data JPA │  │
│  │  │  (/topic, /app, /ws) │                             (Repositories)  │  │
│  │  └──────────────────────┘                                     │       │  │
│  └───────────────────────────────────────────────────────────────┼───────┘  │
└──────────────────────────────────────────────────────────────────┼──────────┘
                                                                   │ JDBC
                                                                   ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              PERSISTENCE LAYER                              │
│  ┌───────────────────────────────────────┐   ┌───────────────────────────┐  │
│  │         H2 (Local) / PostgreSQL 16    │   │     Local File Storage    │  │
│  │  users · conversations · messages     │   │    backend/uploads/       │  │
│  │  conversation_members · reactions     │   │    (max 10MB multipart)   │  │
│  └───────────────────────────────────────┘   └───────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Message Lifecycle

1. **Compose &amp; Optimistic Render** — User sends a message with a client-generated `clientMessageId`; the UI renders it immediately.
2. **Authenticated REST Request** — Axios attaches `Authorization: Bearer <token>` and posts to `/api/v1/conversations/{id}/messages`.
3. **Idempotency &amp; Persistence** — `MessageService` checks `clientMessageId` for duplicates, resolves any `replyToId`, and persists the `Message` entity.
4. **STOMP Broadcast** — `SimpMessagingTemplate` publishes the saved `MessageResponse` to `/topic/conv/{conversationId}`.
5. **Live Client Sync** — Subscribed clients receive the event over SockJS/STOMP and reconcile or append the message without refreshing.

---

## API &amp; WebSocket Endpoints

### REST API (`/api/v1`)

| Group | Method &amp; Path | Description |
|-------|---------------|-------------|
| **Auth** | `POST /api/v1/auth/register` | Register a new user and return a JWT + profile |
| **Auth** | `POST /api/v1/auth/login` | Authenticate credentials and issue a JWT |
| **Users** | `GET /api/v1/users/search?q=` | Search users by query string |
| **Conversations** | `GET /api/v1/conversations` | List conversations for the authenticated user |
| **Conversations** | `GET /api/v1/conversations/{id}` | Fetch a single conversation's details |
| **Conversations** | `POST /api/v1/conversations` | Create a direct or group conversation |
| **Messages** | `GET /api/v1/conversations/{id}/messages` | Fetch paginated history (`limit`, `beforeId`) |
| **Messages** | `POST /api/v1/conversations/{id}/messages` | Send a text or attachment message |
| **Messages** | `DELETE /api/v1/messages/{id}` | Delete own message and broadcast `MESSAGE_DELETED` |
| **Reactions** | `POST /api/v1/messages/{id}/reactions` | Toggle an emoji reaction and broadcast update |
| **Read Status** | `POST /api/v1/messages/{id}/read` | Mark a message as `READ` |
| **Files** | `POST /api/v1/files/upload` | Upload multipart attachment (max `10MB`) |

### WebSocket / STOMP (`/ws`)

| Direction | Destination | Purpose |
|-----------|-------------|---------|
| **Handshake** | `/ws` (SockJS) | Establish STOMP session (allowed origins: `localhost:5173`, `localhost:3000`) |
| **Publish** | `/app/chat.typing` | Broadcast typing indicator (`TypingEvent`) |
| **Subscribe** | `/topic/conv/{id}` | Receive new messages, reaction updates, and `MESSAGE_DELETED` events |
| **Subscribe** | `/topic/conv/{id}/typing` | Receive live typing events for the conversation |

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | React 19, TypeScript 5.8, Vite 8 | SPA with strict typing and fast HMR |
| **Styling** | Tailwind CSS 4, Custom CSS | Dark Nexus theme (`#050505` / `#08090b`) and responsive layout |
| **State &amp; Data** | Zustand 5, TanStack Query 5, Axios | Client auth/chat state, server caching, JWT interceptors |
| **Real-Time Client** | `@stomp/stompjs`, `sockjs-client` | STOMP messaging with exponential backoff reconnect |
| **Backend API** | Java 21, Spring Boot 3.2.5, Spring MVC | Layered REST API (`controller` → `service` → `repository`) |
| **WebSocket Broker** | Spring WebSocket, STOMP Simple Broker | Real-time pub/sub over `/topic` and `/app` |
| **Security** | Spring Security, JJWT 0.12.5, BCrypt | Stateless JWT validation (`JwtAuthenticationFilter`) |
| **Database &amp; ORM** | Spring Data JPA (Hibernate), H2, PostgreSQL 16 | Relational persistence (`users`, `conversations`, `messages`, `reactions`) |

---

## Project Structure

```
Chat_App/
├── 📁 backend/                                 # Spring Boot 3.2.5 API (Java 21)
│   ├── src/main/java/com/chatapp/
│   │   ├── config/                             # Security, CORS/Web, WebSocket, DataSeeder, GlobalExceptionHandler
│   │   ├── controller/                         # Auth, Conversation, Message, File, User REST controllers
│   │   ├── dto/                                # Request & response payloads
│   │   ├── entity/                             # User, Conversation, Message, Reaction JPA entities
│   │   ├── repository/                         # Spring Data JPA repositories
│   │   ├── security/                           # JwtTokenProvider & JwtAuthenticationFilter
│   │   ├── service/                            # AuthService, ConversationService, MessageService
│   │   └── ChatApplication.java                # Spring Boot entry point
│   ├── src/main/resources/
│   │   └── application.yml                     # H2 datasource, H2 console, JWT, multipart limits
│   ├── uploads/                                # Uploaded attachment storage
│   └── pom.xml
│
├── 📁 frontend/                                # React 19 + TypeScript SPA
│   ├── src/
│   │   ├── api/                                # Axios client, authApi, chatApi
│   │   ├── components/
│   │   │   ├── auth/                           # ChatPreview (login showcase)
│   │   │   ├── chat/                           # ChatHeader, MessageList, MessageBubble, MessageInput, InfoPanel, TypingIndicator
│   │   │   ├── sidebar/                        # Sidebar, ConversationItem
│   │   │   ├── ui/                             # UserAvatar
│   │   │   ├── CommandPalette.tsx              # Ctrl+K / Cmd+K conversation switcher
│   │   │   ├── CreateGroupModal.tsx            # Multi-user group creation modal
│   │   │   └── KeyboardShortcutsModal.tsx      # Shortcuts help dialog
│   │   ├── hooks/                              # useWebSocket, useCommandPalette, useSound
│   │   ├── pages/                              # LoginPage, ChatPage
│   │   ├── stores/                             # authStore, chatStore (Zustand)
│   │   ├── types/                              # Shared TypeScript interfaces
│   │   ├── App.tsx                             # Router & protected routes
│   │   └── index.css                           # Dark Nexus design tokens & utilities
│   ├── index.html
│   ├── vite.config.ts                          # Dev proxy for /api, /ws, /uploads
│   └── package.json
│
├── docker-compose.yml                          # Optional PostgreSQL 16 service
├── START.bat                                   # Windows one-click startup script
├── STOP.bat                                    # Windows port/process cleanup script
└── README.md
```

---

## Development

### Prerequisites

- **Java 21+** (JDK 21 or newer; `START.bat` configures JDK 23 if installed at `C:\Program Files\Java\jdk-23`)
- **Apache Maven**
- **Node.js** &amp; **npm**
- **Docker &amp; Docker Compose** *(optional, for PostgreSQL 16)*

### Common Commands

```bash
# Backend: run Spring Boot API on :8080
cd backend && mvn spring-boot:run

# Frontend: install dependencies & run Vite dev server on :5173
cd frontend && npm install && npm run dev

# Frontend: type-check and build production bundle
cd frontend && npx tsc --noEmit -p tsconfig.app.json && npx vite build

# Optional: start PostgreSQL 16 via Docker Compose
docker-compose up -d
```

### Switching to PostgreSQL

`application.yml` defaults to file-based **H2** (`jdbc:h2:file:./chatdb;AUTO_SERVER=TRUE`) for zero-setup local runs. To use the included `docker-compose.yml` PostgreSQL 16 container (`chatdb` / `chatapp` / `chatapp`), update `spring.datasource` and Hibernate dialect in [`backend/src/main/resources/application.yml`](backend/src/main/resources/application.yml).

---

## Contributing

1. **Fork** the repository
2. **Branch** from `main`: `git checkout -b feature/your-feature`
3. **Commit** with clear messages: `git commit -m "feat: add message search"`
4. **Push** and open a **Pull Request**

---

## Acknowledgements

- **[Spring Boot](https://spring.io/projects/spring-boot)** &amp; **[Spring WebSocket](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html)** — Backend framework and STOMP messaging
- **[React](https://react.dev/)**, **[TanStack Query](https://tanstack.com/query)**, &amp; **[Zustand](https://zustand-demo.pmnd.rs/)** — Frontend UI and state synchronization
- **[JJWT](https://github.com/jwtk/jjwt)** — Stateless JWT authentication

---

<div align="center">

**NexusChat · Real-time messaging built with Spring Boot &amp; React**

</div>
