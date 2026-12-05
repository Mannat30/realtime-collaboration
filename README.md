# Realtime Collaboration Platform

A full-stack team messaging application with JWT-based authentication, real-time group chat, and one-to-one private messaging. The frontend is built with React and Vite, while the backend uses Java, Spring Boot, WebSocket, and STOMP.

## Live Demo

- **Frontend:** https://realtime-collaboration-nu.vercel.app
- **Backend API:** https://realtime-collaboration-v7pl.onrender.com

> The backend is hosted on Render's free instance and may spin down after inactivity. The first request after a period of inactivity can take longer while the service wakes up.

## Features

- **User authentication:** Register and log in with email and password; the backend issues JWTs.
- **Protected APIs:** Authenticated requests use JWT bearer tokens.
- **Real-time group chat:** Send and receive messages through WebSocket and STOMP.
- **Private one-to-one chat:** Start a conversation using another registered user's email.
- **Message persistence:** Group and private messages are stored in the database.
- **Chat history:** Load previous group messages and private conversations.
- **Connection feedback:** The interface displays the WebSocket connection status.
- **Responsive interface:** React-based login, registration, and chat screens.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, JavaScript, Axios |
| Real-time communication | WebSocket, STOMP, @stomp/stompjs |
| Backend | Java 17, Spring Boot 3, Spring Security, Spring Data JPA |
| Authentication | JWT |
| Database | MySQL-compatible database (TiDB Cloud Starter in deployment) |
| Build tools | Maven, npm |
| Deployment | Vercel (frontend), Render (backend) |

## Architecture

\`\`\`text
Browser
  |
  | React application
  v
Vercel frontend
  |
  | HTTPS REST API + secure WebSocket (WSS)
  v
Render Spring Boot backend
  |
  | JDBC / TLS
  v
TiDB Cloud (MySQL-compatible database)
\`\`\`

## Project Structure

\`\`\`text
realtime-collaboration/
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── src/
│   └── main/
│       ├── java/com/realtime/realtime/
│       │   ├── config/
│       │   ├── controller/
│       │   ├── dto/
│       │   ├── entity/
│       │   ├── repository/
│       │   ├── security/
│       │   └── service/
│       └── resources/
├── Dockerfile
├── compose.yaml
└── pom.xml
\`\`\`

## Run Locally

### Prerequisites

- Java 17
- Node.js and npm
- MySQL Server (or a compatible MySQL database)
- Git

### 1. Clone the repository

\`\`\`bash
git clone https://github.com/Mannat30/realtime-collaboration.git
cd realtime-collaboration
\`\`\`

### 2. Create the database

Connect to your MySQL server and run:

\`\`\`sql
CREATE DATABASE realtime_collaboration;
\`\`\`

### 3. Configure the backend

Create your local Spring Boot configuration at src/main/resources/application.yaml (or provide the equivalent environment variables).

Configure the datasource URL, database username and password, and JWT settings for your environment. For a local MySQL instance, the JDBC URL will look like:

\`\`\`text
jdbc:mysql://localhost:3306/realtime_collaboration
\`\`\`

Keep credentials and JWT secrets out of source control. Do not commit your local .env or production configuration.

### 4. Start the backend

From the repository root:

\`\`\`bash
mvn spring-boot:run
\`\`\`

The backend uses port 8080 by default unless configured otherwise.

### 5. Start the frontend

Open another terminal:

\`\`\`bash
cd frontend
npm install
npm run dev
\`\`\`

Open the local URL printed by Vite, usually:

\`\`\`text
http://localhost:5173
\`\`\`

For a separately hosted frontend, configure these Vite environment variables before building:

| Variable | Example |
|---|---|
| VITE_API_URL | https://your-backend-domain |
| VITE_WS_URL | wss://your-backend-domain/ws |

The API variable is the backend base URL (without a trailing slash). The WebSocket variable points to the backend's /ws endpoint.

## Main API and Messaging Routes

| Type | Route / Destination | Purpose |
|---|---|---|
| REST | POST /api/auth/register | Register an account |
| REST | POST /api/auth/login | Log in and obtain a JWT |
| REST | GET /api/chat/history | Load group chat history |
| REST | GET /api/private/messages?with={email} | Load a private conversation |
| WebSocket | /ws | Establish the WebSocket connection |
| STOMP publish | /app/chat | Send a group message |
| STOMP subscribe | /topic/messages | Receive group messages |
| STOMP publish | /app/private-chat | Send a private message |
| STOMP subscribe | /user/queue/private | Receive private messages |

Authenticated REST requests and WebSocket/STOMP connections use the JWT issued at login.

## Deployment

- **Frontend:** Vercel, connected to the GitHub repository with the root directory set to frontend and the Vite preset.
- **Backend:** Render Web Service, built from the repository's root Dockerfile.
- **Database:** TiDB Cloud Starter using its MySQL-compatible endpoint and TLS connection.

Set production environment variables in the hosting provider's dashboard. Never put database passwords, JWT secrets, or other credentials in this README or in frontend variables.

The Render free service can spin down when inactive, so the first request after inactivity may be delayed. The frontend remains available while the backend wakes up.

## Basic Test Flow

1. Open the live frontend.
2. Register a test account and log in.
3. Confirm the WebSocket status shows **Connected**.
4. Open the app in another browser or private window and log in with another account.
5. Send a group message and confirm it appears in both sessions.
6. Select the other account's email in Private Chat and test one-to-one messaging.
7. Refresh the page and verify that saved chat history loads.

## Security Notes

- Keep database credentials and JWT secrets private.
- Use HTTPS and WSS for deployed environments.
- Restrict production CORS and WebSocket allowed origins to trusted frontend domains.
- Derive sender identity from the authenticated principal on the backend; do not trust a sender name supplied by the browser.
- Review authentication and authorization rules before using the application with real users.

## Future Improvements

- Online/offline presence indicators
- Typing indicators and read receipts
- User search and contact list
- Message pagination and search
- Automated integration and end-to-end tests

## Author

Developed as a full-stack Java and React project.
