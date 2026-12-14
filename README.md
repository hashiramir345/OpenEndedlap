# Expense Tracker (Android – Java + XML)

Track daily expenses, see category stats, get a notification when the monthly budget
is crossed, and convert totals to other currencies using a live REST API.

## Requirement checklist
| Requirement | Where |
|---|---|
| 3+ screens | MainActivity, AddEditActivity, StatsActivity, SettingsActivity |
| Navigation | Intents (`startActivity`) |
| Data storage | SQLite (`DbHelper.java`) + SharedPreferences (`Prefs.java`) |
| List | RecyclerView (`ExpenseAdapter.java`, `item_expense.xml`) |
| Forms / dialogs | Validated form, Spinner, DatePickerDialog, delete confirm dialog |
| Advanced feature | REST API (HttpURLConnection) + Notifications |
| Bonus | Dark mode, Material You (DynamicColors), REST API |

## Layout files (XML) -> res/layout
activity_main, item_expense, activity_add_edit, activity_stats, item_stat, activity_settings

## Run
1. Open folder in Android Studio (JDK 17). Make sure **Offline work** is OFF in Gradle settings.
2. Sync, then Run. APK: Build > Build APK(s) -> app/build/outputs/apk/debug/

## Viva answers
1. Why this problem? Everyone has daily expenses; manual tracking is error-prone.
2. Architecture? Activities + XML views, SQLiteOpenHelper for data, adapter pattern for RecyclerView.
3. Database? One `expenses` table (id, title, amount, category, date, note) with insert/update/delete/query methods.
4. Challenges? Background network thread, notification permission on Android 13+, date handling.
5. Future? Firebase login + cloud sync, charts, CSV export, receipt photo via camera.
