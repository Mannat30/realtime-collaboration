# 🚀 Realtime Collaboration Platform

A full-stack real-time messaging application built with **Java Spring Boot, React, WebSocket, and STOMP**. It supports secure user authentication, real-time group conversations, and one-to-one private messaging with persistent chat history.

## 🌐 Live Demo

| Component | Link |
|---|---|
| **Live Application** | [https://realtime-collaboration-nu.vercel.app](https://realtime-collaboration-nu.vercel.app) |
| **Backend API** | [https://realtime-collaboration-v7pl.onrender.com](https://realtime-collaboration-v7pl.onrender.com) |
| **GitHub Repository** | [Mannat30/realtime-collaboration](https://github.com/Mannat30/realtime-collaboration) |

> **Note:** The backend is hosted on Render's free instance and may spin down after inactivity. The first request after a period of inactivity can take longer while the service wakes up.

---

## 📸 Screenshots

### 1. Login & Registration

![Login and Registration](./Chat_Login.png)

### 2. Real-Time Group Chat

![WebSocket Connected Chat](./WebSocket%20connected%20chat.png)

### 3. One-to-One Private Chat

![Private Chat](./Private%20chat.png)

---

## ✨ Features

- **User Authentication:** Secure registration and login using email and password.
- **JWT Authentication:** Token-based authentication for protected APIs.
- **Real-Time Group Chat:** Send and receive messages instantly using WebSocket and STOMP.
- **Private Messaging:** Communicate directly with another registered user using their email address.
- **Message Persistence:** Store group and private messages in the database.
- **Chat History:** Retrieve previously sent and received messages.
- **WebSocket Connection Status:** View the real-time connection status in the interface.
- **Responsive UI:** Clean and responsive React-based interface.
- **Cloud Deployment:** Frontend and backend deployed independently.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, JavaScript, Axios |
| Backend | Java 17, Spring Boot 3.5.6 |
| Security | Spring Security, JWT |
| Real-Time Communication | WebSocket, STOMP |
| Database | MySQL / TiDB Cloud Starter |
| ORM | Spring Data JPA, Hibernate |
| Build Tools | Maven, npm |
| Containerization | Docker, Docker Compose |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| Database Hosting | TiDB Cloud |

---

## 🏗️ System Architecture

```text
                 USER / BROWSER
                       |
                       v
              REACT FRONTEND
                  (Vercel)
                       |
             HTTPS REST API
             Secure WebSocket
                       |
                       v
             SPRING BOOT BACKEND
                  (Render)
                       |
                 Spring Security
                    JWT Auth
                       |
                 WebSocket
                    STOMP
                       |
                       v
              SPRING DATA JPA
                       |
                       v
               TiDB CLOUD
              MySQL Compatible
```

---

## 📂 Project Structure

```text
realtime-collaboration/
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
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
│       │
│       └── resources/
│
├── Dockerfile
├── compose.yaml
├── pom.xml
├── mvnw
└── README.md
```

---

## ⚙️ Run Locally

### Prerequisites

Make sure you have installed:

- Java 17
- Node.js and npm
- MySQL Server (or a compatible database)
- Maven
- Git
- Docker (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/Mannat30/realtime-collaboration.git
cd realtime-collaboration
```

### 2. Create the Database

Open MySQL and execute:

```sql
CREATE DATABASE realtime_collaboration;
```

### 3. Configure Backend Environment

Create your local configuration file:

`src/main/resources/application.yaml`

Configure your database connection and JWT settings.

Example datasource configuration:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/realtime_collaboration
    username: your_username
    password: your_password

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false

server:
  port: 8080
```

Configure your JWT secret using the environment settings expected by the backend.

**Important:** Never commit database credentials, JWT secrets, or production configuration files to GitHub.

### 4. Start the Backend

From the project root:

```bash
mvn spring-boot:run
```

Backend runs at:

`http://localhost:8080`

### 5. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at:

`http://localhost:5173`

---

## 🔌 API & WebSocket Routes

### REST API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate and obtain JWT |
| GET | `/api/chat/history` | Retrieve group chat history |
| GET | `/api/private/messages?with={email}` | Retrieve private conversation |

### WebSocket / STOMP

| Type | Destination | Purpose |
|---|---|---|
| WebSocket | `/ws` | Establish WebSocket connection |
| STOMP Publish | `/app/chat` | Send group messages |
| STOMP Subscribe | `/topic/messages` | Receive group messages |
| STOMP Publish | `/app/private-chat` | Send private messages |
| STOMP Subscribe | `/user/queue/private` | Receive private messages |

Authenticated REST requests and messaging connections use JWT authentication.

---

## ☁️ Deployment

The application is deployed using separate cloud services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | TiDB Cloud Starter |

### Frontend Deployment
- Connected GitHub repository to Vercel.
- Root directory: `frontend`
- Framework preset: Vite.
- Configured backend API and WebSocket environment variables.

### Backend Deployment
- Deployed Spring Boot application on Render using the root `Dockerfile`.
- Configured production environment variables.
- Connected the backend to the cloud database.

### Database Deployment
- Created a MySQL-compatible database on TiDB Cloud Starter.
- Configured TLS-secured database connectivity.

---

## 🧪 Basic Testing Flow

1. Open the [Live Application](https://realtime-collaboration-nu.vercel.app).
2. Register a new account.
3. Log in using your credentials.
4. Verify that the WebSocket status displays **Connected**.
5. Open the application in another browser or private window.
6. Register and log in with another account.
7. Send a group message and verify that both users receive it.
8. Start a private conversation using the other user's email.
9. Refresh the application and verify that chat history is retained.

---

## 🔐 Security Considerations

- JWT-based authentication for protected endpoints.
- Password handling through backend security mechanisms.
- HTTPS and secure WebSocket connections in production.
- CORS and WebSocket origin restrictions.
- Database credentials and JWT secrets stored as environment variables.
- Sender identity should be derived from the authenticated backend principal.

---

## 🚀 Future Improvements

- Online/offline user presence.
- Typing indicators.
- Message read receipts.
- User search and contact list.
- Message pagination and search.
- Group creation and management.
- Automated integration and end-to-end testing.

---

## 👩‍💻 Author

**Mannat Sharma**

B.Tech Student | Java Full Stack Developer

- GitHub: [@Mannat30](https://github.com/Mannat30)
- Project Repository: [Realtime Collaboration Platform](https://github.com/Mannat30/realtime-collaboration)
- Live Project: [Try the Application](https://realtime-collaboration-nu.vercel.app)

---

⭐ If you find this project interesting, consider giving the repository a star!
