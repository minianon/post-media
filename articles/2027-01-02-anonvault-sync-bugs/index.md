---
title: "How I Built AnonVault: The Two Bugs That Taught Me More Than the Features (2027)"
subtitle: A local-first React + Supabase workspace, a sync race that made new cards vanish, and one Postgres rule that kept my "private" tables public.
cover: https://raw.githubusercontent.com/minianon/post-media/main/articles/2027-01-02-anonvault-sync-bugs/img/cover-hld.png
tags: [webdev, javascript, database, programming]
crosspost_at: 2027-01-03T18:00:00+05:30
---

Most "how I built it" posts show you the features. What I actually learned building my private workspace came from two bugs: one that quietly deleted things I had just typed, and one that left my private data readable by anyone after I thought I'd locked it down.

This is the story of [AnonVault](https://vault.minianon.in) ([source on GitHub](https://github.com/minianon/AnonVault)), my private daily workspace, and the two fixes that changed how I think about sync and security.

## What AnonVault is

AnonVault is a keyboard-first workspace for running my day. It has a Today screen, Calendar, Meetings, a Checklist with recurring tasks and subtasks, a kanban-style Board, Focus timers, Ideas, Hackathon deadlines and Notes. `Ctrl + K` opens a command palette where `renew passport in 2 weeks` becomes a dated Board card.

The stack is intentionally boring:

- **React + Vite**, installable as a PWA
- **Supabase** for Postgres, Auth, Realtime and Storage (for idea images)
- **localStorage** on every device as the first place a write lands

There's no backend of my own. The browser talks to Supabase directly, which matters a lot for the second bug.

![AnonVault high-level design: React app writes to localStorage first, uploads to Supabase Postgres with RLS, and Realtime pushes changes back](https://raw.githubusercontent.com/minianon/post-media/main/articles/2027-01-02-anonvault-sync-bugs/img/cover-hld.png)
*AnonVault v2: every write lands on the device first, then syncs to Supabase; Realtime tells other devices to re-sync.*

## Why local-first

I wanted the app to feel instant and to keep working on a bad connection. So every section follows the same rule: **write to localStorage first, show it in the UI right away, then mirror it to Supabase.**

If the upload fails, the row goes into a **pending queue** and is retried on the next load instead of being overwritten by the server copy. That came from a real bug. In the commit that fixed "subtask ticks not saving", tasks became local-first with a pending queue, task operations started running one at a time (so rapid clicks and background reloads can't clobber each other), and one rejected row stopped blocking every other upload in the table.

Then I wanted a second device to see changes without a refresh. The app now subscribes to **Supabase Realtime** and re-syncs **only the table that changed**, debounced. Coming back to the window re-syncs at most every 5 seconds, and a timer catches anything Realtime missed: every minute while Realtime isn't connected, every 5 minutes otherwise.

That's a lot of syncing. More syncing means more chances for two things to happen at the same time, and that's where bug #1 was hiding.

## Bug #1: the card that vanished while I was typing

This was the symptom: add a new item while a sync is in flight, and sometimes it just disappears. Edits could also get replaced by an older server copy, and a daily note typed during a sync could get reverted.

Here's what `sync()` did:

1. Ask Supabase for every row in the table (`select('*')`).
2. When the reply arrives, compare it with what the device knows **now**.
3. If a row was synced before but the server doesn't have it, treat it as **deleted on another device** and remove it locally.

Step 3 is the right rule, but it was judged against the wrong moment. The server's reply reflects **when the query ran**, not when it came back. Walk through it:

![Timeline of the sync race: sync query starts, user adds a card, the upload finishes first, the old reply arrives without the card, and the card is treated as deleted](https://raw.githubusercontent.com/minianon/post-media/main/articles/2027-01-02-anonvault-sync-bugs/img/sync-race.png)
*The race: the new card's upload finishes before the stale reply arrives, so the card looks "synced but missing".*

The new card gets saved locally and uploaded. If that upload finishes before the sync's reply comes back, the card is already marked "synced" and no longer "pending". Then the old reply shows up without it. To the sync code that looks exactly like "this was synced and now it's gone, so someone deleted it." It gets removed from the device that just created it.

No error, no crash, just missing data. That's the worst kind of bug.

### The fix: judge the reply against a snapshot from before the query

The fix is small once you see it. Each sync now:

- **Snapshots** the synced and pending state **before** sending the query.
- Keeps a **list of rows changed while it waits** (every `pushRow` / `pushDelete` notes itself into every in-progress sync).
- Leaves those rows alone when the reply arrives.

![Simplified sync() from localStore.js: snapshot synced and pending state before the query, track rows changed during the sync, keep new or edited rows](https://raw.githubusercontent.com/minianon/post-media/main/articles/2027-01-02-anonvault-sync-bugs/img/sync-fix.png)
*A simplified version of the fix in src/services/localStore.js: snapshot first, then compare.*

The key line is the `localOnly` filter. A missing row is kept (and uploaded) if it **wasn't synced before this sync began**, or if it was edited here. It uses `syncedBefore`, not the synced state read after the await. The same idea went into settings and daily notes too.

What I like about this commit is how it was checked. It wasn't "clicked around and it seems fine." The commit describes a **two-device simulation of the real sync code against a fake server that answers as of query time**. Eleven scenarios pass, and the add/edit-during-sync cases failed before the fix. If your bug is a race, your test has to be able to produce the race.

## Bug #2: "owner-only" tables that were still public

The second bug is scarier, and it's a direct result of "no backend of my own".

In a Supabase app the **anon key ships inside the website**. Anyone can open DevTools and find it. What protects your data is **Row Level Security (RLS)** in Postgres. Until migration `010`, every AnonVault table had RLS off. The passcode on the app was only a screen lock; it never protected the data.

So I shipped a proper fix:

- A **Sign in** screen (Supabase email + password, once per device) before the passcode.
- An `app_owner` table holding exactly one user id, and an `is_owner()` function.
- Migration `010` turns on RLS for every table and adds one policy, `owner_all`: only the owner can read or write.
- Image uploads, updates and deletes in Storage are owner-only too.

And then it didn't fully work. After `010` ran, `applications`, `ideas`, `tasks` and `task_completions` were **still readable with the public key**.

### Why: Postgres OR-s your policies together

This is the part every backend developer should know. **Permissive RLS policies on the same table are combined with OR.** If a table has one policy saying "only the owner" and an older one saying `USING (true)` ("Open Access"), a row is visible if *either* passes. `true` always passes.

My migration did `DROP POLICY IF EXISTS owner_all` and then created `owner_all`. It cleaned up its own policy but never touched the older "Open Access" ones already on those tables. Adding a strict policy next to an open one doesn't make the table strict.

![The fixed migration: loop over pg_policies, drop every policy on the table, then create only owner_all using is_owner()](https://raw.githubusercontent.com/minianon/post-media/main/articles/2027-01-02-anonvault-sync-bugs/img/policy-fix.png)
*Migration 010, fixed: drop every existing policy on each table, then add only the owner policy. Safe to re-run.*

The fix reads every policy name from `pg_policies` for each table, drops all of them, and then adds only `owner_all`. It's safe to re-run, and the same block was appended to `setup_full.sql` so a re-run stays locked too.

## What I'd tell you if you're building something similar

**1. Be precise about what "now" means in sync code.** Any time you `await` a network call and then compare the result with local state, ask whether you're comparing against the state from before the call or after it. Snapshot before the await.

**2. Track in-flight changes explicitly.** A "pending" flag isn't enough when an upload can finish before the read that started earlier. Keep a set of rows touched during the sync.

**3. Reproduce races with a fake server.** A fake that answers "as of query time" let me write the failing scenario first. Then the fix had something real to pass.

**4. Your client key is public. Plan for it.** With Supabase, Firebase or anything similar, the only real wall is the database rules. A PIN screen is just UI.

**5. Audit all your RLS policies, not just the one you wrote.** Run `SELECT * FROM pg_policies WHERE schemaname = 'public';` on your project today. If you see `USING (true)` next to a strict policy, your table is open.

**6. Make migrations idempotent.** "Drop everything, then add exactly what I want" is easier to reason about than "drop the one I remember."

## Wrapping up

Neither of these bugs would come up in a feature demo. The app looked fine, the lock screen looked secure, and cards looked saved. That's why I think building a real project you use every day beats a tutorial clone. The bugs you find there are the same ones interviewers ask about when they say "tell me about a hard problem you solved."

If you want to go deeper on the concepts behind this (consistency, caching, replication, idempotency), I keep my notes in my [System Design playbook](https://github.com/minianon/System-Design).

Have you ever been bitten by a race condition or a security rule that wasn't doing what you thought? Tell me in the comments.
