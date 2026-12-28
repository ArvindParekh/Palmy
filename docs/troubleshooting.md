# Setup, operations, and pitfalls

## Local setup failures

**`prisma generate` / missing `@/generated/prisma`**

The client is generated to `src/generated/prisma` and gitignored. Run `pnpm install` (postinstall) or `pnpm exec prisma generate` after clone. Server imports fail until this exists. Some files import `@/generated/prisma`, others `@/generated/prisma/client` — both need that generate step. `src/lib/db.ts` caches a singleton `PrismaClient` on `global` outside production.

**Migrations vs `DIRECT_URL`**

`schema.prisma` requires both `DATABASE_URL` and `DIRECT_URL`. For a single local Postgres instance, set them to the same connection string. Hosted pools (for example Prisma Accelerate or Neon pooled) typically use the pooled URL as `DATABASE_URL` and the unpooled URL as `DIRECT_URL`. Apply committed migrations with `pnpm exec prisma migrate deploy`.

**Auth client points at the wrong host**

`authClient` uses `process.env.BETTER_AUTH_URL` as its `baseURL`. App source does not pass this into `src/lib/auth.ts`; the better-auth **server** library still reads `BETTER_AUTH_URL` / `BETTER_AUTH_SECRET` from the environment at runtime. If the client URL is unset or still set to production while you run `pnpm dev`, browser sign-in and session calls go to the wrong origin even when server config looks local.

**OAuth / CSRF / callback errors**

`trustedOrigins` in `src/lib/auth.ts` must include the browser origin. Production currently allows `https://palmy.pro` and `https://www.palmy.pro`. A new preview URL will fail until that list is updated. Google OAuth settings must match (authorized origins + redirect URI, typically `/api/auth/callback/google`).

`GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` are asserted `as string`. Empty env values do not fail when `auth.ts` loads; Google sign-in fails later at the provider.

Landing links to `/auth/sign-in` and `/auth/sign-up`. Lab’s session-without-`user.id` redirect is `/auth/login`. A completely missing session never reaches Lab — `(main)/layout.tsx` already sent the user to `/`. Those pathnames come from `@daveyplate/better-auth-ui` (`authViewPaths`). If a path 404s, check that library’s view names rather than adding a custom route.

There is no `middleware.ts`. Session gating is only `(main)/layout.tsx` → redirect `/`. A leftover `//TODO: auth check` in that layout is unimplemented. `/palmlets` additionally renders “Please log in to view your folders.” if `session.user.id` is missing after that layout check. After a successful `authClient.deleteUser()`, Settings `router.push("/")` then `router.refresh()`. `AuthUIProvider` also `router.refresh()`es on any session change.

There is no `error.tsx`, `not-found.tsx`, or `global-error.tsx`. A thrown error on most routes is Next’s default overlay. Folder-detail `success: false` is an in-page “Error” heading, not that overlay. Editor `notFound()` is Next’s default 404.

**AI calls fail immediately**

Lab, editor generate, selection rewrite, and performance analysis all need `GOOGLE_GENERATIVE_AI_API_KEY`. Generate/rewrite toasts are canned (`Failed to generate text`, `Failed to improve text`). Analysis catch returns `error.message`, so a missing key or SDK throw can appear as a raw provider string.

**The UI does not look like Satoshi / Inter**

Expected. `body` sets `font-family: var(--font-satoshi)` → `'Satoshi-Variable', system-ui, sans-serif`, but **no Satoshi files or `@font-face` exist**. The browser uses `system-ui`. Inter is loaded via `next/font` and applied only on Lab (`font-inter`). IBM Plex Sans and Montserrat are loaded in `src/app/layout.tsx` and never used as classes. `--font-satoshi-light` is named in `@theme` and never defined.

**Toasts never appear**

`<Toaster />` is mounted per page, not in the `(main)` layout.

| Has toaster | Missing toaster |
| --- | --- |
| Auth (`top-center` + `richColors`), `/palmlets` (page **and** `NewFolderDialog`), folder detail (`TemplateList`), editor, Lab, community, settings | Dashboard, leaderboard, profile |

`FolderCardWrapper` imports `Toaster` but does not render it. Folder rename/delete toasts still show because `/palmlets` already mounts one.

**`.env.example` never shows up in git**

`.gitignore` uses `.env*`, so any file starting with `.env` is ignored. Keep the variable table (and the copy-paste block) in the README as the source of truth. `journey.md` is also gitignored.

## Data constraints

| Constraint | Failure mode |
| --- | --- |
| `(userId, folderName)` unique | Creating a folder with a name the user already has returns Prisma’s unique-violation message |
| `(folderId, title)` unique | Saving a second `"Custom Template"` (Lab’s default title) into the same folder fails |
| `Palmlet_Tag.tagName` globally unique | Tags are shared across all users via `connectOrCreate` |
| `Palmlet_Variable.variableName` globally unique | Same for `{{variables}}` |

Folder delete is a transaction that first deletes palmlets, then the folder (schema already cascades palmlets). Account delete uses better-auth `deleteUser` and Prisma `onDelete: Cascade`. Type `CONFIRM` (the input auto-uppercases); the `userId` prop on the dialog is unused.

`addTagsToPalmlet` and `updatePalmlet` replace the entire tag (and, for update, variable) set with nested `deleteMany: {}` then `connectOrCreate` on implicit many-to-many relations. Passing only the new names would wipe existing ones; the dialogs send the full list. Prefer `set` if the intent is to change join rows without deleting globally shared catalog records. `AddTagsDialog` lowercases names and stops at 10 tags. Those limits are **not** in Zod or the palmlet actions — only the dialog enforces them. Save is `disabled={!hasChanges}`; wiping tags requires removing every chip first.

Folder emoji in **New Folder** is not stored (`Palmlet_Folder` has no icon field). Folder cards pick a color by `index % 6`. Dashboard Recently Edited cards omit `colorTheme` and always render `sage`. Do not debug “missing icons” or “wrong colors after reorder” as a Prisma issue.

**Unknown folder UUID looks empty, with a blank title, not 404.** `getFolderInfo` / `getFolderPalmlets` return success with `null` / `[]` when `findUnique` misses. The folder page then shows the empty-folder UI (no stats row, New Template still present, heading empty). `FolderClientWrapper` receives `folderId=""` (`folderInfo.data?.id || ""`). Saving a new template against that UUID fails on folder `connect`. Missing palmlet ids on `/editor/[id]` do call `notFound()`.

**A thrown folder-detail read is an in-page Error heading, not an empty folder and not `error.tsx`.** If `getFolderInfo` / `getFolderPalmlets` set `success: false` (Prisma throw), `/palmlets/[folderNumber]` returns JSX titled “Error” with “Back to Folders”. `getFolderPalmlets` catch includes `data: []`, but the page keys off `success`, so that still is not the empty-folder UI. That is the opposite of `/palmlets` / `/lab`, which map `getPalmletFolders` failure to `[]`.

**Folder and palmlet reads are not scoped to the current user.** Any signed-in visitor who knows a UUID can load another user’s folder or editor. Mutations also trust client-supplied ids.

**A failed folder/community/leaderboard list read looks empty, not broken.** `/palmlets` and `/lab` map `getPalmletFolders` `success: false` to `[]`. Community and leaderboard pages use `data || []`. Do not treat “No folders yet” / a blank feed as proof the query succeeded.

## Community behavior

- **Upvotes** (`upvotePost`) always `increment: 1`. There is no per-user vote table. The UI’s `isUpvoting` flag is cleared before the server call finishes, so rapid clicks can increment twice. A page refresh can upvote again.
- **Popular vs Recent** is a client sort of the posts already loaded. Initial load is latest 10 (`getLatestPalmlets`). “Load more” pages 10 at a time (`skip: (page - 1) * 10`). Switching to Popular does not fetch the server-side popular list (`getPopularPalmlets` is loaded on the page but unused by feed state). `loadMorePalmlets` catch omits `data`; the client toasts `"Failed to load more palmlets"` and leaves `hasMore` true (the button stays). Only a successful empty page hides it.
- **Trending** is a visible tab whose sort branch is commented out. Selecting it does not change order.
- Sharing prepends locally, then load-more still uses offset pages — rows can duplicate or skip. Empty tag lists are valid (max 5, min 0). Share `userId` is `userTemplates?.id`; a failed user load toasts `Invalid data`.
- **Fork** UI exists (`ForkTemplateDialog`) but `handleFork` throws `"Fork functionality not yet implemented"`. The dialog is only mounted when the user has at least one folder.
- Share tags must be one of: `LinkedIn`, `Outreach`, `Networking`, `FollowUp`, `Interview`, `PostInterview`, `CoverLetter`, `Startups`, `ColdEmail` (max 5, min 0). The dialog only requires title and content.
- Post click opens a raw-content preview (`ContentPreviewDialog`), not the personalize dialog.
- Posts render `@{user.email}` as the handle. Leaderboard templates use `@{user.name}`. Leaderboard creators podium uses `@{user.email}`; creator list rows show name only. `createCommunityTemplate` logs its payload to the server console.
- Folder-list tag chips are **OR**; community tag chips are **AND**. Folder search also matches tag names; community search is title / content / author name.
- The mock `userTemplates` constant in `share-template-dialog.tsx` is unused (shadowed by the prop). `community-template-card.tsx` is unused.
- Leaderboard copy says “updated daily”; queries run on each request. Top-3 creators appear in both the podium and the list below (`restOfList` is unused). Podium `rankMeta` is keyed by UUID `user.id`; `border` / `shadow` are unused in the JSX even if the lookup matched. Creator list rank icons and Success/Rating values are commented out.

## Next.js 15 `params`

| Page | `params` handling |
| --- | --- |
| `/palmlets/[folderNumber]` | `Promise<{ folderNumber }>` and `await`s |
| `/palmlets/[folderNumber]/editor/[id]` | `await params` but the prop type is a plain object |
| `/palmlets/[folderNumber]/editor/new` | Reads `params.folderNumber` **without** awaiting |
| `/auth/[pathname]` | `Promise<{ pathname }>` and `await`s — copy this pattern |

Prefer `params: Promise<…>` + `await params` on every dynamic route. The auth page is the only dynamic product route that already matches Next 15’s type.

## Settings, profile, and product flags

- Notifications and billing tabs are commented out in `settings-client-page.tsx`.
- Settings **Upload new picture**, **Update Email**, and the bio textarea do not persist. Current password is unbound; only the new password field is sent. Password Zod min length is 1. Profile name is not trimmed (`" "` saves). `updateUserDetails` has no try/catch — a thrown adapter error is Next’s overlay, not a settings toast.
- Editor header Share is not wired (`hidden sm:inline-flex`, no `onClick`).
- Folder **New Template** is a `Link` to `/editor/new` plus a leftover `handleNewTemplate` that calls `createNewPalmlet` with **wrong positional args** (folder name as id, folder UUID as title, unbound `folderId`/`userId`/`folderDescription`). The leftover `onClick` throws a **ReferenceError** before Prisma. Leftover success URL `/palmlets/editor/[id]` is not a route. Navigation via the wrapping `Link` still reaches the blank editor.
- Folder-list **Edit** on `TemplateCard` uses the correct `/palmlets/{folderId}/editor/{id}`. `TemplateList.handleEditTemplate` (wrong URL) is dead because `onEdit` is never called. Duplicate is commented out.
- Dashboard Recently Edited **Use / Manage Tags / Delete** no-op (handlers not passed). Edit still works. Cards always use the default `sage` theme.
- Editor Save “no changes” compares against SSR `templateData`, not the last successful save. On `/editor/new` that payload is `Untitled` + `""`, so the first click of Save toasts `"No changes to save"` until the user types or generates. Failure toasts are canned `"Failed to save template"` — unique `(folderId, title)` collisions are indistinguishable from other errors in the editor (Lab shows `result.message`).
- Textarea `onChange` shares `handleContentChange` with AI rewrite **and** generate. If `selection` is set, a keystroke (or a generate result) splices the full value into the selected range (`onChange` fires before keyup clears selection).
- `getSuggestions` is a no-op (empty array) to avoid extra model cost.
- `getUserPalmlets` is an unused read helper.
- `src/components/personalization-modal.tsx` is unused; use `UseTemplateDialog`. `src/components/dashboard.tsx` is an unused mock; the live dashboard is `src/app/(main)/dashboard/page.tsx`.
- Desktop sidebar does not show the `badge` fields on Templates/Lab. Mobile nav **does** show hardcoded `"24"` and `"3"`.
- Profile achievements, forks, and ratings are not live data. Edit Profile has no handler. Profile logs `userData` / `allPalmlets` on the server and displays email as `@handle` (and again as the bio line).
- Landing pricing: only **Beta Access** (`available: true`) links to `/auth/sign-up`, even when `loggedIn` is true. Pro and Team are disabled “Coming Soon” buttons. Header, hero, and the bottom CTA section swap; “Be an Early User” is logged-out only; the footer is logo + Palmy + copyright (no CTAs). `HeroShowcase` is a CLI mock (`palmy create --from=…`, `{HiringManagerName}` single braces) — there is no Palmy CLI.
- `getUserInfo` catch omits `data`. Settings then shows “User not found”. The sidebar AvatarFallback initials go empty; the `(main)` layout does not crash.
- Onboarding does not auto-start. **Take Tour** is the only in-app start. It renders whenever `getUserOnBoardingStatus` is falsy — including helper catch (`data: false`) and a missing user row (`data: undefined`). Completing via **Get Started!** hard-navigates and may skip the last step’s `actionAfter` write.
- `next.config.ts` sets `typescript.ignoreBuildErrors` and `eslint.ignoreDuringBuilds`, so `pnpm build` can succeed with type/lint errors. Use `pnpm lint` separately. There is **no** `pnpm test`.
- Tailwind v4 lives in `src/app/globals.css`. `tsconfig.json` `include`s `tailwind.config.js`, which does not exist — that is not a missing-config bug.
- `@ai-sdk/react` is an unused dependency. Do not import it for new AI UI; live calls are `src/actions/ai.ts`.
- `@prisma/client` is a **devDependency**. Runtime imports `@/generated/prisma` after `prisma generate`.
- Onboarding `updateUserOnboardingStatus` does not verify the caller owns `userId`.
- Most other mutations (`createNewPalmlet`, folder CRUD, `upvotePost`, `createCommunityTemplate`, `updateUserPassword`) also skip ownership checks. See [server-actions.md](server-actions.md).
- `createNewPalmlet` does not `revalidatePath`. After Lab save, `/palmlets` can show stale counts until refresh.
- `editor/new/page.tsx` is ~310 lines of commented-out historical client editor. The live page is the last ~20 lines.
- Dashboard `loading.tsx` always paints a Recently Edited **section** (separator + 6 cards). The live query is `take: 3`, and the section is omitted when empty — first-visit users with no templates see it flash then disappear. Lab `loading.tsx` always shows a faded generated-template card plus a disabled action-button skeleton; live Lab paints that card only after generate. `/palmlets` `loading.tsx` still shows a disabled search bar; live folder-library search is commented out. `/` and `/auth/*` have no `loading.tsx`.

## Local runbooks

**Replay the onboarding tour**

There is no in-app reset. In Prisma Studio (`pnpm exec prisma studio`) or SQL:

```sql
UPDATE "user" SET "onboardingCompleted" = false WHERE email = 'you@example.com';
```

The User model is `@@map("user")` — quote the table name. Then reload `/dashboard`. **Take Tour** renders when the loaded flag is falsy (including a failed status fetch). Closing via the mask, close button, or a Quick Start card does not write the flag. The last step’s **Get Started!** only closes and hard-navigates; the DB write is `actionAfter` on that step and can lose the race against `window.location.href`. The tour does not auto-start.

**Inspect unique-constraint failures**

Lab default titles (`"Custom Template"`, `"Cold Email Template"`, …) collide on `(folderId, title)`. Folder names collide on `(userId, folderName)`. Prisma returns the raw unique-violation string to the toast for folder create; the palmlet action maps it to `"Failed to create palmlet"`. The **editor** then toasts canned `"Failed to save template"` (it ignores `result.message`); **Lab** shows the action message.

**Confirm generated Prisma client**

```bash
pnpm exec prisma generate
ls src/generated/prisma
```

If `ls` fails, server imports of `@/generated/prisma` will fail at runtime. In app code the client accessors are camelCase (`prisma.palmlet_Folder`, `prisma.sharedPalmlet`, `prisma.user`) — not the physical table names `Palmlet_Folder` / `SharedPalmlet` / `"user"`.

**Stale folder counts after Lab save**

Expected: Lab does not redirect, and `createNewPalmlet` does not revalidate. Hard-refresh `/palmlets` or create/rename a folder (those actions revalidate `/palmlets`).

**Unknown `/palmlets/<uuid>` shows an empty folder with a blank title**

Expected until the page checks `folderInfo.data`. Do not treat it as a missing-route bug. Contrast with `/editor/[id]`, which calls `notFound()` (default 404; no `not-found.tsx`), and with a thrown Prisma error on that page, which shows an in-page Error heading (no `error.tsx`). Saving a template there fails because the folder id does not exist.

**`/palmlets/editor/<id>` 404s**

There is no such route. Live Edit uses `/palmlets/{folderId}/editor/{id}`. Dead handlers in `FolderControls` and `TemplateList` still mention the short path.

**Editing `editor/new/page.tsx` has no effect**

Most of that file is commented-out historical UI. Change `src/components/palmlet/editor/editor-client-page.tsx` (or the live export at the bottom of `editor/new/page.tsx`).

**Community Trending tab looks selected but order did not change**

Expected. The filter tab exists; the sort implementation is commented out.

**Lab sent you to `/` instead of `/auth/login`**

Expected for a missing session. `(main)/layout.tsx` redirects first. `/auth/login` is only for a session that has no `user.id`.

**Leaderboard top-3 creators appear twice / podium has no gold border**

Expected. The list maps all `topCreators`, not `restOfList`. Podium `rankMeta` is keyed by UUID `user.id`; `border` / `shadow` are unused in the JSX. Creator-list rank numbers are commented out.

**`/palmlets` says “No folders yet” after a DB outage**

Expected. `getPalmletFolders` catch omits `data`; the page treats `success: false` as `[]`. Same pattern on Lab, community, and leaderboard (`data || []`). A thrown error on **folder detail** is an in-page Error heading, not an empty folder and not Next’s `error.tsx`.

**A 404 / red error overlay instead of Palmy chrome**

Expected. The app has no `error.tsx`, `not-found.tsx`, or `global-error.tsx`. `notFound()` on `/editor/[id]` is Next’s default 404. Uncaught throws (including leftover New Template `ReferenceError` if it escaped the click handler) use the default overlay. Folder-detail failures that the page catches are the in-page Error heading instead.

**SQL for wiped tags / variables after save**

`addTagsToPalmlet` / `updatePalmlet` run nested `deleteMany: {}` on implicit M2M relations. Inspect `_PalmletToPalmlet_Tag`, `_PalmletToPalmlet_Variable`, and `_Palmlet_VariableToSharedPalmlet` — not only `Palmlet_Tag` / `Palmlet_Variable`. Catalog `tagName` / `variableName` rows are globally unique and shared.

**Landing Beta Access button still goes to `/auth/sign-up` while signed in**

Expected. Only that plan is `available: true`; Pro/Team are disabled. Header/hero/bottom CTA already swap to `/dashboard`.

**Dashboard Recently Edited skeleton appears then vanishes**

Expected on a user with no palmlets (or when `getRecentlyEditedPalmlets` catch omits `data`). `loading.tsx` always paints the section; the live page hides it.

**`/palmlets` loading shows a search bar that then disappears**

Expected. `palmlets/loading.tsx` still paints a disabled “Search folders and templates…” input; live `palmlets/page.tsx` has that block commented out. Folder search inside a folder (`FolderControls`) is live.

**Lab generated-template skeleton appears before you generate**

Expected. `lab/loading.tsx` always paints a faded generated-template card. Live Lab shows that card only after `generatePalmletText` succeeds.

**Take Tour reappears after you already finished the tour**

Three live causes, none of them a missing reset UI:

1. `getUserOnBoardingStatus` catch returns `data: false`; the dashboard does not check `success`.
2. **Get Started!** hard-navigates before `actionAfter` finishes writing `onboardingCompleted`.
3. Clicking a highlighted Quick Start **card** (it is a `<Link>`) leaves the tour without writing the flag.

Reset with the SQL above only if the column is actually `true` and you want a replay.

**New template Save toasts “No changes to save”**

Expected on `/editor/new` until title or body differs from the SSR stub (`Untitled` / empty). The dirty check runs before `createNewPalmlet`. Generate-with-AI or typing a character unblocks it.

**Editor Save toasts “Failed to save template” with no Prisma detail**

Expected. `handleSave` does not pass `result.message` to `toast.error`. Lab save **does**. Duplicate titles in the same folder (`@@unique([folderId, title])`) look the same as a missing folder connect.

**New Folder fails immediately after opening `/palmlets`**

`NewFolderDialog` reads `session?.user?.id` from `authClient.useSession()` and ignores `isPending`. Create before the client session hydrates sends `userId: undefined`; the action has no Zod, so Prisma’s FK message is toasted.

**Shared template has empty variables despite `{{Name}}` in the body**

Share copies `Palmlet_Variable` rows from a selected personal template. It does not run `detectVariables` on the textarea. From-scratch shares send `variables: []`.

**New Template click logs `ReferenceError` but still opens the editor**

Expected. `FolderControls` wraps a `Link` to `/editor/new` and also calls leftover `handleNewTemplate`. That handler references unbound `folderId` / `userId` / `folderDescription`, so the click throws (unhandled async rejection) **before** Prisma. The `Link` still navigates. Do not treat the console error as a failed create.

**Community “Load more” toasts an error but the button stays**

Expected. `loadMorePalmlets` catch returns `{ success: false, message: "Failed to load more palmlets" }` with no `data`. The client toasts that message and does not change `hasMore`. A successful empty page is what hides the button.

**Tour never highlights Dashboard or Settings in the sidebar**

Expected. Sidebar items set `data-tour={`quick-start-${item.id}`}` (`quick-start-dashboard`, `quick-start-settings`, …). Live steps only target `quick-start-community`, `quick-start-leaderboard`, `quick-start-templates`, and `quick-start-lab`. Dashboard cards use `quick-start-0` … `2`.

**Community share toasts `Invalid data`**

`createCommunityTemplate` gets `userId` from `userTemplates?.id`. If `getUserWithPalmlets` failed, that id is `undefined` and Zod rejects (`userId` min 1). The share dropdown is also empty. This is not a title/content validation miss — those are required in the dialog before submit. Empty tags are allowed (max 5, min 0). The action also returns `errors: fieldErrors`; the client toasts `result.message` only, so you will not see which field failed.

**Community share toasts an error and the dialog disappears**

Expected. `ShareTemplateDialog.handleSubmit` always `handleOpenChange(false)` after `onTemplateShare` returns. Zod/Prisma failures are `{ success: false }` objects, not throws, so the `catch` does not run and `resetForm()` still clears the fields. Re-open the dialog and type again. Success toasts are hardcoded (`"Template shared successfully"`); the action success payload has no `message`.

**AddTags “Save Changes” is greyed out / wiping tags needs extra clicks**

Expected. Save is `disabled={!hasChanges || isLoading}`. Opening the dialog and clicking Save without editing does nothing. To clear tags, remove every chip (that *is* a change) then Save — `addTagsToPalmlet([])` `deleteMany`s the join rows. `hasChanges` compares `JSON.stringify(tags.sort())` to existing names and mutates `tags` in place during render.

**Settings name save shows a red Next overlay instead of a toast**

Expected if `auth.api.updateUser` throws. `updateUserDetails` has no try/catch; the settings toaster only runs when the action **returns** `{ success, message }`. A space-only name (`" "`) passes the client `if (!name)` check and Zod `min(1)` and can be stored.

**AI Performance Score toast is a long SDK/provider string**

Expected for `performAnalysis`. Unlike generate/rewrite, the catch path forwards `error.message`. Generate/rewrite stay canned.

**Folder names with leading/trailing spaces create a second folder**

`NewFolderDialog` only checks `!newFolderName.trim()` then sends the original string. `" Outreach"` and `"Outreach"` are different `(userId, folderName)` keys. Lab **does** send `newFolderName.trim()`.

**Body font is system UI, not the Google fonts in `layout.tsx`**

Expected. See “The UI does not look like Satoshi / Inter” above. Geist Mono still applies via `font-mono` on the editor.

**`pnpm test` is not a script**

Expected. `package.json` has `dev` / `build` / `start` / `lint` / `postinstall` only.

## Auth runbook (production)

1. Confirm `BETTER_AUTH_URL` is the public site origin (apex or `www`, matching what users type).
2. Confirm `trustedOrigins` includes every hostname users actually type (apex + `www`).
3. Confirm Google OAuth authorized origins and redirect URIs (`/api/auth/callback/google` by default). Local: `http://localhost:3000` + `http://localhost:3000/api/auth/callback/google`. Production: both `https://palmy.pro` and `https://www.palmy.pro`.
4. After changing origins, redeploy; the list is compile-time config, not an env var.

## Prisma workflow

```bash
pnpm exec prisma migrate dev --name <change>
pnpm exec prisma generate
```

Do not commit `src/generated/prisma`. Do commit new files under `prisma/migrations/`.
