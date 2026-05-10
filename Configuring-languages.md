# Configuring Languages

Languages define the set of locales your project supports. Each language gets its own column in the translation list and its own set of translation values per key. You must add at least one language before translations can be entered.

Language codes follow the standard two-letter format (e.g., `EN`, `FR`, `DE`, `ZH`). The code you assign is used in CLI export commands (`--language EN`) and in file format output.

## Adding a Language

1. Select your project on the dashboard
<img width="963" alt="Screenshot 2023-11-04 at 19 21 44" src="https://github.com/HereTrix/strings_repository/assets/3414490/a60d3d3f-521e-4fa2-93fb-8496e374d8cd">

2. Click **"Add language"**
<img width="964" alt="Screenshot 2023-11-04 at 19 22 27" src="https://github.com/HereTrix/strings_repository/assets/3414490/5362b1ea-d047-4079-a4dd-d61a9a8ee946">

3. Type the language name or code
<img width="499" alt="Screenshot 2023-11-04 at 19 24 13" src="https://github.com/HereTrix/strings_repository/assets/3414490/608718b2-e30e-4985-83b1-23c12ced4df7">

4. Click **"Save"**
<img width="499" alt="Screenshot 2023-11-04 at 19 25 04" src="https://github.com/HereTrix/strings_repository/assets/3414490/6ad515c2-2e37-4aec-a72b-1c9bb350fe7d">

5. Repeat for each language your project requires
<img width="943" alt="Screenshot 2023-11-04 at 19 26 36" src="https://github.com/HereTrix/strings_repository/assets/3414490/a9b0929b-7683-41c8-83a6-91cd99bcb422">

The new language is now available in the translation editor, in import/export dialogs, and in CLI commands.

## Removing a Language

Removing a language deletes all translation values for that language across every key in the project. This action is permanent. Only users with the **Admin** or **Owner** role can add or remove languages.

## Plural Forms per Language

The number of plural form categories (one, few, many, other, etc.) available in the translation editor is determined by the language's CLDR plural rules. See [Plural forms](Plural-forms) for details.

---

**See also:**
- [Localization keys](Localization-keys) — adding keys after languages are configured
- [Plural forms](Plural-forms) — per-language grammatical plural variants
- [Importing and exporting](Importing-and-exporting) — using language codes in file exports
