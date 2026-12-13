# DayBloom

DayBloom is a rule-based daily planning app built with Flutter and SQLite.

## Important connected behavior

- Creating or editing a task with a scheduled date and start time automatically creates or updates its linked Calendar time block.
- Changing the task schedule updates the linked block. Removing its scheduled date/time removes the linked block. Deleting the task removes its linked block.
- Tasks can repeat daily or on selected weekdays. A weekly task can select one or multiple weekdays.
- Calendar is the only schedule view. It supports editing a single repeated date without changing the rest of the series.
- Completing a linked task updates its corresponding scheduled block status.
- Progress shows the weekly garden, energy history, completed tasks, and focus activity without punctuality or attendance tracking.
- Appearance includes multiple color palettes and dark mode.

## GitHub APK build

The workflow is at `.github/workflows/build-apk.yml`. Push to `main` or `master`, or run it manually from GitHub Actions. It installs Flutter, resolves dependencies, analyzes the Dart project, runs tests, builds a release APK, and uploads `DayBloom-APK` as an artifact.

## Local development

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

## Version 1.3.0

- Quick-add button on every main screen for a task or time block.
- Undo snackbars for deleting, completing, editing a series or a single day, Rescue My Day, low-energy changes, and the wake-up adjustment.
- Recently deleted screen in Profile; items are kept for 30 days.
- Home: tap the bloom card to open Progress; a What next card shows the current or next block or task.
- Calendar: Today button and swipe between days or months.
- Profile: edit name, choose a profile photo, delete account.

## Version 1.4.0

- Calendar day view is now a timeline (hour grid) with a Timeline / List switch; tap an empty spot to add a block there, tap a block to edit, tap the circle to mark it done, and see a live "now" line.
- "Find me a time" button on tasks puts a task in the first free slot within the next 7 days (with Undo).
- New time blocks start at the next free time; quick duration buttons (15 min, 30 min, 45 min, 1 hr, 2 hr).
- Home shows your top 3 tasks with a "See all" link.


## Version 1.4.1 (testing revision)

- Fixed the Calendar's duplicate `_grid()` method names by separating the hourly timeline and date selector builders.
- Updated the wake-up adjustment so users can review eligible blocks and choose exactly which ones to shift. Fixed, completed, in-progress, and out-of-range blocks are excluded.
- Shortened the Rescue My Day introduction and moved the longer explanation into an expandable “Read more” section.
- Google Drive backup is intentionally not included in this testing build.

This is a source revision for GitHub Actions testing. Run the workflow and verify the generated APK on a physical Android device before relying on it.
