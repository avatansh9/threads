# Threads Clone — Redesigned (Next.js 15+)

> A production-ready, Figma-driven Threads clone built with Next.js 15+, featuring nested deep comments, community management, real-time search, notifications, and a polished UI system.

---

## 🤖 Introduction

Welcome to **Threads Clone — Redesigned**: a full-stack social platform inspired by Threads and rebuilt using modern web technologies. This repository is a complete starter kit for launching a community-first product with production-ready patterns, pixel-perfect Figma implementation, and scalable architecture.

- **Framework**: Next.js 15+ (App Router, layout route groups, SSR).  
- **Design**: Implemented from Figma with responsive, accessible components.  
- **Community**: Active Discord with 27k+ developers for help, quick feedback, and collaboration.

Join us: <https://discord.com/invite/n6EdbFJ>

---

## ⚙️ Tech Stack

| Layer | Technology | Why it matters |
|---|---:|---|
| Framework | **Next.js 15+** | App Router, edge-friendly SSR, and layout route groups for scalable routing. |
| Database | **MongoDB** | Flexible document model for nested threads & complex relations. |
| Auth | **Clerk** | Robust auth + social logins (Google, GitHub) and user management. |
| UI | **Shadcn UI + TailwindCSS** | Accessible, composable components and utility-first styling. |
| Forms | **React Hook Form + Zod** | Fast forms + runtime/type-safe validation. |
| Uploads | **UploadThing** | Secure and performant file uploads. |
| Realtime | Webhooks + Serverless APIs | Activity feeds, notifications, and live search hooks. |
| Language | **TypeScript** | End-to-end typing for reliability. |

---

## 🔋 Feature Highlights

### Core Social Experience
- **Authentication & Profiles** — Email/password + OAuth, profile editing, avatars and bios.
- **Create Threads** — Rich posting experience with media attachments.
- **Nested Commenting** — Infinite-depth comments (threaded conversations with efficient fetching).
- **Thread Moderation** — Pin, lock, delete and moderate threads and comments.
- **Likes & Reactions** — Per-post and per-comment reaction system.

### Community & Discovery
- **Communities** — Create public/private communities; invite users using customizable email templates.
- **Role Management** — Members, moderators, and admins with role-based permissions.
- **Community-only Threads** — Admin-only or members-only posts for private conversations.
- **Search with Pagination** — User and community search with server-side pagination and real-time suggestions.

### Notifications & Real-Time
- **Activity Feed** — Notifications for replies, mentions, invites, and moderation actions.
- **Real-Time Events** — Webhooks and lightweight serverless listeners keep clients in sync.
- **Live Search** — Typing-aware search with instant results powered by optimized indices.

### Performance & DX
- **SSR + Edge** — SEO-friendly pages with SSR and edge functions where appropriate.
- **Modular Architecture** — Reusable UI primitives, feature modules and clean service layers.
- **Secure APIs** — Middleware, RBAC, rate limiting patterns and token validation.
- **Upload Optimizations** — Client-side validations and resumable uploads via UploadThing.

---

## 💡 Architecture Overview

- **Frontend**: Next.js (App Router) + Shadcn UI + Tailwind + React Query (or SWR) for client state.
- **Backend**: Serverless API routes (Next.js Functions) connecting to MongoDB Atlas.
- **Auth**: Clerk handles session tokens and user metadata.
- **Realtime**: Webhooks forward events to a job processor (e.g., serverless function) and notify users via push or SSE.
- **File Storage**: UploadThing for signed uploads then references stored in DB.

> Pattern: keep business logic in small, testable service modules — controllers/handlers call services which talk to DB & external APIs.

---

## 🛠 Local Setup (Quick Start)

1. Clone the repo
```bash
git clone <repo-url>
cd threads-clone
