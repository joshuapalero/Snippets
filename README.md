# Snippets Vault

A private, multi-user code snippet manager built to store, organize, and browse reusable code blocks with OAuth authentication, strict per-user isolation, and Prism syntax highlighting.

---

## Why This Project Exists

Useful commands, configuration templates, and helper functions easily get scattered across local scratchpads, chat threads, and untitled gists. Snippets Vault brings them into a single fast, authenticated workspace where every developer's saved snippets stay strictly scoped to their own account.

---

## How It Keeps Snippets Organized & Secure

### 1. Multi-Provider OAuth & Protected Routes
- Uses **Better Auth** with the Drizzle PostgreSQL adapter (`user`, `session`, `account`, and `verification` tables) for **GitHub**, **Google**, and **Facebook** sign-in.
- Gates private routes with Next.js 16 `src/proxy.ts`, redirecting unauthenticated requests for `/dashboard` and `/create` back to `/sign-in`.

### 2. Server-Validated Actions & Tenant Isolation
- Snippet creation (`createSnippet`), listing (`getSnippets`), and deletion (`deleteSnippet`) run as **Next.js Server Actions** that verify the active session with `auth.api.getSession()`.
- Validates incoming snippet fields (`title`, `code`, `language`) on both client and server with **Zod** (`snippetSchema`).
- Scopes every database read and delete to `snippets.userId === session.user.id` in Neon PostgreSQL so users can never view or remove another user's snippets.

### 3. Readable Code Display & Fast Authoring
- Renders saved snippets with `react-syntax-highlighter` using the Prism `atomDark` theme.
- Pairs React Hook Form + Zod validation with instant toast feedback via Sonner.
- Revalidates `/dashboard` immediately after every create or delete mutation.

---

## Technology Stack

- **Web App:** Next.js 16 (App Router & Server Actions), React 19 (React Compiler), TypeScript, Tailwind CSS v4, shadcn / Base UI & Radix UI, Lucide Icons, Sonner
- **Auth & Data:** Better Auth (GitHub, Google, Facebook OAuth), Drizzle ORM, Neon Serverless PostgreSQL
- **State, Forms & Code Rendering:** TanStack Query, Zustand, React Hook Form, Zod, `react-syntax-highlighter` (Prism `atomDark`)
- **Hosting:** Vercel

---

## Live Demo

Visit [snippets-ebon-two.vercel.app](https://snippets-ebon-two.vercel.app)
