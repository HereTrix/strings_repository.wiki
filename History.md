# History

StringsRepository keeps a full audit trail of every change made to translations and localization keys. The history view lets you see who changed what, when, and what the previous value was.

## What Is Tracked

Each history record captures:

| Field | Description |
|-------|-------------|
| Timestamp | When the change occurred |
| Editor | Which user made the change |
| Action | Created, updated, or deleted |
| Key | The affected localization key |
| Language | The language of the translation (if applicable) |
| Old value | The value before the change |
| New value | The value after the change |

## Viewing History

1. Select your project on the dashboard

2. Go to the **History** tab

3. All changes are listed in reverse chronological order

## Filtering by Date

1. In the **History** tab, use the date range picker at the top of the list

2. Set a start date, end date, or both

3. The list updates to show only changes within that range

## Exporting History

1. In the **History** tab, apply any date filters you need

2. Click **Export**

3. The history is downloaded as an XLSX file with one row per change record

The exported file includes all columns: timestamp, editor, action, key, language, old value, and new value.

---

**See also:**
- [Translation status](Translation-status) — reviewing and approving changes
- [Roles and permissions](Roles-and-permissions) — which roles can view history
