# MoneyMap
Offline-first Android expense tracker. Manual income and expense entries, category summaries, salary/EMI/savings settings, transaction history, CSV export and JSON backup. Data stays in app-local storage; no login, server, bank connection or internet permission.

## Build APK
Open **Actions** → **Build MoneyMap APK** → **Run workflow** on `feature/offline-android-app`. Download the `MoneyMap-debug-apk` artifact, extract it, then install `app-debug.apk` on Android. Export a JSON backup regularly: uninstalling or clearing app storage deletes local records.
