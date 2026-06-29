# Family Quest — Developer Guide

A concise technical guide for working on Family Quest. For the product rationale
behind any decision, see the frozen documents in `docs/`
(`ProductVision.md`, `ProductDiscovery.md`, `ImplementationRoadmap.md`).

## Stack

React Native + Expo (TypeScript) with Expo Router on the client; Supabase
(managed PostgreSQL, row-level security) as the backend. No global state library;
screen-local state plus a few small modules in `lib/`.

## Project structure

```
app/          Expo Router routes (UI). Two groups: (parent) tabs, (child) stack.
              setup/ is the first-run onboarding stack. _layout.tsx exports the
              router ErrorBoundary.
components/    Shared UI primitives (ui.tsx) and the friendly error screen.
lib/          Non-UI app code:
  data/       The ONLY path to Supabase — typed CRUD per entity + thin wrappers
              over database functions. context.ts sets the per-request family
              scope (RLS). index.ts is the barrel.
  session.ts, active-profile.ts   Family resolution + which child is active.
  quests.ts, rewards-view.ts, approvals.ts, history-view.ts   Derivations and
              view-model assembly consumed by screens.
  offline-queue.ts   Offline "mark done" queue + sync.
supabase/     migrations/ (0001–0007), seed.sql, README.md (data model docs).
scripts/      check-supabase.ts — CLI connectivity smoke check.
__tests__/    Unit tests (mock the data layer) + one env-gated integration suite.
store/        Listings, privacy disclosures, QA + release checklists.
assets/       App art (add real files per assets/README.md before a release build).
docs/         Frozen product documents.
```

Architectural rule to preserve: **UI stays thin; business rules have one
authoritative home.** Points award/deduct and affordability live in database
functions; balance in `child_points_balance()`; "quests today" in `lib/quests.ts`;
affordability/reserve in `lib/rewards-view.ts`; PIN hashing in `lib/data/pin.ts`.
Screens call these — they never recompute points or duplicate rules. All Supabase
access goes through `lib/data/`.

## Running locally

```bash
npm install
cp .env.example .env        # then fill in Supabase values (see below)
npm run ios                 # iOS simulator
npm run android             # Android emulator
npm start                   # Expo dev server (pick a target)
```

Prerequisites: Node 20+, and for device runs the platform toolchains (Xcode /
Android Studio) or Expo Go on a physical device.

## Environment variables

Read from the environment and surfaced to the app via `app.config.ts` → `extra`.
Defined in `.env` (gitignored; never commit):

- `EXPO_PUBLIC_SUPABASE_URL` — your Supabase project URL.
- `EXPO_PUBLIC_SUPABASE_ANON_KEY` — the **anon (public)** key. Never the service
  role key.

See `.env.example` for the template.

## Supabase setup

1. Create a Supabase project; copy its URL and anon key into `.env`.
2. Apply the schema with the Supabase CLI:
   ```bash
   supabase db reset      # local stack: runs all migrations + seed.sql
   # or, against a linked project:
   supabase db push
   ```
3. Verify connectivity:
   ```bash
   set -a; . ./.env; set +a
   npm run smoke:supabase
   ```

The data model, RLS approach, and the points rules are documented in
`supabase/README.md`. Migrations are sequential and must be applied in order;
`0002` enables row-level security, and `0005`/`0006` define the balance and
approval functions.

## Testing

```bash
npm run lint        # ESLint
npm run typecheck   # tsc --noEmit
npm test            # Jest unit + component tests
```

- Unit tests mock the data layer, so they run without a backend and are what CI
  executes (`.github/workflows/ci.yml`).
- Integration tests (`__tests__/*.integration.test.ts`) exercise multi-family
  isolation and the approval/redemption loops against a **real** Supabase. They
  **skip automatically** when Supabase env vars are absent. To run them: configure
  `.env`, apply migrations, load the env (`set -a; . ./.env; set +a`), then
  `npm test`.

## Build process

Release builds are produced with Expo/EAS. Before building:

1. Add real app art to `assets/` (see `assets/README.md`) — the build references
   `icon.png`, `adaptive-icon.png`, and `splash.png`.
2. Confirm `app.config.ts` version and native build numbers (currently `1.0.0`,
   iOS `buildNumber 1`, Android `versionCode 1`).
3. Point the build at the production Supabase project via env/EAS secrets.

Then follow `store/RELEASE_CHECKLIST.md` for signing and submission, and
`store/QA_CHECKLIST.md` for device QA. Privacy answers come from
`store/PRIVACY_DISCLOSURES.md`.

## Where future features should be implemented

The MVP is frozen; new features require an explicit product decision and a
corresponding update to the (currently frozen) Discovery document before work
begins. When that happens, follow the existing seams:

- **New data or rules** → add a migration in `supabase/migrations/` and a database
  function for any rule that mutates points or enforces invariants; expose it
  through a thin wrapper in `lib/data/`. Keep the rule in one place.
- **New derivations / view-models** → a module in `lib/` (mirroring `quests.ts`,
  `rewards-view.ts`), consumed by screens. Don't put derivations in components.
- **New screens** → a route under the correct group: parent-only under
  `app/(parent)/` (nested + `href: null` if it shouldn't be a tab), child-facing
  under `app/(child)/`. Preserve mode separation — no parent destination reachable
  from child mode.
- **Shared UI** → extend `components/ui.tsx` rather than re-styling per screen.
- **Auth (when it arrives)** → the per-request family scope is centralized in
  `lib/data/context.ts` and the bootstrap RPCs; migrating from PIN-gate to
  per-user accounts should localize there. Re-run the isolation integration test.

Specific deferred items and their rationale are listed under Future Considerations
in `docs/ProductDiscovery.md` and the recommendations in `RC2_REVIEW.md`.
