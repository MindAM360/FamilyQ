# Family Quest RC2 — Technical & Product Review

*Prepared as Senior Technical Advisor (staff engineer) + Product Manager · review of the frozen RC2 package · verdict and evidence based on static inspection of the actual source, SQL, and docs.*

---

## Executive Summary

This is an unusually disciplined MVP. The codebase is clean, the layering is real (not aspirational), every screen S1–S16 exists, scope is held tightly against the frozen docs, and the documentation is honest about what wasn't run. The points model — derived balance, snapshot-on-approval, pending states — is well designed and faithful to the Discovery decisions. Praise here is calibrated, not reflexive: the author largely did what they claimed.

But the security model has a **critical latent flaw**. Multi-family isolation depends on a Postgres session variable (`app.current_family_id`) set by one HTTP request and read by the *next* one. Over Supabase's pooled REST connections this assumption does not reliably hold — scope can be absent (queries fail) or, worse, carry over to another family's request (cross-tenant leak). The one test that would expose this is `describe.skip` unless a live DB is wired up, and nothing has been run.

**Top 3 strengths**

1. Genuinely thin UI over a single-authority data/DB layer.
2. Correct, well-snapshotted points logic.
3. Tight scope fidelity to the frozen docs.

**Top 3 risks**

1. RLS-over-pooling isolation assumption is unproven and likely unsafe.
2. Zero execution — no build/test/migration/QA has ever run.
3. The PIN gate is verified client-side and is not an access boundary.

---

## Scorecard

| Area | Score | One-line justification |
|---|---|---|
| Project Structure | 5/5 | Clean module boundaries; data layer is the sole Supabase path; almost no dead code. |
| Database | 3/5 | Excellent points/snapshot design, but the session-GUC isolation model is fragile over pooling and a double-spend race exists. |
| Architecture | 4/5 | Real layering and single-authority rules; auth migration is well-seamed; the RLS-scope coupling is the weak joint. |
| UI | 4/5 | All S1–S16 present, mode separation solid; pre-reader accessibility is asserted but not validated; some tap-target/contrast gaps. |
| Business Logic | 4/5 | Core rules correct and faithful; affordability has a concurrent-request race and a snapshot/display drift. |
| Performance | 4/5 | Fine at family scale; known N+1 in quest derivation; refetch-on-focus is acceptable for MVP. |
| Security | 2/5 | Isolation boundary unproven; client-side PIN check; otherwise sound secret handling and posture. |

---

## Detailed Findings

Findings are tagged **Critical / Major / Minor / Nit**, each with a file reference and a recommended fix.

### 1. Project Structure — *Strong*

**[Nit] Phase-era comments now misstate current behavior.** `app/(parent)/_layout.tsx` says "Rewards is a placeholder until Phase 5," and `lib/supabase.ts` says "Tables… arrive in Phase 1." Harmless but will mislead a new developer. *Fix:* scrub stale phase comments.

**[Nit] `supabase/README.md` migration table omits `0007`.** The file exists and is described elsewhere; it's just missing from the table. Trivial.

Otherwise: module boundaries are clean, the `lib/data/` barrel (`lib/data/index.ts`) is the only Supabase path, naming is consistent, and there's no meaningful dead code. This is the strongest area.

### 2. Database — *Mixed: excellent logic, fragile isolation*

**[Critical] RLS isolation relies on a session GUC that does not survive connection pooling.** `set_current_family` (`supabase/migrations/0003_tenant_scope_rpc.sql`) calls `set_config('app.current_family_id', …, false)` — `is_local=false` makes it *session*-scoped, persisting on the connection. `withFamily()` (`lib/data/context.ts`) sets it in one `rpc()` call; every subsequent `.from()`/`.rpc()` is a **separate HTTP request** that PostgREST may route to a **different pooled backend connection**. Two failure modes:

- *Scope missing* on the new connection → `current_family_id()` returns NULL → every policy denies → queries fail intermittently.
- *Scope stale* — a connection previously scoped to Family A is reused for Family B's request before B sets its own scope → **B reads A's data.** This is a cross-tenant leak, the exact thing the boundary exists to prevent.

The whole security model rests on "set per request, read on the same connection," which Supabase's REST/pooler architecture does not guarantee. *Fix options, in order of robustness:* (a) when real auth lands, derive `family_id` from `auth.uid()` inside the policy (no session state) — already the stated end-state, so pull it forward; (b) wrap each logical operation in a single RPC that sets the GUC with `is_local=true` and does the work in one transaction; (c) at minimum, `SET LOCAL` inside every data function. **Do not ship multi-tenant on the current mechanism.** For a *single-family* first test it's survivable (only one family exists, so a stale scope still points at the only tenant), but it must be fixed before a second family ever exists.

**[Major] Affordability double-spend race in `approve_redemption`** (`supabase/migrations/0006_approval_functions.sql`). The function `SELECT … FOR UPDATE`s the redemption row, then checks `child_points_balance()`. Two *different* pending redemptions for the same child lock different rows, so two concurrent approvals can both pass the balance check and both deduct, driving the balance negative. The balance is also derived from other tables the lock doesn't cover. *Fix:* lock on the child (e.g. `SELECT … FOR UPDATE` a child row, or an advisory lock keyed on `child_id`) before the balance check. At single-parent MVP scale this is unlikely but not impossible (parent double-taps two requests; two devices).

**[Minor] `child_points_balance` is `language sql STABLE` but used as a guard inside a writing transaction** (`supabase/migrations/0005_points_balance.sql`). Within `approve_redemption` it reads committed state; fine for correctness given the lock fix above, but worth a comment so no one marks it `IMMUTABLE`.

**[Nit] No unique constraint preventing duplicate pending redemptions** for the same child+reward (`supabase/migrations/0001_core_schema.sql`). The UI guards it (`lib/rewards-view.ts` marks it `requested`), but the DB doesn't. A partial unique index would make the invariant authoritative.

Strengths worth stating: the snapshot columns (`points_awarded`/`points_spent`), the `*_points_consistency` check constraints, derived-not-stored balance, `FOR UPDATE` + pending-guard on transitions, and `on delete restrict` for activities/rewards referenced by history are all correct and thoughtful.

### 3. Architecture — *Strong, with one weak joint*

The "business rules have one authoritative home" claim **verifies**: points logic is only in DB functions, balance only in `child_points_balance()`, "quests today" only in `lib/quests.ts`, affordability only in `lib/rewards-view.ts`, PIN hashing only in `lib/data/pin.ts`. UI screens genuinely don't recompute points. The auth-migration seam (`lib/data/context.ts` + bootstrap RPCs) is real.

**[Major] The data layer's correctness depends on call-ordering discipline that the type system doesn't enforce** — every scoped query must follow a fresh `withFamily()` on the same connection (see Critical above). The `FamilyContext` *looks* like it encapsulates scope, but it only carries a `familyId` string and a shared client; the actual scope lives in invisible connection state. This is the architectural root of the isolation bug.

**[Minor] Offline sync is focus-triggered, not connectivity-triggered.** `syncPending` (`lib/offline-queue.ts`) runs when the child opens My Quests (`app/(child)/quests.tsx`). Matches Discovery §4.5's single action, but a child who marks done offline and never reopens the list won't sync. Acceptable for MVP; the review's own tech-debt list notes it. Confirm in QA.

### 4. UI — *Strong, accessibility unproven*

Mode separation **verifies**: `(parent)` is a 4-tab shell with editor/history routes `href: null` (`app/(parent)/_layout.tsx`); `(child)` is a stack with no parent route reachable (`app/(child)/_layout.tsx`); child screens bounce to the chooser if no active profile (`app/(child)/index.tsx`). A child cannot navigate to a parent destination. Empty/loading/error states exist on the real screens.

**[Major] Pre-reader usability is asserted, never validated.** Vision Principle 2 and Discovery §8 make "intuitive without instructions" and the reading-ability risk first-class. Quests are **text-first** (`app/(child)/quests.tsx` renders `activity.name` + "Tap to do it →"), avatars are emoji placeholders, and there's no audio/icon affordance for a non-reader. This is a Roadmap P7 Definition-of-Done item ("a child in the youngest target age can complete a quest without help") that **cannot be checked off** without a real child. Not a code defect, but a gating product risk.

**[Minor] Tap-target and contrast gaps.** The PIN keypad keys (`app/pin.tsx`) are 72px, but some controls fall short of the 44–48px comfortable minimum for kids, and several muted-grey states (`#999` on light) are low-contrast. Quick pass recommended before child testing.

**[Nit] `app/(parent)/child/[id].tsx` ("child editor")** lives under `(parent)` — correct and properly hidden via `href: null` — but it's an S5 surface not separately enumerated. Fine; just note it's intentional.

### 5. Business Logic — *Correct and faithful*

Award-only-on-approval, deduct-only-on-approval, reserved (not deducted) pending points, declined→retry, and history-from-approved-rows all **verify** against Discovery flows 3.4–3.6. The integration test (`__tests__/isolation.integration.test.ts`) encodes exactly these. Good.

**[Major] Reserved-points race (client side of the DB race above).** `lib/rewards-view.ts` computes `availableToSpend = approvedBalance − pendingCosts` to stop over-queuing, but two quick "Get my reward" taps on different rewards each read the same balance before either pending row exists, letting a child queue requests exceeding their balance. The DB `approve_redemption` is the real backstop — which has its *own* race (finding 2). Together they mean over-spend is possible under concurrency. *Fix:* fix the DB lock; optionally debounce/disable the button on first tap in `app/(child)/rewards.tsx`.

**[Minor] Snapshot vs. display drift.** `lib/rewards-view.ts` reserves the *live* reward cost while `approve_redemption` snapshots cost *at approval*. If a parent edits a reward's cost between request and approval, the child's "reserved" figure and the actual deduction differ. Probably acceptable, but document the intended behavior.

**[Nit] `QuestState` type omits `"declined"`** (`lib/quests.ts`) though the doc comment lists it; the code folds declined into `"available"`, so it's consistent — just tidy the comment or the type.

### 6. Performance — *Fine for MVP*

**[Minor] N+1 in `getQuestsForChild`** (`lib/quests.ts`) — `getActivityChildIds` runs once per activity (acknowledged in the review). Trivial at family scale; a single grouped query is the obvious fix later.

**[Minor] Refetch-on-focus with no cache** means re-entering screens re-queries. Intentional and fine for this surface area. Plain `ScrollView` (not `FlatList`) is acceptable given a handful of activities/rewards.

### 7. Security — *Below bar until isolation + PIN are addressed*

**[Critical]** Isolation boundary unproven over pooling — see finding 2. This is the headline security issue.

**[Major] The PIN is verified client-side and is not an access boundary.** `app/pin.tsx` loads `family.pin_hash` into the child-reachable client and runs `verifyPin` (`lib/data/pin.ts`) in JS. Anyone with the app and the family scope (which child mode already has, PIN-free) can read every table via the anon key — the PIN only hides the *parent UI*, it gates no data. The Discovery explicitly scopes the PIN as a "lightweight gate, not authentication," so this is **acceptable for the stated MVP**, but it must be labeled honestly: parent administrative actions (approve/decline, edit points) are reachable by anyone who bypasses the screen, because RLS doesn't distinguish parent from child within a family. Before real users with any trust expectation, approvals need server-enforced roles.

**[Minor] `current_family_for_setup()` (SECURITY DEFINER) returns the earliest family id with no scope** (`supabase/migrations/0007_family_resolution_rpc.sql`). Fine while one family exists; in any multi-family state it leaks "which family is first" and is a bootstrapping foothold. Tie to auth when it arrives.

Sound posture otherwise: anon key only (never service role), `.env` gitignored, HTTPS/TLS, no ads/analytics/trackers, encryption flag correctly declared in `app.config.ts`. Privacy disclosures (`store/PRIVACY_DISCLOSURES.md`) are thorough and honest, with deletion/COPPA flagged as open items.

---

## Cross-Cutting Risks

1. **Nothing has been executed.** No build, lint, typecheck, test, migration, or device QA. This is stated plainly and honestly, but it means *every* "✅ static review" claim is unverified at runtime. **This alone blocks a confident GO.**
2. **CI will fail on first run as written.** `.github/workflows/ci.yml` runs `npm ci`, which *requires a lockfile* — and there is **no `package-lock.json`** in the package. CI cannot have ever passed. *Minimum fix:* generate and commit a lockfile.
3. **`package.json` version is `0.0.0`** while `app.config.ts` is `1.0.0` and docs call this "1.0.0" — cosmetic but inconsistent for a release candidate.
4. **The isolation test is the proof for the single most important architectural claim, and it's skipped by default** (`describe.skip` unless live Supabase env is set). The thing most likely to be wrong is the thing least likely to have been exercised.
5. **Auth migration is well-seamed but load-bearing** for fixing isolation properly; treat it as the real fix, not a "future enhancement."

---

## Scope & Fidelity Check

Implementation matches the frozen docs closely. I found **no out-of-scope additions** and **no silently half-built deferrals**.

**No scope creep:** no streaks/badges/levels as screens, no leaderboards/social/AI, no notifications, no marketplace, no recurring activities, no web build. Reinforcement stays as copy/emoji inside existing screens, per Discovery §7 and Roadmap §10 scope guard.

**All S1–S16 present**, each mapping to an MVP goal; no extra screens.

**Deferred items genuinely deferred, not half-built:** multi-family is modelled in schema but the UI creates one; per-user auth absent with a clean seam; custom family-photo picker not wired (default only) — all consistent with stated deferrals.

**Warm-language pass applied** ("Great job!", "I did it!", "waiting for a grown-up") per Discovery §6/§7.

**Contradictions with stated principles:** one substantive tension. Vision Principle 2 ("Child First… intuitive without instructions") and the Discovery reading-ability risk are *claimed* satisfied but **not validated** — and the current quests UI is text-first, which is exactly the risk the docs told you to test early. Not a scope violation; an unmet validation obligation.

---

## Prioritized Action List

### Must-fix before first real-world test

1. **Run everything once.** Generate a lockfile; `npm install && npm run lint && npm run typecheck && npm test`; `supabase db reset` to apply migrations + seed; run the integration suite against a real Supabase (`set -a; . ./.env; set +a; npm test -- isolation`). Until this is green, correctness is hypothetical.
2. **Fix CI** (`npm ci` needs the lockfile) so the pipeline can actually pass.
3. **Validate the isolation mechanism on a real pooled Supabase connection.** Specifically test that scope set in one request is correctly applied to the next, and that it never leaks across families. If it behaves as expected, move scope into per-transaction RPCs or pull forward `auth.uid()`-based policies before any second family exists.
4. **Add the child-level lock in `approve_redemption`** to close the double-spend race.

### Should-fix before public launch

5. Replace the client-side PIN check / RLS-can't-tell-parent-from-child model with server-enforced parent authority for approvals and edits.
6. Validate pre-reader usability with a real child on a device (P7 DoD); add icon/audio affordances and fix low-contrast/small-target spots.
7. Add a connectivity-listener flush for the offline queue; confirm focus-only sync is acceptable in QA.
8. Resolve the privacy open items: host the policy URL, confirm a full account/family deletion path, COPPA/GDPR-K/Play Families legal review.
9. Add a partial unique index against duplicate pending redemptions; reconcile snapshot-vs-live reserved cost.

### Nice-to-have later

10. Grouped query for quest assignments (N+1); a small fetch/cache layer if data sharing grows; scrub stale phase-era comments; align `package.json` version; add `0007` to the README migration table.

---

## Final Decision

**NO-GO** — narrowly, and convertible to **GO WITH CONDITIONS** quickly.

The product is well-built and scope-faithful, and to be clear, this is good work. But two facts make "ship to first real-world testing as-is" indefensible right now: **nothing in the package has ever been executed** (so even the green static claims are untested, and CI provably cannot pass without a lockfile), and the **multi-tenant isolation boundary rests on an assumption that Supabase's pooling architecture does not guarantee**, with the one test that would catch it skipped by default. The PIN-as-non-boundary and the affordability race compound the picture.

The reason it's *narrowly* NO-GO rather than a deep one: for a **single-family** first test, the isolation flaw is masked (only one tenant exists) and most findings are forward-looking. If your "first real-world test" is genuinely one family on one device, the blocking set collapses to: **(1) run the build/typecheck/tests/migrations once and fix what breaks, (2) make CI pass, (3) confirm the single-family happy path on a real device.** Clear those three and the verdict becomes GO WITH CONDITIONS, with the isolation-mechanism fix and parent-authority enforcement as hard gates before any second family or public launch. Until at least the execution gap is closed, though, the honest call is NO-GO: you cannot certify an app that has never been run.

---

## Appendix — Minimum Steps to De-Risk the Untested State

The lack of any executed build/test/QA is a blocker for the verdict. The minimum to run, in order:

1. **Lockfile + install:** generate `package-lock.json`, then `npm install`.
2. **Static gates:** `npm run lint` and `npm run typecheck` — confirm the codebase actually compiles and passes ESLint (never verified).
3. **Unit tests:** `npm test` — the mocked-data-layer suites.
4. **Migrations + seed:** `supabase db reset` against a local stack — confirm `0001`–`0007` apply cleanly and the two-family seed loads.
5. **Isolation + loops integration:** configure `.env`, `set -a; . ./.env; set +a`, then `npm test -- isolation` — this is the one suite that exercises the cross-family boundary and the approval/redemption loops against a real DB. **Watch specifically for whether scope set in one call is honored by the next**; if it passes only because the test client reuses one connection, it does not prove production safety over the pooler.
6. **Device smoke:** run the single-family happy path (onboarding → activity → child marks done → parent approves → reward request → approve) on one real iOS and one real Android device.
