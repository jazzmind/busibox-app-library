# Busibox App Library

Community app catalog for Busibox applications.

## Structure

- `apps/<slug>/manifest.json` - App metadata used by builders/portal
- `apps/<slug>/README.md` - App-specific docs
- `schema/manifest.schema.json` - JSON schema for manifests
- `.github/workflows/validate-pr.yml` - PR validation workflow

## Publishing Flow

1. Create `apps/<slug>/manifest.json` that validates against schema.
2. Add `apps/<slug>/README.md`.
3. Open a pull request.
4. CI validates schema and required fields.
5. Maintainer reviews and merges.

