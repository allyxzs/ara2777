# Contributing to ARA 2777 — Wildlife Chronicler · Dogs

Thanks for helping this local-first, trilingual (EN/PT/ES) wildlife agent about dogs, written from a Wildlife Chronicler's point of view.

## Ground rules
- **Local-first, always.** No accounts, analytics, trackers, external fonts, CDNs or network calls. Single self-contained `index.html`; data only in `localStorage` under `ara2777:` keys.
- **i18n parity.** Every user-facing string in EN, PT-BR and ES with identical keys, in the same change. Keep the three READMEs in sync.
- **Honest chronicle.** Separate observation from interpretation, date entries, and never publish exact locations of vulnerable animals or private homes.
- **Animal welfare.** Never bait, chase or stage encounters with dogs for content.
- **Accessibility.** Semantic HTML, focus, contrast, keyboard use in all languages.

## Development
1. Open `index.html` directly — no build step or installs.
2. Keep EN/PT/ES dictionaries aligned key-for-key.
3. Run tests before committing:

   ```bash
   node tests/run.mjs
   ```

   CI runs the same command (`.github/workflows/ci.yml`).
4. Verify manually: switch languages, search and favorite a fact, draft a dated entry, reload and confirm persistence.

## Documentation
Update `docs/guide.md` (all three languages) and `examples/scenarios.md` (PT/ES summaries) together; record visible changes in `CHANGELOG.md`.

## Pull requests and issues
One focused change per PR with test output. For issues, include language, browser and steps; never paste private chronicle entries or locations.
