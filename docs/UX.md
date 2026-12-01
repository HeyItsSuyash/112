# 112 — UX Framing (v0.1)

Clickable prototype: `docs/ux-prototype.html` (all data in it is example data).

## Navigation

Four tabs in a bottom bar (Android thumb reach). The app opens on **Time Blocks**.

| Tab | Job | Opens with |
|---|---|---|
| Journal & Notes | Talk to the app; the AI's memory of you | Tonight's entry |
| Deadlines | Every dated thing, from any source | "Needs your OK" queue |
| Time Blocks *(home)* | What to do right now | Current block + today's timeline |
| Life Left & Progress | The long view | Countdown to 18 Sep 2047 |

### Global elements (every screen)
- **Now bar** (top): current block, minutes left, progress line, and a days-left pill that links to Life.
- **+ Capture** (floating button): type, paste or attach anything (image / Word / PDF / .ics / CSV).
  The AI classifies it: deadline → Deadlines + prep blocks; thought → Notes; file → dates extracted for review.
- **Change messages with Undo**: every automatic replan says what moved ("3 moved, 1 pushed to tomorrow") and can be undone.

## Screen 1 — Journal & Notes
Segmented: **Journal | Notes | Files**
- **Journal**: night review in under a minute: energy 1–5, mood, "what moved you forward", "what pulled you off track", free text.
  Past entries show a one-line AI reading of the day. Energy and distractions feed tomorrow's plan.
- **Notes**: free notes, tagged to goals, searchable.
- **Files**: upload images and Word files (also PDF, .ics, CSV). The AI extracts dates → sends them to Deadlines for approval.

## Screen 2 — Deadlines
- Filters: All / Coursework / Opportunities / Personal.
- **Needs your OK**: opportunities from the daily research run, low-confidence email extractions, dates found in uploads.
  Each card: source, goal it serves, deadline, effort, why it fits. **Add to plan** creates the deadline + prep tasks and replans.
  **Not for me** trains the research.
- **List** grouped This week / This month / Later. Each item: date tile, title, countdown, hard/soft, source inbox or file,
  prep progress, 5-step priority. Changing priority replans Time Blocks.

## Screen 3 — Time Blocks (home)
- Week strip, day stats (focus used vs cap, protected time, items that didn't fit).
- **Priority stack**: today's flexible tasks in planner order; ▲▼ changes priority and the day replans instantly.
- **Timeline** 06:30–22:45. Block types:
  - Fixed 🔒 (classes, meetings, from inboxes/calendars) — never move.
  - Protected (sleep, meals, wake routine, daily "good stuff") — never scheduled over.
  - Goal work and deadline prep — placed by the planner.
  - Open gaps shown as dashed slots.
- Current block: **Done** (frees time, pulls work forward), **Snooze 10m**, **Skip** (one reschedule; second skip → tomorrow + night review).
- **Moved to tomorrow**: what didn't fit the cap.

### Planner rules (v0)
1. Fixed and protected blocks are placed first.
2. Flexible tasks are ordered by `priority × 100 + deadline urgency`.
3. Each task goes into the earliest free gap after "now" that fits; morning-preferred tasks try before 12:00.
4. 10-minute break after any block ≥ 50 min.
5. Daily focus cap (default 7h). Over the cap → tomorrow, never into sleep.
6. Replan triggers: new/removed deadline, priority change, Done/Skip/Snooze, journal energy, new email item, accepted suggestion.

## Screen 4 — Life Left & Progress
- Live countdown to 18 Sep 2047 (days + h:m:s), age, % of the runway used.
- 40 years as a 52 × 40 grid of weeks (lived / this week / left).
- Weekly focus score with daily hours.
- Active goals (max 7 per quarter): progress, current milestone, hours this week.
- All 112 goals as tiles (done / active / queued).
- Settings: inboxes, sanity limits, research schedule and platforms.

## Defaults chosen (correct any)
- Sleep 22:45–06:30, focus cap 7h/day, good stuff 1h 30m/day, meals protected, Sunday afternoon off.
- Morning brief 07:00, night review 22:15.
- Daily research runs ~03:00 on the server for about an hour; shows ~3 best finds.
- Nothing from research or low-confidence extraction enters the plan without a tap.
