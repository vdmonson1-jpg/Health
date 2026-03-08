# Tracking

Active daily and weekly data, organized by domain.

## Structure

| Folder        | Contents                                         | Cadence     |
|---------------|--------------------------------------------------|-------------|
| `daily/`      | All-in-one daily snapshot (sleep, mood, nutrition summary, activity) | Daily |
| `nutrition/`  | Detailed meal logs referencing recipe library    | Daily       |
| `exercise/`   | Workout session logs & personal records          | Per session |
| `sleep/`      | Oura sleep data imports                          | Daily       |
| `cycle/`      | Cycle logs by cycle number                       | Per cycle   |
| `mood/`       | Mood check-ins and journal                       | Daily       |
| `glucose/`    | CGM data (temporary while wearing sensor)        | Daily       |

## Conventions

- File names follow `{YYYY-MM-DD}.md` for daily logs
- Weekly summaries use `{YYYY}-W{nn}.md`
- Dates use ISO 8601 format (YYYY-MM-DD)
- Nutrition logs link back to recipes in `library/recipes/`
- Exercise logs link back to references in `library/exercises/`

## Workflow

1. Start of day: fill in the prior night's sleep from Oura
2. Throughout day: log meals in `nutrition/` as they happen
3. After workout: log session in `exercise/`
4. Evening: complete mood check-in and daily snapshot
5. End of week: create weekly summaries and journal entry
