# VYRO Training Analytics: Volume, Frequency & Progression

## Goal
Extend the existing workout tracker with evidence-aware training analytics. Keep the existing React/Vite + Express + PostgreSQL/Drizzle architecture and existing workout/session/set records. Do not replace the app or introduce mock data.

## Current implementation found in the supplied project archive
- Workout plans, sessions, exercises and sets are already modeled in `lib/db/src/schema/workouts.ts`.
- Completed sets store `weightKg`, `repetitions`, `completed`, optional `rpe`, and timestamps.
- `artifacts/api-server/src/routes/workouts.ts` already calculates session/exercise load-volume as the sum of completed-set weight × repetitions.
- The existing exercise-progress endpoint returns per-session volume, best load/reps, a load PR, and a conservative load-increase suggestion.
- The current catalog assigns one primary `muscleGroup` to each exercise. It does not yet encode secondary muscle contributions.
- There is no reliable per-muscle weekly frequency/volume summary in the inspected implementation.

## Metric definitions
1. **Exercise volume load**: sum of (external load in kg × repetitions) across completed sets for one exercise/session. Do not compare or add tonnage across unlike exercises or machine types as if it were a universal measure of stimulus.
2. **Weekly set volume**: count completed working sets for a muscle group in a rolling 7-day window. Initially attribute sets only to the exercise's existing primary muscle group. Clearly label this limitation; do not silently count a compound set as a full set for every involved muscle.
3. **Frequency**: number of distinct training dates in the rolling 7-day window on which the muscle group received at least one completed working set. Multiple exercises on the same day count as one exposure day.
4. **Performance trend**: show load, repetitions, and exercise-specific volume over time, alongside completed sets and session dates.
5. Keep body mass tracking separate from external exercise load. For bodyweight exercises where external load is null, track completed sets/reps and do not fabricate kg-volume.

## User-facing dashboard
For each selected exercise:
- Date/session chart for load, reps, and exercise-specific volume.
- Completed sets and personal records.
- Progressive-overload status and a short explanation of the data used.
For each muscle group:
- Weekly completed working sets.
- Weekly frequency (distinct exposure days).
- A dated weekly trend, with a clear rolling-7-day definition.
- Optional filters for 7, 28, and 84 days; never mix periods without labeling them.
Show empty states when there is not enough history.

## Recommendation rules (conservative and transparent)
- Do not prescribe one universal weekly set or frequency target for everyone.
- Establish the user's own recent baseline first; recommendations require enough valid completed sessions.
- Keep load progression separate from volume and frequency suggestions.
- Preserve the existing double-progression concept: consider a small load increase only after all prescribed sets reach the top of the selected rep range across repeated completed exposures, and present it as an optional suggestion, never an automatic change.
- Suggest a volume increase only when the user's own log shows a sustained plateau across multiple comparable exposures, completed work is consistent, and no recovery/pain warning has been recorded. Prefer a small change (for example, one additional working set for the target muscle in the week), then reassess; do not stack increases automatically.
- Do not tell a user to reduce volume or increase frequency solely from one weak workout. If performance declines repeatedly, explain the trend and ask for recovery context rather than diagnosing the cause.
- Frequency is a way to distribute weekly work, not a goal that must be increased independently. If weekly set volume is already appropriate and performance/recovery are stable, do not recommend more days.
- Every recommendation must state the evidence window, observed change, and why the suggestion was made. If data are insufficient, say so.

## Data and implementation notes
- Use the authenticated user's completed sessions only.
- Use the exercise's primary muscle group for v1; add explicit primary/secondary muscle contribution metadata only in a separately reviewed migration.
- Calculate weekly summaries from completed sets joined to completed sessions and exercise metadata; use session start dates and a consistent timezone policy.
- Exclude cancelled/in-progress sessions and incomplete sets.
- Validate positive repetitions and non-negative loads; handle null load for bodyweight/cardio.
- Avoid duplicate counting when multiple exercises target the same muscle on the same date.
- Add tests for: two exercises on one day count as one frequency day; same muscle across multiple days counts distinct days; incomplete/cancelled sets excluded; bodyweight load remains null; date-window boundaries; zero/insufficient history; and user isolation.
- Do not add a migration until schema changes are proven necessary. The existing tables may support the first iteration without schema changes.

## Suggested delivery order
1. Verify the GitHub repository contains the full source tree and matches the supplied archive.
2. Add server-side weekly muscle-group summary API and tests.
3. Extend exercise progress response/UI with time-series data and clearly defined volume metrics.
4. Add weekly volume/frequency dashboard and trend charts.
5. Add transparent, conservative recommendation logic.
6. Run typecheck, tests, and build; report exact results and remaining blockers.

## Acceptance criteria
- All metrics are derived from real persisted workout records.
- Frequency counts distinct exposure dates, not exercise count or number of sets.
- Weekly set volume and exercise tonnage are separate metrics with explicit labels/units.
- No fabricated chart points, fake users, or automatic weight changes.
- Each user can access only their own training analytics.
