# Translation Bundles

A translation bundle is a named snapshot of all project translations at a specific point in time. Bundles let you pin a release version so that exported files are always reproducible, even after live translations continue to evolve.

## How Bundles Work

- Each bundle captures every key–language pair and the translation values at creation time.
- Deleted or renamed keys are preserved inside a bundle — exporting it always produces the original set.
- Only one bundle can be marked **active** at a time. The active bundle is the default target for integrations that request the `active` version.

## Creating a Bundle

1. Select your project on the dashboard

2. Go to the **Bundles** tab

3. Click **Create bundle**

4. Optionally enter a custom name (e.g., `release-2.1.0`). If left blank, names are auto-generated as `v1`, `v2`, etc.

5. Click **Create** — the snapshot is taken immediately

## Activating a Bundle

1. Open the **Bundles** tab

2. Click **Activate** next to the bundle you want to promote

3. The previously active bundle is automatically deactivated

Only one bundle can be active at a time. The active bundle is used when the [CLI](CLI-integration) requests `--bundle active`.

## Comparing Bundles

Use the comparison view to see what changed between two snapshots, or between a snapshot and live translations.

1. Open the **Bundles** tab

2. Click **Compare**

3. Select two bundles to diff, or select one bundle and **live** as the second target

4. The comparison table shows added, removed, and changed translations

5. Click **Export comparison** to download the diff as an XLSX file

## Exporting from a Bundle

1. Open the **Bundles** tab

2. Click **Export** on the bundle row

3. Select language and format

4. Download the file

You can also export via the [CLI](CLI-integration):

```bash
strings export json --bundle v3
strings export strings --bundle active
strings export xml --bundle live
```

---

**See also:**
- [Importing and exporting](Importing-and-exporting) — file format reference
- [CLI integration](CLI-integration) — automating bundle exports in CI/CD
