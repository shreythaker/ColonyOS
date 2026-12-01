# ColonyOS — Mouse Colony Management App

## Project Overview
A React (Vite) single-page app for managing a research mouse colony. Runs in the browser
with localStorage persistence plus GitHub-backed sync. Exports to Excel. Built with
lucide-react icons and the xlsx library.

**Entry point:** `colonyos/src/App.jsx` (single-file app, ~3,600 lines, 45 components)
**Live app:** https://shreythaker.github.io/ColonyOS/
**Current version:** v3.3.1 (the version badge is rendered in the header — bump it when deploying)

**In active production use since May 2026.** The data in `data/colony.json` is real colony
data, not demo data. Treat changes to persistence, sync, or import/export as touching live
records, and prefer additive changes over rewrites.

---

## Biology & Colony Rules

### Strains
- **Strain A** (Apc^fl/+) and **Strain B** (Cdx2Cre) are the two parent strains
- **Strain AB** = A × B cross → has the disease phenotype between **4–10 weeks of age**
- Steady-state parent populations must be maintained at all times
- The data keys stay `"A"` / `"B"` / `"AB"`; only the display labels carry the genotype.
  **Never rename the keys** — they are what `data/colony.json` and every Excel backup
  store.
- Labels live in `STRAIN_META[*].label` and `StrainName` (which renders the superscript).
  Compound strain is written `Apcfl/+;Cdx2Cre` — semicolon, standard two-locus
  nomenclature, and it avoids the unreadable `Apcfl/+/Cdx2Cre`.
- `STRAIN_CODE` keeps the pre-3.3.0 `Apcfl/fl` spellings as **import-only aliases** so
  historical Excel backups still load. Do not drop them.

### Age & Fertility
- Weaning age: **3 weeks** post-birth
- Female fertility window: **8–36 weeks** (age out at **35+ weeks**)
- Males: age out at **35+ weeks** (notify for euthanasia to reduce costs)

### Age of First Mating (drives Planner eligibility)
- A female that has **never littered** must not be paired for the first time past
  **15 weeks** (`settings.firstMatingMaxWeeks`). First pregnancies started late carry a
  higher complication rate and smaller litters.
- So: **proven female → eligible 8–35wk; virgin female → eligible 8–15wk.**
- Males have **no** first-mating cap and **no hard upper limit** in the Planner. Past
  35wk they are flagged as a risk, not excluded — that threshold is a cost/retirement
  policy, not the end of fertility.
- **Proven** is `hasBreed || litterHistory.length > 0`, never the flag alone:
  `hasBreed` is only written when a litter is marked *born*, so females that littered
  earlier carry a history with the flag unset. Reading both avoids a data migration.
  `Breeding Refresh` on the Colony tab backfills the flag for both sexes.

### Breeding Timeline
- Time to pregnancy after pairing: **1–2 weeks**
- Gestation period: **~3 weeks**
- Litter size: **6–8 pups**, slightly more females than males

### Mating Setup Rules
- **Pair:** 1 female + 1 male
- **Harem:** 1 proven male + up to `settings.maxHaremFemales` females (default **2**),
  hard-clamped to **3** by `HAREM_FEMALES_MAX` because a cage holds 4 mice and the male
  is one of them. The clamp is applied where the setting is *read*, not on the input, so
  a value arriving from Excel import or a GitHub payload cannot bypass it.
- Harem females should be **age-matched** (`HAREM_AGE_SPREAD_WK`, 4 weeks). A female with
  no age-peers gets her own pair rather than being co-housed with very different sizes.
- Males cannot be re-housed after separation (aggression)
- Females can be re-housed after separation but get a **new cage card** (cannot be returned
  to the original cage — no individual tags, only cage tracking)

### Harem Split
When one female in a harem becomes pregnant and is separated:
- A new cage and a new mating pair record are created, pair status `pregnant`
- The new pair **keeps the original harem setup date**
- If only one female remains, the harem is **downgraded to a pair** with a note recording
  that it used to be a harem

### Lineage & Relatedness
- Track `parentLitterId` per cage for lineage
- Avoid mating direct siblings from the same litter
- Relatedness coefficient computed via recursive ancestor walk (`computeRelatedness`)
- Warn at r ≥ 0.10

---

## Cage Rules
- Max **4 mice per cage**
- Each cage costs **$1/day** to house
- Cages identified by DLAR cage card number plus an internal colony ID (e.g., C001) —
  no individual mouse tags
- Cage operations: split (mice leave → new cage), merge (females only, new cage card)
- Full audit trail for all operations; deletions are soft (`isDeleted`) with a reason

---

## App Architecture (colonyos/src/App.jsx)

### State / Data Models
```
cages[]         — id, dlarId, strain, sex, mouseCount, dob, status, hasBreed,
                  litterHistory, parentLitterId, experimentId, notes, createdAt,
                  activationDate, deactivationDate, isDeleted, deletedNote, deletedAt
litters[]       — id, strain, motherCageId, fatherCageId, matingPairId, birthDate,
                  weanDate, expectedBirthDate, numPups, numMales, numFemales, status,
                  offspringCageIds, deleted, deletedReason, deletedAt
matingPairs[]   — id, type, strain, maleCageId, femaleCageIds, setupDate, status,
                  lastStatusUpdate, litterIds
experiments[]   — id, name, strain, targetN, enrolledCageIds, startDate, endDate, status
settings{}      — email, alert thresholds, notification toggles, breeding rules
                  (maxHaremFemales, firstMatingMaxWeeks)
auditLog[]      — timestamped log of all operations (capped at 500; older entries move
                  to archivedLogs)
```

### Tabs / Views
| Component | Description |
|---|---|
| `Dashboard` | Colony overview, alerts (weaning due, aging out, low colony), upcoming events |
| `Colony` | Cage table grouped by status — add, split, merge, batch ops, audit log |
| `Breeding` | Mating pairs and litter tracking, pregnancy status, harem split |
| `LineageView` | SVG family tree per cage, relatedness checker |
| `ExperimentsView` | Experiment cohorts, enroll AB cages |
| `Planner` | Input n + sex → earliest feasible start date, named matings, timeline |
| `Costs` | Monthly cost breakdown, cage-days, cost minimization |
| `SettingsPanel` | Notifications, thresholds, GitHub sync, Excel import/export, hard reset |

### Key Constants & Conventions
- `TODAY` and `todayStr` are **mutable module bindings**, refreshed by `refreshToday()` on a
  60-second interval and on tab focus. A `dayTick` state bump re-renders on calendar
  rollover so a tab left open overnight does not report stale ages or alerts.
  **Do not convert them back to `const`.**
- `STORAGE_KEY = "colonyos_v2"` for localStorage
- `STRAIN_META` and `STATUS_META` define colors and labels for badges
- **Settings are merged over `INIT_SETTINGS` on load, never replaced.** A stored or
  pushed payload predates any newly added setting, so a wholesale replace leaves the new
  key `undefined` and every consumer silently falls back. Merging means adding a setting
  never needs a data migration.
- User-facing cage identifiers are the **DLAR cage card number** (`c.dlarId`), falling
  back to the internal id only when absent. The internal id (C001) is an implementation
  detail; it is what you can read on the physical cage that matters in the animal room.
- Deleted records must be filtered out of every aggregate: dashboards, alerts, upcoming
  events, and stat cards all check `!isDeleted` / `!deleted`
- Status filters should use all living statuses (active, mating, pregnant, weaning), not
  just `status === "active"` — see the low-colony alert

### UI Conventions
- **No `window.alert()`.** Validation renders inline via the `FormError` component; async
  outcomes (import, sync) render as banners. `alert()` blocks the whole tab and is
  suppressed outright in some embedded contexts.
- `Modal` provides `role="dialog"`, `aria-modal`, Escape-to-close, backdrop click, focus
  restore, and background scroll lock. Build new dialogs on it rather than hand-rolling.
- Inline styles throughout (no CSS modules or Tailwind) for portability. Responsive rules
  and focus styles live in the single `<style>` block in `App.jsx`.
- Mobile: `.cos-nav` scrolls horizontally, `.cos-pagepad` shrinks padding, and `.cos-wide`
  gives fixed-layout colgroup tables a min-width so columns do not crush. Breakpoints at
  860px and 520px.
- Cross-table column alignment uses `tableLayout:"fixed"` plus an identical `<colgroup>`
  on every table (see `CageColGroup`). Status sub-tables stay separate — do not merge them
  into one table.

---

## Persistence & Sync

Two layers, both required:

**localStorage** (`colonyos_v2`) — written on every state change. `saveState` returns
`{ok,error}`; failures (quota, private mode) surface as a banner. Never swallow them.

**GitHub** (`data/colony.json` on `main`, via the Contents API) — the cross-device source
of truth.
- **Viewers** read the public raw URL on every page load; no PAT needed. Their local cache
  is never authoritative — GitHub always wins for them.
- **Editors** store a fine-grained PAT (Contents: Read and Write) in localStorage under
  `colonyos_github_pat`. It never enters the source.
- A persistent dirty flag (`colonyos_gh_dirty`) marks unpushed local changes. It survives
  reloads, so refreshing before pushing does not let a stale local snapshot shadow GitHub.
  `addLog` sets it; a successful push or pull clears it.
- `beforeunload` warns when closing with unpushed changes.

**Conflict detection:** `ghSave` reads the remote payload (not just its sha) and refuses to
push when the remote `savedAt` differs from the one the session loaded, throwing
`GhConflictError`. `SyncConflictModal` then shows record counts side by side and offers
overwrite / discard-local / cancel. `force: true` bypasses the check and is only ever
passed from that dialog.

> **Gotcha:** `doGitHubSave(force)` takes `force` as its first argument. Never wire it
> directly to `onClick` — React would pass the MouseEvent as `force` (always truthy) and
> silently disable conflict detection. Always use `onClick={() => doGitHubSave()}`.

---

## Excel Import / Export
- Uses the `xlsx` library; mirrors the lab's shared Excel tracking sheet
- Export writes sheets: Colony, Litters, MatingPairs, Experiments, Settings,
  AuditLog_Current, AuditLog_Archives, and `_Metadata`
- Import requires `_Metadata.SchemaVersion === 2` and replaces all current data, then sets
  the dirty flag so a push is required. Results report via an `onResult` callback.
- Manual Excel backups live in `Excel Backups/` (gitignored; OneDrive syncs them)

---

## Backups & Restore
- Git tag **`v3.0.1-restore-point`** — last build-verified state before the Nov 2026
  modernization
- `Backups/<date>_<label>/` — file-level snapshots (gitignored)
- The `data/colony.json` history on `main` is itself a data backup (one commit per push)

---

## Features

### Implemented
- Cage CRUD with split/merge, soft delete, batch ops, and full audit log
- Mating pair/harem setup with sibling and relatedness warnings; harem split
- Litter tracking: gestating → born → weaned, with soft delete
- Lineage SVG visualization with relatedness coefficient
- Experiment cohort tracking with AB cage enrollment
- Planner: sample size → mating pairs + timeline (including a two-phase plan)
- Monthly cost tracking ($1/cage/day)
- Settings: notifications, age-out threshold, min colony sizes
- Excel import/export with schema versioning
- localStorage + GitHub sync with conflict detection
- Live date rolling, inline validation, mobile layout, accessibility baseline

### Planned / In Progress
- Email notification delivery (currently UI-only; needs a backend or EmailJS)
- Cost minimization suggestions (flag redundant singly-housed mice)
- Optional: split App.jsx into modules (deferred — single-file is an intentional
  portability choice; revisit only if maintenance pain outweighs it)
- Code splitting (the bundle is ~784 KB, ~241 KB gzipped, currently unsplit)

---

## Running the App
```powershell
cd colonyos
npm run dev       # requires PowerShell execution policy: RemoteSigned
# OR
npx vite          # if npm.ps1 is blocked
```
App runs at **http://localhost:5173**

On first install on Windows, npm may require:
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

## Deploying
```powershell
cd colonyos
npx vite build
npx gh-pages -d dist      # publishes dist/ to the gh-pages branch
```
Then push source to `main` separately. Bump the version badge in `App.jsx` first so a
successful deploy is visible in the header. Viewers may need a hard refresh
(Ctrl+Shift+R) for a few minutes after publishing.

Before verifying any change, run:
```powershell
npx vite build            # must succeed
npx eslint src/App.jsx    # baseline is 10 known errors; do not regress past it
```

---

## Key Design Decisions
- Single-file React app (App.jsx) — intentional for portability
- No backend; localStorage + GitHub JSON — avoids infrastructure overhead for lab use
- Dark theme default, light theme supported; palettes in `DARK_C` / `LIGHT_C`, consumed
  through `ThemeCtx` and `useC()`
- Inline styles throughout for portability
- Cage = unit of tracking (no individual mouse tags)
- Dates parsed via `parseDate` as local midnight — never `new Date("YYYY-MM-DD")`, which
  parses as UTC and shifts the day
