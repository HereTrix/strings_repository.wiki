# Translation Status

Every translation in StringsRepository has a status that tracks where it is in the review workflow. Use statuses to separate untested machine-translated strings from human-verified ones, and to control what gets exported to production builds.

## Status Workflow

```
new  →  in_review  →  approved
 ↓
deprecated
```

| Status | Meaning |
|--------|---------|
| **new** | Just created or machine-translated; not yet reviewed |
| **in_review** | Under review by an editor or translator |
| **approved** | Verified and ready for production |
| **deprecated** | No longer in use; excluded from most exports |

## Changing a Translation Status

1. Open the translation for a key

2. Click the status badge next to the translation value

3. Select the new status from the dropdown

4. The change is recorded in [History](History)

## Filtering by Status

In the translation list you can filter to show only translations with a specific status. This is useful for:

- Finding all `new` strings that need review after a machine translation run
- Listing `in_review` strings assigned to your team
- Auditing `deprecated` strings before cleanup

See [Translations filtering](Translations-filtering) for details on the filter controls.

## Role Requirements

| Action | Minimum role |
|--------|-------------|
| Set status to `in_review` | Translator |
| Set status to `approved` | Editor |
| Set status to `deprecated` | Editor |

## Using Status in CI/CD

When exporting translations via the [CLI](CLI-integration), you can target only approved strings:

```bash
strings export json --status approved
```

This ensures that unreviewed or machine-translated strings never reach production builds.

---

**See also:**
- [Machine translation](Machine-translation) — auto-translated strings start with `new` status
- [Translations filtering](Translations-filtering) — filtering the key list by status
- [Roles and permissions](Roles-and-permissions) — who can approve translations
