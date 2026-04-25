# Machine Translation

StringsRepository can automatically translate keys using an external machine translation provider. Supported providers are DeepL, Google Translate, and any compatible generic AI endpoint.

API keys are stored encrypted at rest and are never exposed in the UI after saving.

## Configuring a Provider

1. Select your project on the dashboard

2. Go to **Settings** → **Integration**

3. Select your provider:
   - **DeepL** — requires a DeepL API key
   - **Google Translate** — requires a Google Cloud API key with the Cloud Translation API enabled
   - **Generic AI** — requires an endpoint URL and API key for any compatible service

4. Enter the API key (and endpoint URL for Generic AI)

5. Click **Verify** to test the credentials before saving

6. Click **Save**

## Running Machine Translation

### Bulk translation

1. Go to the translations view

2. Click **Auto-translate**

3. Select the source language and target language(s)

4. Confirm — all keys without an existing translation in the target language(s) are translated automatically

### Per-key translation

1. Open a localization key

2. In the translation field for the target language, click the **Auto-translate** icon

3. The suggested translation is filled in — edit it if needed before saving

## Notes

- Machine-translated strings are set to **new** status and require review before being marked **approved**.
- Only keys without an existing translation are auto-translated by default (existing values are not overwritten).
- Verify your provider credentials after rotating API keys.

---

**See also:**
- [Translation status](Translation-status) — reviewing and approving auto-translated strings
- [Roles and permissions](Roles-and-permissions) — which roles can configure integrations
