# Pokeclicker Translations Workspace Notes for Agents

This repository contains localization files used by Pokeclicker.

## Repository structure

- `locales/<lang>/`: translation JSON files by language.
- `locales/fr/`: French translation files.
  - `pokemon.json`
  - `locations.json`
  - `logbook.json`
  - `questlines.json`
  - `settings.json`
- `instructions/`: contributor and translator guidance.
- `config/`: repository configuration.

## Working rules

- Make translation changes in this repository, not in `pokeclicker`.
- Keep JSON files valid and UTF-8 encoded.
- Do not change translation keys unless explicitly requested.

## French typography rule

- Do not use circumflex accents in French locale values.
- Replace `â ê î ô û` with `a e i o u` (and uppercase equivalents).
- This rule applies to all files under `locales/fr/`.
