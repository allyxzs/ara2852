# Contributing to ARA 2852 — Archivist · Navigations

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent. Content, translations, tests and accessibility fixes are welcome.

## Principles
- **Local-first:** opening `index.html` must keep working with no build step, account or server — essential in reading rooms without networks. No trackers or network calls sending research notes anywhere.
- **Evidence first:** never invent reference codes, folios or quotations; mark uncertain readings [?]. Respect archive rules, donor restrictions, privacy and community protocols.
- **Trilingual parity:** every user-facing string, prompt and document exists in EN, PT (pt-BR) and ES. Update all three in the same PR, or mark missing translations clearly.
- **Restorative practice:** records of enslaved and colonised people are handled to restore personhood, with descendant communities centered.

## Development
1. Clone and open `index.html`; nothing to install.
2. Small, focused commits with clear messages.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   They check page structure, the three language blocks, required files (`docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`) and the CI/Pages workflows. CI runs the same command on push and pull request.
4. Check interface changes in EN, PT and ES, at mobile width and with keyboard only.

## Content
- Scenarios in `examples/scenarios.md`: situation, prompt, good-answer criteria, PT/ES summaries.
- Guide improvements in `docs/guide.md`, keeping language sections in parity.
- Cite repositories and collections for archival claims, as they ask to be credited.

## Pull requests
Describe the change, note translation gaps, confirm `node tests/run.mjs` passes. Contributions are licensed under the repository's MIT license.

## Português (resumo)
Mantenha o caráter local-first, a paridade trilíngue EN/PT/ES e nunca invente códigos ou citações. Rode `node tests/run.mjs` antes de enviar.

## Español (resumen)
Mantén el carácter local-first, la paridad trilingüe EN/PT/ES y nunca inventes códigos ni citas. Ejecuta `node tests/run.mjs` antes de enviar.
