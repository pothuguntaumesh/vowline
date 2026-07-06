# Vowline Feature Map

## Product Definition

Vowline is a local-first timeline-based consistency tracker.

The user creates a timeline, defines tracks, and records whether they lived according to that system each day. The app turns that behavior into a beautiful heatmap and useful execution metrics.

It is not a medical app, calorie tracker, task manager, or generic reminders app.

## Core Concepts

### Timeline

A timeline is a bounded period of intention.

Examples:

- 7-day reset.
- 30-day discipline sprint.
- 45-day interview prep.
- 90-day side project.
- 120-day personal reset.
- 365-day identity year.
- Custom start and end dates.

Each timeline has:

- Name.
- Purpose.
- Start date.
- End date.
- Accent color.
- Icon or symbol.
- Active, paused, complete, or archived state.

### Track

A track is something measured inside a timeline.

Track types:

- Binary habit: done or not done.
- Avoid habit: success means not doing something.
- Count goal: target number per day or week.
- Time goal: target minutes.
- Scheduled block: planned timebox.
- Milestone: specific outcome due by a date.
- Note-only track: reflective log without score.

Each track has:

- Name.
- Type.
- Frequency.
- Color.
- Icon.
- Scoring rule.
- Optional description.
- Optional target.

### Day Entry

A day entry records what happened on a specific date.

Each entry can include:

- Track states.
- Partial completion.
- Notes.
- Exception markers.
- Manual score adjustment.
- Timestamp of last edit.

## V1 Scope Only

V1 is the only required scope for now.

Do not build V2 features until V1 is polished, usable, and visually strong. Vowline should start small, beautiful, and coherent.

V1 must include the following features and nothing beyond them unless explicitly requested.

## V1 Features

### 1. Today

The app opens to today's execution surface.

Must include:

- Active timeline summary.
- Day number, such as Day 18 of 120.
- Timeline completion percentage.
- Today's tracks.
- One-tap completion.
- Partial state.
- Daily score.
- Mini heatmap preview.
- Quick note.
- Recover-today message if yesterday was weak.

### 2. Timeline Heatmap

The primary visual.

Must include:

- Rows as tracks.
- Columns as days.
- Color intensity by completion.
- Weekly grouping.
- Today marker.
- Tap cell to inspect/edit.
- Track labels.
- Timeline progress indicator.
- Perfect day indicator.
- Partial day indicator.
- Archived timeline display.

### 3. Timeline Creation

Create a custom timeline.

Must include:

- Name.
- Start date.
- End date or duration preset.
- Purpose.
- Accent color.
- Starter template option.

Presets:

- 7 days.
- 14 days.
- 30 days.
- 60 days.
- 90 days.
- 120 days.
- 365 days.
- Custom.

### 4. Track Creation

Create and edit tracks.

Must include:

- Track name.
- Track type.
- Frequency.
- Target value when needed.
- Color.
- Icon.
- Active/inactive toggle.
- Archive track.

### 5. Stats

Execution metrics, not health metrics.

Must include:

- Overall completion percentage.
- Current streak.
- Longest streak.
- Perfect days.
- Recovery days.
- Best track.
- Weakest track.
- Best weekday.
- Weakest weekday.
- Missed twice warnings.
- Completion by week.

### 6. Weekly Review

A structured reflection.

Must include:

- Week score.
- Best track.
- Weakest track.
- What broke?
- What worked?
- One adjustment for next week.
- Optional note.

### 7. Templates

Starter templates to create timelines quickly.

Initial templates:

- 120-Day Reset.
- 30-Day Discipline Sprint.
- Interview Prep.
- Side Project Build.
- Reading Challenge.
- No Sugar.
- Deep Work Sprint.
- Gym Consistency.
- Language Learning.
- Job Search.

Templates should be editable after creation.

### 8. Local Data

Data must be local-first.

Must include:

- No account.
- No cloud requirement.
- Data saved in browser storage.
- Works offline.
- Export JSON backup.
- Import JSON backup.
- Reset demo data.

## Not In V1

The following ideas are useful later, but they are explicitly out of scope for V1. Do not implement them unless the user asks for them after V1 is complete.

### Timeboxing

- Add scheduled blocks to a timeline.
- Daily timebox view.
- Focus timer.
- Mark block done, partial, skipped.
- Track consistency of time blocks.

### Multi-Timeline Dashboard

- Run multiple timelines at once.
- See all active timelines.
- Warning when too many active tracks exist.
- Combined daily score.

### Better Review

- Monthly review.
- Timeline completion ceremony.
- Before/after reflection.
- Archive artifact screen.
- Shareable screenshot without private notes.

### Advanced Track Rules

- Minimum days per week.
- Rest days.
- Flexible weekly targets.
- Exception tokens.
- Negative habits.
- Weighted tracks.

### Personalization

- Custom themes.
- Custom icons.
- Custom heatmap shapes.
- Timeline cover styles.
- Compact and cinematic views.

### Privacy And Backup

- Optional local passcode.
- Encrypted export.
- iCloud file export/import through user action.
- CSV export.

## Explicit Non-Features

Vowline should not include these in the early product:

- Login.
- Social feed.
- Leaderboards.
- Cloud sync.
- Payments.
- Ads.
- Medical metrics.
- Calorie tracking.
- AI coach.
- Overly complex project management.

## Product Promise

For any period of life, Vowline shows whether the user lived according to the system they chose.

The app should make consistency visible, personal, and hard to ignore.
