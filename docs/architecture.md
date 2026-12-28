# Architecture

Palmy is a Next.js App Router app. Public marketing lives at `/`. Authenticated product routes sit in `src/app/(main)/` and share a collapsible sidebar layout.

## Request flow

```
Browser
  → src/app/(main)/layout.tsx   session via auth.api.getSession()
    → page.tsx                    server component, calls src/lib/data/* or actions
    → client components           mutations via "use server" actions
    → Prisma                      Postgres
```

There is **no** `middleware.ts`. Unauthenticated visits to `(main)` redirect to `/`. The layout then has a leftover `//TODO: auth check` — **no extra ownership or role check is implemented**. Lab additionally redirects to `/auth/login` if a session exists without `user.id` — that check is unreachable for a missing session because the layout already redirected. `/palmlets` renders “Please log in to view your folders.” instead of redirecting when `session.user.id` is missing after the layout check. `/`, `/auth/*`, and `/api/auth/*` are outside the session layout.

There is **no** `error.tsx`, `not-found.tsx`, or `global-error.tsx` anywhere in `src/app`. Folder-detail `success: false` is an **in-page** “Error” heading with “Back to Folders”, not a Next.js error boundary. Editor `notFound()` uses Next’s default 404 page. Uncaught throws elsewhere use the default overlay.

`AuthUIProvider` (`src/app/providers.tsx`) calls `router.refresh()` on `onSessionChange`, so RSC payloads (including landing `loggedIn`) re-fetch after sign-in/sign-out without a full reload. Google is the only social provider advertised to the auth UI (`social.providers: ["google"]`).

The `(main)` layout only checks that *some* session exists. Folder and palmlet **reads** (`getFolderInfo`, `getFolderPalmlets`, `getPalmlet`) look up by UUID and do **not** filter by `userId`. Any signed-in user who knows a folder or palmlet id can load that row. Mutations similarly trust client-supplied ids (see [server-actions.md](server-actions.md)). List helpers that take a `userId` (`getPalmletFolders`, `getRecentlyEditedPalmlets`, `getUserPalmlets`) do filter; `getUserPalmlets` is unused.

Failed **list** reads degrade to empty UI, not an error page: `/palmlets` and `/lab` use `foldersResult.success ? data : []`; community/leaderboard pass `data || []`. A thrown Prisma error therefore looks like “no folders / no posts”.

Each `(main)` route has a colocated `loading.tsx` (skeleton UI) used by Next.js while the server component resolves: dashboard, palmlets, folder, both editor pages, lab, community, leaderboard, settings, profile. `/` and `/auth/*` have none. The folder page also defines an unused `TemplatesLoadingSkeleton` and imports unused `Suspense` — the live skeleton is `src/app/(main)/palmlets/[folderNumber]/loading.tsx`.

Loading skeletons do not always match live data shape:

| Route | Skeleton vs live |
| --- | --- |
| Dashboard | Always paints a Recently Edited **section** (separator + **6** cards). Live query is `take: 3`, and the whole section is omitted when the list is empty or the helper’s catch omits `data` |
| Lab | Always paints a faded generated-template card and a disabled action-button skeleton. Live Lab shows that card **only after** generate (`generatedTemplate` is set); example chips show until then |
| `/palmlets` | Disabled search bar in the skeleton. Live folder-library search is commented out |

`<Toaster />` (sonner) is mounted **per page/component**, not in `(main)/layout.tsx`. Live mounts:

| Location | Notes |
| --- | --- |
| `src/app/auth/[pathname]/view.tsx` | `position="top-center"` + `richColors` |
| `/palmlets` page | Plus a **second** toaster inside `NewFolderDialog` |
| `TemplateList` | Folder detail (`/palmlets/[folderNumber]`) |
| Editor, Lab, Community page, Settings | One each |

Dashboard, leaderboard, and profile have none — toasts on those routes will not appear. `FolderCardWrapper` imports `Toaster` but does not render it; folder rename/delete toasts work because `/palmlets` already mounts one.

## Routes

| Path | Intent |
| --- | --- |
| `/` | Landing page. Always rendered; `loggedIn` swaps header, hero, and the bottom CTA section (`/dashboard` vs `/auth/sign-in` / `/auth/sign-up`). The mid-page “Be an Early User” button is **logged-out only**. The footer is logo + Palmy + copyright (no CTAs). A session check that would skip landing is commented out. Pricing: only Beta Access (`available: true`) links to `/auth/sign-up`, even when signed in; Pro/Team are disabled “Coming Soon” buttons. `HeroShowcase` is a CLI mock (`palmy create --from=…`) that is not a product command; its sample uses `{HiringManagerName}`, not `{{variables}}`. `src/app/page.tsx` is a server component that still imports unused `useState`. |
| `/auth/[pathname]` | better-auth UI (`AuthCard`) from `@daveyplate/better-auth-ui`. Paths come from `authViewPaths` (`generateStaticParams`). Landing uses `/auth/sign-in` and `/auth/sign-up`; Lab’s session-without-id redirect is `/auth/login`. This is the **correct** Next 15 `params` pattern (`Promise<{ pathname }>` + `await`); copy it when touching editor routes. |
| `/dashboard` | Quick-start cards (`<Link>`s to `/palmlets`, `/lab`, `/community`) + 3 most recently edited palmlets. **No** stats row, community spotlight, or header “New Template” (those exist only in `mvp.md` / unused `dashboard.tsx`). Hosts the **Take Tour** button (tour does not auto-start; a failed `getUserOnBoardingStatus` re-shows it). Live page is `src/app/(main)/dashboard/page.tsx`. |
| `/palmlets` | Folder grid. Create/rename/delete folders. Folder search UI is commented out. A failed `getPalmletFolders` looks like “No folders yet”. |
| `/palmlets/[folderNumber]` | Templates in a folder. `folderNumber` is the folder **UUID**, not a numeric index. Unknown UUIDs look like an empty folder with a blank title (see below). |
| `/palmlets/[folderNumber]/editor/new` | New template (`id === ""` until first save). Does not check that the folder exists. Reads `params.folderNumber` **without** awaiting (typed as a plain object). The file is ~310 lines of **commented-out historical client editor**; the live export is the last ~20 lines. First Save is a no-op until title/body differ from the SSR stub (`Untitled` / `""`) — see [editor-ai.md](editor-ai.md#save). |
| `/palmlets/[folderNumber]/editor/[id]` | Existing template editor. **Awaits** `params` but types the prop as a plain object (Next 15 mismatch). Missing palmlet → `notFound()` (default 404; no `not-found.tsx`). |
| `/lab` | Prompt → Gemini → optional save into a folder. |
| `/community` | Share, browse, filter, upvote community templates. |
| `/leaderboard` | Top shared templates (by upvotes) and top creators (by share count). Live UI is `leaderboard-client-page.tsx`. Copy says rankings are “updated daily”; the page is a live Prisma query with no cron. |
| `/settings` | Profile name, password, appearance, account deletion. Notifications and billing tabs are commented out. |
| `/profile` | Linked from the sidebar footer name. Personal templates plus **hardcoded** achievements / fork / rating stats. |
| `/api/auth/[...all]` | better-auth GET/POST handler. |

There is no `/palmlets/editor/[id]` route. `FolderControls.handleNewTemplate` still calls `createNewPalmlet` with unbound identifiers (`folderId`, `userId`, `folderDescription`) and leftover success URL `/palmlets/editor/[id]`. The leftover `onClick` throws a **ReferenceError** before Prisma; the wrapping `Link` still goes to `/editor/new`. `TemplateList.handleEditTemplate` also points at the missing short route; `TemplateCard` never calls `onEdit` (see [workflows.md](workflows.md)).

## Auth

Server config: `src/lib/auth.ts`. Client: `src/lib/auth-client.ts`. Root providers wrap the tree in `AuthUIProvider` with `social.providers: ["google"]`.

- Adapter: Prisma, Postgres
- Email/password with `autoSignIn: true`
- Google social provider (`GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`)
- `user.deleteUser.enabled: true` — Settings calls `authClient.deleteUser()`. Related rows cascade via Prisma `onDelete: Cascade`
- `trustedOrigins`: `http://localhost:3000`, `https://palmy.pro`, `https://www.palmy.pro`

`authClient` uses `process.env.BETTER_AUTH_URL` as `baseURL`. The exported `signIn()` helper in `auth-client.ts` always calls Google social sign-in and is unused; the UI goes through `AuthCard` / `AuthUIProvider`.

Google OAuth in Google Cloud Console must list the same origins plus the better-auth callback (default `/api/auth/callback/google`).

## Data model (Prisma)

Defined in `prisma/schema.prisma`. Client output: `src/generated/prisma`. App imports are split: `src/lib/db.ts` uses `@/generated/prisma`; several data helpers import `@/generated/prisma/client`. Both resolve after `prisma generate`.

`src/lib/db.ts` is a Prisma singleton: it caches `PrismaClient` on `global` when `NODE_ENV !== "production"` so Next.js hot reload does not open extra connections.

Committed migrations under `prisma/migrations/` (apply with `prisma migrate deploy`):

| Migration | What it added |
| --- | --- |
| `20250624212644_initial_migration` | `User` (unmapped PascalCase table) + `Palmlet` / tags / variables |
| `20250624213556_/` | Drops `User`, recreates mapped `"user"` plus `session` / `account` / `verification`. This is why onboarding reset SQL must quote `"user"` |
| `20250625230156_add_palmet_folder_structure` | folders, palmlets, tags, variables |
| `20250625230802_fix_add_unique_constraint_for_palmlet_folder` | `(userId, folderName)` unique |
| `20250629180333_add_cascade_deletes` | `onDelete: Cascade` |
| `20250706000104_added_is_public_and_upvotes_for_palmlets` | short-lived public/upvote fields on `Palmlet` |
| `20250706003217_remove_is_public_and_create_new_shared_palmlet_folder` | `SharedPalmlet` (initially mapped as `shared_palmlet`) |
| `20250706004440_remove_map_from_shared_palmlet_schema` | Drops `shared_palmlet`, recreates unmapped `SharedPalmlet` |
| `20250730174443_add_onboarding_status_field_to_user` | `User.onboardingCompleted` |

| Model | Role |
| --- | --- |
| `User` | Auth user + `onboardingCompleted` (default `false`). Mapped to table `"user"`. |
| `Palmlet_Folder` | Per-user folder. Unique on `(userId, folderName)`. No icon column. |
| `Palmlet` | Template in a folder. Unique on `(folderId, title)`. `onDelete: Cascade` from folder. |
| `Palmlet_Tag` | **Globally** unique `tagName`, implicit many-to-many with palmlets. Has `createdAt` / `updatedAt`. |
| `Palmlet_Variable` | **Globally** unique `variableName`, shared by personal **and** community templates. **No timestamps.** |
| `SharedPalmlet` | Community post: title, content, `upvotes`, enum `tags`, variables. No FK back to the original `Palmlet`. **No `updatedAt`** — recency is create-time only; there is no edit-in-place path for shared posts. Schema still has a commented `// views Int @default(0)` — there is no views column and no increment path. |
| `Session` / `Account` / `Verification` | better-auth tables |

Physical table names (no `@@map` unless noted): `"user"` (quoted; `@@map("user")`), `session` / `account` / `verification`, `Palmlet_Folder`, `Palmlet`, `Palmlet_Tag`, `Palmlet_Variable`, `SharedPalmlet`. Prisma **client accessors** (what you type in `src/`): `prisma.user`, `prisma.session`, `prisma.palmlet_Folder`, `prisma.palmlet`, `prisma.palmlet_Tag`, `prisma.palmlet_Variable`, `prisma.sharedPalmlet`. Implicit many-to-many join tables from committed migrations:

| Join table | Relates |
| --- | --- |
| `_PalmletToPalmlet_Tag` | `Palmlet` ↔ `Palmlet_Tag` |
| `_PalmletToPalmlet_Variable` | `Palmlet` ↔ `Palmlet_Variable` |
| `_Palmlet_VariableToSharedPalmlet` | `SharedPalmlet` ↔ `Palmlet_Variable` |

Nested `deleteMany: {}` on tags/variables hits those join tables (and can delete catalog rows). Use these names in Prisma Studio / SQL — not `Palmlet_Tag` alone — when debugging wiped tags.

Deleting a folder runs a transaction: `deleteMany` palmlets, then the folder (`src/actions/palmlet-folder.ts`). The schema would already cascade those palmlets. Deleting a user cascades folders, palmlets, and shared posts.

Folder card colors (`sage`, `lavender`, `cream`, `pearl`, `stone`, `mist`) are assigned as `index % 6` in `/palmlets`. They are not stored. Folder detail headers always show a hardcoded `💼` emoji. Dashboard Recently Edited cards omit `colorTheme`, so they always use default `sage`.

**Unknown folder UUID vs thrown folder read:** `getFolderInfo` / `getFolderPalmlets` use `findUnique` / `findMany` and return `{ success: true, data: null | [] }` when nothing matches. They only set `success: false` on thrown errors (`getFolderPalmlets` catch still includes `data: []`; `getFolderInfo` catch includes `data: null`). The folder page branches on **`success`**, not on whether `data` is empty:

- `success: false` → an **in-page** Error heading + “Back to Folders” (not `error.tsx`). This is different from `/palmlets` / `/lab`, which map a failed `getPalmletFolders` to `[]`.
- `success: true` with empty/null data (unknown UUID **or** a real folder with zero palmlets) → empty-folder UI. For an unknown UUID, `folderInfo.data` is null, so the heading is **blank**. Empty folders still mount `FolderClientWrapper`, so **New Template** is shown. For an unknown UUID the wrapper gets `folderId=""` (`folderInfo.data?.id || ""`); a real empty folder still has a UUID. Saving from `/editor/new` against a missing folder fails when Prisma cannot `connect` the folder id.

Missing palmlet id → `notFound()`.

## Server actions vs data helpers

| Layer | Location | Writes? |
| --- | --- | --- |
| HTTP | `src/app/api/auth/[...all]/route.ts` | Auth only (session, OAuth, delete user) |
| Server actions | `src/actions/*.ts` (`"use server"`) | Yes (create/update/delete, AI calls, onboarding flag). Catalog: [server-actions.md](server-actions.md). |
| Data helpers | `src/lib/data/*.ts` | No. Used by server components |

`getPalmletFolders` lives in `src/actions/palmlet-folder.ts` even though it is a read (`/palmlets` and `/lab` call it). `loadMorePalmlets` is also a read living in `src/actions/community.ts`. `getUserPalmlets` in `src/lib/data/palmlet.ts` is unused. New reads should go in `src/lib/data/`.

### Action return shapes

There is no shared result type. Callers must inspect each function:

| Pattern | Used by |
| --- | --- |
| `{ success, message, data? }` | Most palmlet/folder mutations. `createNewPalmlet` catch has **no** `data`. |
| `{ success, data }` (no `message`) | `createCommunityTemplate` **success**, `upvotePost` success, `loadMorePalmlets` success, leaderboard helpers |
| `{ success, message, errors }` | `createCommunityTemplate` Zod failure |
| `{ success, text }` / `{ success, error }` | AI generate / rewrite / analysis (`error`, not `message`) |
| `{ success, message }` only | `updateUserDetails`, `updateUserOnboardingStatus` success |
| `{ success: false, message }` (omits `data` / `success` inconsistently) | Several **read** catch paths — see [server-actions.md](server-actions.md) |

`updateUserDetails` has **no try/catch**. If `auth.api.updateUser` throws, Next’s default error overlay appears (settings only toasts when the function **returns**).

Match the nearest existing action when adding a new one. Do not assume every failure is `result.message` — the editor ignores it, Lab uses it, AI uses `result.error`.

Palmlet create/update validate with Zod (`src/zod/palmlet.ts`). Community share validates with `createCommunityTemplateSchema` (title ≤ 100, content ≤ 5000, ≤ 5 enum tags). Folder CRUD (`src/actions/palmlet-folder.ts`) has **no Zod** — `NewFolderDialog` rejects a blank name in the client (`toast.error("Folder name is required")`) then sends the **untrimmed** `newFolderName` string. Lab only creates a folder when `newFolderName.trim()` is truthy and sends the **trimmed** name.

Variables in the editor are **not** typed by the user as a separate list. On save, the editor extracts unique `{{name}}` tokens from content with `/{{(.*?)}}/g` and passes them to `createNewPalmlet` / `updatePalmlet`.

`addTagsToPalmlet` and `updatePalmlet` replace relation sets with nested `deleteMany: {}` then `connectOrCreate` on implicit many-to-many catalogs that are **globally unique**. Prefer `set` when the intent is “replace this palmlet’s join rows” without deleting shared `Palmlet_Tag` / `Palmlet_Variable` records. The UI (`AddTagsDialog`) sends the full list, not a delta.

`updatePalmlet`’s `folderNumber` is used only for `revalidatePath`, not to move the palmlet.

## Cache / `revalidatePath`

| Mutation | Revalidates |
| --- | --- |
| `createPalmletFolder` / `updatePalmletFolder` / `deletePalmletFolder` | `/palmlets` |
| `createNewPalmlet` | **none** |
| `updatePalmlet` | `/palmlets/{folderNumber}/editor/{id}` only |
| `addTagsToPalmlet` / `deletePalmlet` | `/palmlets/{folderNumber}` |
| `createCommunityTemplate` / `upvotePost` | **none** (community UI updates local state) |
| `updateUserOnboardingStatus` | `/dashboard` |

Lab save into an existing folder therefore leaves `/palmlets` counts stale until a hard refresh. Editor first-save navigates to `/editor/[id]`, so it does not depend on that cache.

## Sidebar, mobile nav, and theme

`SidebarProvider` defaults to open. `AppSidebar` uses `collapsible="icon"` (desktop, `hidden md:block`). Mobile (`md:hidden`) uses `MobileNav` (bottom sheet). The `md` breakpoint matches `useIsMobile` (`768px`). Collapse state is stored in the `sidebar_state` cookie (7-day max age) by the shadcn sidebar primitive; keyboard shortcut is `b` (with Ctrl/Cmd).

If `getUserInfo` fails, Settings renders “User not found”. The sidebar still mounts: `user?.name.split(…)` short-circuits to `undefined`, so AvatarFallback initials are empty — the `(main)` layout does **not** crash. `FolderCardWrapper` accepts a `userId` prop from `/palmlets` and never uses it.

Active item matching is `pathname === href || pathname.startsWith(href)`, so Templates stays highlighted on `/palmlets/.../editor/...`.

`AppSidebar` is an async **server** component: it loads `getUserInfo` for the footer avatar. Nav items live in client `AppSidebarContent`. `app-sidebar.tsx` still imports unused `Badge` (from `ui/badge`), `usePathname`, sidebar menu primitives, and lucide nav icons (`Home`, `BookOpen`, `Globe`, `Zap`, `Crown`, `Sliders`). Only `Sparkles` is used (brand tile).

`menuItems` in both `app-sidebar-content.tsx` and `mobile-nav.tsx` include unused-looking `badge: "24"` (Templates) and `badge: "3"` (Lab). **Desktop does not render those badges.** Mobile nav does, so phones show hardcoded counts. Desktop content imports `Badge` from `lucide-react` (an icon) and never uses it; mobile renders the shadcn `Badge` component.

Theme: `next-themes` (`attribute="class"`, `defaultTheme="dark"`, `enableSystem`, `disableTransitionOnChange`). Toggle lives in the sidebar footer (`ModeToggle`). Root `Providers` still has a commented `{/* <ModeToggle /> */}` next to `TourProvider` — that is not the live toggle. `<html>` sets `suppressHydrationWarning` for the theme class.

Root metadata title is `palmy.io` (`src/app/layout.tsx`). The in-app sidebar brand is **Palmly**. The landing header brand is **Palmy**. Production auth origins use **palmy.pro**. shadcn config (`components.json`) is New York / zinc.

`getUserInfo` selects `emailVerified` (and name/email/image/dates) but **not** `id`. Settings merges `session.user.id` and types `emailVerified` on the client; the settings UI never renders that flag. Live `emailVerified` display is the Award icon on leaderboard creator **list** rows.

`Providers` mounts `TourProvider` around `{children}` (landing and auth included). Vercel `<Analytics />` (`@vercel/analytics/next`) is a **sibling** of `ThemeProvider` under `AuthUIProvider`, so it is not inside the tour tree. Steps only open via `startTour()` or `?tour=` — see [onboarding.md](onboarding.md). `useOnboardingTour` also exports unused `stopTour` / `nextStep` / `prevStep`; only `startTour` is called (dashboard **Take Tour**).

## Fonts and CSS

Tailwind v4 is configured in `src/app/globals.css` (`@import "tailwindcss"` + `tw-animate-css`). There is **no** `tailwind.config.js`; `tsconfig.json` still `include`s that missing file. `@source "../../node_modules/@daveyplate/better-auth-ui"` pulls auth-UI classes into the scan.

| Token / class | Loaded? | Used? |
| --- | --- | --- |
| Body `font-family: var(--font-satoshi)` → `'Satoshi-Variable', system-ui, sans-serif` | **No files, no `@font-face`** | Yes — every page. Browser falls back to `system-ui`. |
| `--font-satoshi-light` | Referenced in `@theme`, **never defined** | Unused |
| `--font-satoshi-var-italic` | CSS string only | Unused |
| Geist Sans (`--font-sans`) | `next/font/google` | Mapped, then overridden by body Satoshi |
| Geist Mono (`--font-mono`) | `next/font/google` | `font-mono` on the editor textarea, Lab draft, community post preview, HeroShowcase CLI mock |
| Inter (`--font-inter`) | `next/font/google` | Lab page + Lab `loading.tsx` (`font-inter`) |
| IBM Plex Sans (weights 100–700) | `next/font/google` | **Never referenced** as a Tailwind class |
| Montserrat | `next/font/google` | **Never referenced** as a Tailwind class |

`@utility bg-grid` is used on `/community`. `@utility bg-dots` is defined and unused. `[data-slot="sidebar"] { --sidebar: bg-background; }` assigns the **string** `bg-background`, not a color token — do not treat it as a working sidebar color override.

## Tooling notes

- `@prisma/client` is a **devDependency**; runtime uses the generated client at `src/generated/prisma`.
- `@ai-sdk/react` is in `package.json` and never imported. Live model calls use `generateText` / `generateObject` from `ai` plus `google()` from `@ai-sdk/google`.
- There is no `test` script. `pnpm build` ignores TypeScript and ESLint errors (`next.config.ts`).
- `/auth/[pathname]` uses `generateStaticParams` from `@daveyplate/better-auth-ui/server` `authViewPaths`.
- There is no `engines` or `packageManager` field in `package.json`. Lockfile is pnpm (`pnpm-lock.yaml`). Next is `15.3.4`; React is `^19`.

## Adding a `(main)` route

Checklist so a new page matches live conventions:

1. Put the page under `src/app/(main)/<route>/page.tsx`. The layout already redirects when `auth.api.getSession()` is empty — do not add a second “go to `/auth/login`” unless you are copying Lab’s session-without-`user.id` guard.
2. Colocate `loading.tsx`. Keep the skeleton’s data shape close to the live page (dashboard Recently Edited and Lab generated-card currently mismatch — don’t copy those).
3. Type `params` as `Promise<{ … }>` and `await` them. Copy `/auth/[pathname]/page.tsx` or `/palmlets/[folderNumber]/page.tsx`, not `editor/new`.
4. Reads: add a helper in `src/lib/data/` that returns `{ success, message, data }` on **both** paths (include `data` in catch). Pages that do `data || []` hide thrown errors.
5. Writes: `"use server"` in `src/actions/`. Validate with Zod in `src/zod/` (folder CRUD is the exception — don’t extend that). Do not trust client `userId` as ownership.
6. Mount `<Toaster />` on the page if you toast. Dashboard, leaderboard, and profile currently have none.
7. Add a sidebar + mobile-nav `menuItems` entry if it is a top-level destination. Desktop does not render `badge`; mobile does. `data-tour={`quick-start-${id}`}` only matters if you also add a step in `src/lib/onboarding-steps.tsx`.
8. If the mutation should refresh a list, call `revalidatePath`. `createNewPalmlet` and community writes currently do not.

## Unused / stale UI

- `src/components/personalization-modal.tsx` is not imported. Live fill-and-copy is `UseTemplateDialog`.
- `src/components/palmlet/folder-toolbar.tsx` is unused. Live folder chrome is `FolderControls`.
- `src/components/header.tsx`, `src/components/dashboard.tsx`, `dashboard/dashboard-card-variants.tsx`, `community/community-template-card.tsx`, `profile/old-page.tsx`, and `leaderboard/old-page.tsx` are unused. The live dashboard is `src/app/(main)/dashboard/page.tsx`.
- Leaderboard siblings `leaderboard-hero.tsx`, `leaderboard-tabs.tsx`, `leaderboard-list.tsx`, `podium-section.tsx`, and `achievements-section.tsx` are only imported by `old-page.tsx`. Live `/leaderboard` uses `leaderboard-client-page.tsx` only. In-file `TemplateRow` on the live page is also unused.
- Folder library search input is commented out on `/palmlets`. Search/sort/grid-list **inside** a folder is live (`FolderControls`, client-side). `FolderControls.updateFilters` is defined and never called; each control invokes `onFiltersChange` directly via `setTimeout(0)`.
- `NewFolderDialog` shows an emoji icon picker; the value is never sent and Prisma has no icon column. Default picker state is `💻`; folder headers always show `💼`.
- `TemplateCard` accepts `onEdit` / `onCopy` but never calls them. Edit always `router.push`s `/palmlets/{folderId}/editor/{id}`. Duplicate is commented out.
- Dashboard Recently Edited cards omit `onUse` / `onAddTags` / `onDelete`, so those menu items no-op. Edit still works.
- `ShareTemplateDialog` has a leftover module-level mock `userTemplates` array. The prop of the same name shadows it; the live dropdown uses the user’s palmlets.
- Community filters expose a **Trending** tab, but the `activeSort === "trending"` branch is commented out. Selecting it leaves posts in load order (latest).
- Landing feature copy still mentions “A/B Testing Lab”, “Performance Analytics”, and “AI-powered suggestions”. Lab is generate-then-save; `getSuggestions()` returns `[]`; there is no analytics store. Beta Access pricing also lists “Advanced analytics” and “AI optimization”; A/B testing is commented out of the Beta feature list but still appears in the features grid. `HeroShowcase` is a CLI mock, not a shipped command.
- `editor/new/page.tsx` is mostly a commented-out historical client editor. Edit the live `EditorClientPage` export at the bottom, not the commented block.
- Leaderboard `defaultValue` is `creators`. Local `activeTab`, `getRarityColor`, and `restOfList*` are unused. `getTopCreators` `include`s every `sharedPalmlets` row to compute `totalUpvotes`; live creator rows show `sharedPalmlets.length` instead.
- `removeTagsFromPalmlet` in `src/actions/palmlet.ts` is fully commented out. Live tag edits always replace the set.
- `@ai-sdk/react` is an unused npm dependency. IBM Plex Sans and Montserrat are loaded and unused. `bg-dots` is an unused CSS utility.
