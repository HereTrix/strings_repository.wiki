# Translations Filtering

The translation list supports several independent filters that can be combined to narrow down the keys you want to work on.

## Tag Filter

Tags are labels attached to localization keys (e.g., `ios`, `onboarding`, `settings`). Use the tag filter to show only keys that belong to a specific tag.

- Type in the tag filter field to search by tag name, or
- Click a tag badge on any key in the list to apply it as a filter immediately

<img width="1124" alt="Screenshot 2024-06-07 at 16 42 19" src="https://github.com/HereTrix/strings_repository/assets/3414490/9a4e7c2f-20df-4c19-a13b-deaa0a0fc126">

## Status Filter

Use the status filter to show only keys whose translations have a specific status (`new`, `in_review`, `approved`, or `deprecated`). This is useful for:

- Finding all `new` strings that need review after a machine translation run
- Listing `in_review` strings assigned to your team
- Auditing `deprecated` strings before cleanup

See [Translation status](Translation-status) for the full status workflow.

## Untranslated Filter

To show only keys that have no translation value in at least one language, click the **Untranslated** toggle.
<img width="1122" alt="Screenshot 2024-06-07 at 16 44 20" src="https://github.com/HereTrix/strings_repository/assets/3414490/75acc848-ed3b-4e69-97e4-3a5e71584ce5">

## Search

Type in the search field to filter keys by name. The list updates to show only keys whose name contains the search text.
<img width="1140" alt="Screenshot 2024-06-07 at 16 46 17" src="https://github.com/HereTrix/strings_repository/assets/3414490/ea100fc9-e286-461e-8a53-42d39a669524">

---

**See also:**
- [Translation status](Translation-status) — status workflow and role requirements
- [Localization keys](Localization-keys) — adding tags when creating keys
