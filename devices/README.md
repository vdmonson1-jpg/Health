# Devices

Raw data exports and import logs for all connected devices.

## Device Inventory

| Device         | Data Collected                          | Export Method       | Schedule      |
|----------------|-----------------------------------------|---------------------|---------------|
| Oura Ring      | Sleep, HRV, RHR, readiness, activity, temp | API / manual CSV | Weekly        |
| CGM (via Oura) | Blood glucose                           | Via Oura export     | With Oura     |
| MyFitnessPal   | Recipes & meal history                  | Manual CSV export   | One-time migration |

## Export Schedules

{How often you pull data from each device and process it into tracking files.}

## Folder Structure

| Folder         | Contents                                |
|----------------|-----------------------------------------|
| `oura/`        | Oura Ring exports, README, import log   |
| `myfitnesspal/`| MFP exports, README, migration log      |
| `cgm/`         | CGM exports, README, sunset plan        |
