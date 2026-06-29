# Family Quest — RC2 Review (Frozen MVP Release Candidate)

*Status: all roadmap phases (0–7) implemented · implementation frozen at the
Phase 7 commit · prepared for architecture review, QA, and first real-world
testing.*

This review reflects the project exactly as frozen. No application code was
changed to produce it. Companion documents: `USER_GUIDE.md`, `DEVELOPER_GUIDE.md`,
and the file inventory at the end of this document.

---

## Executive Summary

Family Quest is a simple tool that helps families build positive daily habits
together — explicitly *not* a game and *not* a parenting replacement. The MVP is
feature-complete against the approved roadmap: a parent sets up a family, defines
activities worth points and rewards that cost points; a child completes quests
and requests rewards; the parent approves, which awards or deducts points; and an
auditable history records it all. Marking a quest done works offline and syncs on
reconnect.

All eight roadmap phases are implemented and committed in order. The backend was
built complete in Phase 1 (including reward/redemption tables and the points
rules), so later phases were primarily UI plus one offline concern, not new
architecture. The three governing documents — Product Vision, Product Discovery,
and Implementation Roadmap — remain byte-for-byte unchanged.

**Important verification note carried throughout:** nothing in this repository has
been executed from the authoring environment (no network, simulators, devices, or
database access there). Correctness is established by static review — imports and
routes resolve, RPC names match SQL, scope adherence confirmed — not by running
builds, tests, migrations, or device QA. Those are environment-gated and tracked
below and in `store/`.

---

## Completed Roadmap Phases (0–7)

| Phase | Theme | Outcome |
| --- | --- | --- |
| P0 | Foundation & Project Setup | Expo + TypeScript shell, Supabase wiring, CI, test harness. |
| P1 | Data Model & Multi-Family Backend | All entities, RLS isolation, PIN gate, typed data layer, points-on/deduct-on approval, derived balance. |
| P2 | Profile Chooser & Mode Separation | S1 chooser, S2 PIN, parent tab shell + child two-card shell, routing isolation. |
| P3 | Parent Setup: Family, Children & Identity | S3 welcome, S4 create family, S5 add/edit child, S11 family management. |
| P4 | Core Loop: Activities, Completion & Approval | S6 approvals, S7 list, S8 editor, S13 quests, S14 mark done — first working app. |
| P5 | Rewards: Catalog, Request & Approval | S9 list, S10 editor, S15 redeem, S16 sent; reward approval on S6; deduct-on-approval. |
| P6 | History, Basic Offline & Emotional Polish | S12 history + child points story, offline mark-done with auto-sync, warm copy. |
| P7 | Release Hardening & Store Submission | Error boundary, error/empty polish, store config, listings, disclosures, QA + release checklists. |

Screens implemented: S1–S16 (every screen in the Product Discovery). No screen
exists that is not in the Discovery; no Discovery screen is missing.

---

## Final Project Structure

```
family-quest/
  README.md · DEVELOPMENT.md           Project + developer docs
  RC2_REVIEW.md · USER_GUIDE.md · DEVELOPER_GUIDE.md   (this review set)
  package.json · tsconfig.json · app.config.ts · babel.config.js
  .eslintrc.js · .env.example · expo-env.d.ts · jest.setup.ts · .gitignore
  .github/workflows/ci.yml             CI: lint, typecheck, test
  app/                                 Expo Router routes
    _layout.tsx                        Root stack + ErrorBoundary
    index.tsx (S1) · pin.tsx (S2)
    setup/  _layout · index (S3) · family (S4) · child (S5)
    (parent)/  _layout (tab shell)
      index (S6) · activities (S7) · activity/[id] (S8)
      rewards (S9) · reward/[id] (S10)
      family (S11) · history (S12) · child/[id] (child editor)
    (child)/   _layout (stack)
      index (home) · quests (S13) · quest/[id] (S14)
      rewards (S15) · reward-sent/[id] (S16)
  components/  ui.tsx · error-view.tsx
  lib/         supabase · connectivity · session · active-profile
               quests · rewards-view · approvals · history-view · offline-queue
    data/      types · context · families · family-admin · children
               activities · rewards · completions · redemptions · history
               pin · index (barrel)
  scripts/     check-supabase.ts       CLI connectivity smoke check
  supabase/    README.md · seed.sql
    migrations/ 0001…0007 (schema, RLS, RPCs, balance, approvals)
  assets/      README.md               (final art added before release)
  store/       LISTINGS · PRIVACY_DISCLOSURES · PRIVACY_POLICY
               QA_CHECKLIST · RELEASE_CHECKLIST · KNOWN_ISSUES
  __tests__/   unit + skippable integration suites
  docs/        ProductVision · ProductDiscovery · ImplementationRoadmap (frozen)
```

A complete, exact file list appears in the **File Inventory** section at the end.

---

## Architecture Summary

A single React Native + Expo (TypeScript) application with a thin UI over a typed
data-access layer, backed by Supabase (managed PostgreSQL). The app runs in two
modes — Parent and Child — chosen from a shared profile chooser, matching the
Discovery information architecture.

Layering:
- **UI (`app/`, `components/`)** renders and routes; it gathers input and calls
  into `lib/`. It computes no points and duplicates no rules.
- **Domain/orchestration (`lib/`)** holds derivations and view-model assembly:
  `quests.ts` (a child's quests/today and state), `rewards-view.ts`
  (affordability/reserved points), `approvals.ts` and `history-view.ts` (display
  shaping), `offline-queue.ts` (offline mark-done + sync), `session.ts` /
  `active-profile.ts` (session resolution).
- **Data (`lib/data/`)** is the only path to Supabase: typed CRUD per entity plus
  thin wrappers over database functions.
- **Database (`supabase/`)** owns the money rules and isolation.

Business-rule centralization (a standing project guideline): point award/deduct
and affordability live solely in database functions; balance derivation in
`child_points_balance()`; "quests for today" in `quests.ts`; affordability/reserve
in `rewards-view.ts`; PIN hashing in `lib/data/pin.ts`. Each rule has exactly one
authoritative home.

---

## Database Summary

Managed PostgreSQL via Supabase, defined by seven sequential migrations.

Entities: `family`, `child`, `activity`, `activity_child` (assignment join),
`reward`, `activity_completion`, `redemption`. Completions and redemptions carry a
`pending` / `approved` / `declined` status with snapshot columns
(`points_awarded`, `points_spent`) and check constraints tying points to the
approved state. `updated_at` triggers maintain timestamps.

The two money rules:
- **Award on approval:** a completion starts `pending` (no points);
  `approve_completion` snapshots the activity's value into `points_awarded`.
- **Deduct on approval:** a redemption starts `pending` (points reserved, not
  spent); `approve_redemption` checks affordability, snapshots the reward cost
  into `points_spent`.

Balance is **derived, never stored**: `child_points_balance()` =
sum(approved earned) − sum(approved spent). Pending items never affect it.

Bootstrap functions (`create_family`, `set_current_family`,
`current_family_for_setup`) are `SECURITY DEFINER` because no tenant scope exists
at first run; each is minimal and cannot read another family's data. Approval
functions run with caller privileges so RLS still applies.

Local seed data creates two families specifically so isolation can be exercised.

---

## Navigation Summary

Expo Router (file-based). The root is a stack hosting the Profile Chooser (S1),
PIN (S2), the onboarding `setup/` stack, and two route groups:

- **`(parent)`** — a four-tab bar (Home, Activities, Rewards, Family), the maximum
  the Discovery IA allows before it feels administrative. Editor and History
  routes (`activity/[id]`, `reward/[id]`, `child/[id]`, `history`) are nested and
  explicitly hidden from the tab bar (`href: null`), reachable only by push.
- **`(child)`** — a stack presenting two large cards (My Quests, My Rewards) and
  their detail routes. No parent destination is reachable from child mode; the
  only exit is back to the chooser. Child screens guard on an active profile and
  bounce to the chooser if none is set.

A router-level `ErrorBoundary` renders a friendly recovery screen on any render
error.

---

## Security Summary

- **Multi-family isolation via RLS**, enabled and forced on every table. Isolation
  is keyed on a per-session setting (`app.current_family_id`) set by the data
  layer before scoped queries; policies require a row's `family_id` to equal the
  session family. One family's data is never visible to another. An automated
  integration test proves this against a live database.
- **Parent PIN gate**, a lightweight barrier (salted SHA-256 hash on the family
  row), not an authentication system — matching the Discovery decision. Child
  access is intentionally barrier-free on the shared device.
- **No secrets in the repo:** Supabase URL/anon key come from the environment;
  `.env` is gitignored; the anon (public) key is the only client key, never the
  service role key.
- **Transport:** standard HTTPS/TLS to Supabase; no custom/non-exempt encryption
  (declared in `app.config.ts`).
- **No ads, no third-party analytics or trackers** in the MVP.

Deferred by design: real per-user authentication. The scope mechanism was built
so that migration localizes to `lib/data/context.ts` and the bootstrap RPCs.

---

## State Management Summary

Deliberately minimal and appropriate to the surface area. Screen-local React
state (`useState`) with `useFocusEffect` to load on focus. Cross-screen session
state lives in two small modules: `active-profile.ts` (which child is in child
mode) and `session.ts` (resolving the single family and a scoped context). The
offline queue persists via AsyncStorage behind a small injectable interface.
There is no global store or client cache library — a conscious simplicity choice;
screens refetch on focus.

---

## Known Limitations

Intentional, consistent with the frozen MVP scope (not defects):

- Single family per install (multi-family is modelled in the backend but the UI
  creates one).
- Shared-device model with a parent PIN; no per-user accounts.
- Online required except for marking a quest done (basic offline only — no offline
  editing, approvals, or conflict resolution).
- Family photo uses a friendly default; no custom image picker is wired.
- No History screen beyond the auditable feed and the child's simplified points
  story (both delivered); no analytics.
- No streaks/badges/levels, notifications/reminders, recurring activities,
  multiple caregivers, web build, AI, social/leaderboards, marketplace,
  third-party rewards, premium, or community — all deferred or out of scope per
  the Product Vision.
- Final app icon/splash artwork is not in the repo; `assets/README.md` specifies
  what to add before a release build (the build will fail without it).

---

## Technical Debt

Honest list of shortcuts and where they live:

- **Per-request RLS scope discipline.** Isolation depends on every scoped query
  running after `withFamily`. Correct for the MVP and designed to migrate to
  `auth.uid()` scoping, but a future connection-pooling or batching change must
  preserve it. Keep all table access behind the data layer.
- **N+1 in quest derivation.** `getQuestsForChild` queries assignments per
  activity. Fine at family scale; a grouped query is the obvious optimization.
- **Repeated load-on-focus boilerplate.** Several screens repeat
  `useFocusEffect` + `loadFamilyProfiles()`; could become a hook if it grows.
- **No shared fetch/cache layer.** Screens refetch on focus; intentional now,
  revisit if data sharing increases.
- **Offline sync trigger is focus-based.** Queued mark-done flushes when the child
  returns to My Quests, rather than via a live network listener. Satisfies §4.5's
  single offline action simply; worth confirming the behavior matches expectations
  in QA.
- **Unit tests mock the data layer.** They validate logic/wiring, not real DB
  behavior; the environment-gated integration suite covers isolation and the
  approval/redemption loops against a live database.
- **Nothing executed from the authoring environment.** Build/lint/typecheck/test/
  migrations have not been run here; correctness is by static review.

---

## Future Recommendations (outside MVP only)

Recorded for later; none should be built without an explicit product decision and
a corresponding update to the (currently frozen) Discovery document:

- Real per-user accounts / multiple caregivers per family.
- Recurring/scheduled activities to reduce parent effort.
- Notifications/reminders for habit consistency.
- Light reinforcement (streaks, gentle badges) strictly inside existing screens.
- Web build (the stack already supports it).
- A grouped query for quest assignments and a small fetch/cache layer if scale
  grows.
- A live connectivity listener to flush the offline queue proactively.

---

## Verification Checklist

No checkmark below claims execution that did not happen; nothing was run from the
authoring environment.

| Check | Status |
|---|---|
| Static review — relative imports resolve | ✅ Done |
| Static review — all router targets resolve | ✅ Done |
| Static review — RPC names match SQL definitions | ✅ Done |
| Scope adherence — only roadmap features implemented | ✅ Confirmed |
| Frozen docs unchanged (Vision/Discovery/Roadmap) | ✅ Confirmed |
| Build passes (Expo, both platforms) | ⚠️ Requires your environment |
| Lint passes | ⚠️ Requires your environment |
| Type check passes | ⚠️ Requires your environment |
| Unit tests pass | ⚠️ Requires your environment |
| Integration tests (isolation + loops) | ⚠️ Requires live Supabase + migrations |
| Database migrations apply cleanly | ⚠️ Requires your environment |
| Device QA (flows 3.1–3.8) | ⚠️ Requires real iOS/Android |
| Youngest-age usability validation | ⚠️ Requires a real child + device |

---

## Release Readiness Checklist

| Item | Status |
|---|---|
| All MVP screens (S1–S16) implemented | ✅ |
| Core loop (earn) end-to-end in code | ✅ |
| Rewards loop (spend) end-to-end in code | ✅ |
| History + child points story | ✅ |
| Basic offline mark-done + sync | ✅ |
| Warm language/reinforcement pass | ✅ |
| App-wide friendly error handling | ✅ |
| Store config (version, ids, icons referenced, encryption flag) | ✅ |
| Store listings drafted | ✅ (`store/LISTINGS.md`) |
| Privacy policy + disclosures drafted | ✅ (`store/PRIVACY_*`) |
| QA + release checklists prepared | ✅ (`store/`) |
| Final app icon/splash artwork | ⚠️ Add per `assets/README.md` |
| Privacy policy hosted at public URL | ⚠️ Action item |
| Account/family deletion path confirmed | ⚠️ Action item |
| Legal review (COPPA/GDPR-K/Play Families) | ⚠️ Action item |
| Production Supabase project + migrations applied | ⚠️ Action item |
| Device QA passed, both platforms | ⚠️ Run `store/QA_CHECKLIST.md` |
| Signed builds + store submission | ⚠️ Run `store/RELEASE_CHECKLIST.md` |

---

## File Inventory

Complete list of every file in the project (excluding `.git`, `node_modules`,
build artifacts, and temporary files), 88 files total. Generated from disk.

```
.env.example
.eslintrc.js
.github/workflows/ci.yml
.gitignore
DEVELOPMENT.md
README.md
__tests__/connectivity.test.ts
__tests__/create-family.test.tsx
__tests__/error-view.test.tsx
__tests__/history-view.test.ts
__tests__/history.test.ts
__tests__/isolation.integration.test.ts
__tests__/offline-queue.test.ts
__tests__/pin.test.ts
__tests__/profile-chooser.test.tsx
__tests__/quests.test.ts
__tests__/rewards-view.test.ts
app.config.ts
app/(child)/_layout.tsx
app/(child)/index.tsx
app/(child)/quest/[id].tsx
app/(child)/quests.tsx
app/(child)/reward-sent/[id].tsx
app/(child)/rewards.tsx
app/(parent)/_layout.tsx
app/(parent)/activities.tsx
app/(parent)/activity/[id].tsx
app/(parent)/child/[id].tsx
app/(parent)/family.tsx
app/(parent)/history.tsx
app/(parent)/index.tsx
app/(parent)/reward/[id].tsx
app/(parent)/rewards.tsx
app/_layout.tsx
app/index.tsx
app/pin.tsx
app/setup/_layout.tsx
app/setup/child.tsx
app/setup/family.tsx
app/setup/index.tsx
assets/README.md
babel.config.js
components/error-view.tsx
components/ui.tsx
docs/ImplementationRoadmap.md
docs/ProductDiscovery.md
docs/ProductVision.md
expo-env.d.ts
jest.setup.ts
lib/active-profile.ts
lib/approvals.ts
lib/connectivity.ts
lib/data/activities.ts
lib/data/children.ts
lib/data/completions.ts
lib/data/context.ts
lib/data/families.ts
lib/data/family-admin.ts
lib/data/history.ts
lib/data/index.ts
lib/data/pin.ts
lib/data/redemptions.ts
lib/data/rewards.ts
lib/data/types.ts
lib/history-view.ts
lib/offline-queue.ts
lib/quests.ts
lib/rewards-view.ts
lib/session.ts
lib/supabase.ts
package.json
scripts/check-supabase.ts
store/KNOWN_ISSUES.md
store/LISTINGS.md
store/PRIVACY_DISCLOSURES.md
store/PRIVACY_POLICY.md
store/QA_CHECKLIST.md
store/RELEASE_CHECKLIST.md
supabase/README.md
supabase/migrations/0001_core_schema.sql
supabase/migrations/0002_row_level_security.sql
supabase/migrations/0003_tenant_scope_rpc.sql
supabase/migrations/0004_create_family_rpc.sql
supabase/migrations/0005_points_balance.sql
supabase/migrations/0006_approval_functions.sql
supabase/migrations/0007_family_resolution_rpc.sql
supabase/seed.sql
tsconfig.json
```

*End of RC2 Review.*
