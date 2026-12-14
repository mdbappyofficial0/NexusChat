# NexusChat — Production-Ready WhatsApp Web Full-Stack Application

## Architecture Overview
- **Backend**: Node.js + Express + Socket.IO (`server/index.js`, `server/socket.js`)
- **Database**: PostgreSQL with GIN full-text search indexes and TTL cleanup (`db/schema.sql`)
- **Storage**: Persistent disk/S3-compatible upload bucket (`server/routes/media.js`, up to 2GB)
- **Real-Time Audio/Video**: WebRTC `RTCPeerConnection` with STUN/TURN & Guest Waiting Room (`public/js/webrtc.js`)
- **E2EE Cryptography**: Web Crypto API ECDH P-256 + AES-GCM-256 (`public/js/crypto.js`)
- **Voice Notes**: `MediaRecorder` API + Web Speech API transcription (`public/js/recorder.js`)

## Step-by-Step Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Configure environment**:
   ```bash
   cp .env.example .env
   # Update DATABASE_URL, JWT_SECRET, and optional STUN/TURN & AI_API_KEY
   ```

3. **Create & migrate PostgreSQL database**:
   ```bash
   createdb nexuschat
   npm run db:migrate
   ```

4. **Run the application**:
   ```bash
   # Development
   npm run dev

   # Production
   npm start
   ```

5. Open `http://localhost:3000` in two browser windows/profiles, register two accounts, and test real-time E2EE messaging, file uploads, voice notes, WebRTC video calls, and privacy locks end-to-end.
