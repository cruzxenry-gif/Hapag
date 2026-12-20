# Run 5 onboarding and goals

Hapag 0.9.20-rc1 uses the existing Compose and Material 3 stack. The local goals database stores the current profile, date-effective nutrition targets and weight check-ins. Existing installations open Today with their inherited targets and budget. Earlier dates with no recorded goal history use the last inherited goal. Goals saved in Run 5 apply from the current local date.

Just track keeps calorie and macro totals visible without targets. Users aged 13–17 and users who select pregnancy or breastfeeding can choose Maintain or Just track. For these groups the app withholds automatic calorie estimates. Maintain can display a target they received from a healthcare provider. The app uses the date of the last age entry to avoid enabling adult estimates early when the calendar year changes.

## Calculation references

- The adult resting-energy equation comes from the Mifflin–St Jeor study. [PubMed](https://pubmed.ncbi.nlm.nih.gov/2305711/)
- NIDDK's Body Weight Planner describes the exclusions for minors, pregnancy and breastfeeding. [NIDDK](https://www.niddk.nih.gov/bwp)
- CDC describes gradual weight loss. Hapag's calorie adjustments, activity factors, floors, deficit cap and unspecified-sex offset are product assumptions. [CDC](https://www.cdc.gov/healthy-weight-growth/losing-weight/index.html)
- The adult DRI macro ranges and ISSN's guidance for exercising adults provide context for the macro presets. [DRI summary table](https://www.ncbi.nlm.nih.gov/books/NBK56068/table/summarytables.t5/) and [ISSN position stand](https://pubmed.ncbi.nlm.nih.gov/28642676/)

## Device checks

- Open Welcome on a fresh install in airplane mode. Check Skip from steps 1–3 and verify the default targets and incomplete profile. Skip step 4 and check that the goal is saved without a budget or reminders.
- Enter the example profile at 320dp. Use the keypad and Back, switch units, end the process during About you, then return to the saved step and values.
- Confirm the example, choose manual edits and recalculation, log a new weight, and check that a change of at least 2 kg offers goal review. Check that Today and Progress still use the old goal on earlier dates.
- Check a 12-year-old entry, a 17-year-old entry, and the pregnancy or breastfeeding selection. Confirm that no adult calorie suggestion appears.
- Restore an older backup from Welcome. Upgrade a populated 0.9.19-rc2 install in place and verify the meals, targets, weights and budget. Export then restore a Run 5 backup and verify its profile and goal history. Open an invalid backup and verify the diary remains unchanged.
- Enable a reminder for the first time and deny Android's permission request. Check the reminder remains off. Replay the tour from Me.
- Verify 320dp and larger widths, both themes, normal and large system fonts, keyboard insets, TalkBack and reduced motion. Measure the onboarding completion time on a physical device.

## Verify before release

Verify Google Play's current age-rating, target audience, Families and health-app requirements and how the under-13 entry screen affects the submission. Review the app's estimates and profile wording separately from the store declarations. The cloud proxy returned HTTP 403 when accessing the public guidance links during planning.
