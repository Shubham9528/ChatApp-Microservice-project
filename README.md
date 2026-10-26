# ChatApp Microservice Project

A production-style **real-time chat application** built using a **microservices architecture** with **Next.js, Node.js, TypeScript, MongoDB, Redis, RabbitMQ, Socket.IO, and Cloudinary**.

---

## 1. Project Overview

### What It Is

A full-stack real-time messaging platform where users can sign in using a passwordless OTP email flow, search for other users, start one-to-one conversations, send text and image messages, and see live online/typing/seen indicators — all powered by a distributed microservices backend.

### Problem It Solves

Traditional monolithic chat apps mix authentication, messaging, and notification concerns in one codebase. This project separates each concern into an independent service:

- Authentication and user management become independently scalable.
- Email delivery is fully decoupled and non-blocking — it never slows down the login flow.
- The chat service owns all real-time messaging and file handling logic.

### Core Features

1. Passwordless login via OTP sent to email.
2. One-to-one real-time messaging with Socket.IO.
3. Image sharing with live preview (uploaded to Cloudinary).
4. Typing indicators and online presence detection.
5. Message seen/unseen tracking with double-tick UI.
6. Unseen message count badges per conversation.
7. Rate-limited OTP requests (max one per minute per email).
8. Display name editing on a profile page.

---

## 2. Why Microservices

A microservices architecture separates the application into independently deployable services.

```text
Business Requirement
      ↓
Service Decomposition
      ↓
Independent Deployments
      ↓
Async Communication (RabbitMQ)
      ↓
Sync Communication (HTTP / Axios)
      ↓
Real-time Layer (Socket.IO)
      ↓
Shared Infrastructure (MongoDB / Redis / Cloudinary)
```

Each service has its own `package.json`, `.env`, TypeScript config, and can be deployed, restarted, and scaled independently without affecting the others.

---

## 3. Architecture

```text
                   ┌─────────────────────┐
                   │   Browser / Client  │
                   │   (Next.js 15)      │
                   └──────────┬──────────┘
                              │
              ┌───────────────┴───────────────┐
              │ HTTP (Axios)                   │ WebSocket (Socket.IO)
              │                               │
     ┌────────▼────────┐            ┌─────────▼─────────┐
     │  User Service   │            │   Chat Service    │
     │  Port: 5000     │            │   Port: 5002      │
     │                 │            │                   │
     │  Express        │            │  Express          │
     │  MongoDB        │◄──Axios────│  Socket.IO        │
     │  Redis          │            │  MongoDB          │
     │  RabbitMQ       │            │  Cloudinary       │
     │  Publisher      │            │                   │
     └────────┬────────┘            └───────────────────┘
              │
              │ RabbitMQ Queue: "send-otp"
              │
     ┌────────▼────────┐
     │  Mail Service   │
     │  Port: 5001     │
     │                 │
     │  RabbitMQ       │
     │  Consumer       │
     │  Nodemailer     │
     │  Gmail SMTP     │
     └─────────────────┘
```

---

## 4. Core Flows

### OTP Login Flow

```text
Client (Browser)
   ↓
POST /api/v1/login  { email }
   ↓
[User Service]
   ↓
Check Redis rate-limit key (otp:ratelimit:<email>)
   ├── EXISTS  → 429 Too Many Requests
   │
   └── NOT EXISTS
         ↓
      Generate 6-digit OTP
         ↓
      Store in Redis (otp:<email>, TTL 300s)
      Store rate-limit key (TTL 60s)
         ↓
      Publish to RabbitMQ queue "send-otp"
         ↓
      200 "OTP sent to your mail"
         ↓
[Mail Service — async consumer]
         ↓
      Read message from queue
         ↓
      Nodemailer → Gmail SMTP → Email delivered
```

### Verify OTP and Issue JWT

```text
Client
   ↓
POST /api/v1/verify  { email, otp }
   ↓
[User Service]
   ↓
Redis GET otp:<email>
   ├── NO MATCH  → 400 Invalid or expired OTP
   │
   └── MATCH
         ↓
      Redis DEL otp:<email>
         ↓
      Find or create User in MongoDB
         ↓
      Sign JWT (15-day expiry, payload: { user })
         ↓
      200 { user, token }
         ↓
[Client]
      Store token in browser cookie (js-cookie, 15-day)
      Update AppContext: isAuth = true
```

### Real-time Message Flow

```text
Sender (Client)
   ↓
POST /api/v1/message  { chatId, text?, image? }
   ↓
[Chat Service]
   ↓
Verify JWT → get senderId
   ↓
Validate sender is participant of chat
   ↓
Check if receiver's socket is connected
   ├── Receiver in same chat room?
   │     YES → seen = true, seenAt = now
   │     NO  → seen = false
   ↓
Upload image to Cloudinary (if present)
   ↓
Save Message to MongoDB
   ↓
Update Chat.latestMessage
   ↓
Emit via Socket.IO
   ├── io.to(chatId)          → "newMessage"
   ├── io.to(receiverSocket)  → "newMessage"
   ├── io.to(senderSocket)    → "newMessage"
   └── if receiver in room:
         io.to(senderSocket)  → "messagesSeen"
   ↓
201 { message, sender }
```

---

## 5. Technology Stack

| Layer             | Technology                         | Service      | Purpose                                               |
| ----------------- | ---------------------------------- | ------------ | ----------------------------------------------------- |
| Frontend          | Next.js 15 (App Router)            | Frontend     | React SSR/CSR, routing, pages                         |
| Styling           | Tailwind CSS v4                    | Frontend     | Utility-first styling                                 |
| HTTP Client       | Axios                              | Frontend     | API calls to user and chat services                   |
| Real-time Client  | Socket.IO Client                   | Frontend     | WebSocket connection to chat service                  |
| Token Storage     | js-cookie                          | Frontend     | JWT stored in browser cookies                         |
| Toasts            | react-hot-toast                    | Frontend     | User-facing notifications                             |
| Icons             | lucide-react                       | Frontend     | UI icons                                              |
| Dates             | moment.js                          | Frontend     | Message timestamp formatting                          |
| Runtime           | Node.js + TypeScript               | All services | Type-safe server-side code                            |
| Framework         | Express 5                          | User, Chat   | HTTP server and routing                               |
| Database          | MongoDB Atlas (Mongoose)           | User, Chat   | Persistent storage (shared cluster)                   |
| OTP Cache         | Redis (Upstash cloud)              | User         | OTP storage and rate limiting (TTL-based)             |
| Message Queue     | RabbitMQ (self-hosted)             | User → Mail  | Async OTP email delivery                              |
| Real-time Server  | Socket.IO                          | Chat         | WebSocket events, chat rooms, online presence         |
| Image Storage     | Cloudinary                         | Chat         | Chat image upload, transform, and CDN delivery        |
| File Upload       | Multer + multer-storage-cloudinary | Chat         | Image handling middleware                             |
| Auth              | JSON Web Tokens (jsonwebtoken)     | User, Chat   | Stateless auth, shared secret across services         |
| Email             | Nodemailer + Gmail SMTP            | Mail         | OTP email delivery                                    |

---

## 6. Project Structure

```text
Chat Project Source code/
│
├── backend/
│   │
│   ├── user/                          # User Service (Port 5000)
│   │   ├── src/
│   │   │   ├── config/
│   │   │   │   ├── db.ts              # MongoDB connection
│   │   │   │   ├── generateToken.ts   # JWT sign utility (15-day expiry)
│   │   │   │   ├── rabbitmq.ts        # RabbitMQ connect + publishToQueue()
│   │   │   │   └── TryCatch.ts        # Async error handler HOF
│   │   │   ├── controllers/
│   │   │   │   └── user.ts            # loginUser, verifyUser, myProfile, updateName, getAllUsers, getAUser
│   │   │   ├── middleware/
│   │   │   │   └── isAuth.ts          # JWT verification middleware
│   │   │   ├── model/
│   │   │   │   └── User.ts            # User schema { name, email }
│   │   │   ├── routes/
│   │   │   │   └── user.ts            # All user routes
│   │   │   └── index.ts               # Express app, Redis, RabbitMQ bootstrap
│   │   ├── .env
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── mail/                          # Mail Service (Port 5001)
│   │   ├── src/
│   │   │   ├── consumer.ts            # RabbitMQ consumer → Nodemailer sender
│   │   │   └── index.ts               # Express app + start consumer
│   │   ├── .env
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── chat/                          # Chat Service (Port 5002)
│       ├── src/
│       │   ├── config/
│       │   │   ├── cloudinary.ts      # Cloudinary SDK config
│       │   │   ├── db.ts              # MongoDB connection
│       │   │   ├── socket.ts          # Socket.IO server + userSocketMap + events
│       │   │   └── TryCatch.ts        # Async error handler HOF
│       │   ├── controllers/
│       │   │   └── chat.ts            # createNewChat, getAllChats, sendMessage, getMessagesByChat
│       │   ├── middlewares/
│       │   │   ├── isAuth.ts          # JWT verification middleware
│       │   │   └── multer.ts          # Multer + Cloudinary storage config
│       │   ├── models/
│       │   │   ├── Chat.ts            # Chat schema { users[], latestMessage }
│       │   │   └── Messages.ts        # Message schema { chatId, sender, text, image, seen }
│       │   ├── routes/
│       │   │   └── chat.ts            # All chat and message routes
│       │   └── index.ts               # Express + Socket.IO app bootstrap
│       ├── .env
│       ├── package.json
│       └── tsconfig.json
│
└── frontend/                          # Next.js 15 Frontend
    ├── src/
    │   ├── app/
    │   │   ├── layout.tsx             # Root layout — wraps all pages with providers
    │   │   ├── page.tsx               # "/" → redirects to /chat
    │   │   ├── globals.css            # Tailwind CSS import
    │   │   ├── login/page.tsx         # Email form → OTP send
    │   │   ├── verify/page.tsx        # OTP verification page wrapper
    │   │   ├── profile/page.tsx       # Edit display name
    │   │   └── chat/page.tsx          # Main chat UI with all socket logic
    │   ├── components/
    │   │   ├── ChatSidebar.tsx        # Chats list + user search + new chat
    │   │   ├── ChatHeader.tsx         # Active chat info, online/typing status
    │   │   ├── ChatMessages.tsx       # Message bubbles with seen ticks
    │   │   ├── MessageInput.tsx       # Text input + image picker + send button
    │   │   ├── VerifyOtp.tsx          # 6-box OTP input with resend timer
    │   │   └── Loading.tsx            # Fullscreen spinner
    │   └── context/
    │       ├── AppContext.tsx         # Auth state, user/chats/users data, API calls
    │       └── SocketContext.tsx      # Socket.IO connection + onlineUsers[]
    ├── package.json
    ├── next.config.ts
    └── tsconfig.json
```

---

## 7. Setup

### Step 1 — Clone the repository

```bash
git clone https://github.com/Shubham9528/ChatApp-Microservice-project.git
cd ChatApp-Microservice-project
```

### Step 2 — Install dependencies for each service

User Service:

```bash
cd backend/user
npm install
```

Mail Service:

```bash
cd backend/mail
npm install
```

Chat Service:

```bash
cd backend/chat
npm install
```

Frontend:

```bash
cd frontend
npm install
```

### Step 3 — Configure environment variables

Each service has its own `.env` file. Create or update them as follows.

**`backend/user/.env`**

```env
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_jwt_secret_key
REDIS_URL=rediss://your_upstash_redis_url
Rabbitmq_Host=your_rabbitmq_host_ip
Rabbitmq_Username=your_rabbitmq_username
Rabbitmq_Password=your_rabbitmq_password
```

**`backend/mail/.env`**

```env
PORT=5001
Rabbitmq_Host=your_rabbitmq_host_ip
Rabbitmq_Username=your_rabbitmq_username
Rabbitmq_Password=your_rabbitmq_password
USER=your_gmail_address
PASSWORD=your_gmail_app_password
```

**`backend/chat/.env`**

```env
PORT=5002
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_jwt_secret_key
USER_SERVICE=http://your_user_service_host:5000
Cloud_Name=your_cloudinary_cloud_name
Api_Key=your_cloudinary_api_key
Api_Secret=your_cloudinary_api_secret
```

#### Environment Variable Reference

| Variable            | Service    | Description                                              | Required |
| ------------------- | ---------- | -------------------------------------------------------- | -------- |
| `PORT`              | All        | Port the service listens on                              | ✅ Yes   |
| `MONGO_URI`         | User, Chat | MongoDB Atlas connection string                          | ✅ Yes   |
| `JWT_SECRET`        | User, Chat | Shared secret for signing and verifying JWTs             | ✅ Yes   |
| `REDIS_URL`         | User       | Upstash Redis TLS URL for OTP and rate-limit storage     | ✅ Yes   |
| `Rabbitmq_Host`     | User, Mail | IP or hostname of RabbitMQ broker                        | ✅ Yes   |
| `Rabbitmq_Username` | User, Mail | RabbitMQ login username                                  | ✅ Yes   |
| `Rabbitmq_Password` | User, Mail | RabbitMQ login password                                  | ✅ Yes   |
| `USER`              | Mail       | Gmail address used as SMTP sender                        | ✅ Yes   |
| `PASSWORD`          | Mail       | Gmail App Password (not your real Gmail password)        | ✅ Yes   |
| `USER_SERVICE`      | Chat       | Full base URL of the User Service                        | ✅ Yes   |
| `Cloud_Name`        | Chat       | Cloudinary cloud name                                    | ✅ Yes   |
| `Api_Key`           | Chat       | Cloudinary API key                                       | ✅ Yes   |
| `Api_Secret`        | Chat       | Cloudinary API secret                                    | ✅ Yes   |

**⚠️ Important Security Notes:**

- Never commit `.env` files to version control. Add them to `.gitignore`.
- `JWT_SECRET` must be identical across the User Service and Chat Service.
- Use a Gmail **App Password** for `PASSWORD`, not your real Gmail login. Enable 2FA on your Google account first, then generate an App Password from Google Account settings.
- Change all default credentials before deploying to production.

### Step 4 — Run each service in development mode

User Service:

```bash
cd backend/user
npm run dev
```

Mail Service:

```bash
cd backend/mail
npm run dev
```

Chat Service:

```bash
cd backend/chat
npm run dev
```

Frontend:

```bash
cd frontend
npm run dev
```

### Step 5 — Open the application

```text
http://localhost:3000
```

User Service API:

```text
http://localhost:5000/api/v1
```

Chat Service API:

```text
http://localhost:5002/api/v1
```

---

## 8. User Flow Demos

### Demo A — First-Time Login

Steps:

> **Enter your email on the login page and click "Send Verification Code".**

Expected flow:

```text
POST /api/v1/login { email }
   ↓
Redis: store OTP (300s TTL)
Redis: store rate-limit key (60s TTL)
   ↓
RabbitMQ: publish to "send-otp" queue
   ↓
Mail Service: consume queue → send Gmail
   ↓
User receives 6-digit OTP in inbox
   ↓
User enters OTP on /verify page
   ↓
POST /api/v1/verify { email, otp }
   ↓
New user created in MongoDB
JWT issued → stored in cookie
   ↓
Redirected to /chat
```

Teaching point:

> The email service is completely decoupled. If the mail service is down, the user service still responds immediately with 200 — the email delivery is async via RabbitMQ.

---

### Demo B — Starting a New Chat

Steps:

> **Click the green "+" button in the sidebar, search for a user by name, and click their name.**

Expected flow:

```text
GET /api/v1/user/all → fetch all users
   ↓
Client-side name search filter
   ↓
POST /api/v1/chat/new { otherUserId }
   ↓
Check: does Chat already exist for these two users?
   ├── YES → return existing chatId
   └── NO  → create new Chat document
   ↓
setSelectedUser(chatId)
   ↓
socket.emit("joinChat", chatId)
   ↓
GET /api/v1/message/:chatId → load messages
```

Teaching point:

> The same endpoint handles both "create" and "get existing" chat — idempotent design prevents duplicate conversations.

---

### Demo C — Sending a Real-time Message

Steps:

> **Type a message in the input box and press Send.**

Expected flow:

```text
POST /api/v1/message { chatId, text }
   ↓
Chat Service checks receiver's socket connection
   ├── Receiver in same room → seen = true immediately
   └── Receiver not in room → seen = false
   ↓
Message saved to MongoDB
Chat.latestMessage updated
   ↓
Socket.IO emit:
   ├── io.to(chatId)         "newMessage"
   ├── io.to(receiverSocket) "newMessage"
   └── io.to(senderSocket)   "newMessage"
   ↓
Both clients update message list in real time
Sidebar moves chat to top with latest message preview
```

Teaching point:

> The message is deduplicated on the client — both the HTTP response and the socket event carry the same `_id`, and the UI only appends it once.

---

### Demo D — Sending an Image

Steps:

> **Click the paperclip icon, select an image file, optionally add a caption, and send.**

Expected flow:

```text
Client: select image file
   ↓
Preview shown above input (URL.createObjectURL)
   ↓
POST /api/v1/message  (multipart/form-data)
   { chatId, text?: caption, image: File }
   ↓
Multer middleware → upload to Cloudinary
   folder: "chat-images"
   max size: 5MB
   transform: 800x600 limit, auto quality
   ↓
Message saved: { messageType: "image", image: { url, publicId } }
   ↓
Socket.IO emits newMessage to both users
   ↓
Image renders inline in chat bubble
```

Teaching point:

> Images are stored on Cloudinary CDN, not in MongoDB or the server filesystem. Only the URL and publicId are persisted in the database.

---

### Demo E — Typing Indicator and Online Presence

Steps:

> **Open two browser tabs with different accounts and start typing in one.**

Expected real-time events:

```text
User starts typing in input
   ↓
socket.emit("typing", { chatId, userId })
   ↓
[Chat Service Socket]
   ↓
socket.to(chatId).emit("userTyping", { chatId, userId })
   ↓
Other user sees animated 3-dot "typing..." indicator in header

--- after 2 seconds of no input ---

socket.emit("stopTyping", { chatId, userId })
   ↓
socket.to(chatId).emit("userStoppedTyping", { chatId, userId })
   ↓
Typing indicator disappears, online/offline status returns

--- on connect / disconnect ---

io.emit("getOnlineUser", Object.keys(userSocketMap))
   ↓
All clients update their onlineUsers[] list
Green dot appears/disappears on avatars in sidebar and header
```

---

## 9. Socket.IO Events Reference

The chat service manages all real-time communication through Socket.IO rooms and a server-side `userSocketMap`.

```text
Client Connects (with ?userId=...)
      ↓
Server maps userId → socketId
Server joins socket to userId room
      ↓
io.emit("getOnlineUser", [...onlineUserIds])
```

### Events the Server Listens For

| Event        | Payload                      | Action                                                        |
| ------------ | ---------------------------- | ------------------------------------------------------------- |
| `connection` | `?userId` in handshake query | Maps user to socket, joins user room, broadcasts online users |
| `joinChat`   | `chatId: string`             | Joins the socket to the chat room                             |
| `leaveChat`  | `chatId: string`             | Removes socket from the chat room                             |
| `typing`     | `{ chatId, userId }`         | Forwards `userTyping` to the chat room                        |
| `stopTyping` | `{ chatId, userId }`         | Forwards `userStoppedTyping` to the chat room                 |
| `disconnect` | —                            | Removes user from map, broadcasts updated online users        |

### Events the Server Emits to Clients

| Event               | Sent To                      | Payload                                  |
| ------------------- | ---------------------------- | ---------------------------------------- |
| `getOnlineUser`     | All clients (broadcast)      | `string[]` of currently online user IDs  |
| `newMessage`        | Chat room + sender + receiver | Full message document                   |
| `messagesSeen`      | Sender's socket              | `{ chatId, seenBy, messageIds[] }`       |
| `userTyping`        | Chat room (except sender)    | `{ chatId, userId }`                     |
| `userStoppedTyping` | Chat room (except sender)    | `{ chatId, userId }`                     |

---

## 10. API Endpoints

### User Service — `http://localhost:5000`

#### `POST /api/v1/login`

Sends a 6-digit OTP to the provided email address.

Request:

```json
{
  "email": "user@example.com"
}
```

Response:

```json
{
  "message": "OTP sent to your mail"
}
```

#### `POST /api/v1/verify`

Verifies the OTP and returns a JWT token.

Request:

```json
{
  "email": "user@example.com",
  "otp": "482910"
}
```

Response:

```json
{
  "message": "User Verified",
  "user": { "_id": "...", "name": "user@exa", "email": "user@example.com" },
  "token": "eyJhbGci..."
}
```

#### `GET /api/v1/me`

Requires `Authorization: Bearer <token>`. Returns the logged-in user's profile.

#### `GET /api/v1/user/all`

Requires `Authorization: Bearer <token>`. Returns all users (used for new chat user search).

#### `GET /api/v1/user/:id`

No auth required. Returns a single user by ID (used internally by the Chat Service via Axios).

#### `POST /api/v1/update/user`

Requires `Authorization: Bearer <token>`.

Request:

```json
{
  "name": "New Display Name"
}
```

Response:

```json
{
  "message": "User Updated",
  "user": { "_id": "...", "name": "New Display Name", "email": "..." },
  "token": "eyJhbGci..."
}
```

---

### Chat Service — `http://localhost:5002`

All endpoints require `Authorization: Bearer <token>`.

#### `POST /api/v1/chat/new`

Creates a new one-to-one chat or returns the existing one.

Request:

```json
{
  "otherUserId": "64abc..."
}
```

Response:

```json
{
  "message": "New Chat created",
  "chatId": "64xyz..."
}
```

#### `GET /api/v1/chat/all`

Returns all chats for the authenticated user, sorted by most recent, with unseen message counts and the other user's profile data.

Response:

```json
{
  "chats": [
    {
      "user": { "_id": "...", "name": "Alice", "email": "..." },
      "chat": {
        "_id": "...",
        "latestMessage": { "text": "Hey!", "sender": "..." },
        "unseenCount": 3,
        "updatedAt": "..."
      }
    }
  ]
}
```

#### `POST /api/v1/message`

Sends a message (text, image, or both). Accepts `multipart/form-data`.

Form fields:

| Field    | Type   | Required                |
| -------- | ------ | ----------------------- |
| `chatId` | string | ✅ Yes                  |
| `text`   | string | ⚠️ Required if no image |
| `image`  | file   | ⚠️ Required if no text  |

Response:

```json
{
  "message": {
    "_id": "...",
    "chatId": "...",
    "sender": "...",
    "text": "Hello!",
    "messageType": "text",
    "seen": false,
    "createdAt": "..."
  },
  "sender": "64abc..."
}
```

#### `GET /api/v1/message/:chatId`

Returns all messages for a chat, marks all unread messages as seen, and returns the other user's profile.

Response:

```json
{
  "messages": [ { "_id": "...", "text": "...", "seen": true } ],
  "user": { "_id": "...", "name": "Alice", "email": "..." }
}
```

---
