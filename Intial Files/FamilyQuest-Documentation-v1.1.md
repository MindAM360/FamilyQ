# 🏰 Family Quest — رحلة العائلة
## Complete Product Documentation — Version 1.1

---

| Field | Details |
|---|---|
| Document Type | Product Documentation |
| Version | 1.1 (with Firebase Sync) |
| Date | June 2026 |
| Platform | Web — GitHub Pages |
| Language | Arabic (RTL) Primary |
| Status | Live & Deployed |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Architecture](#2-system-architecture)
3. [User Roles & Access](#3-user-roles--access)
4. [Core Modules](#4-core-modules)
5. [Admin Panel Reference](#5-admin-panel-reference)
6. [Design System](#6-design-system)
7. [Deployment & Configuration](#7-deployment--configuration)
8. [Default Seed Data](#8-default-seed-data)
9. [Known Limitations](#9-known-limitations)
10. [Phase 2 Roadmap](#10-phase-2-roadmap)
11. [Appendix](#11-appendix)

---

## 1. Executive Summary

Family Quest (رحلة العائلة) is a private, gamified family rewards platform designed to motivate children to build positive daily habits. The system uses points, achievements, streaks, challenges, and a rewards store to create an engaging experience for the whole family.

> **Core concept:** Family Quest is a zero-backend web application that runs entirely in the browser, hosted free on GitHub Pages, and synchronizes data in real-time across all family devices via Firebase Firestore.

### 1.1 Core Value Proposition

- Motivates children (ages 5–18) to complete positive daily activities
- Replaces screen-time negotiations with a transparent point economy
- Gives parents full control with zero technical overhead
- Works on any device — phone, tablet, computer — with no app installation
- Free to host, free to sync, private by design

### 1.2 Key Metrics

| Metric | Value |
|---|---|
| Technology Stack | Pure HTML5 / CSS3 / JavaScript (ES6+) |
| Backend Required | None — LocalStorage + Firebase Firestore |
| Hosting Cost | $0 — GitHub Pages |
| Sync Cost | $0 — Firebase Spark (free tier) |
| Codebase Size | ~2,300 lines across 9 files |
| Default Activities | 16 across 4 categories |
| Default Rewards | 13 across 4 categories |
| Achievement Badges | 8 unlockable badges |
| Supported Devices | Unlimited (any modern browser) |
| Primary Language | Arabic (RTL) |

---

## 2. System Architecture

### 2.1 Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Presentation | HTML5 + CSS3 | RTL layout, responsive design, dark/light themes |
| Logic | Vanilla JavaScript ES6 | Game rules, state management, UI rendering |
| Local Storage | Browser LocalStorage | Offline-first data persistence |
| Cloud Sync | Firebase Firestore | Real-time cross-device synchronization |
| Hosting | GitHub Pages | Free static site hosting with HTTPS |
| Fonts | Google Fonts — Tajawal | Arabic display and body typography |

### 2.2 File Structure

```
family-quest/
├── index.html          Entry point — RTL, fonts, script loader
├── .nojekyll           Required for GitHub Pages
├── README.md           Deployment instructions
├── css/
│   └── styles.css      Design system, tokens, themes, animations
└── js/
    ├── store.js        Seed data, LocalStorage persistence, export/import
    ├── logic.js        Game rules: points, approvals, streaks, achievements
    ├── ui.js           Effects: confetti, sound, toast notifications, modals
    ├── views.js        Gate/login, app shell, child dashboard
    ├── views2.js       Activities, rewards, achievements, leaderboard, stats
    ├── admin.js        Full admin panel with CRUD operations
    ├── app.js          Bootstrap — initializes app on DOM ready
    └── firebase.js     Real-time sync layer (Firebase Firestore)
```

### 2.3 Data Flow

```
User Action
    ↓
App.* function (UI layer)
    ↓
Logic.* validates & processes (game rules)
    ↓
Store.save() → LocalStorage (instant)
    ↓
Sync.push() → Firebase Firestore (800ms debounce)
    ↓
onSnapshot() → All other devices update in real-time
    ↓
App.renderShell() → UI re-renders
```

### 2.4 Real-Time Synchronization

Firebase Firestore stores the entire application state as a single JSON document at the path `family/data`. The sync layer intercepts every `Store.save()` call and uploads the serialized state to Firestore within 800ms. All other connected devices receive the update instantly via a persistent `onSnapshot()` listener.

> **Firebase Project:** family-quest-e01c2
> **Database Location:** me-central2 (Dammam, Saudi Arabia)
> **Collection Path:** family/data

---

## 3. User Roles & Access

### 3.1 Role Overview

| Role | Access Method | Permissions |
|---|---|---|
| Parent (Admin) | 4-digit PIN — default: 1234 | Full access — approve, configure, manage all data |
| Child | Tap own avatar (no PIN) | View dashboard, request activities, redeem rewards |

### 3.2 Parent Capabilities

- Approve or reject activity completion requests
- Approve or reject reward redemption requests
- Add, edit, delete children profiles
- Add, edit, toggle, delete activities
- Add, edit, toggle, delete rewards
- Create and manage family challenges
- View statistics and reports for all children
- Change parent PIN
- Toggle sound effects
- Export data to JSON / Import data from JSON
- Reset individual stats or full app reset

### 3.3 Child Capabilities

- View personal dashboard with points, balance, and streaks
- Browse and filter the activity catalog by category
- Submit activity completion requests
- Browse the rewards store
- Submit reward redemption requests
- View personal achievement badges
- View family leaderboard (weekly / monthly / all-time)
- Toggle dark/light theme

---

## 4. Core Modules

### 4.1 Authentication & Gate

The entry screen presents all family members as selectable cards. Children tap their avatar and enter directly. The parent selects the Parent card and enters a 4-digit PIN.

| Feature | Details |
|---|---|
| Child Login | One tap — no password required |
| Parent Login | 4-digit PIN with visual dot indicators |
| PIN Security | Configurable from Admin Panel → Data |
| Default PIN | 1234 |
| Wrong PIN | Shake animation + error sound + auto-clear |

### 4.2 Family Dashboard

**Parent view** shows an overview of all children: points, streaks, weekly/monthly stats, pending approvals alert, and a live activity feed.

**Child view** shows their personal journey:
- Current balance and total points
- Progress bar toward the next affordable reward
- Daily streak counter
- Active challenge banners with bonus point indicators
- Daily motivational quote (rotates based on calendar date)
- Quick-access button to the activity catalog

### 4.3 Activity Catalog

| Category | Color | Default Activities |
|---|---|---|
| Home — المنزل | Sky Blue | Clean bedroom, organize desk, set table, help parents |
| Learning — التعلّم | Purple | Read 20 min, complete homework, practice English, educational activity |
| Health & Sports — الرياضة | Mint Green | Walk 30 min, exercise 20 min, ride bicycle, outdoor play |
| Faith & Character — الدين والأخلاق | Amber | Daily prayers, Quran reading, kind act, honesty challenge |

Each activity record contains: name, description, category, point value, icon emoji, difficulty level (1–3), and active/inactive status.

### 4.4 Activity Completion Workflow

```
1. Child taps "I completed this activity"
2. Activity enters Pending state — button disabled
3. Parent sees badge count on Admin tab
4. Parent reviews in Admin → Approvals
5a. APPROVE → Points credited + streak updated + achievements checked
5b. REJECT  → Request removed, no points awarded
```

> **Duplicate prevention:** A child cannot submit the same activity twice while it is pending. The system returns a `dup` response and shows a toast notification.

> **Challenge bonus:** If an active challenge exists for the child, bonus points are automatically added on top of the base activity points at the time of approval.

### 4.5 Rewards Store

| Category | Default Rewards | Point Range |
|---|---|---|
| Digital | 15/30 min PlayStation, 15/30 min iPad | 35–70 pts |
| Experiences | Family outing, ice cream, movie night, park | 80–150 pts |
| Food | Fast food meal, favorite dessert | 50–110 pts |
| Special | New toy, surprise gift, choose family activity | 100–200 pts |

Locked rewards display the exact number of points still needed. Children cannot submit a request for a reward they cannot afford.

### 4.6 Reward Redemption Workflow

```
1. Child taps "Redeem" on an affordable reward
2. Request enters Pending state
3. Parent reviews in Admin → Approvals
4a. APPROVE → Points deducted + confetti animation + success sound
4b. REJECT  → Request removed, balance unchanged
```

### 4.7 Achievement System

| Badge | Arabic Name | Unlock Condition |
|---|---|---|
| first_activity | البداية | Complete first activity |
| streak_7 | أسبوع متواصل | Maintain 7-day daily streak |
| streak_30 | بطل الاستمرار | Maintain 30-day daily streak |
| reading_champ | بطل القراءة | Complete reading activity 10 times |
| sports_hero | بطل الرياضة | Complete 10 health/sports activities |
| helping_hand | اليد المساعدة | Help parents activity 5 times |
| quran_star | نجم القرآن | Complete Quran reading 10 times |
| super_week | الأسبوع الخارق | Earn 100+ points in a single week |

Badges are checked automatically every time an activity is approved. Newly earned badges trigger a pop animation on the badge icon.

### 4.8 Streak System

Three streak counters are tracked per child:

| Streak | Increments When |
|---|---|
| Daily Streak | Child has an approved activity on consecutive days |
| Reading Streak | The reading activity (act_read) is approved |
| Exercise Streak | Any health/sports category activity is approved |

> **Reset rule:** If a child has no approved activity for 2 or more consecutive days, the daily streak resets to 0. This check runs automatically each time the app loads.

### 4.9 Family Challenges

Parents can create time-limited challenges with bonus point multipliers. During an active challenge, every approved activity for participating children awards the standard points plus the challenge bonus.

**Challenge fields:** name, description, icon, start date, end date, bonus points per activity, list of participating children.

**Design note:** The challenge bonus currently applies to all activities during the challenge period — not just activities related to the challenge theme. This is intentional to encourage overall engagement. Example use cases:

- 🌙 Ramadan Challenge — bonus points throughout the holy month
- 🎉 Eid Week — celebrate with a bonus period
- 📚 Reading Week — encourage reading during school holidays
- 👨 Father's Day Week — special appreciation activities
- 🌞 Summer Challenge — stay active during summer break

### 4.10 Leaderboard

Displays rankings across three time ranges: Weekly, Monthly, and All-time. Rankings include gold/silver/bronze medals and encouraging messages. A positive message at the bottom reminds children that personal improvement matters more than ranking.

Encouraging messages used:
- "في الصدارة، جهد رائع! 🌟" (In the lead, great effort!)
- "واصل التقدّم، أنت قريب! 💪" (Keep going, you're close!)
- "ابدأ نشاطك الأول اليوم! 💫" (Start your first activity today!)

### 4.11 Statistics & Reports

Parent-only view. Per-child report includes:

| Stat | Description |
|---|---|
| Points Earned | Total lifetime points from approved activities |
| Points Spent | Total points used on approved rewards |
| Current Balance | Earned minus Spent |
| Activities Completed | Count of approved activity requests |
| Rewards Redeemed | Count of approved reward requests |
| Favorite Activity | Most frequently completed activity |
| Longest Streak | Personal best daily streak |
| Completion Rate | Approximate engagement percentage |
| Weekly Summary | Points earned in the current week |
| Monthly Summary | Points earned in the current month |

---

## 5. Admin Panel Reference

### 5.1 Approvals Tab

Shows all pending requests sorted by submission time. Each row displays:
- Child avatar and name
- Activity or reward name and icon
- Point value (positive for activities, negative for rewards)
- Time since submission

Actions: **Approve** (green) or **Reject** (red) per request.

> The Admin tab shows a red badge with the pending count. This badge updates in real-time across all parent devices via Firebase.

### 5.2 Children Tab

| Action | Details |
|---|---|
| Add Child | Name, age, avatar emoji |
| Edit Child | Modify name, age, avatar |
| Delete Child | Confirmation dialog — removes all associated data and pending requests |

### 5.3 Activities Tab

| Action | Details |
|---|---|
| Add Activity | Name, description, category, points, difficulty, icon |
| Edit Activity | Modify any field |
| Toggle Visibility | Eye icon — hide/show without deleting |
| Delete Activity | Confirmation dialog — also removes pending requests for this activity |

### 5.4 Rewards Tab

| Action | Details |
|---|---|
| Add Reward | Name, description, point cost, icon |
| Edit Reward | Modify any field |
| Toggle Availability | Eye icon — hide/show without deleting |
| Delete Reward | Confirmation dialog — also removes pending requests for this reward |

### 5.5 Challenges Tab

| Action | Details |
|---|---|
| Create Challenge | Name, description, icon, start/end dates, bonus points, participants |
| Edit Challenge | Modify any field |
| Delete Challenge | Confirmation dialog |

Active challenges display a green "Active" badge. Past challenges display a grey "Ended" badge.

### 5.6 Data Tab

| Feature | Description |
|---|---|
| Change PIN | Update the 4-digit parent PIN (numeric only, must be exactly 4 digits) |
| Sound Toggle | Enable/disable audio feedback — beeps on approval, chime on reward |
| Export JSON | Download full app state as a timestamped JSON backup file |
| Import JSON | Restore from a previously exported JSON file (requires confirmation) |
| Reset Stats | Zero all points, streaks, badges, and history — keeps activities and rewards |
| Full Reset | Restore the app to factory defaults with sample seed data |

---

## 6. Design System

### 6.1 Color Palette

| Token | Hex | Usage |
|---|---|---|
| `--honey` | `#F5A623` | Primary accent, CTA buttons, badges, points |
| `--apricot` | `#FF8A5B` | Gradient pair with honey, warm highlights |
| `--twilight` | `#2D2A55` | Primary dark surface, nav active states |
| `--mint` | `#2DD4A7` | Success states, approve actions, health category |
| `--berry` | `#E8536E` | Error states, reject actions, delete warnings |
| `--sky` | `#4FB0E8` | Home category, info accents |
| `--bg` (light) | `#FBF6EE` | Main background — warm cream |
| `--bg` (dark) | `#16142B` | Dark mode main background |
| `--surface` (light) | `#FFFFFF` | Card surfaces |
| `--surface` (dark) | `#221F3E` | Dark mode card surfaces |

### 6.2 Typography

| Role | Font | Weight | Size Range |
|---|---|---|---|
| Display / Headings | Tajawal | 800 ExtraBold | 1.35rem – 2.4rem |
| Body Text | Tajawal | 400 Regular | 0.8rem – 1rem |
| Labels / Captions | Tajawal | 700 Bold | 0.7rem – 0.85rem |
| Points / Numbers | Tajawal | 800 ExtraBold | 1.6rem – 2.4rem |

### 6.3 Key Components

| Component | CSS Class | Description |
|---|---|---|
| Surface Card | `.card` | White surface, border, subtle shadow, rounded |
| Activity/Reward Tile | `.tile` | Card with icon, name, desc, points, action button |
| Child Summary Card | `.kid-card` | Gradient card with avatar, points, streak |
| Stat Tile | `.stat-tile` | Small metric block with icon, number, label |
| Progress Bar | `.pbar` | Honey gradient fill; `.pbar--mint` for green |
| Bottom Tab Bar | `.tabbar` | Sticky nav with 5 tabs, active state, badge support |
| Modal / Sheet | `.overlay + .modal` | Bottom sheet mobile, centered dialog desktop |
| Toast | `.toast` | Auto-dismissing notification above tab bar |
| Achievement Badge | `.badge` | Emoji icon card; grayscale when locked |
| Filter Row | `.filter-row` | Horizontal scrolling category pills |

### 6.4 Animations

| Animation | Trigger | Feel |
|---|---|---|
| `pop` | Modal open, gate card load | Spring — 0.3–0.5s |
| `slideUp` | Bottom sheet on mobile | Spring — 0.32s |
| `float` | Castle icon on login screen | Infinite gentle bob — 3s |
| `badgePop` | Achievement unlocked | Overshoot spring — 0.6s |
| `toastIn` | Notification appears | Spring scale up — 0.4s |
| `shake` | Wrong PIN entered | Rapid left-right — 0.4s |
| `confetti` | Reward approved | Canvas particle burst — 150 frames |
| `view-in` | Page/view transition | Fade + rise — 0.35s |
| `stagger` | List items load | Each child delayed by 40ms |

### 6.5 Responsive Behavior

| Breakpoint | Layout Changes |
|---|---|
| < 560px (mobile) | Single column grids, bottom sheet modals, full-width buttons |
| ≥ 560px (tablet+) | Two-column grids, centered modals, side-by-side stat tiles |
| ≥ 1080px (desktop) | Max-width container centered, larger touch targets |

---

## 7. Deployment & Configuration

### 7.1 GitHub Pages Deployment

1. Create a public GitHub repository
2. Upload all project files maintaining the folder structure
3. Navigate to Repository → Settings → Pages
4. Set Source: Deploy from branch → `main` → `/ (root)` → Save
5. Wait 1–2 minutes for first deployment
6. Access at: `https://[username].github.io/[repository-name]/`

> **Critical:** The `.nojekyll` file must be present in the repository root. Without it, GitHub Pages processes the site with Jekyll and ignores the `js/` directory, breaking the application.

**Current live URL:** https://mindam360.github.io/FamilyQuest/

### 7.2 Firebase Configuration

Real-time sync is configured in `js/firebase.js`.

| Setting | Value |
|---|---|
| Project Name | Family Quest |
| Project ID | family-quest-e01c2 |
| Database | Firestore Native Mode |
| Location | me-central2 — Dammam, Saudi Arabia |
| Plan | Spark (Free) |
| Auth Domain | family-quest-e01c2.firebaseapp.com |
| Collection Path | family/data |

### 7.3 Firebase Free Tier Limits

| Resource | Free Limit | Family Quest Usage |
|---|---|---|
| Firestore Reads | 50,000/day | ~50–200/day |
| Firestore Writes | 20,000/day | ~20–100/day |
| Firestore Storage | 1 GB | < 1 MB |
| Concurrent Connections | Unlimited | 4–10 devices |

> The free tier is more than sufficient for a family of any size. Costs would only apply at tens of thousands of daily active users.

### 7.4 Data Backup Strategy

| Type | Method | Frequency |
|---|---|---|
| Automatic Local | Every Save() writes to LocalStorage | Instant |
| Automatic Cloud | Firebase Firestore receives every change | Within 800ms |
| Manual Export | Admin → Data → Export JSON | On demand |
| Recommended | Manual export as extra safety net | Monthly |

---

## 8. Default Seed Data

### 8.1 Pre-loaded Children

| Field | يوسف (Yousuf) | ليان (Layan) |
|---|---|---|
| Age | 12 years | 8 years |
| Avatar | 👦 | 👧 |
| Starting Points | 340 | 285 |
| Starting Balance | 220 | 225 |
| Pre-loaded Badges | البداية, اليد المساعدة | البداية |
| Daily Streak | 5 days | 4 days |
| Reading Streak | 3 days | 6 days |

### 8.2 Pre-loaded Challenge

**أسبوع القراءة (Reading Week)** — active for both children with +30 bonus points per activity.

> This challenge demonstrates the system. Edit or delete it from Admin → Challenges. The bonus applies to all activities during the challenge period, not just reading — this is by design to encourage overall engagement.

---

## 9. Known Limitations

| Limitation | Details | Workaround |
|---|---|---|
| No User Authentication | Anyone with the URL can access | Parent PIN provides basic protection |
| Single Family | One Firebase document per family | Create a separate Firebase project per family |
| No Push Notifications | No background alerts for pending approvals | Parent checks Admin tab periodically |
| No Photo Proof | Children cannot attach photos to requests | Planned for Phase 2 |
| Offline Sync Gap | Firebase requires internet; LocalStorage works offline | Data syncs when connection restores |
| Safari iOS Upload | Folder drag-and-drop not supported on Safari mobile | Use github.dev or a desktop browser |
| Challenge Scope | Bonus applies to all activities, not category-specific | Set bonus to 0 or use challenge name to signal intent |

---

## 10. Phase 2 Roadmap

### 10.1 Near-Term (1–4 Weeks)

| Feature | Description | Effort |
|---|---|---|
| PWA / Installable | Manifest + service worker — home screen install + full offline | Low |
| Push Notifications | Alert parents of pending approvals via browser notifications | Low |
| Photo Proof | Children attach a photo when submitting an activity | Medium |
| Streak Freeze | One grace day per week to prevent accidental streak loss | Low |
| Per-Child Themes | Each child picks a personal accent color | Low |
| Manual Point Grants | Parent can add/deduct points manually with a note | Low |
| Recurring Activities | Activities that auto-reset daily or weekly | Medium |
| Category-Scoped Challenges | Challenges that only bonus specific activity categories | Medium |

### 10.2 Mid-Term (1–3 Months)

| Feature | Description | Effort |
|---|---|---|
| Native Mobile App | React Native for iOS and Android | High |
| Multi-Family Support | Each family gets a unique code and isolated data | Medium |
| Rich Analytics | Charts: points over time, category breakdown, trends | Medium |
| Seasonal Templates | Pre-built challenges for Ramadan, Eid, school year | Low |
| Limited-Stock Rewards | Rewards with maximum redemption counts | Medium |
| Arabic / English Toggle | Full bilingual support | Medium |
| Reward Expiry Dates | Rewards that expire if not redeemed | Medium |

### 10.3 Long-Term Vision (3–12 Months)

| Feature | Description | Impact |
|---|---|---|
| SaaS Model | Subscription access for multiple families — $5–15/month | Revenue |
| School Version | Classrooms — teachers as admins, students as children | Scale |
| Corporate Version | Team Quest for employee engagement (30-person pilot ready) | Scale |
| AI Activity Suggestions | Suggest activities based on child age and history | Differentiation |
| Parent Community | Share challenge templates and reward ideas | Network Effect |
| Wearable Integration | Auto-log health activities from Apple Watch / fitness trackers | Automation |

### 10.4 Technical Migration Path

```
Phase 2A  Add PWA manifest + service worker
          (1 week — no backend change needed)
    ↓
Phase 2B  Firebase Authentication for user accounts
          (2 weeks — replaces PIN with proper auth)
    ↓
Phase 2C  Multi-family Firestore data model
          (2 weeks — isolated data per family)
    ↓
Phase 2D  React Native mobile app
          (8 weeks — shares same Firebase backend)
    ↓
Phase 2E  Web admin dashboard for managing families
          (4 weeks — SaaS management layer)
    ↓
Phase 2F  Payment integration for SaaS model
          (4 weeks — Stripe or local gateway)
```

---

## 11. Appendix

### 11.1 Quick Reference URLs

| Resource | URL |
|---|---|
| Live Application | https://mindam360.github.io/FamilyQuest/ |
| GitHub Repository | https://github.com/MindAM360/FamilyQuest |
| Firebase Console | https://console.firebase.google.com/project/family-quest-e01c2 |
| Firestore Database | https://console.firebase.google.com/project/family-quest-e01c2/firestore |

### 11.2 Default Configuration

| Setting | Default | Where to Change |
|---|---|---|
| Parent PIN | 1234 | Admin → Data → Change PIN |
| Theme | Light | Top bar 🌙/☀️ icon |
| Sound Effects | Enabled | Admin → Data → Sound Toggle |
| Challenge Bonus | +30 pts (Reading Week) | Admin → Challenges |

### 11.3 Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| 404 on GitHub Pages | Pages not enabled or wrong branch | Settings → Pages → main → / (root) → Save |
| JS files not loading | Jekyll processing js/ directory | Add `.nojekyll` file to repository root |
| Data not syncing | Firebase rules expired after 30 days | Update Firestore security rules in Firebase Console |
| Extra points on approval | Active challenge adding bonus | Check Admin → Challenges for active challenge |
| Streak reset unexpectedly | No approved activity for 2+ days | Expected behavior — encourage daily habit |
| App slow on first load | Google Fonts loading | Normal — subsequent loads use browser cache |
| Import JSON fails | Wrong file format | Use only files exported from this app |

### 11.4 Firestore Security Rules

After 30 days, Firebase test mode rules expire. Update them in Firebase Console → Firestore → Rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /family/data {
      allow read, write: if true;
    }
  }
}
```

> Note: These rules allow open read/write. For a production app, add authentication-based rules. For a private family app, this is acceptable since the URL is not publicly shared.

---

*Family Quest — رحلة العائلة | Version 1.1 | June 2026*
*Built for families who believe small habits make big futures* 🏰
