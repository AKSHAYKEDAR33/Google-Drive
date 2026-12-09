# Drive: a Google Drive clone (React + Supabase)

A working Drive-style app built from the data-structure analysis in *"A Structural Analysis of Data Architecture in Google Drive"*.
Everything server-side lives in Supabase: **Auth** (users), **Postgres + RLS** (folders, files, sharing, notifications), **Storage** (file bytes) and **Realtime** (live notifications).

## Setup (about 5 minutes)

1. Create a project at [supabase.com](https://supabase.com).
2. Open **SQL Editor → New query**, paste all of `supabase/schema.sql`, and run it. This creates the tables, access-control policies, triggers, the private `drive` storage bucket and realtime publications.
3. **Authentication → Providers → Email**: for quick local testing, turn off "Confirm email" (otherwise new users must click a confirmation link first). Google sign-in is optional; enable it under Providers if you want the "Continue with Google" button to work.
4. **Project Settings → API**: copy the Project URL and the `anon` public key.
5. In this folder:
   ```bash
   cp .env.example .env        # then paste the URL and anon key
   npm install
   npm run dev
   ```
6. Open http://localhost:5173, create two accounts (use a second browser or a private window) to try sharing.

## Features and where each paper structure lives

| Drive feature | Structure (paper) | Frontend | Backend (Supabase) |
|---|---|---|---|
| **Sharing & collaboration** (Share dialog, Shared with me, inherited access) | Directed graph, hash-indexed adjacency list + reverse index (`src/ds/PermissionGraph.js`) | `ShareDialog`, `Shared` page, button gating via `can()` | `permissions` table = graph edges; `has_access()` walks the parent chain; RLS enforces it |
| **Suggested files & folders** (Home) | Max-heap with position index, top-K (`src/ds/MaxHeap.js`, `src/lib/scoring.js`) | `SuggestedSection` | `activity` table (open count and time), `share_count` kept by trigger |
| **Upload queue** (progress panel, ordered, retries) | FIFO linked-list queue (`src/ds/Queue.js`, `src/lib/UploadManager.js`) | `UploadPanel`; file and **folder** upload, drag and drop | Storage bucket `drive` at `<user-id>/<file-id>` |
| **Notifications** (bell, unread badge) | Doubly linked list + hash map; unread = `last_seq − last_read_seq` (`src/ds/NotificationList.js`) | `NotificationBell` | `notifications` table, sequence trigger, Realtime |
| **Undo / redo** (Ctrl+Z, toast "Undo") | Two stacks of command objects, ring-buffer capped at 100 (`src/ds/UndoManager.js`) | Top bar buttons, toast, keyboard | rename / move / trash / create folder are reversible |
| **Folders** | Rooted tree, path in O(h), cycle check on move (`src/ds/FolderTree.js`) | Breadcrumbs, Move dialog, drag onto folders | `prevent_folder_cycle` trigger |
| **File lookup** | Hash table with chaining and resize (`src/ds/HashIndex.js`) | `fileIndex` / `folderIndex` in `DriveContext` | — |

Also included: My Drive, Home, Recent, Starred, Bin (30-day countdown, restore, delete forever, empty bin), search with type filters, list/grid views, sort by name/date/size, right-click menus, file preview (images, video, audio, PDF, text), downloads through signed URLs, storage meter, rename, and star.

## Security model

* Every table has Row Level Security. A user sees an item only if they own it or hold a `viewer`+ edge on it or on a parent folder.
* Only owners can share, trash, or permanently delete. Editors can rename, move and upload into shared folders.
* Storage objects are private; downloads and previews use short-lived signed URLs, and the storage policy reuses the same `has_access()` check.
* `profiles` are visible only for yourself and for people you share items with (or who own items shared with you). Sharing finds users by exact email through the `find_user_by_email` RPC.

## Notes and limits

* Notification badge: the "mark all as read" path uses the single-assignment counter from the paper; marking one alert read flips its flag and decrements the in-memory counter in O(1).
* The 30-day bin is enforced in the UI (countdown); automatic purge needs a scheduled job (e.g. `pg_cron`) if you want it server-side.
* Groups (user → group → folder inheritance) from the paper's graph model are not implemented; the graph supports users and the folder parent chain.
* Supabase's free plan caps uploads at 50 MB per file (the bucket is configured for this) and lists at 1,000 rows per query. For very large drives, add pagination to `DriveContext.load`.
