# ColonyOS — Viewer Guide

**App URL:** https://shreythaker.github.io/ColonyOS/
**App version:** 3.3.1 · **Guide updated:** 1 December 2026

This guide is for lab members who want to check on the colony. You don't need an account or password — just open the link and the latest data loads automatically. It works on a phone as well as a computer.

> **Checking the version:** the number next to the ColonyOS name in the top-left corner should read **v3.3.1**. If it shows something older, do a hard refresh (**Ctrl + Shift + R**, or **Cmd + Shift + R** on a Mac).

---

## What is ColonyOS?

ColonyOS is a live dashboard for the Montrose Lab mouse colony. It tracks all cages, breeding pairs, litters, and experiments in one place. Data is updated by the colony manager and synced to the cloud — what you see is always current.

---

## Navigating the App

Click any tab in the top navigation bar to switch views.

| Tab | What you'll find there |
|---|---|
| **Dashboard** | Quick summary, active alerts, and upcoming events |
| **Colony** | Full list of all cages and their current status |
| **Breeding** | Active mating pairs and litter tracking |
| **Lineage** | Family tree and relatedness tool |
| **Experiments** | Cohort tracking for disease onset studies |
| **Planner** | Sample size and timeline calculator |
| **Costs** | Housing cost breakdown |
| **Settings** | Configuration (editor only) |

---

## Using it on a phone

The app works in the vivarium from a phone:

- **Swipe the navigation bar sideways** to reach the sections that don't fit on screen (Costs, Settings).
- **Wide tables scroll sideways too.** On the Colony page, swipe the table left to see Notes and Actions. The columns stay lined up rather than being squashed.
- The mouse and cage totals normally shown in the top bar are hidden on narrow screens to save room — the same numbers are on the Dashboard.

---

## Dashboard

The first thing you see when you open the app. It has four sections:

### Summary cards (top row)
- **Total Mice** — how many mice are currently housed
- **Est. Monthly** — estimated housing cost this month at $1/cage/day
- **Active Litters** — number of litters currently gestating or born

There were four cards before version 3.3.0. **AB In Window** moved to the Planner page,
where it sits next to the breeding stock it relates to.

### Active Alerts
Color-coded flags that need attention:

🔴 **Red (Danger)** — needs action soon
- A cage has reached the retirement age threshold (35+ weeks)
- A parent strain has dropped below the minimum cage count

🟡 **Amber (Warning)** — coming up soon
- A litter is due to be weaned within the next 7 days
- A cage is approaching retirement age

### Upcoming Events
A timeline of the next expected births and weanings, sorted by date. Red dates are within 3 days.

Alerts and events name cages by the **cage card number from the animal facility** — the
one written on the physical cage — so you can walk straight to it. The short litter code
(like `L021`) appears in small grey text at the end of each row; quote that if you need
to ask the colony manager about a specific litter.

### Colony Overview
A quick table showing how many male and female cages exist per strain, and how many active crosses are running.

---

## Colony

Shows every cage grouped by status. Click the arrow next to a status group to expand or collapse it.

### What the columns mean

| Column | Meaning |
|---|---|
| **DLAR ID** | The physical cage card number on the rack |
| **Colony ID** | Internal reference number (e.g., C001) |
| **Strain** | Which mouse strain is in this cage |
| **Sex** | M = male, F = female |
| **Count** | Number of mice in the cage |
| **DOB** | Date of birth |
| **Age** | How old the mice are in weeks |
| **Status** | Current cage status (see color guide below) |
| **Bred** | ✓ means this cage has produced a litter before |
| **Parent Litter** | Which litter these mice came from (if known) |
| **Exp.** | Experiment this cage is enrolled in (if any) |
| **Notes** | Any notes added by the colony manager |

### Cage status colors

| Color | Status | What it means |
|---|---|---|
| 🟢 Green | Active | Normal housing |
| 🟡 Yellow | Mating | Paired with a mate |
| 🩷 Pink | Pregnant | Pregnancy confirmed |
| 🟣 Purple | Weaning | Pups present, wean date approaching |
| ⚫ Gray | Retired | Removed from breeding colony |
| 🔴 Red | Euthanized | Cage closed, mice no longer present |

### Strains

| Label in app | Full name | Color |
|---|---|---|
| Apcfl/+ | Strain A — floxed Apc allele | Blue |
| Cdx2Cre | Strain B — Cre driver | Orange |
| Apcfl/+;Cdx2Cre | Strain AB — disease model | Purple |

Strain A was written `Apcfl/fl` before version 3.3.0. The correct genotype is
`Apcfl/+`, so the label changed; the animals and the records did not.

---

## Breeding

### Mating Pairs tab
Lists all active breeding set-ups. Each entry shows:
- The pair or harem ID
- Which cages are involved (male and female)
- When the pair was set up
- Current status: **Waiting → Pregnant → Birthed → Retired**

### Litters tab
Tracks every litter from conception to weaning:
- **Gestating** — in utero, expected birth date shown
- **Born** — pups born, wean date shown
- **Weaned** — pups moved to their own cages

---

## Lineage

### Family Tree
Pick any cage from the dropdown to see a diagram of its ancestry — up to 3 generations back.

### Relatedness Checker
Pick two cages to see how closely related they are. This is used to avoid inbreeding when setting up new pairings.

---

## Experiments

Lists all experiment cohorts. Each cohort tracks a group of AB (disease model) mice being monitored for the phenotype onset between 4 and 10 weeks of age.

- **Planned** — not yet started
- **Active** — mice enrolled, monitoring in progress
- **Completed** — experiment closed, end date recorded

The progress bar shows enrolled mice vs. the target number.

---

## Planner

Enter how many cross mice an experiment needs and which sex. The Planner works out
**when** you could have them:

- The earliest date the colony could start the matings, and what is holding it up
- Which specific cages to pair, and which to put together as a harem — each animal is
  listed as its cage card number followed by sex, age and whether it has bred before,
  with a blue **M** or pink **F** for the sex
- A week-by-week timeline through to the end of the 4–10 week study window
- An estimated housing cost

You do not give it a deadline. Before version 3.3.0 you typed a target date and the app
told you whether it was achievable; now it calculates the date for you.

Dates are shown as ranges (for example *Jan 9 – Jan 16*) because the time from pairing to
birth is only predictable to within about a week, and every later step inherits that.

The **Parent Strain Stock** table counts individual mice rather than cages, and its
"Soon" column shows young animals that will be old enough to breed within four weeks —
which is often the reason a plan recommends waiting a fortnight and setting everything up
at once.

This is a read-only planning tool — it doesn't make any changes to the colony.

---

## Costs

Shows housing costs at $1 per cage per day. Useful for tracking how much each strain or cohort is costing to maintain. The per-cage table is sorted from most expensive to least.

---

## Frequently Asked Questions

**The page loaded but I see old data — what do I do?**  
Try a hard refresh: press **Ctrl + Shift + R** (Windows) or **Cmd + Shift + R** (Mac). The app fetches the latest data from the cloud every time it loads, and as a viewer you always get the cloud copy rather than anything cached on your machine.

**I see "default" cage names like C001, C002. Is this the real data?**  
If those cages don't match the physical colony, the app may still be loading. Wait a few seconds and refresh. If the problem persists, let the colony manager know.

**Can I accidentally change anything?**  
No. Editing requires a Personal Access Token that only the colony manager has configured. As a viewer you can click around freely — nothing you do is saved anywhere or visible to anyone else.

**Do the ages and countdowns stay correct if I leave the tab open?**  
Yes. As of version 3.1.0 the app re-checks the date every minute and whenever you return to the tab, so ages, weaning countdowns and alerts stay accurate even if the window has been open overnight.

**Is what I am seeing definitely up to date?**  
It reflects the last time the colony manager pushed data to the cloud. Day-to-day changes made on their laptop appear here once they push. If something looks out of date for more than a day, ask them to push.

**What does "AB In Window" mean?**  
AB mice (Apcfl/+;Cdx2Cre) develop the intestinal phenotype between 4 and 10 weeks of age. "In Window" means those mice are currently in that age range and available for experiments. The figure used to be on the Dashboard; since version 3.3.0 it lives on the Planner page.

**Who do I contact if something looks wrong?**  
Contact the colony manager. Share the **DLAR ID** (the animal facility cage card number, the first column) or the litter ID so they can locate the record quickly.
