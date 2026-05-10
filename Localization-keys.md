# Localization Keys

Localization keys are the central building blocks of StringsRepository. Each key is a unique identifier that links a piece of UI text across all supported languages. Every language in a project has its own translation value for each key.

Keys are recommended to follow a consistent naming convention to make search and filtering predictable. The two common styles are:

| Style | Example | Compatible platforms |
|-------|---------|---------------------|
| snake_case | `settings_button_save` | All platforms, including Android |
| dot-separated | `settings.button.save` | iOS, web, .NET, Java — **not Android** |

Android XML resource names must be valid identifiers (letters, digits, underscores only). Dots are not allowed and will cause a build error. If your project targets Android, use snake_case for all keys.

## Creating a Localization Key

1. Click **"Add localization key"**
<img width="749" alt="Screenshot 2024-06-07 at 16 33 05" src="https://github.com/HereTrix/strings_repository/assets/3414490/62d7f8bc-21a0-4d2a-8a83-ba078d73196e">

2. Enter a unique key name. Key names must be unique within the project.
<img width="506" alt="Screenshot 2024-06-07 at 16 33 43" src="https://github.com/HereTrix/strings_repository/assets/3414490/96ede5b3-086a-460e-9e0b-c37cda1bbd5e">

3. Optionally add **tags** to group the key by platform, screen, or feature (e.g., `ios`, `onboarding`, `settings`). Tags can be used later to filter the key list.

4. Optionally add a **comment** to describe where and how the string is used. This helps translators provide contextually accurate translations.

5. Click **"Add"** to create the key.
<img width="505" alt="Screenshot 2024-06-07 at 16 34 11" src="https://github.com/HereTrix/strings_repository/assets/3414490/656bcc10-9aaf-4cdd-91a1-aba44575c470">

The key now appears in the translation list. Open it to add translation values for each language.
<img width="1130" alt="Screenshot 2024-06-07 at 16 34 29" src="https://github.com/HereTrix/strings_repository/assets/3414490/789daa53-7c9e-4214-9856-e57c2020d630">

## Editing a Key

1. Click on the key name in the translation list to open it

2. Edit the **comment** or **tags** fields directly in the key detail view

3. To edit a translation value, click the value field for the target language, update it, and click **Save**

## Deleting a Key

Deleting a key removes it and all its translations permanently from the project. The action is recorded in [History](History).

1. Open the key from the translation list

2. Click **Delete** in the key detail view

3. Confirm the deletion

Only users with the **Editor** role or above can delete keys. See [Roles and permissions](Roles-and-permissions).

---

**See also:**
- [Translations filtering](Translations-filtering) — searching and filtering the key list
- [Plural forms](Plural-forms) — per-language grammatical plural variants
- [Scopes](Scopes) — grouping keys with context images for translators

