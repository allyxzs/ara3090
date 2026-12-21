# Contributing to ARA 3090 — Dreamer · Magic Mirrors

Thanks for helping the Dreamer reflect dreams more clearly. This is a local-first, trilingual (EN/PT/ES), single-file agent: `index.html` holds the whole experience, and everything else in this repository documents, tests or publishes it.

## Ground rules
- **Local-first, always.** No network calls, no analytics, no external fonts or CDNs. If a feature needs a server, it does not belong here. User text must never leave the device.
- **i18n parity.** Every user-visible string exists in English, Portuguese and Spanish with equal care — not machine-flavoured filler. When you add or change a fact, item, term or quiz question, update all three languages in the same commit, and mirror meaningful changes in `README.md`, `README.pt-BR.md`, `README.es.md` and `docs/guide.md`.
- **One file, no build.** Keep `index.html` self-contained and openable from disk. Avoid dependencies; plain HTML, CSS and JavaScript only.
- **Accessibility.** Keep the viewport meta, labels, focus states and keyboard flow working; test at a narrow mobile width.

## Before you commit
Run the test suite (Node 20, no install needed):

```sh
node tests/run.mjs
```

It checks the viewport, the tool hook, localStorage use, EN/PT/ES presence, absence of network APIs, required repository files, and the shape and trilingual completeness of the embedded content (6 facts, 6 items, 4 terms, 3 quiz questions). CI runs the same command on every push and pull request; GitHub Pages publishes `main` automatically.

## Making changes
1. Fork and branch from `main` with a descriptive name (`fix/…`, `feat/…`, `docs/…`, `i18n/…`).
2. Make one logical change per commit, with a clear message in the imperative ("Add Portuguese dream symbols").
3. If you touch content data, re-check counts and translations, then run `node tests/run.mjs` again.
4. Update `CHANGELOG.md` under Unreleased for anything user-visible.
5. Open a pull request describing what changed, in which languages, and how you tested it. Screenshots in EN, PT and ES are very welcome for UI changes.

## Style
Match the existing code: compact but readable, no frameworks, comments only where the mirror metaphor is not self-evident. Dream imagery should stay evocative and kind — this agent comforts and provokes, it never diagnoses. Contributions are accepted under the repository LICENSE.
