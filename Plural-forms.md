# Plural Forms

Some strings change their form based on a quantity — for example, "1 item" vs "2 items". StringsRepository supports CLDR plural forms so you can store the correct variant for each language's grammatical rules.

## CLDR Plural Categories

The Unicode CLDR standard defines up to six plural categories:

| Category | Typical use |
|----------|-------------|
| `zero` | Used when the quantity is 0 (e.g., Arabic, Welsh) |
| `one` | Singular form (e.g., "1 item") |
| `two` | Dual form (e.g., Arabic, Welsh) |
| `few` | Small quantities (e.g., Slavic languages for 2–4) |
| `many` | Larger quantities or fractions (e.g., Polish, Russian) |
| `other` | Default / catch-all form — required for all languages |

Most languages (English, French, Spanish, German) only use `one` and `other`. Languages like Russian, Polish, Arabic, and Welsh use three or more categories. See the [Unicode CLDR plural rules](https://cldr.unicode.org/index/cldr-spec/plural-rules) for the full table.

## Enabling Plural Forms for a Translation

1. Open the localization key

2. In the translation editor for the target language, click **Enable plural forms**

3. The editor expands to show one text field per CLDR category applicable to that language

4. Fill in each form (at minimum, fill `other`)

5. Click **Save**

## Editing Plural Forms

1. Open the localization key

2. In the translation editor, the plural form fields are shown if plural mode is enabled

3. Edit each field independently

4. Click **Save**

## Disabling Plural Forms

1. Open the translation editor for the key

2. Click **Disable plural forms**

3. Confirm — the plural variants are removed and the single translation value is restored

---

**See also:**
- [Localization keys](Localization-keys) — creating keys
- [Configuring languages](Configuring-languages) — adding languages to your project
