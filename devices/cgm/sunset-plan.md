# CGM Sunset Plan

## When CGM Ends

When the sensor wear period is complete:

1. Export all remaining CGM data from device/Oura → `exports/`
2. Process any unlogged days into `tracking/glucose/`
3. Consolidate key learnings into `tracking/glucose/insights.md`
4. Archive `tracking/glucose/` directory (keep, don't delete)
5. Remove glucose sections from `tracking/daily/` template (or mark optional)
6. Update `devices/README.md` to mark CGM as completed

## Data to Preserve

- All daily glucose logs (`tracking/glucose/YYYY/MM/`)
- Insights document (`tracking/glucose/insights.md`)
- Raw exports in `devices/cgm/exports/`

## What to Carry Forward

{Key glucose learnings that will inform nutrition choices long-term — see insights.md}

## Timeline

| Date       | Action                           |
|------------|----------------------------------|
|            | Last sensor removed              |
|            | Final data exported              |
|            | Insights finalized               |
|            | Repo updated for post-CGM        |
