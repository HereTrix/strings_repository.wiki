# CLI Integration

The StringsRepository CLI lets you pull and push translations from the terminal, making it easy to integrate localization into CI/CD pipelines or automate file generation during development.

**CLI repository:** https://github.com/HereTrix/strings_repository_cli

## Prerequisites

- An [access token](Access-tokens) for the project (read permission for export/pull; write permission for push)
- The CLI installed (see the CLI repository for installation instructions)

## Configuration

Run the setup command once per project to store the server URL and token:

```bash
strings config set url https://your-server.com
strings config set token <your-access-token>
strings config set project <project-id>
```

Configuration is saved per working directory, so different directories can point to different projects.

## Commands

### Pull translations

Download specific keys and their translations:

```bash
strings pull
```

### Push translations

Upload local translation changes back to the server:

```bash
strings push
```

### Export a file

Export all translations for a language in a specific format:

```bash
strings export <format> --language <code>
```

Example — export French as Android XML:

```bash
strings export xml --language FR
```

### Targeting a bundle version

Add `--bundle` to export from a snapshot instead of live translations:

```bash
strings export json --bundle active       # currently active bundle
strings export json --bundle v3           # specific named bundle
strings export json --bundle live         # latest (default)
```

### MCP proxy mode

Start the CLI as an MCP stdio server for IDE integration:

```bash
strings mcp
```

See [MCP integration](MCP-integration) for IDE setup details.

## CI/CD Example

Export approved translations and commit the generated files:

```bash
strings export strings --language EN --bundle active --output ./Localization/en.lproj/Localizable.strings
strings export strings --language FR --bundle active --output ./Localization/fr.lproj/Localizable.strings
```

---

**See also:**
- [Access tokens](Access-tokens) — creating tokens for CLI authentication
- [Translation bundles](Translation-bundles) — understanding bundle versions
- [Importing and exporting](Importing-and-exporting) — supported file formats
