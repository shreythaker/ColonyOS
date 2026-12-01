# ColonyOS — Technical Manual

**Version:** 3.3.1  
**Last updated:** 1 December 2026  
**Audience:** Lab manager / colony editor  
**App URL:** https://shreythaker.github.io/ColonyOS/

> To export this as a Word document: open this file in VS Code, right-click → *Open Preview*, then copy-paste into Word. Or use Pandoc: `pandoc technical-manual.md -o technical-manual.docx`

---

## Table of Contents

1. [Overview](#1-overview)
2. [Header & Navigation](#2-header--navigation)
3. [Dashboard](#3-dashboard)
4. [Colony](#4-colony)
5. [Breeding](#5-breeding)
6. [Lineage](#6-lineage)
7. [Experiments](#7-experiments)
8. [Planner](#8-planner)
9. [Costs](#9-costs)
10. [Settings](#10-settings)
11. [Biology Rules Reference](#11-biology-rules-reference)
12. [Status Definitions](#12-status-definitions)
13. [GitHub Sync Workflow](#13-github-sync-workflow)
14. [Excel Import / Export](#14-excel-import--export)
15. [Phones & Accessibility](#15-phones--accessibility)
16. [What Changed in 3.1.0](#16-what-changed-in-310)
17. [What Changed in 3.2.0](#17-what-changed-in-320)
18. [What Changed in 3.3.0](#18-what-changed-in-330)

---

## 1. Overview

ColonyOS is a browser-based mouse colony management app for the Montrose Lab. It runs entirely in the browser with no backend server — data is persisted locally via **localStorage** and synced to a JSON file in the GitHub repository for cross-device access.

**Key design principles:**
- The cage (identified by its DLAR cage card number) is the unit of tracking — individual mice are not tagged
- All state changes are logged in a full audit trail
- Strain AB (Apcfl/+ × Cdx2Cre) mice have a disease phenotype window of **4–10 weeks of age**
- Parent strains (A and B) must be maintained at or above configurable minimum thresholds at all times

---

## 2. Header & Navigation

### Status Indicator (top-left)
Shows the current sync state next to the version badge:

| Indicator | Meaning |
|---|---|
| ● GitHub synced | Data matches the last GitHub push |
| ● Unsaved changes | Local changes have not been pushed to GitHub |
| ● Saving… | GitHub push in progress |
| ● Loading… | Fetching from GitHub |
| ● Sync error | Last GitHub operation failed, or a push was refused because of a conflict |
| ● Saved (no PAT) | Saved to browser localStorage only |

If the browser cannot save locally at all (storage full, or private browsing), a red
banner appears under the status bar reading **"Not saved locally"**, with a one-click
**Export backup now** button. Do not dismiss this by ignoring it — until it clears,
your changes exist only in the open tab.

### Push to GitHub Button (top-right)
Appears only when a Personal Access Token (PAT) is configured in Settings. Turns amber and shows **↑ Push to GitHub** when there are unsaved local changes. After a successful push it shows **✓ Saved** in green.

### Status Bar (below navigation)
Displays a live summary: today's date, per-strain mouse counts (active cages only), number of active crosses, and audit log entry count.

The date is genuinely live. The app re-checks the clock every minute and whenever you
return to the tab, so a window left open overnight recalculates every age, weaning
countdown and age-out alert rather than silently reporting yesterday's numbers.

---

## 3. Dashboard

The Dashboard is the home screen. It provides a colony-wide snapshot and surfaces actionable alerts.

### Stat Cards
| Card | What it shows |
|---|---|
| Total Mice | Sum of all mice in non-retired, non-euthanized cages |
| Est. Monthly | Active cage count × $30 (i.e., $1/cage/day) |
| Active Litters | Count of litters with status gestating or born (deleted litters excluded) |

As of 3.3.0 there are three cards. **AB In Window** was removed from the Dashboard; the
same figure is still reported on the [Planner](#8-planner), beside the stock it has to
be planned against, which is where it is actually acted on.

### Active Alerts
Alerts are sorted by urgency (soonest first). Three alert types are generated automatically:

**Weaning alerts** — fires for any non-deleted litter whose wean date is within the configured alert window (default: 7 days). Shows the mother's **DLAR cage card number**, litter ID, strain, wean date, and days remaining.

**Age-out alerts** — fires for every active (non-retired, non-deleted) cage:
- **Danger** (red): cage is at or past the age-out threshold (default: 35 weeks)
- **Soon** (amber): cage is within 3 weeks of the threshold

**Low colony alerts** — fires if the number of non-retired, non-deleted cages of any strain/sex drops below the configured minimum (default: 2 males and 2 females per parent strain). Counts all living statuses (active, mating, pregnant, weaning) — not just "active" cages.

### Upcoming Events
Lists all non-deleted litters that are not yet weaned, sorted by date. Shows:
- **Born litters** → wean date and days until weaning
- **Gestating litters** → expected birth date and days until birth

Dates within 3 days are highlighted red.

Every alert and event identifies cages by their **DLAR cage card number** — the label
physically readable in the animal room — not the internal ColonyOS id (C001). The
litter id still appears in small grey text at the end of each event row, because it is
the only way to match the row back to its record in the Breeding tab. Cages with no
DLAR number recorded fall back to their internal id.

### Colony Overview Table
Per-strain breakdown showing number of male cages, female cages, and active mating pairs. Each row links to the underlying cage counts.

### Recent Activity
Last 10 audit log entries. Each entry shows timestamp, action type, and description.

---

## 4. Colony

The Colony tab is the primary cage management interface. Cages are grouped into collapsible sub-tables by status. The **Euthanized** group is collapsed by default; all others are expanded.

### Columns

| Column | Description |
|---|---|
| DLAR ID | Physical cage card number from DLAR (bold) |
| Colony ID | Internal sequential ID (e.g., C001), in gray |
| Strain | Apcfl/+, Cdx2Cre, or Apcfl/+;Cdx2Cre |
| Sex | M or F |
| Count | Number of mice in the cage |
| DOB | Date of birth |
| Age | Weeks old (calculated live) |
| Status | Color-coded badge (see Status Definitions) |
| Bred | Whether this cage has produced a litter (✓ = proven breeder) |
| Parent Litter | Litter ID this cage originated from (lineage tracking) |
| Exp. | Experiment ID if enrolled in a cohort |
| Notes | Free-text notes |
| Actions | Edit, Split, Merge, Retire/Unretire, Delete |

### Adding a Cage
Click **+ Add Cage**. Required fields: Colony ID (auto-suggested but editable), DLAR ID, strain, sex, mouse count, and date of birth. Optional: parent litter ID (for lineage), experiment ID, and notes.

### Editing a Cage
Click the pencil icon. All fields are editable. Every changed field is recorded in the audit log with old and new values.

### Splitting a Cage
Use when one or more mice need to be moved out of a cage (e.g., a pregnant female being separated from a harem). Enter the number of mice moving out — they receive a new auto-generated Colony ID. The original cage count is reduced by that number.

### Merging Cages
Female-only operation (males cannot be re-housed due to aggression). Select a source cage and a target cage — both must be female and the same strain. The source cage is retired and its mice are added to the target cage. Both cages must have a combined count of ≤ 4 mice.

### Retiring / Euthanizing
The **Retire** action sets a cage to `euthanized` and sets mouse count to 0. This is reversible via the **Unretire** action (restores to `active` with a minimum count of 1).

### Deleting a Cage
Soft-delete: the cage is hidden from all views but retained in data for audit purposes. A deletion reason is required. Deleted cages can be restored from the **Deleted Cages** sub-table.

Deletion is for **correcting a record that should not exist** — a mistyped entry, a
duplicate. It is not how you record that animals are gone; use **Retire/Euthanize** for
that, which preserves the cage in colony history and in cost totals for the period it
was occupied.

As of 3.2.0 a deleted cage contributes **nothing** anywhere: not to mouse or cage counts,
not to housing costs, not to alerts, not to Planner breeding stock, and it no longer
appears in any picker (mating pair, litter parents, experiment enrolment, lineage). It
remains only in the Deleted Cages sub-table, the audit log, and Excel/GitHub backups.

> Because deleted cages are excluded from cost history as well as current cost, deleting
> a cage that genuinely housed animals will retroactively lower past months in the Costs
> tab. Retire such a cage instead of deleting it.

### Batch Actions
Select multiple cages using the checkboxes (or **Select All**). Available batch actions: Retire all selected, Unretire all selected, Delete all selected.

### Audit Log Sub-tab
Full timestamped log of all colony operations. Can be archived (moves old entries to the archived log) or cleared entirely. Archived logs are accessible via the **Archived** sub-tab.

### Breeding Refresh
The **Refresh Breeding Status** button scans all cages and automatically updates weaning-age pup cages to `weaning` status when their litter's wean date has passed.

---

## 5. Breeding

The Breeding tab manages mating pairs/harems and litter tracking.

### Mating Pairs Sub-tab

#### Setting Up a Pair
Click **+ New Pair/Harem**. Configure:
- **Type:** Pair (1F + 1M) or Harem (up to 3F + 1M)
- **Strain:** must match across all cages in the pairing
- **Male cage** and **female cage(s)**
- **Setup date**

**Harem requirement:** the male cage must have `hasBreed = true` (proven breeder). The app warns if this is not met.

**Sibling check:** if any two cages share the same parent litter ID, a warning is shown. The relatedness coefficient is also calculated and displayed — pairings with r ≥ 0.10 generate a warning.

On creation, all female cages are automatically set to `mating` status; the male cage remains unchanged.

#### Pair Status Workflow
Update pair status using the status dropdown. Status changes automatically update cage statuses:

| Pair status → | Male cage | Female cage(s) |
|---|---|---|
| → Pregnant | mating → active | mating → pregnant |
| → Birthed | mating → active | pregnant → weaning |
| → Retired | — | weaning → active |

#### Harem Split
When one female in a harem becomes pregnant and needs to be separated:
1. Use **Split Pregnant Female** on the harem entry
2. A new cage is created for the pregnant female and a new mating pair record is created with status `pregnant`
3. The new pair retains the original harem's setup date
4. If only one female remains in the original harem, it is automatically downgraded from harem to pair

#### Editing a Pair
Click the pencil icon. Changes to cage assignments, setup date, or notes are permitted. All changes are logged.

### Litters Sub-tab

#### Adding a Litter
Click **+ Add Litter**. Fields:
- Mating pair (links the litter to a pair automatically)
- Strain, mother cage, father cage
- Status: gestating, born, or weaned
- Expected birth date (required for gestating)
- Birth date, wean date, pup counts (required for born/weaned)
- Notes

Wean date is auto-calculated as birth date + 21 days when a birth date is entered.

#### Updating a Litter
Click the pencil icon on any litter row. When birth date is entered for a gestating litter, wean date is auto-populated. Changes update the parent pair's `hasBreed` flag on the mother and father cages.

#### Deleting a Litter
Soft-delete with a required reason. Deleted litters are hidden from the Dashboard, Upcoming Events, and all alert calculations. They can be restored.

---

## 6. Lineage

The Lineage tab provides two tools for tracking heredity.

### Family Tree
Select any cage from the dropdown. The app renders an SVG family tree showing:
- The selected cage as the root
- Its parent litter and the mother/father cages
- Up to 3 generations of ancestry
- Strain-colored nodes and relationship labels

### Relatedness Checker
Select any two cages. The app computes the relatedness coefficient (r) via a recursive ancestor walk:

| r value | Label |
|---|---|
| 1.0 | Same cage |
| 0.5 | Parent–offspring |
| ≥ 0.48 | Full siblings |
| ≥ 0.23 | Half-siblings or closer |
| ≥ 0.10 | Related (cousins or closer) |
| > 0 | Distantly related |
| 0 | Unrelated |

Pairings with r ≥ 0.10 should be avoided.

---

## 7. Experiments

The Experiments tab tracks cohorts of AB mice for disease onset studies.

### Creating an Experiment
Click **+ New Experiment**. Fields: name, description, target N (number of AB mice needed), start date, and notes. Status defaults to `planned`.

### Enrolling Cages
Click **Enroll Cages** on any active experiment. A multi-select list shows all AB cages not already enrolled elsewhere. Selected cages are linked to the experiment and their `experimentId` field is set.

### Completing an Experiment
Click **Complete** to set status to `completed` and record the end date as today.

### Experiment Status
| Status | Meaning |
|---|---|
| Planned | Not yet started |
| Active | In progress; cages enrolled |
| Completed | End date recorded |

---

## 8. Planner

The Planner answers one question: **when can I have N cross offspring of a given sex, from contemporaneous litters, and which animals do I pair to get there?**

As of 3.3.0 the start date is an *output*, not an input. You no longer supply a target date for the app to pass or fail — it works out the earliest week the colony can actually field enough eligible females, and builds the timeline from there.

### Inputs
- **Offspring needed (n):** how many cross mice the experiment requires
- **Sex required:** males only, females only, or either
- **Pups per litter:** conservative estimate, default 6
- **Notes:** optional, echoed into the report

### Parent Strain Stock panel

Counts are in **mice, not cages** — a cage holds up to four animals, so a cage count says little about breeding capacity. One row per strain and sex:

| Column | Meaning |
|---|---|
| Total | All living mice of that strain and sex |
| In window | Aged 8–35 weeks |
| Breedable | In window **and** passing the first-mating rule — the number that can actually be paired |
| Soon | Under 8 weeks now, but inside the window within 4 weeks |

**Soon** is the column that makes "wait two weeks and set everything up at once" a visible option rather than something you work out by hand.

### Eligibility rules

A female is breedable when she is 8–35 weeks old **and** either:
- she has littered before (proven), or
- she is under the first-mating age cap (default 15 weeks)

A virgin female past the cap is excluded from plans. Breeding a female for the first time late carries a higher complication rate and smaller litters, so she is left out rather than counted and hoped for. She still appears in the report's risk list as fallback stock, with her age, so the decision to override is yours.

Males have no first-mating cap and **no hard upper age limit**. Past 35 weeks they are flagged in the risk list rather than dropped, because that threshold is a cost and retirement policy, not the end of fertility.

> **Proven status** is read as the proven-breeder flag **or** a non-empty litter history. The flag alone is not sufficient: it is only written when a litter is marked *born*, so females that littered before that behaviour existed still carry a history with the flag unset. Reading both means no data migration is needed. Use **Breeding Refresh** on the Colony tab to persist the flag so the Proven/Virgin badges agree.

### How the start date is found

The Planner scans forward week by week and takes the first week in which enough eligible females exist at the same time.

It is a scan rather than a formula because eligibility is **not** monotonic in time. Waiting a week brings young animals into the window, but it also pushes older ones out of it and pushes virgins past the first-mating cap. "Wait longer" is not reliably "have more". Counting week by week is what lets the Planner notice that a 34-week proven female is no use to a cohort that cannot start for another two weeks.

### Pairing rules

A cross needs one parent of each strain, so a strain's females are limited by the **opposite** strain's males:

- A **proven** male can hold a harem — several females, all of one strain
- A **virgin** male can only take a single female (a pair)
- Harems are filled before pairs, since a harem is one cage instead of several

Females are grouped into **age-matched blocks** (within 4 weeks of each other) before males are considered. A female with no age-peers lands in a block of one and gets her own pair rather than being housed with animals of a very different size. Within that, oldest animals go first — they are the ones that must work now or age out — which also keeps male age at or above female age.

The Planner then **trims** to what the target actually needs. It deliberately computes every pairing the colony could support, but setting all of them up for a small n would mean cages and pups the experiment has no use for.

### Output

**Direct plan** — current stock is sufficient:
- Verdict with the earliest feasible start date and what gates it
- Named matings, harems and pairs, each animal given as
  `DLAR-id (sex, age, proven)` — sex is colour-coded, **blue M** and **pink F**, so the
  two sides of a pairing read apart at a glance at the rack
- Week-by-week timeline, each milestone given as a **date range**
- Expected yield against the target, with a shortfall warning
- Cost estimate for mating and offspring cages
- Risk list: males past 35 weeks at pairing, females eligible today that age out before the start date, and virgins excluded by the first-mating cap

**Two-phase plan** — stock cannot reach the target at any point:
- The best the colony could ever field, and by how much that falls short
- Phase 1 intra-strain matings to breed the parent strains up
- Phase 2 cross date, and — importantly — how much of the *current* stock will still be eligible by then, since animals age out while Phase 1 runs
- A warning when the projection is *still* short after Phase 1

### Biology assumptions used by the planner
- Sexual maturity: 8 weeks
- Age-out: 35 weeks
- Pairing → birth: **3.5–4.5 weeks**, reported as a range rather than a single date
- Weaning: 3 weeks after birth
- Cross phenotype window: 4–10 weeks of age
- Litter size: 6 pups (conservative), 50% sex ratio
- Harem age spread: 4 weeks
- Forward scan horizon: 78 weeks

> Every date in the report is a span, because time-to-birth is only known to within about a week and every later milestone inherits that uncertainty.

### Known limitations
- The gap calculation counts only cross mice **already** in the 4–10 week window. Cross litters currently gestating, or weaned but under 4 weeks old, are invisible to it, so it can over-recommend. The Planner is not passed the litter list.
- Relatedness is not checked. For a cross this is mostly moot — the parents come from opposite strains and so cannot be siblings — but Phase 1 intra-strain matings carry real sibling risk. Check the Lineage tab.
- The plan is text. It is not saved, exported, or convertible into mating pair records; you re-enter the pairings in the Breeding tab.

---

## 9. Costs

The Costs tab provides a monthly housing cost breakdown at $1/cage/day.

### Summary Cards
- Total cost to date (sum of all active cage-days since their activation date)
- Current monthly run rate
- Average cost per mouse

### Per-Cage Breakdown
Table listing every active cage with its activation date, days housed, and cost to date. Sorted by cost descending.

### Cost Minimization
Flags singly-housed cages where consolidation might reduce cage-days without violating the 4-mice-per-cage limit.

---

## 10. Settings

### General — Email Notifications
Enter a notification email address and toggle which alert types to send (weaning, age-out, low colony, monthly cost digest). Note: email delivery requires a backend integration; this UI only configures the triggers.

**Upcoming Weanings preview:** shows any litters wean-due within the alert window as a preview of what would be emailed.

### General — Alert Thresholds
| Setting | Default | Effect |
|---|---|---|
| Wean alert days | 7 | Days before wean date to show alert |
| Age-out threshold | 35 weeks | Age at which retirement alert fires |
| Min. males per strain | 2 | Triggers low colony alert if breached |
| Min. females per strain | 2 | Triggers low colony alert if breached |

### General — Breeding Rules
Added in 3.3.0. These drive the Planner's capacity arithmetic.

| Setting | Default | Effect |
|---|---|---|
| Max females per harem | 2 | Females one proven male can cover. **Clamped to 3** — a cage holds 4 mice and the harem male is one of them. |
| First-mating age cap (weeks) | 15 | A female that has never littered is not paired for the first time past this age. Proven breeders are capped only by the age-out threshold. |

The harem clamp is applied where the value is read, not on the input, so a figure
arriving from an Excel import or a GitHub payload cannot bypass it either.

### General — GitHub Sync
Configure the Personal Access Token (PAT) for pushing data to GitHub.

1. Generate a PAT at github.com → Settings → Developer Settings → Fine-grained tokens
2. Required permission: **Contents: Read and Write** on the `shreythaker/ColonyOS` repository
3. Paste the PAT into the field and click **Save PAT**
4. Use **Test Connection** to verify
5. Use **Pull from GitHub** to manually fetch the latest data
6. The **↑ Push to GitHub** button in the header saves all data to `data/colony.json` in the repo

PAT is stored only in your browser's localStorage — it never leaves your machine and is never embedded in the code.

If a push is refused because another device wrote newer data, a **Sync conflict** dialog
appears instead of the push going through. See [section 13](#13-github-sync-workflow).

### Advanced — Data Management
Access requires entering a password (set in source code). Options:
- **Export Excel:** downloads a full `.xlsx` backup (eight sheets — see [section 14](#14-excel-import--export))
- **Import Excel:** restores data from a previously exported `.xlsx` backup. **Overwrites all current data.** The result — success with record counts, or the reason it failed — appears as a banner directly beneath the button. The app is automatically marked as having unsaved GitHub changes after a successful import.
- **Hard Reset:** exports a backup then wipes all data and restores defaults. Irreversible without the backup.

---

## 11. Biology Rules Reference

| Rule | Value |
|---|---|
| Weaning age | 3 weeks post-birth |
| Female fertility window | 8–36 weeks |
| Female age-out threshold | 35+ weeks (configurable) |
| Male age-out threshold | 35+ weeks (configurable) |
| Pair: male + female ratio | 1M + 1F |
| Harem: male + female ratio | 1M + up to 3F |
| Harem requirement | Male must be a proven breeder (hasBreed = true) |
| Re-housing rule | Males cannot be re-housed after separation. Females can be re-housed but receive a new cage card. |
| Litter size (typical) | 6–8 pups, slightly more females |
| Time to pregnancy | 1–2 weeks after pairing |
| Gestation | ~3 weeks |
| AB disease phenotype window | 4–10 weeks of age |
| Max mice per cage | 4 |
| Housing cost | $1/cage/day |
| Sibling mating | Avoid — app warns if parent litter IDs match |
| Relatedness threshold for warning | r ≥ 0.10 |

---

## 12. Status Definitions

### Cage Statuses
| Status | Color | Meaning |
|---|---|---|
| Active | Green | Normal housing, not in a mating pair |
| Mating | Yellow | Paired with a mate; awaiting pregnancy confirmation |
| Pregnant | Pink | Pregnancy confirmed |
| Weaning | Purple | Pups present, approaching wean date |
| Retired | Gray | Removed from breeding colony |
| Euthanized | Red | Mouse count set to 0; cage closed |

### Mating Pair Statuses
| Status | Meaning |
|---|---|
| Waiting | Pair set up; checking for pregnancy |
| Pregnant | Pregnancy confirmed |
| Birthed | Litter born; wean date set |
| Retired | Pair dissolved |

### Litter Statuses
| Status | Meaning |
|---|---|
| Gestating | In utero; expected birth date set |
| Born | Litter born; wean date set |
| Weaned | Pups moved to separate cages |

---

## 13. GitHub Sync Workflow

### How data is stored
All colony data is saved as `data/colony.json` in the `main` branch of the `shreythaker/ColonyOS` repository. This is separate from the deployed app files (which live on the `gh-pages` branch).

### On every page load
The app always fetches `data/colony.json` from the public GitHub raw URL — no PAT required. The decision of whether to apply it:
- **Viewer (no PAT):** GitHub data always wins over local cache
- **Editor (with PAT), no dirty flag:** timestamps decide; whichever is newer is used
- **Editor (with PAT), dirty flag set:** GitHub always wins — local changes are considered unpushed and stale

### The dirty flag
A flag (`colonyos_gh_dirty`) is written to localStorage whenever any user action occurs (cage edit, pair update, litter change, Excel import). It is cleared only when a successful GitHub push or pull completes. This flag persists across page reloads, ensuring that if you refresh before pushing, GitHub data still takes precedence.

### Pushing
Click **↑ Push to GitHub** in the header. This calls the GitHub Contents API to write the current state as a JSON file. A `savedAt` timestamp is embedded in the JSON for sync ordering.

### Conflict detection (new in 3.1.0)

Before writing, the app reads what is currently on GitHub and compares its `savedAt`
against the version this browser session originally loaded. If they differ, another
device pushed in the meantime and your push would erase that work — so **nothing is
sent** and a **Sync conflict** dialog opens instead.

The dialog shows both sides so the choice is informed rather than a guess:

| Panel | Shows |
|---|---|
| **This device** | the timestamp your session loaded from |
| **On GitHub** | the timestamp of the newer data someone else pushed |

Underneath is a record-count comparison with any differing count highlighted in amber.
Cages are broken out by state, because a single cage total mixes living, euthanized and
deleted records and so can differ between two sides by a number that tells you nothing:

| Row | Counts |
|---|---|
| Cages — active | Living cages: active, mating, pregnant, weaning |
| Cages — euthanized/retired | Cages whose animals are gone, kept for history |
| Cages — deleted | Records removed as data-entry corrections |
| Litters / Mating pairs / Experiments / Audit log | Raw record counts |

Three choices:

| Choice | Effect |
|---|---|
| **Cancel** | Nothing happens. Your local changes stay, GitHub stays as it is. Safest while you work out what happened. |
| **Discard mine, load GitHub** | Replaces everything in this browser with the GitHub version. **Your unpushed local changes are lost.** |
| **Overwrite GitHub with mine** | Force-pushes this device's state. **The other device's work is lost.** |

Neither destructive option can be undone from inside the app, so export an Excel backup
first if you are unsure — it captures this device's state before either choice is
applied. The dialog says this too.

**Why this exists.** Before 3.1.0 the app fetched only the file's identifier immediately
before writing, which meant a push always succeeded. If you opened the app on one laptop
in the morning, pushed from a second laptop at midday, then pushed from the first in the
afternoon, the midday work was silently overwritten with no warning. That is no longer
possible without explicitly choosing it.

**Avoiding conflicts entirely:** use **Pull from GitHub** in Settings before starting a
session on a second machine. That resets the baseline to the current remote state.

### Warning on close
If the dirty flag is set when you try to close or refresh the tab, the browser shows a generic "leave site?" confirmation dialog.

---

## 14. Excel Import / Export

### Export
Click **Export Excel** in the header at any time. Downloads a `.xlsx` file with three sheets:

| Sheet | Contents |
|---|---|
| `_Metadata` | App version, export date, schema version, and record totals |
| `Colony` | All cage records, including soft-deleted ones |
| `Litters` | All litter records, including soft-deleted ones |
| `MatingPairs` | All mating pair and harem records |
| `Experiments` | All experiment cohorts |
| `Settings` | Alert thresholds and notification preferences |
| `AuditLog_Current` | The active audit log (up to 500 entries) |
| `AuditLog_Archives` | Previously archived audit log batches |

The export is a complete backup — everything the app holds — and can be used to restore
via Import. Keep these: they are the only recovery path if both localStorage and the
GitHub copy are lost or wrong.

### Import
In Settings → Advanced → Import Excel. Select a previously exported `.xlsx` file. **All current data is replaced.** The app immediately marks the data as having unsaved GitHub changes (dirty flag set) so a push is required before closing.

### Notes
- Import reads the exact column structure from the export. Do not rename sheet tabs or column headers.
- The file must carry `SchemaVersion = 2` in its `_Metadata` sheet. Anything else is
  refused with an explanatory banner rather than imported partially.
- Import does not validate biology rules — it restores whatever was in the file.
- After import, verify data on the Dashboard before pushing to GitHub. An imported file
  is treated as unpushed local change, so you will be prompted if you try to close first.

---

## 15. Phones & Accessibility

### On a phone or narrow tablet
The app is usable in the vivarium from a phone as of 3.1.0:
- The eight-section navigation bar scrolls sideways instead of collapsing into an
  unusable pile — swipe it to reach Costs and Settings.
- Page margins tighten and the header stacks to reclaim vertical space.
- Wide tables (Colony, and the Breeding pair/litter tables) scroll horizontally inside
  their card. Column alignment is preserved rather than columns being crushed to
  illegible widths, so swipe sideways to reach Notes and Actions.
- The mouse/cage/cost summary in the header is hidden below 520px to make room. The same
  figures are on the Dashboard.

### Keyboard and screen readers
- Every dialog can be dismissed with **Escape** or by clicking outside it, and takes
  keyboard focus when it opens, returning focus where it was on close.
- A visible focus ring marks the focused control — several are icon-only.
- The navigation is exposed as a tab list, table headers are marked as column headers,
  and the previously unlabelled row, select-all and enrolment checkboxes now announce
  which cage they refer to.
- Sync status and error banners announce themselves when they change.
- If the operating system is set to reduce motion, transitions and animations are
  disabled.

This is a reasonable baseline, not a full WCAG audit.

---

## 16. What Changed in 3.1.0

Released 30 November 2026.

### Data safety
- **Sync conflict detection.** A push that would overwrite another device's newer work is
  now refused, with a dialog offering an informed choice. See
  [section 13](#13-github-sync-workflow). Previously such a push succeeded silently.
- **Live dates.** Ages, weaning countdowns and age-out alerts now refresh while the tab
  stays open. Previously a window left open overnight kept showing the previous day's
  figures.
- **Local save failures are visible.** A failed browser save (storage full, private
  browsing) now raises a banner with a one-click export. Previously it failed silently and
  the app still looked saved.

### Interface
- **No more browser pop-ups.** All 13 blocking alert dialogs are gone. Form problems
  appear inline next to the buttons. Import results and the advanced-settings password
  error appear as banners.
- **Phone layout** and an **accessibility baseline** — see [section 15](#15-phones--accessibility).

### Corrections carried over from 3.0.1
- Deleted litters no longer appear in dashboard alerts, Upcoming Events, the Active
  Litters count, or the Settings weaning preview.
- The low-colony alert counts all living cages (including mating, pregnant and weaning),
  not only those with status "active".

### Known limitations
- Email notification delivery is still UI-only. No mail is actually sent.
- The conflict dialog resolves at whole-snapshot granularity. It does not merge changes
  record by record, so choosing a side discards the other side's unpushed work.

### 3.1.1 (same day)
A follow-up fix. As the editor, the app was loading colony data from GitHub's public
file URL, which is served through a cache that can lag several minutes behind. Two
consequences, both now fixed:

- **"Last synced" could go backwards.** Immediately after a push Settings showed the
  correct time, but refreshing the page showed an earlier one — the cache was still
  serving the previous version.
- **False conflicts.** That same timestamp is what the conflict check compares against,
  so a stale value could make your *own* next push look like someone else's conflicting
  edit, on a single laptop with no second editor involved.

As the editor you now read through the authenticated API, which is immediately
consistent. Viewers still use the public URL — they never push, so a few minutes of lag
only affects how fresh their view is, never data safety.

### 3.1.2 (same day)
A one-character bug in 3.1.1 made the editor unable to read colony data from GitHub at
all. Symptoms were: the "last synced" line vanished after a refresh, **Pull from
GitHub** reported "No colony data found on GitHub yet" on every machine, and a second
laptop could not see changes pushed from the first.

Pushing always worked, so no data was lost — the file on GitHub was correct the whole
time, it just could not be read back.

**Important:** the same bug also meant conflict detection never actually ran, from
3.1.0 until this fix. It appeared to be active but was skipped every time, so two
devices could still overwrite each other silently during that window.

**Test conflict detection on 3.1.2 or later.** Earlier versions will not produce a
conflict dialog at all.

---

## 17. What Changed in 3.2.0

Soft-deleted cages were still being counted as living ones. Deleting a cage sets a
deleted flag but leaves its status alone, and 29 separate places in the app filtered on
status without also checking that flag.

With two deleted cages present, the app reported:

| Figure | Showed | Correct |
|---|---|---|
| Total Mice | 46 | 44 |
| Cages | 23 | 21 |
| Housing cost | $23/day | $21/day |
| Strain-A breeding males (Planner) | 6 | 4 |

The cost error would have compounded: deletion sets no deactivation date, so the
cage-day calculation treated a deleted cage as still occupied and would have kept
charging for it indefinitely. Deleted cages also still appeared in the mating-pair,
litter-parent, experiment-enrolment and lineage pickers.

All of it is now excluded at a single point, so a future filter cannot miss the check.
Backups still contain deleted records, and the Colony tab still lists them under
**Deleted Cages** — see [Deleting a Cage](#deleting-a-cage).

The conflict dialog now breaks cages into active, euthanized/retired and deleted rather
than showing one combined total.

---

## 18. What Changed in 3.3.0

### Strain nomenclature corrected
Strain A is **Apc^fl/+**, not Apc^fl/fl, throughout the app. The compound strain is written
`Apcfl/+;Cdx2Cre` — a semicolon, which is standard two-locus nomenclature and avoids the
unreadable `Apcfl/+/Cdx2Cre`.

Excel export now writes the new spellings. Import still accepts the old `Apcfl/fl` forms as
aliases, so **existing Excel backups continue to load** — nothing in `Excel Backups/` is
orphaned by this change.

### Dashboard
Alerts and Upcoming Events now identify cages by their **DLAR cage card number** instead of
the internal ColonyOS id. Weaning alerts previously named no cage at all, only a litter id,
which did not tell you which cage to go to.

The **AB In Window** stat card was removed; the Dashboard now shows three cards. That figure
is still on the Planner, next to the stock it has to be planned against.

### Planner rebuilt
The target date is gone as an input — the Planner now **estimates the timeline** instead of
grading a date you supply. See [Planner](#8-planner) for the full rules. In summary:

| Before | After |
|---|---|
| You supply a target date; app says feasible or not | App computes the earliest feasible start date |
| Stock counted in cages | Stock counted in mice, with in-window and "entering soon" columns |
| Any 8–35 week female counted as available | First-mating age cap excludes virgins paired too late |
| Target n of AB mice, sex ignored | Target n **of a given sex**, at a 50% sex ratio |
| Harems a text tip only | Harems allocated, age-matched, and costed |
| Single dates | Date ranges reflecting the 3.5–4.5 week birth window |
| Pairs every eligible female | Trims the plan to what the target needs |

New in Settings: **max females per harem** (default 2, clamped to 3) and **first-mating age
cap** (default 15 weeks).

### 3.3.1 (same day)
Presentation only. Every animal in a plan now carries its sex beside the cage id as a
colour-coded letter (blue **M**, pink **F**), which is what makes a pairing line readable
without cross-checking the Colony tab. Three pieces of now-redundant chrome were dropped
from the Planner: the "mice, not cages" subtitle, the explanatory note under the
**Estimate Timeline** button, and the last hardcoded "AB" label, which now uses the strain
name like everything else.

### Proven-breeder detection fixed
Females that had littered before the born-handler wrote the proven flag were still being
counted as virgins. Because the Planner's eligibility rule turns entirely on proven-versus-
virgin, this silently discarded real breeders from plans. Proven status is now read as the
flag **or** a non-empty litter history, and **Breeding Refresh** backfills the flag for
females — it previously did this for males only.

### Settings hydration
A stored or pushed payload written before a setting existed left that key undefined, because
settings were replaced wholesale on load rather than merged over the defaults. Settings are
now merged, so adding a setting never needs a data migration.
