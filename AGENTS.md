# AGENTS.md

## Cursor Cloud specific instructions

This is the **Ant Design** React component library (v5.x). It is a single-package repository (not a monorepo) with no backend services or databases required.

### Quick Reference

| Action | Command |
| --- | --- |
| Install dependencies | `npm install` |
| Type check | `npm run tsc` |
| Lint (full) | `npm run lint` |
| Lint scripts only | `npm run lint:script` |
| Lint with Biome | `npm run lint:biome` |
| Run all tests | `npm test` |
| Run single component test | `npx jest --config .jest.js --no-cache --testPathPattern='components/COMPONENT/__tests__/'` |
| Start dev server (docs) | `npm start` (port 8001) |
| Format code | `npm run format` |

### Non-obvious caveats

- **No lockfile by design**: `.npmrc` sets `package-lock=false`. Do not commit a `package-lock.json`.
- **Pre-start scripts required**: Before `npm start` or `npm test`, the `version` script must run (`npm run version`). The `prestart` and `pretest` scripts handle this automatically when using `npm start`/`npm test`.
- **`npm run tsc` has a known pre-existing error** in `scripts/generate-authors.ts` — this does not affect component code or tests.
- **Jest uses jsdom**: No real browser is needed for unit tests. Tests run via `npx jest --config .jest.js`.
- **Dev server is dumi**: The documentation site uses dumi (v2) with the Mako bundler. First build takes ~45s. It serves on port 8001.
- **ESLint deprecation warning**: You will see a `[DEP0128]` warning about the `main` field in `package.json` — this is harmless and expected since the built output (`lib/index.js`) doesn't exist during development.
