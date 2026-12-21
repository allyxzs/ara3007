# Contributing to ARA 3007 — Imaginary Cartographer · Dragons

Thank you for helping the Imaginary Cartographer grow. This is a local-first, trilingual (EN/PT/ES) dreams-and-fantasy agent themed around dragons. Welcome: new map motifs, gazetteer fields, naming patterns, translation fixes, accessibility improvements.

## Ground rules
- **Local-first, always.** `index.html` stays a single static file: no account, tracking, remote fonts or third-party scripts.
- **i18n parity is non-negotiable.** Prompts, map vocabulary and place-name guidance must match in English, Portuguese (pt-BR) and Spanish.
- **Fiction stays fiction.** Imaginary maps must never be presented as real geography or navigation advice.
- **Respectful naming.** Borrow real cultures' patterns respectfully, with credit; invent examples, never commit personal data.

## Development
1. Open `index.html` in a modern browser; no build step.
2. Change all three locales together.
3. Run from the repository root:

   ```sh
   node tests/run.mjs
   ```

   Tests check structure and EN/PT/ES parity; CI runs the same command on push and pull request.
4. Update `docs/guide.md` / `examples/scenarios.md` when cartography behavior changes.

## Style
- Plain HTML/CSS/JS; check contrast, focus and screen-reader labels in EN/PT/ES.
- Imperative commit messages, e.g. `Add fog-road motif`.

## Pull requests
Describe the change, why, and verification including `node tests/run.mjs` output and explicit i18n parity confirmation.

## Português (resumo)
Local-first, paridade i18n EN/PT/ES e ficção claramente ficção. Rode `node tests/run.mjs` antes do pull request.

## Español (resumen)
Local-first, paridad i18n EN/PT/ES y ficción claramente como ficción. Ejecuta `node tests/run.mjs` antes del pull request.
