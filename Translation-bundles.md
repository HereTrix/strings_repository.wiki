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

## Live Bundle

Live bundle serving lets external apps fetch the **active bundle** directly over HTTP, without going through the dashboard or CLI. This is meant for runtime consumption — e.g., an app that pulls its own translations on startup — rather than build-time exports.

### Enabling Live Bundle Serving

1. Open the **Bundles** tab and go to **Live bundle settings**

2. Click **Enable** — a unique access token is generated for the project

3. Copy the token; owners, admins, and editors can view it, translators cannot

4. Click **Regenerate** at any time to invalidate the old token and issue a new one

5. Click **Disable** to turn off serving; the token is cleared

Only one live bundle token exists per project at a time.

### Fetching the Active Bundle

Requests are authenticated with an `Access-Token` header carrying the project's live bundle token.

**Check the current version** (useful for polling without re-downloading content):

```bash
curl -H "Access-Token: <token>" \
  "https://<host>/api/live-bundle/version"
```

Returns the active bundle's `version_name` and `created_at`. If no bundle is active, an empty object is returned.

**Download bundle content:**

```bash
curl -H "Access-Token: <token>" \
  "https://<host>/api/live-bundle/content?type=json&codes=EN,FR&tags=mobile&scope=3"
```

Query parameters:

| Parameter      | Description                                                                 |
|----------------|-------------------------------------------------------------------------------|
| `type`         | Export file format (`json`, `strings`, `xml`, etc.) — defaults to `json`      |
| `codes`        | Comma-separated language codes to include — defaults to all project languages |
| `tags`         | Comma-separated tags — only keys matching **all** listed tags are included    |
| `scope`        | A [scope](Scopes) ID to filter keys by                                        |
| `version_name` | If it matches the currently active bundle's version, the response is `204 No Content` — use this to skip re-downloading unchanged content |

The response includes an `X-Bundle-Version` header with the active bundle's version name, percent-encoded.

If no bundle is currently active, the content endpoint returns `404 Not Found`.

### Notes

- Live bundle content is cached per project/bundle/query combination; the cache is rebuilt automatically whenever a new bundle becomes active.
- Activating a different bundle (see [Activating a Bundle](#activating-a-bundle)) immediately changes what live bundle requests return.

---

**See also:**
- [Importing and exporting](Importing-and-exporting) — file format reference
- [CLI integration](CLI-integration) — automating bundle exports in CI/CD
- [Scopes](Scopes) — filtering translations by scope
