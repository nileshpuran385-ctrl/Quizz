# Quizz — Full-Stack Live Quiz & Assessment Platform

A full-stack quiz, live test, and assessment platform built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **MongoDB**, **Redis**, **BullMQ**, **Socket.IO**, and **Google Gemini AI**.

---

## Features

- **Role-Based Authentication & Batches**: NextAuth.js credentials auth with `user` and `admin` roles, student roll numbers, and batch management.
- **Test & Question Management**:
  - Create and edit tests with configurable duration, sections, release policies (`after_grading`, `immediate_after_expiry`, `embargo`), and batch assignments.
  - Supports `mcq`, `multi-mcq`, `integer`, and `short` question types with per-question marks, negative marking, optional per-question time limits, Markdown + KaTeX math rendering, and Cloudinary image uploads.
- **Document Parsing & AI Generation**:
  - Import questions from **DOCX** (`mammoth`) and **PDF** (`pdf-parse` / `pdfjs-dist` + Gemini) files, or download a template.
  - Generate questions with Google Gemini (`/api/tests/[id]/generate-ai`) and provide AI-powered answer explanations (`/api/ai/explain`).
- **Real-Time Live Test Sessions**:
  - Custom HTTP + **Socket.IO** server (`src/server.ts`, path `/api/socket`) backed by **Redis Pub/Sub** (`test-control`) for synchronized live sessions, live participant room counts, and admin session controls.
- **Proctoring & Anti-Cheat**:
  - Client-side violation tracking synced with Redis (`/api/attempts/[id]/violation`, configurable via `NEXT_PUBLIC_MAX_WARNINGS`).
  - Webcam face verification/detection powered by `@mediapipe/face_detection` and `@mediapipe/camera_utils`.
- **Background Queues & Auto-Grading**:
  - **BullMQ** queues for asynchronous test grading/expiry (`grading-queue`) and queued PDF parsing (`pdf-parse-queue`).
  - Auto-starts workers in Node.js via `src/instrumentation.ts` in development, with a standalone worker entry point (`scripts/start-worker.ts`) for separate-process deployments.

---

## Tech Stack

- **Frontend**: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Radix UI / shadcn/ui, TanStack React Query, Zustand, `react-markdown`, `katex`
- **Real-Time**: Socket.IO (`4.x`) + Redis Pub/Sub (`ioredis`)
- **Backend & Auth**: Next.js Route Handlers, Custom Node HTTP Server (`src/server.ts`), NextAuth.js (`4.x`)
- **Database & Queue**: MongoDB (Mongoose), Redis, BullMQ
- **AI & Parsing**: Google Generative AI (`@google/generative-ai`), `mammoth`, `pdf-parse`, `pdfjs-dist`

---

## Prerequisites

- **Node.js** 20+
- **Docker & Docker Compose** (for MongoDB and Redis, or full containerized stack)

---

## Local Development Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Start MongoDB and Redis**:
   ```bash
   docker compose up -d mongo redis
   ```

3. **Configure environment variables**:
   Create a `.env.local` file in the project root:
   ```env
   # Database & Redis
   MONGODB_URI=mongodb://localhost:27017/quizzapp
   REDIS_URL=redis://localhost:6379

   # NextAuth.js
   NEXTAUTH_SECRET=your-secret-key
   NEXTAUTH_URL=http://localhost:3000

   # Google Gemini AI
   GOOGLE_API_KEY=your-gemini-api-key

   # Optional: Cloudinary (for question/option image uploads)
   CLOUDINARY_CLOUD_NAME=
   CLOUDINARY_API_KEY=
   CLOUDINARY_API_SECRET=
   NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=

   # Optional: Anti-Cheat & Workers
   NEXT_PUBLIC_MAX_WARNINGS=15
   GRADING_WORKER_CONCURRENCY=5
   PDF_PARSE_QUEUE_ENABLED=false
   PDF_PARSE_WORKER_CONCURRENCY=2
   PDF_PARSE_WAIT_MS=20000
   ```

4. **Run the development server** (starts Next.js + Socket.IO custom server via `tsx`):
   ```bash
   npm run dev
   ```

   *(Optional)* To run only the standard Next.js dev server without the custom Socket.IO server:
   ```bash
   npm run dev:next
   ```

   *(Optional)* To run the BullMQ workers as a standalone process:
   ```bash
   npx tsx scripts/start-worker.ts
   ```

---

## Docker Deployment

The repository includes a multi-stage `Dockerfile` and `docker-compose.yml` defining the `app`, `mongo`, and `redis` services:

```bash
docker compose up -d
```

---

## Key Routes

- `/` — Landing page
- `/login`, `/signup` — User authentication
- `/dashboard` — Student dashboard & available tests
- `/test/[id]/start`, `/test/[id]`, `/test/[id]/result` — Pre-test verification, active test player, and results
- `/admin` — Admin dashboard
- `/admin/tests/create` — Create a new test
- `/admin/tests/[id]/edit` — Edit test & questions
- `/admin/tests/[id]/upload` — Upload DOCX/PDF questions
- `/admin/tests/[id]/live` — Live test session controller
- `/admin/tests/[id]/results` — Test results overview
- `/admin/grading` — Manual grading queue

---

## Project Structure

```text
├── Dockerfile
├── docker-compose.yml
├── scripts/
│   └── start-worker.ts      # Standalone BullMQ worker entrypoint
└── src/
    ├── server.ts            # Custom HTTP + Socket.IO server
    ├── instrumentation.ts   # Registers BullMQ workers on Node startup
    ├── middleware.ts
    ├── app/                 # App Router pages & API routes
    ├── components/          # UI components, navbar, providers
    ├── hooks/               # React Query hooks, Socket.IO, anti-cheat, face detection
    ├── lib/                 # Auth, DB models, grading, parser, PDF extraction, Redis & BullMQ
    ├── stores/              # Zustand store (testStore)
    └── types/               # TypeScript declarations
```
