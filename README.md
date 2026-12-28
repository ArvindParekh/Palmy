# Palmy

Never write the same email, message, or document twice!

Palmy turns repetitive text into reusable templates with `{{variables}}` that adapt to each situation. Store personal templates in folders, generate drafts with AI, and browse community templates.

## Tech stack

- Next.js 15 (App Router) + React 19 + TypeScript
- Postgres via Prisma (client output: `src/generated/prisma`, gitignored)
- better-auth (email/password + Google)
- Vercel AI SDK + Google Gemini (`gemini-2.0-flash`)
- Tailwind CSS v4 + shadcn/ui (New York, zinc)
- Package manager: **pnpm** (lockfile is `pnpm-lock.yaml`)

There is **no test script** in `package.json`. `@prisma/client` is a **devDependency**; runtime imports go through the generated client. `@ai-sdk/react` is listed but never imported (live AI uses `ai` + `@ai-sdk/google` in `src/actions/ai.ts`).

These docs are verified against `main` at `6c6b09c` (last product commit: `www.palmy.pro` on `trustedOrigins`). No app code has landed since then. Re-checked 2026-12-28.

## Documentation

| Doc | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) | Routes, data model, auth, nav, cache, fonts, ID scoping, loading UI, adding a route |
| [Server actions](docs/server-actions.md) | Public mutations, HTTP auth handler, Zod catalog, read helpers |
| [Workflows](docs/workflows.md) | Create/use templates, Lab save, settings, profile |
| [Editor AI](docs/editor-ai.md) | Generation, selection rewrite, performance analysis |
| [Onboarding](docs/onboarding.md) | Multi-page tour, DB flag, URL continuation |
| [Community](docs/community.md) | Share, upvote, fork stub, feed filters, leaderboard |
| [Troubleshooting](docs/troubleshooting.md) | Setup, env, ops runbooks, and pitfalls |

`mvp.md` is a historical v0.dev design prompt, not a description of the current app. `plan.tldr` is likewise historical planning notes. The live dashboard is Quick Start + optional Recently Edited — there is no stats row, community spotlight, or header “New Template” button. There is no `error.tsx`, `not-found.tsx`, or `global-error.tsx`; folder-detail failures are an in-page “Error” heading, and `notFound()` uses Next’s default 404.

## Prerequisites

- Node.js 20+
- pnpm
- A Postgres database (local or hosted). Prisma expects both `DATABASE_URL` and `DIRECT_URL`.

## Environment variables

Create a `.env` file in the repo root. `.gitignore` matches `.env*`, so `.env.example` cannot be committed.

```bash
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/palmy"
DIRECT_URL="postgresql://USER:PASSWORD@HOST:5432/palmy"
BETTER_AUTH_URL="http://localhost:3000"
BETTER_AUTH_SECRET="replace-with-a-long-random-string"
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
GOOGLE_GENERATIVE_AI_API_KEY=""
```

For a single local Postgres, set `DATABASE_URL` and `DIRECT_URL` to the same string.

| Variable | Used by | Notes |
| --- | --- | --- |
| `DATABASE_URL` | Prisma | Pooled connection string |
| `DIRECT_URL` | Prisma | Direct connection for migrations |
| `BETTER_AUTH_URL` | `src/lib/auth-client.ts` | App source only passes this as the **client** `baseURL`. `src/lib/auth.ts` does not set a server `baseURL`; the better-auth server library still reads this env at runtime |
| `BETTER_AUTH_SECRET` | better-auth | Required by the library at runtime; not referenced in app source |
| `GOOGLE_CLIENT_ID` | `src/lib/auth.ts` | Cast with `as string`; an empty value does not fail at config load |
| `GOOGLE_CLIENT_SECRET` | `src/lib/auth.ts` | Same as above |
| `GOOGLE_GENERATIVE_AI_API_KEY` | `@ai-sdk/google` | Read by the SDK, not by app code |

Trusted auth origins are hardcoded in `src/lib/auth.ts`: `http://localhost:3000`, `https://palmy.pro`, and `https://www.palmy.pro`. Add a new origin there if you serve the app from another host.

For local Google sign-in, add `http://localhost:3000` as an authorized JavaScript origin and `http://localhost:3000/api/auth/callback/google` as an authorized redirect URI in Google Cloud Console. Production must list both `https://palmy.pro` and `https://www.palmy.pro` the same way.

There is **no** `middleware.ts`. Signed-in product routes under `src/app/(main)/` redirect to `/` when `auth.api.getSession()` is empty. `/`, `/auth/*`, and `/api/auth/*` sit outside that layout. Lab’s extra `redirect("/auth/login")` only runs when a session exists without `user.id` — a missing session never reaches that page.

## Getting started

```bash
pnpm install
pnpm exec prisma migrate deploy
pnpm dev
```

`pnpm install` runs `prisma generate` via the `postinstall` script. The generated client lives in `src/generated/prisma` (gitignored). If server imports of `@/generated/prisma` fail after a fresh clone, run `pnpm exec prisma generate` again.

Open [http://localhost:3000](http://localhost:3000). `/` always renders the landing page (`loggedIn` swaps header, hero, and the bottom CTA section; the “Be an Early User” mid-page button is logged-out only; the footer is logo + Palmy + copyright, with no CTAs). Pricing: only **Beta Access** (`available: true`) links to `/auth/sign-up`, even when signed in; Pro and Team are disabled “Coming Soon” buttons. The hero animation (`HeroShowcase`) is a CLI mock, not a real command. Signed-in product routes live under `src/app/(main)/` and redirect to `/` when there is no session.

Body copy is styled as Satoshi Variable in CSS, but **no Satoshi font files ship in the repo** — the browser falls back to `system-ui`. See [architecture.md](docs/architecture.md#fonts-and-css).

## First-hour pitfalls

| Symptom | Cause |
| --- | --- |
| New template Save toasts “No changes to save” | Dirty check compares against SSR `Untitled` + empty body. Type something first. |
| Editor Save toasts “Failed to save template” | The editor **ignores** `result.message`. Unique `(folderId, title)` collisions look the same as other failures. |
| New Folder fails right after login | `NewFolderDialog` does not wait for `authClient.useSession()` (`isPending` is unused). |
| Shared post has no `{{variables}}` in the DB | Share copies variable **rows** from a selected personal template; it does not parse the textarea. |
| Share toasts an error and the dialog vanishes | `ShareTemplateDialog` always closes after `onTemplateShare` returns. Failures are `{ success: false }`, not throws. |
| “Save Changes” on tags is disabled | `AddTagsDialog` requires the list to differ from `existingTags`. Wiping tags means removing every chip first. |

Full runbooks: [troubleshooting.md](docs/troubleshooting.md).

## Scripts

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Next.js dev server |
| `pnpm build` | Production build (`next.config.ts` currently ignores TS and ESLint errors) |
| `pnpm start` | Serve the production build |
| `pnpm lint` | ESLint (`eslint.config.mjs` extends `next/core-web-vitals` + `next/typescript`) |
| `pnpm exec prisma generate` | Regenerate `src/generated/prisma` (also runs on `pnpm install`) |
| `pnpm exec prisma migrate dev` | Create/apply migrations locally |
| `pnpm exec prisma studio` | Inspect the database |

There is no `pnpm test`. Tailwind v4 is configured in `src/app/globals.css` (no `tailwind.config.js`); `tsconfig.json` still lists that missing file in `include`.

## Project layout

```
docs/               Engineering docs (architecture, actions, workflows, …)
src/app/(main)/     Authenticated app (dashboard, palmlets, lab, community, …)
src/app/auth/       better-auth UI routes (`/auth/[pathname]`)
src/app/api/auth/   better-auth HTTP handler
src/actions/        Server actions (palmlets, folders, community, AI, user)
src/lib/data/       Read helpers used by server components
src/lib/auth.ts     better-auth server config
src/lib/db.ts       Prisma singleton
src/zod/            Zod schemas (palmlet, community, user, AI analysis)
prisma/schema.prisma
prisma/migrations/  Apply with `prisma migrate deploy`
```
