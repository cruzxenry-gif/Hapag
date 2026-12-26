# Hapag Progress and optional weight history

This build uses the existing Kotlin, Compose, Material 3 and SQLite stack. Chart code uses Compose layout and Canvas. No analytics service, chart library or runtime dependency was added.

## What the numbers mean

A day with at least one meal counts as logged. Blank dates stay blank in charts. The weekly and monthly averages use meal days. Spending totals and weekly price comparisons use centavos. Dates stay on the local calendar where they were recorded. The first weekday defaults to Monday in Monday-start locales and Sunday elsewhere.

| Insight | Data and calculation |
| --- | --- |
| Protein | At least four meal days with positive protein targets. Compare grams with each date’s goal. If none meet it, show the average grams and average goal. |
| Energy | At least four meal days with positive calorie goals. Count daily values from 90% through 110% of the applicable goal, including both boundaries. |
| Largest meal | At least five meal days, positive energy and meal-slot data. Divide the largest slot total by total energy across logged days. |
| Most logged food | History reaching back at least one calendar month and a meal in the selected week. Count food entries by displayed name from month start through the selected week’s last elapsed day. |
| Spending | At least one day with a positive cost. Average across those days. Where saved food prices exist, compare protein grams per peso using each priced portion. |
| Water | At least one day with water. Average across days with positive amounts. Show a current positive goal when available, except in Just track. |
| Logging days | At least one meal day. Count distinct dates in the selected week when day counts are enabled. |
| Weekly change | At least four meal days in each adjacent week. Compare the two rounded averages. |

At most three active cards appear, with a priority boost when an observation first reaches its evidence threshold. See all includes other eligible observations and those paused for 28 local dates. Restore removes the pause. Just track excludes nutrient and calorie goal comparisons. Under-18 and pregnant or breastfeeding profiles get no insights, summary notifications, weight targets, deltas, trend text, or goal-update prompts. Their optional weight log is a plain history.

Weekly summaries default to off. The local inexact alarm defaults to Sunday at 7 PM. A Monday-start week includes Sunday. A Sunday-start week ends on Saturday and the next day’s notification reports that completed week. At least three meal days are needed. Android can delay delivery.

Weight values are stored in kg. Validate 25 through 300 kg. A change of at least 3 kg from an entry within three days asks for confirmation. One date holds one entry. Each new measurement contributes 25% to the smoothed value with 75% carried from the previous average. Three entries enable the trend line. The 14-day change compares the first and last smoothed values in the last 14 calendar days with at least four measurements. The goal review prompt uses an absolute change of at least 2 kg from the last calculation. Saving a weight leaves calorie targets unchanged.

## Data and recovery

The migration adds columns to the existing profile and weight tables. For previous weights without a known creation time, zero represents unknown. The daily summary cache is indexed by local date and can be rebuilt from the diary and dated targets. Backup schema 2 reads schema 1 with tracking and weekly summaries off. The original ZIP import path remains available. Merge keeps local profile settings and same-day entries. Replace and rollback rebuild summaries. CSV retains the nine original columns and appends record type, weight in kg, note, creation time, target and preferences.

## Tests and device checks

Run the Gradle unit tests and both Python suites in tools. The offline test build can use -PhapagTestJson=/path/to/json-20240303.jar for the JVM JSON implementation. Android supplies JSON at runtime.

Open ProgressPreviews.kt in Android Studio. Render all five previews in light and dark at 320, 360 and 412 dp and at 1.0, 1.3 and 2.0 font scale. Confirm the smallest calendar shows every weekday and the longest range fits. Repeat with TalkBack and reduced motion.

- Install a signed upgrade on a phone with old goals, water, weights and meals. Verify counts and amounts before enabling tracking. Import a previous backup and inspect Merge, Replace and interrupted restore.
- Add, edit, move, delete and undo meals. Change a goal and compare earlier days. Test a blank week, a leap month, midnight, time zone changes and both week starts.
- Test empty weight history, unit changes, same-day replacement, date moves, notes, undo, trend gaps and chart selection. Verify input controls with the keyboard open.
- Disable counts, insights and weight independently. Check Today, Progress, Me and notifications. Repeat with a restricted profile and with Just track.
- Enable summaries, deny permission, then grant and check delivery with two and three logged days. Tap a notification with Hapag closed and with Month open. Reboot and change time zones.
- Measure tap-to-frame with an Android trace on a mid-range device using a populated cache. Target less than 300 ms. Check scrolling and diagonal drags through the chart.
