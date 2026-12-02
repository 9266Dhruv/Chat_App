<div align="center">

# NexusChat

**Real-time messaging, built on a Java backend.**

A full-stack messaging platform combining persistent conversations, event-driven communication, and a responsive web interface.

![Java 21](https://img.shields.io/badge/Java-21-E76F00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 3.2](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-475569?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [Testing](#testing) · [Roadmap](#roadmap)

<img src="docs/screenshots/chat.jpg" alt="NexusChat main messaging interface" width="960" />

</div>

## Overview

NexusChat is a full-stack web application designed for real-time direct and group communication. It combines REST APIs for persistent application operations with WebSocket-based messaging for live events, eliminating the need for repeated polling to receive incoming messages.

The application uses a layered Spring Boot backend, JWT-based authentication, relational persistence through JPA and Hibernate, and a React frontend. It demonstrates how authentication, message storage, live event distribution, and client-side state management work together in a single application.

## Features

| Capability | Description |
| :--- | :--- |
| Account management | User registration, login, JWT-based authentication and protected routes. |
| Direct and group conversations | Create and access conversations with multiple participants. |
| Real-time messaging | Deliver messages to subscribed clients using WebSocket and STOMP. |
| Persistent history | Store messages in a relational database and retrieve history with pagination. |
| Reply threading | Reference previous messages directly within a conversation. |
| Emoji reactions | Add and remove reactions on individual messages. |
| Typing indicators | Display live typing activity across connected clients. |
| File attachments | Upload files using multipart requests and associate file references with messages. |
| Message deletion | Allow users to delete their own messages. |
| Optimistic UI | Reflect user actions promptly while server-side operations complete. |
| Command palette | Search and switch conversations using `Ctrl + K` / `Cmd + K`. |

## Application preview

<table>
  <tr>
    <td width="50%" align="center"><strong>Authentication</strong><br/><img src="docs/screenshots/login.jpg" alt="Login interface" width="100%" /></td>
    <td width="50%" align="center"><strong>Live typing indicators</strong><br/><img src="docs/screenshots/typing.jpg" alt="Typing indicator in two browser sessions" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><strong>Emoji reactions</strong><br/><img src="docs/screenshots/reactions.jpg" alt="Message reactions" width="100%" /></td>
    <td align="center"><strong>Reply threading</strong><br/><img src="docs/screenshots/replies.jpg" alt="Reply to a previous message" width="100%" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><strong>Keyboard-driven conversation search</strong><br/><img src="docs/screenshots/command-palette.jpg" alt="Conversation command palette" width="80%" /></td>
  </tr>
</table>

*Screenshots from the documented development/demo application.*

## Architecture

NexusChat separates the presentation, application, security, messaging and persistence concerns. HTTP requests handle conventional resource operations, while STOMP over WebSocket distributes real-time events to connected clients. SockJS provides fallback transports.

```mermaid
flowchart TB
    subgraph Client["Client · React + TypeScript"]
        UI["Chat interface"]
        STATE["Zustand + TanStack Query"]
        HTTP["Axios / HTTP client"]
        WS["STOMP / SockJS client"]
        UI --> STATE
        STATE --> HTTP
        STATE <--> WS
    end
    subgraph Backend["Application · Java 21 / Spring Boot"]
        SECURITY["Spring Security + JWT filter"]
        CTRL["REST controllers"]
        SERVICE["Service layer"]
        REPO["Spring Data JPA repositories"]
        BROKER["STOMP in-memory broker"]
        SECURITY --> CTRL --> SERVICE --> REPO
        SERVICE -->|Publish events| BROKER
    end
    subgraph Persistence["Persistence"]
        DB[("H2 / PostgreSQL")]
        FILES["File storage"]
    end
    HTTP <-->|REST / JSON| SECURITY
    WS <-->|Real-time events| BROKER
    REPO --> DB
    SERVICE --> FILES
```

*Logical architecture: the diagram summarizes component responsibilities rather than exact source-code call paths.*

### Message lifecycle

1. A user composes a message in the web interface.
2. The backend processes the message within the conversation context.
3. The persistence layer stores the message and its associated metadata.
4. A real-time event is published through the STOMP broker.
5. Subscribed clients update their conversation views without a page refresh.

The persistent message history remains independent of the live event transport, allowing clients to retrieve history after reconnecting.

### Backend design

| Layer | Responsibility |
| :--- | :--- |
| Controllers | HTTP request handling and API responses |
| Services | Application and business logic |
| Repositories | Database queries and persistence operations |
| Entities | Relational data model and object mapping |
| Security | JWT validation, authentication and access control configuration |
| Messaging | Real-time event distribution via WebSocket/STOMP |

## Technology stack

| Area | Technologies |
| :--- | :--- |
| Backend | Java 21, Spring Boot 3.2, Spring MVC |
| Security | Spring Security, JWT, JJWT |
| Persistence | Spring Data JPA, Hibernate |
| Database | H2 (local development), PostgreSQL (production-oriented option) |
| Real-time | WebSocket, STOMP, SockJS |
| Frontend | React 19, TypeScript, Vite |
| State management | Zustand, TanStack Query |
| HTTP client | Axios |
| Build tools | Maven, npm |
| Development and testing | IntelliJ IDEA, VS Code, Postman, Git |

## Data model

The core relational model consists of users, conversations, messages and reactions. Conversation membership represents the many-to-many association between users and conversations.

```mermaid
erDiagram
    USER ||--o{ CONVERSATION_MEMBER : participates
    CONVERSATION ||--o{ CONVERSATION_MEMBER : includes
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ MESSAGE : sends
    USER ||--o{ REACTION : adds
    MESSAGE ||--o{ REACTION : receives
    MESSAGE o|--o{ MESSAGE : references
```

| Entity | Key responsibilities |
| :--- | :--- |
| `User` | Unique username/email, hashed credentials and display information. |
| `Conversation` | Conversation metadata and participant associations. |
| `Conversation Member` | Maps users to conversations. |
| `Message` | Content, sender, conversation, attachment reference, reply reference, status and timestamps. |
| `Reaction` | Associates a user and an emoji with a message. |

Messages use a self-referencing reply association and a unique client-generated message identifier intended to support idempotency. The diagram is conceptual; exact physical table names and column definitions are defined by the persistence configuration.

## API and real-time communication

REST handles registration, authentication, conversation management, message operations, reactions and multipart uploads. STOMP handles live message delivery and typing events.

| Interface | Operations |
| :--- | :--- |
| Authentication | Register, log in, validate signed JWTs on protected HTTP requests |
| Conversations | Create and list conversations, manage participant associations |
| Messages | Send, retrieve paginated history, delete and reply |
| Reactions | Toggle emoji reactions |
| Files | Upload attachments and return a file reference |
| WebSocket / STOMP | Subscribe to conversation events and distribute live updates |

Exact HTTP paths, request schemas and STOMP destinations should be taken from the repository's controller mappings and WebSocket configuration.

## Getting started

### Prerequisites

- Java Development Kit (JDK) 21
- Apache Maven (or the Maven Wrapper, if present)
- Node.js and npm compatible with the project's installed Vite version
- Git
- PostgreSQL only when running with a configured PostgreSQL database instead of H2

### Run the backend

From the directory containing the backend `pom.xml`:

```bash
mvn spring-boot:run
```

If the project includes a Maven Wrapper, use `./mvnw spring-boot:run` on macOS/Linux or `mvnw.cmd spring-boot:run` on Windows instead.

### Run the frontend

In a separate terminal, from the directory containing the frontend `package.json`:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Ensure the frontend is configured to reach the running backend.

### Configuration

Before starting the application, review the actual Spring Boot and frontend configuration for the following settings:

| Setting | Purpose |
| :--- | :--- |
| Backend URL and port | HTTP API and WebSocket connection target |
| Database connection | H2 file location or PostgreSQL connection settings |
| JWT signing configuration | Token signing and validation |
| Allowed origins | Cross-origin communication with the frontend |
| File upload configuration | Storage directory and upload limits |

Keep credentials and signing keys outside version control. The commands above follow standard Maven/Vite workflows; exact repository paths, configuration keys, ports and scripts should be confirmed against the source files before running.

## Testing

The documented development workflow uses Postman for REST API checks and separate browser sessions to validate real-time behavior.

| Test area | Representative scenarios | Reported result |
| :--- | :--- | :---: |
| Registration | Valid registration, duplicate email | 2/2 |
| Login | Valid credentials, invalid password | 2/2 |
| Authentication | Protected endpoint without token | 1/1 |
| Messaging | Send, paginate, delete own message | 3/3 |
| Reactions | Add and remove the same emoji | 1/1 |
| File upload | Valid multipart attachment | 1/1 |
| Real-time communication | Message delivery and typing indicator | 2/2 |
| Reply threading | Reply to an existing message | 1/1 |
| Command palette | Search and switch conversation | 1/1 |
| **Total** | **Representative functional test cases** | **14/14** |

Results are as recorded in the internship report. They are not a live CI result, an automated coverage measurement or evidence of production-scale performance.

### Manual demo

1. Start the backend and frontend, then log in with different accounts in two browser sessions.
2. Open a shared conversation and send a message from one account.
3. Verify that the second account receives the message without refreshing.
4. Try typing indicators, emoji reactions, replies and file attachments.
5. Refresh the page to verify that message history remains available.
6. Use `Ctrl + K` / `Cmd + K` to switch conversations.

## Current limitations

NexusChat is a development/demo application, not a production-hardened messaging service. The current version has short-lived access tokens without refresh-token rotation, a single-instance in-memory broker, no end-to-end encryption, no per-user group read receipts, no offline push notifications, no message editing and no presence tracking. File validation is basic and does not include full malware scanning.

## Roadmap

- [ ] Refresh tokens and token rotation
- [ ] External message broker relay for multi-instance deployment
- [ ] End-to-end message encryption
- [ ] Per-user read receipts and online/offline presence
- [ ] Offline push notifications
- [ ] Message editing and edit history
- [ ] Full-text message search and administrative dashboard
- [ ] Stronger attachment validation and malware scanning
- [ ] Voice and video communication with WebRTC
- [ ] Dedicated Android and iOS applications

## Project background

NexusChat was the demonstration project studied and extended during a Java Backend Developer internship at **Laitmatus Software Private Limited**, Vadodara, from June 1 to July 1, 2026.

**Internship contribution — Dhruv Patel:** codebase study, individual entity/repository/service changes, REST API and reaction-related functionality, authentication and real-time messaging work, API testing, debugging and code review under industry guidance. This contribution was made within an existing application.

## References

- [Spring Boot](https://docs.spring.io/spring-boot/index.html) · [Spring Security](https://docs.spring.io/spring-security/reference/) · [Spring WebSocket/STOMP](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html)
- [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/) · [H2 Database](https://www.h2database.com/html/main.html) · [PostgreSQL](https://www.postgresql.org/docs/)
- [React](https://react.dev/) · [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview) · [Vite](https://vite.dev/guide/)
- [JWT — RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) · [WebSocket — RFC 6455](https://www.rfc-editor.org/rfc/rfc6455)

---

<div align="center">
  <sub>NexusChat · Java backend engineering · Real-time web communication</sub>
</div>
