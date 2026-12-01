# 112 — Feature List

Living document. Everything the app should do, collected from conversations.
Status: **UX framing** — prototype in docs/ux-prototype.html.

## Mission

- 112 long-term life goals (e.g. solve a Millennium Prize problem, work at Google,
  finish an Ironman, write a bestseller).
- Deadline: **18 Sept 2047** (40th birthday).
- The app's only job: keep the user focused on those goals — break them down,
  prioritise, schedule, remind, and surface opportunities.

## Platform decisions

| Area | Decision |
|---|---|
| Client | Web app first (installable PWA, works on Android). Native Android companion later for app blocking. |
| Backend | Self-hosted server, Docker Compose. |
| AI | Antigravity CLI, run headless on the server, called by a job runner whenever new data arrives. Wrapped in an adapter so it can be mocked/swapped. |
| Users | Single user (owner only). |

## Features

### F1. Unified inbox → tasks (~20 email accounts)
- Connect ~20 email accounts into one place.
- Example: IIT Madras student email carries assessments and quizzes.
- Extract from emails: deadlines, assessments/quizzes, meetings, important notifications.
- Pull the day's meetings/scheduled items across all accounts.
- Turn extracted items into tasks/events and line them up in the schedule.

### F2. Upload important dates
- Manually add/upload important dates (exams, events, deadlines, personal dates).
- Planner uses them as constraints when building the schedule.

### F3. Daily opportunity research (≥ 1 hour/day)
- Every day the AI spends at least 1 hour researching platforms for opportunities
  tied to the user's goals: job openings, competitions, hackathons, fellowships,
  writing contests, etc.
- Each suggestion is linked to the goal it serves.
- User clicks **OK** → it's added to the schedule properly (deadline + prep tasks).

### F4. Dynamic scheduling (most important)
- The schedule is never static.
- Adding a priority → the whole list re-plans immediately.
- Removing a priority → the list re-plans immediately.
- Objective: best use of time **while keeping the user sane** (sleep, breaks, rest are protected).

### F5. Goal breakdown & prioritisation (from earlier discussion)
- Goal → yearly/quarterly milestones → weekly targets → daily blocks.
- ~7 goals active per quarter; others queued in phase windows.

### F6. Reminders & focus (from earlier discussion)
- Block start/end reminders, mid-block check-ins, 07:00 morning brief, 22:00 night review.
- Done / Skip / Snooze actions; firm-coach handling of skipped blocks.
- 2047 countdown dashboard, per-goal progress, streaks, weekly focus score.

### F7. Distraction blocking (phase 2)
- Native Android companion that blocks chosen apps during focus blocks.

### F8. Journal
- Daily journal entries (night review): energy, mood, wins, distractions, free text.
- Journal content feeds the planner (e.g. low energy → lighter tomorrow).

### F9. Any-format uploads
- Uploads of any type, mostly **images and Word (.docx)**; also PDF, .ics, CSV.
- AI extracts dates and items and proposes them as deadlines.

### F10. Daily protected "good stuff" time
- A daily block for enjoyable, non-productive things that the planner never schedules over.

## App structure — four screens
1. **Journal & Notes**
2. **Deadlines**
3. **Time Blocks** (home)
4. **Life Left & Progress**

See `docs/UX.md` and `docs/ux-prototype.html`.

_More features to come._
