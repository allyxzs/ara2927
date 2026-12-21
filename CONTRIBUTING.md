# Contributing to ARA 2927 · Home Chronicler · Lighting

Thank you for helping improve this local-first, trilingual (EN/PT/ES) home agent. Code, translations, documentation and chronicle prompts are welcome.

## Principles

- **Local-first:** features must work offline in the browser, with no account and no required network calls. Chronicle entries are intimate and stay on the device unless the user explicitly exports them.
- **Trilingual parity:** every user-facing string exists in English, Português (pt-BR) and Español. Add or change all three languages in the same change; never leave one behind.
- **Small and readable:** a single-page agent (`index.html`) plus docs and tests. Prefer clear, dependency-free code over frameworks.
- **Respectful memory:** prompts should invite, never pressure. No dark patterns around sharing personal entries.

## Running the tests

```sh
node tests/run.mjs
```

The script checks page structure, the three language blocks and required files. It must pass before a pull request; CI runs the same command on every push and pull request.

## Making a change

1. Fork and branch from `main`.
2. One focused change per commit, with a clear message such as `Add on-this-day memory prompt`.
3. Verify EN/PT/ES parity; update `README.md`, `README.pt-BR.md` and `README.es.md` together when described there.
4. Run `node tests/run.mjs` and open `index.html` locally in all three languages.
5. Open a pull request describing what changed, why, and how you tested it.

## Documentation

Guidance lives in `docs/guide.md` (trilingual) and examples in `examples/scenarios.md`. New scenarios include English plus Portuguese and Spanish summaries, specific to the Home Chronicler role and the Lighting theme.

## Reporting problems

Open an issue with browser, language and steps to reproduce. Do not paste personal chronicle entries — this agent is designed so they never have to leave your home.
