# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Telegram bot**: node-telegram-bot-api (polling mode)
- **AI**: Gemini 2.5 Flash via Replit AI Integrations

## Telegram Bot: «Живое Слово» (LinguoMentor AI)

A lingo-therapy Telegram bot for students preparing for exams (ENT).
The bot analyzes speech patterns for stress markers and guides users to rewrite them.

### Secrets required
- `TELEGRAM_BOT_TOKEN` — from @BotFather
- `AI_INTEGRATIONS_GEMINI_BASE_URL` — auto-provisioned by Replit
- `AI_INTEGRATIONS_GEMINI_API_KEY` — auto-provisioned by Replit

### Bot modules
1. **Semantic Deconstruction** (Лексика) — finds and replaces catastrophic/destructive words
2. **Morphological Activation** (Грамматика) — rewrites passive/impersonal to active voice with "Я"
3. **Stylistic Convergence** (Стилистика) — planned for future extension
4. **Genre Reconstruction** (Литературоведение) — genre mask: Basnya / Epic / Official Report

### Bot files
- `artifacts/api-server/src/bot/index.ts` — main bot logic, state machine
- `artifacts/api-server/src/bot/gemini.ts` — Gemini AI prompt functions

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server + Telegram bot locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
