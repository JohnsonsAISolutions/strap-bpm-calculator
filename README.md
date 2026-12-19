# Field calculators

Home screen with four calculators: SandX barrels per minute, gas rate (MCF/hr, MCF/D), gas buster barrels per minute and surface total (barrels per tank, per well and overall for any number of wells; log and text it).

## SandX strap chart calculator

Calculator for a SandX Cyclone front-compartment strap chart (inches 1 to 87): enter starting inch, ending inch and elapsed time to get barrels gained and barrels per minute. Includes a timer, a strap log with folders, and color/size settings.

**Install:** open the site link, then
- iPhone (Safari): Share → Add to Home Screen
- Android (Chrome): menu → Install app / Add to Home screen

After the first visit it works fully offline. Android app: `FieldCalc.apk` (all four calculators; installs alongside the older single-calculator app). The older `SandX-BPM.apk` is kept for reference.

Backups: Settings tab → Backup & restore saves all logs, folders and settings to a file, and can restore a backup or a log copied with Copy log.

**Galaxy Watch / Wear OS:** `Field-Calc-Watch.apk` is a separate watch app with a home screen and all four calculators (SandX, gas rate, gas buster, surface total). Install it with a phone app such as Wear Installer 2 or Bugjaeger over the watch's Wireless debugging.

## Drill-Out Tally Book (Android)

`drillout/DrillOutTally.apk`: plug-by-plug drill-out log (plug #, depth, return/pump rate in bbl/min, WHP, comments and note-only entries), a linked Excel logbook and a text report to send. The app's Settings > Check for updates reads `drillout/version.json`. To release an update: bump `APP_VERSION`/`APP_CODE` in the app and versionName/versionCode in its manifest, sign it with the same key, copy the APK here and update `drillout/version.json`.
