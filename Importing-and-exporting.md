# Importing and Exporting

StringsRepository supports importing and exporting translations in a wide range of file formats. Use import to bulk-load translations from existing projects; use export to generate files consumed by your app's build system.

## Supported Formats

| Format | Extension | Platform / Use case |
|--------|-----------|---------------------|
| Apple Strings | `.strings` | iOS / macOS native |
| Xcode Strings Catalog | `.xcstrings` | iOS 16+ / macOS (Xcode 15+) |
| Android Resources | `.xml` | Android |
| Excel (multi-sheet) | `.xlsx` | One sheet per language — translator-friendly |
| Excel (single-sheet) | `.xlsx` | All languages on one sheet |
| JSON (i18next) | `.json` | Web / Node.js apps |
| JSON (dictionary) | `.json` | Alternative JSON key/value format |
| ASP.NET Resource | `.resx` | .NET / ASP.NET |
| Java Properties | `.properties` | Java / Spring |
| Gettext PO | `.po` | GNU tools / Linux |
| Gettext MO | `.mo` | Compiled Gettext (binary) |

## Importing Translations

1. Select your project on the dashboard

2. Open the **Import** section from the project toolbar

3. Select the file format matching your file

4. Choose the target language the file contains

5. Upload the file and confirm

Existing keys that match will have their translations updated. New keys found in the file will be created automatically.

## Exporting Translations

1. Select your project on the dashboard

2. Open the **Export** section from the project toolbar

3. Select the target language to export

4. Select the output format

5. Click **Export** — the file downloads immediately

### Exporting a Specific Bundle Version

To export from a pinned release snapshot instead of live data:

1. Go to **Bundles** and note the bundle name (e.g., `v3` or `release-2.1.0`)

2. Use the bundle's own **Export** action, or pass the version via the [CLI](CLI-integration):

```bash
strings export json --bundle release-2.1.0
```

Available bundle versions: `live` (latest), `active` (currently active bundle), or any named bundle version.

---

**See also:**
- [Translation bundles](Translation-bundles) — creating and managing version snapshots
- [CLI integration](CLI-integration) — automating export in CI/CD pipelines
