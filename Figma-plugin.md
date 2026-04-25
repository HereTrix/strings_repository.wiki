# Figma Plugin

The StringsRepository Figma plugin connects your design tool directly to the localization pipeline. Pull translations into your designs to see real copy, and push new design text as localization keys without leaving Figma.

**Plugin repository:** https://github.com/HereTrix/strings_repository-figma-plugin

## Prerequisites

- The plugin installed in Figma (see the plugin repository for installation instructions)
- An [access token](Access-tokens) with **write** permission for push operations, or **read** permission for pull-only use

## Setup

1. Open the plugin in Figma via **Plugins** → **StringsRepository**

2. In the plugin settings panel, enter:
   - **Server URL** — the address of your StringsRepository instance (e.g., `https://your-server.com`)
   - **Access Token** — your project access token

3. Click **Connect** — the plugin verifies the token and loads your project

## Pulling Translations into Figma

Use pull to fill design text layers with real translated copy for review or handoff.

1. Select the text layers or frames you want to fill

2. In the plugin, click **Pull**

3. Select the target language

4. The plugin replaces text layer content with the matching translations

## Pushing Design Text to StringsRepository

Use push to create or update localization keys from text you have written in Figma.

1. Select the text layers containing new or updated copy

2. In the plugin, click **Push**

3. Review the detected key names and translation values

4. Confirm — keys are created or updated in StringsRepository

If a key already exists, its translation is updated. If no key is associated with a layer, a new key is suggested based on the layer name.

## Sync Workflow

A typical design-to-localization workflow:

1. Designer writes copy in Figma
2. **Push** from Figma → keys and source-language translations created in StringsRepository
3. Translators work in StringsRepository UI or via the [CLI](CLI-integration)
4. **Pull** into Figma → designs updated with all translated languages for review

---

**See also:**
- [Access tokens](Access-tokens) — creating tokens for plugin authentication
- [Localization keys](Localization-keys) — managing keys in the web UI
- [MCP integration](MCP-integration) — alternative IDE-native workflow for developers
