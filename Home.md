# StringsRepository

StringsRepository is a self-hosted solution that simplifies localization management across different platforms. It provides a central hub where developers, editors, and translators collaborate on translation keys and their values.

To get started: [install the server](Installation), create a project, add languages, and begin managing localization keys through the web UI, CLI, Figma plugin, or IDE integration.

## Navigation

### Getting Started
- [Installation](Installation) — Docker and manual setup, environment variables
- [Project setup](Project-setup) — Creating your first project
- [Configuring languages](Configuring-languages) — Adding languages to a project

### Managing Translations
- [Localization keys](Localization-keys) — Creating and organizing translation keys
- [Translation status](Translation-status) — Status workflow: new → in_review → approved
- [Translations filtering](Translations-filtering) — Searching and filtering by tag, status, or text
- [Plural forms](Plural-forms) — Handling CLDR plural variants (one, few, many, other…)
- [Scopes](Scopes) — Visual grouping of keys with context images

### Import & Export
- [Importing and exporting](Importing-and-exporting) — Supported formats and file workflows
- [Translation bundles](Translation-bundles) — Version snapshots for reproducible builds

### Team & Access
- [User invitation](User-invitation) — Inviting team members and activating codes
- [Roles and permissions](Roles-and-permissions) — Role matrix: Owner, Admin, Editor, Translator
- [Access tokens](Access-tokens) — Tokens for CLI, Figma plugin, and MCP integration

### Integrations
- [CLI integration](CLI-integration) — `strings pull`, `strings push`, `strings export`
- [Figma plugin](Figma-plugin) — Syncing design text with localization
- [MCP integration](MCP-integration) — IDE-native key management (Claude Code, Cursor, VS Code)
- [Machine translation](Machine-translation) — DeepL, Google Translate, and custom AI providers

### Advanced
- [Webhooks](Webhooks) — Real-time event notifications to external services
- [History](History) — Audit trail of all translation changes

## Supported File Formats

| Format | Extension | Platform |
|--------|-----------|----------|
| Apple Strings | `.strings` | iOS / macOS |
| Xcode Strings Catalog | `.xcstrings` | iOS 16+ / macOS |
| Android Resources | `.xml` | Android |
| Excel (multi-sheet) | `.xlsx` | Translator collaboration |
| Excel (single-sheet) | `.xlsx` | Compact export |
| JSON (i18next) | `.json` | Web / Node.js |
| JSON (dictionary) | `.json` | Web / Node.js |
| ASP.NET Resource | `.resx` | .NET |
| Java Properties | `.properties` | Java / Android |
| Gettext PO | `.po` | GNU / Linux |
| Gettext MO | `.mo` | GNU / Linux (compiled) |
