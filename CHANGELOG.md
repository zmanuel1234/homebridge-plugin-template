# Changelog

## Unreleased

Development only.

- Releasing the template itself no longer tries to publish it to npm (its release only gets its notes); in any other repository the workflow is unchanged.
- homebridge-lib 9 (for the Eve types), which needs Homebridge 2.5.1 or later, so the plugin now requires it too.

## 0.1.0 - 2026-12-01

- Rebuilt on homebridge/homebridge-plugin-template, sharing its git history, with a stricter setup on top: oxlint, TypeScript 7, Homebridge 2 only, tests, a fully typed example and the shared workflows.
- A weekly job opens an issue listing Homebridge's template commits not yet merged here (and closes it once they are), instead of a pull request.
- Leftovers of Homebridge's template dropped: `.npmignore` (the `files` list decides what is published), the Homebridge UI in the local Homebridge config (not installed there: an error on every start) and its login file, and the browser (DOM) types.
