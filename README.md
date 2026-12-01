# YourTube 2.0

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase&logoColor=black)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Realtime-010101?logo=socketdotio&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-PeerJS-333333?logo=webrtc&logoColor=white)

A full-stack, feature-rich YouTube-inspired platform built with **Next.js**, **Express**, **MongoDB Atlas**, **Firebase Authentication**, **Cloudinary**, **Socket.IO**, and **WebRTC**.

YourTube 2.0 goes beyond a basic video-sharing clone: it includes server-verified authentication, premium subscriptions with Razorpay, plan-based downloads, watch progress/resume, multi-language comment moderation, and a realtime Watch Party experience with synchronized playback and in-app video calls.

**Live Demo:** [yourtube-zeta.vercel.app](https://yourtube-zeta.vercel.app/)

> Built as an internship project implementing 6 mentor-defined product tasks — designed, developed, hardened, and documented end to end.

---

## Table of Contents

- [Highlights](#highlights)
- [Tech Stack](#tech-stack)
- [Core Features](#core-features)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [API Overview](#api-overview)
- [Realtime / Watch Party Notes](#realtime--watch-party-notes)
- [Deployment Notes](#deployment-notes)
- [Security Notes](#security-notes)
- [Known Notes](#known-notes)
- [Contributing / Development Workflow](#contributing--development-workflow)
- [Acknowledgements](#acknowledgements)

---

## Highlights

| Area | What it includes |
|---|---|
| **Secure Auth** | Firebase Google Sign-In & Email/Password, server-side Firebase ID token verification, email verification gates, OTP for new location/device |
| **Video Experience** | Cloudinary direct signed uploads, custom player controls, keyboard/mobile gestures, thumbnails, descriptions, next-video flow |
| **Monetization** | Razorpay plans (Free/Bronze/Silver/Gold), server-side entitlement checks, premium content gating, invoice emails |
| **Smart Limits** | Plan-based daily download quotas, download history, effective-plan expiry handling |
| **Personalization** | Watch progress/resume, thumbnail progress bars, IST auto-theme + manual override, channel/profile customization |
| **Community** | Comments with like/dislike/report, moderation/abuse filtering, translation, location opt-in, owner review panel |
| **Realtime Watch Party** | Invite-code rooms, host-authoritative sync, chat, host migration/reclaim, WebRTC mic/cam/screen share, host-only local recording |

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16 (Pages Router), React 19, TypeScript |
| **Styling/UI** | Tailwind CSS v4, Radix UI primitives, shadcn-style UI components, Lucide icons, Sonner |
| **Backend** | Node.js, Express 5, ES Modules |
| **Database** | MongoDB Atlas + Mongoose |
| **Authentication** | Firebase Auth (client) + Firebase Admin SDK (server token verification) |
| **Media Storage** | Cloudinary (signed direct uploads, asset cleanup) |
| **Payments** | Razorpay Orders + signature verification |
| **Email** | Brevo HTTP API (recommended) with SMTP fallback via Nodemailer |
| **Realtime** | Socket.IO (rooms/chat/playback sync), PeerJS/PeerServer (WebRTC signaling) |
| **Utilities** | Axios, date-fns, nanoid, google-translate-api-x |

---

## Core Features

### Video Platform
- Upload videos with metadata, premium flag, description, and thumbnail.
- Browse home feed, search videos, view channel pages, and watch videos with related content.
- Like/dislike videos, subscribe to channels, manage watch later, history, and library.
- Edit/delete your own videos and manage channel profile/banner/avatar.

### Plans, Payments & Access Control
- Plans: **Free**, **Bronze**, **Silver**, **Gold**.
- Razorpay checkout flow with server-side order creation and signature verification.
- Effective plan calculation handles expiry; expired paid plans fall back to Free entitlements.
- Premium video file URLs are withheld server-side for non-entitled viewers.

### Downloads
- Daily quota enforcement based on effective plan.
- Download status, history, and removal endpoints/UI.
- Client-side download trigger after server quota/record validation.

### Comments & Moderation
- Comment CRUD with owner/video-owner permissions.
- Like/dislike and report flows.
- Server-side moderation blocks abusive/spam/repeated-character content.
- Language detection and translation support.
- Video owner moderation panel for flagged comments (approve/remove).

### Watch Party (Realtime)
- Create/join rooms by invite code.
- Host-authoritative play/pause/seek sync with heartbeat drift correction.
- Realtime chat and participant presence.
- WebRTC call with mic/camera controls, screen sharing, and participant tiles.
- Host migration/reclaim support and position preservation across navigation.
- Host-only local recording of the mixed call composition.

---

## Architecture Overview

```text
Browser (Next.js / React)
  ├── Firebase Auth (ID token)
  ├── Axios -> Express API (/user, /video, /comment, /plan, ...)
  ├── Socket.IO client -> /socket.io (Watch Party control plane)
  └── PeerJS client -> /peer (WebRTC signaling)

Express Server (single HTTP server)
  ├── REST API routes + controllers
  ├── Firebase Admin token verification middleware
  ├── MongoDB Atlas via Mongoose models
  ├── Cloudinary signed upload params + asset cleanup
  ├── Razorpay order/verification + invoice email
  ├── Socket.IO server (same port)
  └── PeerServer mounted at /peer (same port)
```

**Design notes:**
- Protected routes derive identity from verified Firebase tokens; client-supplied IDs are not trusted for ownership.
- `NEXT_PUBLIC_*` frontend env vars are inlined at build time.
- PeerServer and Socket.IO share the same HTTP server; upgrade routing is carefully handled to avoid WebSocket conflicts.

---

## Project Structure

```text
you_tube2.0/
├── README.md
├── PROGRESS.md                      # Detailed task roadmap, architecture notes, daily log
├── requirements.txt                 # Mentor task requirements
├── postman/
│   └── YourTube.postman_collection.json
├── server/                          # Express backend
│   ├── index.js                     # App/server bootstrap, route mounting, Socket.IO + PeerServer
│   ├── controllers/                 # Route handlers/business logic
│   ├── routes/                      # Express routers
│   ├── middleware/                  # auth.js (requireToken/requireAuth/requireVerified/optionalAuth)
│   ├── Modals/                      # Mongoose models
│   ├── helpers/                     # cloudinary, email, plan, moderation, video serialization
│   ├── realtime/                    # watchparty.js, rooms.js, peer.js
│   ├── uploads/                     # Legacy local uploads (served statically)
│   ├── .env.example
│   └── package.json
└── yourtube/                        # Next.js frontend
    ├── src/
    │   ├── pages/                   # Pages Router routes
    │   ├── components/              # Feature/UI components
    │   ├── lib/                     # axios, firebase, auth context, hooks, utilities
    │   └── styles/                  # Global styles
    ├── next.config.ts
    ├── .env.example
    └── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** 18+ (recommended: latest LTS)
- **npm**
- **MongoDB Atlas** connection string (or compatible MongoDB deployment)
- **Firebase project** with Authentication enabled (Google and/or Email/Password)
- **Cloudinary account** (signed upload preset/folder configured)
- **Razorpay test keys** (for plan checkout testing)
- **Brevo API key** or SMTP credentials (for OTP/invoice emails)

### 1. Clone the repository

```bash
git clone https://github.com/rabiul-2004/you_tube2.0.git
cd you_tube2.0
```

### 2. Backend setup

```bash
cd server
npm install
cp .env.example .env
```

Fill in `server/.env` with your values (see [Environment Variables](#environment-variables)).

Start the backend:

```bash
npm start
```

The backend runs on `http://localhost:5000` by default.

> For a non-auto-restarting production-style run, use `node index.js`.

### 3. Frontend setup

Open a new terminal:

```bash
cd yourtube
npm install
cp .env.example .env.local
```

Fill in `yourtube/.env.local` with your values.

Start the frontend:

```bash
npm run dev
```

The frontend runs on `http://localhost:3000`.

> Use `npm run dev` as configured (`next dev --webpack`). Plain Turbopack dev can break Pages Router dynamic-route navigation in this project.

---

## Environment Variables

### Backend (`server/.env`)

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | API server port. Default: `5000`. |
| `DB_URL` | Yes | MongoDB connection string. |
| `RAZORPAY_KEY_ID` | For plans | Razorpay key ID (use test keys in development). |
| `RAZORPAY_KEY_SECRET` | For plans | Razorpay key secret. |
| `BREVO_API_KEY` | Recommended for email | Brevo v3 API key for OTP/invoice emails over HTTPS. |
| `MAIL_FROM` | Recommended for email | Verified sender, e.g. `YourTube <verified@sender.com>`. |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` | Optional fallback | SMTP fallback when `BREVO_API_KEY` is not set. |
| `FIREBASE_SERVICE_ACCOUNT` | Optional | Absolute path to Firebase service account JSON. Defaults to `server/firebase-service-account.json`. |
| `FIREBASE_SERVICE_ACCOUNT_BASE64` | Optional | Base64-encoded service account JSON; useful for deployment platforms. |
| `CLOUDINARY_CLOUD_NAME` | Yes for uploads | Cloudinary cloud name. |
| `CLOUDINARY_API_KEY` | Yes for uploads | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Yes for uploads | Cloudinary API secret. |
| `CLIENT_ORIGINS` | Recommended in prod | Comma-separated allowed Socket.IO origins. If empty, CORS reflects origin. |
| `ENABLE_PEER` | No | Set to `false` to disable PeerServer mounting. Default: enabled. |
| `OTP_SECRET` | Optional | Secret used by OTP hashing flow (configure a strong value outside local dev). |

### Frontend (`yourtube/.env.local`)

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_BACKEND_URL` | Recommended | Backend base URL, e.g. `http://localhost:5000`. Used by Axios and Watch Party socket/peer URL resolution. |
| `BACKEND_URL` | Optional fallback | Legacy/fallback backend URL; also exposed via `next.config.ts`. Prefer `NEXT_PUBLIC_BACKEND_URL`. |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Yes | Firebase web app config value. |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Yes | Firebase web app config value. |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Yes | Firebase web app config value. |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Yes | Firebase web app config value. |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | Yes | Firebase web app config value. |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | Yes | Firebase web app config value. |

> Firebase web config keys are public by design in frontend apps. **Do not commit** service account JSON, `.env`, or `.env.local`.

---

## Available Scripts

### Backend (`server/package.json`)

```bash
npm start   # Runs nodemon index.js
```

### Frontend (`yourtube/package.json`)

```bash
npm run dev     # Next.js dev server (webpack)
npm run build   # Production build
npm run start   # Production Next.js server
npm run lint    # Lint
```

---

## API Overview

Base URL (local): `http://localhost:5000`

| Prefix | Purpose | Auth Notes |
|---|---|---|
| `/user` | Login/sync, profile, OTP verification, theme | Token/auth/verified depending on endpoint |
| `/user/location` | Client location lookup helper | Public/helper endpoint |
| `/video` | Upload signature/upload, list, channel videos, edit/delete, get by ID | Mixed; mutating routes protected |
| `/like` | Like/dislike toggle, status, liked videos | Protected |
| `/history` | Watch history, view tracking | Protected/public view increment as implemented |
| `/watch` | Watch-later list/toggle/remove | Protected |
| `/comment` | Comment CRUD, like/dislike, report, translate, moderation | Mixed; mutating routes protected |
| `/plan` | Create order, verify payment, plan status | Protected |
| `/subscribe` | Subscribe toggle, subscribers/channels | Mixed |
| `/download` | Download status/history/record/delete | Protected |
| `/progress` | Watch progress save/get/list | Protected |
| `/uploads/*` | Legacy local static files | Public static |

For request/response details, see the route/controller implementations and `postman/YourTube.postman_collection.json`.

---

## Realtime / Watch Party Notes

- Socket.IO uses the same HTTP server as the REST API.
- PeerServer is mounted on the same server at `/peer`, which makes single-port deployment possible.
- `getDisplayMedia` (screen sharing) requires a secure context (HTTPS or localhost).
- WebRTC quality across networks depends on STUN/TURN availability and network constraints; STUN is configured.

---

## Deployment Notes

### Frontend (e.g., Vercel)
- Set root directory to `yourtube`.
- Configure frontend environment variables, especially `NEXT_PUBLIC_BACKEND_URL`.
- `NEXT_PUBLIC_*` values are build-time inlined. After changing them, redeploy with a clean build cache and hard-refresh the browser.

### Backend (e.g., Render)
- Set root directory to `server`.
- Use `node index.js` as the start command for production.
- Configure backend environment variables, including DB, Firebase, Cloudinary, Razorpay, and email provider.
- If deploying Firebase service account via env, use `FIREBASE_SERVICE_ACCOUNT_BASE64`.
- Ensure the deployed frontend origin is allowed by `CLIENT_ORIGINS` when needed.

### Post-deploy smoke checks
- `GET /` returns backend health response.
- Auth login/sync works from deployed frontend.
- Upload/signature flow works with Cloudinary.
- Razorpay test flow verifies and updates plan.
- OTP email/invoice email sends successfully.
- Watch Party connects to the deployed backend (`/socket.io`) and PeerServer (`/peer`).

---

## Security Notes

- Firebase ID tokens are verified on the server using Firebase Admin.
- Protected operations use server-derived identity; ownership checks do not trust client-supplied user IDs.
- Premium video `filepath` is withheld server-side unless the viewer is entitled or is the uploader.
- Cloudinary deletions are validated and scoped to the expected user prefix where applicable.
- OTP flow includes server-side device detection, hashed OTP storage, and attempt limiting.
- Do not commit `.env`, `.env.local`, Firebase service account files, or real API keys.

---

## Known Notes

- `README.md` is intended as a high-level public project overview; `PROGRESS.md` contains the detailed implementation log and architecture history.
- The repo contains legacy local upload support/static serving for older assets; new uploads are designed around Cloudinary.
- Watch Party rooms are in-memory; a server restart clears active room state.
- For local mobile/LAN testing, Firebase authorized domains may require a compatible domain setup (raw LAN IPs can break OAuth flows).

---

## Contributing / Development Workflow

- Make small, focused changes.
- Keep route/controller/model/frontend behavior in sync.
- Prefer server-side validation and authorization for sensitive operations.
- Run relevant checks before pushing:

```bash
# frontend
cd yourtube
npx tsc --noEmit
npm run build

# backend
cd server
node --check index.js
```

---

## Internship Task Coverage

| Mentor Task | Implementation |
|---|---|
| **Custom Video Player** | Custom controls, seek/volume/fullscreen, keyboard shortcuts, mobile gestures, loading/next-video flow |
| **Subscription Plans + Razorpay** | Free/Bronze/Silver/Gold plans, Razorpay checkout, server-side verification, premium gating, invoice email |
| **Controlled Video Downloads** | Plan-based daily quota, download status/history/remove, effective-plan enforcement |
| **Theme + OTP Security** | IST-based auto theme, manual profile override, OTP verification for new location/device |
| **Multi-language Comments + Moderation** | Like/dislike/report, abuse/spam filtering, translation, owner moderation panel |
| **Watch Party** | Realtime room sync, chat, host migration/reclaim, WebRTC call/screen share, host-only recording |

---

## Screenshots

### Home

![YourTube 2.0 home page](docs/screenshots/home.png)

---

## Acknowledgements

- Mentor-provided internship task requirements that shaped the feature roadmap.
- Open-source libraries and services: Next.js, Express, MongoDB, Firebase, Cloudinary, Razorpay, Socket.IO, PeerJS, Radix UI, Tailwind CSS, and others listed in package manifests.