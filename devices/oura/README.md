# Oura Ring

## Device Info

| Field       | Details           |
|-------------|-------------------|
| Model       |                   |
| Finger      |                   |
| Since       |                   |

## Data Collected

- Sleep stages & scores
- HRV (average overnight)
- Resting heart rate
- Readiness score
- Activity / steps / calories burned
- Temperature deviation
- Blood glucose (via CGM integration — temporary)

## Export Method

{How you pull data — Oura API, manual CSV export, etc.}

## Import Workflow

1. Export from Oura → `exports/` folder
2. Run import script (TBD) to parse into tracking files
3. Log in `import-log.md`

## Field Mappings

| Oura Field                   | Maps To                               |
|------------------------------|---------------------------------------|
| `sleep.score`                | tracking/sleep → Sleep Score          |
| `sleep.deep`                 | tracking/sleep → Deep Sleep           |
| `sleep.rem`                  | tracking/sleep → REM Sleep            |
| `sleep.light`                | tracking/sleep → Light Sleep          |
| `sleep.awake`                | tracking/sleep → Awake Time           |
| `sleep.latency`              | tracking/sleep → Latency              |
| `sleep.bedtime_start`        | tracking/sleep → Bedtime              |
| `sleep.bedtime_end`          | tracking/sleep → Woke Up             |
| `readiness.score`            | tracking/daily → Readiness Score      |
| `hrv.average`                | tracking/sleep → HRV (avg)            |
| `body_temperature.deviation` | tracking/sleep → Temp Dev             |
| `activity.steps`             | tracking/daily → Steps                |
| `activity.cal_active`        | tracking/daily → Active Calories      |
| `activity.cal_total`         | tracking/daily → Total Calories       |
| `activity.score`             | tracking/daily → Activity Score       |
