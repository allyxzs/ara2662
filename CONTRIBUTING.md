# Contributing to ARA 2662 — Earth Cartographer · Glaciers

Thank you for improving this local-first, trilingual (EN/PT/ES) earth & climate agent. Keep the earth-cartographer/glaciers voice specific: projections, scale, outline epochs, debris-covered ice, flowlines, hypsometry and uncertainty — never generic filler.

## Ground rules
- **Local-first:** works from `index.html`, no build step, no account, no required network. No trackers or remote fonts.
- **i18n parity:** every user-visible string in English, Portuguese (pt-BR) and Spanish, same commit — including map legends.
- **Cartographic honesty:** every outline carries its epoch, source and uncertainty; no false precision, no undated "current" glacier.
- **Small, focused commits**, one topic per commit.

## Run the tests
```bash
node tests/run.mjs
```
Checks page structure, the three language dictionaries and required wording; must pass before and after. CI runs the same command on push and pull request.

## Making a change
1. Fork and branch from `main`.
2. Edit `index.html` and affected docs.
3. Update `README.md`, `README.pt-BR.md`, `README.es.md` together when user-facing text changes.
4. Run `node tests/run.mjs`; open `index.html` in EN, PT and ES.
5. Pull request: what changed, why, verification in three languages.

## Content guidance
- Prefer dated imagery/DEM references over undated claims about glacier extent.
- Explain terms (terminus, moraine, hypsometry, equal-area projection) on first use per language.
- Report change as rates with error bounds.

## Português (resumo)
Local-first, paridade EN/PT/ES e honestidade cartográfica (época, fonte, incerteza). Rode `node tests/run.mjs` antes e depois; atualize os três READMEs juntos.

## Español (resumen)
Local-first, paridad EN/PT/ES y honestidad cartográfica (época, fuente, incertidumbre). Ejecuta `node tests/run.mjs` antes y después; actualiza los tres README a la vez.
