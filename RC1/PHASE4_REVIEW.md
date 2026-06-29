# Family Quest — Phase 4 Review (Release Candidate 1)

*Status: end of Phase 4 · core vertical slice complete · prepared for full architecture, product, UX, and code review.*

This document reviews Family Quest exactly as it exists at the Phase 4 commit
(`Phase 4: Core Loop — Activities, Completion & Approval`). No code was changed to
produce it. It is the single companion to the RC1 archive.

---

## Executive Summary

### What has been completed

Phases 0–4 of the approved roadmap are implemented:

- **Foundation (P0):** React Native + Expo (TypeScript) app shell, Supabase
  project wiring, CI (lint/typecheck/test), test harness.
- **Data model & multi-family backend (P1):** relational schema for every MVP
  entity, row-level security enforcing per-family isolation, the lightweight
  parent-PIN gate, a typed data-access layer, points-on-approval /
  deduct-on-approval expressed in the model, and a derived points balance.
- **Profile chooser & mode separation (P2):** shared entry point, PIN-gated
  parent mode, barrier-free child mode, both navigation shells.
- **Parent setup (P3):** first-run onboarding, create-family (as a "family
  space"), add/edit/remove children, family management (name, PIN, inert
  History entry).
- **Core loop (P4):** parent defines activities and point values; child marks
  activities done; parent approves to award points or declines with an optional
  reason. Balances update on approval.

The result is the first **vertically complete, demonstrable** application: a real
family can run the core habit loop end to end (Discovery flows 3.4, 3.5, 3.7).

### What remains for the MVP

Three roadmap phases remain:

- **Phase 5 — Rewards:** rewards catalog (S9/S10), child request & reserved
  points (S15/S16), and reward approval on Parent Home with deduct-on-approval.
- **Phase 6 — History, basic offline & emotional polish:** History screen (S12),
  offline "mark done" with auto-sync, and the warm language/animation pass
  (Discovery §6–§7).
- **Phase 7 — Release hardening & store submission:** full QA on real devices,
  youngest-age usability validation, and store submission.

### Overall implementation status

On-track and within scope. Every screen and rule implemented so far maps to an
approved MVP goal. The backend data model was intentionally built complete in
Phase 1 (including the reward/redemption tables), so Phases 5–6 are primarily UI
and one offline-sync concern rather than new architecture. Nothing has been
executed in a real environment yet from this workspace (see Verification).

---

## Sprint Summary

> "Files created / modified" below are taken directly from each phase's commit.

### Phase 0 — Foundation & Project Setup

- **Objective:** Stand up repo, toolchain, and running shells for client and
  backend, with no product features.
- **Deliverables:** Buildable Expo app shell; provisioned Supabase wiring + a
  connectivity smoke check; CI that fails on lint/type/test; test harness;
  run/test README.
- **Files created:** `package.json`, `tsconfig.json`, `app.config.ts`,
  `babel.config.js`, `app/_layout.tsx`, `app/index.tsx` (placeholder),
  `lib/supabase.ts`, `lib/connectivity.ts`, `scripts/check-supabase.ts`,
  `jest.setup.ts`, `.eslintrc.js`, `.env.example`, `expo-env.d.ts`,
  `.github/workflows/ci.yml`, `DEVELOPMENT.md`, `__tests__/connectivity.test.ts`,
  `__tests__/placeholder.test.tsx`.
- **Files modified:** `README.md`.
- **Definition of Done status:** ⚠️ Implemented; pending execution (build/run on
  both platforms, live Supabase reachability, CI run) in a real environment.

### Phase 1 — Data Model & Multi-Family Backend

- **Objective:** Implement the relational model and per-family isolation every
  feature depends on; front-load the highest architectural risk (tenancy).
- **Deliverables:** Migrations for all MVP tables/relationships; RLS isolating
  per family; PIN as a data-layer gate; typed data-access layer with CRUD;
  seed/fixtures; automated isolation + CRUD tests.
- **Files created:** `supabase/migrations/0001_core_schema.sql`,
  `0002_row_level_security.sql`, `0003_tenant_scope_rpc.sql`,
  `0004_create_family_rpc.sql`, `0005_points_balance.sql`,
  `0006_approval_functions.sql`, `supabase/seed.sql`, `supabase/README.md`,
  `lib/data/{types,context,families,children,activities,rewards,completions,redemptions,history,pin,index}.ts`,
  `__tests__/pin.test.ts`, `__tests__/history.test.ts`,
  `__tests__/isolation.integration.test.ts`.
- **Files modified:** `jest.setup.ts`, `README.md`, `DEVELOPMENT.md`.
- **Definition of Done status:** ⚠️ Implemented; the isolation/CRUD proof exists
  as an automated integration test that runs only against a live Supabase with
  migrations applied. Pending execution.

### Phase 2 — Profile Chooser & Mode Separation

- **Objective:** Open into the shared entry point and route correctly into
  Parent or Child mode; establish the IA backbone before feature screens.
- **Deliverables:** S1 Profile Chooser with first-run state; S2 PIN entry; parent
  tab shell and child two-card shell with placeholders; routing that keeps a
  child out of parent destinations.
- **Files created:** `app/(child)/{_layout,index,quests,rewards}.tsx`,
  `app/(parent)/{_layout,activities,family,index,rewards}.tsx`, `app/pin.tsx`,
  `app/setup.tsx`, `components/ui.tsx`, `lib/active-profile.ts`,
  `lib/session.ts`, `supabase/migrations/0007_family_resolution_rpc.sql`,
  `__tests__/profile-chooser.test.tsx`.
- **Files modified:** `app/_layout.tsx`, `app/index.tsx`, `DEVELOPMENT.md`.
- **Files removed:** `__tests__/placeholder.test.tsx` (Phase 0 placeholder it
  tested was replaced by the Profile Chooser).
- **Definition of Done status:** ⚠️ Implemented; pending execution to confirm
  parent→PIN, child→child-mode, and child-cannot-reach-parent routing on device.

### Phase 3 — Parent Setup: Family, Children & Identity

- **Objective:** Let a parent create their family space and add children,
  completing onboarding flows 3.1–3.3.
- **Deliverables:** S3 Welcome, S4 Create Family, S5 Add/Edit Child, S11 Family
  Management (children, name, PIN, inert History entry).
- **Files created:** `app/setup/{_layout,index,family,child}.tsx`,
  `app/(parent)/child/[id].tsx`, `lib/data/family-admin.ts`,
  `__tests__/create-family.test.tsx`.
- **Files modified:** `app/(parent)/family.tsx`, `app/(parent)/_layout.tsx`,
  `components/ui.tsx`, `lib/session.ts`, `lib/data/index.ts`, `DEVELOPMENT.md`.
- **Files removed:** `app/setup.tsx` (single placeholder replaced by the `setup/`
  flow).
- **Definition of Done status:** ⚠️ Implemented; pending execution to confirm
  onboarding under five minutes, children appearing on the chooser, and name/PIN
  persistence.

### Phase 4 — Core Loop: Activities, Completion & Approval

- **Objective:** Deliver the first working application — define activities, mark
  done, approve to award points.
- **Deliverables:** S7 Activities List, S8 Create/Edit Activity, S13 My Quests,
  S14 Quest Detail/Mark Done, S6 Parent Home/Approvals; points awarded only on
  approval; balances update on approval.
- **Files created:** `app/(parent)/activity/[id].tsx`,
  `app/(child)/quest/[id].tsx`, `lib/quests.ts`, `lib/approvals.ts`,
  `__tests__/quests.test.ts`.
- **Files modified:** `app/(parent)/index.tsx`, `app/(parent)/activities.tsx`,
  `app/(child)/quests.tsx`, `app/(parent)/_layout.tsx`, `components/ui.tsx`,
  `DEVELOPMENT.md`.
- **Definition of Done status:** ⚠️ Implemented; pending execution to confirm
  flows 3.4/3.5/3.7 end-to-end and that points award only on approval.

---

## Project Structure

```
family-quest/
  .env.example
  .eslintrc.js
  .gitignore
  README.md
  DEVELOPMENT.md
  app.config.ts
  babel.config.js
  tsconfig.json
  expo-env.d.ts
  jest.setup.ts
  package.json
  .github/
    workflows/
      ci.yml
  app/
    _layout.tsx                    Root stack (chooser + both mode shells)
    index.tsx                      S1 Profile Chooser
    pin.tsx                        S2 Parent PIN Entry
    setup/
      _layout.tsx
      index.tsx                    S3 Welcome / First-Run Onboarding
      family.tsx                   S4 Create Family
      child.tsx                    S5 Add Child (onboarding)
    (parent)/
      _layout.tsx                  Bottom tab shell (4 tabs) + hidden editors
      index.tsx                    S6 Parent Home / Approvals
      activities.tsx               S7 Activities List
      activity/
        [id].tsx                   S8 Create/Edit Activity (new/edit/delete)
      rewards.tsx                  S9 Rewards List (placeholder — Phase 5)
      family.tsx                   S11 Family Management
      child/
        [id].tsx                   Child editor (new/edit/remove)
    (child)/
      _layout.tsx                  Stack shell (no parent route reachable)
      index.tsx                    Child home (two cards)
      quests.tsx                   S13 My Quests
      quest/
        [id].tsx                   S14 Quest Detail / Mark Done
      rewards.tsx                  S15/S16 My Rewards (placeholder — Phase 5)
  components/
    ui.tsx                         Shared screen + form primitives
  lib/
    supabase.ts                    Supabase client singleton
    connectivity.ts                Reachability check (Phase 0)
    session.ts                     Family resolution + onboarding orchestration
    active-profile.ts              Active child (session state)
    quests.ts                      Authoritative "quests for a child today"
    approvals.ts                   Parent Home view-model assembly
    data/
      types.ts                     Domain types mirroring the schema
      context.ts                   Family-scoped context (sets RLS tenant)
      families.ts                  Family create/read/update
      family-admin.ts              changeFamilyPin
      children.ts                  Child CRUD
      activities.ts                Activity CRUD + applies-to-children
      rewards.ts                   Reward CRUD
      completions.ts               Mark done + approve/decline
      redemptions.ts               Request + approve/decline
      history.ts                   Balance + history feed
      pin.ts                       Lightweight PIN hash/verify
      index.ts                     Barrel export
  scripts/
    check-supabase.ts              CLI connectivity smoke check
  supabase/
    README.md                      Data-model documentation
    seed.sql                       Local fixtures (two families)
    migrations/
      0001_core_schema.sql
      0002_row_level_security.sql
      0003_tenant_scope_rpc.sql
      0004_create_family_rpc.sql
      0005_points_balance.sql
      0006_approval_functions.sql
      0007_family_resolution_rpc.sql
  __tests__/
    connectivity.test.ts
    pin.test.ts
    history.test.ts
    quests.test.ts
    profile-chooser.test.tsx
    create-family.test.tsx
    isolation.integration.test.ts
  docs/
    ProductVision.md               (frozen)
    ProductDiscovery.md            (frozen)
    ImplementationRoadmap.md       (frozen)
```

---

## Architecture Summary

**Application architecture.** A single React Native + Expo (TypeScript)
application with a thin UI layer over a typed data-access layer, backed by
Supabase (managed PostgreSQL). The app runs in two modes — Parent and Child —
selected from a shared profile chooser, matching the Discovery IA.

**Navigation architecture.** Expo Router (file-based). The root is a stack
hosting the Profile Chooser (S1), the PIN screen (S2), the onboarding `setup/`
stack, and two route groups: `(parent)` (a four-tab bar: Home, Activities,
Rewards, Family) and `(child)` (a stack presenting two large cards). Editor
screens (`activity/[id]`, `child/[id]`, `quest/[id]`) are nested routes reached by
push; the parent editors are explicitly hidden from the tab bar. There is no
navigational path from child mode to any parent destination.

**State management.** Deliberately minimal. Screen-local React state
(`useState`) plus `useFocusEffect` to load on focus. Cross-screen session state
is held in two small modules: `lib/active-profile.ts` (which child is in child
mode) and `lib/session.ts` (resolving the single family and a scoped context).
No global store or client cache library is used yet — appropriate for the current
surface and avoids premature complexity.

**Data layer.** All database access goes through `lib/data/*`. Every
family-scoped call takes a `FamilyContext` from `withFamily(familyId)`, which
sets the per-connection tenant scope before queries run. Entity modules expose
typed CRUD; approval transitions and the balance are exposed as thin wrappers
over database functions. UI never touches Supabase directly.

**Business logic separation.** Rules have single authoritative homes:
- Point award/deduct and affordability — database functions
  (`approve_completion`, `approve_redemption`, with snapshots) only.
- Points balance — `child_points_balance()` (derived; never stored).
- "Applies to all when no assignment rows" — the data layer / schema convention.
- "A child's quests for today and their state" — `lib/quests.ts` only.
- PIN hashing/verification — `lib/data/pin.ts` only.
Screens gather input and call these; they compute no points and duplicate no
rules. `lib/approvals.ts` does display shaping only (names for the UI), not logic.

**Database architecture.** Managed PostgreSQL via Supabase. Tables: `family`,
`child`, `activity`, `activity_child` (assignment join), `reward`,
`activity_completion`, `redemption`. Completions and redemptions carry a
`pending`/`approved`/`declined` status with snapshot columns (`points_awarded`,
`points_spent`) and check constraints tying points to the approved state.
`updated_at` triggers maintain timestamps. Seven sequential migrations define the
schema, RLS, and the function set.

**Security approach.** The parent PIN is a lightweight gate (salted hash on the
family row), not an authentication system — matching the Discovery decision.
Child access is intentionally barrier-free. Two `SECURITY DEFINER` bootstrap
functions (`create_family`, `set_current_family`/`current_family_for_setup`)
exist only because no tenant scope exists at first-run; each is minimal and
cannot read another family's data.

**Multi-family isolation.** Row-level security is enabled and forced on every
table. Isolation is keyed on a per-session setting (`app.current_family_id`) set
by the data layer at the start of each scoped request; policies require a row's
`family_id` to equal the session family, so one family's data is never visible to
another. The MVP UI creates a single family, but the boundary exists from day one
so tenancy never needs retrofitting. (Proven by an automated integration test
that runs against a live database.)

---

## Known Limitations

These are intentional and outside the current roadmap position — not defects:

- **Rewards not yet usable in-app.** Reward tables and data-layer functions
  exist (Phase 1), but the rewards catalog, child request, and reward approval
  UI are Phase 5. The Rewards tab (parent) and My Rewards (child) are
  placeholders.
- **No History screen.** History data (balance + event feed) exists in the data
  layer; the History UI (S12) and the child's simplified own-history view are
  Phase 6. The Family Management entry for History is present but inert.
- **Online only.** Marking a quest done requires connectivity; the basic offline
  "mark done + auto-sync" behaviour is Phase 6.
- **No warm copy/animation pass.** Language is functional and mostly plain; the
  Discovery §6–§7 warmth/emotional pass is Phase 6. Some encouraging strings
  already appear, but the systematic pass has not been done.
- **Single family by design.** The UI creates exactly one family; multi-family is
  modelled but not surfaced.
- **No per-user accounts.** A shared-device model with a parent PIN; real
  per-user authentication is deferred (Discovery decision).
- **Family photo deferred to a default.** S4 collects a name and PIN; the
  optional family photo uses a friendly default and no image picker is wired yet
  (within Discovery §5's "optional, skippable, default provided").
- **No notifications/reminders, recurring activities, multiple caregivers, web
  build, AI, social, marketplace, analytics** — all Future/Out of Scope.

---

## Technical Debt

Honest list of shortcuts taken so far and where they live:

- **Per-request scope model.** Isolation relies on setting
  `app.current_family_id` per request via an RPC, and `loadFamilyProfiles()` /
  scoped reads assume a single connection context. This is correct for the MVP
  and migrates cleanly to `auth.uid()`-derived scoping, but it is a convention
  the data layer must uphold consistently; a future connection-pooling or
  multi-request batching change must respect it.
- **`getActivityChildIds` per activity in `lib/quests.ts`.** Quest derivation
  issues one assignment query per activity (N+1). Fine at MVP catalog sizes; a
  single grouped query is the obvious later optimization.
- **Repeated load-on-focus pattern.** Several screens repeat the
  `useFocusEffect` + `loadFamilyProfiles()` boilerplate. It is consistent and
  readable but could be factored into a hook if it grows.
- **No shared data-fetching/cache layer.** Each screen refetches on focus. This
  is intentional simplicity now; if screens begin to share data heavily, a small
  query/cache layer would reduce refetching.
- **Unit tests mock the data layer.** UI/logic unit tests mock Supabase, so they
  validate logic and wiring, not real database behaviour. The single integration
  test that exercises the real DB is environment-gated (skips without Supabase),
  so CI currently proves logic, not end-to-end persistence.
- **Nothing executed from this workspace.** Build/lint/typecheck/test/migrations
  have not been run here (no network/simulators). Correctness is established by
  static review (imports resolve, RPC names match SQL), not execution.

---

## Future Risks

Things to watch so they don't become hard later:

- **RLS scope discipline.** The whole isolation guarantee rests on every scoped
  query running after `withFamily`. If a future code path queries a table without
  scoping (or a pooling change reuses connections unexpectedly), isolation could
  silently weaken. Keep all table access behind the data layer and keep the
  integration isolation test in the validation gate.
- **Auth migration.** Moving from PIN-gate to real per-user accounts touches the
  scope mechanism. It was designed to localize that change to `context.ts` and
  the bootstrap RPCs, but it should be planned deliberately, with the isolation
  test re-run.
- **Snapshot semantics vs. editing.** Points are snapshotted at approval, and
  activities use `on delete restrict` where completions exist. Parent-facing
  delete/edit flows must steer toward archive (already supported) to avoid
  surprising "cannot delete" errors as history accumulates.
- **Offline (Phase 6) interaction with approval.** Basic offline "mark done"
  must enqueue a pending completion that later syncs into the same approval
  queue; care is needed so a delayed sync doesn't double-create or bypass the
  pending state.
- **Reading-age UX (Phase 7 risk from Discovery).** The child experience still
  leans on text in places; the youngest-age validation could force icon/colour
  changes. Worth validating early in Phase 6–7 rather than at submission.
- **N+1 and refetch patterns** could compound if the catalog or child count
  grows well beyond a typical family; cheap to fix, worth watching.

---

## Scope Check

- **Nothing outside the approved roadmap has been implemented.** Every screen
  (S1–S8, S11, S13–S14) and every rule corresponds to a Phase 0–4 deliverable.
  The reward/redemption tables created in Phase 1 are explicitly part of P1's
  "tables matching the entities the Discovery screens imply," not early Phase 5
  feature work — no reward UI or flow exists.
- **No MVP scope expansion has occurred.** No streaks, badges, levels,
  notifications, recurring activities, multi-caregiver, web, AI, social,
  marketplace, analytics, or premium features were added. Reinforcement remains
  confined to points; no game mechanics were introduced.
- **The Product Vision, Product Discovery, and Roadmap remain unchanged.** The
  three documents under `docs/` are byte-for-byte the approved versions; no
  revisions were made. (They are read-only project sources; this workspace only
  added implementation files around them.)

---

## Verification

What has been implemented versus what still requires execution in a real
development environment. Consistent with the standing agreement, no checkmark
below claims execution that did not happen — nothing has been run from this
workspace (no network, no simulators, no database).

| Check | Status |
|---|---|
| Build passes | ⚠️ Requires your environment (not executed here) |
| Lint passes | ⚠️ Requires your environment |
| Type check passes | ⚠️ Requires your environment |
| Tests pass (unit) | ⚠️ Requires your environment |
| Tests pass (integration: isolation + core loop) | ⚠️ Requires live Supabase with migrations applied |
| Database migrations apply cleanly | ⚠️ Requires your environment |
| Manual verification (flows 3.1–3.7 end-to-end) | ⚠️ Required on real iOS/Android |
| Static review (imports resolve, routes resolve, RPC names match SQL) | ✅ Done in workspace |
| Scope adherence (no roadmap deviation; docs unchanged) | ✅ Confirmed |
| Definition of Done — Phases 0–4 | ⚠️ Implemented in full; pending environment validation |

### Suggested validation order for RC1

1. `npm install`, then `npm run lint`, `npm run typecheck`, `npm test` (unit).
2. Apply migrations to a Supabase project (`supabase db reset`), seed included.
3. Configure `.env`, run `npm run smoke:supabase`, then `npm test` to include the
   environment-gated isolation + core-loop integration tests.
4. Run the app on iOS and Android; walk flows 3.1–3.7; confirm points award only
   on approval and balances update.

*End of Phase 4 Review (RC1).*
