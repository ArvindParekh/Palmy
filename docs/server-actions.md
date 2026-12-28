# Public interfaces

Palmy has one HTTP API (`/api/auth/[...all]`) plus Next.js server actions in `src/actions/`. Reads for pages usually go through `src/lib/data/` instead.

**Auth posture:** most actions do not call `auth.api.getSession()`. They trust `userId` / ids passed from the client. `(main)/layout.tsx` already redirects when there is no session, but that is not an ownership check. Folder and palmlet **reads** are also unscoped (see [architecture.md](architecture.md)). There is no `middleware.ts`.

## HTTP

| Method | Path | Handler |
| --- | --- | --- |
| GET, POST | `/api/auth/[...all]` | `toNextJsHandler(auth)` in `src/app/api/auth/[...all]/route.ts` |

Session, email/password, Google OAuth, and `deleteUser` all go through this route. There are no other `src/app/api/` routes.

## Zod catalog (`src/zod/`)

Folder CRUD has **no schema**. Client `NewFolderDialog` rejects a blank name then sends the untrimmed string. Lab gates on `newFolderName.trim()` and sends the trimmed name.

| Schema | File | Fields | Notes |
| --- | --- | --- | --- |
| `createPalmletSchema` | `palmlet.ts` | `folderNumber` min 1, `title` min 1, `content` optional default `""`, `tags` / `variables` optional arrays | Empty body is valid. No tag lowercase/cap. |
| `updatePalmletSchema` | `palmlet.ts` | `id` min 1; `title`, `content`, `tags`, `variables` optional | Does **not** include `folderNumber`. `""` title/content is allowed. |
| `createCommunityTemplateSchema` | `community.ts` | `userId` min 1, title 1–100, content 1–5000, tags enum array **max 5 no min**, `variables` optional | Empty tags valid. Failure message is `"Invalid data"` plus `errors` fieldErrors — the share UI toasts **`result.message` only**. Success return has **no `message`**; the client hardcodes `"Template shared successfully"`. |
| `updateUserSchema` | `user.ts` | `name` min 1 | `updateUserDetails` does not Zod-validate `userId`. |
| `updateUserPasswordSchema` | `user.ts` | `password` min 1, `userId` min 1 | No current-password field, no complexity. |
| `aiAnalysisSchema` | `ai.ts` | `toneAnalysis`, `messageLength`, `proTip` | Used by `generateObject`, not by a user-facing form. |

## Error surfaces

Most actions return a canned string. These leak more:

| Action | On failure |
| --- | --- |
| `generatePalmletText` / `improvePalmletText` | `{ error: "Failed to generate/improve text" }` (sanitized) |
| `performAnalysis` | `{ error: error.message }` — provider/SDK text can reach the toast |
| `createPalmletFolder` | Prisma `error.message` (unique violations included) |
| `updateUserOnboardingStatus` | Prisma `error.message` |
| `updateUserPassword` | canned message **plus** `error: error` (the thrown object) |
| `createCommunityTemplate` Zod fail | `message: "Invalid data"` + `errors` (UI ignores `errors`) |
| `createNewPalmlet` unique fail | `"Failed to create palmlet"` (does not pass Prisma’s string) |
| `updateUserDetails` | No catch. A thrown `auth.api.updateUser` is Next’s default overlay, not a toast |

## Server actions

### Palmlets — `src/actions/palmlet.ts`

| Action | Writes | Notes |
| --- | --- | --- |
| `createNewPalmlet(folderNumber, title, content, tags, variables)` | Insert `Palmlet` + `connectOrCreate` tags/variables | Zod: `createPalmletSchema`. `folderNumber` is the folder UUID. Does not check that the folder belongs to the caller or exists. **No `revalidatePath`.** Unique-constraint errors map to `"Failed to create palmlet"`. |
| `updatePalmlet(id, title, content, tags, variables, folderNumber)` | Replace tags **and** variables (`deleteMany` then `connectOrCreate`) | Zod: `updatePalmletSchema` (does **not** include `folderNumber`). `folderNumber` is only used to revalidate `/palmlets/{folderNumber}/editor/{id}`. Does not move folders. Title/content are optional in Zod, so `""` is allowed. |
| `addTagsToPalmlet(id, newTags, folderNumber)` | Replace **only** tags | Name says “add”; implementation `deleteMany`s then reconnects. UI sends the full list (`AddTagsDialog`). Save is **`disabled={!hasChanges}`**, so a no-op click cannot wipe tags — wiping means removing every chip (that *is* a change) then Save. `[]` still replaces via `deleteMany` + empty `connectOrCreate`. `hasChanges` uses in-place `tags.sort()` during render. Revalidates `/palmlets/{folderNumber}`. A commented block above the live write would have **merged** names via `updatePalmlet`; that path is dead. |
| `deletePalmlet(id, folderNumber)` | Delete row | No ownership check. Revalidates the folder page. Tag/variable catalog rows stay (unless a nested `deleteMany` on another write removed them). |

`removeTagsFromPalmlet` is fully commented out in this file. There is no live “remove one tag” action.

`FolderControls` still imports `createNewPalmlet` for a leftover `handleNewTemplate`. The call is **five arguments** (matching the signature) but the **values are wrong**: `(folderName, folderNumber, folderId, userId, folderDescription)`. Only `folderName` and `folderNumber` are props; `folderId`, `userId`, and `folderDescription` are unbound identifiers, so the leftover `onClick` throws a **ReferenceError** before Prisma. Leftover success URL is `/palmlets/editor/[id]`, which is not a route. The wrapping `Link` still goes to `/editor/new`. Do not add create logic there.

`TemplateList.handleEditTemplate` also pushes `/palmlets/editor/[id]`. That function is passed as `onEdit` but `TemplateCard` never calls `onEdit` — the live Edit menu uses `/palmlets/{folderId}/editor/{id}`.

Nested `deleteMany: {}` on implicit many-to-many `tags` / `variables` targets related catalog rows, which are globally unique and shared. Physical join tables are `_PalmletToPalmlet_Tag`, `_PalmletToPalmlet_Variable`, and `_Palmlet_VariableToSharedPalmlet`. Use `set` when the intent is to replace join rows for one palmlet.

### Folders — `src/actions/palmlet-folder.ts`

| Action | Writes | Notes |
| --- | --- | --- |
| `createPalmletFolder({ userId, folderName, folderDescription })` | Insert | **No Zod.** Action type requires `folderDescription: string` even though the Prisma field is optional. `NewFolderDialog` sends `""` when the description is blank and does **not** `.trim()` the name after the client empty check. Lab sends `folderName: newFolderName.trim()` and description ``Folder for ${category}`` → `Folder for Generated Template`. `userId` comes from the client (`authClient.useSession()` in `NewFolderDialog`, or Lab’s page prop). The dialog does **not** gate on `isPending`; a click before the session hydrates sends `userId: undefined` and Prisma’s FK error string reaches the toast. Unique on `(userId, folderName)`. Revalidates `/palmlets`. Folder-create errors return Prisma’s message string (including unique violations). |
| `updatePalmletFolder({ folderId, folderName, folderDescription })` | Update name/description | Icon picker in `NewFolderDialog` is **not** sent; Prisma has no icon field. `FolderCardWrapper` rejects a rename/description that matches the current value in the client before calling this. |
| `deletePalmletFolder(folderId)` | Transaction: delete palmlets, then folder | Schema already `onDelete: Cascade` from folder → palmlets. The explicit `deleteMany` is redundant with that cascade. |
| `getPalmletFolders(userId)` | None (read) | Used as a read by `/palmlets` and `/lab`. Catch omits `data` (`success: false` only). Both pages treat failure as `[]` (empty library, not an error). Prefer `src/lib/data/` for new reads. |

### Community — `src/actions/community.ts`

| Action | Writes | Notes |
| --- | --- | --- |
| `createCommunityTemplate({ userId, title, content, tags, variables })` | Insert `SharedPalmlet` | Zod: title ≤ 100, content ≤ 5000, tags **max 5, min 0** (empty tag list is valid). Copies data; no FK to the original `Palmlet`. No `updatedAt` on the model. No revalidate; the feed prepends locally. **`console.log`s the payload** (title, content, userId). `userId` comes from `userTemplates?.id` on the community page (not a session lookup). If `getUserWithPalmlets` failed, that id is `undefined` and Zod returns `{ success: false, message: "Invalid data" }` (not a throw). Success is `{ success, data }` with **no `message`**. The share dialog still closes on failure — see [community.md](community.md). |
| `loadMorePalmlets(page)` | None | Always `createdAt desc`, `take: 10`, `skip: (page - 1) * 10`. Offset pagination, not cursor. Catch omits `data` (`success: false` + message only). The client toasts that message and does **not** flip `hasMore` — only a successful empty page hides the button. |
| `upvotePost(postId)` | `upvotes: { increment: 1 }` | No session, no per-user uniqueness, no toggle. |

There is no fork server action. The community Fork button throws in the client (see [community.md](community.md)).

### AI — `src/actions/ai.ts`

All live model calls use `google("gemini-2.0-flash")` and `GOOGLE_GENERATIVE_AI_API_KEY`.

| Action | Model? | Notes |
| --- | --- | --- |
| `generatePalmletText(prompt, palmletContent)` | Yes | Lab and editor “Generate with AI…”. System prompt in `src/lib/system-prompt.ts`. User message is current content (or `"No content yet"`) plus `User request: {prompt}`. Lab always passes `""` as current content. |
| `improvePalmletText(text, action, context?)` | Yes | Selection toolbar. `action`: `improve` \| `rephrase` \| `shorten` \| `expand` \| `formal` \| `casual`. `temperature: 0.1`. Inline system string (a local `systemPrompt` **shadows** the imported name; it is not `src/lib/system-prompt.ts`). Editor passes the **full document** as `context`. |
| `performAnalysis(text)` | Yes | `generateObject` + `aiAnalysisSchema` (`toneAnalysis`, `messageLength`, `proTip`). Not persisted. Catch returns `error.message` (not a canned string). |
| `detectVariables(text, cursorPosition?)` | No | Regex `/\{\{([^}]+)\}\}/g`, unique names. `cursorPosition` is unused. Lab uses this after generate; the editor extracts variables locally. |
| `getSuggestions(text, cursorPosition?)` | No | Always `{ suggestions: [] }` (stubbed to avoid extra cost). **Defined, never imported** anywhere else in the repo. |

### User and onboarding

| Action | File | Notes |
| --- | --- | --- |
| `updateUserDetails(userId, name)` | `src/actions/user.ts` | Zod name min 1 (`userId` is **not** in the schema). Calls `auth.api.updateUser` with `query: { id: userId }` and request headers (session cookie). **No try/catch** — a thrown adapter error is Next’s default overlay. Settings client `if (!name)` does not `.trim()`, so `" "` reaches Zod and can be stored. Bio / avatar / email are not written here. |
| `updateUserPassword(userId, newPassword)` | `src/actions/user.ts` | Hashes via `auth.$context.password.hash`, then `internalAdapter.updatePassword(userId, hash)`. Zod password min **1**. Does not verify the current password. Uses the id from the settings page, not a server-side ownership check. Catch includes the thrown `error` object on the return value. |
| `updateUserOnboardingStatus(status, userId)` | `src/actions/onboarding.ts` | Sets `User.onboardingCompleted`. No ownership check. Revalidates `/dashboard`. Catch returns Prisma’s `error.message`. |

Account deletion is **not** a server action. Settings calls `authClient.deleteUser()` (better-auth HTTP handler). The `userId` prop on `DeleteAccountDialog` is unused.

## Data helpers (reads)

Used by server components. They do not revalidate and do not take a session.

| Helper | File | Query |
| --- | --- | --- |
| `getPalmlet` | `src/lib/data/palmlet.ts` | One palmlet + tags + variables. `findUnique` miss returns `{ success: true, data: null }`. Catch return **omits** `success` (editor treats that as `notFound()`). |
| `getFolderPalmlets` | same | Folder templates, `updatedAt` desc. Unknown folder → `{ success: true, data: [] }`. Catch → `{ success: false, data: [] }` — the folder page still shows the in-page Error heading because it checks `success`, not emptiness. |
| `getFolderInfo` | same | Folder + palmlets + user. Unknown folder → `{ success: true, data: null }`. Catch → `{ success: false, data: null }`. **No `userId` filter.** |
| `getUserPalmlets` | same | All of a user’s palmlets — **defined, never called** |
| `getRecentlyEditedPalmlets` | same | `take: 3`, `updatedAt` desc (dashboard). Catch omits `data`; dashboard then hides Recently Edited. |
| `getUserOnBoardingStatus` | same | `onboardingCompleted` boolean. Catch returns `{ success: false, data: false }` (unlike helpers that omit `data`). A missing user is still `success: true` with `data: undefined`. Dashboard uses `onboardingStatus ?? false` and does **not** check `success`, so a fetch failure or missing user re-shows **Take Tour**. |
| `getLatestPalmlets` | `src/lib/data/community.ts` | Latest 10 shared posts (includes author `email`). Catch omits `data`. |
| `getPopularPalmlets` | same | Top 10 by upvotes. Success/error **messages say “trending”**. Fetched on `/community`, unused by feed state. Catch omits `data`. |
| `getUserWithPalmlets` | `src/lib/data/user.ts` | User + nested folders/palmlets. Catch omits `success` / `data`. |
| `getUserInfo` | same | Name, email, image, dates, **`emailVerified`**. Does not select `id`; settings merges `session.user.id`. Settings types `emailVerified` but does not render it. Catch omits `data`. Settings then shows “User not found”; the sidebar AvatarFallback initials go empty (no layout crash). |
| `getTopTemplates` | `src/lib/data/leaderboard.ts` | Shared posts, upvotes desc, take 10 |
| `getTopCreators` | same | Users by share **count** desc, take 10; also sums `totalUpvotes`. Users with zero shares fill remaining slots. Live creator rows show `sharedPalmlets.length`, not that sum. |

## Constraints to keep in mind

- Personal tags from `AddTagsDialog` are **lowercased** and capped at **10**. Those rules are **dialog-only** — `createPalmletSchema` / `updatePalmletSchema` / `addTagsToPalmlet` do not lowercase or cap. Save is disabled until the chip list differs from `existingTags`. Community share tags are the Prisma enum (max 5, **min 0**) and are **not** lowercased. The share dialog only requires title and content before submit, then closes even when the action returns `{ success: false }`.
- Folder-list tag chips are an **OR** filter (`some` selected tag matches). Community tag chips are an **AND** filter (`every` selected tag must be on the post).
- `Palmlet_Tag.tagName` and `Palmlet_Variable.variableName` are globally unique. `connectOrCreate` shares rows across users.
- Deleting a palmlet does not delete the tag/variable catalog rows (many-to-many).
- Editor save re-sends `templateData.tags` from page load; tag edits happen on the folder list, not in the editor.
- Variable regex is not identical everywhere: editor uses `/{{(.*?)}}/g` (can match empty `{{}}`); `detectVariables` / `UseTemplateDialog` use `/\{\{([^}]+)\}\}/g` (at least one character inside).
