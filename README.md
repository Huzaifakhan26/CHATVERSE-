<div align="center">

<br />

```
 ██████╗██╗  ██╗ █████╗ ████████╗███████╗██████╗ ██╗  ██╗███████╗██████╗ ███████╗
██╔════╝██║  ██║██╔══██╗╚══██╔══╝██╔════╝██╔══██╗██║  ██║██╔════╝██╔══██╗██╔════╝
██║     ███████║███████║   ██║   ███████╗██████╔╝███████║█████╗  ██████╔╝█████╗  
██║     ██╔══██║██╔══██║   ██║   ╚════██║██╔═══╝ ██╔══██║██╔══╝  ██╔══██╗██╔══╝  
╚██████╗██║  ██║██║  ██║   ██║   ███████║██║     ██║  ██║███████╗██║  ██║███████╗
 ╚═════╝╚═╝  ╚═╝╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝     ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚══════╝
```

**Real-time one-to-one chat. Built from scratch on the MERN stack.**

<br />

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-4.x-010101?style=for-the-badge&logo=socket.io&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Auth-FB015B?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

<br />

</div>

---

## ✦ What is this?

**ChatSphere** is a full-stack, real-time messaging application built entirely from scratch — no third-party chat SDKs, no external messaging services. Every line of server code, every socket event, every auth check, and every pixel of UI is yours to own, modify, and deploy.

Messages arrive **instantly** via a persistent Socket.io connection. Presence (online/offline) and typing indicators update live for every connected user. The whole thing runs on a dead-simple two-collection MongoDB schema and a single Express server.

---

## ✦ Feature list

| | Feature |
|---|---|
| 💬 | **Real-time one-to-one messaging** — messages pushed via Socket.io, no polling |
| 🟢 | **Live online/offline presence** — green dot updates the moment someone connects or disconnects |
| ✍️ | **Typing indicators** — "typing..." appears while the other person is writing |
| 🔐 | **JWT authentication** — httpOnly cookie + Bearer header fallback, bcrypt password hashing |
| 🔍 | **User search** — filter the sidebar by username instantly |
| 🖼️ | **Auto-generated avatars** — unique avatar per username via DiceBear, no uploads needed |
| 📱 | **Responsive layout** — collapses to a clean single-pane mobile view |
| 🌑 | **Dark theme** — deep ink palette, Fraunces serif wordmark, JetBrains Mono timestamps |

---

## ✦ Tech stack

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   Browser (React + Vite)                                │
│   ├── React Router DOM  — client-side routing           │
│   ├── Axios             — REST calls with JWT header    │
│   ├── Socket.io-client  — live events channel           │
│   └── react-hot-toast   — toast notifications           │
│                         │                               │
│                    HTTP + WS                            │
│                         │                               │
│   Express Server (Node.js)                              │
│   ├── express           — REST API + route handling     │
│   ├── socket.io         — WebSocket event bus           │
│   ├── mongoose          — MongoDB ODM                   │
│   ├── jsonwebtoken      — sign & verify JWTs            │
│   ├── bcryptjs          — password hashing              │
│   ├── cookie-parser     — read auth cookie              │
│   └── cors / dotenv     — config & cross-origin         │
│                         │                               │
│   MongoDB (Atlas or local)                              │
│   ├── users collection                                  │
│   └── messages collection                               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## ✦ Project structure

```
mern-chat-app/
│
├── backend/
│   ├── config/
│   │   └── db.js                 # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js     # register · login · logout · getMe
│   │   ├── userController.js     # list all other users
│   │   └── messageController.js  # send · fetch history + socket emit
│   ├── middleware/
│   │   └── auth.js               # JWT protect middleware
│   ├── models/
│   │   ├── User.js               # username · email · password · avatar
│   │   └── Message.js            # senderId · receiverId · message
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   └── messageRoutes.js
│   ├── socket/
│   │   └── socket.js             # presence map · typing events
│   ├── server.js                 # entry point — Express + Socket.io
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   └── axios.js          # base URL + auth interceptor
│   │   ├── context/
│   │   │   ├── AuthContext.jsx   # auth state + register/login/logout
│   │   │   └── SocketContext.jsx # socket connection + online users
│   │   ├── components/
│   │   │   ├── Sidebar.jsx       # user list + search + logout
│   │   │   ├── ChatWindow.jsx    # message history + typing indicator
│   │   │   ├── MessageInput.jsx  # send box + typing emit
│   │   │   ├── UserCard.jsx      # avatar · name · presence dot
│   │   │   └── ProtectedRoute.jsx
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   └── Chat.jsx
│   │   ├── utils/
│   │   │   └── formatTime.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css             # full dark design system
│   ├── index.html
│   ├── vite.config.js
│   ├── .env.example
│   └── package.json
│
├── DEPLOYMENT.md
├── .gitignore
└── README.md
```

---

## ✦ API reference

### Auth — `/api/auth`

| Method | Route | Body | Auth | Returns |
|---|---|---|---|---|
| `POST` | `/register` | `{ username, email, password }` | ✗ | user object + JWT |
| `POST` | `/login` | `{ email, password }` | ✗ | user object + JWT |
| `POST` | `/logout` | — | ✗ | success message |
| `GET` | `/me` | — | ✔ | logged-in user profile |

### Users — `/api/users`

| Method | Route | Auth | Returns |
|---|---|---|---|
| `GET` | `/` | ✔ | All users except yourself |

### Messages — `/api/messages`

| Method | Route | Auth | Returns |
|---|---|---|---|
| `GET` | `/:userId` | ✔ | Conversation history with that user, sorted oldest → newest |
| `POST` | `/send/:userId` | ✔ | Saves message to DB + emits `newMessage` socket event to recipient |

---

## ✦ Socket.io events

```
CLIENT                          SERVER                         RECIPIENT
  │                               │                               │
  │──── addUser(userId) ─────────▶│                               │
  │◀─── getOnlineUsers([...]) ────│──── getOnlineUsers([...]) ───▶│
  │                               │                               │
  │──── typing({receiverId}) ────▶│──── typing({senderId}) ──────▶│
  │──── stopTyping({receiverId}) ─▶│──── stopTyping({senderId}) ──▶│
  │                               │                               │
  │  [POST /api/messages/send]    │                               │
  │──────────────────────────────▶│──── newMessage({...}) ───────▶│
  │                               │                               │
  │──── disconnect ──────────────▶│                               │
  │◀─── getOnlineUsers([...]) ────│──── getOnlineUsers([...]) ───▶│
```

---

## ✦ Getting started (local)

### Prerequisites

- **Node.js 18+** — verify with `node -v`
- **MongoDB** — local install, or a free [Atlas](https://www.mongodb.com/cloud/atlas) cluster

### 1. Clone

```bash
git clone https://github.com/YOUR_USERNAME/mern-chat-app.git
cd mern-chat-app
```

### 2. Backend

```bash
cd backend
npm install
cp .env.example .env
```

Edit `.env`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/mern-chat-app
JWT_SECRET=your_super_secret_key_here
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

```bash
npm run dev
# Server running on http://localhost:5000
```

### 3. Frontend

```bash
# new terminal
cd frontend
npm install
cp .env.example .env
```

`.env` defaults are already correct for local dev:

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

```bash
npm run dev
# App running on http://localhost:5173
```

### 4. Test

Open `http://localhost:5173` — register two accounts in two separate browser windows (use incognito for the second), click each other's name, and chat live.

---

## ✦ Deployment

Full step-by-step instructions live in [DEPLOYMENT.md](./DEPLOYMENT.md).

**Short version:**

| Piece | Host | Notes |
|---|---|---|
| Database | [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) | Free M0 cluster |
| Backend | [Render](https://render.com) | Supports persistent WebSockets |
| Frontend | [Vercel](https://vercel.com) | Instant Vite deploy |

> ⚠️ **Do not deploy the backend to Vercel.** Vercel's serverless functions time out — Socket.io requires a long-lived persistent connection. Use Render, Railway, or Fly.io.

**Environment variables to update for production:**

```
# backend (.env on Render)
MONGO_URI=mongodb+srv://...atlas connection string...
JWT_SECRET=your_secret
CLIENT_URL=https://your-app.vercel.app
NODE_ENV=production

# frontend (.env on Vercel)
VITE_API_URL=https://your-backend.onrender.com/api
VITE_SOCKET_URL=https://your-backend.onrender.com
```

---

## ✦ How auth works

```
Register/Login
     │
     ▼
Backend hashes password with bcrypt (salt rounds: 10)
     │
     ▼
JWT signed with JWT_SECRET (expires: 30 days)
     │
     ├──▶ Set as httpOnly cookie (secure + sameSite=None in production)
     └──▶ Returned in JSON response body
              │
              ▼
         Frontend stores JWT in localStorage
              │
              ▼
         Axios interceptor attaches it as
         Authorization: Bearer <token> on every request
              │
              ▼
         Backend `protect` middleware verifies it
         and attaches req.user to the request
```

---

## ✦ Common issues

| Problem | Fix |
|---|---|
| `MongooseServerSelectionError` | MongoDB isn't running, or `MONGO_URI` is wrong. Start `mongod` locally, or check your Atlas string and that your IP is allow-listed. |
| Messages not appearing in real time | Make sure both users are logged in. Check browser console for Socket.io errors. Ensure `VITE_SOCKET_URL` points at the correct backend. |
| CORS errors in the browser | `CLIENT_URL` in the backend env must exactly match the frontend's URL — no trailing slash. |
| Login doesn't persist on Render deploy | Check that `NODE_ENV=production` is set — this switches the cookie to `sameSite: none` + `secure: true` which is required cross-domain. |
| `EADDRINUSE` on port 5000 or 5173 | Something else is using that port. Kill it or change `PORT` in `.env` and update `VITE_API_URL` to match. |

---

## ✦ License

MIT — do whatever you want with it.

---

<div align="center">

Built with the MERN stack · Socket.io · JWT · Love

⭐ Star this repo if it helped you

</div>
